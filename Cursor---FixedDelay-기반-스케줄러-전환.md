## 문제 상황

리뷰 서비스는 주기적으로 레스토랑의 평균 평점을 업데이트하는 배치 작업을 가지고 있다.

처음에는 `@Scheduled(cron = "0 */5 * * * *")` 방식으로 5분마다 배치 작업을 실행하고 있었다.

하지만 MSA 환경에서는 여러 인스턴스가 동시에 배치 작업을 수행할 수 있기 때문에, **Distributed Lock 충돌** 문제가 발생할 수 있다.

또한, 데이터 조회에는 `OFFSET` 기반 페이징을 사용했는데, 데이터가 많아질수록 조회 성능이 급격히 저하되는 문제가 있었다.

이로 인해 **배치 작업 지연**, **스케줄러 중첩 실행**, **서버 부하 증가** 문제가 발생할 수 있다.

---

## 고민의 흐름

### 1. FixedDelay 스케줄러로 변경

- 기존 `cron` 방식은 "설정된 시간마다" 무조건 실행되기 때문에, 이전 작업이 끝나지 않은 상태에서도 새로운 작업이 시작될 수 있었다.
- 이를 해결하기 위해 `@Scheduled(fixedDelay = X)` 방식으로 전환했다.
    - **FixedDelay**는 **"이전 작업이 끝난 후" 일정 시간(delay) 이후에 다시 시작**하기 때문에, 작업 지연이 누적되더라도 안전하게 운영할 수 있다.

```java
@Scheduled(fixedDelayString = "${review.rating.update.recent.delay-ms:300000}")
public void updateRestaurantRecentRatings() {
  ...
}
```

---

### 2. Cursor 기반 페이징 도입

- 기존 OFFSET 기반 조회는 데이터가 많아질수록 성능이 급격히 떨어진다.
- 이를 개선하기 위해 **"마지막 처리된 (updatedAt, restaurantId)" 커서**를 Redis에 저장하고, **커서 이후 데이터만 조회하는 방식**으로 변경했다.
- Offset / 커서 실행계획 비교
    
    기존 offset 기반 조회 쿼리:
    
    ```sql
    explain analyze
    select
        max(updated_at), restaurant_uuid
    from
        p_review
    where
        updated_at between '2025-04-25 00:58:00' and now()
    group by
        restaurant_uuid
    order by
        max(updated_at),
        restaurant_uuid
    offset 1000 rows
        fetch first 100 rows only;
    
    ```
    
    커서 기반 조회 쿼리:
    
    ```sql
    explain analyze select
        max(updated_at), restaurant_uuid
    from
        p_review
    where
       updated_at between '2025-04-25 00:58:00' and now()
      and (
        updated_at > '2025-04-26 03:07.60'
            or updated_at= '2025-04-26 03:07.60'
            and restaurant_uuid>'ff0c4ca6-2acc-45d5-93c8-74a9bf805f0e'
        )
    group by
        restaurant_uuid
    order by
        max(updated_at),
        restaurant_uuid
        fetch
        first 100 rows only;
    
    ```
    
    초기에는 성능 차이를 체감하기 힘들었으나, 위와같이 offset이 1000으로만 증가해도 optimizer의 실행계획에서 문제점이 드러난다:
    
    ```bash
    Limit  (cost=42985.80..42985.82 rows=9 width=45) (actual time=1962.019..1969.861 rows=100 loops=1)
      ->  Sort  (cost=42983.30..42985.82 rows=1009 width=45) (actual time=1961.953..1969.825 rows=1100 loops=1)
    "        Sort Key: (max(updated_at)), restaurant_uuid"
            Sort Method: quicksort  Memory: 149kB
    
    ```
    
    이 부분에서 볼 수 있듯이, 1100개의 쿼리를 다 정렬시키고 난 이후에서야 1000번째 offset에 접근하는 것을 확인할 수 있다. 실행 시간도 약 1.97초로 상당히 비효율적이다.
    
    반면, 커서 기반 조회의 실행 계획은 다음과 같다:
    
    ```bash
    Limit  (cost=49224.64..49224.89 rows=100 width=45) (actual time=255.979..258.214 rows=100 loops=1)
      ->  Sort  (cost=49224.64..49227.16 rows=1009 width=45) (actual time=255.978..258.205 rows=100 loops=1)
    "        Sort Key: (max(updated_at)), restaurant_uuid"
            Sort Method: top-N heapsort  Memory: 32kB
            ->  ...
                                    ->  Parallel Index Only Scan using idx_review_update_restaurant on p_review
                                          Index Cond: ((updated_at >= '2025-04-25 00:58:00'::timestamp without time zone) AND (updated_at <= now()))
                                          Filter: ((updated_at > '2025-04-26 00:03:07.6'::timestamp without time zone) OR
                                                  ((updated_at = '2025-04-26 00:03:07.6'::timestamp without time zone) AND
                                                  ((restaurant_uuid)::text > 'ff0c4ca6-2acc-45d5-93c8-74a9bf805f0e'::text)))
    
    ```
    
    커서 기반 조회에서 눈에 띄는 개선점은 
    
    1. **정렬 방식**: 일반 퀵소트 대신 `top-N heapsort`를 사용해 메모리 사용량이 149kB에서 32kB로 줄었다
    2. **커서 필터**: 마지막으로 처리된 위치 이후 데이터만 가져오는 필터가 추가되어 효율적으로 처리한다
    3. **정렬 행 수**: 1,100개 행 전체가 아닌 필요한 100개 행만 정렬한다
    4. **실행 시간**: 1.97초에서 0.26초로 약 7.6배 성능이 향상되었다
    
    특히 오프셋 방식에서는 모든 데이터를 정렬한 후 건너뛰어야 했던 비효율이 제거되어, 배치 작업의 진행에 따라 점점 빨라지는 효과를 얻을 수 있었다.
    
    결론적으로, 커서 기반 페이징은 특히 깊은 페이지로 가면 갈수록 offset 방식보다 훨씬 효율적인 성능을 제공하며, 대규모 배치 처리에 더 적합한 방식이다.
    

---

### 3. Cursor 안전 저장

- 작업 중단이나 장애가 발생해도, 마지막 커서 정보를 Redis에 저장해두기 때문에 이후 재시작 시 이어서 처리할 수 있다.
- 장애 복구성과 일관성을 동시에 확보했다.

---

## 구현 코드

### 1. 스케줄러

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class ReviewScheduler {

  private final UpdateRestaurantRatingUseCase updateRestaurantRatingUseCase;
  private final TaskExecutorFactory executorFactory;
  @Value("${review.rating.update.recent.duration-minutes:5}")
  private int recentDurationMinutes;

  @Scheduled(fixedDelayString = "${review.rating.update.recent.delay-ms:300000}")
  public void updateRestaurantRecentRatings() {
    TaskExecutor executor = executorFactory.createSchedulerExecutor(
        MetricName.RATING_UPDATE_RECENT,
        LockKey.RATING_UPDATE_RECENT
    );

    executor.execute(() -> {
      try {
        logStartBatch("최근 리뷰");
        updateRestaurantRatingUseCase.execute(
            CursorKey.RATING_UPDATE_RECENT_CURSOR,
            Duration.ofMinutes(recentDurationMinutes));
      } catch (Exception e) {
        logError(e);
      }
    });
  }
}

```

---

### 2. Cursor 저장소 (Redis)

```java
@Slf4j
@RequiredArgsConstructor
@Repository
public class RedisCursorStoreImpl implements CursorStore {

    private static final String FIELD_UPDATED_AT = "lastProcessedUpdatedAt";
    private static final String FIELD_RESTAURANT_ID = "lastProcessedRestaurantId";

    private final RedisTemplate<String, String> redisTemplate;

    @Override
    public void saveCursor(String key, Cursor cursor) {
        if (cursor.lastProcessedUpdatedAt() == null || cursor.lastProcessedRestaurantId() == null) {
            return;
        }
        Map<String, String> cursorMap = new HashMap<>();
        cursorMap.put(FIELD_UPDATED_AT, cursor.lastProcessedUpdatedAt().toString());
        cursorMap.put(FIELD_RESTAURANT_ID, cursor.lastProcessedRestaurantId());

        redisTemplate.opsForHash().putAll(key, cursorMap);
    }

    @Override
    public Cursor getCursor(String key) {
        Map<Object, Object> entries = redisTemplate.opsForHash().entries(key);

        if (entries.isEmpty()) {
            return Cursor.empty();
        }

        Object updatedAtValue = entries.get(FIELD_UPDATED_AT);
        Object restaurantIdValue = entries.get(FIELD_RESTAURANT_ID);

        if (updatedAtValue == null || restaurantIdValue == null) {
            return Cursor.empty();
        }

        return Cursor.of(
            LocalDateTime.parse(updatedAtValue.toString()),
            restaurantIdValue.toString()
        );
    }
}

```

---

### 3. 배치 유스케이스

```java
@Service
@RequiredArgsConstructor
public class UpdateRestaurantRatingUseCase {

  private final CursorStore cursorStore;
  private final ReviewRepository reviewRepository;
  private final ReviewEventPublisher reviewEventPublisher;

  @Value("${review.rating.update.batch-size:100}")
  private int batchSize;

  @Transactional(readOnly = true)
  public void execute(CursorKey cursorKey, Duration interval) {

    LocalDateTime endTime = LocalDateTime.now();
    Cursor cursor = cursorStore.getCursor(cursorKey.value());
    LocalDateTime startTime = cursor.lastProcessedUpdatedAt() != null
        ? cursor.lastProcessedUpdatedAt()
        : endTime.minus(interval);

    String lastRestaurantId = cursor.lastProcessedRestaurantId();

    Cursor startCursor = Cursor.of(startTime, lastRestaurantId);

    CursorResult endCursorResult = reviewRepository.findEndCursorResult(endTime);
    if (endCursorResult == null) {
      log.info("[{}] 업데이트할 레스토랑 평점이 없습니다.", cursorKey.name());
      return;
    }

    Cursor endCursor = Cursor.from(endCursorResult);

    if (startCursor.compareTo(endCursor) >= 0) {
      log.info("[{}] 처리할 범위가 없습니다. startCursor={}, endCursor={}",
          cursorKey.name(), startCursor, endCursor);
      return;
    }

    BatchProcessor.builder()
        .reviewRepository(reviewRepository)
        .reviewEventPublisher(reviewEventPublisher)
        .cursorStore(cursorStore)
        .cursorKey(cursorKey.value())
        .initialCursor(startCursor)
        .endCursor(endCursor)
        .batchSize(batchSize)
        .startTime(startTime)
        .endTime(endTime)
        .build().process();
  }
}

```

---

## 적용하면서 얻은 교훈
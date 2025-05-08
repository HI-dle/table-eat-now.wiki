# 문제 상황 발생

### 문제 발견

- 저희 팀은 PR 머지 기준으로 2인 이상의 리뷰 외에도 **작성한 테스트 모두 성공 및 테스트 커버리지 기준(80%) 충족** 을 설정해두었습니다.
- 이런 상황에서 **github actions를 활용하여 PR 발생시 매번 테스트를 수행**하도록 코드를 작성해두었습니다.
- 하지만 **멀티 모듈/레포지토리 환경**이었던 탓에 **하나의 모듈에 대한 수정이 발생하더라도 전체 모듈이 모두 테스트가 수행**되며 이로 인한 머지를 하기 전 **시간 지연 문제**가 발생하였습니다.

### 개선 방향 설정

- PR 에서의 변경사항을 추적해, 변경이 발생한 모듈만 테스트를 수행하도록 개선하고자 결정하고, 이를 아래와 같이 수행하였습니다.

# 개선 작업

### git diff 명령어 활용

- git diff 를 통해 변경이 발생한 모듈을 추적하였습니다.
- 깃헙 액션에서 제공하는 환경 설정값을 활용해 현재 커밋 기준으로 머지 될 브랜치와의 코드를 비교하여 변경을 추적하였습니다.
- 추가로 공통 모듈의 수정이 발생하는 경우에는 예외적으로 모든 모듈을 테스트 할 수 있도록 구성하였습니다.

```java
name: SonarQube
on:
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      modules: ${{ steps.set-modules.outputs.modules }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Detect changed modules
        id: set-modules
        run: |
          git fetch origin develop
          changed_files=$(git diff --name-only origin/develop...${{ github.sha }})
          changed_modules=$(echo "$changed_files" | cut -d/ -f1 | sort -u)
          
          if echo "$changed_modules" | grep -q '^common$'; then
            modules=$(find . -maxdepth 1 -type d ! -name '.' | \
              sed 's|^\./||' | \
              grep -Ev '^(\.git|\.github|gradle|ten-private)$' | \
              jq -R -s -c 'split("\n") | map(select(length > 0))')

            echo "modules=$modules" >> "$GITHUB_OUTPUT"
          else
            excluded_dirs="\.github|gradle|ten-private|common"
            pattern=$(find . -maxdepth 1 -type d ! -name '.' \
              | sed 's|^\./||' \
              | grep -vE "^($excluded_dirs)$" \
              | paste -sd'|' - \
              | awk '{ print "^(" $0 ")$" }')
          
            modules=$(echo "$changed_modules" | grep -E "$pattern" | jq -R -s -c 'split("\n") | map(select(length > 0))')
            echo "modules=$modules" >> "$GITHUB_OUTPUT"
          fi
```

### 깃헙 액션의 매트릭스 전략 활용

- 변경이 추적된 모듈의 이름을 기준으로 테스트를 수행하도록 하였습니다.
- 이 때, **깃헙 액션의 매트릭스 전략**을 활용하여, 변경된 모듈 목록을 기준으로 하나의 잡(PR 테스트)을 **병렬**적으로 수행하도록 하였습니다.

```java
  test:
    needs: detect-changes
    name: test
    runs-on: ubuntu-latest
    if: ${{ needs.detect-changes.outputs.modules != '[]' && needs.detect-changes.outputs.modules != '' }}
    strategy:
      matrix:
        module: ${{ fromJson(needs.detect-changes.outputs.modules) }}
      fail-fast: false
      
      ... 이하 생략...
```

### → 깃헙 액션 플로우

<img width="626" alt="스크린샷 2025-05-08 오전 12 03 34" src="https://github.com/user-attachments/assets/9ceb3fc5-530e-4d36-8574-05ca2057bc81" />


# 2차 문제 상황 발생

### 문제 발견

- **소나 큐브 클라우드** 를 활용하여 테스트 검증의 성공 여부를 확인하고 있었습니다.
- 이전 문제 상황 때, 개선 작업을 수행하며 **전체 기준으로 동작하던 소나큐브 클라우드를 모듈별로 동작하도록 함께 개선**하였습니다.
- 그러나 **여러 모듈이 한꺼번에 수정되어 테스트** 되는 경우, **마지막으로 끝난 테스트 잡을 기준으로만 결과를 보여주는 문제 상황이 발견**되었습니다.
    - 이에 테스트 커버리지를 달성하지 못하여 **실패 처리 되어야 하는 모듈 또한 성공으로 결과가 바뀌는 문제**가 발생하였습니다.

### 원인 분석

- 하나의 소나 큐브 클라우드 조직을 여러 모듈에 강제적으로 태스크로 설정하면서 발생한 문제인 것으로 추측하였습니다.
- **결국 소나 큐브 클라우드를 전체 프로젝트에 적용하는 방식으로** 돌아가야 한다는 결론에 도달하였습니다.

### 개선 방향 설정

- 여러 테스트 및 고민 끝에 **소나 큐브 태스크는 변경 모듈 전체에 일괄적으로 수행하되, 그 전에 각 모듈의 테스트 만 병렬적으로 수행하는 방식**으로 문제를 해결하고자 하였습니다.

# 2차 개선 작업

- 우선 병렬로 수행되는 테스트와 잡을 분리하여야 하고 깃헙 액션 잡 간에 파일 공유가 되지 않기에 **깃헙 액션에서 제공하는 파일 업로드/다운로드 기능을 활용하여 빌드 디렉토리를 다음 소나큐브 잡으로 전달**할 수 있도록 하였습니다.

```java
      - name: Upload build outputs
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: ${{ matrix.module }}
          path: ${{ matrix.module }}/
          
          ... 다운로드 코드 생략 ...
```

- 마지막 **소나 큐브 잡에서는 옵션 설정**을 통하여, **변경 감지 된 모듈 만을 처리**할 수 있도록 작업하였습니다.

```java
      - name: Test and analyze ${{ matrix.module }}
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # PR 정보를 가져오려면 필요합니다.
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          MODULES_JSON: ${{ needs.detect-changes.outputs.modules }}
        run: |
          MODULES=$(echo "$MODULES_JSON" | jq -r '.[]' | sed 's|$|/**|' | paste -sd "," -)

          ./gradlew sonar \
            -Dsonar.inclusions=$MODULES\
```

### → 깃헙 액션 플로우

<img width="713" alt="스크린샷 2025-05-08 오전 12 04 12" src="https://github.com/user-attachments/assets/46f6ae13-54a8-4a1b-88e3-c0f0661e863f" />


# 테스트 수행 시간 비교

### 기존 코드 테스트 수행시간

- 기존 ← 테스트 코드가 현재보다 적음
- **13분 44초**
<img width="714" alt="스크린샷 2025-05-08 오전 12 04 28" src="https://github.com/user-attachments/assets/e344e07a-dcfa-4326-bb64-3c6edf37d2d3" />



### 변경된 모듈 기준 테스트 수행시간

- 변경 감지된 모듈의 갯수에 따라 상이하나 확실하게 깃헙 액션 처리 속도가 빨라졌습니다.
<img width="300" src="https://github.com/user-attachments/assets/de9038ec-52c7-416e-ad79-8cf30c312912" />

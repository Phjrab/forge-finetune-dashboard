# forge-finetune-dashboard 브랜치 정리 · 2026-12-05

원격 브랜치는 `main`을 포함해 **5개에서 1개**로 줄었다. 시작 시점에 열린 PR은 0개였다. MediFlow 통합과 후속 UI 문서를 차례로 병합한 뒤 원격에 `main`만 남았고, 정리 대상 네 브랜치의 tip은 각각 `archive/` 태그로 보존했다. 보류 항목은 없다.

## 브랜치별 판정

최초 판정은 `git fetch --all --prune` 직후의 `origin/main`(`d9a4656`)을 기준으로 했다. 앞섬·뒤처짐은 해당 브랜치 관점의 커밋 수다.

| 브랜치 | 분류 | 조치 | 백업 태그 | 관련 PR | 근거 |
|---|---|---|---|---|---|
| `codex/real-gpu-training` | MERGED | 백업 후 삭제 | `archive/codex/real-gpu-training` | [#1](https://github.com/Phjrab/forge-finetune-dashboard/pull/1) | 앞섬 0, 뒤처짐 27. PR #1의 head와 동일한 `92f0f19`가 이미 main의 조상이었다. |
| `feature/local-finetune-dashboard` | MERGED | 백업 후 삭제 | `archive/feature/local-finetune-dashboard` | [#1](https://github.com/Phjrab/forge-finetune-dashboard/pull/1) | 앞섬 0, 뒤처짐 27. PR #1에서 병합한 `92f0f19`를 가리켰다. |
| `codex/mediflow-integration-20261115` | OPEN → MERGED | PR 병합 후 백업·삭제 | `archive/codex/mediflow-integration-20261115` | [#3](https://github.com/Phjrab/forge-finetune-dashboard/pull/3) | 앞섬 15, 뒤처짐 0. 읽기 전용 텔레메트리, 데이터셋 출처, 평가 조건과 Workbench 테스트를 포함한 19개 파일. tip `f92cd83`, 병합 커밋 `caf9782`. |
| `codex/ui-forge-training-workbench` | OPEN → MERGED | 최신 main 반영 후 PR 병합·백업·삭제 | `archive/codex/ui-forge-training-workbench` | [#2](https://github.com/Phjrab/forge-finetune-dashboard/pull/2), [#4](https://github.com/Phjrab/forge-finetune-dashboard/pull/4) | 앞섬 2, 뒤처짐 1. PR #2 이후 추가한 배포·Safari 검증 문서 3개. 원래 tip `74e98a4`에 PR #3의 main을 충돌 없이 병합해 `3ac6df7`로 백업했다. PR #4 병합 커밋은 `bb884c8`이다. |

## 검사 결과

- **PR #3과 #4** 각각 GitHub Actions의 `backend-and-script`와 `native-architectures`가 통과했다. 기본 Python 작업은 187개 중 184개를 통과했고, 선택 런타임이 필요한 3개는 별도 CPU 작업에서 실행해 아키텍처 테스트 5개 모두 통과했다. Python 컴파일, JavaScript 구문, 프런트엔드 DOM 테스트 57개, i18n·MediFlow 계약 검사도 통과했다. [PR #3 CI](https://github.com/Phjrab/forge-finetune-dashboard/actions/runs/47532802340) · [PR #4 CI](https://github.com/Phjrab/forge-finetune-dashboard/actions/runs/47533389753)
- **로컬 재검사**에서 PR #3의 handoff 테스트 2개는 macOS의 기본 임시 경로가 심볼릭 링크를 거쳐 처음에 실패했다. `TMPDIR`을 심볼릭 링크가 없는 절대경로로 지정한 뒤 동일한 Python 3.12 전체 테스트를 다시 실행해 184개 통과, 선택 런타임 3개 건너뜀을 확인했다. 저장소 코드는 수정하지 않았다.
- **UI 문서**의 상대 링크 8개가 유효했고, 배포 증빙 JSON의 자산 14개 모두 크기와 SHA-256이 당시 배포 커밋 `d9a4656`의 파일과 일치했다. PR #4에는 원래 문서 tip의 세 파일이 그대로 반영됐다. 이번 작업에서 운영 학습이나 배포를 실행하지 않았다.

## 원격 검증

각 브랜치에서 태그를 먼저 원격에 push해 SHA가 삭제 대상 tip과 일치하는지 확인했다. 삭제 직전에 해당 tip이 `main`의 조상이고 그 브랜치를 head 또는 base로 쓰는 열린 PR이 0개임을 재확인했다. 원격 tip이 검증한 SHA일 때만 삭제되도록 `--force-with-lease`를 삭제 대상 ref에 적용했다. 삭제 후 원격 브랜치 부재와 태그 SHA를 다시 확인했다.

네 브랜치 정리 직후 원격에는 `main`(`bb884c8`)만 있었고 열린 PR은 0개였다. 이 기록은 별도 [보고서 PR](https://github.com/Phjrab/forge-finetune-dashboard/pull/5)로 반영한다.

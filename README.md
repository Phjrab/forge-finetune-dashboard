# Forge Fine-tuning Dashboard

**Forge는 한국어·영어를 지원하는 로컬 LLM·VLM 실험 대시보드입니다.** Forge에서 데이터셋을 준비하고 단일 GPU 학습을 관리하거나, 별도 프로필로 실행해 외부 MediFlow 실험의 진행률과 평가 결과를 조회할 수 있습니다.

| 실행 모드 | 어디에 쓰나요? | 요구 사항 |
|---|---|---|
| 기본 Forge | JSONL 데이터 준비, 분할, 설정 사전 검사, 합성 데모 | Python 3.10 이상 표준 라이브러리 |
| Forge GPU 학습 | 로컬 모델의 LoRA·QLoRA 학습, 체크포인트, 평가 | NVIDIA CUDA GPU, 학습 패키지, 로컬 모델, `--enable-training` |
| MediFlow 조회 | 캠페인·실행별 계측, 평가 집계와 데이터셋 출처 확인 | Python 3.10 이상, 운영자가 허용한 계측 카탈로그, 별도 로컬 상태 DB |

## 빠른 시작

```bash
git clone https://github.com/Phjrab/forge-finetune-dashboard.git
cd forge-finetune-dashboard
python3 server.py
```

같은 컴퓨터에서 `http://127.0.0.1:8765`를 열고 로컬 관리자 설정을 마치세요. 이 모드에서는 모델을 설치하기 전에도 데이터셋 준비와 합성 데모를 사용할 수 있습니다. 서버는 터미널에서 Ctrl+C로 종료합니다. [최초 로그인과 비밀번호 변경](docs/lan-access.md)

## MediFlow 실험 조회

`TELEMETRY_ROOT`를 운영자가 허용한 계측 카탈로그의 절대 경로로 설정한 뒤 저장소 루트에서 실행하세요. 아래 명령은 Forge 기본 프로필과 별도의 디렉터리에 인증 DB와 읽기 위치를 보관합니다.

```bash
python3 server.py --backend mediflow --mediflow-root "${TELEMETRY_ROOT:?}" \
  --db data/mediflow-profile/state.sqlite3 --port 18765 --no-worker
```

`http://127.0.0.1:18765`에서 이 프로필의 로컬 관리자 설정을 마치면 캠페인·실행별 step, loss, 자원 사용량과 평가 결과를 볼 수 있습니다. 화면은 실측·과거 기록 복원·계산값을 구분하며, 측정값이 없으면 결측으로 표시합니다.

Forge는 승인된 manifest ID로 데이터셋 참조를 등록합니다. 원격 조회에는 보기 권한, 참조 등록에는 제어 권한과 CSRF 토큰이 필요합니다. 원문·이미지, 학습 실행·중지와 데이터 분할은 MediFlow에서 관리합니다. 운영 도입 전에는 실제 계측이 이어지는지와 평가 집계가 원본과 일치하는지 확인하세요. [데이터·API 계약](docs/mediflow-contract.md) · [MediFlow 운영 안내](docs/mediflow/OPERATIONS_KO.md)

## Forge 기능

- JSONL 데이터셋 검증·저장·재현 가능한 train/validation 분할
- VLM용 PNG/JPEG 이미지 업로드와 비공개 저장
- Hugging Face 모델 검색·제작사 아이콘·계열·LLM/VLM 표시, 모델 선택·다운로드
- 설정에서 Hugging Face 로그인 링크·읽기 토큰 연결 및 해제
- CUDA에서 LLM/VLM **LoRA와 4-bit NF4 QLoRA** 학습
- 단일 GPU FIFO 큐, 진행률·실제 손실·GPU 메모리·로그
- 체크포인트 저장 후 일시정지, optimizer/RNG 상태를 포함한 재개, 취소와 재시도
- 학습 전후 held-out assistant-token loss, perplexity와 실제 생성 응답
- 어댑터 가중치 ZIP 및 실험 JSON/CSV 다운로드
- 로그인·CSRF·LAN 보기/제어 권한, 직접 HTTPS 접속, 설정의 한국어/English 선택

**데모 실험도 남아 있습니다.** 실행 목록의 `Real GPU / 실제 GPU`와 `Demo / 데모` 표시를 확인하세요. 데모 손실·진행률·체크포인트는 합성이며 실제 GPU 학습과 별도로 동작합니다.

## 검증 모델 및 모델 선택

| 모델 | 종류 | 검증한 학습 | 검증 기록 |
|---|---|---|---|
| Qwen/Qwen2.5-0.5B-Instruct | LLM | LoRA / QLoRA | [GPU 결과](docs/training-validation.json) |
| HuggingFaceTB/SmolVLM-256M-Instruct | VLM | LoRA / QLoRA | [GPU 결과](docs/training-validation.json) |
| HuggingFaceTB/SmolLM2-135M-Instruct | LLM | LoRA | [Hub 모델 검증](docs/huggingface-validation.json) |
| google/flan-t5-small | LLM · 인코더·디코더 | LoRA / QLoRA | [구조별 검증](docs/architecture-validation.json) |
| facebook/bart-large-cnn | LLM · 인코더·디코더 | LoRA / QLoRA | [구조별 검증](docs/architecture-validation.json) |

Qwen과 SmolVLM은 기본 모델입니다. 나머지는 Hub에서 추가 다운로드해 실제 GPU 학습을 검증했습니다. **모델 → 검색**에서 전체 Hub 모델 저장소를 검색·선택하고 제작사, 모델 계열, LLM/VLM 또는 기타 작업 유형, 파라미터 수, 라이선스, 설치 여부를 확인할 수 있습니다. 제작사·계열·유형 필터, 그룹 표시, 페이지 추가 조회와 정확한 저장소 ID 조회를 제공합니다. 유형·계열은 모델 이름이 아닌 Hub 작업·아키텍처 메타데이터를 사용하며 정보가 없으면 미확인으로 표시합니다.

LLM은 디코더 전용 모델과 인코더·디코더 모델을 모두 지원합니다. **LLM 구조 → 인코더·디코더**로 T5·FLAN-T5·BART·mT5 같은 계열을 찾을 수 있습니다. 번역·요약 모델도 인코더·디코더 목록 또는 정확한 ID로 조회할 수 있습니다. 인코더에는 질문과 대화 이력, 디코더 정답에는 마지막 assistant 응답만 사용합니다. LoRA 대상과 저장·재개 경로도 모델 구조에 맞게 선택합니다.

선택과 학습 가능 여부는 구분합니다. 현재 Transformers가 원격 코드 없이 지원하는 LLM/VLM의 safetensors 모델을 다운로드한 후 학습할 수 있습니다. GGUF, GPTQ/AWQ 가중치, 기타 작업 모델과 지원하지 않는 아키텍처는 사유를 표시합니다. 모델별 processor·토크나이저와 VRAM은 워커에서 추가 확인하므로 검색 목록이 학습 성공을 보장하지 않습니다. VLM은 레코드당 이미지 한 장을 지원하며, 다중 GPU·별도 원격 워커는 지원하지 않습니다.

## 설치 · Ubuntu + NVIDIA CUDA GPU

검증 환경은 Ubuntu 24.04.5, Python 3.12.3, RTX 3060 12 GB, NVIDIA 드라이버 595.91.07, PyTorch 2.8.0+cu128입니다. 빠른 시작에서 복제한 저장소 루트에서 아래 명령을 실행하세요. 기본 서버를 실행 중이면 먼저 종료해 8765 포트를 비웁니다. [GPU 검증 기록](docs/validation.md) · [패키지 고정 버전](requirements-training.txt)

```bash
sudo apt-get install python3-venv
python3 -m venv .venv
.venv/bin/pip install torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cu128
.venv/bin/pip install -r requirements-training.txt
.venv/bin/python tools/download_models.py --root data/training/models
.venv/bin/python server.py --enable-training
```

CLI는 기본 모델 두 개를 준비합니다. 추가 모델은 대시보드에서 선택하고 **모델 다운로드**를 누릅니다. 다운로드 용량과 상태·취소를 표시하며 정확한 commit revision을 기록합니다. 학습 워커는 이후 **로컬 safetensors만** 읽으며 모델 다운로드와 원격 코드를 실행하지 않습니다. 인터넷 접속은 라이브러리 설치·Hub 검색·계정 연결·모델 다운로드 때 필요합니다. 설치된 모델의 GPU 학습은 로컬 파일만 사용합니다.

## Forge에서 첫 학습

1. 서버 PC에서 `http://127.0.0.1:8765`를 엽니다. 처음 사용하는 프로필은 로컬 관리자 계정으로 로그인해 고유한 강한 비밀번호로 변경합니다. [최초 로그인 안내](docs/lan-access.md)
2. 설정 → **표시 언어(Display language)**에서 한국어 또는 English를 선택합니다. 브라우저별로 저장됩니다.
3. **데이터셋**에서 JSONL을 검증·저장하고 train/validation을 분할합니다. 중복이 양쪽에 겹치면 원본을 정리해야 실제 학습을 시작할 수 있습니다.
4. VLM은 저장된 데이터셋 카드의 이미지 업로드에서 `images/파일이름.png`와 일치하는 PNG/JPEG를 올립니다.
5. **새 실험**에서 Dataset → Base model → Method → Hyperparameters → Review → Launch 순서로 설정합니다. 설치된 모델·저장된 분할을 고르고, 미설치 모델은 **모델**에서 검색·지원 여부·접근 조건을 확인한 뒤 다운로드합니다.
6. Review의 **설정 사전 검사(dry-run)**와 **실제 학습 검사**를 각각 확인하고 Launch에서 **실제 GPU 학습 시작**을 누릅니다. **데모만 큐에 추가**는 별도의 합성 실행입니다. 설정 변경 시 검사 결과는 다시 확인해야 합니다.
7. 왼쪽 explorer에서 실행을 선택하면 중앙 학습 곡선, 오른쪽 자원·읽기 전용 설정, 하단 **로그/체크포인트/평가/설정**이 같은 실행을 표시합니다. 저장 후 일시정지·재개·취소는 서버가 제공한 상태와 허용 조작을 따릅니다. 완료 후 평가 응답과 체크포인트를 확인합니다.

최대 스텝은 optimizer 업데이트 상한입니다. 데이터 수와 epochs로 계산한 업데이트가 먼저 끝나면 그 시점에 완료됩니다. Gradient accumulation은 마이크로 배치를 모아 한 번 업데이트합니다. 최종 assistant 응답 토큰만 학습 대상으로 사용하며, context를 넘는 입력은 조용히 잘라내지 않고 거부합니다.


## Hugging Face 계정 연결

설정의 Hugging Face 카드에서 **Hugging Face 로그인**으로 공식 웹사이트에 로그인하고 **읽기 토큰 발급**에서 `Read` 또는 필요한 저장소의 읽기 권한을 가진 토큰을 만듭니다. 토큰을 카드에 입력하고 **계정 연결**을 누르면 사용자 이름이 표시됩니다. 공식 OAuth 로그인이 아닌 개인 액세스 토큰 연결입니다. 공개 모델은 연결 없이 검색·다운로드할 수 있습니다. 접근 제한 모델은 해당 모델 페이지에서 이용 조건에 동의하거나 제작사의 접근 승인을 받아야 합니다.

토큰은 `data/huggingface/account.json`에 소유자만 읽을 수 있는 권한 `0600`으로 저장됩니다. 브라우저 저장소·API 응답·실험/다운로드 작업 기록에는 저장하지 않습니다. **계정 연결 해제**는 이 파일을 삭제하며, Hugging Face 토큰 자체를 폐기하려면 공식 토큰 설정에서 별도로 폐기합니다. 다운로드 중에는 먼저 취소해야 연결을 해제할 수 있습니다.

## 데이터와 저장 범위

Forge의 JSONL 업로드 한도는 UTF-8 텍스트 128 KiB, 데이터셋당 비어 있지 않은 1,000행, 저장된 데이터셋 50개입니다. LLM은 instruction/input/output 또는 messages 형식, VLM은 messages와 images 배열을 사용합니다. MediFlow 프로필에서는 외부 데이터셋의 manifest를 참조합니다. [샘플](docs/samples/) · [초보자 안내](docs/beginner-guide.md)

Forge는 PNG/JPEG 이미지를 파일당 2 MiB·16,777,216픽셀, 학습 스냅샷의 이미지 합계 128 MiB까지 허용하며 워커에서 최대 384×384로 축소합니다. 모델별 processor의 이미지 토큰 비용은 실제 context 검사에 포함합니다. 최대 batch 4, accumulation 32, LoRA rank 32, context 2048, epochs 20, max steps 2000입니다. 실제 VRAM 요구량은 설정과 이미지에 따라 달라지며 OOM일 때 오류로 종료합니다.

계정·JSONL은 기존 `data/` SQLite에, 모델·이미지·학습 상태·가중치는 `data/training/`에 저장됩니다. 재시도는 원래 작업의 데이터 snapshot과 최신 checkpoint를 보존합니다. 재시작으로 중단된 작업은 실패로 표시하고 사용자가 재시도할 수 있습니다. 체크포인트 ZIP은 adapter/tokenizer/processor와 설정이며 기본 모델 전체 가중치와 비공개 optimizer 파일은 포함하지 않습니다.

## HTTPS LAN 배포

기본 서버는 루프백에서만 접속할 수 있습니다. LAN에서 HTTPS로 사용하려면 로컬 최초 설정을 마친 뒤 서비스의 LAN 주소, 인증서와 키 경로를 지정하세요. [Ubuntu 배포 가이드](docs/deployment.md) · [LAN과 인증](docs/lan-access.md)

## Workbench UI

상단 ☀/☾ 버튼 또는 **설정 → 화면 표시 → 화면 모드**에서 화이트·다크 모드를 전환합니다. 선택은 브라우저에 저장되고 새로고침 후 복원됩니다. explorer·console·차트·입력폼 모두 모드를 적용합니다. [테마 검증 및 캡처](docs/ui-redesign/theme/README.md)를 참고하세요.

Experiments를 열면 실험 목록이 왼쪽 영역을 크게 사용합니다. **크게 보기 / 메뉴 보기** 버튼으로 목록과 탐색 메뉴를 전환하며, 실험 항목의 글자·여백과 모바일 선택칸도 넉넉하게 표시합니다.

선택한 실험이 작업 공간의 중심입니다. 오른쪽 inspector는 접을 수 있고 하단 console 높이를 조절할 수 있습니다. 모바일에서는 Run / Inspector / Console을 전환합니다. Datasets / Models / Experiments / Artifacts / Compare / Environment / Access settings에서 기존 기능에 접근합니다.

실측 GPU 값, 예상 VRAM, 합성 Demo loss와 UI fixture 값은 출처를 구분합니다. 결측 loss는 0으로 바꾸지 않으며 차트는 원본 optimizer step을 표시합니다. GPU 정보는 서버 전체 자원으로 실행마다 독립 측정한 값이 아닙니다.

2026-10-07 Workbench UI의 전후 캡처와 Safari 배포 검증 기록을 볼 수 있습니다. 같은 화면에 합성 데이터를 띄우려면 18765 포트를 비운 뒤 `python3 tools/ui_fixture_server.py --port 18765`를 실행하세요. [UI 최종 보고서](docs/ui-redesign/FINAL_REPORT.md) · [배포·롤백 기록](docs/ui-redesign/PRODUCTION_DEPLOYMENT.md)

## 검증

2026-10-04 RTX 3060에서 네 가지 실제 GPU 경로를 각각 10 optimizer steps 실행했습니다.

| 경로 | 학습 전 검증 손실 | 학습 후 검증 손실 |
|---|---:|---:|
| LLM LoRA | 3.8124 | 2.5632 |
| LLM QLoRA | 3.7137 | 2.3686 |
| VLM LoRA | 3.9072 | 3.5259 |
| VLM QLoRA | 3.6372 | 3.2435 |

이 수치는 작은 **합성 데이터로 학습 파이프라인을 점검한 결과**입니다. 같은 검증에서 LLM 체크포인트 재개와 어댑터 ZIP도 확인했습니다. [측정 결과 JSON](docs/training-validation.json) · [검증 범위](docs/validation.md)

CPU에서 기존 검사를 실행하려면 Python 3.10 이상과 Node.js가 필요합니다. CI는 Python 3.12와 Node.js 22를 사용하며, 선택 의존성이 필요한 모델 검사는 별도 CPU 작업에서 실행합니다. macOS에서 handoff 테스트가 임시 경로의 심볼릭 링크를 거부하면 `TMPDIR`에 심볼릭 링크가 없는 쓰기 가능한 절대 경로를 지정하세요. [CI 구성](.github/workflows/test.yml)

```bash
python3 -m unittest discover -s tests -v
node tests/test_frontend.js
node tests/test_i18n.js
node tests/test_mediflow.js
```

저장소에 포함된 HTML은 다운로드해 열 수 있는 합성 데이터 미리보기입니다. 현재 빌드 도구로 다시 생성하면 `/mediflow.js` 경로를 참조하므로 최신 화면은 로컬 서버에서 확인하세요. [저장된 오프라인 미리보기](docs/offline-preview.html)

## 저장소 구조와 브랜치

| 경로 | 역할 |
|---|---|
| `server.py`, `auth.py` | HTTP 서버, 로그인과 접근 권한 |
| `workspace.py`, `simulator.py` | 데이터셋 준비, 설정 검토, 합성 데모 |
| `training.py`, `train_worker.py`, `architectures.py` | Forge GPU 큐, 학습·평가, 아키텍처별 모델 처리 |
| `mediflow.py` | 외부 계측 읽기, 데이터셋 참조, SQLite 읽기 위치 관리 |
| `static/`, `tools/`, `tests/`, `docs/` | Workbench 웹 UI, 보조 도구, 자동 검사, 운영·검증 기록 |

장기 브랜치는 `main`입니다. 작업 브랜치는 최신 `main`에서 만들고, 기존 CI를 통과한 PR로 병합합니다. 정리한 브랜치의 tip은 `archive/` 태그에서 확인할 수 있습니다. [브랜치 정리 기록](docs/maintenance/branch-cleanup-20261205.md)

## 개발과 보안

[학습 워커/API](docs/adapter-contract.md), [데이터/준비 API](docs/workspace-api.md), [보안 범위](docs/security.md)를 참고하세요. 데이터 준비 dry-run은 휴리스틱 검사이며 GPU 프로세스를 실행하지 않습니다. 실제 학습 사전 검사와 실행 API는 별개입니다.

공개 저장소에 비밀번호·토큰·인증서/개인 키·실제 데이터·모델 가중치·런타임 DB·비공개 워커 로그를 커밋하지 마세요. 프로젝트 브랜드는 **Forge Fine-tuning Dashboard**, 저장소는 **forge-finetune-dashboard**입니다.

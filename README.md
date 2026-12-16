# gecx-samples

Google Cloud **Gemini Enterprise for Customer Experience (GE for CX / GECX)** — CX Agent Studio (CXAS / CES) 및 Agent Assist 관련 공개 가이드·샘플·레퍼런스 구현을 하나로 모은 Public 저장소입니다.

각 하위 모듈은 독립적인 문서 또는 프로젝트(자체 `README.md`, `Dockerfile`, 의존성 파일, `scripts/`)로 구성되어 있으므로, 실행·배포 시 해당 모듈 디렉토리로 이동해 진행하세요.

## 폴더 네이밍 규칙

- **1·2단계 (카테고리·모듈):** `NN-lowercase-kebab-case` (예: `01-guides/01-custom-voice`)
- **모듈 내부 공통 폴더:** `README.md`, `docs/`, `assets/`(또는 `docs/assets/`) (실행 코드 폴더인 `src/`, `bff/`, `web/`, `scripts/`, `tests/` 등은 각 프로젝트 구조 유지)

## 디렉토리 구조

```text
gecx-samples/
├── 01-guides/
│   ├── 01-custom-voice/               # CXAS Custom Voice 생성 및 온보딩 가이드
│   ├── 02-scrapi-lab/                 # cxas-scrapi & Claude Code 실무 가이드
│   ├── 03-agent-patterns/             # LLM 기반 자동 변수 추출 및 동적 컨텍스트 확장
│   └── 04-agent-assist-companion/     # Agent Assist Companion Agent 설정·운영 가이드
├── 02-streaming/
│   ├── 01-realtime-text/              # 실시간 텍스트 스트리밍(SSE) 웹 콘솔
│   └── 02-realtime-voice/             # 실시간 음성 스트리밍(BidiRunSession) 웹 콘솔
└── 03-samples/
    ├── 01-datastore-image-search/     # Data Store Layout Parser 연동 및 Cloud Run 우회 배포
    └── 02-purifier-billing-kit/       # 렌탈 요금 분석 에이전트 POC Kit
```

## 모듈 목록

| 분류 | 경로 | 요약 |
| :--- | :--- | :--- |
| Guides | [01-guides/01-custom-voice](./01-guides/01-custom-voice) | CX Agent Studio Custom Voice 생성 및 온보딩 단계별 가이드 |
| Guides | [01-guides/02-scrapi-lab](./01-guides/02-scrapi-lab) | `cxas-scrapi` & Claude Code 실무 기술 가이드 및 스크린샷 |
| Guides | [01-guides/03-agent-patterns](./01-guides/03-agent-patterns) | 키워드 하드코딩 없는 100% LLM 기반 자동 변수 추출 및 서브 에이전트 컨텍스트 확장 패턴 |
| Guides | [01-guides/04-agent-assist-companion](./01-guides/04-agent-assist-companion) | CXAS 도구 기반 Agent Assist Companion Agent 설정·운영 가이드 (가상 브랜드 PureCare) |
| Streaming | [02-streaming/01-realtime-text](./02-streaming/01-realtime-text) | FastAPI BFF + React SSE 실시간 텍스트 토큰 스트리밍 웹 콘솔 |
| Streaming | [02-streaming/02-realtime-voice](./02-streaming/02-realtime-voice) | `BidiRunSession` 기반 실시간 양방향 음성 스트리밍(API Gateway + Cloud Run BFF + React) |
| Samples | [03-samples/01-datastore-image-search](./03-samples/01-datastore-image-search) | CXAS Data Store Layout Parser 연동 문제 및 Cloud Run 우회 배포 가이드 |
| Samples | [03-samples/02-purifier-billing-kit](./03-samples/02-purifier-billing-kit) | 정수기 렌탈 요금 분석 생성형 AI 에이전트 POC Kit (도구, 인스트럭션, 모의 요금 API) |

## 참고 사항

- 각 모듈의 라이선스 및 설정 요구사항은 하위 디렉토리의 개별 `README.md`를 따릅니다.
- 로컬 환경 변수(`.env`), 인증서, 키 파일은 루트 [`.gitignore`](./.gitignore)에서 제외됩니다.

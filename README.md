# gecx-samples

Google Cloud **Gemini Enterprise for Customer Experience (GE for CX / GECX)** — CX Agent Studio (CXAS / CES) 및 Agent Assist 관련 공개 가이드·샘플·레퍼런스 구현을 하나로 모은 Public 저장소입니다.

각 하위 디렉토리는 독립적인 문서 또는 프로젝트(자체 `README.md` / `readme.md`, `Dockerfile`, 의존성 파일, `scripts/`)로 구성되어 있으므로, 실행·배포 시 해당 모듈 디렉토리로 이동해 진행하세요.

## 디렉토리 구조

```text
gecx-samples/
├── guides/
│   ├── cxas-custom-voice/      # CXAS Custom Voice 생성 및 온보딩 가이드
│   ├── scrapi-lab/             # cxas-scrapi & Claude Code 실무 가이드
│   ├── agent-patterns/         # LLM 기반 자동 변수 추출 및 동적 컨텍스트 확장
│   └── aa-companion-agent/     # Agent Assist Companion Agent 설정·운영 가이드
├── streaming/
│   ├── realtime-voice/         # 실시간 음성 스트리밍(BidiRunSession) 웹 콘솔
│   └── realtime-text/          # 실시간 텍스트 스트리밍(SSE) 웹 콘솔
└── samples/
    ├── ds-image-search/        # Data Store Layout Parser 연동 및 Cloud Run 우회 배포
    └── purifier-billing-kit/   # 렌탈 요금 분석 에이전트 POC Kit
```

## 모듈 목록

| 분류 | 경로 | 요약 |
| :--- | :--- | :--- |
| Guides | [guides/cxas-custom-voice](./guides/cxas-custom-voice) | CX Agent Studio Custom Voice 생성 및 온보딩 단계별 가이드 |
| Guides | [guides/scrapi-lab](./guides/scrapi-lab) | `cxas-scrapi` & Claude Code 실무 기술 가이드 및 스크린샷 |
| Guides | [guides/agent-patterns](./guides/agent-patterns) | 키워드 하드코딩 없는 100% LLM 기반 자동 변수 추출 및 서브 에이전트 컨텍스트 확장 패턴 |
| Guides | [guides/aa-companion-agent](./guides/aa-companion-agent) | CXAS 도구 기반 Agent Assist Companion Agent 설정·운영 가이드 (가상 브랜드 PureCare) |
| Streaming | [streaming/realtime-voice](./streaming/realtime-voice) | `BidiRunSession` 기반 실시간 양방향 음성 스트리밍(API Gateway + Cloud Run BFF + React) |
| Streaming | [streaming/realtime-text](./streaming/realtime-text) | FastAPI BFF + React SSE 실시간 텍스트 토큰 스트리밍 웹 콘솔 |
| Samples | [samples/ds-image-search](./samples/ds-image-search) | CXAS Data Store Layout Parser 연동 문제 및 Cloud Run 우회 배포 가이드 |
| Samples | [samples/purifier-billing-kit](./samples/purifier-billing-kit) | 정수기 렌탈 요금 분석 생성형 AI 에이전트 POC Kit (도구, 인스트럭션, 모의 요금 API) |

## 참고 사항

- 각 모듈의 라이선스 및 설정 요구사항은 하위 디렉토리의 개별 `README.md` / `readme.md`를 따릅니다.
- 로컬 환경 변수(`.env`), 인증서, 키 파일은 루트 [`.gitignore`](./.gitignore)에서 제외됩니다.

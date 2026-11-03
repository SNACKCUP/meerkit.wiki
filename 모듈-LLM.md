# 핵심 모듈: LLM — AI 호출 (`llm`)

> OpenAI 같은 AI 모델을 부르는 공통 모듈입니다. 모델·공급자는 `.env`로 바꾸고, 서비스 코드는 공급자 패키지를 직접 쓰지 않습니다.

## 1. 한 줄 요약

**"모델 얻기, 프롬프트 읽기, 정해진 형태로 답 받기"만 제공하고, 체인과 프롬프트 파일은 각 서비스가 가진다.**

## 2. 서비스가 쓰는 함수

```python
from app.llm import invoke_structured, load_prompt, chat_once, get_chat_model
```

| 함수 | 용도 |
|---|---|
| `load_prompt(path)` | 마크다운 프롬프트(`## system` / `## user`)를 `ChatPromptTemplate`으로 읽음 |
| `invoke_structured(...)` | **Pydantic 스키마**로 답을 받음 (형식이 다르면 재시도) |
| `chat_once(message, api_key=, model_name=, provider=)` | 한 번 묻고 한 번 답 받기 (대화 기록 없음). 데모·간단한 기능용 |
| `get_chat_model()` / `override_chat_model()` | 설정값으로 모델 생성 / 테스트용 교체 |

서비스 코드에서 `openai` 등 공급자 패키지를 **직접 import 하지 않습니다.** 공급자를 바꿔도 기능 코드는 그대로입니다.

## 3. 정해진 형태로 답 받기

```mermaid
flowchart TD
    A["입력 문자열 합이<br/>LLM_MAX_INPUT_CHARS 초과?"] -->|"예"| E1["413 LLM_INPUT_TOO_LONG<br/>(호출하지 않음)"]
    A -->|"아니오"| B["모델 호출<br/>(with_structured_output)"]
    B --> C{"응답이 스키마와 맞나?"}
    C -->|"예"| OK["Pydantic 객체 반환"]
    C -->|"아니오"| D{"재시도 남았나?<br/>(LLM_OUTPUT_RETRIES, 기본 1)"}
    D -->|"예"| B
    D -->|"아니오"| E2["502 LLM_BAD_OUTPUT"]
```

## 4. 오류 코드

공급자 오류를 사용자에게 보여 줄 문구로 바꿉니다. 응답은 공통 형식 `{detail, code, request_id}`이고, **키와 공급자 원문 메시지는 넣지 않습니다.**

| 상황 | 상태 | `code` |
|---|---|---|
| 키 없음·미설정 | 503 | `LLM_NOT_CONFIGURED` |
| 키 인증 실패 | 503 | `LLM_AUTH_FAILED` |
| 시간 초과 | 504 | `LLM_TIMEOUT` |
| 호출 한도 / 쿼터 | 429 | `LLM_RATE_LIMITED` / `LLM_QUOTA_EXCEEDED` |
| 입력이 너무 김 | 413 | `LLM_INPUT_TOO_LONG` |
| 응답 형식 불일치 | 502 | `LLM_BAD_OUTPUT` |
| 그 밖 | 502 | `LLM_PROVIDER_ERROR` |

사용자가 **자기 키**를 넣어 부른 경우(`chat_once`)에는 키 오류·한도 초과를 "내 키 문제"라고 알려 줍니다.

## 5. 설정

| 변수 | 기본값 | 설명 |
|---|---|---|
| `LLM_PROVIDER` | `openai` | `openai` / `fake`(키 없이 예시 응답, 로컬·테스트 전용) |
| `LLM_MODEL` | `gpt-4o-mini` | 모델 이름 |
| `OPENAI_API_KEY` | (비어 있음) | 서버 키. 비어 있어도 서버는 시작하고 LLM 기능만 503 |
| `LLM_TEMPERATURE` | 0.2 | |
| `LLM_TIMEOUT_SECONDS` | 60 | 호출 1번의 시간 제한 |
| `LLM_MAX_RETRIES` | 2 | 공급자 SDK의 재시도(네트워크·일시 오류) |
| `LLM_OUTPUT_RETRIES` | 1 | 응답 형식이 다를 때 다시 묻는 횟수 |
| `LLM_MAX_INPUT_CHARS` | 20000 | 입력 글자 수 상한 (비용 폭주·시간 초과 방지) |

- `LLM_PROVIDER=fake`는 **운영에서 시작을 막습니다.**
- 다른 공급자 추가(예: Anthropic): `uv add langchain-anthropic` → `.env`에 `LLM_PROVIDER=anthropic`, `LLM_MODEL`, `ANTHROPIC_API_KEY` → `llm/config.py`에 키 필드, `llm/client.py`의 `_api_key()`에 분기 추가. 기능 코드는 바꾸지 않습니다.

## 6. 로그와 개인정보

`app.llm.structured` 로그에는 **공급자·모델·소요 시간·결과·오류 코드만** 남깁니다. 프롬프트·응답 내용·토큰 사용량은 남기지 않습니다. 사용량 기록과 한도 관리는 현재 범위 밖입니다(`llm/`은 사용량 기록과 연결하지 않음).

## 7. 기본 제공 예시: AI 체험 (`features/llm_demo`)

웰컴 페이지의 "AI 체험"입니다. 서비스 코드 자리(`features/`)에 들어 있는 **예시 기능**이라 필요 없으면 지울 수 있습니다.

| 항목 | 내용 |
|---|---|
| API | `POST /api/llm/chat` — 로그인 필요 |
| 키 | 사용자가 자기 API 키를 **요청 헤더 `X-LLM-API-Key`** 로 보냄. 서버는 **저장하지 않고 로그에도 남기지 않음** |
| 응답 | 답변 텍스트, 모델 이름, 토큰 사용량(화면 표시용으로만 응답에 담음) |
| 프론트 | `LlmPlayground`, `ApiKeyInput`, `api-key-settings`(공급자별 여러 키, 실패 시 다음 키로 넘기는 `failoverApiKeys`), 내 정보의 "API 키" 탭 |
| 끄기 | `meerkit.config.ts`의 `ai.playground: false` |

삭제 방법은 [개발 가이드](개발-가이드)의 "예시 기능 지우기"를 보세요.

## 8. 테스트

- `fake_llm` 픽스처(또는 FastAPI `dependency_overrides[get_chat_model]`)로 가짜 모델을 끼워서 **CI에 키가 필요 없습니다.**
- 로컬에서 키 없이 화면을 만들 때는 `LLM_PROVIDER=fake`(스키마 모양의 예시 값).

## 9. 서비스에서 LLM 기능 추가 순서 (요약)

1. 서비스 폴더에 프롬프트 마크다운(`prompts/*.md`)을 둡니다 (`## system`, `## user`).
2. `service.py`에서 `load_prompt`와 `invoke_structured`로 호출하고 응답 스키마를 Pydantic으로 정의합니다.
3. 오류는 따로 처리하지 않아도 전역 핸들러가 `LLMError`를 공통 형식으로 바꿉니다.
4. 테스트는 `fake_llm`으로 작성합니다.

## 관련 문서

[개발 가이드](개발-가이드) · [환경 변수](레퍼런스-환경변수) · [공식 설명서 AI Prompt Input](https://meerkit.dev/docs/ai-prompt-input)

# Adapters — image2 어댑터 작성 가이드

`shorts-render-skill`은 이미지 생성을 단일 추상 함수 `image2_adapter.generate(...)`로만 호출한다. 실제 백엔드(어떤 모델, 어떤 서버, 어떤 인증)는 어댑터 모듈로 분리되어 있어 사용자 환경에 맞춰 갈아끼울 수 있다.

이 디렉토리는 어댑터 **사양 문서**를 모은다. 실제 구현 코드는 `scripts/adapters/<adapter_id>.py` (Phase 2).

## 인터페이스 (필수)

```text
image2_adapter.generate({
  prompt:          str,    # 영문 프롬프트
  negative_prompt: str,    # 영문 negative prompt
  aspect:          "9:16", # 영상 비율 — 어댑터가 가까운 size로 매핑
  quality:         "medium" | "high",
  format:          "png",
  count:           int     # 보통 1
}) -> {
  image_path:  str,   # 생성된 PNG 절대 경로 (로컬 파일시스템)
  source:      str,   # 어댑터 식별자 (= 파일명에서 .md 뺀 것)
  request_id:  str,   # 재현/감사용
  meta:        dict   # 모델명·usage·타임스탬프 등 자유 필드
}
```

**규약:**
- 어댑터 내부에서 여러 후보를 배치 생성하더라도, 반환은 PNG 1장의 로컬 경로
- 임시 파일은 어댑터가 자체 관리. 호출자는 반환된 경로의 파일을 복사해 갈 뿐
- 인증 정보(토큰, 쿠키, 비밀번호)는 어댑터 내부에서 환경변수로만 읽음 — 인터페이스 인자로 노출 금지
- 실패 시 예외 발생 (호출자가 catch해서 다음 어댑터로 폴백)

## 환경변수 명명 규칙

```text
RENDER_IMAGE2_ADAPTERS         어댑터 우선순위 (쉼표 구분 ID 리스트)
RENDER_IMAGE2_TIMEOUT_SEC      공통 타임아웃 (기본 60)

IMAGE2_<ID>_*                  어댑터별 변수. 예:
  IMAGE2_LOCAL_ENDPOINT
  IMAGE2_LOCAL_AUTH
  IMAGE2_LOCAL_AUTH_VALUE
```

`IMAGE2_<ID>_*` 필수 변수가 비어 있으면 어댑터는 **자동 스킵**, 호출자는 즉시 다음 우선순위로 폴백.

## 표준 어댑터 ID

본 레포가 사양을 제공하는 어댑터:

| ID | 사양 문서 | 역할 |
|---|---|---|
| `studio_local` | [studio_local.md](./studio_local.md) | 같은 LAN/머신에 호스팅한 image2 HTTP 게이트 |
| `studio_remote` | [studio_remote.md](./studio_remote.md) | 외부 HTTPS image2 엔드포인트 |
| `codex_cli` | [codex_cli.md](./codex_cli.md) | 로컬 `codex` CLI 호출 — 항상 사용 가능한 폴백 |

기본 폴백 체인: `studio_local → studio_remote → codex_cli`

## 새 어댑터 추가하는 법

1. `adapters/<my_adapter>.md` 작성 — 본 문서 §"사양 문서 템플릿" 참조
2. (선택) `scripts/adapters/<my_adapter>.py` 구현체 작성 — 인터페이스 시그니처 충족
3. `RENDER_IMAGE2_ADAPTERS=...,my_adapter,...`로 폴백 체인에 편입
4. (선택) PR로 본 레포에 등록 — 다른 사용자도 같은 어댑터 사용 가능

## 사양 문서 템플릿

각 `adapters/<id>.md`는 다음 섹션을 갖는다:

```text
# <id> 어댑터

## 무엇을 호출하나
(백엔드 정체 / 모델 / 호스팅 위치)

## 필수 환경변수
| 변수 | 용도 | 예시 |
|---|---|---|

## 인증 흐름
(어떻게 토큰/쿠키/세션을 획득하는지)

## 요청 매핑
어떻게 인터페이스 인자를 백엔드 API body로 매핑하는지

## 응답 처리
백엔드 응답에서 어떻게 image_path를 추출하는지 (배치 → 단일 선택 포함)

## 한계 / 알려진 이슈
(레이트 리밋, 타임아웃 권장값, 모델 특성 등)

## 자체 health check
어댑터가 시작 전에 호출할 수 있는 ping 엔드포인트 (있다면)
```

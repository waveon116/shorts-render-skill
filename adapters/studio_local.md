# studio_local 어댑터

사용자가 **같은 머신 또는 같은 LAN에 호스팅한 image2 HTTP 게이트**를 호출하는 어댑터.

전형적 사용 예: 로컬 Mac mini / 워크스테이션에 image2 호환 서버를 띄워두고, 그 서버에 인증 게이트(쿠키 또는 bearer)를 씌운 형태.

## 무엇을 호출하나

HTTP `POST <endpoint>` — 사용자 환경의 image2 호환 서버.

본 사양은 특정 서버 구현체에 묶이지 않는다. 다음 두 조건을 만족하면 어떤 서버든 어댑터로 wrap 가능:
- HTTP POST로 prompt + negative_prompt를 받음
- PNG 이미지 또는 이미지 URL을 응답으로 돌려줌

## 필수 환경변수

| 변수 | 용도 | 예시 |
|---|---|---|
| `IMAGE2_LOCAL_ENDPOINT` | 호출 URL | `http://127.0.0.1:PORT/api/images/generate` |
| `IMAGE2_LOCAL_AUTH` | 인증 방식 | `cookie` / `bearer` / `none` |
| `IMAGE2_LOCAL_AUTH_VALUE` | 인증 토큰 | 쿠키 값 / Bearer 토큰 (또는 OS 키체인 핸들) |
| `IMAGE2_LOCAL_MODEL` (선택) | 모델 ID | 백엔드별 자유 (없으면 백엔드 기본값) |

`IMAGE2_LOCAL_ENDPOINT`가 비어 있으면 어댑터 **자동 스킵**.

## 인증 흐름

### cookie 방식

사용자가 사전에 게이트에 로그인해서 세션 쿠키를 추출한 뒤 `IMAGE2_LOCAL_AUTH_VALUE`에 저장. 어댑터는 매 호출마다:

```text
Cookie: <cookie_name>=<IMAGE2_LOCAL_AUTH_VALUE>
```

쿠키 만료(보통 30일) 시 401 응답 → 어댑터 폴백 트리거. 사용자는 게이트에 재로그인하고 env 갱신.

### bearer 방식

```text
Authorization: Bearer <IMAGE2_LOCAL_AUTH_VALUE>
```

### none 방식

인증 없음 (신뢰된 LAN). 헤더 추가하지 않음.

## 요청 매핑

```text
POST $IMAGE2_LOCAL_ENDPOINT
Content-Type: application/json
<인증 헤더>

{
  "prompt":          <인터페이스 인자 prompt>,
  "negative_prompt": <인터페이스 인자 negative_prompt>,
  "size":            <aspect 매핑 결과>,
  "quality":         <인터페이스 인자 quality>,
  "format":          "png",
  "n":               <인터페이스 인자 count>,
  "model":           <IMAGE2_LOCAL_MODEL 또는 백엔드 기본값>
}
```

**aspect → size 매핑 (어댑터 책임):**
- `"9:16"` → 백엔드가 지원하는 가장 가까운 세로 사이즈 (예: `"1024x1792"`)

## 응답 처리

백엔드 응답 형태에 따라 분기:

**A) JSON 배열 + 이미지 URL**
```json
{ "images": [{ "url": "http://..." }, ...] }
```
→ URL을 다운로드, idx 0 (또는 어댑터 설정값) 선택, 로컬 임시 경로 반환.

**B) JSON + base64**
```json
{ "images": [{ "b64": "..." }, ...] }
```
→ base64 디코딩 후 로컬 PNG로 저장.

**C) PNG 바이너리 직접**
→ stream을 임시 파일로 저장.

`request_id`는 백엔드 응답의 `request_id` / `id` / `requestId` 등 자유 매핑. 없으면 어댑터가 `local_<ts>_<rand>`로 생성.

`meta` 필드에 백엔드의 model / usage / created_at 등 자유 보관.

## 한계 / 알려진 이슈

- 게이트 다운 시 어댑터 즉시 폴백 (다음 어댑터로). 게이트 재기동은 사용자 책임.
- 쿠키 만료 30일은 백엔드 의존. 어댑터는 401만 받아도 폴백.
- 로컬 디스크 권한 / 디스크 풀 — 백엔드가 자체 보관하는 경우 사용자 환경 점검 필요.

## 자체 health check

```bash
curl -fsS "$IMAGE2_LOCAL_ENDPOINT" -o /dev/null -w "%{http_code}\n"
# 401 또는 200 = 라우트 살아있음
# Connection refused / timeout = 백엔드 다운 → 어댑터 스킵
```

## 권장 폴백 위치

`RENDER_IMAGE2_ADAPTERS`의 **1차**. 로컬에 호스팅된 어댑터는 네트워크 RTT가 0에 가깝고 외부 인증을 우회할 수 있어 가장 빠른 옵션.

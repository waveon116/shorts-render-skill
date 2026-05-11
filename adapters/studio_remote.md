# studio_remote 어댑터

`studio_local`과 동일한 인터페이스의 어댑터지만, **외부 HTTPS 엔드포인트**를 호출한다. 사용자가 자기 image2 서버를 인터넷에 노출했거나, 다른 호스팅된 image2 호환 서비스를 사용할 때.

## 무엇을 호출하나

HTTPS `POST <endpoint>` — 외부에 호스팅된 image2 호환 서버. CDN/리버스 프록시(Cloudflare 등) 뒤에 있을 수 있음.

## 필수 환경변수

| 변수 | 용도 | 예시 |
|---|---|---|
| `IMAGE2_REMOTE_ENDPOINT` | 호출 URL | `https://your-studio.example.com/api/images/generate` |
| `IMAGE2_REMOTE_AUTH` | 인증 방식 | `cookie` / `bearer` / `none` |
| `IMAGE2_REMOTE_AUTH_VALUE` | 인증 토큰 | 쿠키 값 또는 Bearer 토큰 |
| `IMAGE2_REMOTE_MODEL` (선택) | 모델 ID | 백엔드별 자유 |

비어 있으면 어댑터 **자동 스킵**.

## 인증 / 요청 / 응답 매핑

`studio_local`과 동일. 단, 다음 차이:

- **응답 시간**: CDN 캐시·네트워크 RTT로 +0.5~2초 추가
- **재시도 정책**: 일시적 5xx에 대해 1회 자동 재시도 권장 (지연 1~3초)
- **TLS**: HTTPS만 허용. HTTP는 받지 않음
- **쿠키 도메인**: 같은 게이트 구조라면 `studio_local`과 쿠키 재사용 가능 (백엔드가 같은 시스템이면)

## 한계 / 알려진 이슈

- 외부 의존성: 인터넷 / CDN / DNS 모두 정상이어야 동작
- 레이트 리밋: 외부 서비스 정책에 종속
- 비용: 외부 호스팅이면 호출당 과금 가능 (사용자 환경 의존)

## 자체 health check

```bash
curl -fsSI "$IMAGE2_REMOTE_ENDPOINT" | head -1
```

또는 게이트가 `/healthz` 같은 무인증 헬스 엔드포인트를 제공한다면 그것 사용.

## 권장 폴백 위치

`RENDER_IMAGE2_ADAPTERS`의 **2차**. 로컬이 다운됐을 때 또는 사용자가 휴대용 환경(노트북, 외부 네트워크)에서 작업할 때 자연스럽게 폴백.

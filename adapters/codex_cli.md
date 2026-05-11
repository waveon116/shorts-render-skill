# codex_cli 어댑터

`shorts-render-skill`의 **항상 사용 가능한 폴백 어댑터**. 로컬에 설치된 `codex` CLI를 호출해 이미지를 생성한다.

다른 어댑터(`studio_local`, `studio_remote`)가 모두 자동 스킵되거나 실패해도 이 어댑터로 떨어질 수 있도록, 폴백 체인의 마지막에 배치하는 것이 권장 구성.

## 무엇을 호출하나

로컬 `codex` CLI (`codex` 명령어). CLI 내부적으로 모델 호출은 OAuth 인증된 사용자 계정 한도 내에서 처리. 모델 ID는 CLI 기본값 또는 사용자 환경 설정.

## 필수 환경변수

```text
(없음)
```

`codex` CLI가 PATH에 있고 한 번이라도 OAuth 인증을 완료한 상태이면 자동 동작. 인증은 보통:

```bash
codex login   # 또는 codex auth
```

CLI 자체의 인증 흐름을 따른다.

## 인증 흐름

CLI에 위임. 어댑터는 `codex --version` 호출 성공만 확인하고 인증 점검은 첫 `generate` 호출 시 위임.

## 요청 매핑

CLI 호출 형태 (Phase 2 구현 시 확정):

```bash
codex image \
  --prompt "$PROMPT" \
  --negative "$NEGATIVE_PROMPT" \
  --size 1024x1792 \
  --format png \
  --output /tmp/shorts-render/cut_NN.png
```

`aspect: "9:16"`은 `--size 1024x1792`로 매핑 (또는 CLI 지원 size 중 가장 가까운 값).

## 응답 처리

CLI는 보통 단일 파일을 stdout 또는 `--output` 인자에 명시한 경로로 저장. 어댑터는 그 경로를 그대로 반환.

`meta` 필드에 CLI 버전 / 모델 식별자 / 토큰 사용량(가능하면) 기록.

## 한계 / 알려진 이슈

- CLI 호출 오버헤드: 첫 호출 시 OAuth 토큰 갱신으로 +3~5초 가능
- 모델 선택권 제한: CLI 기본 모델을 따름. 모델 변경은 CLI 설정으로
- 레이트 리밋: 사용자 계정 한도에 종속

## 자체 health check

```bash
codex --version
```

비-제로 종료 코드 = 어댑터 자동 스킵.

## 권장 폴백 위치

`RENDER_IMAGE2_ADAPTERS`의 **마지막**.

이 어댑터는 외부 HTTP 의존성이 없어 가장 강건한 폴백이지만, 응답 시간·모델 제어성이 가장 떨어지므로 1차로 두진 않음. 안정성 최후 보루로 사용.

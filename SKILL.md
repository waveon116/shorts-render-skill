---
name: shorts-render-skill
description: 9:16 세로 쇼츠 영상(1080×1920 MP4)을 컷표·대본·이미지 프롬프트로부터 자동 생성한다. 사용자가 "쇼츠 렌더", "MP4 만들어줘", "컷표를 영상으로", "9:16 영상", "/render <slug>", "HyperFrames로 영상 만들어", "이 v1 폴더 영상 출력" 같은 식으로 말하면 발동. 입력은 `cuts.md`(컷표) + `script.md`(대본) + `visual_prompts.json`(컷별 이미지 프롬프트)이고, 채널/브랜드별 시각 규칙은 `profile.json`으로 주입한다. 이미지 생성은 추상 어댑터 인터페이스(studio_local → studio_remote → codex_cli 순 자동 폴백)를 거치며 특정 서버에 강결합되지 않는다. Claude Code에서는 SKILL로, Codex CLI에서는 GitHub 레포 클론 후 실행 가능.
---

# shorts-render-skill — 컷표·대본·프롬프트 → 9:16 MP4

## 0. 무엇을 하는가

이 스킬은 텍스트 패키지(컷표 + 대본 + 컷별 이미지 프롬프트)를 받아 **9:16 1080×1920 MP4** 쇼츠 영상 1개를 자동 생성한다.

특정 채널·브랜드·플랫폼에 묶이지 않는다. 시각 규칙(자막 색, 자막 계층, 첫 컷 템플릿, 금지어, 컷 속도 등)은 외부에서 `profile.json` 형태로 주입한다. 이미지 생성은 어댑터 인터페이스를 통해 추상화되어 있어 사용자 환경에 맞춰 백엔드를 갈아끼울 수 있다.

## 1. 발동 조건

사용자가 다음 중 하나를 말하면 이 스킬을 발동:

- "쇼츠 렌더 / 영상 렌더 / MP4 만들어"
- "컷표를 영상으로 / 이 v1 폴더 영상으로"
- "9:16 영상 / 1080×1920 / 세로 쇼츠"
- "HyperFrames로 영상 / Remotion 말고 HTML로"
- `/render <slug>` 또는 `/render-dry`, `/render-assets` 명령
- `cuts.md` + `script.md` 가 있는 폴더에서 "이거 영상으로 출력"

발동 시 `PIPELINE.md`의 5단계 파이프라인을 따른다.

## 2. 입력 인터페이스

스킬은 한 폴더(통칭 `v1/`)를 입력으로 받는다. 다음 파일이 있어야 한다:

| 파일 | 필수 | 역할 |
|---|---|---|
| `cuts.md` | ✅ | 컷 9열 표 — 시간/내레이션/화면 유형/키워드/강조어/효과 |
| `script.md` | ✅ | TTS 입력용 대본 |
| `visual_prompts.json` | ✅ | 컷별 이미지 프롬프트 + negative_prompt |
| `profile.json` (또는 호출 시 인자) | ✅ | 채널·브랜드 시각 규칙 |
| `image_manifest.json` | ⚪ | 사전 생성된 이미지 메타 (있으면 재사용) |
| `meta.json` | ⚪ | 트랙·등급 등 호출자별 메타 (있으면 컷 속도 검수에 사용) |

`profile.json` 스키마는 `profiles/_schema.json` 참조. 채널별 예시는 `profiles/example_*.json`.

## 3. 출력

`<v1>/render/` 아래에 일관된 구조로 생성:

```text
v1/render/
├── composition.html       — HyperFrames HTML
├── assets/
│   ├── images/cut_NN.png  — 어댑터가 생성한 컷별 이미지
│   ├── irasutoya/*.png    — (프로파일에 일본어 일러스트 키워드 있으면) 스크래핑+rembg
│   └── audio/cut_NN.mp3   — gTTS 1.x 배속
├── timing.json            — ffprobe 실측 컷별 길이
├── output.mp4             — 최종 9:16 1080×1920
└── render_log.md          — 시도된 어댑터·검사 결과·자가치유 로그
```

## 4. 마스터 프롬프트 (Claude Code 자신에게 발동)

`/render <slug>` 발동 시 아래 프롬프트를 자기 자신에게 주입. `[script.md]` / `[cuts.md]` / `[visual_prompts.json]` / `[profile.json]` placeholder는 실제 파일 본문으로 치환.

```text
너는 9:16 쇼츠 영상 제작 에이전트야.
주어진 cuts.md + script.md + visual_prompts.json + profile.json을 사용해
HyperFrames로 1080x1920 MP4를 제작해줘.

────────────────────────────────────────────
[프로파일 인계 규칙 — profile.json의 forbidden/required 모두 강제]
────────────────────────────────────────────

profile.json의 다음 필드를 렌더 단계에서 재검증한다:
  - forbidden_terms:    자막·화면 노출 금지 키워드 리스트
  - forbidden_styles:   금지 어체/문체 (예: 정중체 패턴)
  - forbidden_overlays: 화면에 띄우면 안 되는 메타 정보 (예: 댓글 ID/IP)
  - colors:             자막·배경·강조 색상 (HEX)
  - caption_layers:     자막 계층 정의 (top1/top2/bottom_emphasis 등)
  - first_cut_template: 첫 컷(0~3초) 카드 템플릿
  - track_speeds:       트랙별 컷당 평균 시간 범위
  - kick_cut_rule:      괄호 대본 처리 룰
  - illustration:       일러스트 키워드 사전 (예: 이라스토야 일본어)

────────────────────────────────────────────
[작업 순서 — PIPELINE.md 5단계 그대로]
────────────────────────────────────────────

1) 컷표 파싱: cuts.md + visual_prompts.json 머지 → 컷 배열 JSON
2) 에셋 소싱 (병렬):
   2-A. image2 어댑터로 컷별 이미지 생성 (PIPELINE.md §2-1-A 인터페이스)
        우선순위: RENDER_IMAGE2_ADAPTERS env (기본 studio_local,studio_remote,codex_cli)
        각 어댑터는 필수 env 없으면 자동 스킵 → 다음 폴백
   2-B. 일러스트 소싱: profile.illustration에 일본어 키워드가 정의돼 있으면
        해당 사이트 스크래핑 + rembg 투명화. 없으면 스킵.
3) TTS: gTTS(text, lang=profile.tts.lang) → ffmpeg atempo=profile.tts.rate
4) 타이밍: ffprobe로 mp3 길이 실측 → timing.json
5) HTML 컴포지션 + HyperFrames 렌더 → output.mp4

────────────────────────────────────────────
[시각 규칙 — profile.json 인계 강제]
────────────────────────────────────────────

- 9:16 1080x1920 고정 (다른 비율 금지)
- 첫 컷 (0:00~03): profile.first_cut_template 그대로 (image2 호출 X)
- 자막 계층: profile.caption_layers 정의대로 (색·위치·폰트)
- 킥 컷: 대본 괄호 ( ) 컷은 profile.kick_cut_rule 적용
- 폰트: Noto Sans CJK KR (없으면 fc-cache 후 폴백)

────────────────────────────────────────────
[금지 검사 — composition.html 직후 + output.mp4 직후 2회]
────────────────────────────────────────────

- profile.forbidden_terms 자막 grep
- profile.forbidden_styles 대본 패턴 매칭
- profile.forbidden_overlays 메타 정보 노출 검사
- 위반 시 렌더 중단, render_log.md에 위반 위치 기록

────────────────────────────────────────────
[자가 치유]
────────────────────────────────────────────

- 어댑터 실패: 다음 어댑터로 자동 폴백 (최대 3개 시도)
- TTS rate limit: 5s 대기 후 1회 재시도 (최대 3회)
- 폰트 미발견: fc-cache -fv 후 1회 재시도
- 3회 실패 누적 시: 자동 중단, 사용자 개입 요청 (무한 루프 금지)

────────────────────────────────────────────
[데이터 주입]
────────────────────────────────────────────

# script.md
[여기에 v1/script.md 내용]

# cuts.md
[여기에 v1/cuts.md 내용]

# visual_prompts.json
[여기에 v1/reference_images/visual_prompts.json 내용]

# profile.json
[여기에 호출자별 profile.json 내용]

# meta.json (선택)
[여기에 v1/meta.json 내용 — 있으면]
```

## 5. 단축 명령어

| 명령 | 동작 |
|---|---|
| `/render <v1-path>` | 5단계 전체 실행 → output.mp4 |
| `/render <v1-path> --dry` | 1~4단계까지만 (HTML+에셋, MP4 미생성) |
| `/render <v1-path> --assets-only` | 2단계만 (이미지+TTS) — 검수용 |
| `/render-doctor` | 환경 의존성 사전 점검 (PIPELINE.md §6) |

호출자(채널·브랜드 측)는 자기 워크플로우에 맞춰 `/render <slug>` 같은 단축형을 자기 시스템에 정의하고 그 안에서 본 스킬을 호출하면 됨.

## 6. 어댑터 (요약)

이미지 생성은 `image2_adapter.generate(...)` 단일 추상 함수를 거친다.

```text
RENDER_IMAGE2_ADAPTERS=studio_local,studio_remote,codex_cli  (기본값)
```

각 어댑터는 필수 env가 없으면 자동 스킵 → 다음 폴백. 최소 구성은 `codex_cli` 단독으로도 동작.

자세한 어댑터 인터페이스 / 작성법 / 어댑터별 환경변수 → `adapters/README.md` 참조.

## 7. 트러블슈팅 (압축)

| 증상 | 원인 | 조치 |
|---|---|---|
| 모든 어댑터 자동 스킵 | `IMAGE2_*` env 미설정 | `env \| grep IMAGE2_` 후 최소 1개 채움 (또는 codex CLI 인증) |
| 어댑터 401 / timeout | 인증 만료 / 서버 다운 | 어댑터 문서대로 토큰 갱신, 또는 다음 어댑터 자동 폴백 됐는지 확인 |
| 한글 □ | Noto Sans CJK KR 미설치 | `fc-cache -fv` 또는 `brew install --cask font-noto-sans-cjk-kr` |
| 자막·음성 싱크 | timing.json이 명목값 사용 | ffprobe 실측값으로 재주입 |
| 매체명 자막 노출 | profile.forbidden_terms 검사 누락 | composition.html grep → 위반 컷 자막 익명화 |
| 무한 렌더 루프 | 자가 치유 종료 조건 위반 | 3회 실패 시 강제 중단 — 사용자 개입 요청 |

자세한 표 → `PIPELINE.md §7`, `PIPELINE.md §8`.

## 8. Codex CLI에서 사용

```bash
# 1. 레포 클론 (또는 fetch)
git clone https://github.com/waveon116/shorts-render-skill.git

# 2. codex CLI에게 작업 지시
codex "shorts-render-skill의 SKILL.md를 따라 \
       ~/projects/my-channel/outputs/2026-05-11/my-slug/v1 폴더를 \
       my-channel/profile.json으로 렌더해줘"
```

Codex는 SKILL.md + PIPELINE.md 본문을 컨텍스트로 잡고 5단계를 실행한다.

## 9. 라이선스 / 기여

MIT. PR 환영. 새 어댑터는 `adapters/` 아래 `<adapter_id>.md` 사양 문서와 (선택) `scripts/adapters/<adapter_id>.py` 구현체 형태로.

## 10. 관련 문서

- [`PIPELINE.md`](./PIPELINE.md) — 5단계 파이프라인 + 어댑터 인터페이스 상세
- [`adapters/README.md`](./adapters/README.md) — 어댑터 작성 가이드
- [`profiles/README.md`](./profiles/README.md) — 프로파일 JSON 스키마 + 예시
- [`README.md`](./README.md) — 빠른 시작 / 설치 / 사용 예시

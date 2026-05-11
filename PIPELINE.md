# PIPELINE — 5단계 파이프라인 + 어댑터 인터페이스

본 문서는 `SKILL.md`에서 호출하는 실제 5단계 파이프라인의 상세 규약을 담는다. SKILL.md는 발동 조건과 마스터 프롬프트, 본 문서는 입력·출력·중간 산출물·검사 규칙의 표준.

---

## 0. 입출력 인터페이스 (스킬 전체)

**입력**: `v1/` 디렉토리 1개 + `profile.json` 1개 (또는 인자)

**출력**: `v1/render/output.mp4` + 부속 산출물 (`v1/render/` 아래)

스킬은 입력 디렉토리 외부 파일을 수정하지 않는다. 새 파일은 모두 `v1/render/` 아래에 생성.

---

## 1. 입력 파일 상세

### 1-1. `cuts.md` (필수)

9열 표 형식. 호출자가 이 형식을 만족하는 한 자유:

| 컷 | 시간 | 내레이션/자막 | 화면 유형 | 필요 이미지 | 검색 키워드 | 강조어 | 편집 효과 | 일러스트 여부 |

- 시간 컬럼: `mm:ss` 또는 `초.소수` 양식 — 파서가 둘 다 허용
- 괄호 `( )`가 있는 내레이션 = 킥 컷 (profile.kick_cut_rule 적용 대상)

### 1-2. `script.md` (필수)

TTS 입력용 대본. 줄바꿈/단락 구조를 그대로 TTS에 전달.

### 1-3. `visual_prompts.json` (필수)

컷별 이미지 프롬프트 배열:

```json
[
  {
    "cut": 1,
    "generate": "제외" | "가능" | "보류",
    "prompt": "<영문 프롬프트>",
    "negative_prompt": "<영문 negative prompt>",
    "size_hint": "1024x1792"  // 선택, 어댑터가 9:16 매핑에 사용
  },
  ...
]
```

`generate: "제외"`인 컷은 어댑터 호출 안 함 (예: 첫 컷 카드, 디스클레이머).

### 1-4. `profile.json` (필수)

채널·브랜드별 시각 규칙. 전체 스키마는 `profiles/_schema.json`. 핵심 필드:

```json
{
  "name": "<채널 식별자>",
  "video": {
    "width": 1080, "height": 1920, "fps": 30
  },
  "colors": {
    "background": "#000000",
    "caption_primary": "#FFFFFF",
    "caption_accent": "#5CFF00"
  },
  "caption_layers": [
    { "id": "top1", "color": "#FFFFFF", "weight": "bold", "position": "top-fixed-1" },
    { "id": "top2", "color": "#5CFF00", "weight": "bold", "position": "top-fixed-2" },
    { "id": "bottom_emphasis", "color": "#5CFF00", "weight": "bold",
      "position": "bottom", "background": "rgba(0,0,0,0.6)", "radius": 16 }
  ],
  "first_cut_template": {
    "duration_sec": 3,
    "render_mode": "html_canvas",
    "template": "..."
  },
  "kick_cut_rule": {
    "trigger": "paren_in_narration",
    "background_overlay": false,
    "caption_color": "#888888",
    "caption_size_pct": 65,
    "center_image": "illustration_only"
  },
  "tts": {
    "lang": "ko",
    "rate": 1.3,
    "engine": "gTTS"
  },
  "track_speeds": {
    "default": [2.0, 4.0],
    "F": [1.5, 2.5]
  },
  "forbidden_terms": ["..."],
  "forbidden_styles": ["~습니다$", "~데요$", "여러분"],
  "forbidden_overlays": ["author_id", "ip", "timestamp", "view_count"],
  "illustration": {
    "engine": "irasutoya",
    "query_lang": "ja",
    "keywords": { "놀란 사람": "驚く 人", "고민하는 사람": "悩む 人" },
    "background_removal": "rembg"
  }
}
```

스킬은 이 모든 필드를 5단계 곳곳에서 강제한다.

### 1-5. 부속 파일 (선택)

- `image_manifest.json`: 사전 생성된 이미지 메타 (있으면 어댑터 호출 건너뛰고 재사용)
- `meta.json`: 호출자 메타데이터 (예: 트랙 ID → `profile.track_speeds[track]` 매핑에 사용)

---

## 2. 5단계 파이프라인

### 2-0. 컷표 파싱

`cuts.md` + `visual_prompts.json` 머지 → 단일 컷 배열 JSON:

```json
[
  { "cut": 1, "time": "0:00", "duration_hint": 3.0,
    "narration": "...", "screen_type": "title_card",
    "visual_prompt": "...", "negative_prompt": "...",
    "is_kick": false, "needs_illustration": false,
    "generate": "제외" },
  ...
]
```

`duration_hint`은 `cuts.md`의 시간 컬럼 차분(diff). 실제 사용 값은 2-3 단계에서 TTS 실측치로 덮어씀.

### 2-1. 에셋 소싱 (2-1-A + 2-1-B 병렬)

#### 2-1-A. image2 어댑터 — 배경/짤/인서트

**어댑터 인터페이스 (필수 시그니처):**

```text
image2_adapter.generate({
  prompt:          str,
  negative_prompt: str,
  aspect:          "9:16",
  quality:         "medium" | "high",
  format:          "png",
  count:           int
}) -> {
  image_path:  str,    # 생성된 PNG 절대 경로
  source:      str,    # 어댑터 식별자 (studio_local/studio_remote/codex_cli/...)
  request_id:  str,    # 재현/감사용
  meta:        dict    # 모델명·usage·타임스탬프 등 자유 필드
}
```

**어댑터 우선순위:**

환경변수 `RENDER_IMAGE2_ADAPTERS`가 정한 순서대로 시도. 기본값:

```text
RENDER_IMAGE2_ADAPTERS=studio_local,studio_remote,codex_cli
```

| 우선 | 어댑터 ID | 트리거 |
|---|---|---|
| 1차 | `studio_local` | `IMAGE2_LOCAL_ENDPOINT` env 있을 때 |
| 2차 | `studio_remote` | `IMAGE2_REMOTE_ENDPOINT` env 있을 때 |
| 3차 | `codex_cli` | 항상 (codex 인증 사전 검증 후) |

**폴백 트리거:**
- HTTP 5xx / 401 / 4xx 인증 실패 / timeout / 빈 응답 / 어댑터 필수 env 미설정

**환경변수 (스킬 본문 표준):**

```text
공통:
  RENDER_IMAGE2_ADAPTERS         어댑터 순서 (쉼표 구분)
  RENDER_IMAGE2_TIMEOUT_SEC      어댑터별 타임아웃 기본 (기본 60)

각 어댑터 (예시 — 실제 값은 어댑터별 문서 참조):
  IMAGE2_LOCAL_ENDPOINT          studio_local 어댑터의 호출 주소
  IMAGE2_LOCAL_AUTH              auth 방식 식별자: cookie | bearer | none
  IMAGE2_LOCAL_AUTH_VALUE        실제 인증 토큰 (또는 키체인 핸들)
  IMAGE2_REMOTE_ENDPOINT         studio_remote 어댑터의 호출 주소
  IMAGE2_REMOTE_AUTH             동일
  IMAGE2_REMOTE_AUTH_VALUE       동일
```

`IMAGE2_*` 변수가 비어 있으면 해당 어댑터를 **자동 스킵** — 다음 우선순위로.

**응답 처리:**
- 어댑터는 PNG 1장의 로컬 파일 경로를 반환. 배치 처리는 어댑터 내부 책임.
- 반환된 PNG → `v1/render/assets/images/cut_NN.png`로 복사/심볼릭링크.
- `image_manifest.json`에 컷별로 다음 기록:

```json
{
  "cut": NN,
  "source": "<어댑터 ID>",
  "request_id": "<어댑터 반환 ID>",
  "model": "<meta.model>",
  "attempts": [
    { "adapter": "studio_local", "ok": false, "reason": "ENV_MISSING" },
    { "adapter": "codex_cli",    "ok": true,  "duration_ms": 8412 }
  ]
}
```

`source` 가능값: `studio_local` | `studio_remote` | `codex_cli` | `<커스텀>` | `failed` | `skipped`

`generate: "제외"` 컷은 어댑터 호출 안 함, `source: "skipped"`.

#### 2-1-B. 일러스트 소싱 (선택)

`profile.illustration`이 정의돼 있고 컷이 `needs_illustration: true`일 때만 실행.

- `profile.illustration.engine`이 `irasutoya`면 `profile.illustration.keywords` 사전에서 일본어 키워드 찾음
- `requests + BeautifulSoup`로 검색 결과 첫 매치 다운로드
- `profile.illustration.background_removal === "rembg"`면 배경 투명화
- 출력: `v1/render/assets/irasutoya/<원본키워드>.png`

`profile.illustration`이 없으면 본 단계 전체 스킵.

### 2-2. TTS

```text
gTTS(text, lang=profile.tts.lang) → cut_NN_raw.mp3
ffmpeg -filter:a "atempo=profile.tts.rate" → cut_NN.mp3
```

출력: `v1/render/assets/audio/cut_NN.mp3` + 합본 `v1/render/assets/audio/full.mp3` (디버깅용).

### 2-3. 타이밍 계산

```text
for each cut_NN.mp3:
  duration = ffprobe -v error -show_entries format=duration cut_NN.mp3
```

`v1/render/timing.json`:

```json
{
  "cuts": [
    { "cut": 1, "start": 0.00, "duration": 2.85 },
    { "cut": 2, "start": 2.85, "duration": 4.92 }
  ],
  "total": 47.31
}
```

**컷 속도 검수** (`profile.track_speeds` 인계):

- `meta.json.track`이 있으면 `profile.track_speeds[track]` 범위 적용
- 없으면 `profile.track_speeds.default` 적용
- 범위 초과 시 `render_log.md`에 경고. **자동 중단 X** (1.x배속 재인코딩 후 재시도).

### 2-4. HTML 컴포지션 + 렌더

`timing.json` + 컷 배열 + 에셋 경로를 묶어 `composition.html` 생성.

각 컷 골격:

```html
<div class="cut" data-start="{start}" data-duration="{duration}">
  <div class="bg" style="background-image: url(assets/images/cut_NN.png)"></div>
  <div class="bg-overlay"></div>  <!-- profile.kick_cut_rule.background_overlay -->
  {조건부: 일러스트 중앙 배치}
  {profile.caption_layers를 순회하며 각 계층 렌더}
  <audio src="assets/audio/cut_NN.mp3"></audio>
</div>
```

렌더:

```text
npx hyperframes render composition.html \
  --output v1/render/output.mp4 \
  --width <profile.video.width> \
  --height <profile.video.height> \
  --fps <profile.video.fps>
```

---

## 3. 시각 규칙 (전부 profile.json에서 인계)

- 비율·해상도: `profile.video.{width,height,fps}` 고정. 다른 값 금지.
- 첫 컷: `profile.first_cut_template` 그대로. 어댑터 호출 X.
- 자막 계층: `profile.caption_layers` 순회 렌더.
- 폰트: Noto Sans CJK KR 권장 (없으면 fc-cache 후 폴백 폰트).
- 킥 컷: `profile.kick_cut_rule`이 정의돼 있고 컷이 트리거 조건 충족 시 적용.

---

## 4. 금지 검사 (composition.html 직후 + output.mp4 직후 2회)

| 항목 | 검사 방법 | 소스 |
|---|---|---|
| `forbidden_terms` 자막·화면 노출 | composition.html 텍스트 grep | profile |
| `forbidden_styles` 어체 위반 | script.md 정규식 매칭 | profile |
| `forbidden_overlays` 메타 노출 | image_manifest 검사 (필요시 OCR) | profile |
| `illustration.query_lang` 외 검색 | 2-1-B 다운로드 로그 검사 | profile |

검사 실패 = 렌더 중단. `render_log.md`에 위반 위치·이유 기록.

---

## 5. 출력 인터페이스

```text
v1/render/
├── composition.html
├── assets/
│   ├── images/cut_NN.png
│   ├── irasutoya/*.png       (있으면)
│   ├── audio/cut_NN.mp3
│   └── audio/full.mp3
├── timing.json
├── image_manifest.json       (어댑터 시도 결과)
├── output.mp4
└── render_log.md
```

`render_log.md` 표준 필드:
- 시작·종료 시각, 총 소요
- 입력 경로 + profile 이름
- 어댑터 호출 통계 (어댑터별 ok/fail 개수)
- TTS 총 길이 vs 컷표 명목 길이 차이
- 금지 검사 통과/실패 항목
- HyperFrames stderr (실패 시)
- 자가 치유 시도 횟수

---

## 6. 환경 의존성

| 도구 | 용도 | 확인 |
|---|---|---|
| Node.js + `npx hyperframes` | HTML 컴포지션 렌더 | `node -v`, `npx hyperframes --help` |
| Python 3 | 일러스트 스크래핑 + gTTS + 어댑터 호출 | `python3 --version` |
| `ffmpeg` / `ffprobe` | TTS 배속 + 길이 측정 | `which ffmpeg ffprobe` |
| Noto Sans CJK KR | 한글 렌더링 | `fc-list \| grep "Noto Sans CJK KR"` |
| `rembg` | 일러스트 배경 투명화 (선택) | `pip show rembg` |
| image2 어댑터 1개 이상 | 컷별 이미지 생성 | 어댑터별 env 자체 점검 |
| 로컬 `codex` CLI | 폴백 어댑터 (codex_cli) | `codex --version` |

**헬스체크 시퀀스:**

```text
1) Node / Python / ffmpeg / fc-list 기본 도구 존재
2) RENDER_IMAGE2_ADAPTERS 파싱 → 각 어댑터 필수 env 점검
3) 어댑터별 자체 health check (있으면)
4) codex --version (폴백 준비)
```

스킬은 어댑터가 단 하나만 구성돼 있어도 동작해야 한다. 최소 구성은 `codex_cli` 단독.

---

## 7. 자가 치유

| 증상 | 조치 | 한계 |
|---|---|---|
| `cut_NN.png` 누락 | 다음 어댑터로 폴백 | 모든 어댑터 실패 시 사용자 안내 |
| `cut_NN.mp3` 누락 | 5s 대기 후 재시도 | 3회 실패 시 중단 |
| TTS > cut 시간 | 1.4배속 재인코딩 | 1.5배속 초과 시 컷 분할 권고 |
| `font not found` | `fc-cache -fv` 후 재시도 | 1회만 |
| HyperFrames 기타 stderr | stderr 첫 줄 추출 → 사용자 안내 | 자동 재시도 X |

3회 이상 실패 = 사용자 개입 요청. **자동 무한 루프 금지.**

---

## 8. 확장 — 새 프로파일 / 새 어댑터 추가

**새 채널 프로파일 추가:** `profiles/example_<name>.json`을 작성하고 `profiles/_schema.json` 검증 통과시키면 즉시 사용 가능.

**새 어댑터 추가:** `adapters/<adapter_id>.md`에 사양 작성 + 선택적으로 `scripts/adapters/<adapter_id>.py`에 구현체. 인터페이스 시그니처(§2-1-A)만 만족하면 `RENDER_IMAGE2_ADAPTERS`에 ID 추가로 즉시 폴백 체인에 편입.

---

## 9. 변경 이력

- **v0.1 (2026-05-11)** — 초기 작성. 잌슈케이프 v3 하네스의 19_RENDER_PIPELINE 챕터(v3.12)에서 채널 시그니처를 분리해 독립 스킬화.

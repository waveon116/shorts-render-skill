# Profiles — 채널·브랜드별 시각 규칙

`shorts-render-skill`은 시각 규칙(자막 색, 자막 계층, 첫 컷 템플릿, 금지어, 컷 속도 등)을 본문에 박지 않고 외부 `profile.json`으로 받는다. 채널·브랜드·언어가 다르면 프로파일만 갈아끼우면 같은 스킬로 영상 생성.

이 디렉토리는 프로파일 **스키마**와 **예시**를 모은다.

## 파일

| 파일 | 역할 |
|---|---|
| [`_schema.json`](./_schema.json) | 프로파일 JSON 스키마 (필수/선택 필드, 타입) |
| [`example_minimal.json`](./example_minimal.json) | 최소 구성 — 검은 배경 + 흰 자막, 다른 규칙 거의 없음 |

채널별 프로파일은 보통 호출자(예: 잌슈케이프 v3 하네스) 자체 저장소에 보관. 본 레포는 스키마와 최소 예시만 제공.

## 필드 그룹

### video (필수)
출력 비디오 메타. 9:16 1080×1920 30fps 기본.

```json
"video": { "width": 1080, "height": 1920, "fps": 30 }
```

### colors (필수)
색상 코드. HEX.

```json
"colors": {
  "background": "#000000",
  "caption_primary": "#FFFFFF",
  "caption_accent": "#5CFF00"
}
```

### caption_layers (필수)
자막 계층 배열. 각 계층의 색·위치·폰트·배경.

```json
"caption_layers": [
  { "id": "top1", "color": "#FFFFFF", "weight": "bold", "position": "top-fixed-1",
    "size_pct": 100 },
  { "id": "top2", "color": "#5CFF00", "weight": "bold", "position": "top-fixed-2",
    "size_pct": 100 },
  { "id": "bottom_emphasis", "color": "#5CFF00", "weight": "bold",
    "position": "bottom", "background": "rgba(0,0,0,0.6)", "radius": 16,
    "size_pct": 110 }
]
```

스킬은 `caption_layers` 순회하며 cuts.md의 어느 줄이 어느 계층으로 가는지 컷별로 매핑.

### first_cut_template (필수)
첫 컷(0~3초) 카드 템플릿. image2 호출 X, HTML/Canvas 렌더.

```json
"first_cut_template": {
  "duration_sec": 3,
  "render_mode": "html_canvas",
  "background": "#000000",
  "lines": [
    { "text": "<channel name>", "color": "#FFFFFF" },
    { "text": "<subtitle>",      "color": "#5CFF00" }
  ],
  "center_box": {
    "text": "<category> > <title>",
    "background": "#FFFFFF",
    "color": "#000000"
  }
}
```

### kick_cut_rule (선택)
대본 괄호 ( )에 대한 컷별 특수 처리.

```json
"kick_cut_rule": {
  "trigger": "paren_in_narration",
  "background_overlay": false,
  "caption_color": "#888888",
  "caption_size_pct": 65,
  "center_image": "illustration_only"
}
```

### tts (필수)
TTS 엔진 설정.

```json
"tts": { "lang": "ko", "rate": 1.3, "engine": "gTTS" }
```

### track_speeds (선택)
트랙별 컷당 평균 시간 범위(초). `meta.json.track`이 있으면 매칭, 없으면 `default`.

```json
"track_speeds": {
  "default": [2.0, 4.0],
  "A": [4.0, 6.0],
  "F": [1.5, 2.5]
}
```

### forbidden_terms (선택)
자막·화면 노출 금지 키워드. composition.html 텍스트 grep으로 검사.

```json
"forbidden_terms": ["KBS", "MBC", "SBS"]
```

### forbidden_styles (선택)
script.md에서 금지할 어체 정규식.

```json
"forbidden_styles": ["~습니다$", "~데요$", "여러분"]
```

### forbidden_overlays (선택)
화면에 띄우면 안 되는 메타 정보 종류.

```json
"forbidden_overlays": ["author_id", "ip", "timestamp", "view_count"]
```

### illustration (선택)
일러스트 소싱 엔진 + 키워드 사전.

```json
"illustration": {
  "engine": "irasutoya",
  "query_lang": "ja",
  "keywords": {
    "놀란 사람": "驚く 人",
    "고민하는 사람": "悩む 人",
    "컴퓨터": "パソコン"
  },
  "background_removal": "rembg"
}
```

`illustration` 필드가 없으면 PIPELINE §2-1-B 전체 스킵.

## 검증

호출 전 프로파일이 `_schema.json`을 통과하는지 확인:

```bash
# Phase 2에서 ajv 또는 jsonschema 라이브러리로 자동화 예정
python -c "import json,jsonschema; \
  s=json.load(open('profiles/_schema.json')); \
  p=json.load(open('your/profile.json')); \
  jsonschema.validate(p,s); print('OK')"
```

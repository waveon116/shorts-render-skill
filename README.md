# shorts-render-skill

> 컷표 + 대본 + 이미지 프롬프트 → **9:16 1080×1920 MP4** 쇼츠 영상 자동 생성

채널·브랜드에 묶이지 않는 범용 쇼츠 렌더 스킬. 시각 규칙(자막 색, 자막 계층, 금지어, 컷 속도 등)은 `profile.json`으로 주입하고, 이미지 생성은 어댑터 인터페이스로 추상화되어 사용자 환경에 맞는 백엔드를 갈아끼울 수 있다.

## 빠른 시작

### 1. 사전 요구사항

```text
✓ Node.js (HyperFrames 렌더용)
✓ Python 3 + pip (gTTS, requests, rembg)
✓ ffmpeg / ffprobe
✓ Noto Sans CJK KR 폰트 (한글 채널)
✓ 이미지 생성 어댑터 1개 이상 (최소: codex CLI 인증)
```

### 2. 입력 폴더 준비

호출자가 다음 구조의 `v1/` 폴더를 만든다:

```text
v1/
├── cuts.md                     ← 컷 9열 표
├── script.md                   ← TTS 입력용 대본
├── reference_images/
│   └── visual_prompts.json     ← 컷별 이미지 프롬프트 + negative_prompt
├── meta.json                   ← 선택 (트랙 ID 등)
└── (profile.json은 별도 인자로)
```

### 3. 환경변수 (어댑터별)

`.env` 또는 셸 export:

```bash
# 어댑터 우선순위 (기본값)
export RENDER_IMAGE2_ADAPTERS=studio_local,studio_remote,codex_cli

# studio_local 어댑터 사용 시
export IMAGE2_LOCAL_ENDPOINT=https://your-local-server/api/images/generate
export IMAGE2_LOCAL_AUTH=cookie       # cookie | bearer | none
export IMAGE2_LOCAL_AUTH_VALUE=<...>

# studio_remote 어댑터 사용 시
export IMAGE2_REMOTE_ENDPOINT=https://your-remote-server/api/images/generate
export IMAGE2_REMOTE_AUTH=bearer
export IMAGE2_REMOTE_AUTH_VALUE=<...>

# codex_cli 어댑터는 codex CLI 인증만 돼 있으면 별도 env 없음
```

어떤 환경변수도 안 채워져 있고 codex CLI만 인증돼 있다면 → `codex_cli` 단일 어댑터로 동작.

### 4. 호출

#### Claude Code에서

```text
~/.claude/skills/shorts-render-skill/  에 본 레포 클론(또는 심볼릭 링크)
```

Claude Code에서 다음과 같이 트리거:

```text
/render /path/to/v1 --profile=/path/to/profile.json
```

또는 자연어로:

```text
"이 v1 폴더를 my-channel 프로파일로 영상 렌더해줘"
```

스킬이 발동하면서 SKILL.md의 마스터 프롬프트가 Claude 자신에게 주입되고, PIPELINE.md의 5단계가 실행됨.

#### Codex CLI에서

```bash
# 1. 본 레포 클론
git clone https://github.com/waveon116/shorts-render-skill.git
cd shorts-render-skill

# 2. Codex에게 작업 지시 (SKILL.md를 컨텍스트로)
codex "이 레포의 SKILL.md를 따라 \
       /path/to/v1 폴더를 \
       /path/to/profile.json 으로 렌더해줘"
```

Codex는 SKILL.md + PIPELINE.md를 읽고 자기 환경에서 5단계를 실행한다.

### 5. 결과

```text
v1/render/
├── composition.html
├── assets/{images,irasutoya,audio}/
├── timing.json
├── image_manifest.json
├── output.mp4           ← 최종 9:16 1080×1920
└── render_log.md
```

---

## 핵심 개념

### 어댑터 인터페이스

이미지 생성은 단일 추상 함수를 거친다:

```text
image2_adapter.generate({
  prompt, negative_prompt, aspect: "9:16",
  quality: "medium", format: "png", count: 1
}) -> { image_path, source, request_id, meta }
```

구체 백엔드(로컬 게이트 / 원격 API / codex CLI / 자체 SD 서버 등)는 어댑터 모듈로 분리. 새 어댑터는 `adapters/<id>.md` 사양만 만족하면 폴백 체인에 즉시 편입.

자세한 어댑터 작성법 → [`adapters/README.md`](./adapters/README.md)

### 프로파일

채널·브랜드별 시각 규칙은 모두 `profile.json`에 분리. 예시:

- 색상 코드 (배경/자막 1차/자막 강조)
- 자막 계층 정의 (top1/top2/bottom_emphasis 등)
- 첫 컷 카드 템플릿
- 금지 키워드 / 금지 어체 / 금지 메타
- 트랙별 컷 속도 범위
- 일러스트 키워드 사전 (예: 이라스토야 일본어 매핑)

자세한 스키마 → [`profiles/README.md`](./profiles/README.md)

스킬 본체는 프로파일을 모름. 채널이 바뀌면 프로파일만 바꿔서 같은 스킬 호출.

---

## 문서

| 파일 | 내용 |
|---|---|
| [`SKILL.md`](./SKILL.md) | Claude Code 발동 조건 + 마스터 프롬프트 |
| [`PIPELINE.md`](./PIPELINE.md) | 5단계 파이프라인 + 어댑터 인터페이스 상세 |
| [`adapters/README.md`](./adapters/README.md) | 어댑터 작성 가이드 + 예시 사양 |
| [`profiles/README.md`](./profiles/README.md) | 프로파일 JSON 스키마 + 예시 |

---

## 라이선스

[MIT](./LICENSE)

---

## 기여

이슈·PR 환영. 특히:
- 새 어댑터 사양 (예: Stable Diffusion WebUI / ComfyUI / Replicate / Together / 자체 모델)
- 새 프로파일 예시 (다른 채널·다른 언어)
- TTS 엔진 확장 (Azure / ElevenLabs / 자체)
- 폰트·자가치유 휴리스틱 개선

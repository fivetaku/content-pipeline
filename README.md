# Content Pipeline — Claude Code 콘텐츠 자동 생성 스킬

> 주제 하나 던지면 리서치 → 카드뉴스 → 영상까지 자동으로 만들어주는 올인원 콘텐츠 제작 스킬

"벚꽃 명소 카드뉴스 만들어줘" 한 마디로 6단계 파이프라인이 자동 실행됩니다.

---

## 주요 기능

- WebSearch 기반 주제 리서치 → 보고서 자동 생성
- 카드뉴스 기획서 자동 작성 (유형/장수/메시지/이미지 설명)
- AI 이미지 생성 (3~4장씩 병렬 배치, 텍스트 없는 풀컬러)
- 에디토리얼 매거진 스타일 HTML 카드뉴스
- OpenAI TTS 나레이션 음성 생성
- Remotion 기반 카드뉴스 + 음성 합성 영상 (MP4)
- 각 단계마다 체크포인트 — 확인/수정/건너뛰기 가능

---

## 설치

### 방법 1: 스킬 폴더에 직접 복사

```bash
git clone https://github.com/fivetaku/content-pipeline.git
cp -r content-pipeline/ your-project/.claude/skills/content-pipeline/
```

### 방법 2: .claude/skills에 클론

```bash
cd your-project/.claude/skills
git clone https://github.com/fivetaku/content-pipeline.git
```

---

## 설정

첫 실행 시 자동으로 온보딩 가이드가 표시됩니다. 또는 수동으로:

```bash
cd .claude/skills/content-pipeline
cp .env.example .env
```

`.env` 파일에 API 키를 입력합니다:

| 키 | 용도 | 발급처 |
|---|------|--------|
| `NANOBANANA_API_KEY` | AI 이미지 생성 | [Google AI Studio](https://aistudio.google.com/apikey) |
| `OPENAI_API_KEY` | TTS 음성 생성 | [OpenAI Platform](https://platform.openai.com/api-keys) |

API 키 없이도 리서치 → 기획 → HTML 카드뉴스(텍스트 온리)까지는 동작합니다.

---

## 사용법

Claude Code에서:

```
"AI 트렌드 카드뉴스 만들어줘"
"벚꽃 명소 콘텐츠 만들어줘"
"리서치부터 영상까지 자동으로 만들어줘"
```

### 파이프라인 단계

| Step | 내용 | 타입 | 결과물 |
|------|------|------|--------|
| 0 | 환경 검사 + 온보딩 | script | - |
| 1 | 주제 리서치 (WebSearch) | prompt | `01-리서치-보고서.md` |
| 2 | 카드뉴스 기획 | prompt + rag | `02-카드뉴스-기획서.md` |
| 3 | AI 이미지 생성 (병렬 3~4장) | script | `images/card-*.png` |
| 4 | HTML 카드뉴스 생성 | generate | `card-news.html` |
| 5 | 오디오 선택 + 나레이션 스크립트 | prompt + ask | `05-tts-script.md` |
| 6 | TTS 음성 + Remotion 영상 렌더링 | script | `audio/cards/card-*.mp3` + `output.mp4` |

### 워크플로우 상세

<details>
<summary><strong>Step 0: 환경 검사 + 온보딩</strong></summary>

Python3 설치 여부와 `.env` 파일 존재를 확인합니다.
- `.env`가 없으면 → 온보딩 가이드 표시 (API 키 발급 안내)
- `.env`가 있으면 → API 키 유효성 확인 후 가용 범위 안내
- API 키 미설정 시에도 텍스트 온리로 진행 가능
</details>

<details>
<summary><strong>Step 1: 리서치</strong></summary>

WebSearch로 주제 관련 최신 자료 5~10건을 수집하고 종합 보고서를 생성합니다.

보고서 구조: 주제 개요 → 핵심 포인트 (출처 포함) → 종합 분석 → 카드뉴스용 핵심 메시지 후보

검색 결과가 3건 미만이면 대안 키워드 3개를 제안합니다.

**체크포인트**: 진행 / 수정 요청 / 여기서 종료
</details>

<details>
<summary><strong>Step 2: 카드뉴스 기획 (Single Source of Truth)</strong></summary>

리서치 보고서 + `references/card-news-guide.md`를 참조해 기획서를 작성합니다.

포함 내용:
- 유형 선택 (나열형/스토리텔링형/집중형 등) + 선택 이유
- 총 장수 (기본 10~15장, 커스텀 가능)
- 장별 테이블: 장번호 | 파트 | 핵심 메시지 | 이미지 설명
- 디자인 컬러/무드: 주제에 맞게 자동 결정

이 기획서가 이후 모든 단계의 **기준 문서**가 됩니다.

**체크포인트**: 진행 / 수정 요청 / 여기서 종료
</details>

<details>
<summary><strong>Step 3: 이미지 생성</strong></summary>

기획서의 이미지 설명을 바탕으로 `scripts/generate_image.py`로 이미지를 생성합니다.

핵심 규칙:
- **텍스트 절대 금지** (프롬프트에 반드시 명시)
- 풀 컬러 에디토리얼 매거진 사진 스타일
- 200~400단어 영문 프롬프트
- **3~4장씩 병렬 생성** → 배치마다 진행 안내

`NANOBANANA_API_KEY`가 없으면 텍스트 온리로 폴백합니다.

**체크포인트**: 진행 / 일부 재생성 / 텍스트 온리로 진행
</details>

<details>
<summary><strong>Step 4: HTML 카드뉴스</strong></summary>

기획서 + 이미지를 합쳐 **에디토리얼 매거진 스타일** HTML 카드뉴스를 생성합니다.

디자인 스펙:
- 사이즈: 1080 × 1350px (4:5 세로형)
- 레이아웃: 블랙앤화이트 에디토리얼 + 풀 컬러 이미지
- 폰트 최소 사이즈: 캔버스 24px (모바일 ~8px 이하 금지)
- 장마다 다른 구도 (풀블리드/스플릿/오버레이)
- 단일 HTML, 인라인 CSS, 외부 의존성 없음

**체크포인트**: 진행 / 수정 요청 / 여기서 종료 (카드뉴스만 완성)
</details>

<details>
<summary><strong>Step 5: 오디오 선택 + 나레이션 스크립트</strong></summary>

영상 오디오 방식을 선택합니다:
- **무음** (추천) — 카드당 5초, 바로 Step 6으로
- **TTS 나레이션** — OpenAI API 키 필요, 유료
- **배경 음악만** — 사용자 파일 사용
- **TTS + 배경 음악** — 나레이션 위에 배경 음악

TTS 선택 시 카드 1장 = 섹션 1개 구조로 나레이션 원고를 작성합니다.

**체크포인트**: 진행 / 수정 요청 / 여기서 종료
</details>

<details>
<summary><strong>Step 6: 음성 생성 + Remotion 영상 렌더링</strong></summary>

**6-1. TTS 음성 (선택 시)**
`scripts/tts_openai.py --section-mode`로 마크다운을 자동 파싱하여:
- 카드별 MP3 생성 (`card-01.mp3` ~ `card-N.mp3`)
- `card-timings.json` 자동 생성 (실제 재생 시간 + 프레임 수)

**6-2. Remotion 영상**
1. `references/remotion-boilerplate/` 복사 → `npm install`
2. HTML 카드를 React JSX 컴포넌트로 변환 (Card01.tsx ~ CardN.tsx)
3. `data.ts` 생성 (타이밍 데이터)
4. 이미지/오디오를 `public/`에 복사
5. `npx remotion render` → `output.mp4`

**체크포인트**: 완료 / 수정 요청
</details>

### 실패 시 부분 완성

어느 단계에서 실패하든 완료된 결과물을 명확히 안내합니다:

```
✅ Step 1: 리서치 보고서
✅ Step 2: 카드뉴스 기획서
✅ Step 3: 이미지
✅ Step 4: 카드뉴스 HTML
❌ Step 5~6: (건너뜀)
```

---

## 의존성

| 도구 | 필수 | 용도 |
|------|------|------|
| Python 3 | 필수 | 이미지 생성, TTS 스크립트 실행 |
| `google-genai` | 이미지 생성 시 | `pip install google-genai` |
| `openai` | TTS 시 | `pip install openai` |
| `Pillow` | 이미지 처리 시 | `pip install Pillow` |

---

## 파일 구조

```
content-pipeline/
├── SKILL.md              # 스킬 정의 (파이프라인 워크플로우)
├── .env.example          # API 키 설정 템플릿
├── commands/
│   └── content-pipeline.md  # /content-pipeline 슬래시 커맨드
├── references/
│   └── card-news-guide.md   # 카드뉴스 디자인 가이드
└── scripts/
    ├── generate_image.py    # AI 이미지 생성 (google-genai SDK)
    ├── tts_openai.py        # OpenAI TTS 음성 생성
    └── tts.sh               # edge-tts 래퍼 (폴백용)
```

---

## 라이선스

MIT

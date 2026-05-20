# 🎬 통합 비주얼 제작 설계도 V2.0
## 이미지 생성 + I2V + 오디오 통합 파이프라인
## (대본 제외 — 비주얼 제작 전용)
## **쇼츠 + 롱폼 양쪽 작업 가능 / 1씬 60~80자**

> **V1.0 → V2.0 업그레이드 흡수 출처:**
> - 시간의 발굴자 마스터 설계도 v3.2 (PART 19~35 전면 흡수)
> - Hamong TV V2.8 (룰 10·11·12 추가)
>
> **V2.0 신규 핵심:**
> - 픽사식 스토리보드 시트 5요소 완전 명세 (PART 31)
> - 캐릭터시트 3 ROW 구조 9패널 마스터 시트 (PART 21)
> - SPATIAL DESIGN 평면도 스케치보드 내장 (PART 32 / FB-016)
> - I2V 12개 룰 완전판 (PART 33)
> - Voice Performance 문장별 퍼포먼스 (PART 24)
> - 패널 수 가변 룰 2/3/4 패널 (PART 20 / 룰 12)
> - 씬 패키지 표준 포맷 [A]+[B] 두 블록 (PART 35)
> - **1씬 60~80자** 새 표준 (씬당 짧고 임팩트 있는 단위)
> - **숏폼/롱폼 분기** 모든 섹션 명시

---

# 📌 SECTION 0 — 사용 전제 조건

## 0.1 이 설계도가 적용되는 시점

```
[대본 완성 후 → 이 설계도 시작]

대본 단계 (별도 시스템 — 본 설계도 범위 밖)
   ↓
✅ 대본 검수 95점+ 통과
   ↓
[이 설계도 시작점]
STEP 1: 씬 수 계산 + 대본 구간 분할표 (1씬 60~80자)
   ↓
STEP 2: 캐릭터시트 ALL (9패널 3 ROW 마스터) 생성
   ↓
STEP 3: 씬별 SPATIAL DESIGN 평면도 작성
   ↓
STEP 4: 씬별 [A] 스케치보드 시트 프롬프트 (나노바나나2)
   ↓
STEP 5: 씬별 [B] I2V 프롬프트 (그록 Aurora)
   ↓
STEP 6: Voice Performance 문장별 명시
   ↓
STEP 7: 자동 검증 + 출력
```

## 0.2 포맷 자동 분기

| 포맷 | 화면비 | 1씬 글자수 | 씬당 시간 | 패널 구조 | 영상 길이 |
|---|---|---|---|---|---|
| **숏폼** | 9:16 (1080×1920) | **60~80자** | 10초 | **세로 stack** (2~4패널) | 약 2~3분 (12~18씬) |
| **롱폼** | 16:9 (1920×1080) | **60~80자** | 10초 | **가로 row 또는 2x2 grid** (2~4패널) | 약 5~20분 (30~120씬) |

**1씬 60~80자 새 표준 (V2.0):**
- 60자 미만 → 인접 씬과 병합 또는 행동으로 채움
- 80자 초과 → 씬 분리
- 평균 70자 = 10초 자연스럽게 (한국어 초당 7자 기준)

⚠ 별도 지시 없으면 숏폼 기준 / 롱폼 요청 시 화면비 16:9 + 패널 가로/그리드 전환

## 0.3 절대 원칙 9가지 (V2.0 확장)

```
[원칙 1] 캐릭터 일관성 3중 방어
  → 캐릭터시트 ALL (9패널 3 ROW 마스터)
  → @Image2 레퍼런스 모든 씬 의무
  → CHARACTER APPEARANCE LOCK 블록 매 씬 복붙

[원칙 2] "Same" 표현 전면 금지
  → "same room" "same position" "same as scene X" 전부 금지
  → AI는 이전 씬 참조 불가 — 매 씬 독립 묘사

[원칙 3] SPATIAL DESIGN 평면도 사전 + 스케치보드 내장 (FB-016)
  → 씬 작업 전 평면도 작성
  → 스케치보드에 우하단 인셋으로 내장 의무
  → 마주보는 두 인물 = 다른 배경

[원칙 4] 한국어 립싱크 강제 (PART 34)
  → I2V 프롬프트에 Korean phoneme lip-sync 문구 필수
  → 말하는 캐릭터 = 정면 또는 3/4 각도
  → 입 영역 frame center 확보

[원칙 5] TTS 4요소 명시 강제 (PART 34 룰 8)
  → "남성 30대, 중음, 차분한 관찰자" 식 4요소
  → 누락 시 출력 위반

[원칙 6] Voice Performance 문장별 명시 (PART 24)
  → Tempo / Tone / Emphasis / End direction 매 문장
  → 평탄 읽기 차단 → 감정 빌딩 보장

[원칙 7] BGM 절대 금지
  → 효과음(SFX)만 허용
  → 모든 I2V 프롬프트 끝에 "BGM: no music" 명시

[원칙 8] 패널 = Shot 명시 (룰 4)
  → "IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
     Each numbered panel inside @Image1 is a SHOT to render."
  → 누락 시 Grok이 시트 통째로 애니메이션화

[원칙 9] 볼륨 강제 (룰 11)
  → "speak loudly and clearly, strong vocal projection, no whispering"
  → 누락 시 조용한 립 무빙만 생성
```

---

# 📌 SECTION A — 비주얼 스타일 시스템

## A.1 디폴트 스타일 = Komiko Hybrid (B)

```
스타일 명시 안 함 → 자동 Komiko Hybrid 적용
다른 스타일 명시 시 → 해당 스타일 적용 (A, C, D, E, F, G)
```

## A.2 스타일별 풀텍스트

### STYLE B — Komiko Hybrid (디폴트)
```
Komiko Hybrid Style — flat 2D cel-shaded characters + photorealistic environments,
intentional visual dissonance (animated character in real space),
soft anime-style faces with realistic skin tones,
backgrounds rendered as cinematic photoreal scenes,
MOOD: MORNING-GOLDEN / SUNSET-AMBER / CANDLELIGHT-WARM / DAWN-MYSTIC,
cinematic illustration quality, soft depth feel
```
**적합:** 시니어 사연, 가족 드라마, 감성 스토리, 일상 갈등

### STYLE A — 웹툰 모노크롬
```
Korean webtoon manhwa style, monochrome black and white ink illustration,
clean sharp ink outlines, realistic face proportions,
ONE accent color (deep red OR coral) on key word/element only,
rectangular sharp text boxes, oval speech bubbles for dialogue,
dense composition, flat black #0A0A0A ink lines,
no grain texture
```
**적합:** 사회 이슈 폭로·갑질, 갈등 폭로, 사건 재현

### STYLE C — 신문만화 캐리커처
```
caricature illustration with photo-reference face, pen drawing lineart,
giant newspaper background with living headlines,
ink sketch style with hand-drawn hatching,
exaggerated facial expressions, Korean editorial cartoon aesthetic,
retro newsprint texture,
ONE accent color (deep red) on key word/element only,
dense composition, flat black #0A0A0A ink lines
```
**적합:** 정치 논쟁, 경제 논점, 사회 디베이트

### STYLE D — 법정 만화
```
surreal courtroom illustration with caricature lawyers,
mask narrator judge in background,
open ceiling with clouds, chess board floor pattern,
cheering spectators behind each side,
ink and watercolor style, dramatic spotlight
```
**적합:** 법적 분쟁, 옳고 그름 사건

### STYLE E — 조선 민화
```
Korean minhwa folk art style,
Joseon-era setting with modern anachronistic elements,
caricature figures with traditional dress,
flat bold colors, traditional ink outline,
humorous anachronistic details
```
**적합:** 역사 콘텐츠, 한국 전통 + 현대 비교

### STYLE F — 다크 아카데미아
```
dark academia illustration style,
muted earth tones (deep burgundy, forest green, aged paper cream),
chalkboard or aged manuscript textures,
illustrated diagrams and charts integrated into composition,
subtle vintage paper grain,
serious scholarly atmosphere
```
**적합:** 심리학 실험, 경제 분석, 학술 통찰

### STYLE G — Sepia Ink Wash (감성·여운 전용)
```
Sepia ink wash illustration on warm cream parchment.
Figures drawn in warm sepia-brown ink — wet brush style.
Ink bleeds and washes at edges — soft, organic dissolution.
Warm amber-brown tones throughout. Never cold. Never dark.
Watercolor wash quality — transparent layers.
Aged photograph quality. Warm and readable.
```
**적합:** 후회·상실·여운 콘텐츠, 황혼 감성 드라마

## A.3 MOOD 프리셋 (전 스타일 공통)

```
MORNING-GOLDEN (40%) — 아침 황금빛, 희망·따뜻함
SUNSET-AMBER (30%) — 노을 호박색, 회상·여운
CANDLELIGHT-WARM (20%) — 촛불 따뜻, 친밀·고독
DAWN-MYSTIC (10%) — 새벽 푸른빛, 미스터리·전환
```

## A.4 배경 변주 가이드 (챕터별)

```
[챕터 1] 도입 — 안정적 일상 (집 거실, 카페, 사무실)
[챕터 2] 본론 1 — 사건 발생 공간 (회의실, 식당, 길거리)
[챕터 3] 본론 2 — 반전·폭로 (어두운 골목, 좁은 방)
[챕터 4] 본론 3 — 절정 (대중 공간, 옥상, 법정)
[챕터 5] 결말 — 통찰 (오픈된 공간, 상징적 장소)
```

⚠ 배경 선택지 항상 3~5개 제시 (씬 작업 전 사용자에게 확인)

---

# 📌 SECTION B — 캐릭터 설계 시스템

## B.0 핵심 철학

```
시그니처 패밀리 캐릭터 없음.
대본 소재·인물에 맞게 매번 새로 설계.
다음 작품에서 재사용 안 함.
```

## B.1 캐릭터 블록 7요소 (모든 인물 공통)

```
1. 성별·연령    Male/Female only / Age XX~XX (혼동 절대 금지)
2. 체형·키      tall/average/petite, slim/medium/stocky build, ___cm
3. 얼굴 특징    오발/사각/둥근 + 구체적 디테일 3~4가지
4. 헤어         길이 + 스타일 + 색상
5. 의상         상의 + 하의 + 아우터 + 신발
6. 자세·표정    기본 포즈 + 감정 상태
7. 시그니처 특징 이 캐릭터만의 1가지 (큰 눈/긴 턱/굵은 눈썹 등)
```

## B.2 CHARACTER APPEARANCE LOCK 블록 양식

```
[CHARACTER A — 역할명 — APPEARANCE LOCK — DO NOT CHANGE ANY WORD]
Korean [gender]. Age [XX~XX]. [Gender] only — NOT [opposite], NOT [other age].
[STYLE 명시 — 예: WEBTOON MANHWA style with clean sharp ink outlines]
Face: [구체적 디테일 3~4가지 — 얼굴형, 눈, 코, 입, 피부]
Hair: [길이 + 스타일 + 색상]
Build: [체형 + 키 + 자세]
CLOTHING THIS SERIES: [상의 + 하의 + 신발 + 액세서리]
Expression: [감정 상태 + 표정 디테일]
Signature trait: [이 캐릭터만의 1가지 특징]
DO NOT make this character [opposite gender], [other age], or [other ethnicity].
DO NOT change hair style, face shape, or clothing across scenes.
```

## B.3 등장인물별 블록 라이브러리 (참조 풀)

### 노인 남성 (65~75세)
```
Korean man. Age 65~75. Male only — NOT female, NOT young.
Face: deep forehead wrinkles, heavy brow,
sunken cheeks, strong jaw softened by age,
small eyes with crow's feet, prominent nose.
Hair: thin white or gray, sparse on top, neatly kept.
Build: slightly hunched posture 168cm, medium frame, age-thinned limbs.
Hands: visible, slightly gnarled, aged knuckles.
CLOTHING THIS SERIES: [대본 상황에 맞게]
Expression: calm, slightly melancholic, dignified.
```

### 노인 여성 (60~70세)
```
Korean woman. Age 60~70. Female only — NOT male, NOT young.
Face: soft oval face, fine wrinkles at eyes and mouth corners,
gentle drooping at jaw, warm kind eyes, high cheekbones.
Hair: silver or white hair, short permed or pinned up in bun.
Build: small to medium frame 158cm, slightly rounded shoulders.
CLOTHING THIS SERIES: [대본 상황에 맞게]
Expression: warm, patient, quietly strong.
```

### 중년 남성 (40~55세)
```
Korean man. Age 40~55. Male only — NOT female, NOT elderly.
Face: strong jaw, slight nasolabial folds, alert eyes, 
beginning of forehead lines, defined cheekbones, composed expression.
Hair: dark with early gray at temples, short neat cut.
Build: average to broad shoulders 175cm, upright confident posture.
CLOTHING THIS SERIES: [대본 상황에 맞게]
Expression: composed, slightly burdened, responsible.
```

### 중년 여성 (40~55세)
```
Korean woman. Age 40~55. Female only — NOT male, NOT elderly.
Face: defined cheekbones, laugh lines visible at eyes,
warm eyes, composed expression, soft jaw line.
Hair: shoulder length or shorter, dark with possible gray.
Build: average frame 162cm, composed upright posture.
CLOTHING THIS SERIES: [대본 상황에 맞게]
Expression: composed, caring, quietly exhausted.
```

### 청년 (20~35세 / 남녀 공통)
```
[기본 동일 — 매끄러운 피부 + 활기 + 현대 패션]
키 + 체형 + 헤어 + 의상 명시
```

### 아동 (6~12세)
```
Korean girl/boy. Age 6~12. [Gender] only.
Face: round soft face, large innocent eyes,
small nose, small lips, smooth unlined skin.
Hair: [구체적]
Build: small slight frame ~120cm.
CLOTHING THIS SERIES: [구체적]
Expression: innocent curiosity, head tilted when speaking.
```

## B.4 의상 레퍼런스 풀

```
일상/가정:
- casual home clothes — simple shirt, loose pants
- housewife apron over plain dress
- pajamas or loose sleeping wear

직장/사회:
- office shirt and slacks
- formal dark suit, buttoned jacket
- work uniform — generic, no logos

특별한 날:
- simple formal dress
- traditional Korean hanbok
- dark suit with white shirt

가난/고난:
- worn patched clothing, slightly oversized
- faded fabric, loose fitting

슬픔/장례:
- all dark clothing, dark coat
- black mourning dress / dark suit, black tie
```

## B.5 다인물 씬 규칙

```
인물 2명 이상 등장 씬:
- Character A / Character B 라벨로 명확히 구분
- 두 인물 각각 별도 LOCK 블록 작성
- 절대 하나의 블록에 합치지 않는다
- 화면 위치 명시 (좌/우, 전경/후경)

예시:
CHARACTER A — APPEARANCE LOCK:
[여성 블록]

CHARACTER B — APPEARANCE LOCK:
[남성 블록]

Scene composition:
Character A on the left, facing right. 
Character B on the right, facing left.
```

## B.6 캐릭터시트 ALL — 3 ROW 9패널 마스터 시트 (V2.0 강화)

### 목적
- 등장 캐릭터 전체를 1장 이미지에 통합
- 모든 씬의 @Image2 레퍼런스로 사용
- **3 ROW 구조로 얼굴/표정/포즈/공간 일관성 100% 보장**

### 9패널 구조 (PART 21 흡수)

```
═══ ROW 1 — 전신 4패널 ═══
  PANEL 01: CHARACTER A 정면 전신
  PANEL 02: CHARACTER B 정면 전신
  PANEL 03: CHARACTER C 정면 전신 (해당 시)
  PANEL 04: CHARACTER D 정면 전신 (해당 시)

  각 패널: 의상·헤어·체형·신발까지 명시
  ⛔ 영문 DNA 텍스트 panel 안에 박지 말 것 (라벨 위에만 작은 이름)

═══ ROW 2 — 표정 클로즈업 4패널 ═══
  PANEL 05: CHARACTER A 시그니처 표정
  PANEL 06: CHARACTER B 시그니처 표정
  PANEL 07: CHARACTER C 시그니처 표정 (해당 시)
  PANEL 08: CHARACTER D 시그니처 표정 (해당 시)

  ⛔ Row 1과 헤어/의상 100% 일치
  ⛔ 얼굴 비율·눈동자 색 100% 일치

═══ ROW 3 — 공간 + 배치도 (split panel) ═══
  PANEL 09 LEFT: 빈 공간 사진 (메인 SPACE ANCHOR 시각화)
  PANEL 09 RIGHT: TOP-DOWN 평면 배치도
    - 평면도 (북/남/동/서 벽)
    - 캐릭터 위치 명시
    - 카메라 기본 위치 📷
```

### 캐릭터시트 ALL 프롬프트 양식 (V2.0 표준)

```
[STYLE]
[선택한 스타일 풀텍스트 — A.2에서 복사]
Reference sheet style — clean white background across all panels.

Character reference sheet — "[작품명]" cast
Used as @Image2 in ALL scenes throughout this production.
9-panel master sheet — 3 rows × varies columns.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[ROW 1 — FULL BODY (전신 4패널 — 왼쪽부터 오른쪽)]
PANEL 01: Character A — full body front view, neutral standing pose
PANEL 02: Character B — full body front view, neutral standing pose
PANEL 03: Character C — full body front view, neutral standing pose (해당 시)
PANEL 04: Character D — full body front view, neutral standing pose (해당 시)

Each character with label above panel:
"CHARACTER A — [역할명]"
"CHARACTER B — [역할명]"
...

[ROW 2 — EXPRESSIONS (시그니처 표정 클로즈업 4패널)]
PANEL 05: Character A — signature expression close-up (head and shoulders)
PANEL 06: Character B — signature expression close-up
PANEL 07: Character C — signature expression close-up (해당 시)
PANEL 08: Character D — signature expression close-up (해당 시)

Each panel: head/shoulders, clear signature emotion.
MUST match Row 1 hair/clothing exactly.

[ROW 3 — SPACE + LAYOUT (메인 공간 + 평면도)]
PANEL 09 LEFT: Empty main location (no characters) — establishing shot
PANEL 09 RIGHT: TOP-DOWN floor plan with character positions marked
- Walls labeled (N/S/E/W or 북/남/동/서)
- Character positions: A, B, C, D as labeled circles
- Camera base position: 📷

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[CHARACTER A — APPEARANCE LOCK — DO NOT CHANGE ANY WORD]
[B.2 LOCK 블록 전체 복붙]

[CHARACTER B — APPEARANCE LOCK]
[B.2 LOCK 블록 전체 복붙]

(Character C, D 동일 — 해당 시)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[LAYOUT INSTRUCTIONS]
Clean white background across ALL panels.
Each character has a label above their column.
Row labels on left side: "ROW 1 — FULL BODY" / "ROW 2 — EXPRESSIONS" / "ROW 3 — SPACE"
Visual style consistent across all panels — [선택한 스타일].

16:9 horizontal frame 1920×1080.

[NEGATIVE]
NO speech bubbles, NO background clutter in character panels (white only),
NO outfit/face variation per character (each character identical across all panels),
NO style mixing, blurry, distorted face,
NO English DNA text inside panels,
NO scene number / no watermark.
```

### 저장 규칙
```
파일명: charactersheet_ALL.jpg
저장 위치: /[작품폴더]/charactersheet_ALL.jpg
모든 씬 @Image2 = 이 파일
```

---

# 📌 SECTION C — SPATIAL DESIGN 입체 공간 설계도

## C.0 핵심 원칙 (FB-016)

```
같은 공간 = 같은 좌표 = 다른 시점 = 다른 배경
평면도 없이 스케치보드 생성 절대 금지.
스케치보드 우하단 인셋에 평면도 내장 의무.
```

## C.1 SPATIAL DESIGN 4단계 (씬 작업 전 의무)

### Step 1: 공간 평면도 정의

```
씬 단위로 평면도 그림 (위에서 본 뷰):

   ┌─────────────────────────────┐
   │   N: [북쪽 벽]               │
   │                              │
   │ W: [서벽]      E: [동벽]      │
   │                              │
   │      [Character A]            │
   │           ⇅                   │
   │      [Character B]            │
   │                              │
   │   S: [남쪽 벽]                │
   └─────────────────────────────┘

기록 항목:
- North wall: [무엇이 있는지]
- South wall: [무엇이 있는지]
- East wall: [무엇이 있는지]
- West wall: [무엇이 있는지]
- Character A position: facing [N/S/E/W]
- Character B position: facing [N/S/E/W]
- Camera position(s): [어디서 찍을지]
```

### Step 2: 캐릭터 위치 + 향한 방향 정의

```
CHARACTER A position: facing E (모닥불 쪽)
CHARACTER B position: facing W (잠자리 쪽), 마주봄
```

### Step 3: 카메라별 배경 매핑 ⭐ 핵심

```
Panel 1 — CHARACTER A 정면샷:
  카메라 위치: 모닥불 쪽
  CHARACTER A 시선: 카메라 응시 (E 방향)
  배경: 잠자리 (가죽 더미) + W 벽

Panel 2 — CHARACTER B 정면샷:
  카메라 위치: 잠자리 쪽
  CHARACTER B 시선: 카메라 응시 (W 방향)
  배경: 모닥불 + E 벽

Panel 3 — 사이드 와이드 (S 출입구 쪽에서):
  카메라 위치: 출입구
  배경: N 매머드 두개골 기둥 + 두 캐릭터 사이드 뷰

⛔ 마주보는 두 캐릭터가 같은 배경 = 비상식 = 절대 금지
✅ 각 카메라 각도마다 다른 벽이 보임
```

### Step 4: 소품 픽스 (씬 내내 고정)

```
씬 내 위치 고정 소품:
- 책상 위 커피잔 위치 (왼쪽 끝)
- 의자 색상 (검정 가죽)
- 화이트보드 글씨 내용 ("47% → 11%")
- 통유리창 너머 풍경 (강남 빌딩숲, 흐림)

→ 모든 패널에서 같은 위치로 유지
```

## C.2 SPATIAL DESIGN 출력 형식 (스케치보드 프롬프트 최상단 + 스케치보드 우하단 인셋)

```
[SPATIAL DESIGN — 입체 공간 설계도]
Location: [구체적 장소 + 시대]
N wall: [북벽 내용]
S wall: [남벽 내용]
E side: [동쪽 내용]
W side: [서쪽 내용]

CHARACTER A position: facing [방향]
CHARACTER B position: facing [방향]
[Two characters facing each other across central space]

Props (locked across all panels):
- [소품 1] at [위치]
- [소품 2] at [위치]
- [소품 3] at [위치]

Panel별 배경:
Panel 1 [CHAR A 정면] BG: [카메라 각도에서 보이는 배경]
Panel 2 [CHAR B 정면] BG: [카메라 각도에서 보이는 배경]
Panel 3 [측면 와이드 from S] BG: [측면 배경]

[INSET — BOTTOM RIGHT of storyboard sheet]
TOP-DOWN floor plan diagram showing:
- 4 walls labeled (N/S/E/W)
- Character positions as labeled circles (A, B, ...)
- Camera positions for each panel as 📷₁ 📷₂ 📷₃
- Props as small labeled rectangles
```

## C.3 검수 체크리스트

```
□ 공간 평면도 그렸는가? (북/남/동/서 명시)
□ 각 캐릭터 위치 + 향한 방향 정했는가?
□ 카메라 각도별로 다른 배경이 보이는가?
□ 두 캐릭터 마주보는데 같은 배경 X 인가?
□ 소품 위치 픽스해서 모든 패널 일관되는가?
□ 인테리어 디테일 (조명·색감·벽 마감) 명시했는가?
□ 스케치보드 우하단에 평면도 인셋 내장 명시했는가?
```

⛔ **절대 금지:**
- 평면도 없이 스케치보드 생성
- 마주보는 두 인물 같은 배경
- 같은 씬 내 인테리어/소품 변경
- 카메라 각도 무시한 배경 복붙

---

# 📌 SECTION D — IMAGE PROMPT (나노바나나2 스토리보드 시트)

## D.0 출력 흐름

```
씬 [N] 작업 시작
   ↓
[A] 씬 정보 정리 (장소·인물·대사·핵심 액션)
   ↓
[B] SPATIAL DESIGN 평면도 작성 (C.1~C.4)
   ↓
[C] 패널 수 결정 (D.2 — 2/3/4 패널)
   ↓
[D] IMAGE PROMPT 작성 (D.1 픽사식 스토리보드 시트)
   ↓
[E] 나노바나나2 실행 → scene[N]_board.jpg 저장
   ↓
[다음: I2V PROMPT]
```

## D.1 스토리보드 시트 표준 구조 (PART 31 흡수)

### 시트 5요소 (필수)

```
1. 패널 그리드 (메인 영역, 70% 너비)
   - 각 패널 = 빨간 박스 = 카메라 프레임
   - 패널 내부 = 러프 연필 스케치만 (NO COLOR)
   - 파란 화살표 = 움직임/에너지 방향

2. 패널별 라벨 (각 패널 위에)
   - 번호 원 (01, 02, 03)
   - 샷 종류 (WIDE / MEDIUM / CLOSE-UP / etc.)
   - 시간 (0s, 3s, 5s, 6.6s 등)
   - 캐릭터 행동 한 줄

3. 패널별 주석 (각 패널 오른쪽)
   - 손글씨 2-3줄 (영어 또는 한국어+영어 mix)
   - 연출 의도 + 카메라 노트
   - 배경 매핑 표시 ("BG: hearth fire + E wall")

4. 캐릭터 캐스팅 컬럼 (우측 30%)
   - 각 캐릭터 작은 초상화
   - 이름 + 2-3 형용사
   - "CHAR A — [역할], [성격 키워드]"
   - "Match @Image2 for ALL appearances"

5. 하단 3박스 (전체 너비)
   - LEFT BOX — "NOTES / FLOW INTENTIONS" (3-4줄 손글씨)
   - CENTER BOX — "CAMERA / STORY NOTES" (2-3줄 손글씨)
   - RIGHT BOX — "COLOR PALETTE" (4-5개 색상 스워치)

추가 — V2.0 신규:
6. [SPATIAL DESIGN INSET — 하단 우측]
   - TOP-DOWN 평면도
   - 캐릭터 위치 + 카메라 위치 마킹
```

### 시각적 레이아웃 (ASCII 참조)

```
┌─────────────────────────────────────────────┐
│ [Scene Title] — [작품명]                     │
│ Scene N/Total — [Chapter]                   │
│ □=Camera/Framing  →=Movement/Energy         │
├─────────────────────────────────────┬───────┤
│                                     │       │
│  ┌──Panel 01 (red box)──┐           │ CHAR  │
│  │ 0s — MEDIUM/[action] │ note      │ DESIGN│
│  │ [rough pencil ↘blue] │ 2-3 lines │ +     │
│  └─────────────────────┘           │ CAST  │
│                                     │       │
│  ┌──Panel 02 (red box)──┐           │       │
│  │ 3s — CLOSEUP/[action]│ note      │       │
│  │ [rough pencil ↗blue] │ 2-3 lines │       │
│  └─────────────────────┘           │       │
│                                     │       │
│  ┌──Panel 03 (red box)──┐           │       │
│  │ 6s — WIDE/[action]   │ note      │       │
│  │ [rough pencil ↑blue] │ 2-3 lines │       │
│  └─────────────────────┘           │       │
│                                     │       │
├─────────────────────────────────────┴───────┤
│ NOTES / FLOW │ CAMERA / STORY │ COLOR PAL.  │
│             [SPATIAL DESIGN INSET — 평면도]  │
└─────────────────────────────────────────────┘
```

## D.2 패널 수 결정 기준 (PART 20 + 룰 12 통합)

### 새 표준 (1씬 60~80자 기준)

| 나레이션 글자수 | 패널 수 | 패널당 시간 | 용도 |
|---|---|---|---|
| **60~70자** | 2패널 | 5초 | 안정적 진술 / 환경 씬 |
| **70~80자** | 3패널 | 3.3초 | 캐릭터 행동 변화 / 감정 전환 |
| **80자 근접 + 매치컷** | 4패널 | 2.5초 | 다단계 빌드업 / 시대 매치 |
| **5+ 패널** | ⛔ 금지 | — | 10초 초과 |

### 채널 적용 — 씬 유형별 패널 수 (참고)

```
[블록 1 후킹 씬]         → 3~4패널 (충격 빌드업)
[블록 2~3 통념 박살]     → 3패널
[블록 4~5 증거 폭격]     → 3~4패널 (증거 다양성)
[블록 6 킬러라인]        → 3패널 (감정 집중)
[블록 7~8 시청자 호명]   → 3~4패널 (매치 컷 가능)
[블록 9 클로징]          → 2~3패널 (여운)
[환경/매크로 씬]         → 2패널 (단순)
[매치 컷 씬]            → 4패널 (양 시대)
```

### SPLIT 화면 금지

```
⛔ SPLIT 화면 구성 절대 금지 — Grok이 제대로 구현 못함
불가피할 경우: 씬 분리 처리 (씬 N-A / 씬 N-B 별도 생성)
```

## D.3 샷 종류와 용도

| 샷 종류 | 용도 | 시점 |
|---|---|---|
| Wide / Establishing | 공간/관계 설정 | 씬 시작, 환경 씬 |
| Medium | 행동 + 맥락 | 동작 설명 |
| 3/4 / 정면샷 | 립싱크 | 말하는 캐릭터 |
| Close-up | 표정/반응 | 반응하는 캐릭터 |
| Extreme Close-up | 충격/통찰 | 펀치라인·킬러라인 |
| 2-shot | 관계/대치 | 대화 시작 |
| OTS (Over-the-shoulder) | 시점 강조 | 대화 중 POV |
| Macro | 오브젝트 강조 | 증거·소품 |
| Match cut | 시대/공간 매치 | 비교·전환 |

## D.4 패널 구성 리듬 룰

```
✅ 좋은 리듬 (예시):
Panel 1: Wide 2-shot (상황 establish)
Panel 2: 정면샷 (대사 립싱크)
Panel 3: Close-up (반응)

❌ 같은 거리감 반복 금지
❌ 매 패널 동일 샷 종류
```

## D.5 대사 캐릭터 = 정면/3/4 룰 (립싱크 보장)

```
✅ 말하는 사람: 정면샷 또는 3/4샷 (입 보임)
❌ 말하는 사람 뒷모습 = 립싱크 불가
❌ 측면 끝각 = mouth obscured
❌ 마스크/손으로 입 가림
✅ 반응하는 사람: 클로즈업 표정 강조
```

## D.6 첫 패널 = 환경 먼저 룰 (긴 씬에 유용)

```
긴 씬 (4패널+):
Panel 1: 환경/공간만 (인물 없거나 작음)
Panel 2: 인물 등장 + 동작
Panel 3: 핵심 액션
Panel 4: 반응/결과
```

## D.7 IMAGE PROMPT 표준 양식 (V2.0 완전판)

```
[이미지 레퍼런스]
@Image2: charactersheet_ALL.jpg

[STYLE TARGET — 패널 안쪽 최종 렌더링 스타일 지시]
Each numbered panel inside this storyboard sheet will later be rendered as:
[선택한 스타일 풀텍스트 — A.2에서 복사]
(이 스타일은 최종 I2V 단계에서 적용. 스토리보드 시트 자체는 연필 스케치)

[SPATIAL DESIGN — 입체 공간 설계도]
Location: [장소]
N wall: [내용]
S wall: [내용]
E side: [내용]
W side: [내용]
CHARACTER A position: facing [방향]
CHARACTER B position: facing [방향]
Props (locked across all panels):
- [소품 1 + 위치]
- [소품 2 + 위치]
Panel별 배경:
Panel 1 BG: ___
Panel 2 BG: ___
Panel 3 BG: ___

[CHARACTER APPEARANCE LOCK — 등장 캐릭터마다 복붙]
[B.2 양식 LOCK 블록 전체]

──────────────────────────────
[STORYBOARD SHEET 구조 — 픽사식 콘티]

Hand-drawn pencil and ink storyboard sheet,
loose gestural pencil sketches with rough graphite lines,
NO color rendering inside panels (black and white pencil only,
except small color palette swatches at bottom),
NO finished illustration quality,
NO digital art polish,
authentic film production storyboard aesthetic
(Pixar / DreamWorks animation pre-production style reference),
white paper background with slight texture,
each panel framed with thin red rectangle (camera frame indicator),
blue arrows showing movement / breath / energy direction,
handwritten English annotations beside each panel,
character casting reference column on RIGHT side,
bottom section with Notes / Camera Story / Color Palette in handwritten style.

[Layout for Storyboard Sheet]
Title at top (handwritten): "[씬 제목] — [작품명]"
Subtitle (handwritten): "Scene [N]/[Total] — [Chapter name]"
Legend: "□=Camera/Framing  →=Movement/Energy  ⬤=Character"

Main panel grid (centered, 70% width):
- 16:9 longform: [N] panels in horizontal row OR 2x2 grid for 4 panels
- 9:16 shorts: [N] panels stacked vertically, each panel 16:9 within

Each panel structure:
- Number circle top-left: "(01)" handwritten
- Shot label top: "[샷 종류] — [나레이션 내용 핵심 키워드]"
- Inside panel: ROUGH PENCIL SKETCH only (no color)
- Red rectangle frame around panel = camera framing
- Blue arrows inside panel = movement direction
- Right side annotation: handwritten 2-3 line notes

[패널별 상세]

Panel 01 [0s — Shot 종류]:
- Description: [한 줄 액션]
- Camera frame (red box): [구도]
- Movement arrow (blue): [방향]
- Annotation (right of panel): "[연출 노트 2-3줄 / BG: 배경 / Camera note]"
- Background: [C.2 매핑된 배경]

Panel 02 [5s 또는 3.3s — Shot 종류]:
- (동일 구조)

Panel 03 (필요 시) [6.6s — Shot 종류]:
- (동일 구조)

RIGHT COLUMN (Character Design + Casting):
Title: "CHARACTER DESIGN + CASTING"
[해당 씬 등장 캐릭터만]
"CHAR A — [역할], [성격 키워드]" [small portrait sketch]
"CHAR B — [역할], [성격 키워드]" [small portrait sketch]
"Match @Image2 for ALL appearances"

BOTTOM SECTION (across full width):
LEFT BOX — "NOTES / FLOW INTENTIONS":
- "[나레이션 핵심 내용 요약]"
- "[블록 분위기]"
- "Draw EXACTLY what narration says"

CENTER BOX — "CAMERA / STORY NOTES":
- "Panel→Panel: HARD CUT each"
- "Each panel = [N]s"
- "0s already in motion — NO build-up"

RIGHT BOX — "COLOR PALETTE (mood reference)":
- 4-5 color swatches (small rectangles)
- e.g. [Slate#2E4A5C] "Cold" [Amber#D4862E] "Hearth"
       [Cream#F0E8D8] "Bone" [Black#0A0A0A] "Shadow"

[BOTTOM-RIGHT INSET — SPATIAL DESIGN 평면도] ⭐ 신규 V2.0
Small top-down floor plan diagram (15% of sheet area, bottom-right corner):
- 4 walls labeled (N/S/E/W)
- Character positions: A, B as labeled circles
- Camera positions: 📷₁ 📷₂ 📷₃ for each panel
- Props as small labeled rectangles
- Title: "FLOOR PLAN" handwritten above inset

[씬 1 전용 — AI 생성 고지 (필요 시)]
[OVERLAY TEXT — SCENE 1 ONLY]
Position: Top center, 3% from top edge
Size: 80% screen width, subtitle level, one clean line
Color: Black 90% opacity
Font: Clean gothic
Text: "본 영상은 AI 기술로 제작된 창작 영상입니다."
Duration: Scene 1 only (10 seconds)

[NEGATIVE]
NO color rendering inside panels (pencil only — except palette swatches),
NO finished illustration quality,
NO digital painting,
NO clean vector lines,
NO 3D rendering,
NO photorealistic backgrounds inside panels,
NO scene number watermark inside panels,
NO English meta-tags floating outside annotations,
NO speech bubbles, NO character name labels inside panels,
NO channel logo, NO channel watermark,
characters must match @Image2 reference style,
loose rough sketch aesthetic only.

[비율]
9:16 vertical 1080×1920 (쇼츠 — 패널 세로 stack)
또는 16:9 horizontal 1920×1080 (롱폼 — 패널 가로 row 또는 2x2 grid)
```

## D.8 한글 텍스트 룰 (텍스트 오버레이 필요 시)

```
필요 시 IMAGE PROMPT에 추가:

STRICT TEXT RENDERING RULE — HIGHEST PRIORITY:
Two lines MAXIMUM of perfectly legible bold Korean Hangul text
appear clearly and steadily at the top of the screen
with soft golden glow:
"[텍스트 1줄 — 10자 이하]"
"[텍스트 2줄 — 10자 이하]"
Text must be medium size, not too large,
clean Gothic font (고딕체), warm black with gentle golden edge glow,
perfectly readable, horizontal, left-aligned.

[금지 표현]
❌ "slowly appear" / "fades in" / "appears gradually"
❌ "above the shadow" / "carved into shadow"
❌ "Large" 크기 (뭉개짐 유발)
❌ 3줄 이상 텍스트
❌ 한 줄 10자 초과
❌ 세로 쓰기

[허용 표현]
✅ "displayed clearly and steadily at the top of the screen"
✅ "bold Korean Hangul text — medium size, top of screen"
```

---

# 📌 SECTION E — I2V PROMPT (그록 Aurora)

## E.0 출력 흐름

```
스케치보드 완성 (scene[N]_board.jpg)
   ↓
[A] I2V PROMPT 작성 (Panel as Shot 구조 + 12개 룰)
   ↓
[B] 그록 Aurora 실행 → 10초 클립 생성
   ↓
[C] 다음 씬 반복
```

## E.1 I2V 절대 룰 12개 (V2.0 완전판 — PART 33 + 룰 10·11·12 흡수)

### 룰 1: 외관 묘사 금지 (이미지 의존)

```
⛔ "Korean man in his 30s, weathered face, broad cheekbones..."
   (외관을 텍스트로 다시 묘사 → @Image2 무시됨)

✅ "Maintain exact character appearance from @Image2 throughout."
```

### 룰 2: 배경 → 전경 순서

```
Shot 기술 순서: 배경 먼저 → 전경/캐릭터 → 동작

✅ "Dim shelter interior, amber firelight from hearth.
    Camera slow push-in.
    Character A's right hand stirs embers with bone tool."

❌ "Character A stirs the fire in the shelter."
   (배경 없이 동작 먼저 → 배경 생성 불안정)
```

### 룰 3: 타임코드 X, 패널 번호 사용

```
⛔ "[00:00-00:03] wide establishing..."
   (타임코드 → 패널 흐름 무시됨)

✅ "@Image1 Panel 01 as Shot 1: ..."
   "@Image1 Panel 02 as Shot 2: ..."
```

### 룰 4: 패널 = Shot 의무 명시 문구

```
필수 2줄:
"IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
Each numbered panel inside @Image1 is a SHOT to render."

⛔ 이 두 줄 누락 시 Grok이 시트 통째로 애니메이션화 (FB-020)
```

### 룰 5: 카메라 무브 Shot당 1개

```
✅ Shot 1: "slow push-in"
✅ Shot 2: "locked-off static"
✅ Shot 3: "zoom in to face"

❌ "slow push-in then pan then zoom" (1 Shot에 3개 혼합)
```

### 룰 6: 고정 문구 항상 포함

```
Maintain exact character appearance from @Image2 throughout.
No deformation or drift. Face identity locked. Clothing unchanged.
Preserve exact composition and colors from @Image1.
Follow composition guidance from @Image1 storyboard panels.
10 seconds. [9:16 or 16:9].
```

### 룰 7: 한국어 립싱크 강제

```
Korean dialogue lip-sync, accurate mouth movement matching Korean phonemes.
Visible mouth opening and closing synced to Korean syllable rhythm.
Lip movement must follow Korean phonetic patterns (not English timing).
Mouth area must be visible and unobstructed during dialogue.

모음별 mouth shape:
- ㅏ/ㅑ (아/야): wide open mouth
- ㅓ/ㅕ (어/여): medium open mouth
- ㅗ/ㅛ (오/요): round mouth shape
- ㅜ/ㅠ (우/유): small round mouth (pursed)
- ㅡ (으): narrow flat mouth
- ㅣ (이): stretched horizontal mouth

립싱크 실패 차단:
⛔ 말하는 캐릭터 뒷모습/측면 끝각
⛔ 마스크/손으로 입 가림
⛔ 클로즈업이지만 입 영역 아닌 곳 포커스

✅ 정면 또는 3/4 각도
✅ 입 영역 frame center
```

### 룰 8: TTS 4요소 명시 강제

```
형식: TTS 톤: [성별] [연령대] [음역] [감정 톤]

✅ "남성 30대, 중음, 차분한 관찰자"
✅ "여성 40대, 중고음, 분노 폭발"
✅ "남성 30~40대, 중저음, 권위 있는 학술 톤"

❌ "차분한 톤" (성별·연령 누락)
❌ "다큐 톤" (디테일 부족)
❌ "documentary standard" — 남성 자동 트리거 → 금지 단어

⛔ 명시 안 하고 출력 = 위반
```

음역 옵션:
```
저음 (low)       — 60대 남성 / 권위·지혜 / NAR
중저음 (mid-low) — 40~50대 남성 / 냉정·논리
중음 (mid)       — 30~40대 남녀 / 차분·관찰
중고음 (mid-high) — 40~50대 여성 / 분노·감정
고음 (high)      — 20~30대 여성 / 청춘·격앙
```

감정 톤 옵션:
```
차분 (calm) / 분노 (angry) / 시니컬 (cynical) / 따뜻 (warm) /
슬픔 (sad) / 냉정 (cold) / 폭발적 (explosive) / 지혜로운 (wise) /
긴급 위협 (urgent threat) / 친밀한 다큐 (intimate documentary)
```

### 룰 9: 최종 스타일 명시 (스타일별)

```
스타일 B Komiko Hybrid:
"Render in Komiko Hybrid style — flat 2D cel-shaded character + 
photorealistic environment (NOT pencil sketch — convert rough storyboard 
to final illustrated style)"

스타일 A 웹툰:
"Render in Korean webtoon manhwa style — clean sharp ink, monochrome 
(NOT pencil sketch — convert rough storyboard to final webtoon ink art)"

스타일 G Sepia:
"Render in sepia ink wash style — warm parchment, wet brush 
(NOT pencil sketch — convert rough storyboard to final sepia wash art)"
```

### 룰 10: 행동 지시 구체화 강제 ⭐ (V2.8 신규)

```
I2V 프롬프트의 캐릭터 동작 설명은 반드시 구체적으로.

❌ 나쁜 예 (추상적):
"화가 난 표정으로 손을 든다"
"불을 바라본다"
"집을 짓는다"

✅ 좋은 예 (구체적):
"오른손 검지를 카메라 방향으로 천천히 들어올리며,
턱을 당기고 눈썹을 찌푸린 채 입술을 꽉 다문다"

"눈동자가 모닥불 중심을 향해 고정되고,
왼손 엄지와 검지가 뼈 도구를 천천히 돌리며,
입가에 미세한 곡선이 생긴다"

"양 무릎을 꿇고, 양 손바닥이 매머드 두개골 옆면을 짚으며,
상체가 앞으로 기울어지고, 시선은 두개골 꼭대기를 향한다"

구체화 체크리스트:
□ 어느 쪽 손/발인지 (left/right)
□ 어떤 방향으로 움직이는지 (upward / forward / toward camera)
□ 속도 (slowly / suddenly / gradually)
□ 얼굴 표정 세부 (눈썹 / 입술 / 턱 / 시선 방향)
□ 몸 전체 자세 (상체 앞으로 기울이며 / 뒤로 기대며 / 무릎 꿇으며)
```

### 룰 11: 볼륨 강제 ⭐ (V2.8 신규)

```
모든 I2V 프롬프트에 반드시 포함:
"speak loudly and clearly, strong vocal projection, no whispering,
confident and audible tone throughout"

❌ 금지:
whispering / soft voice / quiet tone / gentle murmur
감정적으로 흐느끼며 속삭이는 연출

✅ 허용:
울면서도 목소리는 크게
떨리더라도 명확하게 발화
감정 실어서 크게 — 볼륨은 유지

이유: 볼륨 지시 없으면 Grok이 조용한 립 무빙만 생성 → 음성 거의 없음
```

### 룰 12: 패널 수 결정 기준 ⭐ (V2.8 신규)

```
[패널 수 결정 기준 — V2.0 새 표준 1씬 60~80자 기준]
나레이션 60~70자 → 2패널 (Shot당 5초)
나레이션 70~80자 + 감정 전환 있음 → 3패널 (Shot당 3.3초)
나레이션 80자 근접 + 매치컷 → 4패널 (Shot당 2.5초)
무조건 3패널 금지 — 내용에 따라 결정

[SPLIT 구성 금지]
⛔ SPLIT 화면 구성 절대 금지
불가피할 경우: 씬 분리 (씬 N-A / 씬 N-B 별도 생성)
```

## E.2 I2V PROMPT 표준 양식 (V2.0 완전판)

```
[이미지 업로드]
@Image1: scene[N]_board.jpg (스토리보드 시트)
@Image2: charactersheet_ALL.jpg (캐릭터 시트)

IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
Each numbered panel inside @Image1 is a SHOT to render.
Render each panel as a finished [STYLE NAME] animated scene
(NOT as pencil sketch — translate the rough sketch into final illustrated style).

[N] shots, 10 seconds total, [9:16 OR 16:9]

──────────────────────────────
@Image1 Panel 01 as Shot 1:
[배경 먼저 — 장소·조명·분위기 1줄]
Camera: [무브 1개 — 룰 5]
[캐릭터 구체적 신체 동작 — 룰 10 어느 손/발/방향/속도/표정]
[나레이션 감정 태그] "[한국어 나레이션 — 이 패널 분량]"

[대사 있을 시]
Character A (Korean [gender], age [XX], [감정 톤]):
"[대사]"

[대사 없는 캐릭터]
[Character B does NOT speak. Mouth stays completely closed. Only [행동].]

──────────────────────────────
@Image1 Panel 02 as Shot 2:
(동일 구조)

──────────────────────────────
@Image1 Panel 03 as Shot 3 (필요 시):
(동일 구조)

──────────────────────────────
speak loudly and clearly, strong vocal projection, no whispering,
confident and audible tone throughout.

[전체 분위기 1줄]

──────────────────────────────
[한국어 립싱크 강제 — 룰 7]
Korean dialogue lip-sync, accurate mouth movement matching Korean phonemes.
Visible mouth opening and closing synced to Korean syllable rhythm.
Lip movement must follow Korean phonetic patterns (not English timing).
Mouth area must be visible and unobstructed during dialogue.

──────────────────────────────
[AUDIO RULES]
Crystal clear studio-quality voice recording.
Natural and clean voice delivery.
No background music. No BGM. No melody of any kind.
No hiss. No noise. No distortion. No reverb. No echo.
No ambient sound bed. No atmosphere loop.
Perfectly synchronized — voice matches action on screen.
[FEMALE/MALE NARRATOR VOICE ONLY] — do NOT switch to opposite gender.
Voice: Korean [gender], age [XX], [음역] tone, slightly slow pace, [감정 톤].
NOT audiobook style. NOT dramatic acting. Calm and real.
Consistent tone throughout — no mid-scene tone change.

──────────────────────────────
[Voice Performance] ⭐ V2.0 신규 (PART 24)
Type: Korean [gender] documentary narrator, [연령대]
Overall emotion: [이 씬의 메인 감정]

Sentence 1: '[나레이션 첫 문장]'
→ Tempo: [속도 — slow/measured/fast]
→ Tone: [warm / cold / urgent / authoritative]
→ Emphasis: [강조 단어] [어떻게 — 늘림/낮춤]
→ Voice end direction: [drop / rise / trail off]

Sentence 2: '[나레이션 둘째 문장]'
→ Tempo: [속도]
→ Tone: [톤]
→ Emphasis: [강조 단어]
→ Voice end direction: [종결 방향]

Overall texture: [전체 텍스처 — slight husky / clear / breathy]

──────────────────────────────
[SOUND EFFECTS]
[효과음 1] — [타이밍 또는 "from Xs to Ys"]
[효과음 2] — [타이밍]
(최대 3개. 없으면 [Complete silence])

SFX: [구체적 환경음 + 효과음]
BGM: no music

──────────────────────────────
[연속성 4항목] ⭐ V2.0 신규
SPACE CONTINUITY: All elements consistent with scene location.
CHARACTER CONTINUITY: Same characters as @Image2 reference.
PROP CONTINUITY: Props consistent unless explicitly changed.
TIME CONTINUITY: Same time of day lighting throughout.

──────────────────────────────
[고정 문구 — 항상 포함 — 룰 6]
Render in [STYLE NAME]
(NOT pencil sketch — convert rough storyboard to final [스타일명] art).
Frame composition matches @Image1 panels exactly.

Maintain exact character appearance from @Image2 throughout.
No deformation or drift. Face identity locked. Clothing unchanged.
Preserve exact composition and colors from @Image1.
Follow composition guidance from @Image1 storyboard panels.

10 seconds. [9:16 OR 16:9].
```

## E.3 카메라 무브 사전 (Shot당 1개만)

| 무브 | 영문 키워드 | 감정 |
|---|---|---|
| 푸시인 | `slow push-in` | 압박, 내면 |
| 풀백 | `slow pull-back` | 고독, reveal |
| 정지 | `locked-off static camera` | 긴장 |
| 핸드헬드 | `natural handheld sway` | 현장감 |
| 트래킹 | `lateral tracking shot` | 이동 |
| 크레인 | `slow crane descend` | 장대함 |
| 오르빗 | `slow 360 orbit` | 히어로샷 |
| 랙포커스 | `rack focus from foreground to background` | 관심 전환 |
| 줌인 | `slow zoom in to face` | 클라이맥스 |
| 줌아웃 | `slow zoom out to reveal context` | 진실 폭로 |
| 하드컷 | `hard cut to [next shot]` | 임팩트 |
| 매크로 푸시 | `macro push-in to detail` | 증거 강조 |
| 매치컷 | `match cut from [A] to [B]` | 시대 매치 |
| 틸트업 | `slow tilt up` | 권위·신성 |

⚠ 카메라 장비명 사용 금지 (Sony A7, Canon C300 등 → AI 혼란)

---

# 📌 SECTION F — 오디오 시스템

## F.0 핵심 원칙

```
1. Grok I2V V2 포맷 사용 (역할명 + 괄호 지시어 + 큰따옴표 대사)
2. TTS 4요소 명시 강제 (성별·연령·음역·톤) — 룰 8
3. Voice Performance 문장별 명시 — V2.0 신규 (PART 24)
4. 나레이터 성별은 대본 시점에 따라 전 씬 일관 고정
5. BGM 절대 금지 — 효과음(SFX)만 허용
6. 한국어 립싱크 강제 (룰 7)
7. 볼륨 강제 (룰 11)
```

## F.1 Grok I2V 오디오 포맷 (V2)

### F.1-1 기본 양식

```
포맷 규칙:
- 역할명 + 괄호 지시어 + 큰따옴표 대사
- 괄호는 역할명 뒤에만. 대사 앞 괄호 절대 금지.
- 한 씬 안에 여러 발화자가 있어도 동일 포맷 유지

예시:
Narrator (Korean male, age 50, calm documentary tone):
"30년이 지나고 나서야 그가 깨달았습니다."

Wife (Korean female, age 60, with quiet sadness):
"오늘이 무슨 날이에요."

Husband (Korean male, age 65, hesitant and surprised):
"아... 그게 오늘이었나."
```

### F.1-2 발화자 라벨 표준

```
주요 역할 라벨:
- Narrator    (나레이션)
- Wife        (아내)
- Husband     (남편)
- Mother      (어머니)
- Father      (아버지)
- Son         (아들)
- Daughter    (딸)
- Friend      (친구)
- Stranger    (낯선 사람)
- Doctor      (의사)
- Character A/B/C/D (사용자 정의)
```

### F.1-3 대사 없는 캐릭터 명시

```
[Husband does NOT speak. Mouth stays completely closed. Only watching the wife.]
[Daughter does NOT speak. Mouth stays completely closed. Only crying silently.]

⚠ 이 명시 없으면 I2V가 엉뚱한 인물에게 대사 붙임
```

## F.2 Voice Performance 문장별 표준 ⭐ (V2.0 신규 / PART 24)

### 표준 양식

```
[Voice Performance]
Type: Korean [gender] documentary narrator, [연령대]
Overall emotion: [이 씬의 메인 감정]

Sentence 1: '[문장]'
→ Tempo: [속도 — slow/measured/fast]
→ Tone: [warm / cold / urgent / authoritative]
→ Emphasis: [강조 단어] [어떻게 — 늘림/낮춤]
→ Voice end direction: [drop / rise / trail off]

Sentence 2: '[문장]'
→ ... (동일 형식)

Overall texture: [전체 텍스처 — slight husky / clear / breathy]
```

### 씬 유형별 톤 매핑

```
[후킹 씬]
Overall emotion: urgent threat (또는 quiet shock)
Tempo: measured but firm
Tone: cold authoritative
Emphasis: 핵심 충격 단어 (예: "5년 동안", "한 번도")
End direction: drop heavy

[통념 박살 / 반전 씬]
Overall emotion: corrective firmness
Tempo: medium
Tone: confident corrective
Emphasis: "그런데", "하지만"
End direction: rise slight

[증거 폭격 / 사실 진술 씬]
Overall emotion: revelation
Tempo: brisk
Tone: warm authoritative
Emphasis: 수치, 연도
End direction: weighted statement

[감정 축적 / Agitation 씬]
Overall emotion: building quiet tension
Tempo: slowing
Tone: warm with weight
Emphasis: 행동 동사
End direction: weighted drop

[킬러라인 / Fix 씬]
Overall emotion: quiet revelation
Tempo: slowest
Tone: warm reflective
Emphasis: 마지막 단어
End direction: long quiet drop

[시청자 호명 / 엔딩 씬]
Overall emotion: intimate connection
Tempo: slower (10% 느림)
Tone: warm soft
Emphasis: "당신", "오늘"
End direction: gentle trail off
```

## F.3 AUDIO RULES 블록 (씬마다 복붙)

```
AUDIO RULES:
Crystal clear studio-quality voice recording.
Natural and clean voice delivery.
No background music. No BGM. No melody of any kind.
No hiss. No noise. No distortion. No reverb. No echo.
No ambient sound bed. No atmosphere loop.
Perfectly synchronized — voice matches action on screen.
[FEMALE/MALE NARRATOR VOICE ONLY] — do NOT switch to opposite gender.
Voice: Korean [gender], age [XX], [음역] tone,
slightly slow pace, [감정 톤].
NOT audiobook style. NOT dramatic acting. Calm and real.
Consistent tone throughout — no mid-scene tone change.
Speak loudly and clearly, no whispering.
```

⛔ **금지 단어** (남성 자동 전환 트리거):
- "documentary standard"
- "professional narration quality" (단독 사용)

✅ **대체 표현**:
- "Korean [female/male] narrator voice"
- "warm intimate voice"
- "natural conversational tone"

## F.4 효과음(SFX) 레퍼런스 풀

### F.4-1 문·공간
```
Wooden door opening slowly — single creak
Wooden door closing — soft thud, no echo
Door knock — 3 times, gentle
Footsteps on wooden floor — slow, measured
Footsteps on gravel path — quiet crunch
Footsteps on stone — hollow, distant
Chair scraping on floor — once, brief
Paper rustling — single sheet, soft
```

### F.4-2 자연
```
Wind through bare trees — low, distant
Single leaf falling — near silence
Rain on window — very faint, far away
Single water drop — isolated, clear
Snow falling — complete silence
```

### F.4-3 감정·오브젝트
```
Single bell strike — distant, fades slowly
Clock ticking — slows and stops
Candle flicker — faint wax and flame
Pen scratching on paper — brief, purposeful
Charcoal on paper — soft friction, very faint
Paper fold — once, clean
Photograph turning — single soft sound
Ring placed on table — soft metallic click
```

### F.4-4 완전한 침묵
```
[SILENCE] — no sound at all for X seconds
[COMPLETE SILENCE] — total quiet, voice only
```

## F.5 BGM 금지 강제 명시

I2V 프롬프트 오디오 섹션 끝에 항상 포함:

```
No music. No BGM. No melody.
Scene-appropriate sound effects only.
(e.g., door closing, footsteps, wind through trees)

SFX: [구체적 환경음]
BGM: no music
```

---

# 📌 SECTION G — 씬 패키지 표준 출력 포맷 (V2.0 통합형)

각 씬은 아래 표준 양식으로 출력. 이미지 프롬프트 + I2V 프롬프트 양쪽 통합.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
씬 [N/총씬수] | 10초 | [블록명] | [챕터명] | [STYLE NAME]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

【씬 정보 + 연출 의도】
장소: [구체적 장소 + 시대]
등장인물: [Character A, B, ...]
나레이션 (시각 표기): "[원문 그대로]"
나레이션 글자수: __자 ✅ (목표 60~80자)
핵심 액션: [이 씬이 시각적으로 보여주는 것 1줄]
연출 의도: [이 씬이 감정적으로 전달하는 것 1줄]
패널 구성:
  Panel 01 [0s — 샷 종류]: [핵심 동작 1줄] / [연출 노트]
  Panel 02 [5s or 3.3s — 샷 종류]: [핵심 동작 1줄] / [연출 노트]
  (Panel 03 [6.6s — 샷 종류]: [핵심 동작 1줄] / [연출 노트])
표정 코드: [각 캐릭터 시그니처 표정]
TTS 톤: [성별][연령][음역][감정] — "남성 30대, 중음, 차분한 관찰자"
립싱크 강제: ✅ 정면/3/4 각도 + 입 보임 확보
MOOD: [SUNSET-AMBER / CANDLELIGHT-WARM / DAWN-MYSTIC / MORNING-GOLDEN]

──────────────────────────────────────────
【A. 나노바나나2 스케치보드 프롬프트】
──────────────────────────────────────────

[이미지 레퍼런스]
@Image2: charactersheet_ALL.jpg

[STYLE TARGET — 패널 안쪽 최종 렌더링 스타일]
[A.2 풀텍스트 — 선택한 스타일]
(이 스타일은 최종 I2V 단계에서 적용. 스토리보드 시트 자체는 연필 스케치)

[SPATIAL DESIGN]
Location: ___
N wall: ___
S wall: ___
E side: ___
W side: ___
CHARACTER A position: facing ___
CHARACTER B position: facing ___
Props (locked):
- ___
- ___
Panel별 배경:
Panel 1 BG: ___
Panel 2 BG: ___
Panel 3 BG: ___ (해당 시)

[CHARACTER APPEARANCE LOCK — 등장 캐릭터마다]
Character A:
[B.2 LOCK 블록 전체]

Character B:
[B.2 LOCK 블록 전체]

[STORYBOARD SHEET 구조 — 픽사식]
Hand-drawn pencil and ink storyboard sheet,
loose gestural pencil sketches with rough graphite lines,
NO color rendering inside panels (black and white pencil only,
except small color palette swatches at bottom),
NO finished illustration quality,
NO digital art polish,
authentic film production storyboard aesthetic,
white paper background with slight texture,
each panel framed with thin red rectangle (camera frame indicator),
blue arrows showing movement / breath / energy direction,
handwritten English annotations beside each panel,
character casting reference column on RIGHT side,
bottom section with Notes / Camera Story / Color Palette in handwritten style.

[Layout]
Title at top (handwritten): "[씬 제목] — [작품명]"
Subtitle: "Scene [N]/[Total] — [블록명]"
Legend: "□=Camera/Framing  →=Movement/Energy  ⬤=Character"

Main panel grid (centered, 70% width):
- 9:16 shorts: [N] panels stacked vertically, each panel 16:9 within
- 16:9 longform: [N] panels in horizontal row OR 2x2 grid for 4 panels

[패널별 상세]
Panel 01 [0s — Shot 종류]:
- Description: [한 줄 액션]
- Camera frame (red box): [구도]
- Movement arrow (blue): [방향]
- Annotation (right of panel): "[연출 노트 2-3줄 / BG: 배경]"
- Background: [C.2 매핑된 배경]

Panel 02 [5s or 3.3s — Shot 종류]:
(동일 구조)

Panel 03 (필요 시):
(동일 구조)

RIGHT COLUMN (Character Design + Casting):
Title: "CHARACTER DESIGN + CASTING"
[해당 씬 등장 캐릭터만]
"CHAR A — [역할], [성격 키워드]" [small portrait sketch]
"CHAR B — [역할], [성격 키워드]" [small portrait sketch]
"Match @Image2 for ALL appearances"

BOTTOM SECTION:
LEFT BOX — "NOTES / FLOW INTENTIONS":
- "[나레이션 핵심 요약]"
- "[블록 분위기]"
- "Draw EXACTLY what narration says"

CENTER BOX — "CAMERA / STORY NOTES":
- "Panel→Panel: HARD CUT each"
- "Each panel = [N]s"
- "0s already in motion — NO build-up"

RIGHT BOX — "COLOR PALETTE":
- 4-5 color swatches
- [Slate#2E4A5C] "Cold" 식 손글씨 라벨

[BOTTOM-RIGHT INSET — SPATIAL DESIGN 평면도]
TOP-DOWN floor plan (15% of sheet area):
- 4 walls labeled (N/S/E/W)
- Character positions: A, B as labeled circles
- Camera positions: 📷₁ 📷₂ 📷₃
- Props as small labeled rectangles
- Title: "FLOOR PLAN" handwritten

[씬 1 전용 — AI 생성 고지]
[OVERLAY TEXT — SCENE 1 ONLY]
Text: "본 영상은 AI 기술로 제작된 창작 영상입니다."
Position: Top center, 3% from top
Size: 80% screen width, subtitle level
Color: Black 90% opacity
Font: Clean gothic
Duration: Scene 1 only (10 seconds)

[NEGATIVE]
NO color rendering inside panels (pencil only — except palette swatches),
NO finished illustration quality,
NO digital painting, NO clean vector lines,
NO 3D rendering, NO photorealistic backgrounds inside panels,
NO scene number watermark inside panels,
NO English meta-tags floating outside annotations,
NO speech bubbles, NO character name labels inside panels,
NO channel logo, NO channel watermark,
characters must match @Image2 reference style.

[비율]
9:16 vertical 1080×1920 (쇼츠)
또는 16:9 horizontal 1920×1080 (롱폼)

──────────────────────────────────────────
【B. 그록 Aurora I2V 프롬프트】
──────────────────────────────────────────

[이미지 업로드]
@Image1: scene[N]_board.jpg
@Image2: charactersheet_ALL.jpg

IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
Each numbered panel inside @Image1 is a SHOT to render.
Render each panel as a finished [STYLE NAME] animated scene
(NOT as pencil sketch — translate the rough sketch into final illustrated style).

[N] shots, 10 seconds total, [9:16 OR 16:9]

@Image1 Panel 01 as Shot 1:
[배경 먼저 — 장소·조명·분위기 1줄]
Camera: [무브 1개]
[캐릭터 구체적 신체 동작 — 룰 10 어느 손/발/방향/속도/표정]

Narrator (Korean [gender], age [XX], [감정 톤]):
"[한국어 나레이션 — 이 패널 분량]"

[대사 있을 시]
Character A (Korean [gender], age [XX], [감정 톤]):
"[대사]"

[대사 없는 캐릭터]
[Character B does NOT speak. Mouth stays completely closed. Only [행동].]

@Image1 Panel 02 as Shot 2:
(동일 구조)

@Image1 Panel 03 as Shot 3 (필요 시):
(동일 구조)

speak loudly and clearly, strong vocal projection, no whispering,
confident and audible tone throughout.

[전체 분위기 1줄]

[한국어 립싱크 강제]
Korean dialogue lip-sync, accurate mouth movement matching Korean phonemes.
Visible mouth opening and closing synced to Korean syllable rhythm.
Lip movement must follow Korean phonetic patterns (not English timing).
Mouth area must be visible and unobstructed during dialogue.

[AUDIO RULES]
Crystal clear studio-quality voice recording.
No background music. No BGM. No melody of any kind.
No hiss. No noise. No distortion. No reverb. No echo.
[FEMALE/MALE NARRATOR VOICE ONLY] — do NOT switch to opposite gender.
Voice: Korean [gender], age [XX], [음역] tone, slightly slow pace, [감정 톤].
NOT audiobook style. NOT dramatic acting. Calm and real.
Consistent tone throughout — no mid-scene tone change.

[Voice Performance] ⭐ V2.0 신규
Type: Korean [gender] documentary narrator, [연령대]
Overall emotion: [메인 감정]

Sentence 1: '[나레이션 첫 문장]'
→ Tempo: [속도] | Tone: [톤] | Emphasis: [단어] | End: [종결]

Sentence 2: '[나레이션 둘째 문장]'
→ Tempo: [속도] | Tone: [톤] | Emphasis: [단어] | End: [종결]

Overall texture: [전체 텍스처]

[SOUND EFFECTS]
[효과음 1] — [타이밍]
[효과음 2] — [타이밍]
(최대 3개)

SFX: [구체적 환경음]
BGM: no music

[연속성 4항목]
SPACE CONTINUITY: All elements consistent with scene location.
CHARACTER CONTINUITY: Same characters as @Image2 reference.
PROP CONTINUITY: Props consistent unless explicitly changed.
TIME CONTINUITY: Same time of day lighting throughout.

[고정 문구]
Render in [STYLE NAME]
(NOT pencil sketch — convert rough storyboard to final [스타일명] art).
Frame composition matches @Image1 panels exactly.

Maintain exact character appearance from @Image2 throughout.
No deformation or drift. Face identity locked. Clothing unchanged.
Preserve exact composition and colors from @Image1.
Follow composition guidance from @Image1 storyboard panels.

10 seconds. [9:16 OR 16:9].

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

# 📌 SECTION H — 검수 시스템 (3단계 + 자동 검증)

## H.0 L.0 사전 검수 (씬 작업 전 필수)

### H.0-1 씬 수 계산 (1씬 60~80자 새 표준)

```
숏폼:
  대본 총 글자수 ÷ 70 = 평균 씬 수
  예: 1050자 대본 → 약 15씬

롱폼:
  대본 총 글자수 ÷ 70 = 평균 씬 수
  예: 7000자 대본 → 약 100씬

계산 양식:
대본 글자수: [  ]자
÷ 70자 (평균) =
평균 씬 수: [  ]씬

⚠ 60자 미만 씬 → 인접 씬과 병합
⚠ 80자 초과 씬 → 씬 분리
```

### H.0-2 대본 구간 분할표 작성

```
씬 단위로 대본 미리 분할:
씬 01 | [나레이션 텍스트] | [자수]자 | [패널 수]
씬 02 | [나레이션 텍스트] | [자수]자 | [패널 수]
...

체크:
- 80자 초과 구간 = 씬 분리
- 60자 미만 구간 = 인접 씬과 합치거나 행동으로 채움
- 전체 구간 합산 = 원본 대본과 일치
- 각 씬 패널 수 결정 (룰 12 — 60~70 → 2패널 / 70~80 → 3패널)
```

### H.0-3 스타일·배경 확정

```
□ 스타일 결정 (디폴트 Komiko Hybrid 또는 명시)
□ 배경 옵션 3~5개 사용자에게 제시 + 선택 받음
□ MOOD 프리셋 비율 확인
□ 화면비 결정 (9:16 숏폼 / 16:9 롱폼)
```

### H.0-4 캐릭터시트 ALL 생성

```
□ 등장인물 전원 LOCK 블록 완성
□ 9패널 3 ROW 마스터 시트 프롬프트 작성
□ charactersheet_ALL.jpg 생성 완료
□ 모든 씬 @Image2 = 이 파일
```

## H.1 L.1 씬별 즉시 검수 (씬 완성 직후)

```
[글자수·타이밍]
□ 나레이션 60~80자 범위?
□ 패널 수 룰 12 준수 (60~70 → 2패널 / 70~80 → 3패널)?

[캐릭터 일관성]
□ 캐릭터 LOCK 블록 — 원본과 한 단어도 다르지 않은가?
□ 등장 캐릭터 전원 LOCK 블록 삽입했는가?
□ "Same room/sofa/position" 표현 없는가?

[공간 설계]
□ 입체 공간 평면도 그렸는가?
□ 스케치보드 우하단 인셋에 평면도 내장 명시?
□ 각 캐릭터 위치 + 향한 방향 정했는가?
□ Panel별 배경 매핑 완료했는가?
□ 마주보는 두 인물 = 같은 배경 X 인가?
□ 소품 위치 픽스됐는가?

[스케치보드 시트 5요소]
□ 빨간 박스 / 파란 화살표 / 손글씨 주석 명시?
□ 캐릭터 캐스팅 컬럼 명시?
□ 컬러 팔레트 4-5개 명시?
□ 카메라 노트 명시?
□ SPATIAL DESIGN 인셋 명시?

[I2V 12개 룰]
□ 룰 1: 외관 묘사 0건?
□ 룰 2: 배경 → 전경 순서?
□ 룰 3: 타임코드 0건 (I2V 내부)?
□ 룰 4: "IMPORTANT: HAND-DRAWN STORYBOARD" 명시?
□ 룰 5: 카메라 무브 Shot당 1개?
□ 룰 6: 고정 문구 5종 포함?
□ 룰 7: 한국어 립싱크 강제 블록 포함?
□ 룰 8: TTS 4요소 명시?
□ 룰 9: Render in [STYLE] 명시?
□ 룰 10: 행동 구체화 (손/발/방향/속도/표정)?
□ 룰 11: "Speak loudly and clearly" 포함?
□ 룰 12: 패널 수 룰 준수?

[Voice Performance]
□ Type 명시?
□ Overall emotion 명시?
□ Sentence별 Tempo/Tone/Emphasis/End 4요소?
□ Overall texture 명시?

[오디오]
□ AUDIO RULES 블록 전체 삽입?
□ FEMALE/MALE NARRATOR VOICE ONLY 명시?
□ "documentary standard" 0건?
□ Grok V2 포맷 (역할명 + 괄호 + 큰따옴표)?
□ 대사 없는 캐릭터 명시?
□ SFX 이 씬에 맞게 개별 명시?
□ "BGM: no music" 명시?

[연속성 4항목]
□ SPACE/CHARACTER/PROP/TIME CONTINUITY 명시?

[씬 1 전용]
□ AI 생성 고지 OVERLAY TEXT 포함?
```

## H.2 L.2 전체 대조 검수 (최종 제출 전 필수)

### H.2-1 대본 누락 라인 검수 ★

```
원본 대본을 한 줄씩 읽으며 어느 씬에 배치됐는지 확인:

원본 라인 1 → 씬 [  ] 있음 ✅
원본 라인 2 → 씬 [  ] 있음 ✅
...
전체 라인 확인 → 누락 없음 ✅

⚠ I2V 프롬프트의 Narrator/Character 큰따옴표 안 텍스트만 대조
⚠ "있을 것이다" 기억 의존 금지 — 실제 텍스트 대조
```

### H.2-2 씬 연속성 검수

```
□ 씬 번호 01부터 순서대로 이어지는가?
□ 같은 장소 씬들 — 배경 묘사 일치?
□ 캐릭터 LOCK 블록 — 전 씬 100% 동일?
□ "Same" 표현 0건?
□ 4가지 연속성 (SPACE/CHARACTER/PROP/TIME) 명시 일관?
```

### H.2-3 치명 오류 검수 (전체 재작성 기준)

```
□ 캐릭터 LOCK 블록 누락 또는 단어 변경
□ 씬 1 AI 방어 문구 없음
□ BGM 포함
□ 대본 누락 라인 존재
□ 나레이션 80자 초과 씬 존재
□ "Same" 표현 존재
□ "mumble/whisper/murmur" 단어 존재
□ 평면도 없이 씬 작업
□ 마주보는 두 인물 같은 배경
□ 패널 = Shot 명시 문구 누락
```

### H.2-4 중요 오류 검수 (부분 수정 기준)

```
□ 패널 수 룰 12 위반
□ 카메라 무브 Shot당 2개 이상
□ 타임코드 사용 (I2V 내부)
□ 외관 재묘사 포함
□ 카메라 장비명 사용
□ 한국어 립싱크 블록 누락
□ 볼륨 강제 누락
□ Voice Performance 블록 누락
□ 고정 문구 누락
□ TTS 성별·연령 누락
□ 효과음 미명시
□ 영상 설명 AI 공시 누락
□ 스케치보드 5요소 누락
□ SPATIAL DESIGN 인셋 누락
```

## H.3 자동 검증 코드 (Python)

```python
import re

def validate_visual_package(content, format_type='shorts'):
    """
    format_type: 'shorts' or 'longform'
    """
    errors = []
    warnings = []
    
    # 1. 씬 수 검증
    scenes = re.findall(r'씬 (\d+)/(\d+)', content)
    if not scenes:
        errors.append("씬 번호 형식 없음")
    
    # 2. 1씬 60~80자 검증
    narration_lines = re.findall(r'나레이션 글자수[::]?\s*(\d+)자', content)
    for cnt in narration_lines:
        n = int(cnt)
        if n > 80:
            errors.append(f"나레이션 {n}자 — 80자 초과")
        elif n < 60:
            warnings.append(f"나레이션 {n}자 — 60자 미만 (병합 또는 행동 보강 권장)")
    
    # 3. "Same" 표현 검색
    same_count = len(re.findall(r'\bSame (room|sofa|position|background|as scene)\b', 
                                 content, re.IGNORECASE))
    if same_count > 0:
        errors.append(f"'Same' 표현 {same_count}건 — 전부 독립 묘사 변경 필요")
    
    # 4. "documentary standard" 검사
    doc_standard = content.count('documentary standard')
    if doc_standard > 0:
        errors.append(f"'documentary standard' {doc_standard}건 — 남성 자동 트리거")
    
    # 5. "mumble/whisper/murmur" 검사
    bad_voice = re.findall(r'\b(mumble|whisper|murmur|mumbled|whispered|murmured)\b',
                            content, re.IGNORECASE)
    bad_voice = [w for w in bad_voice if w.lower() not in ['no whispering']]
    if bad_voice:
        errors.append(f"립싱크 깨짐 단어: {bad_voice}")
    
    # 6. 한국어 립싱크 블록
    lip_sync_count = content.count('Korean dialogue lip-sync')
    
    # 7. 볼륨 강제
    volume_count = content.count('speak loudly and clearly') + content.count('Speak loudly and clearly')
    
    # 8. 패널 = Shot 명시
    panel_shot_count = content.count('IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET')
    
    # 9. BGM 금지 검사
    bgm_neg = content.count('No BGM') + content.count('BGM: no music') + content.count('No music')
    
    # 10. 화면비 일관성
    if format_type == 'shorts':
        if '16:9 horizontal' in content and content.count('16:9 horizontal') > content.count('9:16 vertical'):
            errors.append("쇼츠에 16:9 horizontal 우세")
    else:
        if '9:16 vertical' in content and content.count('9:16 vertical') > content.count('16:9 horizontal'):
            errors.append("롱폼에 9:16 vertical 우세")
    
    # 11. TTS 4요소 명시 (TTS 톤 라인)
    tts_lines = re.findall(r'TTS 톤[::]\s*([^\n]+)', content)
    incomplete_tts = []
    for line in tts_lines:
        if not re.search(r'(남성|여성|female|male|Female|Male)', line):
            incomplete_tts.append(f"성별 누락: {line[:50]}")
        if not re.search(r'\d+대|\d+s\b|age \d+', line):
            incomplete_tts.append(f"연령 누락: {line[:50]}")
    for item in incomplete_tts[:5]:
        errors.append(item)
    
    # 12. Voice Performance 블록
    vp_count = content.count('Voice Performance')
    
    # 13. SPATIAL DESIGN
    spatial_count = content.count('SPATIAL DESIGN')
    
    # 14. 캐릭터 LOCK 블록
    lock_count = content.count('APPEARANCE LOCK')
    
    # 15. 씬 1 AI 공시
    has_overlay = 'OVERLAY TEXT — SCENE 1' in content or '본 영상은 AI 기술로' in content
    if not has_overlay:
        errors.append("씬 1 AI 생성 고지 OVERLAY TEXT 누락")
    
    # 16. 카메라 장비명
    camera_brands = re.findall(r'\b(Sony|Canon|RED|Arri|GoPro)\s*[A-Z0-9]+\b', content)
    if camera_brands:
        errors.append(f"카메라 장비명 {camera_brands}")
    
    return {
        'errors': errors,
        'warnings': warnings,
        'pass': len(errors) == 0,
        'stats': {
            '씬 수': len(scenes),
            '립싱크 블록': lip_sync_count,
            '볼륨 강제': volume_count,
            '패널=Shot 명시': panel_shot_count,
            'BGM 금지': bgm_neg,
            'Voice Performance': vp_count,
            'SPATIAL DESIGN': spatial_count,
            'LOCK 블록': lock_count,
        }
    }


# 사용 예시
result = validate_visual_package(content, format_type='shorts')
if result['pass']:
    print("✅ 검수 통과")
else:
    print(f"❌ 검수 실패 — 에러 {len(result['errors'])}건")
    for e in result['errors']:
        print(f"  - {e}")
if result['warnings']:
    print(f"⚠ 경고 {len(result['warnings'])}건")
print(f"통계: {result['stats']}")
```

## H.4 100점 만점 자체 평가표 (V2.0 확장)

```
═══════════════════════════════════════════════
✅ 검수 결과: __ / 100점
───────────────────────────────────────────────

[캐릭터 일관성 — 총 15점]
캐릭터시트 ALL 9패널 3 ROW 완성도   : 5/5
LOCK 블록 매 씬 동일 (한 단어도 안 다름) : 5/5
"Same" 표현 0건                    : 5/5

[공간 설계 — 총 10점]
SPATIAL DESIGN 평면도 사전 작성    : 3/3
스케치보드 우하단 인셋 내장        : 3/3
Panel별 배경 매핑 (마주보면 다른 BG) : 4/4

[스케치보드 시트 5요소 — 총 15점]
빨간 박스 + 파란 화살표 + 손글씨 주석 : 3/3
캐릭터 캐스팅 컬럼                 : 3/3
컬러 팔레트 4-5개                  : 3/3
카메라 노트                        : 3/3
픽사식 콘티 구조                   : 3/3

[I2V PROMPT 12개 룰 — 총 30점]
룰 1: 외관 묘사 0건                : 3/3
룰 2: 배경 → 전경 순서             : 2/2
룰 3: 타임코드 0건                 : 2/2
룰 4: 패널 = Shot 명시 ⭐           : 3/3
룰 5: 카메라 무브 Shot당 1개       : 2/2
룰 6: 고정 문구 5종                : 3/3
룰 7: 한국어 립싱크 강제 ⭐         : 3/3
룰 8: TTS 4요소 ⭐                 : 3/3
룰 9: Render in [STYLE]            : 2/2
룰 10: 행동 구체화 ⭐               : 3/3
룰 11: 볼륨 강제 ⭐                 : 2/2
룰 12: 패널 수 룰                  : 2/2

[오디오 — 총 15점]
Grok V2 포맷                       : 3/3
TTS 4요소 명시                     : 3/3
"documentary standard" 0건         : 2/2
FEMALE/MALE VOICE ONLY 강조        : 2/2
Voice Performance 문장별 ⭐         : 3/3
SFX 씬별 개별 + BGM 금지           : 2/2

[연속성 4항목 — 총 5점]
SPACE/CHARACTER/PROP/TIME ⭐        : 5/5

[운영 — 총 10점]
씬 1 AI 공시 OVERLAY TEXT          : 3/3
대본 라인 누락 0건                 : 4/4
1씬 60~80자 새 표준 준수           : 3/3

═══════════════════════════════════════════════
총 100점

⛔ 90점 미만 시 부분 수정 필수
⛔ 치명 오류 1건 이상 시 재작성
✅ 95점 이상 통과
```

---

# 📌 SECTION I — 작업 워크플로우 (V2.0)

```
STEP 0   대본 완성 + 95점 통과
   ↓
STEP 1   사전 검수 (Section H.0)
         ① 씬 수 계산 (대본 ÷ 70 평균)
         ② 대본 구간 분할표 (60~80자 기준)
         ③ 스타일·배경·화면비 사용자 확인
         ④ 캐릭터시트 ALL 9패널 프롬프트 생성
   ↓
STEP 2   캐릭터시트 ALL 실제 생성 (B.6)
         → 나노바나나2 실행
         → charactersheet_ALL.jpg 저장
   ↓
STEP 3   씬 단위 반복 작업 (Section G 양식)
         ┌─────────────────────────────┐
         │ a) SPATIAL DESIGN 평면도 (C.1~C.4) │
         │ b) 패널 수 결정 (D.2 / 룰 12)   │
         │ c) IMAGE PROMPT 작성 (D.7)     │
         │ d) 나노바나나2 → board.jpg     │
         │ e) I2V PROMPT 작성 (E.2)       │
         │    - 12개 룰 전체 적용         │
         │    - Voice Performance 문장별  │
         │    - 연속성 4항목             │
         │ f) 즉시 검수 (H.1)             │
         │ g) 그록 Aurora → 10초 클립     │
         └─────────────────────────────┘
         씬 1 ~ 씬 N 반복
   ↓
STEP 4   전체 대조 검수 (H.2)
         ① 대본 누락 라인 검수 ⭐
         ② 씬 연속성
         ③ 치명/중요 오류
   ↓
STEP 5   Python 자동 검증 (H.3)
   ↓
STEP 6   100점 자체 평가 (H.4)
         미통과 시 → STEP 3으로
   ↓
STEP 7   파일 출력 (Section J)
   ↓
STEP 8   영상 제작 실행
         캐릭터시트 ALL → 씬별 스케치보드 → 씬별 I2V → CapCut 편집
```

---

# 📌 SECTION J — 파일 출력 규칙

## J.1 작품당 3파일 구조 (V2.0)

```
📄 파일1: 캐릭터시트 ALL (.md)
  파일명: 01_캐릭터시트_프롬프트.md
  포함:
  - 캐릭터시트 ALL 9패널 3 ROW 프롬프트
  - 캐릭터별 개별 LOCK 블록 (씬 작업용 복붙 원본)
  
📄 파일2: 씬 패키지 본문 (.md) — 분량 크면 분할
  파일명: 02_씬패키지_본문.md (또는 02a/02b 분할)
  포함:
  - 사전 준비 체크리스트
  - SPATIAL DESIGN (전 공간 평면도)
  - 씬 1~N 통합 패키지 (Section G 양식)
  
📄 파일3: SEO + 썸네일 (.md)
  파일명: 03_SEO_썸네일.md
  포함:
  - 추천 제목 3개
  - 영상 설명문
  - 해시태그
  - 썸네일 3안 (A/B/C)
```

## J.2 파일 작성 후 필수 작업

```
1. /mnt/user-data/outputs/ 폴더로 복사
2. Python 자동 검증 실행
3. present_files 호출
4. 사용자에게 다음 단계 안내
```

---

# 📌 SECTION K — 절대 금지 규칙 요약

```
[캐릭터]
⛔ 시그니처 패밀리 캐릭터 (대본별 새로 생성)
⛔ 캐릭터 LOCK 블록 단어 변경
⛔ 등장 캐릭터 LOCK 블록 누락
⛔ 다인물 한 블록에 합치기

[공간]
⛔ 평면도 없이 씬 작업
⛔ 스케치보드 우하단 인셋 누락
⛔ 마주보는 두 인물 같은 배경
⛔ 같은 씬 내 인테리어/소품 변경
⛔ "Same room/sofa/position" 표현

[이미지 프롬프트 — 스케치보드]
⛔ STYLE TARGET 누락
⛔ @Image2 레퍼런스 누락
⛔ SPATIAL DESIGN 블록 누락
⛔ 5요소 (빨간박스/파란화살표/주석/캐스팅/팔레트) 누락
⛔ 패널 안에 색칠 (러프 연필만)
⛔ 완성된 일러스트 퀄리티
⛔ 네거티브 누락

[I2V 프롬프트]
⛔ 룰 1~12 위반
⛔ 타임코드 사용 (I2V 내부)
⛔ 외관 재묘사
⛔ 카메라 무브 Shot당 2개 이상
⛔ 카메라 장비명 (Sony A7 등)
⛔ 패널 = Shot 명시 문구 누락 ⭐
⛔ 한국어 립싱크 블록 누락
⛔ 볼륨 강제 누락
⛔ 행동 지시 추상적 (룰 10)
⛔ 고정 문구 5종 누락
⛔ 무조건 3패널

[오디오]
⛔ BGM 포함
⛔ "documentary standard" 단어
⛔ "mumble/whisper/murmur" 단어
⛔ TTS 4요소 누락
⛔ Voice Performance 누락 ⭐
⛔ FEMALE/MALE VOICE ONLY 강조 누락
⛔ Grok V2 포맷 위반
⛔ 대사 없는 캐릭터 명시 누락

[운영]
⛔ 씬 1 AI 공시 OVERLAY TEXT 누락
⛔ 대본 라인 누락
⛔ 95점 미만 출력
⛔ 1씬 80자 초과
⛔ 검수 "완료" 거짓 보고
```

---

# 📌 SECTION L — 핵심 원칙 한 줄 정리

```
1. 캐릭터 일관성 = 캐릭터시트 ALL 9패널 + 매 씬 LOCK + @Image2 3중 방어
2. 공간 일관성 = 평면도 사전 + 스케치보드 우하단 인셋 + 카메라별 다른 배경
3. 스케치보드 = 픽사식 콘티 5요소 (빨간박스/파란화살/주석/캐스팅/팔레트)
4. I2V = 12개 룰 전체 / 패널 = Shot 명시 / 외관 묘사 X
5. 립싱크 = 정면/3-4 각도 + Korean phoneme 강제 + 입 가림 X
6. 오디오 = Grok V2 + TTS 4요소 + Voice Performance 문장별 + BGM X
7. 행동 = 추상 X, 손/방향/속도/표정 디테일 구체화 (룰 10)
8. 볼륨 = 속삭임 X, 크게 명확히 (룰 11)
9. 패널 수 = 60~70자 → 2패널 / 70~80자 → 3패널 (룰 12)
10. 검수 = "확인했다"만 인정 (기억 의존 X, 실제 라인 대조)
```

---

**END OF DOCUMENT**

통합 비주얼 제작 설계도 V2.0 — 2026.05
시간의 발굴자 v3.2 + Hamong TV V2.8 흡수
이미지 + I2V + 오디오 통합 파이프라인 / 쇼츠 + 롱폼 양쪽
1씬 60~80자 새 표준 / 픽사식 콘티 5요소 / I2V 12개 룰
시그니처 패밀리 제거 / 대본별 새 캐릭터 / 95점 통과 시스템

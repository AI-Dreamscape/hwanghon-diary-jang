# 🎬 통합 비주얼 제작 설계도 V1.0
## 이미지 생성 + I2V + 오디오 통합 파이프라인
## (대본 제외 — 비주얼 제작 전용)

> 통합 출처:
> - Shadow Sketch Production System V1.3 (시네마틱 T2V 시스템)
> - Hamong TV 통합 설계도 V2.8 (I2V 2단계 파이프라인 + 픽사 콘티)
>
> 통합 원칙:
> - I2V 2단계 방식을 메인 파이프라인으로 채택
> - 캐릭터 일관성은 캐릭터시트 ALL + 매 씬 LOCK 블록 이중 방어
> - 오디오는 Grok V2 포맷 + 한국어 립싱크 강제 통합
> - 입체 공간 설계도를 모든 씬에 강제
> - 시그니처 캐릭터 패밀리 (하몽/백자/분청 등) 전면 제거
> - 캐릭터는 대본별 새로 생성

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
STEP 1: 씬 수 계산 + 대본 구간 분할표
   ↓
STEP 2: 캐릭터 설계 + 캐릭터시트 ALL 생성
   ↓
STEP 3: 씬별 입체 공간 설계
   ↓
STEP 4: 씬별 IMAGE PROMPT (나노바나나2 스케치보드)
   ↓
STEP 5: 씬별 I2V PROMPT (그록 Aurora)
   ↓
STEP 6: 오디오 시스템 (TTS + 효과음)
   ↓
STEP 7: 자동 검증 + 출력
```

## 0.2 포맷 자동 분기

| 포맷 | 화면비 | 씬 수 (대본÷50) | 영상 길이 | 패널 구조 |
|---|---|---|---|---|
| 숏폼 | 9:16 (1080×1920) | 12씬+ | 약 2~3분 | 패널 세로 stack (2~3패널/씬) |
| 롱폼 | 16:9 (1920×1080) | 24씬+ | 약 5~15분 | 패널 그리드 (2~3 columns) |

⚠ 별도 지시 없으면 숏폼 기준 / 롱폼 요청 시 화면비 16:9 전환

## 0.3 절대 원칙 7가지

```
[원칙 1] 캐릭터 일관성 이중 방어
  → 캐릭터시트 ALL.jpg 생성 (@Image2 레퍼런스)
  → CHARACTER APPEARANCE LOCK 블록 매 씬 복붙
  → 한 단어 변경 = T2V/I2V 매 씬 다른 외형

[원칙 2] "Same" 표현 전면 금지
  → "same room" "same position" "same as scene X" 전부 금지
  → AI는 이전 씬 참조 불가 — 매 씬 독립 묘사

[원칙 3] 입체 공간 설계도 사전 작성
  → 스케치보드 그리기 전 평면도 그려라
  → 마주보는 두 인물 = 다른 배경

[원칙 4] 한국어 립싱크 강제
  → I2V 프롬프트에 Korean phoneme lip-sync 문구 필수
  → 말하는 캐릭터 = 정면 또는 3/4 각도 (뒷모습/측면 끝 금지)
  → 입 영역 frame center 확보

[원칙 5] TTS 성별·연령·음역·톤 명시 강제
  → "남성 30대, 중음, 차분한 관찰자" 식 4요소 명시
  → 누락 시 출력 위반

[원칙 6] 비주얼 스타일 통일
  → 1작품 = 1스타일 + 배경만 변주
  → 스타일 명시 없으면 디폴트 Komiko Hybrid

[원칙 7] BGM 절대 금지
  → 효과음(SFX)만 허용
  → 모든 I2V 프롬프트 끝에 "No BGM" 명시
```

---

# 📌 SECTION A — 비주얼 스타일 시스템

## A.1 디폴트 스타일 = Komiko Hybrid (B)

```
스타일 명시 안 함 → 자동 Komiko Hybrid 적용
다른 스타일 명시 시 → 해당 스타일 적용 (A, C, D, E, F, G)
```

## A.2 스타일별 풀텍스트 (이미지·I2V 양쪽 동일 적용)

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
exaggerated facial expressions,
Korean editorial cartoon aesthetic,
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

## A.3 배경 변주 가이드 (챕터별)

```
[챕터 1] 도입 — 안정적 일상 (집 거실, 카페, 사무실)
[챕터 2] 본론 1 — 사건 발생 공간 (회의실, 식당, 길거리)
[챕터 3] 본론 2 — 반전·폭로 (어두운 골목, 좁은 방, 지하)
[챕터 4] 본론 3 — 절정 (대중 공간, 옥상, 법정)
[챕터 5] 결말 — 통찰 (오픈된 공간, 상징적 장소)
```

⚠ 배경 선택지 항상 3~5개 제시 (씬 작업 전 사용자에게 확인)

## A.4 MOOD 프리셋 (Komiko Hybrid·Sepia 공통)

```
MORNING-GOLDEN (40%) — 아침 황금빛, 희망·따뜻함
SUNSET-AMBER (30%) — 노을 호박색, 회상·여운
CANDLELIGHT-WARM (20%) — 촛불 따뜻, 친밀·고독
DAWN-MYSTIC (10%) — 새벽 푸른빛, 미스터리·전환
```

---

# 📌 SECTION B — 캐릭터 설계 시스템 (대본별 새로 생성)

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

## B.2 CHARACTER APPEARANCE LOCK 블록 양식 (필수)

```
[CHARACTER A — APPEARANCE LOCK — DO NOT CHANGE ANY WORD]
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
[CHARACTER — APPEARANCE LOCK — DO NOT CHANGE ANY WORD]
Korean man. Age 65~75. Male only — NOT female, NOT young.
Face: deep forehead wrinkles, heavy brow,
sunken cheeks, strong jaw softened by age,
small eyes with crow's feet, prominent nose.
Hair: thin white or gray, sparse on top, neatly kept.
Build: slightly hunched posture 168cm, medium frame, age-thinned limbs.
Hands: visible, slightly gnarled, aged knuckles.
CLOTHING THIS SERIES: [대본 상황에 맞게 — 회색 카디건/체크 셔츠/한복 등]
Expression: calm, slightly melancholic, dignified.
DO NOT make this character female, young, or different ethnicity.
```

### 노인 여성 (60~70세)
```
[CHARACTER — APPEARANCE LOCK — DO NOT CHANGE ANY WORD]
Korean woman. Age 60~70. Female only — NOT male, NOT young.
Face: soft oval face, fine wrinkles at eyes and mouth corners,
gentle drooping at jaw, warm kind eyes, high cheekbones.
Hair: silver or white hair, short permed or pinned up in bun.
Build: small to medium frame 158cm, slightly rounded shoulders.
CLOTHING THIS SERIES: [대본 상황에 맞게 — 베이지 블라우스/한복 치마/꽃무늬 등]
Expression: warm, patient, quietly strong.
DO NOT make this character male, young, or different ethnicity.
```

### 중년 남성 (40~55세)
```
[CHARACTER — APPEARANCE LOCK — DO NOT CHANGE ANY WORD]
Korean man. Age 40~55. Male only — NOT female, NOT elderly.
Face: strong jaw, slight nasolabial folds,
alert eyes, beginning of forehead lines,
defined cheekbones, composed expression.
Hair: dark with early gray at temples, short neat cut.
Build: average to broad shoulders 175cm, upright confident posture.
CLOTHING THIS SERIES: [대본 상황에 맞게]
Expression: composed, slightly burdened, responsible.
```

### 중년 여성 (40~55세)
```
[CHARACTER — APPEARANCE LOCK — DO NOT CHANGE ANY WORD]
Korean woman. Age 40~55. Female only — NOT male, NOT elderly.
Face: defined cheekbones, laugh lines visible at eyes,
warm eyes, composed expression, soft jaw line.
Hair: shoulder length or shorter, dark with possible gray.
Build: average frame 162cm, composed upright posture.
CLOTHING THIS SERIES: [대본 상황에 맞게]
Expression: composed, caring, quietly exhausted.
```

### 청년 남성·여성 (20~35세)
```
[기본 동일 — 매끄러운 피부 + 활기 + 현대 패션]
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
- black mourning dress
- dark suit, black tie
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

## B.6 캐릭터시트 ALL 생성 (씬 작업 전 필수)

### 목적
- 등장 캐릭터 전체를 1장 이미지에 통합
- 모든 씬의 @Image2 레퍼런스로 사용
- 일관성 보장

### 프롬프트 양식
```
STYLE: [선택한 스타일 풀텍스트 — A.2에서 복사]

Character reference sheet — [작품명] cast
Used as @Image2 in ALL scenes throughout this production.
Each character displayed in 3 rows.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[CHARACTER A — 이름·역할]
[B.2 LOCK 블록 전체 복붙]

Row 1 — TURNAROUND:
front view / 3/4 view / side profile / back view (full body each)

Row 2 — EXPRESSIONS:
neutral / mild surprise / sad / amused / angry

Row 3 — POSES:
standing / pointing / arms crossed / walking / sitting

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[CHARACTER B — 이름·역할]
[B.2 LOCK 블록 전체 복붙]

Row 1~3 (동일 구조)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Layout: One character per column (vertical strips),
characters arranged left to right.
Clean white background across ALL panels.
No variation in face, head shape, or outfit within each character.
Character label top of each column.
16:9 horizontal 1920×1080

NEGATIVE:
NO speech bubbles, NO background clutter,
NO outfit/face variation per character,
NO style mixing, blurry, distorted face
```

### 저장 규칙
```
파일명: charactersheet_ALL.jpg
저장 위치: /[작품폴더]/charactersheet_ALL.jpg
모든 씬 @Image2 = 이 파일
```

---

# 📌 SECTION C — 입체 공간 설계도 (씬 작업 전 필수)

## C.0 핵심 원칙

```
모든 씬은 스케치보드 그리기 전에 공간을 입체적으로 먼저 설계.
같은 공간 = 다른 시점 = 다른 배경 (마주봐도 같은 배경 X)
```

## C.1 Step 1 — 공간 평면도 정의

```
씬 단위로 평면도 그림 (위에서 본 뷰):

   ┌─────────────────────┐
   │   N: [북쪽 벽]       │
   │                       │
   │ W:           E:       │
   │ [서벽]       [동벽]    │
   │                       │
   │      [Character A]     │
   │           ⇅            │
   │      [Character B]     │
   │                       │
   │   S: [남쪽 벽]        │
   └─────────────────────┘

기록 항목:
- North wall: [무엇이 있는지]
- South wall: [무엇이 있는지]
- East wall: [무엇이 있는지]
- West wall: [무엇이 있는지]
- Character A position: facing [N/S/E/W]
- Character B position: facing [N/S/E/W]
- Camera position(s): [어디서 찍을지]
```

## C.2 Step 2 — 카메라별 배경 매핑

```
Character A 정면샷 (남쪽 향함) → 배경: 통유리창 + 빌딩 뷰
Character B 정면샷 (북쪽 향함) → 배경: 화이트보드 + 그래프
사이드 와이드 (동/서 측면) → 배경: 책장 또는 책상 측면

⚠ 두 인물 마주보고 있는데 배경이 같으면 비상식
⚠ 카메라가 어디 있는지에 따라 배경이 무엇이 보이는지 정확히 매핑
```

## C.3 Step 3 — 인테리어·소품 픽스

```
씬 내내 위치 고정:
- 책상 위 커피잔 위치 (왼쪽 끝)
- 의자 색상 (검정 가죽)
- 화이트보드 글씨 내용 ("47% → 11%")
- 통유리창 너머 풍경 (강남 빌딩숲, 흐림)

→ 모든 패널에서 동일하게 유지
→ 카메라 각도만 다르고 같은 공간임을 입증
```

## C.4 Step 4 — IMAGE PROMPT에 명시 (필수)

스케치보드 프롬프트 첫 줄에 반드시 추가:

```
[SPATIAL DESIGN — 입체 공간 설계도]
Location: [구체적 공간명]
North wall: [무엇이 있는지]
South wall: [무엇이 있는지]
East/West walls: [무엇이 있는지]
Character A position: facing [방향]
Character B position: facing [방향]
Props (locked across all panels):
- [소품 1 + 위치]
- [소품 2 + 위치]
- [소품 3 + 위치]

Panel별 배경:
Panel 1 [캐릭터 A 정면샷] BG: [캐릭터 A가 향한 방향의 벽]
Panel 2 [캐릭터 B 정면샷] BG: [캐릭터 B가 향한 방향의 벽]
Panel 3 [측면 와이드] BG: [측면 벽 + 두 캐릭터 동시]
```

## C.5 검수 체크리스트

```
□ 공간 평면도 그렸는가? (북/남/동/서 명시)
□ 각 캐릭터 위치 + 향한 방향 정했는가?
□ 카메라 각도별로 다른 배경이 보이는가?
□ 두 캐릭터 마주보는데 같은 배경 X 인가?
□ 소품 위치 픽스해서 모든 패널 일관되는가?
□ 인테리어 디테일 (조명·색감·벽 마감) 명시했는가?
```

⛔ **절대 금지:**
- 평면도 없이 스케치보드 생성
- 마주보는 두 캐릭터가 같은 배경
- 같은 씬 내 인테리어/소품 변경
- 카메라 각도 무시한 배경 복붙

---

# 📌 SECTION D — IMAGE PROMPT 시스템 (나노바나나2 스케치보드)

## D.0 출력 흐름

```
씬 [N] 작업 시작
   ↓
[A] 씬 정보 정리 (장소·인물·대사·핵심 액션)
   ↓
[B] 입체 공간 설계 (C.1~C.4)
   ↓
[C] IMAGE PROMPT 작성 (스케치보드)
   ↓
[D] 나노바나나2 실행 → scene[N]_board.jpg 저장
   ↓
[다음: I2V PROMPT]
```

## D.1 IMAGE PROMPT 표준 양식

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SCENE [N/총씬수] | 10초 | [챕터명]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

【씬 정보 + 연출 의도】
장소: [구체적 공간명]
등장인물: [Character A, B, ...]
나레이션/대사: "[원본 대본 텍스트]"
대사 글자수: __자 ✅
핵심 액션: [이 씬의 가장 강렬한 한 순간]
연출 의도 (1줄): [감독이 보여주려는 감정·메시지]
표정 코드: [구체적 표정 디테일]

──────────────────────────────
【A. IMAGE PROMPT (나노바나나2 스케치보드)】

[이미지 레퍼런스]
@Image2: charactersheet_ALL.jpg

[STYLE — A.2에서 복붙]
[선택한 스타일 풀텍스트 전체]

[SPATIAL DESIGN — C.4에서 복붙]
Location: ___
North wall: ___
South wall: ___
East/West walls: ___
Character A position: facing ___
Character B position: facing ___
Props (locked): ___

[CHARACTER APPEARANCE LOCK — 등장 캐릭터마다 복붙]
[B.2 양식 LOCK 블록 전체]

──────────────────────────────
[STORYBOARD SHEET 구조 — 픽사식 콘티]

Hand-drawn pencil and ink storyboard sheet,
loose gestural pencil sketches with rough graphite lines,
NO color rendering inside panels (black and white pencil only),
NO finished illustration quality inside panels,
authentic film production storyboard aesthetic.
White paper background with slight texture.
Each panel framed with thin red rectangle (camera frame indicator).
Blue arrows showing movement/breath/energy direction.
Handwritten English annotations beside each panel.

[Layout]
Title at top: "[Scene Title]" handwritten
Subtitle: "Scene [N]/[총씬수] — [Chapter]" handwritten

Main panel grid (centered, occupies 70% width):
- 9:16 shorts: [N] panels stacked vertically, each panel 16:9 within
- 16:9 longform: [N] panels in grid (2-3 columns)

Each panel structure:
- Number circle top-left: "(01)" handwritten
- Shot label top: "CLOSE-UP / MEDIUM / WIDE — [캐릭터 행동]"
- Inside panel: ROUGH PENCIL SKETCH only (no color)
- Red rectangle frame around panel = camera framing
- Blue arrows inside panel = movement direction
- Right side annotation: handwritten 2-3 line notes

RIGHT COLUMN (Character Casting):
Title: "CHARACTER CASTING"
Each character: small portrait sketch + name + 2-3 trait words

BOTTOM SECTION:
LEFT BOX — "NOTES / FLOW INTENTIONS":
- handwritten bullet points (3-4 lines)
CENTER BOX — "CAMERA / STORY NOTES":
- handwritten bullet points (2-3 lines)
RIGHT BOX — "COLOR PALETTE":
- 4-5 color swatches (small rectangles) with handwritten labels

──────────────────────────────
[패널별 상세]

Panel 01 [0s — Shot 종류]:
- Description: [한 줄 액션]
- Camera frame (red box): [구도]
- Movement arrow (blue): [방향]
- Annotation (right of panel): [연출 노트 2-3줄]
- Background: [C.2 매핑된 배경]

Panel 02 [Xs — Shot 종류]:
- Description: [한 줄 액션]
- Camera frame: [구도]
- Movement arrow: [방향]
- Annotation: [연출 노트]
- Background: [C.2 매핑된 배경]

Panel 03 (필요 시) [Xs — Shot 종류]:
- 동일 구조

──────────────────────────────
[네거티브]
NO color rendering inside panels (pencil only — except palette swatches),
NO finished illustration quality inside panels,
NO digital painting, NO clean vector lines,
NO 3D rendering, NO photorealistic backgrounds,
NO scene number watermark inside panels,
NO English meta-tags floating outside annotations,
NO speech bubbles, NO character name labels visible,
characters must match @Image2 reference style,
loose rough sketch aesthetic only.

[비율]
9:16 vertical 1080×1920 (쇼츠 — 패널 세로 stack)
또는 16:9 horizontal 1920×1080 (롱폼 — 패널 그리드)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## D.2 패널 구성 원칙

### D.2-1 샷 종류와 용도
| 샷 종류 | 용도 | 시점 |
|---|---|---|
| Wide | 공간/관계 설정 | 씬 시작 |
| Medium | 행동 + 맥락 | 동작 설명 |
| 3/4 / 정면샷 | 립싱크 | 말하는 캐릭터 |
| Close-up | 표정/반응 | 반응하는 캐릭터 |
| Extreme Close-up | 충격/통찰 | 펀치라인·킬러라인 |
| 2-shot | 관계/대치 | 대화 시작 |
| OTS (Over-the-shoulder) | 시점 강조 | 대화 중 POV |

### D.2-2 패널 구성 리듬 룰

```
✅ 좋은 리듬:
Panel 1: Wide 2-shot (상황 establish)
Panel 2: 정면샷 (대사 립싱크)
Panel 3: Close-up (반응)

❌ 같은 거리감 반복 금지
❌ 매 패널 동일 샷 종류
```

### D.2-3 패널 수 결정 기준
```
대사 80자 근접 (70~80자) → 2패널
대사 짧고 (60~65자) + 감정 전환 있음 → 3패널
침묵 씬 / 킬러라인 단독 씬 → 1~2패널 (행동으로 채움)
무조건 3패널 금지
```

### D.2-4 대사 캐릭터 = 정면/3/4 룰 (립싱크 보장)
```
✅ 말하는 사람: 정면샷 또는 3/4샷 (입 보임)
❌ 말하는 사람 뒷모습 = 립싱크 불가
❌ 측면 끝각 = mouth obscured
❌ 마스크/손으로 입 가림
✅ 반응하는 사람: 클로즈업 표정 강조
```

### D.2-5 첫 패널 = 환경 먼저 룰 (긴 씬에 유용)
```
긴 씬 (4패널+):
Panel 1: 환경/공간만 (인물 없거나 작음)
Panel 2: 인물 등장 + 동작
Panel 3: 핵심 액션
Panel 4: 반응/결과
```

## D.3 한글 텍스트 룰 (Visual Poetry 씬에 적용)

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
✅ "text visible clearly and steadily"

[텍스트 위치]
✅ mid-frame 자연 빈 공간 또는 화면 상단
❌ 상단 15% 가장자리 / 하단 15% 가장자리
❌ HEX 색상 코드 직접 명시
```

## D.4 씬 1 AI 생성 고지 (필수)

씬 1 IMAGE PROMPT에만 추가:

```
[OVERLAY TEXT — SCENE 1 ONLY]
Position: Top center, 3% from top edge
Size: Small but clearly readable —
      width spans approximately 80% of screen width
      left and right margins preserved (10% each side)
      subtitle-level size, one clean line
Color: Black, 90% opacity — clearly readable against bright background
Duration: Scene 1 only (10 seconds)
Font: Clean gothic font — NOT handwritten

KR: "본 영상은 AI 기술로 제작된 창작 영상입니다."
JP: "本映像はAI技術により制作された映像作品です。"

⚠ "Very small" 절대 금지 — 읽을 수 없게 생성됨
⚠ 좌우 여백 10% 유지
⚠ 한 줄로 깔끔하게 — 줄바꿈 없이
```

---

# 📌 SECTION E — I2V PROMPT 시스템 (그록 Aurora)

## E.0 출력 흐름

```
스케치보드 완성 (scene[N]_board.jpg)
   ↓
[A] I2V PROMPT 작성 (Panel as Shot 구조)
   ↓
[B] 그록 Aurora 실행 → 10초 클립 생성
   ↓
[C] 다음 씬 반복
```

## E.1 I2V PROMPT 표준 양식

```
──────────────────────────────
【B. I2V PROMPT (그록 Aurora)】

[이미지 업로드]
@Image1: scene[N]_board.jpg (스토리보드 시트)
@Image2: charactersheet_ALL.jpg (캐릭터 시트)

IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
Each numbered panel inside @Image1 is a SHOT to render.
Render each panel as a finished [STYLE NAME]-STYLE animated scene
(NOT as pencil sketch — translate the rough sketch into final style).

[N] shots, 10 seconds total, [9:16 OR 16:9]

──────────────────────────────
@Image1 Panel 01 as Shot 1:
[배경 묘사 — 분위기·조명·움직임 — 단순하게 하나씩]
[카메라 무브 1개 — E.3 참조]
[캐릭터 동작 — 룰 10 구체화 강제 적용]
[대사 감정 태그] "[한국어 대사 — 원본 그대로]"

@Image1 Panel 02 as Shot 2:
[배경 묘사]
[카메라 무브 1개]
[캐릭터 동작]
[대사 감정 태그] "[한국어 대사]"

@Image1 Panel 03 as Shot 3 (필요 시):
(동일 구조)

──────────────────────────────
[감정/분위기 1줄]

──────────────────────────────
[한국어 립싱크 강제 — E.2 필수 블록]

Korean dialogue lip-sync, accurate mouth movement matching Korean phonemes.
Visible mouth opening and closing synced to Korean syllable rhythm.
Lip movement must follow Korean phonetic patterns (not English timing).
Mouth area must be visible and unobstructed during dialogue.
Maintain natural Korean speech timing.

[모음별 mouth shape — 디테일 강화 시 추가]
- 'ㅏ/ㅑ' vowels: wide open mouth
- 'ㅓ/ㅕ' vowels: medium open mouth
- 'ㅗ/ㅛ' vowels: round mouth shape  
- 'ㅡ' vowels: narrow flat mouth
- 'ㅣ' vowels: stretched horizontal mouth
- 'ㅜ/ㅠ' vowels: small round mouth (pursed)

──────────────────────────────
[볼륨·발화 강제 — 룰 11]

Speak loudly and clearly, strong vocal projection, no whispering,
confident and audible tone throughout.

──────────────────────────────
[오디오 블록 — F.1 양식 참조]

AUDIO:
[F.1 Grok V2 포맷 — 역할명 + 괄호 지시어 + 큰따옴표 대사]
[F.2 TTS 4요소 명시 — 성별·연령·음역·톤]

대사 없는 캐릭터 명시 (필요 시):
[캐릭터명 does NOT speak. Mouth stays completely closed. Only [행동].]

SOUND EFFECTS:
[효과음 1] — [타이밍]
[효과음 2] — [타이밍]
(최대 3개. 없으면 [Complete silence])

No music. No BGM. No melody.
Scene-appropriate sound effects only.

──────────────────────────────
[고정 문구 — 항상 포함]

Final render style: [STYLE NAME]
([스타일 핵심 특징 키워드 3가지])

Maintain exact character appearance from @Image2 throughout.
No deformation or drift. Face identity locked. Clothing unchanged.
Preserve exact composition and colors from @Image1.
Follow composition guidance from @Image1 storyboard panels.

10 seconds. [9:16 OR 16:9].

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## E.2 한국어 립싱크 강제 룰 (필수)

### E.2-1 필수 포함 문구
모든 I2V 프롬프트에 반드시 포함:

```
Korean dialogue lip-sync, accurate mouth movement matching Korean phonemes.
Visible mouth opening and closing synced to Korean syllable rhythm.
Lip movement must follow Korean phonetic patterns (not English timing).
Mouth area must be visible and unobstructed during dialogue.
```

### E.2-2 한국어 모음별 mouth shape

| 모음 | Mouth Shape |
|---|---|
| ㅏ/ㅑ (아/야) | wide open mouth |
| ㅓ/ㅕ (어/여) | medium open mouth |
| ㅗ/ㅛ (오/요) | round mouth shape |
| ㅜ/ㅠ (우/유) | small round mouth (pursed) |
| ㅡ (으) | narrow flat mouth |
| ㅣ (이) | stretched horizontal mouth |

### E.2-3 립싱크 실패 차단

```
❌ 말하는 캐릭터 뒷모습 = 입 안 보임
❌ 측면 끝각 = mouth obscured
❌ 마스크/손으로 입 가림
❌ 클로즈업이지만 입 영역 아닌 곳 포커스
❌ "mumble" "whisper" "murmur" 단어 사용 → 진짜 웅얼거림 → 대사 안 들림

✅ 정면 또는 3/4 각도 필수
✅ 입 영역이 frame center
✅ 줌인 시 mouth area에 명확 집중
✅ 천천히 말할 때는 "speaks slowly" 사용
```

## E.3 카메라 무브 사전

```
Shot당 카메라 무브 1개만 사용 (2개 이상 금지)
```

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

⚠ 카메라 장비명 사용 금지 (Sony A7, Canon C300 등 → AI 혼란)

## E.4 행동 지시 구체화 강제 (룰 10)

I2V 프롬프트에 동작 설명은 반드시 구체적으로:

```
❌ 나쁜 예 (추상적):
"화가 난 표정으로 손을 든다"

✅ 좋은 예 (구체적):
"오른손 검지를 카메라 방향으로 천천히 들어올리며
턱을 당기고 눈썹을 찌푸린 채 입술을 꽉 다문다"

구체화 체크리스트:
□ 어느 쪽 손/발인지
□ 어떤 방향으로 움직이는지
□ 속도 (천천히/빠르게/갑자기)
□ 얼굴 표정 세부 요소 (눈썹/입술/턱/시선 방향)
□ 몸 전체 자세 (상체 앞으로 기울이며 / 뒤로 기대며)
```

## E.5 룰 모음 (절대 준수)

### 룰 1: 외관 묘사 금지
@Image1+@Image2 업로드 상태. 외관 재설명 X.
캐릭터 얼굴·체형·머리 묘사는 LOCK 블록에서만 (스케치보드용).
I2V에서는 동작·표정만.

### 룰 2: 배경 → 전경 순서
```
✅ "Dim office, fluorescent flicker. The woman's pupils dilate."
✅ 환경 먼저 → 인물 동작 나중
```

### 룰 3: 카메라 무브 Shot당 1개만

### 룰 4: 회화·일러스트 스타일 명시 (카메라 장비명 X)

### 룰 5: 대사 = 감정 태그 + 따옴표
```
✅ she says quietly, "엄마, 나 잘 살고 있어."
✅ he shouts, voice cracking, "왜 말 안 했어! 왜!"
✅ Wife (Korean female, age 40, with quiet anger): "이게 처음이 아니야."
```

### 룰 6: Panel as Shot — 타임코드 X
```
✅ "X shots, 10 seconds total"
   @Image1 Panel 1 as Shot 1: ...
   @Image1 Panel 2 as Shot 2: ...
❌ [00:00-00:05] 사용 금지
❌ "0~3sec / 3~6sec" 형식 금지 (I2V 내부에서)
```

### 룰 7: "Same" 표현 전면 금지
```
❌ "Same room" "Same sofa" "Same as scene X"
✅ "Living room sofa on the right side, evening light from window."
✅ 매 씬 배경 독립 묘사
```

### 룰 8: 고정 문구 항상 포함
```
Maintain exact character appearance from @Image2 throughout.
No deformation or drift. Face identity locked. Clothing unchanged.
Preserve exact composition and colors from @Image1.
10 seconds. [9:16 or 16:9].
```

### 룰 9: BGM 절대 금지 — SFX만 허용
```
No music. No BGM. No melody of any kind.
Scene-appropriate sound effects only.
```

### 룰 10: 행동 지시 구체화 (E.4 참조)

### 룰 11: 볼륨·발화 강제
```
Speak loudly and clearly, strong vocal projection, no whispering.
❌ whispering / soft voice / quiet tone / gentle murmur
✅ 울면서도 목소리는 크게, 떨리더라도 명확하게
```

### 룰 12: 메타태그 차단
```
⛔ NO character name labels visible
⛔ NO English meta-tags visible
⛔ Only Korean text intentionally specified
```

---

# 📌 SECTION F — 오디오 시스템

## F.0 핵심 원칙

```
1. Grok I2V V2 포맷 사용 (역할명 + 괄호 지시어 + 큰따옴표 대사)
2. TTS 4요소 명시 강제 (성별·연령·음역·톤)
3. 나레이터 성별은 대본 시점에 따라 전 씬 일관 고정
4. BGM 절대 금지 — 효과음(SFX)만 허용
5. 한국어 립싱크 강제 (E.2 참조)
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
- 사용자 정의 가능 (Character A, B 식 명확하게)
```

### F.1-3 대사 없는 캐릭터 명시

```
[Husband does NOT speak. Mouth stays completely closed. Only watching the wife.]
[Daughter does NOT speak. Mouth stays completely closed. Only crying silently.]

⚠ 이 명시 없으면 I2V가 엉뚱한 인물에게 대사 붙임
```

## F.2 TTS 4요소 명시 강제 (룰 9)

### F.2-1 필수 형식

```
TTS 톤: [성별] [연령대] [음역] [감정 톤]

예시:
✅ "남성 30대, 중음, 차분한 관찰자"
✅ "여성 40대, 중고음, 분노 폭발"
✅ "남성 60대, 저음, 지혜로운 나레이션"
✅ "여성 30대, 중음, 시니컬한 도발"

❌ "차분한 톤" (성별·연령 누락)
❌ "감정적" (구체성 부족)
❌ "documentary standard" — 남성 목소리 자동 트리거 → 금지 단어
```

### F.2-2 음역 옵션

```
저음 (low)       — 60대 남성 / 권위·지혜 / NAR
중저음 (mid-low) — 40~50대 남성 / 냉정·논리
중음 (mid)       — 30~40대 남녀 / 차분·관찰
중고음 (mid-high) — 40~50대 여성 / 분노·감정
고음 (high)      — 20~30대 여성 / 청춘·격앙
```

### F.2-3 감정 톤 옵션

```
차분 (calm)        — 관찰자·통찰
분노 (angry)       — 폭발·항의
시니컬 (cynical)   — 비웃음·도발
따뜻 (warm)        — 위로·지혜
슬픔 (sad)         — 회상·여운
냉정 (cold)        — 논리·분석
폭발적 (explosive) — 절정·항의
지혜로운 (wise)    — NAR·연장자
시니컬한 도발 (cynical provocation)
조용한 절망 (quiet despair)
```

### F.2-4 나레이터 성별 설정 원칙 (메모리 4번 적용)

```
전 씬 일관 고정 필수:

여성 시점 대본 → 전 씬 Female narrator 고정
  예: "아내는 30년을 참았습니다." 시점 → Female 60s
남성 시점 대본 → 전 씬 Male narrator 고정
  예: "그는 그날 처음으로 깨달았다." 시점 → Male 60s
관찰자(3인칭) 시점 → 보통 Male 60s NAR

⛔ 씬마다 나레이터 성별 바뀌면 안 됨
⛔ "Female voice only, Korean woman age 63" 식 직접 명시 (남성 자동 전환 방지)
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
[성별 강제 라벨 — 룰 22] FEMALE/MALE NARRATOR VOICE ONLY.
Voice: Korean [gender], age [XX], [음역] tone,
slightly slow pace, [감정 톤].
NOT audiobook style. NOT dramatic acting. Calm and real.
Consistent tone throughout — no mid-scene tone change.
No exaggerated acting.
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

## F.5 씬 유형별 효과음 가이드

```
[오프닝 훅]
→ Wind through bare trees (2sec) + [SILENCE]

[현실 묘사]
→ Footsteps on wooden floor (slow) + Door closing (soft)

[감정 고조]
→ Single water drop + [SILENCE 2sec] + distant bell

[이별·소멸]
→ Door closing (soft) + footsteps fading + [SILENCE]

[반전·통찰]
→ [SILENCE throughout] + single bell at final line only

[킬러라인 엔딩]
→ [COMPLETE SILENCE] — voice only, no sound effect
```

## F.6 BGM 금지 강제 명시

I2V 프롬프트 오디오 섹션 끝에 항상 포함:

```
No music. No BGM. No melody.
Scene-appropriate sound effects only.
(e.g., door closing, footsteps, wind through trees)
```

## F.7 TTS 대본 작성 규칙 (메모리 7번 적용)

```
[TTS/AI Studio 대본 양식 규칙]

1. 한 줄 = 한 호흡. 최대 20~28자.
2. 줄마다 끊기 — 강조는 줄로 분리.
3. 쉼표(,)와 마침표(.)를 적극 활용 — 자연스러운 호흡 단위.
4. 긴 문장을 한 줄로 쓰면 TTS가 뭉개서 읽음 → 반드시 줄 끊기.
5. AI Studio TTS 지침:
   - Native Korean speaker
   - Calm low-mid tone (또는 명시된 톤)
   - Slightly slow pace
   - Consistent tone — no mid-scene tone change
   - NOT audiobook style
   - No exaggerated acting

[잘못된 형식 — T2V/I2V 끊김 발생]
"아버지는 한 번도 사랑한다고 말하지 않았습니다."
"어릴 때는 몰랐습니다."
→ 0~5sec, 6~10sec 식 타임코드 절대 금지

[올바른 형식 — 자연스러운 연속 발화]
"아버지는 한 번도 사랑한다고 말하지 않았습니다."
"어릴 때는 몰랐습니다."
→ 텍스트만 나열, 타임코드는 [ANIMATION TIMING]에만
```

---

# 📌 SECTION G — 씬 패키지 표준 출력 포맷 (통합형)

각 씬은 아래 표준 양식으로 출력. 이미지 프롬프트 + I2V 프롬프트 양쪽 통합.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SCENE [N/총씬수] | 10초 | [챕터명] | [STYLE NAME]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

【1. 씬 정보 + 연출 의도】
장소: [구체적 공간명]
등장인물: Character A ([역할]), Character B ([역할])
나레이션/대사 (원본 대본 그대로): 
  "[원본 텍스트]"
대사 글자수: __자 ✅
핵심 액션: [이 씬의 가장 강렬한 한 순간]
연출 의도 (1줄): [감독의 의도]
표정 코드: [구체적 표정]
TTS 톤: [성별 연령대, 음역, 감정 톤] ⭐ 4요소 명시 필수
립싱크 강제: ✅ 정면/3-4 각도 + 입 보임 확보

【2. 입체 공간 설계도】
Location: ___
Walls (N/S/E/W): ___
Character A position: facing ___
Character B position: facing ___
Props (locked across all panels):
- [소품 1 + 위치]
- [소품 2 + 위치]

Panel별 배경 매핑:
Panel 1 BG: ___
Panel 2 BG: ___
Panel 3 BG (필요 시): ___

【3. 패널 구성】
Panel 01 [0s — Shot 종류]: [한 줄 설명] / [연출 노트]
Panel 02 [Xs — Shot 종류]: [한 줄 설명] / [연출 노트]
Panel 03 [Xs — Shot 종류]: [한 줄 설명] / [연출 노트]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
【4. IMAGE PROMPT (나노바나나2 스케치보드)】

[이미지 레퍼런스]
@Image2: charactersheet_ALL.jpg

[STYLE — A.2 풀텍스트]
[선택한 스타일 풀텍스트 전체]

[SPATIAL DESIGN]
Location: ___
[입체 공간 설계 전체]

[CHARACTER APPEARANCE LOCK — 등장 캐릭터마다]
Character A:
[B.2 LOCK 블록]

Character B:
[B.2 LOCK 블록]

[STORYBOARD SHEET 구조 — 픽사식]
[D.1 양식 전체]

[패널별 상세]
Panel 01 [0s — Shot 종류]:
- Description: ___
- Camera frame (red box): ___
- Movement arrow (blue): ___
- Background: ___
- Annotation: ___

Panel 02 [Xs — Shot 종류]:
(동일 구조)

Panel 03 (필요 시):
(동일 구조)

[씬 1 전용 — AI 생성 고지]
[OVERLAY TEXT — SCENE 1 ONLY]
Text: "본 영상은 AI 기술로 제작된 창작 영상입니다."
Position: Top center, 3% from top
Size: 80% screen width, subtitle level
Color: Black 90% opacity
Font: Clean gothic
Duration: Scene 1 only (10 seconds)

[네거티브]
NO color rendering inside panels (pencil only — except palette swatches),
NO finished illustration quality inside panels,
NO digital painting, NO clean vector lines,
NO 3D rendering, NO photorealistic backgrounds inside panels,
NO scene number watermark inside panels,
NO English meta-tags visible,
NO speech bubbles, NO character name labels,
characters must match @Image2 reference style.

[비율]
9:16 vertical 1080×1920 (쇼츠)
또는 16:9 horizontal 1920×1080 (롱폼)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
【5. I2V PROMPT (그록 Aurora)】

[이미지 업로드]
@Image1: scene[N]_board.jpg
@Image2: charactersheet_ALL.jpg

IMPORTANT: @Image1 is a HAND-DRAWN STORYBOARD SHEET.
Each numbered panel inside @Image1 is a SHOT to render.
Render each panel as a finished [STYLE NAME]-STYLE animated scene
(NOT as pencil sketch — translate the rough sketch into final style).

[N] shots, 10 seconds total, [9:16 OR 16:9]

@Image1 Panel 01 as Shot 1:
[배경 묘사 — 분위기·조명]
[카메라 무브 1개 — E.3]
[캐릭터 동작 — 룰 10 구체화]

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

[감정·분위기 1줄]
___

[한국어 립싱크 강제 — E.2 필수 블록]
Korean dialogue lip-sync, accurate mouth movement matching Korean phonemes.
Visible mouth opening and closing synced to Korean syllable rhythm.
Lip movement must follow Korean phonetic patterns (not English timing).
Mouth area must be visible and unobstructed during dialogue.

[볼륨 강제 — 룰 11]
Speak loudly and clearly, strong vocal projection, no whispering,
confident and audible tone throughout.

[AUDIO RULES — F.3]
Crystal clear studio-quality voice recording.
No background music. No BGM. No melody of any kind.
No hiss. No noise. No distortion. No reverb. No echo.
Perfectly synchronized — voice matches action on screen.
FEMALE/MALE NARRATOR VOICE ONLY — do NOT switch to opposite gender.
Voice: Korean [gender], age [XX], [음역] tone, slightly slow pace.
NOT audiobook style. NOT dramatic acting. Calm and real.
Consistent tone throughout — no mid-scene tone change.

SOUND EFFECTS:
[효과음 1] — [타이밍 또는 "from Xs to Ys"]
[효과음 2] — [타이밍]
(최대 3개. 없으면 [Complete silence])

No music. No BGM. No melody.
Scene-appropriate sound effects only.

[고정 문구 — 항상 포함]
Final render style: [STYLE NAME]
([스타일 핵심 키워드 3가지])

Maintain exact character appearance from @Image2 throughout.
No deformation or drift. Face identity locked. Clothing unchanged.
Preserve exact composition and colors from @Image1.
Follow composition guidance from @Image1 storyboard panels.

10 seconds. [9:16 OR 16:9].

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

# 📌 SECTION H — 검수 시스템 (3단계 + 자동 검증)

## H.0 L.0 사전 검수 (씬 작업 전 필수)

### H.0-1 씬 수 계산
```
최소 씬 수 = 대본 총 글자수 ÷ 50 (씬당 나레이션 최대 50자)
예: 1000자 대본 → 최소 20씬

계산 양식:
대본 글자수: [  ]자
÷ 50자 = 
최소 씬 수: [  ]씬
```

### H.0-2 대본 구간 분할표 작성
```
씬 단위로 대본 미리 분할:
씬 01 | [나레이션 텍스트] | [자수]자
씬 02 | [나레이션 텍스트] | [자수]자
...

체크:
- 50자 초과 구간 = 씬 분리
- 25자 이하 구간 = 인접 씬과 합치거나 행동으로 채움
- 전체 구간 합산 = 원본 대본과 일치
```

### H.0-3 스타일·배경 확정
```
□ 스타일 결정 (디폴트 Komiko Hybrid 또는 명시)
□ 배경 옵션 3~5개 사용자에게 제시 + 선택 받음
□ MOOD 프리셋 비율 확인
```

### H.0-4 캐릭터 블록 사전 생성
```
□ 등장인물 전원의 LOCK 블록 완성
□ 씬 작업 중 새로 만들지 않음 — 복붙만
□ 캐릭터시트 ALL 프롬프트 작성 완료
```

## H.1 L.1 씬별 즉시 검수 (씬 완성 직후)

각 씬 작업 직후 다음 항목 확인. 통과 못 하면 다음 씬으로 안 넘어감.

```
[글자수·타이밍]
□ 나레이션 50자 이하인가? (초과 시 즉시 분리)
□ 나레이션 25자 이상인가? (미달 시 행동으로 채움)
□ Panel 수 60~80자 → 2패널 / 60~65자+감정전환 → 3패널 룰 준수?
□ 타이밍 구간 최소 3~4초 (2초 구간 금지)?

[캐릭터 일관성]
□ 캐릭터 LOCK 블록 — 원본과 한 단어도 다르지 않은가?
□ 등장 캐릭터 전원 LOCK 블록 삽입했는가?
□ "Same room/sofa/position" 표현 없는가?

[공간 설계]
□ 입체 공간 평면도 그렸는가?
□ 각 캐릭터 위치 + 향한 방향 정했는가?
□ Panel별 배경 매핑 완료했는가?
□ 마주보는 두 인물 = 같은 배경 X 인가?
□ 소품 위치 픽스됐는가?

[연기·립싱크]
□ 그림자/캐릭터 연기 — 구체적 동작 묘사?
□ 막연한 "서있다" 없는가?
□ 말하는 캐릭터 정면/3-4 각도?
□ 입 영역 가림 0건 (마스크/손)?
□ "mumble/whisper/murmur" 단어 없는가?

[I2V 프롬프트]
□ 한국어 립싱크 강제 블록 포함?
□ "Speak loudly and clearly" 볼륨 강제 포함?
□ 카메라 무브 Shot당 1개만?
□ Panel as Shot 구조 (타임코드 X)?
□ 외관 재묘사 없는가?
□ 고정 문구 5종 포함?

[오디오]
□ AUDIO RULES 블록 전체 삽입?
□ TTS 4요소 명시 (성별·연령·음역·톤)?
□ FEMALE/MALE NARRATOR VOICE ONLY 명시?
□ "documentary standard" 단어 없는가?
□ Grok V2 포맷 (역할명 + 괄호 + 큰따옴표)?
□ 대사 없는 캐릭터 명시?
□ SFX 이 씬에 맞게 개별 명시?
□ "No BGM" 명시?

[씬 1 전용]
□ AI 생성 고지 OVERLAY TEXT 포함?
□ 80% 너비 / 검은색 90% / 고딕체 명시?
```

## H.2 L.2 전체 대조 검수 (최종 제출 전 필수)

### H.2-1 대본 누락 라인 검수 (★ 가장 중요)

```
원본 대본을 한 줄씩 읽으며 어느 씬에 배치됐는지 확인:

원본 대본 라인 1 → 씬 [  ]에 있음 ✅
원본 대본 라인 2 → 씬 [  ]에 있음 ✅
...
전체 라인 확인 완료 → 누락 없음 ✅

⚠ I2V 프롬프트의 Narrator/Character 큰따옴표 안 텍스트만 대조
⚠ 모든 라인이 어딘가에 배치되어 있어야 함
⚠ "있을 것이다" 기억 의존 금지 — 실제 텍스트 대조
```

### H.2-2 씬 연속성 검수

```
□ 씬 번호 01부터 순서대로 이어지는가?
□ 같은 장소 씬들 — 배경 묘사 일치?
□ 캐릭터 LOCK 블록 — 전 씬 100% 동일?
  (첫 씬 블록과 마지막 씬 블록 나란히 놓고 대조)
□ "Same" 표현 0건?
```

### H.2-3 오디오·음성 검수

```
□ 나레이터 성별 전 씬 일관?
□ "documentary standard" 단어 0건?
□ FEMALE/MALE NARRATOR VOICE ONLY 강조 모든 씬?
□ TTS 4요소 모든 씬 명시?
□ 대사 시점·캐릭터 매칭 정확?
```

### H.2-4 치명 오류 검수 (전체 재작성 기준)

```
□ 캐릭터 LOCK 블록 누락 또는 단어 변경
□ 씬 1 AI 방어 문구 없음
□ BGM 포함
□ 대본 누락 라인 존재
□ 나레이션 50자 초과 씬 존재
□ "Same" 표현 존재
□ "mumble/whisper/murmur" 단어 존재
□ 평면도 없이 씬 작업
□ 마주보는 두 인물 같은 배경
```

### H.2-5 중요 오류 검수 (부분 수정 기준)

```
□ Panel 수 룰 위반 (무조건 3패널 등)
□ 카메라 무브 Shot당 2개 이상
□ 타임코드 사용 (I2V 내부)
□ 외관 재묘사 포함
□ 카메라 장비명 사용
□ 한국어 립싱크 블록 누락
□ 볼륨 강제 누락
□ 고정 문구 누락
□ TTS 성별·연령 누락
□ 효과음 미명시
□ 영상 설명 AI 공시 누락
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
    scenes = re.findall(r'SCENE (\d+)/(\d+)', content)
    if not scenes:
        errors.append("SCENE 번호 형식 없음")
    else:
        scene_count = int(scenes[0][1])
        if format_type == 'shorts' and scene_count < 12:
            warnings.append(f"쇼츠 씬 수 부족: {scene_count} (12씬+ 권장)")
        elif format_type == 'longform' and scene_count < 24:
            warnings.append(f"롱폼 씬 수 부족: {scene_count} (24씬+ 권장)")
    
    # 2. "Same" 표현 검색
    same_count = len(re.findall(r'\bSame (room|sofa|position|background|as scene)\b', 
                                 content, re.IGNORECASE))
    if same_count > 0:
        errors.append(f"'Same' 표현 {same_count}건 발견 — 전부 독립 묘사로 변경 필요")
    
    # 3. "documentary standard" 검사 (남성 자동 트리거)
    doc_standard = content.count('documentary standard')
    if doc_standard > 0:
        errors.append(f"'documentary standard' {doc_standard}건 — 남성 자동 트리거")
    
    # 4. "mumble/whisper/murmur" 검사
    bad_voice = re.findall(r'\b(mumble|whisper|murmur|mumbled|whispered|murmured)\b',
                            content, re.IGNORECASE)
    if bad_voice:
        errors.append(f"립싱크 깨짐 단어 발견: {bad_voice}")
    
    # 5. 한국어 립싱크 블록 검사
    lip_sync_count = content.count('Korean dialogue lip-sync')
    expected_min = 12 if format_type == 'shorts' else 24
    if lip_sync_count < expected_min:
        warnings.append(f"립싱크 강제 블록 부족: {lip_sync_count}/{expected_min}")
    
    # 6. 볼륨 강제 검사
    volume_count = content.count('Speak loudly and clearly')
    if volume_count < expected_min:
        warnings.append(f"볼륨 강제 부족: {volume_count}/{expected_min}")
    
    # 7. BGM 금지 검사
    bgm_neg = content.count('No BGM') + content.count('No music')
    if bgm_neg < expected_min:
        warnings.append(f"BGM 금지 명시 부족: {bgm_neg}/{expected_min}")
    
    # 8. 화면비 일관성
    if format_type == 'shorts':
        if '16:9 horizontal' in content:
            errors.append("쇼츠에 16:9 horizontal 발견")
        ratio_count = content.count('9:16 vertical')
        if ratio_count < expected_min:
            warnings.append(f"9:16 vertical 명시 부족: {ratio_count}")
    else:
        if '9:16 vertical' in content:
            errors.append("롱폼에 9:16 vertical 발견")
    
    # 9. TTS 4요소 명시 검사 (TTS 톤 라인)
    tts_lines = re.findall(r'TTS 톤[::]\s*([^\n]+)', content)
    incomplete_tts = []
    for line in tts_lines:
        if not re.search(r'(남성|여성|female|male)', line, re.IGNORECASE):
            incomplete_tts.append(f"성별 누락: {line[:50]}")
        if not re.search(r'\d+대|\d+s\b', line):
            incomplete_tts.append(f"연령 누락: {line[:50]}")
    if incomplete_tts:
        for item in incomplete_tts[:5]:  # 상위 5개만
            errors.append(item)
    
    # 10. 캐릭터 LOCK 블록 수 검사
    lock_count = content.count('APPEARANCE LOCK')
    if lock_count < expected_min:
        warnings.append(f"LOCK 블록 부족: {lock_count} (씬마다 등장 캐릭터 수 ≥ 씬 수)")
    
    # 11. 타임코드 검사 (I2V 내부에 있으면 안 됨)
    timecodes = re.findall(r'\[\d{2}:\d{2}-\d{2}:\d{2}\]|\d+~\d+sec', content)
    if timecodes:
        # ANIMATION TIMING 블록 내부는 허용 — 그 외는 위반
        warnings.append(f"타임코드 형식 발견: {timecodes[:3]} — I2V 내부면 위반")
    
    # 12. 씬 1 AI 공시 검사
    has_overlay = 'OVERLAY TEXT — SCENE 1' in content
    if not has_overlay:
        errors.append("씬 1 AI 생성 고지 OVERLAY TEXT 누락")
    
    return {
        'errors': errors,
        'warnings': warnings,
        'pass': len(errors) == 0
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
    for w in result['warnings']:
        print(f"  - {w}")
```

## H.4 100점 만점 자체 평가표

```
═══════════════════════════════════════════════
✅ 검수 결과: __ / 100점
───────────────────────────────────────────────

[캐릭터 일관성 — 총 20점]
캐릭터시트 ALL 완성도              : 5/5
LOCK 블록 매 씬 동일 (한 단어도 안 다름) : 5/5
"Same" 표현 0건                    : 5/5
다인물 씬 별도 블록 분리           : 5/5

[공간 설계 — 총 15점]
평면도 사전 작성                    : 5/5
Panel별 배경 매핑 (마주보면 다른 BG) : 5/5
소품·인테리어 픽스                  : 5/5

[IMAGE PROMPT — 총 20점]
STYLE 풀텍스트 (A.2)               : 3/3
SPATIAL DESIGN 블록                : 3/3
Character LOCK 블록 (등장마다)     : 4/4
픽사식 콘티 구조                    : 4/4
패널별 상세 (Shot/Frame/Annotation) : 3/3
네거티브 + 비율                     : 3/3

[I2V PROMPT — 총 25점]
Panel as Shot 구조 (타임코드 X)    : 3/3
카메라 무브 Shot당 1개              : 3/3
외관 묘사 없음                      : 3/3
한국어 립싱크 강제                  : 5/5  ⭐ 핵심
볼륨 강제 (Speak loudly)            : 3/3  ⭐ 핵심
행동 지시 구체화 (룰 10)            : 3/3
고정 문구 5종                       : 5/5

[오디오 — 총 15점]
Grok V2 포맷 (역할명+괄호+따옴표)  : 4/4
TTS 4요소 명시 (성별·연령·음역·톤) : 5/5  ⭐ 핵심
"documentary standard" 0건         : 2/2
FEMALE/MALE VOICE ONLY 강조       : 2/2
SFX 씬별 개별 + BGM 금지           : 2/2

[운영 — 총 5점]
씬 1 AI 공시 OVERLAY TEXT          : 2/2
대본 라인 누락 0건                  : 3/3

═══════════════════════════════════════════════
총 100점

⛔ 90점 미만 시 부분 수정 필수
⛔ 치명 오류 1건 이상 시 재작성
✅ 95점 이상 통과
```

---

# 📌 SECTION I — 작업 워크플로우

```
STEP 0   대본 완성 + 95점 통과
   ↓
STEP 1   사전 검수 (Section H.0)
         ① 씬 수 계산 (대본 ÷ 50)
         ② 대본 구간 분할표
         ③ 스타일·배경 사용자 확인
         ④ 캐릭터 블록 사전 생성
   ↓
STEP 2   캐릭터시트 ALL 프롬프트 생성 (B.6)
         → 나노바나나2 실행
         → charactersheet_ALL.jpg 저장
   ↓
STEP 3   씬 단위 반복 작업 (Section G 양식)
         ┌─────────────────────────────┐
         │ a) 입체 공간 설계 (C.1~C.4)     │
         │ b) IMAGE PROMPT 작성 (D.1)     │
         │ c) 나노바나나2 → board.jpg     │
         │ d) I2V PROMPT 작성 (E.1)       │
         │ e) 즉시 검수 (H.1)             │
         │ f) 그록 Aurora → 10초 클립     │
         └─────────────────────────────┘
         씬 1 ~ 씬 N 반복
   ↓
STEP 4   전체 대조 검수 (H.2)
         ① 대본 누락 라인 검수 (★ 가장 중요)
         ② 씬 연속성
         ③ 오디오·음성
         ④ 치명/중요 오류
   ↓
STEP 5   Python 자동 검증 (H.3)
   ↓
STEP 6   100점 자체 평가 (H.4)
         미통과 시 → STEP 3으로 돌아감
   ↓
STEP 7   파일 출력 (Section J)
   ↓
STEP 8   영상 제작 실행 (사용자)
         캐릭터시트 ALL → 씬별 스케치보드 → 씬별 I2V → CapCut 편집
```

---

# 📌 SECTION J — 파일 출력 규칙

## J.1 1작품 = 2파일 구조

```
📄 파일1: 비주얼 패키지 통합 (.md)
  파일명: /[작품폴더]/[작품명]_visual_package.md
  포함:
  - 캐릭터시트 ALL 프롬프트
  - 씬 1~N 통합 패키지 (Section G 양식)
  - 자체 검수 결과
  
📄 파일2: I2V 실행 전용 (.md)
  파일명: /[작품폴더]/[작품명]_i2v_only.md
  포함:
  - 캐릭터시트 ALL 프롬프트 (복사 편의용)
  - 씬 1~N I2V 프롬프트만 (Section E.1 양식)
  - SFX 리스트
```

## J.2 파일 작성 후 필수 작업

```
1. /mnt/user-data/outputs/ 폴더로 복사
2. present_files 호출
3. 사용자에게 다음 단계 안내
```

---

# 📌 SECTION K — 절대 금지 규칙 요약

```
[캐릭터]
⛔ 시그니처 패밀리 캐릭터 사용 (대본별 새로 생성)
⛔ 캐릭터 LOCK 블록 단어 변경
⛔ 등장 캐릭터 LOCK 블록 누락
⛔ 다인물 한 블록에 합치기

[공간]
⛔ 평면도 없이 씬 작업
⛔ 마주보는 두 인물 같은 배경
⛔ 같은 씬 내 인테리어/소품 변경
⛔ "Same room/sofa/position/as scene X" 표현

[이미지 프롬프트]
⛔ STYLE 풀텍스트 누락
⛔ @Image2 레퍼런스 누락
⛔ SPATIAL DESIGN 블록 누락
⛔ 네거티브 누락
⛔ 비율 누락
⛔ 한글 텍스트 상하 15% 가장자리
⛔ HEX 색상 코드 직접 명시

[I2V 프롬프트]
⛔ 타임코드 사용 (I2V 내부)
⛔ 외관 재묘사
⛔ 카메라 무브 Shot당 2개 이상
⛔ 카메라 장비명 (Sony A7 등)
⛔ 한국어 립싱크 블록 누락
⛔ 볼륨 강제 누락
⛔ 행동 지시 추상적
⛔ 고정 문구 5종 누락
⛔ 무조건 3패널

[오디오]
⛔ BGM 포함
⛔ "documentary standard" 단어
⛔ "mumble/whisper/murmur" 단어
⛔ TTS 4요소 누락
⛔ FEMALE/MALE VOICE ONLY 강조 누락
⛔ Grok V2 포맷 위반 (대사 앞 괄호 등)
⛔ 대사 없는 캐릭터 명시 누락

[운영]
⛔ 씬 1 AI 공시 OVERLAY TEXT 누락
⛔ 대본 라인 누락
⛔ 95점 미만 출력
⛔ 검수 "완료" 거짓 보고
```

---

# 📌 SECTION L — 핵심 원칙 한 줄 정리

```
1. 캐릭터 일관성 = 캐릭터시트 ALL + 매 씬 LOCK 블록 이중 방어
2. 공간 일관성 = 평면도 먼저, 카메라 위치별 다른 배경
3. 립싱크 = 정면/3-4 각도 + Korean phoneme 강제 + 입 가림 금지
4. 오디오 = Grok V2 포맷 + TTS 4요소 + BGM 절대 금지
5. 행동 = 추상 금지, 손/방향/속도/표정 디테일 구체화
6. 볼륨 = 속삭임 금지, 크게 명확히
7. 검수 = "확인했다"만 인정 (기억 의존 X, 실제 라인 대조)
```

---

**END OF DOCUMENT**

통합 비주얼 제작 설계도 V1.0 — 2026.05
이미지 + I2V + 오디오 통합 파이프라인
시그니처 패밀리 제거 / 대본별 새 캐릭터 / 95점 통과 시스템

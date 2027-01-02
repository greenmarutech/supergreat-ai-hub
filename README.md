# @supergreat_ai 링크 허브 (`supergreat-ai-hub`)

`https://supergreat-ai.pages.dev/` 의 소스 저장소입니다. **GitHub에 푸시하면 Cloudflare Pages가 자동으로 배포**합니다.

## 파일 구조

```
supergreat-ai-hub/
├── index.html          # 메인 링크 허브 v4 (5장 카드 · 1→/ai-org, 2→/app-dev, 3→/recipes, 4→/tools, 5·하단 CTA는 준비 중 토스트)
├── ai-org.html         # /ai-org 페이지 — 무료 AI 조직 구성 키트 (섹션 1: 12인 AI 팀 조직도 v2 포스터 · 출시 알림 신청 버튼·코칭 카드는 준비 중 토스트)
├── app-dev.html        # /app-dev 페이지 — 비개발자 앱 개발 사례·가이드 v2 (실전 사례 4종 + 5단계 가이드 + 복사 프롬프트 + 보안 마스킹 체크리스트 · 전 화면 예시 데이터)
├── recipes.html        # /recipes 페이지 — data/recipes.json을 읽어 아코디언 자동 렌더
├── tools.html          # /tools 페이지 — data/tools.json(schema 2)을 읽어 도구 카드 자동 렌더
├── assets/
│   ├── ai-team-12-org-v2.png   # 12인 AI 팀 역할 조직도 v2 원본 (864×1152 · 890KB · 외부 공개용 보안 마스킹판)
│   ├── ai-team-12-org-v2.webp  # 같은 이미지 WebP 최적화본 (q98 · 132KB · <picture> 우선 서빙)
│   └── app-dev-inventory-demo-v2.png # /app-dev 대표 사례 #1 가상 목업 (3200×2100 · 762KB · ₩60,000,000 통일판 · og:image 공유 카드)
├── data/
│   ├── recipes.json    # 공개 레시피 목록 (현재 5선)
│   └── tools.json      # AI 도구 모음 데이터 (schema 2 · 실사용 2 + 테스트 예정 2)
└── README.md
```

| 주소 | 서빙 파일 |
|---|---|
| `/` | `index.html` (허브 v4 · 카드 1 "무료 AI 조직 구성 키트" → `/ai-org`) |
| `/ai-org` | `ai-org.html` (Cloudflare Pages가 `ai-org.html`을 `/ai-org`로 서빙 · 출시 준비 중 안내 페이지) |
| `/app-dev` | `app-dev.html` (Cloudflare Pages가 `app-dev.html`을 `/app-dev`로 서빙 · 비개발자 앱 개발 사례·가이드 v2) |
| `/recipes` | `recipes.html` (Cloudflare Pages가 `recipes.html`을 `/recipes`로 서빙) |
| `/tools` | `tools.html` (Cloudflare Pages가 `tools.html`을 `/tools`로 서빙) |
| `/assets/ai-team-12-org-v2.webp` · `.png` | `assets/ai-team-12-org-v2.webp` (132KB) · `.png` (890KB) — `/ai-org` 섹션 1 조직도 포스터 |
| `/assets/app-dev-inventory-demo-v2.png` | `assets/app-dev-inventory-demo-v2.png` (762KB) — `/app-dev` 대표 사례 #1 가상 목업 (og:image) |
| `/data/recipes.json` | `data/recipes.json` (JSON, `Content-Type: application/json`) |
| `/data/tools.json` | `data/tools.json` (JSON, `Content-Type: application/json`) |

## 새 레시피 1건 추가하는 방법 (3단계)

1. `data/recipes.json`의 `"recipes": [ ... ]` 배열 안에 객체 1개를 추가합니다.
2. `git add -A && git commit -m "recipe: 새 레시피 추가" && git push`
3. Cloudflare Pages가 푸시를 감지해 **약 10초 뒤 자동 배포**합니다. (빌드 명령 없음 · 출력 디렉터리 `/`)

`recipes.html`은 수정할 필요 없습니다. JSON만 바꾸면 아코디언 카드·복사 버튼·개수 배지(`공개 레시피 N선`)가 자동으로 갱신됩니다.

### 추가할 객체 예시 (복사해서 값만 바꾸기)

```json
{
  "id": "my-new-recipe",
  "emoji": "🎞️",
  "open": false,
  "tag": "AI 영상 · 30초 · 9:16",
  "title": "새 레시피 제목",
  "summary": "한 줄 요약 (목록에 보이는 작은 글씨)",
  "whyTitle": "왜 이렇게 만들까?",
  "why": "핵심 이유 설명. **굵게**와 `코드`만 쓸 수 있습니다.",
  "stepsTitle": "5단계 제작 순서",
  "steps": [
    { "label": "1단계 이름", "text": "설명 (`#1f1f1f` 같은 코드 포함 가능)" },
    "라벨 없는 단계는 문자열 하나로 적어도 됩니다"
  ],
  "checksTitle": "배포 체크",
  "checks": [
    "체크 항목 1",
    "체크 항목 2"
  ],
  "prompt": {
    "label": "핵심 제약 문구 (복사용)",
    "text": "복사 버튼으로 복사될 원문 텍스트",
    "copyLabel": "핵심 제약 문구 복사",
    "copyToast": "핵심 제약 문구를 복사했어요!"
  }
}
```

### 필드 설명 (`recipes` 배열의 각 객체)

| 필드 | 필수 | 설명 |
|---|---|---|
| `id` | 권장 | 영문·숫자·하이픈 고유값 (복사 버튼 대상 id에 사용) |
| `emoji` | 권장 | 카드 왼쪽 아이콘 (없으면 📋) |
| `open` | 선택 | `true`면 처음부터 펼쳐진 상태 (보통 첫 카드만 `true`) |
| `tag` | 권장 | 제목 위 작은 태그 (예: `AI 영상 · 22초 · 9:16`) |
| `title` | **필수** | 카드 제목 |
| `summary` | 선택 | 제목 아래 한 줄 요약 |
| `whyTitle` / `why` | 선택 | 상단 강조 박스 — 제목 / 본문 |
| `stepsTitle` / `steps` | 선택 | 단계 목록 — 제목 / 배열(객체 `{label, text}` 또는 문자열) |
| `checksTitle` / `checks` | 선택 | 체크 목록 — 제목(없어도 됨) / 문자열 배열 |
| `prompt` | 선택 | 복사 박스 — `label`(제목) · `text`(복사될 원문) · `copyLabel`(버튼 문구) · `copyToast`(복사 후 토스트) |

문법 규칙
- `why`·`steps[].text`·`checks[]` 안에서 `**굵게**`, `` `코드` `` 두 가지만 지원합니다. 그 외 HTML 태그는 글자 그대로 표시됩니다(자동 이스케이프).
- JSON 문법 주의: 문자열 안 큰따옴표 `"`는 `\"`로, 줄바꿈은 `\n`으로. 마지막 항목 뒤 쉼표(`,`) 금지.
- 카드 색(아이콘 배경)은 배열 순서대로 보라 → 청록 → 분홍 순환입니다.

### 로딩 실패 시
`data/recipes.json`을 못 읽거나 JSON이 깨져 있으면 페이지에는 **"레시피를 불러오지 못했어요. 잠시 후 다시 새로고침해 주세요."** 안내가 표시됩니다. (흰 화면·빈 페이지로 깨지지 않음)

## AI 도구 페이지 (`tools.html` · `data/tools.json`)

`index.html` 카드 1(`내가 쓰는 AI 도구 모음`)이 `/tools`로 연결됩니다. `tools.html`은 `fetch('./data/tools.json')`으로 데이터를 읽어 히어로·제휴 고지·섹션 A/B 카드·하단 CTA를 자동 렌더합니다. 응답이 없거나 JSON이 깨지면 **"도구 목록을 불러오지 못했어요. 잠시 후 다시 새로고침해 주세요."** 안내를 표시합니다.

- **schema 2** 구조: `hero` · `disclosure` · `sections[]` · `footerCta`
- `sections[].items[]` 주요 필드: `id`(아이콘 매핑) · `name` · `badge` · `isAffiliate` · `summary` · `commissionNote` · `recipeId` · `recipeLabel` · `url` · `ctaLabel`
- **제휴 고지 스위치**: `disclosure.active`가 `true`일 때만 상단에 한국어 확정형 고지(`광고 · 일부 도구 링크는 제휴 링크입니다. 해당 링크로 결제가 발생하면 소정의 수수료를 지급받습니다.`)가 표시됩니다. 지금처럼 제휴 링크가 없을 때는 `false`로 두어 아무 고지도 노출되지 않습니다.
- **제휴 링크가 아직 없으면**: `url: ""`로 두면 카드 하단에 비활성 **`테스트 준비 중`** 버튼만 표시됩니다 (가짜 링크 0건).
- 새 도구 추가·문구 수정은 `data/tools.json`만 고쳐 `git push`하면 됩니다 (`tools.html` 수정 불필요).
- 하단 CTA는 `footerCta.href` (`/#contact`)로 메인 4번 카드(`id="contact"`)에 연결됩니다.

## 메인 허브 카드 링크 교체 방법 (`index.html`)

`<a class="card cX soon" href="#" data-soon ...>` 에서
1. `soon` 클래스·`data-soon` 속성 제거
2. `href`에 실제 URL (외부면 `target="_blank" rel="noopener noreferrer"`)
3. `<span class="tag">연결 예정</span>` → `<span class="tag go">보기</span>`
4. 내부 페이지는 HTML 파일을 루트에 추가하고 `href="/파일명"`으로 연결

## 로컬 미리보기

```bash
cd supergreat-ai-hub
python3 -m http.server 8765
# http://127.0.0.1:8765/  ·  http://127.0.0.1:8765/recipes  ·  http://127.0.0.1:8765/tools.html
```

`recipes.html`·`tools.html`은 각각 `fetch('data/recipes.json')` · `fetch('./data/tools.json')`을 쓰므로 `file://`로 열면 JSON을 못 읽습니다. 반드시 HTTP 서버로 확인하세요. (정적 서버는 `/tools` 확장자 없는 경로를 몰라 `tools.html`로 접속합니다. Cloudflare Pages에서는 `/tools`로 서빙됩니다.)

## 자동 배포 (Cloudflare Pages)

- 프로젝트: Cloudflare Pages **`supergreat-ai`** → 프로덕션 도메인 `https://supergreat-ai.pages.dev`
- Git 연결 설정값: 저장소 `greenmarutech/supergreat-ai-hub` · 프로덕션 브랜치 `main` · 프레임워크 없음 · 빌드 명령 없음(빈칸) · 빌드 출력 디렉터리 `/`
- `main`에 푸시 → 자동 배포(수십 초) → 프로덕션 도메인 반영. PR/다른 브랜치 푸시는 프리뷰 배포 URL로 미리보기.

### 현재 상태 (2026-12-30)
- GitHub `greenmarutech/supergreat-ai-hub` (Public) `main`에 v4 푸시 완료 (`aa56c39`)
- 라이브 `supergreat-ai.pages.dev`는 아직 **v3 Direct Upload 배포본**(`index.html` + 하드코딩 `recipes.html`). 새 파일과 화면은 동일.
- **남은 1단계(사용자 승인)**: Cloudflare 대시보드 → Workers 및 Pages → `supergreat-ai` → 설정 → 빌드 → Git 리포지토리 **연결** → Git 계정 `+ 새로운 GitHub 연결`(GitHub 로그인·승인) → 리포지토리 `greenmarutech/supergreat-ai-hub` · 프로덕션 분기 `main` · 빌드 명령 비움 · 빌드 출력 디렉터리 `/` → **연결**. 연결되면 이후 `git push`만으로 자동 배포된다.

### 2027-01-01 업데이트
- `/ai-org` 섹션 1 조직도: 인라인 SVG(구 `실무 6역할` 구조) → **12인 AI 팀 역할 조직도 v2 포스터**(`assets/ai-team-12-org-v2.webp`·`.png`, `alt="12인 AI 팀 역할 조직도 (상시 운영 7 · 교차 검증 3 · 자동화·렌더 2)"`)로 교체. 이미지 클릭 시 원본 PNG 새 창.
- 제목·설명 문구 구버전 인원 표기(`직원 6명`·`6역할`) → **`12인 AI 팀 (7+3+2)`** 로 동기화.
- 메인 허브(`index.html`) 구버전 인원 표기 → **`12인 AI 팀`** 으로 통일: 카드 1 소개 `나 혼자 AI 직원 6명 굴리는 법` → `나 혼자 12인 AI 팀 굴리는 법`, 하단 1:1 코칭 CTA `내 업무에 맞춘 AI 직원 6명 하루 완성` → `내 업무에 맞춘 12인 AI 팀 하루 완성`(화면 문구 + `aria-label` 동기화).

### 2027-01-02 업데이트
- **`/app-dev` 라이브 오픈**: `app-dev.html` 추가(비개발자 앱 개발 사례·가이드 v2 — 대표 사례 ① 통합 재고·생산·대리점 관리 앱 v2.8 본사/대리점 탭 데모 + 직접 제작 앱 3종 + 일반화 5선 + 5단계 가이드 + 복사 프롬프트 + 보안 마스킹 체크리스트). 전 화면 `예시 데이터` 라벨, 실제 회사명·연락처·이메일·내부 별명·내부 URL 0건.
- **예시 금액 통일**: 상단 총 재고 요약 `₩120,000,000` → **`₩60,000,000`**(표 3행 `₩21,600,000 + ₩19,200,000 + ₩19,200,000 = ₩60,000,000`, 수량 `180 + 160 + 160 = 500 BOX` 정합). 단독 목업 이미지(`assets/app-dev-inventory-demo-v2.png`)도 같은 금액으로 패치.
- **메인 허브 카드 2 연결**: `비개발자 앱 개발 사례·가이드` `출시 준비` 토스트 → **`href="/app-dev"` · `보기` 배지**로 교체.
- `app-dev.html`은 `og:image`로 `/assets/app-dev-inventory-demo-v2.png` 연결(본문 데모는 정적 이미지 대신 실제 HTML/CSS 인터랙티브 데모).

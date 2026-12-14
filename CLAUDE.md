# CLAUDE.md

## 프로젝트 개요

**나의 여행 플래너** — 여행지/기간을 입력하면 날짜별 타임테이블이 생성되고, 일정 카드를 드래그&드롭으로 배치하는 단일 페이지 웹앱.

- 구조: 빌드/서버/패키지 없이 `index.html` 한 파일(HTML + CSS + JS)로 구성. 브라우저에서 파일을 직접 열어 실행.
- UI 언어: 한국어 (`lang="ko"`). 사용자 노출 문구·주석은 한국어 유지.
- 외부 라이브러리 (CDN):
  - `html2canvas` — 타임테이블 이미지(JPG) 내보내기
  - `DragDropTouch` — 모바일 터치에서 HTML5 드래그&드롭 지원

## 주요 기능

- 여행 시작 모달: 목적지, 시작/종료 날짜 입력 → `tripInfo` 생성 (종료일이 시작일보다 빠르면 거부)
- 일정 카드 생성: 분류(식사/카페/액티비티/이동/숙소/할일), 일정 이름, 장소 이름(선택), 구글 지도 URL(선택)
- 일정 카드 수정/삭제/복제(복제본은 대기열로) — 카드 길게 누르기 메뉴로 실행, 상세 메모(💬) 필드
- 카드에 배치 시간(`09:30~11:00`) 표시
- 되돌리기/다시 실행: 헤더 버튼, Ctrl+Z / Ctrl+Y (입력창 포커스 중에는 동작 안 함). 최대 50단계, 메모 입력은 대상 아님(기간 변경 시에만 함께 복원)
- 여행 정보 수정(📅): 목적지/기간 변경. "같은 Day 유지" 옵션 시 Day N 기준으로 날짜 이동, 아니면 날짜 유지. 새 기간 밖 일정은 대기열로 이동
- 타임테이블: 날짜별 컬럼(Day N + 요일), 06:00~24:00 1시간 슬롯, 날짜별 메모(최대 120자)
- 카드를 슬롯에 드롭해 배치, 좌측 "배치 대기열"에 드롭하면 배치 해제
- 카드 하단 resizer로 길이 조절 (30분 단위)
- 🗺️ 일 동선 보기: 해당 날짜 일정을 시간순으로 Google Maps 길찾기 URL로 열기 (최대 11곳)
- 내보내기: JSON / Markdown / JPG, 불러오기: JSON
- **읽기 전용 공유 링크**: 내보내기 모달의 🔗 버튼. 일정을 비밀번호(PBKDF2 300k회 + AES-GCM)로 암호화해 URL 해시(`#s=...`)에 담는다. 서버 저장 없음, 해시는 서버로 전송되지 않음. 메모 포함 여부 선택 가능.
- **읽기 전용 모드**: `#s=` 링크로 열면 비밀번호 입력 → `readOnly = true`, `body.read-only` 클래스로 편집 UI 숨김. 데이터는 메모리에만 두고 localStorage를 건드리지 않는다. 카드를 누르면 상세 모달(휴대폰용), "📥 내 플래너로 가져오기"로 사본 저장.
- **카드 메뉴**: 카드에는 버튼이 없다. 카드를 0.5초 길게 누르면(PC 마우스/모바일 터치) 수정·복제·삭제 메뉴(`#cardMenu`)가 뜬다. 5px 이상 움직이면 드래그로 보고 취소, 키보드는 카드에 포커스 후 Enter/메뉴 키. 구현은 `attachCardMenu`/`openCardMenu`. 읽기 전용 모드에서는 메뉴 대신 탭 시 상세 모달.
- 모바일 터치 드래그는 `DragDropTouch`가 담당한다 (5px 이상 이동 시 드래그 시작, 움직임 없이 900ms면 가짜 `contextmenu` 이벤트 발생). 카드 메뉴 로직과 충돌하지 않도록 이 동작을 유지할 것.
- "새 여행 시작": localStorage 초기화 후 리로드

## 데이터 모델 (전역 상태 + localStorage)

| localStorage 키 | 전역 변수 | 형태 |
|---|---|---|
| `tripInfo` | `tripInfo` | `{ dest, start, end }` (날짜는 `YYYY-MM-DD`) |
| `activities` | `activities` | 배열, 아래 참고 |
| `dayNotes` | `dayNotes` | `{ 'YYYY-MM-DD': '메모' }` |

활동 객체: `{ id: 'act-<timestamp>', type, title, mapName, url, memo, assignedDate, assignedHour, height }`

- `memo`(문자열)는 나중에 추가된 필드라 예전 JSON에는 없을 수 있다. 읽을 때 항상 없는 경우를 허용할 것.
- 예산/비용(`cost`) 기능은 제거되었다. 예전에 내보낸 JSON에 `cost`가 남아 있어도 무시되며, 공유 링크를 만들 때는 제외된다.

- `type`: `meal | cafe | activity | transport | accommodation | todo`
- `assignedDate`/`assignedHour`가 `null`이면 대기열에 있는 상태
- `assignedHour`는 소수 허용 (예: 9.5 = 09:30)
- JSON 내보내기 형식은 `{ tripInfo, activities, dayNotes }` 이며 `importData`가 이 형식을 검증한다. 필드를 바꾸면 기존 저장 파일과의 호환성을 고려할 것.

## 핵심 로직 / 규칙

- **높이 ↔ 시간 변환**: 1시간 = 슬롯 72px, 기본 카드 높이 64px, 30분 단계마다 36px. `duration = 1 + steps * 0.5`, `steps = round((height - 64) / 36)`, 최소 `steps = -1` (30분, 높이 28px). 높이가 32px 이하이면 `compact-activity` 한 줄 카드로 표시. 이 상수들은 `createActivityElement`, `resolveOverlaps`, `renderActivities`에 흩어져 있으므로 함께 수정해야 한다.
- **겹침 해소** (`resolveOverlaps(date)`): 하루 일정을 시작 시각순으로 정렬해 겹치면 뒤 일정을 아래로 밀고, 24시를 넘으면 대기열로 되돌린다.
- **렌더링**: 상태 변경 후 `localStorage.setItem(...)` → `renderActivities()` 호출 패턴. `renderTimetable()`은 컬럼/슬롯 생성, `renderActivities()`는 카드를 슬롯/대기열에 배치.
- **Google Maps URL 해석** (`getGoogleMapsPlaceQuery`): 마커 좌표(`!3d..!4d..`) → `query/q/destination/daddr` 파라미터 → `/place/` 경로 → `@lat,lng` → 장소 이름/제목 순으로 폴백.
- **되돌리기**: 상태를 바꾸는 동작(생성/수정/삭제/복제/드롭/리사이즈/기간 수정)은 변경 "직전"에 `snapshot()`을 호출해야 undo 대상이 된다. 새 변경 동작을 추가할 때 잊지 말 것.
- **읽기 전용 모드 주의**: `readOnly`일 때는 `localStorage`에 쓰면 안 된다 (내 플래너가 덮어써짐). 새로 추가하는 편집/저장 기능은 `.edit-only`(헤더) 또는 `body.read-only` CSS로 숨기고, 함수 안에서도 `readOnly`를 확인할 것. 공유 링크 포맷(`ver=1`)을 바꾸면 이미 배포된 링크가 열리지 않으므로 버전 바이트를 올리고 구버전 해독을 유지할 것.
- **아이콘**: 화면의 아이콘은 이모지가 아니라 인라인 SVG 픽토그램(선 스타일, 24x24, `currentColor`)이다. `ICONS` 맵에 정의하고 JS에서는 `icon(name, color)`, 정적 HTML에서는 `<i class="ico-slot" data-icon="이름"></i>`(→ `hydrateIcons()`가 채움)를 쓴다. 새 아이콘은 `ICONS`에 추가할 것. 분류 아이콘 이름은 분류 값(`meal`, `cafe`, …)과 같고 색은 `TYPE_COLORS`에서 속성으로 직접 지정한다 (html2canvas 이미지 내보내기에서 CSS 색이 사라지므로). 헤더 제목은 `setHeaderTitle()`로 설정한다. Markdown 내보내기 문서의 이모지(`getTypeName` 등)는 텍스트 파일이라 그대로 둔다.
- **버튼 표시 규칙**: `.action-btn`/`.primary-btn`은 `display: flex`류라서 `display: none` 토글용 클래스(`.ro-only` 등)는 `.action-btn.ro-only`처럼 선택자 우선순위를 맞춰야 한다.
- **XSS 방지**: 사용자 입력을 `innerHTML`에 넣을 때는 `escapeHtml()`, 링크는 `safeUrl()`(http/https만)을 거친다.
- **날짜 계산**은 UTC 기준(`getDates`는 `setUTCDate`)으로 통일되어 있다. 로컬 `setDate`를 섞으면 서머타임 지역에서 날짜가 어긋난다.
- 이미지 내보내기에서 제외할 UI 요소에는 `data-html2canvas-ignore` 속성을 붙인다.
- 모바일(`max-width: 768px`)은 세로 레이아웃, 터치 리사이즈는 `touchstart/touchmove/touchend`로 별도 처리.

## 개발 시 참고

- 실행: `index.html`을 브라우저로 열기 (CDN 스크립트 때문에 인터넷 연결 필요).
- 테스트/린트/빌드 설정 없음. 변경 후 브라우저에서 수동 확인 (데스크톱 + 모바일 뷰 모두).
- 스타일은 `:root`의 CSS 변수(`--primary`, `--border` 등)를 사용한다. 새 색상은 가급적 변수로 추가.
- 새 활동 분류를 추가하려면 다음을 모두 수정: 두 개의 라디오 그룹(생성/수정 모달), `getTypeName`, `getTypeEmoji`, `.type-*` CSS.

## 알려진 주의점

- `deleteActivity` 안의 `remaining`/`resolveOverlaps` 호출은 효과가 없는 코드다 (`resolveOverlaps`는 일정을 아래로 밀기만 하고 위로 당기지 않는다).
- 24시를 넘기게 되는 일정은 알림 없이 대기열로 돌아간다 (`resolveOverlaps`).
- `localStorage`의 JSON이 손상되면 `loadData`에서 예외가 나 앱이 열리지 않는다. 여행 기간 상한도 없다.
- 샘플 데이터: `sample-trip.json` (불러오기로 가져와 기능을 수동 테스트할 수 있다).

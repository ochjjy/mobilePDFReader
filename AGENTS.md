# AGENTS.md

이 저장소에서 작업하는 코딩 에이전트·개발자를 위한 안내. 자세한 설계는 `docs/`에 있고, 이 파일은 작업 전에 알아야 할 구조와 규칙만 정리한다.

## 1. 프로젝트 한 줄 요약

iPhone Files 앱(다운로드 폴더·iCloud Drive)에서 고른 PDF의 텍스트를 뽑아 **음성으로 읽어 주는 웹앱**. 결과물은 **단일 HTML 파일** [pdf-reader/index.html](pdf-reader/index.html) 하나이고, GitHub Pages(HTTPS)로 게시해 모바일 Safari에서 쓴다.

- 게시 주소: `https://ochjjy.github.io/mobilePDFReader/pdf-reader/` (`main` 브랜치 루트 게시, 루트 주소는 README가 보임)
- 원격 저장소: `https://github.com/ochjjy/mobilePDFReader`
- 지원 환경: **iOS / Safari 16.4 이상**, Mac Safari·데스크톱 브라우저
- 현재 상태: 기능 구현 완료, 데스크톱 자동 확인 완료, **iPhone·Mac 실기기 테스트와 실제 GitHub API 연동 확인은 아직 안 함**

## 2. 저장소 구조

```
mobilePDF/
├── AGENTS.md                  # 이 파일
├── README.md                  # 제목만 있음 (Pages 루트에 표시됨)
├── 99_작업일지.md             # 날짜별 작업 기록, 진행률, 결정 사항, 이슈, 다음 작업
├── .gitignore                 # security/ 제외
├── .vscode/settings.json      # 에디터 설정 (앱과 무관)
├── docs/
│   ├── 00_pdf리딩웹개발.md    # 조사 보고서 (기술 선택 근거, 플랫폼 제약)
│   ├── 01_dev_plan.md         # 개발 계획서 (Phase별 설계, 함수명 표, 테스트 체크리스트)
│   └── 02_github_sync.md      # GitHub 비공개 저장소 동기화 (여러 앱 공용 설계)
├── pdf-reader/
│   └── index.html             # 앱 전체 (HTML + CSS + JS, 약 2,350줄)
└── security/                  # 토큰 등 비밀 정보. git 제외. 읽지도 출력하지도 말 것 (§7)
```

`.DS_Store`가 git에 추적되어 있다 (의도한 것 아님).

## 3. 실행·배포

- **빌드 도구, npm, 프레임워크 없음.** `index.html`을 고치면 그대로 결과물이다.
- 로컬 확인: 저장소 루트에서 정적 서버를 띄운다 (`file://`로 직접 열면 CDN 모듈 로드와 Wake Lock이 보장되지 않음).
  ```bash
  python3 -m http.server 8000
  # http://localhost:8000/pdf-reader/
  ```
- PDF를 열 때 pdf.js를 jsDelivr CDN에서 불러오므로 인터넷이 필요하다. 음성 읽기 자체는 오프라인에서도 된다.
- 배포: `main`에 푸시하면 GitHub Pages가 다시 게시한다. Pages 설정의 Custom domain 칸은 비워 둔다 (잘못 넣었다 지우면 사이트 전체가 404가 됨 → 설정을 다시 저장해 재배포).

## 4. index.html 구조

순서: `<style>` (CSS 변수, 다크 모드) → `<body>` 마크업 → `<script>` ('use strict', 모듈 아님).

스크립트는 `// ===================== 이름 =====================` 주석으로 구역이 나뉜다.

| 구역 | 내용 |
|------|------|
| 설정 | 상수 (`PDFJS_VERSION`, `MAX_CHUNK`, 저장 키, `DEFAULT_SETTINGS`, `VOICE_GENDER`, 동기화 간격 등) |
| GitHub 동기화 모듈 | `GHSync` IIFE: 다른 앱에 그대로 복사해 쓰도록 **이 앱 코드에 의존하지 않게** 작성됨 |
| 전역 상태 | `S` 객체 하나에 모든 상태 (`pages`, `pageIdx`, `sentIdx`, `unitIdx`, `session`, `loadToken`, `utter`, 동기화 상태…) |
| DOM 헬퍼 | `$()`, `dom` 객체 (요소 참조 모음) |
| 초기화 | `init()`: 설정 로드, 이벤트 연결, 위치 링크 가져오기, 오래된 위치 정리, 동기화, 음성 목록 |
| 이하 | 음성 목록 → PDF 파일 처리 → pdf.js 추출 → 문장 분할 → 읽기 조각 → 표시·하이라이트·진행률 → **음성 읽기(핵심)** → 일시정지/재개/중단 → 백그라운드 → 위치 저장/복원 → 최근 파일 목록 → 위치 링크 → 기기 간 동기화 → 화면 어둡게 → UI 상태 → 설정 → 유틸리티 |

함수별 역할 표는 [docs/01_dev_plan.md §4](docs/01_dev_plan.md)에 있다.

**마크업의 `onclick="..."`이 전역 함수를 직접 부른다** (`handlePlay`, `handlePause`, `handleResume`, `handleStop`, `goHome`, `prevPage`, `nextPage`, `connectSync`, `disconnectSync`, `manualSync`, `sharePosition`, `enterDarkMode`, `previewVoice`, `resetVoiceSettings`, `resumeFromSaved`, `restartFromBeginning`, `clearAllPositions`, `toggleAutoScroll`, `toggleRecentMore`). 함수 이름을 바꾸거나 스크립트를 모듈로 바꾸면 마크업도 같이 고쳐야 한다.

### 읽기 흐름

```
[읽기 탭] → startReading(쪽, 문장, 조각)
   └→ speakCurrent(): buildUnits()로 문장을 조각으로 나눔 → 하이라이트 → savePosition() → speak(조각)
        └→ onend: scheduleNext()로 쉼 → 다음 조각 / 다음 문장 / 다음 쪽 → speakCurrent()
                 (마지막 쪽 끝이면 finishAll())
```

- **조각(unit)** = 문장을 쉼표(`, ` `; ` `，` `、` `；`) 뒤에서 나눈 것. 조각 하나 = utterance 하나. 하이라이트·위치 저장은 **문장** 단위.
- 영어 판별(`detectLang()`): 한글이 없고 영어 글자가 2개 이상이면 영어 음성.

## 5. 꼭 지킬 규칙

어기면 iPhone에서 조용히 고장 나는 것들이다. 데스크톱에서는 대부분 티가 나지 않는다.

### 플랫폼 (iOS Safari 16.4+)
- **정규식 lookbehind `(?<=…)` `(?<!…)` 금지.** Safari 16.4 미만에서 파싱 오류로 스크립트 전체가 멈춘다.
- pdf.js는 **`pdfjs-dist@5.7.284` legacy 빌드**로 고정. 기본 빌드는 최신 브라우저 전용이고, 6.x legacy는 Safari 18+ 대상이라 지원 범위가 줄어든다. 버전을 올리려면 조사 보고서 §2.1 표를 먼저 확인.
- Safari JavaScript에는 `PDFDocument` 같은 내장 PDF API가 **없다** (PDFKit은 네이티브 앱 전용). pdf.js만 쓴다.
- `performance.memory` 같은 Chrome 전용 API에 기대지 않는다.

### 음성 (SpeechSynthesis)
- 첫 `speak()`는 **사용자 탭 핸들러 안에서 동기적으로** 호출한다 (iOS 자동 재생 정책). `await` 뒤나 타이머 안에서 첫 재생을 시작하지 않는다. [PDF 파일 선택]으로 연 파일은 자동 재생하지 않고 [이어 읽기] 버튼을 누르게 하는 이유.
- 예외는 **최근 파일 목록**뿐이다: 목록을 탭할 때 `unlockSpeech()`(소리 없는 utterance)로 제한을 풀어 두고, 파일 선택·추출 뒤 `autoStartReading()`으로 바로 읽는다. iOS는 막힌 `speak()`를 오류 없이 무시할 수 있으므로, `S.uttStarted`(첫 utterance의 `onstart`/`onend`)가 5초 안에 오지 않으면 일시정지로 바꾼다. 다른 곳에 자동 재생을 추가할 때도 이 확인 장치를 같이 쓴다.
- **`speechSynthesis.pause()` / `resume()`을 쓰지 않는다.** 일시정지는 `cancel()` + 위치 기억, 재개는 그 조각부터 다시 `speak()`.
- `cancel()` 뒤에도 지난 utterance의 `onend`/`onerror`가 늦게 온다 → 콜백과 쉼 타이머는 **`S.session` 번호가 같을 때만** 처리. 시작·일시정지·중단 때 `S.session`을 올리고 `clearGap()`.
- utterance 참조를 `S.utter`에 보관한다 (가비지 컬렉션으로 `onend`가 사라지는 문제 방지).
- PDF 로드 중 다른 파일을 고르면 `S.loadToken`으로 이전 결과를 버린다.
- Web Speech API는 음성의 성별을 주지 않는다 → `VOICE_GENDER` (Apple 음성 이름 표)로 묶는다. SSML도 지원하지 않는다 → 쉼은 `setTimeout`.
- **백그라운드·화면 잠금 중 읽기는 웹에서 불가능**하다 (iOS가 스크립트·음성을 멈춤). 무음 오디오·AudioContext 같은 우회책을 넣지 않는다. 대응은 Wake Lock + 복귀 시 재개 버튼 + 화면 어둡게(검은 레이어)뿐. 꼭 필요하면 클라우드 TTS / 네이티브 앱으로 방식 자체를 바꿔야 한다 (사용자 결정 사항).

### 저장 (localStorage)
`ochjjy.github.io`의 모든 앱이 같은 출처라 localStorage를 함께 쓴다. **이 앱의 키는 `pdf_` 접두어**를 쓰고, 공용 키는 `ghsync_config` 하나다.

| 키 | 값 |
|----|----|
| `pdf_reading_<파일명>\|<크기>` | `{ fileName, pageNum, sentIdx, totalPages, time, device }` (`pageNum`은 PDF 실제 쪽 번호) |
| `pdf_last_file` | 마지막으로 읽은 파일의 위 키 |
| `pdf_deleted` | 삭제 표시 `{ 키: 시각 }` (동기화 때 되살아남 방지) |
| `pdf_settings` | 음성 설정. 위치 초기화로 지우지 않음 |
| `ghsync_config` | 동기화 저장소·토큰 (같은 사이트의 앱 공용) |

- 위치는 파일별로 유지하고 최근 30개만 남긴다. 텍스트 없는 쪽은 건너뛰지만 **화면·저장의 쪽 번호는 PDF 실제 쪽 번호**를 쓴다.
- 저장 실패는 무시하고 읽기는 계속한다.

### 기기 간 동기화 (GitHub)
- 비공개 저장소 `ochjjy/app-data`의 `pdf-reader/positions.json`에 **위치만** 올린다. **PDF 내용·텍스트는 절대 올리지 않는다.**
- 합치기: 파일별로 `time`이 더 최근인 것. 삭제는 `{ deleted: true, time }` tombstone으로 기록 (90일 보관). 키·필드 순서를 고정해 `JSON.stringify` 비교로 불필요한 커밋을 막는다.
- 충돌(409/422)은 `GHSync.update()`가 다시 읽어 최대 3번 재시도한다. 동기화는 한 번에 하나만 (`S.syncBusy`, `S.syncAgain`).
- GitHub API는 `fetch(..., { cache: 'no-store' })`, base64 내용은 `TextEncoder`/`TextDecoder`로 UTF-8 처리 (`btoa` 단독 사용 불가).
- `GHSync` 모듈에 이 앱 전용 코드를 넣지 않는다. 앱 전용 로직은 "기기 간 동기화" 구역에 둔다.
- 설계 전체: [docs/02_github_sync.md](docs/02_github_sync.md)

### 외부 스크립트
토큰이 localStorage에 있어 같은 출처의 모든 스크립트가 읽을 수 있다. **pdf.js(버전 고정, jsDelivr) 외의 외부 스크립트(분석, 광고, 다른 CDN 라이브러리)를 추가하지 않는다.**

### 코드 스타일
- Vanilla JS + CSS, 단일 파일 유지. 새 파일·라이브러리·빌드 단계를 만들지 않는다.
- 상태는 `S`, DOM 참조는 `dom`에 모은다. PDF 텍스트·파일명처럼 밖에서 온 문자열을 HTML로 넣을 때는 `escapeHTML()`로 이스케이프한다.
- 주석과 화면 문구는 **쉬운 한국어**로 쓴다 (기존 코드·문서의 말투를 따른다. 예: "utterance 조각" 대신 "조각", "pause" 대신 "쉼").

## 6. 테스트

- **저장소에 자동 테스트가 없다.** 지금까지는 임시 Playwright 스크립트로 확인하고 저장소에 넣지 않았다 (엔진별 106개 시나리오, Chrome·WebKit 통과. 12-05 최근 파일 목록 39개는 Chromium만).
- 다시 테스트할 때 쓰던 방식:
  - Playwright로 데스크톱 Chrome·WebKit 실행
  - 실제 음성 대신 **가짜 `speechSynthesis`** 주입. 취소된 utterance의 `onend`가 늦게 오는 iOS 동작을 흉내 낸다
  - 동기화는 `context.route('https://api.github.com/**', ...)`로 가짜 GitHub를 두고 **브라우저 컨텍스트 2개**(iPhone/Mac 역할)로 확인
- 데스크톱 통과 ≠ iPhone 동작. 실제 음성 엔진, 자동 재생 정책, 쉼 타이머 뒤 `speak()` 차단 여부, Wake Lock, 홈 화면 웹앱, 실제 GitHub 연동, Handoff는 **실기기에서만** 확인된다. 실기기 체크리스트: [docs/01_dev_plan.md §6-2](docs/01_dev_plan.md)
- 실기기로 확인하지 않은 항목의 체크박스(`[ ]`)를 체크하지 않는다. 작업일지에도 "실기기 미검증"을 그대로 적는다.

## 7. 보안

- `security/` 폴더에는 GitHub 토큰 등 비밀 정보가 있다. **열어 보지 말고, 내용을 출력·인용·커밋하지 말 것.** `.gitignore`에서 폴더 전체가 제외되어 있다.
- 토큰을 코드, 문서, 커밋 메시지, 대화에 넣지 않는다. 토큰은 사용자가 각 기기의 앱 화면에서 직접 입력한다.
- 토큰은 Fine-grained, `app-data` 저장소 한정, Contents 읽기·쓰기 권한만 갖도록 안내한다.

## 8. 작업 후 문서 갱신

코드를 바꾸면 문서도 같이 맞춘다. 과거에 문서와 실제 코드가 어긋나 "완료"로 적힌 기능이 미구현이었던 일이 있다 (작업일지 12-04).

1. **[99_작업일지.md](99_작업일지.md)**: 오늘 날짜(`## YYYY-MM-DD`) 아래에 항목 추가
   ```markdown
   ### [완료] 제목
   - **작업 내용**: 한 줄 요약
   - **상세 내용**: 변경점
   - **검증**: 무엇으로 어디까지 확인했는지 (실기기 여부 명시)
   - **산출물**: 바뀐 파일 링크
   - **비고**: 남은 확인 사항
   ```
   조사만 했으면 `### [조사] 제목` + 결론. 필요하면 하단의 진행률·주요 결정 사항·이슈 및 해결·다음 작업 표도 갱신.
2. **[docs/01_dev_plan.md](docs/01_dev_plan.md)**: 해당 Phase 설명, §4 함수명 표, 상단 개정 이력. 긴 코드 조각을 복사하지 말고 설계 결정 + 함수명으로 안내한다.
3. 기술 선택·플랫폼 제약이 바뀌면 [docs/00_pdf리딩웹개발.md](docs/00_pdf리딩웹개발.md), 동기화 구조가 바뀌면 [docs/02_github_sync.md](docs/02_github_sync.md).

## 9. git

- 브랜치: `main` 하나 (Pages가 `main`에서 게시됨). 커밋·푸시는 사용자가 요청할 때만.
- 커밋 메시지: 한국어, 접두어는 `feat:` / `refactor:` 등. 예: `feat: 기기 간 이어 읽기(GitHub 동기화·위치 공유), 화면 어둡게`
- **앱 버전**: 화면 제목 옆 `<span class="app-version">v1.0</span>` (index.html 마크업, 이 한 곳). `index.html`을 바꿔 배포할 때 올린다: 기능 추가 `v1.0 → v1.1`, 작은 수정 `v1.1 → v1.1.1`. iPhone에서 새 버전이 실제로 받아졌는지(캐시) 확인하는 용도. 작업일지에 버전을 함께 적는다.

## 10. 다음 작업 (2026-12-05 기준)

1. iPhone·Mac 실기기 테스트 (동기화 연결, iPhone ↔ Mac 이어 읽기 포함)
2. 실기기 결과에 따라 보완: 문장·쪽 자동 넘김, 쉼 뒤 끊김, 음성 목록, Wake Lock, 홈 화면 웹앱
3. 백그라운드 재생이 꼭 필요하면 방식 결정 (클라우드 TTS + 오디오 / 네이티브 앱): 사용자 결정 필요
4. 필요 시 검토: 추출한 텍스트를 IndexedDB에 저장해 파일 재선택 없이 이어 읽기
5. 필요 시 검토: Pages 루트 주소에서 바로 앱으로 가는 루트 `index.html`

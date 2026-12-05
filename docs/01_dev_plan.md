# iPhone PDF 리딩 웹앱 - 상세 개발 계획서

> **프로젝트**: iPhone 다운로드 폴더 PDF 파일 → 음성 읽기 웹앱
> **목표**: 단일 HTML 파일로 제작, 모바일 Safari에서 동작
> **참조**: [00_pdf리딩웹개발.md](00_pdf리딩웹개발.md) (조사 보고서)
> **결과물**: [pdf-reader/index.html](../pdf-reader/index.html) (단일 HTML 파일)
>
> **개정 이력**
> - 2026-11-30: 초안
> - 2026-12-04: 조사 보고서 정정 반영 (WebKit PDFDocument 삭제 → pdf.js 단일화, 지원 범위 iOS 16.4+), 문장 단위 읽기 구조로 변경, 이어 읽기 방식 확정, Phase 번호·일정·성공 기준 정리. 코드 조각은 설계 결정을 설명하는 데 필요한 것만 남기고, 실제 코드는 index.html의 함수명으로 안내
> - 2026-12-05: 음성 설정 추가 (음성 선택 여성/남성, 음높이, 쉼표·문장 끝 쉼, 영어 문장 영어 음성), 백그라운드 재생 불가 조사 결과 반영
> - 2026-12-05: 기기 간 이어 읽기 추가 (GitHub 비공개 저장소 동기화 5-5, 위치 링크 5-6), 화면 어둡게 4-5

---

## 1. 프로젝트 개요

### 1.1 목표
아이폰의 Files 앱 다운로드 폴더에서 PDF 파일을 선택하면, 해당 PDF의 내용을 음성으로 읽어주는 웹페이지를 개발한다.

### 1.2 핵심 기능
| # | 기능 | 설명 |
|---|------|------|
| 1 | PDF 파일 선택 | Files 앱 다운로드 폴더 / iCloud Drive에서 PDF 선택 |
| 2 | PDF 텍스트 추출 | pdf.js로 페이지별 텍스트 추출, 문장 단위로 분할 |
| 3 | 음성 읽기 | 문장 단위로 읽고, 지금 읽는 문장을 하이라이트 |
| 4 | 재생 제어 | 읽기 / 일시정지 / 재개 / 중단 |
| 5 | 진행률 표시 | 현재 쪽 / 전체 쪽, 진행 막대 |
| 6 | 이어 읽기 | 같은 PDF를 다시 선택하면 지난번 읽던 문장부터 이어 읽기 |
| 7 | 음성 설정 | 음성 선택(여성/남성), 속도, 음높이, 쉼표·문장 끝 쉼, 영어 문장은 영어 음성 |
| 8 | 기기 간 이어 읽기 | iPhone에서 읽던 위치를 Mac 등 다른 기기에서 이어 읽기 (GitHub 비공개 저장소 동기화 / 위치 링크) |
| 9 | 화면 어둡게 | 화면을 검게 덮고 계속 읽기 (웹페이지는 화면을 끌 수 없음) |

### 1.3 제약사항
- 결과물은 **단일 HTML 파일** (`pdf-reader/index.html`)
- **iOS Safari 16.4 이상** (pdf.js legacy 빌드 기준)
- pdf.js는 CDN에서 로드 → **PDF를 열 때 인터넷 연결 필요** (음성 읽기는 오프라인 가능)
- **HTTPS로 호스팅**해서 사용 (Wake Lock 등 보안 컨텍스트 필요)
- 빌드 도구 없음

---

## 2. 기술 스택

| 영역 | 기술 | 선택 이유 |
|------|------|-----------|
| PDF 추출 | pdf.js 5.7.284 **legacy 빌드** | 웹에서 쓸 수 있는 PDF 파서. legacy 빌드가 Safari 16.4+ 대상 |
| 음성 읽기 | SpeechSynthesis, **조각 단위 utterance** (문장을 쉼표에서 나눔) | 정확한 하이라이트, 문장 단위 일시정지·이어 읽기, 쉼·언어별 음성 |
| 파일 선택 | `<input type="file">` | iOS Safari 유일한 파일 선택 방법 |
| 위치 저장 | localStorage | 단순, 오프라인 |
| 기기 간 동기화 | GitHub Contents API (비공개 저장소, 앱별 폴더) | 서버·비용 없음, 다른 앱과 같은 구조로 재사용 ([02_github_sync.md](02_github_sync.md)) |
| 화면 꺼짐 방지 | Screen Wake Lock API | 읽는 동안 자동 잠금 방지 (Safari 16.4+, HTTPS) |
| UI | Vanilla JS + CSS | 단일 HTML 파일 |
| CDN | jsDelivr | pdf.js 호스팅 |

> 초안의 "WebKit `PDFDocument` API (iOS 18+)"는 존재하지 않는 웹 API였으므로 삭제했다. 자세한 내용은 조사 보고서 §2.1.

---

## 3. 상세 개발 단계

### Phase 1: 기본 구조

> **목표**: PDF 파일을 선택하고 검증하는 최소 기능

#### 1-1. HTML 기본 구조
- viewport meta (`width=device-width`, `viewport-fit=cover`), safe-area 여백
- CSS 변수 + `prefers-color-scheme: dark` 다크 모드
- 화면 구성: 헤더 / 파일 선택 / 로딩 / 오류 / 이어 읽기 배너 / 본문 / 페이지 목록 / 재생 제어 / 설정 / 하단 진행 막대

#### 1-2. 파일 선택 및 검증 — `handlePDFFile()`
- `file.type === 'application/pdf'` 또는 확장자 `.pdf` 확인 (iOS는 type이 비어 있을 수 있음)
- 100MB 이상이면 처리 전에 확인 창
- **새 파일을 고르면 이전 문서를 먼저 정리**: 음성 중단(`stopReading()`), 페이지·표시 초기화(`resetDocument()`), 오류 메시지 숨김
- 처리 후 `input.value = ''` → 같은 파일을 다시 골라도 `change` 이벤트 발생
- 로드 번호(`S.loadToken`)로, 처리 중에 다른 파일을 고르면 이전 결과를 버림

**검증 기준**:
- [ ] iPhone에서 버튼을 누르면 파일 피커가 열리고 다운로드 폴더 PDF를 고를 수 있다
- [ ] 파일명·크기·쪽 수가 표시된다
- [ ] PDF가 아닌 파일은 안내 메시지가 나온다
- [ ] 읽는 도중 다른 PDF를 고르면 이전 음성이 멈추고 새 문서만 표시된다
- [ ] 같은 파일을 다시 골라도 다시 열린다

---

### Phase 2: PDF 텍스트 추출

> **목표**: PDF에서 텍스트를 추출해 페이지·문장 단위로 표시

#### 2-1. pdf.js 로드 — `loadPDFJS()`
```javascript
const PDFJS_BASE = 'https://cdn.jsdelivr.net/npm/pdfjs-dist@5.7.284/legacy/build/';
const lib = await import(PDFJS_BASE + 'pdf.min.mjs');
lib.GlobalWorkerOptions.workerSrc = PDFJS_BASE + 'pdf.worker.min.mjs';
```
- 반드시 **legacy 빌드** 사용 (기본 빌드는 최신 브라우저 전용, pdf.js 6.x legacy는 Safari 18+)
- 로드 실패 시: "인터넷 연결 확인 (iOS 16.4 이상 필요)" 안내

#### 2-2. 페이지별 추출 — `extractText()`, `normalizeText()`
- `getTextContent()`의 조각을 `hasEOL`(줄 끝)에서만 줄바꿈하며 이어 붙임 → 공백 정리
  - 조각마다 공백을 넣으면 한글 단어 중간에 공백이 생김
- 영어 줄끝 하이픈(`exam-\nple`)은 이어 붙임
- 메모리: 페이지마다 `page.cleanup()`, 끝나면 `pdf.destroy()`
- **텍스트 없는 쪽은 건너뛰되 PDF 실제 쪽 번호를 유지** (`{ num, sentences }`) → 화면에 "3 / 10"처럼 실제 쪽 번호 표시, 파일 정보에 "텍스트 없는 N쪽 건너뜀"

#### 2-3. 문장 분할 — `splitSentences()`, `chunkLong()`
- 문장부호(`. ! ? 。 ！ ？ …`) + 공백 위치에서 나눔 → `3.14` 같은 숫자는 나뉘지 않음
- **정규식 lookbehind `(?<=...)` 사용 금지** — Safari 16.4 미만에서 파싱 오류로 스크립트 전체가 멈춤
- 200자가 넘는 조각(표, 문장부호 없는 텍스트)은 쉼표 → 공백 → 글자 수 순으로 잘라 utterance가 지나치게 길어지지 않게 함

> 초안의 `text.split(/\n\s*\n/)`(빈 줄로 나누기)는 문단 분리이지 페이지 분리가 아니므로 쓰지 않는다. 페이지는 pdf.js가 쪽 단위로 준다.

#### 2-4. 오류 처리 — `describePDFError()`
| 상황 | 감지 | 안내 |
|------|------|------|
| 암호 PDF | `PasswordException` | 암호로 보호된 PDF는 열 수 없음 |
| 손상된 PDF | `InvalidPDFException` | 손상되었거나 올바르지 않은 PDF |
| 스캔 PDF | 모든 쪽에 텍스트 없음 | 스캔(이미지) 문서일 수 있음 (OCR 필요) |
| pdf.js 로드 실패 | `import()` 실패 | 인터넷 연결 확인 (iOS 16.4 이상 필요) |

#### 2-5. 텍스트 표시 — `showPage()`, `renderPageDots()`
- 한 번에 한 쪽만 표시, 문장마다 `<span class="sentence" data-idx>` (HTML 이스케이프)
- 페이지 목록 버튼에 PDF 실제 쪽 번호, 읽은 쪽은 초록색

**검증 기준**:
- [ ] 한국어 PDF에서 단어 중간에 공백 없이 추출된다
- [ ] 텍스트 없는 쪽은 건너뛰고 실제 쪽 번호가 표시된다
- [ ] 암호·손상·스캔 PDF에서 각각 알맞은 안내가 나온다
- [ ] 50쪽 이상 PDF에서 추출 진행률("N / 전체쪽")이 표시된다

---

### Phase 3: 음성 읽기

> **목표**: 문장 단위로 읽고, 재생 제어와 페이지 자동 넘김 구현

#### 3-1. 문장 단위 읽기 구조 — `startReading()`, `speakCurrent()`
```
[읽기 탭] → startReading(쪽, 문장, 조각)
              └→ speakCurrent(): 문장을 조각으로 나눔(buildUnits) → 하이라이트 → 위치 저장 → speak(조각)
                     └→ onend: 쉼(scheduleNext) → 다음 조각 또는 다음 문장 → speakCurrent()
                              (쪽 끝이면 다음 쪽, 마지막 쪽 끝이면 finishAll())
```
- 첫 `speak()`는 탭 핸들러 안에서 **동기적으로** 호출 (iOS 자동 재생 정책)
- 조각 = 문장을 쉼표 뒤에서 나눈 것 (2026-12-05). 하이라이트·위치 저장은 문장 단위 그대로. 자세한 내용은 4-1
- utterance 참조를 보관(`S.utter`) → 가비지 컬렉션으로 `onend`가 사라지는 문제 방지

#### 3-2. 재생 제어
| 버튼 | 동작 | 구현 |
|------|------|------|
| 읽기 | 현재 위치(쪽·문장)부터 읽기 | `handlePlay()` |
| 일시정지 | `cancel()` + 위치 저장 | `handlePause()` |
| 재개 | 멈춘 조각부터 다시 읽기 | `handleResume()` |
| 중단 | `cancel()`, 현재 쪽의 처음으로 | `handleStop()` |

- `speechSynthesis.pause()/resume()`은 쓰지 않는다 (브라우저별 동작이 불안정, iOS에서 paused 상태가 남아 다음 재생이 안 나오는 문제)
- 버튼 표시: 대기 중 [읽기 · 중단] / 읽는 중 [일시정지 · 중단] / 일시정지 중 [재개 · 중단]

> 초안 3-2의 `handlePause()`는 `if (speechSynthesis.paused) resume()`으로 조건이 반대였다. 현재 구조에서는 해당 코드가 없다.

#### 3-3. 취소·오류 처리
- **재생 세션 번호** (`S.session`): 시작·일시정지·중단 때마다 증가. `cancel()` 뒤 늦게 도착하는 지난 utterance의 `onend`/`onerror`와 쉼 타이머는 무시. 일시정지·중단 때 쉼 타이머도 취소(`clearGap()`)
- `hardCancel()`: 엔진이 paused 상태면 `resume()` 후 `cancel()`
- `onerror`:
  | error | 처리 |
  |-------|------|
  | `interrupted` / `canceled` (우리가 취소하지 않은 경우: 전화 등) | 일시정지 상태로 전환 |
  | `not-allowed` (사용자 탭 없이 재생) | 일시정지 상태로 전환, "재개를 누르세요" |
  | 그 밖의 오류 | 그 조각을 건너뜀, 연속 3회면 중단 |

#### 3-4. 진행률 — `updateProgress()`
- 문장 단위 진행률: `(쪽 인덱스 + 읽은 문장 / 쪽의 문장 수) / 쪽 수`
- 하단 고정 막대: "페이지 N / 전체" + 상태(준비됨 / 읽는 중... / 일시정지 / 중단됨 / 읽기 완료)

**검증 기준**:
- [ ] "읽기"를 누르면 한국어 음성으로 읽기 시작한다
- [ ] 하이라이트된 문장과 실제로 들리는 문장이 일치한다
- [ ] 쪽 끝에서 다음 쪽으로 자동으로 넘어가며 끊기지 않는다
- [ ] 일시정지 → 재개 시 멈춘 문장부터 다시 읽는다
- [ ] 마지막 쪽을 다 읽으면 "읽기 완료"가 표시된다

---

### Phase 4: UX 개선

#### 4-1. 음성 설정 (2026-12-05) — `voiceSection`
첫 화면과 읽기 화면 모두에서 보이고, 값은 localStorage `pdf_settings`에 저장한다 (`loadSettings()`, `saveSettings()`). [기본값] 버튼으로 되돌림 (`resetVoiceSettings()`).

| 설정 | 범위 (기본값) | 구현 |
|------|--------------|------|
| 한국어 음성 | 기기 음성 중 선택 (Yuna) | `refreshVoices()`, `fillVoiceSelect()` — 여성/남성/기타 묶음 |
| 영어 음성 | 기기 음성 중 선택 (Samantha · 미국) | 지역(미국·영국·호주…) 함께 표시 |
| 영어 문장은 영어 음성 | 켬/끔 (켬) | `detectLang()` — 한글이 없고 영어 글자가 2개 이상인 조각 = 영어 |
| 속도 | 0.5 ~ 2.5 (1.0) | `utterance.rate` |
| 음높이(톤) | 0.5 ~ 2.0 (1.0) | `utterance.pitch` (톤을 따로 바꾸는 속성은 없음) |
| 쉼표 쉼 | 0 ~ 1.5초 (0.3) | 조각 사이 `setTimeout` (`scheduleNext()`) |
| 문장 끝 쉼 | 0 ~ 2초 (0.6) | 문장부호로 끝나는 문장 뒤 |

- **성별**: `getVoices()`는 성별을 주지 않으므로 Apple 음성 이름 표(`VOICE_GENDER`)로 묶는다. 표에 없는 음성은 "기타". 효과음 음성(Bells, Bad News 등)은 목록에서 뺀다
- **기본 음성**: 저장된 음성 → Yuna/Samantha 중 가장 좋은 음질 → 해당 지역 내장 음성 순 (`chooseVoice()`)
- **조각 나누기** (`buildUnits()`): `,` `;` 뒤에 공백이 있을 때와 `，` `、` `；`에서 나눈다 (숫자 `1,000`은 안 나눔). 쉼표 쉼이 0이면 같은 언어 조각은 다시 합쳐 한 번에 읽는다
- **반영 시점**: 음성·속도·음높이는 다음 조각부터, 쉼표 나누기·언어 판별은 다음 문장부터 (읽는 중 조각 번호가 어긋나지 않게)
- 음성을 바꾸면 읽는 중이 아닐 때 바로 들려준다. [미리 듣기]는 읽는 중이면 일시정지 후 한국어·영어 예문을 읽는다 (`previewVoice()`)
- 남성·고음질 음성이 없으면 iPhone 설정 › 손쉬운 사용 › 읽기 및 말하기 › 음성에서 내려받도록 화면에 안내

#### 4-2. 하이라이트 · 자동 스크롤 — `highlightSentence()`
- 지금 읽는 문장: 노란 배경 / 이미 읽은 문장: 흐리게
- 자동 스크롤은 **텍스트 영역 안에서만** 수행 (`scrollIntoView`는 바깥 화면까지 움직임). 설정에서 ON/OFF

#### 4-3. 탐색
- **문장 탭** → 그 문장부터 읽기 (`onSentenceTap()`)
- ‹ › 버튼, 페이지 목록 → 해당 쪽으로 이동. **읽는 중이었다면 새 쪽 처음부터 계속 읽기** (`goToPage()`)

#### 4-4. 화면 꺼짐 방지 · 백그라운드 복귀 — `requestWakeLock()`, `onVisibilityChange()`
- 읽는 동안 Screen Wake Lock 요청, 일시정지·중단 시 해제 (미지원·비HTTPS면 조용히 무시)
- 화면이 가려지면 wake lock이 자동 해제되므로, 돌아왔을 때 다시 요청
- 돌아왔을 때 음성이 끊겨 있으면 일시정지 상태로 바꾸고 "음성이 끊겨 일시정지됨 · 재개를 누르세요" 표시. 조각 사이 쉬는 중이면 그대로 둔다
- **백그라운드·화면 잠금 중 읽기는 불가**: iOS Safari가 웹페이지의 스크립트와 음성을 멈춘다. 웹에서 우회할 방법은 찾지 못했다 (조사 보고서 §2.4). 꼭 필요하면 클라우드 TTS + 오디오 재생 또는 네이티브 앱으로 방식을 바꿔야 한다

#### 4-5. 화면 어둡게 (2026-12-05) — `enterDarkMode()`, `onDarkTap()`
- 웹페이지는 화면을 끄거나 밝기를 바꿀 수 없다 → 화면 전체를 검은 레이어로 덮는다. 화면은 켜진 채라 읽기가 계속된다
- OLED 아이폰은 검은 화소가 꺼져 배터리를 거의 쓰지 않음. LCD 모델(SE 2·3세대, 11, XR)은 밝기를 직접 낮춰야 함
- 한 번 탭: 안내 문구만 잠깐 표시 / **두 번 탭**(0.5초 안): 원래 화면 (주머니 속 오작동 방지). Mac은 Esc로도 닫힘
- 안내 문구는 3초 뒤 사라짐 (화면 전체를 검게)

**검증 기준**:
- [ ] 음성 목록에 여성/남성 음성이 묶여 나오고, 고른 음성으로 읽는다
- [ ] 속도·음높이 변경이 다음 조각부터 반영된다
- [ ] 쉼표·문장 끝에서 설정한 만큼 더 쉰다
- [ ] 영어 문장은 영어 음성으로, 한국어 문장은 한국어 음성으로 읽는다
- [ ] 설정이 새로고침 후에도 유지된다
- [ ] 화면 어둡게 상태에서 읽기가 계속되고, 두 번 탭하면 돌아온다
- [ ] 문장을 탭하면 그 문장부터 읽는다
- [ ] 읽는 동안 화면이 자동으로 잠기지 않는다 (HTTPS)
- [ ] 홈 화면으로 나갔다 돌아오면 재개 버튼으로 이어 읽을 수 있다

---

### Phase 5: 읽기 위치 이어 읽기

> **목표**: 같은 PDF를 다시 선택하면 지난번 읽던 문장부터 이어 읽기

#### 5-1. 왜 "같은 파일을 다시 선택"해야 하나
웹페이지는 사용자가 골랐던 파일을 나중에 다시 열 수 없다. 그래서 앱을 다시 열었을 때 PDF를 자동으로 다시 여는 것은 불가능하고, 첫 화면에 최근 파일을 안내한 뒤 사용자가 같은 파일을 고르면 저장된 위치로 이동한다. 또 파일 선택 후 추출이 끝난 시점에는 사용자 탭이 없어 자동 재생이 막힐 수 있으므로, **"이어 읽기" 버튼 한 번**으로 시작한다.

#### 5-2. 저장 형식
| 키 | 값 |
|----|----|
| `pdf_reading_<파일명>\|<파일 크기>` | `{ fileName, pageNum, sentIdx, totalPages, time, device }` |
| `pdf_last_file` | 마지막으로 읽은 파일의 위 키 (동기화 중이면 모든 기기 중 가장 최근) |
| `pdf_deleted` | 삭제한 위치 표시 `{ '<파일명>\|<크기>': 시각 }` — 동기화 때 옛 위치가 되살아나지 않게 (5-5) |
| `pdf_settings` | 음성 설정 (4-1). 위치 초기화로 지워지지 않음 |
| `ghsync_config` | 동기화 저장소·토큰 (5-5). 같은 사이트의 다른 앱과 공용 |

- 파일명 + 크기를 키로 써서 같은 이름의 다른 파일을 대부분 구분 (전체 해시는 대용량 PDF에서 비용이 커 쓰지 않음)
- `pageNum`은 PDF 실제 쪽 번호

#### 5-3. 저장 · 삭제 시점
| 시점 | 동작 |
|------|------|
| 문장을 읽기 시작할 때 | 저장 (중간에 끊겨도 그 문장부터 이어 읽음) — `savePosition()` |
| 일시정지 / 중단 / 쪽 이동 | 저장 |
| 끝까지 다 읽음 | 해당 파일 위치 삭제 |
| "처음부터" 선택 | 해당 파일 위치 삭제 |
| 설정 > 위치 초기화 | 모든 위치 삭제 |
| 앱 시작 | 최근 30개 파일만 남기고 오래된 위치 삭제 (`pruneSavedPositions()`) |

> 초안의 "새 PDF를 선택하면 이전 파일의 위치 삭제"는 여러 파일을 번갈아 읽을 때 위치가 사라지므로 채택하지 않았다. 위치는 파일별로 유지한다.

#### 5-4. 복원 흐름
1. 앱 시작 → `renderLastReadHint()`: "최근 읽은 파일: X (N / M쪽) — 같은 파일을 다시 선택하면 이어서 읽을 수 있습니다"
2. 파일 선택 → 추출 완료 → `restoreSavedPosition()`: 저장된 쪽으로 이동, 저장된 문장 하이라이트, 앞쪽들은 읽음 표시
3. 배너 "지난번 읽던 위치: N / M쪽" → [이어 읽기] `resumeFromSaved()` / [처음부터] `restartFromBeginning()`

**검증 기준**:
- [ ] 앱을 다시 열면 첫 화면에 최근 파일과 위치가 표시된다
- [ ] 같은 파일을 고르면 저장된 쪽·문장이 표시되고, "이어 읽기"로 그 문장부터 읽는다
- [ ] "처음부터"를 누르면 1쪽으로 가고 저장 위치가 삭제된다
- [ ] 끝까지 읽으면 저장 위치가 삭제된다
- [ ] 위치 초기화 후 저장된 위치가 모두 사라진다

#### 5-5. 기기 간 동기화 (2026-12-05) — GitHub 비공개 저장소
공통 구조·모듈·보안은 [02_github_sync.md](02_github_sync.md). 이 앱의 적용 내용:

- 저장 위치: 저장소(예: `ochjjy/app-data`)의 **`pdf-reader/positions.json`**
  ```json
  { "version": 1, "app": "pdf-reader",
    "files": { "보고서.pdf|2345678": { "fileName": "보고서.pdf", "pageNum": 12, "sentIdx": 5,
                                       "totalPages": 40, "time": 1764900000000, "device": "iPhone" },
               "끝난책.pdf|999": { "deleted": true, "time": 1764800000000 } } }
  ```
  PDF 내용은 올리지 않는다 (파일명·쪽·문장·시각·기기만)
- 합치기: 파일별로 `time`이 더 최근인 것 (`mergeEntries()`). 위치는 최근 30개, 삭제 표시는 90일 보관. 합친 결과를 기기에도 반영 (`applyLocal()`)
- 기기 이름: User-Agent로 iPhone / iPad / Mac 등 (`detectDevice()`)

| 시점 | 동작 |
|------|------|
| 앱 시작 | 동기화 → 첫 화면에 "📱 iPhone에서 · 5분 전" 등 최근 파일 표시 |
| PDF 선택 | 추출 후 최대 4초 동안 최신 위치를 기다린 뒤 복원 (`SYNC_WAIT_ON_OPEN`). 늦게 도착하면 그때 배너 표시 |
| 읽는 중 | 60초마다 (`SYNC_INTERVAL`) |
| 일시정지 · 중단 · 쪽 이동 · 다 읽음 · 처음부터 · 위치 초기화 | 0.3초 뒤 바로 (`requestSync()`, 연달아 오면 한 번으로) |
| 앱을 나갈 때 / 돌아올 때 | 저장 / 다른 기기 위치 확인 |
| 문서를 열어 둔 채(읽는 중 아님) 다른 기기 위치가 더 최근이면 | 그 위치로 이동 + 배너 "📱 Mac에서 · 방금" |

- 실패(오프라인 등)해도 기기 안 저장은 계속, 상태에 "⚠️ 동기화 실패" 표시 → 다음 동기화 때 반영
- 연결: 저장소 접근 확인(`checkRepo()`) → 첫 동기화(파일이 없으면 생성 → 쓰기 권한 확인). 실패하면 설정을 지우고 원인 안내 (`connectSync()`)
- 연결 해제: 이 기기의 토큰만 지움 (저장소 데이터·읽기 위치 유지). 같은 사이트의 다른 앱도 함께 해제됨

#### 5-6. 위치 링크 (2026-12-05) — 동기화 없이 넘기기
- 읽는 위치를 주소 `#` 뒤에 담아 둔다: `#f=<파일명|크기>&p=<쪽>&s=<문장>&n=<전체 쪽>&t=<시각>&d=<기기>` (`updateHash()`, `history.replaceState`라 방문 기록은 늘지 않음). `#` 뒤는 서버로 전송되지 않는다
- 이 주소를 Handoff · iCloud 탭 · **[위치 공유]**(공유 시트: AirDrop·메시지·복사)로 다른 기기에 넘긴다
- 링크를 열면(또는 열린 탭에 붙여넣으면 `hashchange`) 더 최근일 때만 그 위치를 가져와 첫 화면에 안내 (`importHashPosition()`)
- 처음으로 가거나 위치를 지우면 주소의 위치도 지움

**검증 기준 (5-5, 5-6)**:
- [ ] iPhone에서 읽다 일시정지 → Mac에서 앱을 열면 "iPhone에서" 최근 파일 안내 → 같은 PDF 선택 → 그 문장부터 이어 읽기
- [ ] Mac에서 더 읽은 뒤 iPhone으로 돌아오면 Mac 위치로 이동
- [ ] 한쪽에서 "처음부터"·다 읽음 → 다른 쪽에서도 위치가 사라지고 되살아나지 않음
- [ ] 오프라인에서도 읽기·기기 안 저장은 정상, 연결되면 반영
- [ ] 위치 공유 링크를 다른 기기에서 열면 그 위치로 이어 읽기

---

### Phase 6: 테스트 및 배포

#### 6-1. 데스크톱 자동 확인 (2026-12-04 수행, 12-05 추가)
- Playwright로 데스크톱 Chrome과 WebKit에서 실행, 실제 음성 엔진 대신 **가짜 SpeechSynthesis**(취소된 utterance의 `onend`가 늦게 오는 iOS 동작을 흉내) 사용
- 12-04 43개 시나리오: 추출·문장 분할, 전체 읽기, 하이라이트 일치, 일시정지·재개, 재시작 후 이어 읽기, 쪽 이동 중 계속 읽기, 문장 탭, 읽는 중 다른 파일 선택, 같은 파일 재선택, 오류 PDF 4종, 위치 삭제, 콘솔 오류 없음
- 12-05 22개 추가 (총 65개 통과): 음성 목록 여성/남성 묶음·효과음 음성 제외, 음성 변경 시 미리 듣기, 설정 저장·복원·기본값, 조각 나누기(숫자 쉼표 제외), 조각별 언어, 쉼표 0.4초·문장 끝 0.8초 쉼 측정, 영어 문장 영어 음성, 쉬는 중 일시정지, 재개 시 끊긴 조각부터, 영어 음성 끄기
- 12-05 동기화 테스트 41개 (별도 스크립트, **가짜 GitHub API + iPhone/Mac 두 브라우저**): 잘못된 토큰·없는 저장소·읽기 전용 토큰·형식 오류 안내, 연결 시 파일 생성, 일시정지 → 저장소 반영·커밋 메시지, 변경 없으면 커밋 안 함, 다른 기기에서 최근 파일 안내·배너·이어 읽기, 열어 둔 문서가 다른 기기 위치로 이동, 충돌(409) 후 재시도·합치기, 삭제 전파·되살아나지 않음, 오프라인 실패 표시·복구, 위치 링크(열린 탭 붙여넣기·새로 열기)·공유, 화면 어둡게(한 번 탭 유지·두 번 탭·Esc), 연결 해제 후 요청 없음
- 엔진별 106개 모두 통과 (Chrome, WebKit)
- 한계: 실제 음성 엔진·iOS 정책(자동 재생, 쉼 타이머 뒤 재생, 백그라운드, Wake Lock), 기기별 음성 목록, **실제 GitHub API 연동**, Handoff로 주소 `#` 뒤가 넘어가는지는 확인하지 못함 → 실기기 테스트 필요
- 테스트 스크립트는 저장소에 포함하지 않음 (임시 스크립트)

#### 6-2. 실기기 테스트 (iPhone)
| 항목 | iOS 16.4~17.x | iOS 18+ |
|------|:---:|:---:|
| 파일 피커 → 다운로드 폴더 PDF 선택 | [ ] | [ ] |
| 한국어 PDF 추출 (단어 중간 공백 없음) | [ ] | [ ] |
| 읽기 시작 / 하이라이트 일치 | [ ] | [ ] |
| 문장·쪽 자동 넘김이 끊기지 않음 | [ ] | [ ] |
| 쉼표·문장 끝 쉼 뒤 이어 읽기 (타이머 뒤 재생이 차단되지 않음) | [ ] | [ ] |
| 음성 목록: 한국어·영어 음성, 여성/남성 묶음, 내려받은 음성 표시 | [ ] | [ ] |
| 음성·속도·음높이 변경 반영 | [ ] | [ ] |
| 일시정지 / 재개 / 중단 | [ ] | [ ] |
| 이어 읽기 (앱 다시 열고 같은 파일 선택) | [ ] | [ ] |
| 읽는 동안 화면 자동 잠금 안 됨 (HTTPS) | [ ] | [ ] |
| 홈 화면 이동 후 복귀 → 재개 | [ ] | [ ] |
| 홈 화면에 추가한 웹앱에서 동작 | [ ] | [ ] |
| 대용량 PDF (10MB+, 100쪽+) 메모리 안정 | [ ] | [ ] |
| 동기화 연결 (실제 GitHub 저장소·토큰) | [ ] | [ ] |
| iPhone ↔ Mac 이어 읽기 (동기화) | [ ] | [ ] |
| 위치 공유 링크 / Handoff로 이어 읽기 | [ ] | [ ] |
| 화면 어둡게 상태에서 읽기 계속 · 두 번 탭 복귀 | [ ] | [ ] |
| 영어 문장은 영어 음성, 한국어 문장은 한국어 음성 | [ ] | [ ] |

#### 6-3. 배포
- HTTPS 정적 호스팅 (예: GitHub Pages에서 저장소의 `pdf-reader/` 경로 공개)
- iPhone Safari에서 URL 접속 → 공유 > "홈 화면에 추가"로 앱처럼 사용
- 파일 앱에서 HTML을 직접 여는 방식은 비권장 (스크립트 실행·CDN 로드가 보장되지 않음)

---

## 4. 파일 구조

```
mobilePDF/
├── README.md
├── 99_작업일지.md            # 작업 일지
├── .gitignore                 # security/ 제외 (토큰 등)
├── docs/
│   ├── 00_pdf리딩웹개발.md    # 조사 보고서
│   ├── 01_dev_plan.md         # 개발 계획서 (본 파일)
│   └── 02_github_sync.md      # GitHub 저장소 동기화 (앱 공용)
└── pdf-reader/
    └── index.html             # 결과물 (HTML + CSS + JS 단일 파일)
```

`index.html` 스크립트 구성:

| 영역 | 주요 함수 |
|------|-----------|
| 파일 처리 | `handlePDFFile()`, `isPDF()`, `describePDFError()` |
| 텍스트 추출 | `loadPDFJS()`, `extractText()`, `normalizeText()`, `splitSentences()`, `chunkLong()` |
| 표시 | `showPage()`, `renderPageDots()`, `highlightSentence()`, `updateProgress()` |
| 음성 읽기 | `startReading()`, `speakCurrent()`, `scheduleNext()`, `handlePlay/Pause/Resume/Stop()`, `finishAll()` |
| 읽기 조각 | `buildUnits()`, `detectLang()`, `gapAfter()` |
| 음성 설정 | `loadVoices()`, `refreshVoices()`, `chooseVoice()`, `fillVoiceSelect()`, `makeUtterance()`, `previewVoice()`, `loadSettings()`, `saveSettings()`, `resetVoiceSettings()` |
| 탐색 | `goToPage()`, `onSentenceTap()` |
| 화면·백그라운드 | `requestWakeLock()`, `releaseWakeLock()`, `onVisibilityChange()` |
| 이어 읽기 | `savePosition()`, `restoreSavedPosition()`, `renderLastReadHint()`, `pruneSavedPositions()`, `clearPosition()`, `markDeleted()` |
| 위치 링크 | `updateHash()`, `clearHash()`, `importHashPosition()`, `onHashChange()`, `sharePosition()` |
| 동기화 모듈 (재사용) | `GHSync.getConfig/setConfig/enabled/checkRepo/readJSON/writeJSON/update` |
| 동기화 (이 앱) | `syncNow()`, `requestSync()`, `syncOnce()`, `localEntries()`, `mergeEntries()`, `applyLocal()`, `onSyncDone()`, `connectSync()`, `disconnectSync()`, `renderSync()` |
| 화면 어둡게 | `enterDarkMode()`, `exitDarkMode()`, `onDarkTap()` |

---

## 5. 핵심 API 요약

### 5.1 pdf.js (legacy 빌드)
```javascript
const BASE = 'https://cdn.jsdelivr.net/npm/pdfjs-dist@5.7.284/legacy/build/';
const pdfjsLib = await import(BASE + 'pdf.min.mjs');
pdfjsLib.GlobalWorkerOptions.workerSrc = BASE + 'pdf.worker.min.mjs';

const pdf = await pdfjsLib.getDocument({ data: new Uint8Array(arrayBuffer) }).promise;
const page = await pdf.getPage(1);            // 1부터 시작
const tc = await page.getTextContent();
const text = tc.items.map(it => it.str + (it.hasEOL ? '\n' : '')).join('');
page.cleanup();
pdf.destroy();
```

### 5.2 Web Speech API (SpeechSynthesis)
```javascript
const utt = new SpeechSynthesisUtterance(unitText); // 조각 하나
utt.voice = voice;            // getVoices()에서 고른 음성 (한국어 조각 = 한국어 음성, 영어 조각 = 영어 음성)
utt.lang = voice.lang;        // 'ko-KR', 'en-US' …
utt.rate = 1.0;               // 속도
utt.pitch = 1.0;              // 음높이 (성별은 voice로만 바꿀 수 있음)
utt.onend = () => { /* 쉼 뒤 다음 조각 */ };
utt.onerror = (e) => { /* e.error: interrupted, canceled, not-allowed, ... */ };
speechSynthesis.speak(utt);   // 첫 호출은 탭 핸들러 안에서

speechSynthesis.cancel();     // 일시정지·중단 모두 cancel로 처리
speechSynthesis.speaking;     // 재생 중
speechSynthesis.pending;      // 대기열에 남은 utterance 있음
```

### 5.3 Screen Wake Lock
```javascript
const lock = await navigator.wakeLock.request('screen'); // HTTPS, Safari 16.4+
lock.release();
```

---

## 6. 개발 일정

| 단계 | 내용 | 예상 기간 | 상태 (2026-12-05) |
|------|------|----------|------|
| Phase 1 | 기본 구조 | 1일 | 구현 완료 · 실기기 검증 대기 |
| Phase 2 | PDF 텍스트 추출 | 2일 | 구현 완료 · 실기기 검증 대기 |
| Phase 3 | 음성 읽기 | 2일 | 구현 완료 · 실기기 검증 대기 |
| Phase 4 | UX 개선 (12-05 음성 설정 추가) | 2일 | 구현 완료 · 실기기 검증 대기 |
| Phase 5 | 읽기 위치 이어 읽기 (12-05 기기 간 동기화·위치 링크 추가) | 1일 | 구현 완료 · 실기기 검증 대기 |
| Phase 6 | 테스트 및 배포 | 2일 | 데스크톱 확인 완료 · 실기기 테스트·배포 미진행 |
| **합계** | | **10일** | |

> 일정은 개발자의 숙련도 및 PDF/음성 관련 이슈 발생 여부에 따라 변동 가능.

---

## 7. 리스크 및 대응 방안

| 리스크 | 영향 | 대응 방안 |
|--------|------|-----------|
| iOS 16.4 미만 기기 | pdf.js 로드 실패 | 지원 범위로 명시, 로드 실패 시 "iOS 16.4 이상 필요" 안내 |
| pdf.js CDN 접속 불가 | PDF를 열 수 없음 | 인터넷 연결 안내. 필요 시 pdf.js 동봉 + Service Worker 캐시 검토 |
| 스캔된 PDF (이미지 기반) | 텍스트 추출 불가 | 안내 메시지, OCR은 범위 밖 (필요 시 서버 사이드) |
| 대용량 PDF 메모리 부족 | 탭 강제 종료 | 100MB 이상 경고, 페이지마다 `cleanup()`, 끝나면 `destroy()` |
| 자동 재생 정책 | 탭 없이 음성 재생 불가 | 모든 재생은 버튼·문장 탭에서 시작, 차단 시 일시정지 상태로 전환 |
| 백그라운드·화면 잠금 | 음성 중단 (웹에서 우회 불가) | Wake Lock으로 잠금 방지, 복귀 시 재개 버튼으로 이어 읽기. 백그라운드가 꼭 필요하면 클라우드 TTS + 오디오 또는 네이티브 앱 (조사 보고서 §2.4) |
| 쉼 타이머 뒤 `speak()` 차단 | 쉼에서 읽기가 멈춤 | 차단되면 일시정지 상태로 바꾸고 "재개를 누르세요" 표시. 쉼을 0으로 하면 `onend`에서 바로 이어 읽음 (실기기 확인 필요) |
| 원하는 음성(남성 등) 부재 | 고를 음성이 없음 | 화면에 iPhone 설정 › 손쉬운 사용 › 읽기 및 말하기 › 음성에서 내려받도록 안내. 음성이 하나도 없으면 "기기 기본 음성"으로 `lang`만 지정 |
| 성별 표시 오류 | 여성/남성 묶음이 틀림 | Apple 음성 이름 표 기준. 표에 없는 음성은 "기타" |
| 한글·영어 섞인 조각 | 영어 단어를 한국어 음성으로 읽음 | 알려진 제약. 영어만 있는 조각만 영어 음성 |
| localStorage 저장 실패 | 이어 읽기 안 됨 | 저장 실패는 무시하고 읽기는 계속. 최근 30개 파일만 보관 |
| 같은 이름·같은 크기의 다른 파일 | 위치가 섞일 수 있음 | 드문 경우로 보고 허용 (전체 해시는 대용량에서 비용 큼) |
| 동기화 토큰 유출 | `app-data` 저장소 읽기·쓰기 가능 | 토큰 범위를 그 저장소·Contents로 제한, 이 사이트에 외부 스크립트를 넣지 않음, 유출 시 GitHub에서 토큰 삭제 |
| 토큰 만료 | 동기화 실패 | 상태에 원인 표시, 새 토큰으로 다시 연결. 읽기·기기 안 저장은 계속 |
| 두 기기 동시 저장 | 한쪽 내용 유실 | 409/422면 다시 읽어 합친 뒤 저장 (최대 3회) |
| 다른 기기에서 파일명·크기가 다른 PDF | 이어 읽기 안 됨 | iCloud Drive의 같은 파일을 쓰도록 안내 |

---

## 8. 성공 기준

> 실기기(iPhone) 테스트 후 체크한다. 2026-12-04 기준 데스크톱 자동 확인만 완료.

- [ ] iPhone 다운로드 폴더에서 PDF 파일 선택 가능
- [ ] 선택된 PDF에서 텍스트 추출 성공 (iOS 16.4+)
- [ ] 추출된 텍스트를 음성으로 읽기 성공, 하이라이트가 읽는 문장과 일치
- [ ] 읽기 / 일시정지 / 재개 / 중단 기능 정상 동작
- [ ] 진행률 표시 정확
- [ ] 단일 HTML 파일로 HTTPS 배포
- [ ] 모바일 Safari에서 전체 흐름 정상 동작
- [ ] 앱을 다시 열고 같은 파일을 선택하면 지난번 읽던 문장부터 이어 읽기
- [ ] 음성(여성/남성)·속도·음높이·쉼 설정이 반영되고 유지됨, 영어 문장은 영어 음성으로 읽음
- [ ] iPhone에서 읽던 위치를 Mac에서 이어 읽기 (동기화 또는 위치 링크)

---

## 9. 다음 액션

1. 변경분 푸시 → GitHub Pages(`https://ochjjy.github.io/mobilePDFReader/pdf-reader/`)에서 확인
2. iPhone·Mac 실기기 테스트 (§6-2 체크리스트, 동기화 연결 포함), 결과를 작업일지에 기록
3. 실기기 결과에 따라 보완: 음성 자동 넘김·쉼 뒤 이어 읽기 끊김, 음성 목록, Wake Lock 동작, 홈 화면 웹앱 동작
4. 백그라운드 재생이 꼭 필요하면 방식 결정: 클라우드 TTS + 오디오 / 네이티브 앱 (조사 보고서 §2.4)
5. 필요 시 검토: 텍스트 IndexedDB 저장(파일 재선택 없이 이어 읽기)

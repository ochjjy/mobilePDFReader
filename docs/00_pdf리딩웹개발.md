# iPhone PDF 리딩 웹앱 개발 조사 보고서

> **개정 이력**
> - 2026-11-30: 초안
> - 2026-12-04: 정정 — "WebKit PDFDocument API (iOS 18+)" 항목 삭제 (존재하지 않는 웹 API), pdf.js 단일 경로로 변경, 지원 범위를 iOS 16.4+로 조정, 음성 읽기·화면 잠금·배포 관련 내용 보완
> - 2026-12-05: 음성 설정(음성 선택·음높이·쉼), 영어 문장 영어 음성, 백그라운드 재생 조사 결과 추가
> - 2026-12-05: 기기 간 이어 읽기(GitHub 비공개 저장소 동기화·위치 링크), 화면 어둡게 추가
> - 2026-12-05: 최근 파일 목록에서 연 파일의 자동 읽기 시작 (재생 제한 미리 풀기)

---

## 1. 프로젝트 개요

아이폰의 다운로드 폴더(Files 앱)에서 PDF 파일을 선택하면, 해당 PDF의 내용을 음성으로 읽어주는 웹페이지를 개발하는 것. 결과물은 단일 HTML 파일이며, HTTPS로 호스팅해 모바일 Safari에서 연다.

---

## 2. 기술 스택 분석

### 2.1 PDF 텍스트 추출

| 방법 | 웹에서 사용 가능 | 비고 |
|------|----------------|------|
| **pdf.js** (Mozilla) | ✅ **채택** | 업계 표준, CDN에서 ES Module로 로드 |
| PDFKit `PDFDocument` | ❌ 불가 | iOS·macOS **네이티브 앱** 프레임워크(Swift/Obj-C). Safari의 JavaScript에는 노출되지 않음 |

> ⚠️ **정정**: 초안에는 "Safari 18부터 `PDFDocument.load()` / `pdf.getText()`로 라이브러리 없이 텍스트 추출 가능"이라고 적혀 있었으나, 그런 웹 API는 없다. Safari 콘솔에서 `'PDFDocument' in window`는 `false`다. 따라서 **iOS 버전과 관계없이 pdf.js만 사용**한다.

#### pdf.js 빌드 선택

pdf.js는 기본 빌드와 `legacy` 빌드를 따로 배포한다. 기본 빌드는 최신 브라우저용이고(구형 브라우저용 변환을 하지 않음), 구형 브라우저는 legacy 빌드를 써야 한다.

| pdfjs-dist 버전 | legacy 빌드 대상 Safari |
|----------------|------------------------|
| 4.x, 5.x | **16.4 이상** |
| 6.x | 18 이상 |

(출처: pdf.js 저장소 `gulpfile.mjs`의 `ENV_TARGETS`)

→ **채택: `pdfjs-dist@5.7.284` legacy 빌드 → 지원 범위 iOS 16.4 이상**

```javascript
const BASE = 'https://cdn.jsdelivr.net/npm/pdfjs-dist@5.7.284/legacy/build/';
const pdfjsLib = await import(BASE + 'pdf.min.mjs');
pdfjsLib.GlobalWorkerOptions.workerSrc = BASE + 'pdf.worker.min.mjs';

const pdf = await pdfjsLib.getDocument({ data: new Uint8Array(arrayBuffer) }).promise;
for (let i = 1; i <= pdf.numPages; i++) {
  const page = await pdf.getPage(i);
  const tc = await page.getTextContent();
  // 줄 끝(hasEOL)에서만 줄바꿈. 조각마다 공백을 넣으면 한글 단어 중간에 공백이 생김
  const text = tc.items.map(it => it.str + (it.hasEOL ? '\n' : '')).join('');
}
```

**주의**: pdf.js를 CDN에서 받으므로 **PDF를 열 때 인터넷 연결이 필요**하다(음성 읽기 자체는 오프라인 가능). 완전 오프라인이 필요하면 pdf.js 파일을 함께 배포하고 Service Worker로 캐시해야 하는데, 이는 "단일 HTML 파일" 목표와 상충한다.

### 2.2 음성 읽기 (Text-to-Speech)

**Web Speech API - SpeechSynthesis** 사용. iOS Safari에서 지원됨.

```javascript
const utterance = new SpeechSynthesisUtterance(text);
utterance.lang = 'ko-KR';   // 한국어
utterance.rate = 1.0;       // 속도 (명세상 0.1 ~ 10, 실제로 알아들을 수 있는 범위는 훨씬 좁음)
utterance.pitch = 1.0;      // 음높이 (0 ~ 2)
speechSynthesis.speak(utterance);

speechSynthesis.cancel();   // 중단 (대기열 전체 삭제)
speechSynthesis.getVoices(); // 사용 가능한 음성 목록
```

**iOS Safari 특성**:
- 기기 내장 음성을 쓰므로 오프라인 동작 가능
- 음성 목록은 비동기로 채워질 수 있음 → `voiceschanged` 이벤트에서 다시 조회하고, `lang`이 `ko`로 시작하는 음성을 고른다
- **첫 `speak()`는 사용자 탭 이벤트 안에서 동기적으로 호출**해야 한다. 파일 선택 → PDF 추출(비동기) 후 자동 재생은 차단될 수 있으므로 "읽기 / 이어 읽기" 버튼이 필요하다
  - (2026-12-05) 탭 이벤트 안에서 `speak()`가 한 번 호출되면 그 페이지에서는 이후 탭 없이도 재생된다. 최근 파일 목록을 탭할 때 소리 없는 utterance를 한 번 말해 두고, 파일 선택·추출 뒤 바로 읽기를 시작한다. 막히면 오류 없이 소리만 안 날 수 있어 5초 안에 시작되지 않으면 일시정지로 전환한다 (실기기 확인 필요)

**읽기 단위 결정 — 문장 단위 utterance**:

| 방식 | 문제 |
|------|------|
| 페이지 전체를 utterance 1개로 | 지금 어디를 읽는지 알 수 없음(하이라이트 불가). 긴 utterance에서 끊김·`onend` 누락이 보고됨 |
| `onboundary`로 위치 추적 | 지원 여부와 정확도가 브라우저·음성마다 다름 → 하이라이트 기준으로 쓰기 어려움 |
| 읽기 속도로 위치 추정 (타이머) | 한국어에서 실제 읽는 위치와 어긋남 |
| **문장 하나 = utterance 하나** | ✅ 하이라이트가 정확하고, 일시정지·이어 읽기를 문장 단위로 처리 가능 |

(2026-12-05) 문장을 다시 **쉼표 위치에서 조각**으로 나눠 조각 하나 = utterance 하나로 읽는다. 조각 사이에 쉼을 넣고, 조각마다 언어를 정하기 위해서다 (아래 "음성 설정" 참고). 하이라이트·위치 저장은 그대로 문장 단위.

문장 단위로 읽을 때 알아둘 점:
- 조각 하나를 다 읽으면 `onend`에서 다음 조각을 `speak()`한다 (첫 탭 이후에는 사용자 제스처 없이도 이어서 재생됨)
- 일시정지는 `pause()/resume()` 대신 **`cancel()` + 위치 기억 → 재개 시 그 문장부터 다시 읽기**로 구현 (pause/resume은 브라우저별 동작이 불안정)
- `cancel()` 뒤에 **취소된 utterance의 `onend`가 늦게 도착**할 수 있다 → 재생 세션 번호를 두고 지난 세션의 이벤트는 무시
- 문장부호 없이 긴 텍스트(표, 슬라이드)는 일정 길이(200자)에서 잘라 utterance가 지나치게 길어지지 않게 한다
- 문장 분할에 정규식 lookbehind `(?<=...)`를 쓰지 않는다 — Safari 16.4 미만에서는 파싱 오류로 **스크립트 전체가 실행되지 않는다**

**음성 설정 (2026-12-05)**:

| 요구 | 웹에서 가능한 범위 | 구현 |
|------|-------------------|------|
| 속도 | `utterance.rate` | 슬라이더 0.5 ~ 2.5 |
| 음정·톤 | `utterance.pitch`만 있음 (톤을 따로 바꾸는 속성은 없음) | "음높이(톤)" 슬라이더 0.5 ~ 2.0. 목소리 느낌은 음성을 바꿔서 조절 |
| 남성 / 여성 | `getVoices()`는 **성별을 알려주지 않음**. 기기에 설치된 음성만 고를 수 있음 | Apple 음성 이름으로 여성/남성/기타로 묶어 표시 (예: 한국어 여성 Yuna·Sora·Suhyun, 남성 Minsu·Eddy·Reed·Rocko·Grandpa) |
| 쉼표·마침표에서 더 쉬기 | SSML(`<break>`) 미지원 | 쉼표에서 조각을 나누고 조각 사이에 타이머로 쉼 (쉼표 쉼 0 ~ 1.5초, 문장 끝 쉼 0 ~ 2초) |
| 영어 문장을 원어민 음성으로 | 조각마다 다른 `voice`·`lang` 지정 가능 | 한글이 없고 영어 글자가 있는 조각은 영어 음성(기본 Samantha, 미국)으로 읽음 |

- 남성 한국어 음성(Minsu 등)이나 고음질 음성은 기본 설치가 아닐 수 있다 → **설정 › 손쉬운 사용 › 읽기 및 말하기 › 음성**에서 내려받아야 목록에 나온다. 내려받은 음성이 Safari 목록에 나오는지는 iOS 버전에 따라 다를 수 있어 실기기 확인 필요
- 숫자 쉼표(`1,000`)처럼 뒤에 공백이 없는 쉼표에서는 나누지 않는다
- 한글과 영어가 섞인 조각은 한국어 음성으로 읽는다 (단어 단위 언어 전환은 하지 않음)
- 쉼 타이머(`setTimeout`) 뒤의 `speak()`가 iOS에서 차단되지 않는지는 실기기 확인 필요. 차단되면 "재생이 차단됨 · 재개를 누르세요"로 멈추고, 쉼을 0으로 하면 기존처럼 `onend`에서 바로 이어 읽는다

### 2.3 파일 선택 (iPhone Downloads 폴더)

| 방법 | iOS Safari 지원 | 설명 |
|------|----------------|------|
| `<input type="file">` | ✅ **지원** | 유일한 파일 선택 방법 |
| File System Access API (`showOpenFilePicker`) | ❌ 미지원 | Safari는 macOS에서도 미지원. Safari가 지원하는 OPFS(`navigator.storage.getDirectory()`)는 사이트 전용 저장소일 뿐 사용자 파일 접근이 아님 |

```html
<input type="file" id="pdfInput" accept=".pdf,application/pdf" />
```

**동작 방식**:
1. `<input type="file">` 탭 → iOS 파일 피커 열림
2. `Files > 다운로드` 또는 `iCloud Drive`에서 선택
3. 선택된 PDF가 `File` 객체로 전달됨 → `file.arrayBuffer()`로 읽음

**중요**: 웹페이지는 사용자가 골랐던 파일을 **나중에 다시 열 수 없다**. 따라서 "앱을 다시 열면 같은 PDF가 자동으로 열려 이어 읽기"는 불가능하고, **같은 파일을 다시 선택하면 저장된 위치로 이동**하는 방식으로 구현한다. (대안: 추출한 텍스트를 IndexedDB에 저장하면 파일을 다시 고르지 않고도 이어 읽을 수 있음 — 추후 검토)

**다른 기기에서 이어 읽기 (2026-12-05)**: Safari는 localStorage를 iCloud로 동기화하지 않는다. 검토한 방법:

| 방법 | 자동 | 비용·조건 | 판단 |
|------|:---:|------|------|
| 주소 `#`에 위치 담기 → Handoff·iCloud 탭·공유 | ❌ | 없음 | ✅ 채택 (예비 수단) |
| **GitHub 비공개 저장소** (Contents API, 앱별 폴더) | ✅ | 무료, 토큰 1개 | ✅ **채택** — 다른 앱도 같은 저장소의 폴더로 재사용 ([02_github_sync.md](02_github_sync.md)) |
| GitHub Gist | ✅ | 무료 | 폴더 없음, 비공개여도 주소를 알면 열람 가능, 토큰이 모든 Gist에 접근 → 저장소 방식이 나음 |
| Firebase (Firestore + 로그인) | ✅ | 무료 한도(Spark) 충분 | 로그인·프로젝트 설정 필요, 외부 SDK |
| Cloudflare Workers + KV, Supabase | ✅ | 무료 한도 | 별도 서비스·서버 코드 |
| iCloud (CloudKit JS) | ✅ | Apple 개발자 등록 연 $99 | 제외 |

어느 방법이든 **PDF 파일은 두 기기에 모두 있어야 한다** (iCloud Drive 권장). 동기화되는 것은 위치(파일명·쪽·문장)뿐이다.

### 2.4 화면 잠금 · 백그라운드

- iOS Safari는 **백그라운드 전환·화면 잠금 시 웹페이지의 스크립트를 멈추고 음성도 멈춘다**. 웹페이지 쪽에서 SpeechSynthesis를 백그라운드에서 계속 돌릴 방법은 찾지 못했다 (2026-12-05 조사):
  - WebKit 버그 리포트: Safari가 백그라운드이거나 화면이 꺼지면 JavaScript 실행이 멈춰 `audio`의 `ended` 이벤트조차 오지 않는다는 보고
  - Apple 개발자 포럼: 네이티브 `AVSpeechSynthesizer`도 백그라운드 오디오 세션을 켠 상태에서 화면 잠금 시 멈췄다가 해제하면 이어지는 사례
  - `AudioContext`나 무음 오디오로 페이지를 깨워 두는 방법은 근거가 없다 (기존 코드의 해당 처리는 삭제)
- 현재 구현: **Screen Wake Lock API** (`navigator.wakeLock.request('screen')`, Safari 16.4+)로 읽는 동안 화면 자동 잠금을 막는다. **HTTPS(보안 컨텍스트)에서만** 동작하며, 홈 화면에 추가한 웹앱에서는 iOS 버전에 따라 동작하지 않을 수 있다 → 실기기 확인 필요
- 앱으로 돌아왔을 때 음성이 끊겨 있으면 일시정지 상태로 바꿔 "재개"로 이어 읽게 한다
- **화면을 끌 수도 없다**: 웹페이지에는 화면 끄기·밝기 조절 API가 없다. 대신 "화면 어둡게"로 화면을 검게 덮고 계속 읽는다. OLED 아이폰은 검은 화소가 꺼져 배터리를 거의 쓰지 않고, LCD 모델은 밝기를 직접 낮춰야 한다

**백그라운드 재생이 꼭 필요하면** 음성을 만드는 방식 자체를 바꿔야 한다:

| 방식 | 백그라운드 | 조건·비용 |
|------|-----------|-----------|
| 지금 방식 (SpeechSynthesis) | ❌ | — |
| 클라우드 TTS로 음성 파일(MP3)을 만들어 `<audio>`로 재생 | 가능성 있음 — 음악처럼 재생되고 잠금 화면 제어 가능. 단 백그라운드에선 다음 파일로 넘기는 스크립트가 멈출 수 있어 긴 파일 하나로 만들어야 하고, 실기기 확인 필요 | API 키를 숨길 서버(서버리스 함수) 필요, 사용량 과금, **PDF 텍스트가 외부 서비스로 전송됨**, 인터넷 필요 |
| 네이티브 iOS 앱 | 가능 — 음성을 오디오로 만들어 백그라운드 오디오로 재생 (책 읽어주는 앱들이 쓰는 방식) | Swift 개발, Mac·Xcode, 앱 설치 방법(개발자 계정 등) 필요 |

### 2.5 배포

| 방식 | 판단 |
|------|------|
| HTTPS 정적 호스팅 (GitHub Pages 등) | ✅ **권장** — Wake Lock 등 보안 컨텍스트가 필요한 기능 동작, Safari에서 링크로 열거나 홈 화면에 추가 |
| 파일 앱에서 HTML 파일 직접 열기 | ❌ 비권장 — 스크립트 실행과 CDN 로드가 보장되지 않음 |

---

## 3. 전체 아키텍처

```
┌────────────────────────────────────────────────┐
│      단일 HTML 파일 (HTTPS 호스팅, iOS Safari)    │
│                                                 │
│  1. PDF 파일 선택                                │
│     └─ <input type="file" accept=".pdf">        │
│                                                 │
│  2. PDF 텍스트 추출                              │
│     ├─ pdf.js legacy 빌드 (CDN, iOS 16.4+)      │
│     ├─ 페이지별 추출 (텍스트 없는 쪽은 건너뜀)    │
│     └─ 문장 분할                                 │
│                                                 │
│  3. 음성 읽기                                    │
│     └─ SpeechSynthesis, 조각(쉼표 단위) utterance │
│        ├─ 읽기 / 일시정지 / 재개 / 중단           │
│        ├─ 지금 읽는 문장 하이라이트               │
│        ├─ 쉼표·문장 끝 쉼, 영어 조각은 영어 음성   │
│        └─ 페이지 자동 넘김                       │
│                                                 │
│  4. 읽기 위치·음성 설정 저장 (localStorage)        │
│     ├─ 같은 파일 재선택 시 이어 읽기              │
│     └─ 기기 간: GitHub 비공개 저장소 / 위치 링크  │
│                                                 │
│  5. 화면 꺼짐 방지 (Screen Wake Lock)             │
└────────────────────────────────────────────────┘
```

---

## 4. 필수 라이브러리 / API

| 항목 | 용도 | 제공 |
|------|------|------|
| **pdf.js** 5.7.284 (legacy 빌드) | PDF 텍스트 추출 | `cdn.jsdelivr.net/npm/pdfjs-dist@5.7.284/legacy/build/` |
| **SpeechSynthesis** | 음성 읽기 | 브라우저 내장 |
| **Screen Wake Lock** | 읽는 동안 화면 잠금 방지 | 브라우저 내장 (Safari 16.4+, HTTPS) |
| **localStorage** | 읽기 위치·음성 설정 저장 | 브라우저 내장 |
| **GitHub Contents API** | 기기 간 읽기 위치 동기화 (선택) | 비공개 저장소 + Fine-grained 토큰 |

---

## 5. 구현 단계

상세 내용은 [01_dev_plan.md](01_dev_plan.md) 참고.

| Phase | 내용 |
|-------|------|
| 1 | 기본 구조: HTML/CSS, 파일 선택·검증 |
| 2 | PDF 텍스트 추출: pdf.js, 페이지별 추출, 문장 분할, 오류 처리 |
| 3 | 음성 읽기: 문장 단위 읽기, 재생 제어, 페이지 자동 넘김 |
| 4 | UX: 음성 설정(음성·속도·음높이·쉼·영어 음성), 하이라이트·자동 스크롤, 문장 탭, 화면 꺼짐 방지 |
| 5 | 읽기 위치 이어 읽기 (기기 간 동기화·위치 링크 포함) |
| 6 | 테스트 및 배포 |

---

## 6. 고려사항 및 제약

### 6.1 iOS Safari 제약
- **지원 범위**: iOS 16.4 이상 (pdf.js legacy 빌드 기준)
- **자동 재생 정책**: 첫 `speak()`는 사용자 탭 안에서 호출해야 함
- **백그라운드·화면 잠금**: 음성 중단 (웹에서 우회 불가, §2.4) → Wake Lock으로 잠금 방지, 돌아오면 재개 버튼으로 이어 읽기
- **메모리**: 대용량 PDF는 페이지마다 `page.cleanup()`, 추출 후 `pdf.destroy()`
- **파일 재접근 불가**: 이어 읽기는 같은 파일을 다시 선택해야 함

### 6.2 PDF 관련 제약
- **스캔된 PDF (이미지 기반)**: 텍스트 추출 불가 → 안내 메시지 (OCR은 범위 밖. 필요 시 서버 사이드 권장)
- **암호화된 PDF**: 열 수 없다는 안내 (비밀번호 입력 기능은 미구현)
- **복잡한 레이아웃**: 다단·표에서 텍스트 순서가 뒤섞일 수 있음
- **텍스트 없는 쪽**: 건너뛰고, 화면에는 PDF 실제 쪽 번호를 표시
- **대용량 PDF (100MB+)**: 처리 전에 경고

### 6.3 음성 관련 제약
- **기기별 음성 차이**: 설치된 음성에 따라 품질과 고를 수 있는 목소리(남성·여성)가 다름
- **다른 언어**: 영어 조각은 영어 음성으로 읽음. 한글과 영어가 섞인 조각, 영어 외 언어는 한국어 음성으로 읽힘
- **성별 표시**: Apple 음성 이름 기준. 목록에 없는 음성은 "기타"로 표시
- **오프라인**: 음성은 기기 내장이라 가능, 단 PDF를 여는 데는 pdf.js 다운로드가 필요

---

## 7. 추천 기술 스택 요약

| 항목 | 선택 | 이유 |
|------|------|------|
| PDF 추출 | pdf.js 5.7.284 legacy 빌드 | 웹에서 쓸 수 있는 유일한 현실적 선택, Safari 16.4+ 대상 빌드 |
| 음성 읽기 | SpeechSynthesis, 조각(문장을 쉼표에서 나눔) 단위 utterance | 정확한 하이라이트, 문장 단위 일시정지·이어 읽기, 쉼·언어별 음성 |
| 파일 선택 | `<input type="file">` | iOS Safari 유일한 파일 선택 방법 |
| 위치 저장 | localStorage (파일명 + 크기 키) | 단순, 오프라인 |
| 기기 간 동기화 | GitHub 비공개 저장소 (앱별 폴더) | 서버·비용 없음, 다른 앱에 재사용 |
| UI 프레임워크 | **없음** (vanilla JS + CSS) | 단일 HTML 파일, 경량 |
| 빌드 도구 | **없음** | pdf.js는 CDN에서 로드 |
| 배포 | HTTPS 정적 호스팅 | Wake Lock 등 보안 컨텍스트 필요 |

---

## 8. 핵심 흐름 (요약 코드)

실제 구현은 [pdf-reader/index.html](../pdf-reader/index.html) 참고.

```javascript
// 문장 단위 읽기: 문장 하나를 읽고 끝나면 다음 문장
let session = 0;

function startReading(pageIdx, sentIdx) {   // 반드시 버튼 탭 핸들러 안에서 호출
  session++;
  speechSynthesis.cancel();
  pos = { pageIdx, sentIdx };
  speakCurrent();
}

function speakCurrent() {
  const mySession = session;
  const text = pages[pos.pageIdx].sentences[pos.sentIdx];
  const utt = new SpeechSynthesisUtterance(text);
  utt.lang = 'ko-KR';
  utt.onend = () => {
    if (mySession !== session) return;   // 취소된 utterance의 늦은 onend 무시
    advance();                           // 다음 문장 (페이지 끝이면 다음 페이지)
    speakCurrent();
  };
  highlight(pos.sentIdx);                // 지금 speak하는 문장 = 하이라이트
  savePosition();                        // localStorage
  speechSynthesis.speak(utt);
}

function pause() {                       // pause() 대신 cancel + 위치 기억
  session++;
  speechSynthesis.cancel();
}
```

---

## 9. 결론

**가능합니다.** 다음 구성으로 구현:

1. ✅ **PDF 텍스트 추출**: pdf.js legacy 빌드 (iOS 16.4+)
2. ✅ **음성 읽기**: SpeechSynthesis, 문장 단위 utterance
3. ✅ **파일 선택**: `<input type="file">`
4. ✅ **단일 HTML 파일**: pdf.js만 CDN에서 로드, vanilla JS + CSS

**핵심 요구사항**:
- 지원 범위는 **iOS 16.4 이상** (초안의 "iOS 13+"는 pdf.js 4.x 이후 기준으로 불가능)
- PDF를 열 때 인터넷 연결 필요 (pdf.js 다운로드)
- 음성 재생은 반드시 사용자 탭으로 시작
- HTTPS로 호스팅해서 사용

---

## 10. 다음 단계

1. HTTPS 호스팅 (예: GitHub Pages) 후 iPhone에서 접속 테스트
2. 실기기 테스트: iOS 16.4~17.x, 18+ 각각 (음성 목록·쉼 뒤 이어 읽기·영어 음성 포함)
3. 화면 잠금·백그라운드 전환 시 동작 확인 (Wake Lock 포함)
4. 백그라운드 재생이 꼭 필요하면 §2.4의 방식 중 선택 (클라우드 TTS + 오디오 / 네이티브 앱)
5. 필요 시 검토: 텍스트를 IndexedDB에 저장해 파일 재선택 없이 이어 읽기

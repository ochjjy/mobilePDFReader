# iPhone PDF 리딩 웹앱 개발 조사 보고서

## 1. 프로젝트 개요

아이폰의 다운로드 폴더(Files 앱)에서 PDF 파일을 선택하면, 해당 PDF의 내용을 음성으로 읽어주는 웹페이지를 개발하는 것. 결과물은 단일 HTML 파일로 제공되며, 모바일 Safari에서 동작해야 함.

---

## 2. 기술 스택 분석

### 2.1 PDF 텍스트 추출

| 방법 | 지원 iOS 버전 | 특징 |
|------|--------------|------|
| **WebKit PDFDocument API** (네이티브) | iOS 18+ | Safari 18부터 지원, third-party library 없이 텍스트 추출 가능 |
| **pdf.js** (Mozilla) | iOS 13+ (전체 브라우저) | 업계 표준, CDN으로 standalone script 사용 가능 |

#### WebKit PDFDocument API (iOS 18+ 권장)

```javascript
if ('PDFDocument' in window) {
  const pdf = await PDFDocument.load(fileObject); // Blob 또는 ArrayBuffer
  const text = await pdf.getText();              // 전체 텍스트 추출
  console.log(text);
}
```

**장점**: library 없이 네이티브 API, 메모리 효율적  
**단점**: iOS 18+만 지원 (fallback 필요)

#### pdf.js (fallback용)

```javascript
// CDN으로 로드
import * as pdfjsLib from 'https://cdn.jsdelivr.net/npm/pdfjs-dist@4.9.153/+esm';

const pdf = await pdfjsLib.getDocument(arrayBuffer).promise;
let fullText = '';
for (let i = 1; i <= pdf.numPages; i++) {
  const page = await pdf.getPage(i);
  const textContent = await page.getTextContent();
  fullText += textContent.items.map(item => item.str).join(' ') + '\n';
}
```

**CDN 링크**:
- `https://cdn.jsdelivr.net/npm/pdfjs-dist@4.9.153/+esm` (ES Module)
- `https://unpkg.com/pdfjs-dist@4.9.153/build/pdf.min.js` (UMD)

### 2.2 음성 읽기 (Text-to-Speech)

**Web Speech API - SpeechSynthesis** 사용. iOS Safari에서 **완전히 지원**됨.

```javascript
// 음성 읽기
const utterance = new SpeechSynthesisUtterance(text);
utterance.lang = 'ko-KR';           // 한국어
utterance.rate = 1.0;              // 속도 (0.1 ~ 10)
utterance.pitch = 1.0;             // 음높이 (0 ~ 2)
speechSynthesis.speak(utterance);

// 일시정지 / 재개
speechSynthesis.pause();
speechSynthesis.resume();
speechSynthesis.cancel();          // 중단

// 사용 가능한 음성 목록
speechSynthesis.getVoices();       // 'ko-KR' 음성 필터링
```

**iOS Safari 지원 정보**:
- `SpeechSynthesis` API: iOS 7+ 전체 지원
- `getVoices()`: iOS 7+ 지원 (단, iOS 15+부터 `onvoiceschanged` 이벤트 필요)
- 한국어 음성 (`ko-KR`): device에 설치된 Korean voice 사용
- 오프라인 동작 가능 (device 내장 synthesizer)

**주의사항**:
- iOS Safari에서는 `speechSynthesis.speak()`가 user gesture (터치 등) 후에만 동작
- 페이지 로드 직후 자동 재생은 차단됨 → "읽기 시작" 버튼 필요
- `speechSynthesis.onboundary` 이벤트로 현재 읽는 위치 추적 가능

### 2.3 파일 선택 (iPhone Downloads 폴더)

| 방법 | iOS Safari 지원 | 설명 |
|------|----------------|------|
| `<input type="file">` | ✅ **지원** | 유일한 파일 선택 방법 |
| File System Access API | ❌ 미지원 | macOS Safari만 지원, iOS Safari는 미지원 |

#### 파일 선택 코드

```html
<input type="file" id="pdfInput" accept=".pdf,application/pdf" />
```

**동작 방식**:
1. `<input type="file">` 탭 → iOS 네이티브 파일 피커 열림
2. 피커에서 `Files > Downloads` 또는 `iCloud Drive` 선택 가능
3. 선택된 PDF 파일이 `File` 객체로 JavaScript에 전달됨
4. `file.arrayBuffer()` 또는 `file.stream()`으로 읽음

**중요**: iOS Safari는 filesystem에 직접 접근 불가. `input type="file"`이 유일한 방법.

---

## 3. 전체 아키텍처

```
┌─────────────────────────────────────────────┐
│           단일 HTML 파일 (모바일 Safari)       │
│                                              │
│  1. PDF 파일 선택                           │
│     └─ <input type="file" accept=".pdf">    │
│                                              │
│  2. PDF 텍스트 추출                         │
│     ├─ WebKit PDFDocument (iOS 18+)         │
│     └─ pdf.js fallback (iOS 13+)            │
│                                              │
│  3. 음성 읽기                                │
│     └─ Web Speech API (SpeechSynthesis)     │
│        ├─ 읽기 / 일시정지 / 재개 / 중단     │
│        └─ 페이지별 진행 표시                │
│                                              │
│  4. UI / UX                                  │
│     ├─ 페이지네이션 (페이지별 읽기)          │
│     ├─ 진행률 표시                           │
│     └─ 텍스트 미리보기                       │
└─────────────────────────────────────────────┘
```

---

## 4. 필수 라이브러리

| 라이브러리 | 용도 | CDN |
|-----------|------|-----|
| **pdf.js** | PDF 텍스트 추출 (fallback) | `cdn.jsdelivr.net/npm/pdfjs-dist@4.9.153/+esm` |
| **SpeechSynthesis** | 음성 읽기 | **네이티브 API** (추가 library 불필요) |

---

## 5. 구현 단계

### Phase 1: 기본 구조
1. HTML 파일 생성 (반응형 디자인)
2. PDF 파일 선택 UI (`input type="file"`)
3. 선택된 파일 읽기 (`FileReader` / `arrayBuffer`)

### Phase 2: PDF 텍스트 추출
1. WebKit `PDFDocument` API 우선 사용 (iOS 18+)
2. 지원 안 되면 `pdf.js`로 fallback
3. 페이지별 텍스트 추출 로직

### Phase 3: 음성 읽기
1. `SpeechSynthesis` 연동
2. 페이지별 읽기 / 일시정지 / 재개 / 중단 버튼
3. 진행률 표시 (현재 페이지 / 전체 페이지)
4. 속도 조절 슬라이더

### Phase 4: UX 개선
1. 텍스트 미리보기 영역
2. 페이지네이션 UI
3. 로딩 인디케이터
4. 에러 처리 (스캔된 PDF, 암호화된 PDF 등)

---

## 6. 고려사항 및 제약

### 6.1 iOS Safari 제약
- **오토플레이 정책**: `speechSynthesis.speak()`는 반드시 user gesture 이후에 호출
- **백그라운드 제한**: 앱이 백그라운드로 가면 음성 재생 중단됨
- **메모리 제한**: 대용량 PDF 처리 시 메모리 부족 가능성
- **File System Access API**: iOS Safari에서 미지원 → `input type="file"`만 사용

### 6.2 PDF 관련 제약
- **스캔된 PDF (이미지 기반)**: 텍스트 추출 불가 → OCR 필요 (client-side OCR은 무거움)
- **암호화된 PDF**: 비밀번호 필요
- **복잡한 레이아웃**: 텍스트 순서 왜곡 가능
- **대용량 PDF (10MB+)**: 메모리 주의, 페이지별 처리 권장

### 6.3 음성 관련 제약
- **device별 voice 차이**: iOS device에 따라 사용 가능한 Korean voice 다름
- **오프라인 동작**: device 내장 synthesizer 사용 → 인터넷 불필요
- **한국어 음성**: `ko-KR` 언어 코드 사용

---

## 7. 추천 기술 스택 요약

| 항목 | 선택 | 이유 |
|------|------|------|
| PDF 추출 | WebKit PDFDocument + pdf.js fallback | iOS 18+ 네이티브 + 호환성 |
| 음성 읽기 | Web Speech API (SpeechSynthesis) | iOS Safari 완전 지원, library 불필요 |
| 파일 선택 | `<input type="file">` | iOS Safari 유일한 파일 선택 방법 |
| UI 프레임워크 | **없음** (vanilla JS + CSS) | 단일 HTML 파일 목표, 경량화 |
| 빌드 도구 | **없음** | CDN으로 pdf.js 로드, single-file 배포 |

---

## 8. 핵심 코드 스니펫 종합

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PDF 리딩</title>
</head>
<body>
  <!-- 1. 파일 선택 -->
  <input type="file" id="pdfInput" accept=".pdf,application/pdf">

  <!-- 2. 컨트롤 -->
  <button id="btnPlay">읽기</button>
  <button id="btnPause">일시정지</button>
  <button id="btnStop">중단</button>
  <div id="progress">페이지 0 / 0</div>

  <!-- 3. 텍스트 미리보기 -->
  <div id="textPreview"></div>

  <script type="module">
    // PDF 텍스트 추출 (WebKit PDFDocument 우선)
    async function extractPDFText(file) {
      if ('PDFDocument' in window) {
        // iOS 18+ WebKit 네이티브 API
        const pdf = await PDFDocument.load(file);
        const text = await pdf.getText();
        return text;
      } else {
        // Fallback: pdf.js (CDN 로드 필요)
        const pdfjsLib = await import('https://cdn.jsdelivr.net/npm/pdfjs-dist@4.9.153/+esm');
        const pdf = await pdfjsLib.getDocument(file).promise;
        let fullText = '';
        for (let i = 1; i <= pdf.numPages; i++) {
          const page = await pdf.getPage(i);
          const tc = await page.getTextContent();
          fullText += tc.items.map(item => item.str).join(' ') + '\n';
        }
        return fullText;
      }
    }

    // 음성 읽기
    let utterances = [];
    let currentPage = 0;

    function speakPage(text) {
      speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = 'ko-KR';
      utterance.onend = () => {
        currentPage++;
        if (currentPage < utterances.length) {
          speakPage(utterances[currentPage]); // 다음 페이지
        }
      };
      speechSynthesis.speak(utterance);
    }

    // 파일 선택 핸들러
    document.getElementById('pdfInput').addEventListener('change', async (e) => {
      const file = e.target.files[0];
      const text = await extractPDFText(file);
      // 페이지별 분리 후 음성 읽기
      const pages = text.split(/\n\n+/);
      utterances = pages.map(p => new SpeechSynthesisUtterance(p));
      currentPage = 0;
    });
  </script>
</body>
</html>
```

---

## 9. 결론

**가능합니다.** 다음 기술로 구현 가능:

1. ✅ **PDF 텍스트 추출**: WebKit `PDFDocument` API (iOS 18+) + `pdf.js` fallback
2. ✅ **음성 읽기**: Web Speech API `SpeechSynthesis` (iOS 7+ 지원)
3. ✅ **파일 선택**: `<input type="file">` (iOS Safari 표준 방식)
4. ✅ **단일 HTML 파일**: CDN으로 pdf.js 로드, vanilla JS + CSS로 구현

**핵심 요구사항**:
- iOS 13+ 지원하려면 `pdf.js` fallback 필수
- iOS 18+ 사용자은 WebKit 네이티브 API로 더 가볍게 동작
- 반드시 user gesture (`button.click`) 이후에 음성 재생 시작
- 단일 HTML 파일로 배포 가능 (CDN 의존성만 포함)

---

## 10. 다음 단계

1. 단일 HTML 파일 프로토타입 개발
2. iOS 디바이스에서 테스트 (iOS 17, 18 각각)
3. 스캔된 PDF 처리 방안 검토 (OCR은 서버 사이드 권장)
4. UX 개선 (페이지네이션, 진행률, 속도 조절 등)

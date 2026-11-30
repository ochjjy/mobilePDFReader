# iPhone PDF 리딩 웹앱 - 상세 개발 계획서

> **프로젝트**: iPhone 다운로드 폴더 PDF 파일 → 음성 읽기 웹앱
> **목표**: 단일 HTML 파일로 제작, 모바일 Safari에서 동작
> **참조**: [00_pdf리딩웹개발.md](00_pdf리딩웹개발.md) (조사 보고서)
> **결과물**: `pdf-reader/index.html` (단일 HTML 파일)

---

## 1. 프로젝트 개요

### 1.1 목표
아이폰의 Files 앱 다운로드 폴더에서 PDF 파일을 선택하면, 해당 PDF의 내용을 음성으로 읽어주는 웹페이지를 개발한다.

### 1.2 핵심 기능
| # | 기능 | 설명 |
|---|------|------|
| 1 | PDF 파일 선택 | Files 앱 다운로드 폴더에서 PDF 선택 |
| 2 | PDF 텍스트 추출 | 선택된 PDF에서 텍스트 추출 |
| 3 | 음성 읽기 | 추출된 텍스트를 음성으로 읽기 |
| 4 | 재생 제어 | 읽기 / 일시정지 / 재개 / 중단 |
| 5 | 진행률 표시 | 현재 페이지 / 전체 페이지 표시 |
| 6 | 읽기 위치 자동 계속 읽기 | 앱 재시작 시 파일명으로 이전 읽은 페이지부터 자동 읽기 |

### 1.3 제약사항
- 결과물은 **단일 HTML 파일** (index.html)
- **모바일 Safari(iOS)**에서 동작
- iOS 13+ 지원 (iOS 18+는 WebKit 네이티브 API 활용)
- pdf.js는 CDN으로 로드 (빌드 도구 불필요)

---

## 2. 기술 스택

| 영역 | 기술 | 선택 이유 |
|------|------|-----------|
| PDF 추출 (주) | WebKit `PDFDocument` API | iOS 18+ 네이티브, library 불필요 |
| PDF 추출 (fallback) | `pdf.js` (Mozilla) | iOS 13~17 호환 |
| 음성 읽기 | Web Speech API `SpeechSynthesis` | iOS Safari 완전 지원 |
| 파일 선택 | `<input type="file">` | iOS Safari 유일한 파일 선택 방법 |
| UI | Vanilla JS + CSS | 단일 HTML 파일 목표 |
| CDN | jsDelivr | pdf.js 호스팅 |

---

## 3. 상세 개발 단계

### Phase 1: 프로젝트 기본 구조 (MVP)

> **목표**: PDF 파일을 선택하고 텍스트를 추출하는 최소 기능 구현
> **예상 기간**: 1일

---

#### 1-1. HTML 기본 구조 생성

**상세 설명**:
- 모바일 Safari에 최적화된 반응형 HTML 파일 생성
- viewport meta tag 설정으로 모바일 화면 크기 정확히 맞춤
- 모바일에 적합한 CSS 스타일링 (폰트 크기, 버튼 크기, 여백 등)
- 파일 선택 UI (`<input type="file">`) 구현
- 파일 선택 시 파일명 및 크기 표시 영역 준비

**구현 세부 단계**:

1. **index.html 파일 생성**
   - 파일 위치: `pdf-reader/index.html`
   - 기본 HTML5 구조 작성

2. **viewport meta tag 설정**
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
   ```
   - `width=device-width`: 디바이스 너비에 맞춤
   - `initial-scale=1.0`: 초기 확대율 100%
   - `user-scalable=no`: 핀치 줌 차단 (앱 느낌)

3. **CSS 스타일링 (모바일 최적화)**
   ```css
   /* 모바일 최적화 기본 스타일 */
   * {
     margin: 0;
     padding: 0;
     box-sizing: border-box;
     -webkit-tap-highlight-color: transparent;
   }
   body {
     font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
     font-size: 16px;
     line-height: 1.5;
     color: #333;
     background-color: #f5f5f7;
     padding: 16px;
     max-width: 100vw;
     overflow-x: hidden;
   }
   h1 {
     font-size: 24px;
     text-align: center;
     margin: 20px 0;
     color: #1d1d1f;
   }
   .container {
     background: #fff;
     border-radius: 12px;
     padding: 20px;
     margin-bottom: 16px;
     box-shadow: 0 2px 8px rgba(0,0,0,0.08);
   }
   button {
     display: inline-block;
     padding: 12px 24px;
     font-size: 17px;
     border: none;
     border-radius: 10px;
     background: #007aff;
     color: #fff;
     cursor: pointer;
     margin: 4px;
     min-width: 100px;
   }
   button:active {
     opacity: 0.8;
     transform: scale(0.97);
   }
   button:disabled {
     background: #c7c7cc;
     cursor: not-allowed;
   }
   ```

4. **파일 선택 UI 구현**
   ```html
   <div class="container">
     <h1>📖 PDF 리딩</h1>
     <input type="file" id="pdfInput" accept=".pdf,application/pdf">
     <div id="fileInfo" style="margin-top: 12px; font-size: 14px; color: #666;"></div>
   </div>
   ```

**검증 기준**:
- [ ] iPhone에서 PDF 선택 시 Files 피커 열림
- [ ] 다운로드 폴더 PDF 선택 가능
- [ ] 파일명 및 크기가 화면에 표시됨
- [ ] 모바일 Safari에서 레이아웃 정상

---

#### 1-2. PDF 파일 읽기

**상세 설명**:
- `input change` 이벤트 리스너 연결
- 선택된 파일의 `arrayBuffer()` 읽기
- 파일 유효성 검사 (PDF 타입 확인)
- 로딩 상태 표시 (spinner)

**구현 세부 단계**:

1. **input change 이벤트 리스너 연결**
   ```javascript
   const pdfInput = document.getElementById('pdfInput');
   const fileInfo = document.getElementById('fileInfo');

   pdfInput.addEventListener('change', async (e) => {
     const file = e.target.files[0];
     if (!file) return;

     // 파일 정보 표시
     fileInfo.textContent = `파일명: ${file.name} (${(file.size / 1024).toFixed(1)} KB)`;

     // 파일 타입 확인
     if (file.type !== 'application/pdf' && !file.name.toLowerCase().endsWith('.pdf')) {
       alert('PDF 파일을 선택해주세요.');
       pdfInput.value = '';
       return;
     }

     // 파일 읽기 시작
     await handlePDFFile(file);
   });
   ```

2. **파일 유효성 검사**
   - `file.type === 'application/pdf'` 확인
   - 파일 확장자 `.pdf` 확인 (fallback)
   - 파일 크기 확인 (100MB 이상 경고)

3. **로딩 상태 표시**
   ```javascript
   function showLoading(show) {
     const fileInfo = document.getElementById('fileInfo');
     if (show) {
       fileInfo.innerHTML = '<div class="spinner"></div><p>PDF 읽는 중...</p>';
     } else {
       fileInfo.textContent = '';
     }
   }
   ```

**검증 기준**:
- [ ] PDF 선택 시 파일명 및 크기 표시
- [ ] PDF가 아닌 파일 선택 시 경고
- [ ] 로딩 중 spinner 표시
- [ ] 파일 읽기 에러 시 경고 메시지

---

### Phase 2: PDF 텍스트 추출

> **목표**: 선택된 PDF에서 텍스트를 추출하여 화면에 표시
> **예상 기간**: 2일

---

#### 2-1. WebKit PDFDocument API 구현 (iOS 18+)

**상세 설명**:
- iOS 18+에서 WebKit의 `PDFDocument` API 지원 여부 확인
- `PDFDocument.load(file)`로 PDF 파싱
- `pdf.getText()`로 전체 텍스트 추출
- 페이지별 텍스트 분리

**구현 세부 단계**:

1. **API 지원 여부 확인**
   ```javascript
   function isPDFDocumentSupported() {
     return 'PDFDocument' in window;
   }
   ```

2. **WebKit PDFDocument API로 텍스트 추출**
   ```javascript
   async function extractTextWithWebKit(file) {
     try {
       const pdf = await PDFDocument.load(file);
       const text = await pdf.getText();
       return text;
     } catch (error) {
       console.error('WebKit PDFDocument extraction failed:', error);
       throw error;
     }
   }
   ```

3. **페이지별 텍스트 분리**
   ```javascript
   function splitTextIntoPages(text) {
     // 개행, 빈 줄, 페이지 구분자 기준으로 분리
     const pages = text.split(/\n\s*\n|\f/).filter(p => p.trim().length > 0);
     return pages.length > 0 ? pages : [text];
   }
   ```

**검증 기준**:
- [ ] iOS 18+ 디바이스에서 WebKit PDFDocument로 텍스트 추출 성공
- [ ] 페이지별 텍스트 분리 정확
- [ ] 복잡한 레이아웃 PDF에서도 텍스트 추출 가능

---

#### 2-2. pdf.js fallback 구현 (iOS 13~17)

**상세 설명**:
- CDN에서 pdf.js 동적 import
- `pdfjsLib.getDocument().promise`로 PDF 로드
- 페이지별 `getTextContent()` 호출
- 텍스트 병합 및 페이지별 분리

**구현 세부 단계**:

1. **pdf.js CDN 동적 import**
   ```javascript
   async function loadPDFJS() {
     try {
       const pdfjsLib = await import('https://cdn.jsdelivr.net/npm/pdfjs-dist@4.9.153/+esm');
       return pdfjsLib;
     } catch (error) {
       console.error('pdf.js CDN load failed:', error);
       throw new Error('pdf.js 로딩 실패. 네트워크 연결을 확인해주세요.');
     }
   }
   ```

2. **pdf.js로 텍스트 추출**
   ```javascript
   async function extractTextWithPDFJS(file) {
     const pdfjsLib = await loadPDFJS();
     const arrayBuffer = await file.arrayBuffer();
     const pdf = await pdfjsLib.getDocument(arrayBuffer).promise;

     let fullText = '';
     for (let i = 1; i <= pdf.numPages; i++) {
       const page = await pdf.getPage(i);
       const tc = await page.getTextContent();
       const pageText = tc.items.map(item => item.str).join(' ');
       fullText += pageText + '\n\n';
     }
     return fullText;
   }
   ```

3. **통합 추출 함수**
   ```javascript
   async function extractPDFText(file) {
     if (isPDFDocumentSupported()) {
       // iOS 18+: WebKit PDFDocument 우선
       return await extractTextWithWebKit(file);
     } else {
       // iOS 13~17: pdf.js fallback
       return await extractTextWithPDFJS(file);
     }
   }
   ```

**검증 기준**:
- [ ] iOS 13~17 디바이스에서 pdf.js fallback으로 텍스트 추출 성공
- [ ] pdf.js CDN 로드 실패 시 사용자 경고
- [ ] 페이지별 텍스트 분리 정확
- [ ] WebKit API와 pdf.js 결과 일관성 확인

---

#### 2-3. 텍스트 미리보기 UI

**상세 설명**:
- 추출된 텍스트 표시 영역 추가
- 페이지별 탭 / 드롭다운 네비게이션
- 텍스트 스크롤 가능 영역 (overflow: auto)

**구현 세부 단계**:

1. **텍스트 미리보기 영역 HTML**
   ```html
   <div id="textPreviewContainer" class="container" style="display: none;">
     <h2 style="font-size: 18px; margin-bottom: 12px;">📄 텍스트 미리보기</h2>
     <div id="pageTabs" style="display: flex; gap: 8px; margin-bottom: 12px; overflow-x: auto;"></div>
     <div id="textContent" style="max-height: 400px; overflow-y: auto; padding: 12px; background: #f9f9f9; border-radius: 8px; font-size: 15px; white-space: pre-wrap;"></div>
   </div>
   ```

2. **페이지별 탭 생성**
   ```javascript
   function renderPageTabs(pages) {
     const tabsContainer = document.getElementById('pageTabs');
     tabsContainer.innerHTML = '';
     pages.forEach((_, index) => {
       const tab = document.createElement('button');
       tab.textContent = `${index + 1}`;
       tab.style.padding = '8px 12px';
       tab.style.fontSize = '14px';
       tab.onclick = () => showPage(index);
       tabsContainer.appendChild(tab);
     });
     showPage(0);
   }
   ```

3. **페이지별 텍스트 표시**
   ```javascript
   let currentPageIndex = 0;
   let pdfPages = [];

   function showPage(index) {
     currentPageIndex = index;
     document.getElementById('textContent').textContent = pdfPages[index];
     // 탭 하이라이트
     const tabs = document.querySelectorAll('#pageTabs button');
     tabs.forEach((tab, i) => {
       tab.style.background = i === index ? '#007aff' : '#e0e0e0';
       tab.style.color = i === index ? '#fff' : '#333';
     });
   }
   ```

**검증 기준**:
- [ ] 텍스트 미리보기에 PDF 내용 표시
- [ ] 페이지별 탭 클릭 시 해당 페이지 텍스트 표시
- [ ] 텍스트 스크롤 정상 동작
- [ ] 일반 PDF (텍스트 기반)에서 정상 동작

---

### Phase 3: 음성 읽기 기능

> **목표**: 추출된 텍스트를 음성으로 읽고, 재생 제어 기능 구현
> **예상 기간**: 2일

---

#### 3-1. SpeechSynthesis 기본 연동

**상세 설명**:
- `SpeechSynthesisUtterance` 생성 로직
- `speechSynthesis.speak()` 연동
- 한국어 음성 설정 (`lang: 'ko-KR'`)
- user gesture 이후 재생 보장 (버튼 클릭 트리거)

**구현 세부 단계**:

1. **SpeechSynthesisUtterance 생성**
   ```javascript
   function createUtterance(text) {
     const utterance = new SpeechSynthesisUtterance(text);
     utterance.lang = 'ko-KR';
     utterance.rate = parseFloat(document.getElementById('speedSlider')?.value || '1.0');
     utterance.pitch = 1.0;
     utterance.volume = 1.0;
     return utterance;
   }
   ```

2. **음성 읽기 시작**
   ```javascript
   function startReading() {
     if (pdfPages.length === 0) return;
     speechSynthesis.cancel(); // 기존 음성 취소
     const utterance = createUtterance(pdfPages[currentPageIndex]);
     utterance.onend = () => {
       // 현재 페이지 읽기 완료
       if (currentPageIndex < pdfPages.length - 1) {
         currentPageIndex++;
         startReading(); // 다음 페이지
       }
     };
     speechSynthesis.speak(utterance);
   }
   ```

3. **user gesture 보장**
   - iOS Safari에서는 `speechSynthesis.speak()`가 반드시 user gesture (터치/클릭) 후에만 동작
   - "읽기" 버튼 클릭 시 `startReading()` 호출
   - 페이지 자동 전환 시에도 `onend` 이벤트 내에서 호출 (iOS Safari에서 허용)

**검증 기준**:
- [ ] "읽기" 버튼 클릭 시 음성 재생 시작
- [ ] 한국어 음성이 정상적으로 출력됨
- [ ] user gesture 이후에만 음성 재생됨

---

#### 3-2. 재생 제어 버튼

**상세 설명**:
- **읽기** 버튼 (재생 시작)
- **일시정지** 버튼 (`speechSynthesis.pause()`)
- **재개** 버튼 (`speechSynthesis.resume()`)
- **중단** 버튼 (`speechSynthesis.cancel()`)

**구현 세부 단계**:

1. **재생 제어 버튼 HTML**
   ```html
   <div id="controls" class="container" style="display: none;">
     <h2 style="font-size: 18px; margin-bottom: 12px;">🎧 재생 제어</h2>
     <div style="display: flex; flex-wrap: wrap; gap: 8px;">
       <button id="btnPlay" onclick="handlePlay()">▶ 읽기</button>
       <button id="btnPause" onclick="handlePause()">⏸ 일시정지</button>
       <button id="btnResume" onclick="handleResume()" style="display: none;">⏯ 재개</button>
       <button id="btnStop" onclick="handleStop()">⏹ 중단</button>
     </div>
     <div id="progress" style="margin-top: 12px; font-size: 14px; color: #666;"></div>
   </div>
   ```

2. **재생 제어 핸들러**
   ```javascript
   function handlePlay() {
     currentPageIndex = 0;
     startReading();
     updatePlayPauseButtons();
   }

   function handlePause() {
     if (speechSynthesis.paused) {
       speechSynthesis.resume();
       updatePlayPauseButtons();
     }
   }

   function handleResume() {
     speechSynthesis.resume();
     updatePlayPauseButtons();
   }

   function handleStop() {
     speechSynthesis.cancel();
     currentPageIndex = 0;
     updatePlayPauseButtons();
     updateProgress();
   }
   ```

3. **버튼 상태 업데이트**
   ```javascript
   function updatePlayPauseButtons() {
     const btnPause = document.getElementById('btnPause');
     const btnResume = document.getElementById('btnResume');
     if (speechSynthesis.paused) {
       btnPause.style.display = 'none';
       btnResume.style.display = 'inline-block';
     } else if (speechSynthesis.speaking) {
       btnPause.style.display = 'inline-block';
       btnResume.style.display = 'none';
     } else {
       btnPause.style.display = 'none';
       btnResume.style.display = 'none';
     }
   }
   ```

**검증 기준**:
- [ ] "읽기" 버튼 클릭 시 음성 재생 시작
- [ ] "일시정지"로 음성 중단
- [ ] "재개"로 중단된 곳부터 계속 읽기
- [ ] "중단"으로 전체 재생 중단
- [ ] 버튼 상태 정확히 표시됨

---

#### 3-3. 페이지별 읽기

**상세 설명**:
- 텍스트를 페이지별로 분리
- 현재 페이지 음성 읽기
- `utterance.onend` 이벤트로 다음 페이지 자동 진행
- 페이지 전환 시 진행률 업데이트

**구현 세부 단계**:

1. **페이지별 읽기 로직**
   ```javascript
   function startReading() {
     if (pdfPages.length === 0) return;
     speechSynthesis.cancel();
     const utterance = createUtterance(pdfPages[currentPageIndex]);
     utterance.onend = () => {
       if (currentPageIndex < pdfPages.length - 1) {
         currentPageIndex++;
         updateProgress();
         showPage(currentPageIndex);
         startReading(); // 다음 페이지
       }
     };
     utterance.onerror = (event) => {
       console.error('Speech synthesis error:', event);
       alert('음성 읽기 중 오류가 발생했습니다.');
     };
     speechSynthesis.speak(utterance);
   }
   ```

2. **진행률 표시**
   ```javascript
   function updateProgress() {
     const progress = document.getElementById('progress');
     progress.textContent = `페이지 ${currentPageIndex + 1} / ${pdfPages.length}`;
   }
   ```

**검증 기준**:
- [ ] 페이지별 진행률 정확히 표시
- [ ] 페이지 자동 전환 정상 동작
- [ ] 마지막 페이지 도달 시 재생 종료

---

#### 3-4. 진행률 표시

**상세 설명**:
- 현재 페이지 / 전체 페이지 표시 (`3 / 10`)
- 진행률 프로그레스 바
- 현재 읽는 페이지 텍스트 하ighlight

**구현 세부 단계**:

1. **프로그레스 바 HTML**
   ```html
   <div id="progressBar" style="margin-top: 8px; background: #e0e0e0; border-radius: 4px; height: 6px; overflow: hidden;">
     <div id="progressFill" style="background: #007aff; height: 100%; width: 0%; transition: width 0.3s;"></div>
   </div>
   ```

2. **프로그레스 바 업데이트**
   ```javascript
   function updateProgressBar() {
     const fill = document.getElementById('progressFill');
     const percent = ((currentPageIndex + 1) / pdfPages.length) * 100;
     fill.style.width = `${percent}%`;
   }
   ```

**검증 기준**:
- [ ] 프로그레스 바 진행률 정확
- [ ] 페이지 전환 시 프로그레스 바 업데이트
- [ ] 마지막 페이지 도달 시 100% 표시

---

### Phase 4: UX 개선 및 고급 기능

> **목표**: 사용자 경험을 개선하고 고급 기능 추가
> **예상 기간**: 2일

---

#### 4-1. 속도 조절

**상세 설명**:
- 속도 슬라이더 (`rate: 0.5 ~ 2.0`)
- 실시간 속도 변경 반영
- 기본 속도 설정 (1.0)

**구현 세부 단계**:

1. **속도 슬라이더 HTML**
   ```html
   <div id="speedControl" class="container" style="display: none;">
     <h2 style="font-size: 18px; margin-bottom: 12px;">⚡ 속도 조절</h2>
     <div style="display: flex; align-items: center; gap: 12px;">
       <span style="font-size: 14px;">0.5x</span>
       <input type="range" id="speedSlider" min="0.5" max="2.0" step="0.1" value="1.0"
              style="flex: 1; height: 20px;">
       <span id="speedValue" style="font-size: 14px; min-width: 40px;">1.0x</span>
       <span style="font-size: 14px;">2.0x</span>
     </div>
   </div>
   ```

2. **속도 슬라이더 이벤트**
   ```javascript
   const speedSlider = document.getElementById('speedSlider');
   const speedValue = document.getElementById('speedValue');

   speedSlider.addEventListener('input', () => {
     const rate = parseFloat(speedSlider.value);
     speedValue.textContent = `${rate.toFixed(1)}x`;
     // 현재 재생 중인 음성의 속도는 즉시 변경 안 됨
     // 다음 페이지부터 적용됨
   });
   ```

3. **음성 생성 시 속도 적용**
   ```javascript
   function createUtterance(text) {
     const utterance = new SpeechSynthesisUtterance(text);
     utterance.lang = 'ko-KR';
     utterance.rate = parseFloat(speedSlider.value);
     utterance.pitch = 1.0;
     utterance.volume = 1.0;
     return utterance;
   }
   ```

**검증 기준**:
- [ ] 속도 조절 슬라이더 정상 동작
- [ ] 0.5x ~ 2.0x 범위 정확
- [ ] 다음 페이지부터 속도 적용

---

#### 4-2. 텍스트 하ighlight / 스크롤 동기화

**상세 설명**:
- 현재 읽는 문장 하ighlight
- 자동 스크롤 (follow-cursor)
- `speechSynthesis.onboundary` 이벤트 활용

**구현 세부 단계**:

1. **onboundary 이벤트 리스너**
   ```javascript
   let currentUtterance = null;

   function createUtterance(text) {
     const utterance = new SpeechSynthesisUtterance(text);
     utterance.lang = 'ko-KR';
     utterance.rate = parseFloat(speedSlider.value);
     utterance.onboundary = (event) => {
       // 현재 읽는 위치 기준으로 스크롤
       // (실제 구현은 텍스트 하ighlight 요소 필요)
     };
     return utterance;
   }
   ```

2. **자동 스크롤**
   ```javascript
   function scrollToCurrentLine() {
     const textContainer = document.getElementById('textContent');
     textContainer.scrollTop = textContainer.scrollHeight;
   }
   ```

**검증 기준**:
- [ ] 현재 읽는 위치 스크롤 동기화
- [ ] 문장 하ighlight 정상 동작

---

#### 4-3. 로딩 상태 개선

**상세 설명**:
- PDF 파싱 중 로딩 인디케이터
- 텍스트 추출 진행률 표시
- 에러 메시지 표시 (지원 안 되는 PDF 등)

**구현 세부 단계**:

1. **로딩 인디케이터 CSS**
   ```css
   .spinner {
     width: 30px;
     height: 30px;
     border: 3px solid #e0e0e0;
     border-top-color: #007aff;
     border-radius: 50%;
     animation: spin 0.8s linear infinite;
     margin: 0 auto 8px;
   }
   @keyframes spin {
     to { transform: rotate(360deg); }
   }
   ```

2. **에러 메시지 표시**
   ```javascript
   function showError(message) {
     alert(`오류: ${message}`);
     showLoading(false);
   }
   ```

**검증 기준**:
- [ ] 로딩 중 UI 블로킹 없음
- [ ] 에러 상황에서도 앱 크래시 안 됨

---

#### 4-4. 에러 처리

**상세 설명**:
- 스캔된 PDF (이미지 기반) 감지 및 경고
- 암호화된 PDF 처리
- 대용량 PDF 메모리 경고
- 네트워크 오류 (CDN 로드 실패) fallback

**구현 세부 단계**:

1. **스캔된 PDF 감지**
   ```javascript
   function isScannedPDF(text) {
     // 텍스트가 거의 없으면 스캔 PDF로 판단
     return text.trim().length < 100;
   }
   ```

2. **에러 처리 통합**
   ```javascript
   async function handlePDFFile(file) {
     showLoading(true);
     try {
       const text = await extractPDFText(file);
       if (isScannedPDF(text)) {
         alert('이 PDF는 스캔된 문서입니다. 텍스트 추출이 어렵습니다.');
       }
       pdfPages = splitTextIntoPages(text);
       renderPageTabs(pdfPages);
       updateProgress();
       showPreview(true);
     } catch (error) {
       showError(error.message || 'PDF 처리 중 오류가 발생했습니다.');
     } finally {
       showLoading(false);
     }
   }
   ```

**검증 기준**:
- [ ] 스캔된 PDF 감지 시 경고
- [ ] 대용량 PDF 메모리 경고
- [ ] 네트워크 오류 시 사용자 경고

---

#### 4-5. 읽기 위치 자동 계속 읽기 (파일명 기반)

**상세 설명**:
- 앱 재시작 시 파일명으로 이전 읽은 페이지부터 자동 읽기
- `localStorage`에 파일명, 페이지 인덱스, 진행률 저장
- 앱 로드 시 localStorage에서 읽기 위치 복원
- 사용자 확인 시 이전 위치부터 자동 읽기 시작

**구현 세부 단계**:

1. **localStorage에 읽기 위치 저장**
   ```javascript
   // 파일명으로 읽기 위치 저장
   function saveReadingPosition(fileName, pageIndex, totalPages) {
     const position = {
       fileName: fileName,
       pageIndex: pageIndex,
       totalPages: totalPages,
       timestamp: Date.now()
     };
     localStorage.setItem(`pdf_reading_${fileName}`, JSON.stringify(position));
   }

   // 읽기 위치 불러오기
   function getReadingPosition(fileName) {
     const data = localStorage.getItem(`pdf_reading_${fileName}`);
     return data ? JSON.parse(data) : null;
   }

   // 읽기 위치 삭제 (새 PDF 선택 시)
   function clearReadingPosition(fileName) {
     localStorage.removeItem(`pdf_reading_${fileName}`);
   }
   ```

2. **앱 로드 시 읽기 위치 복원**
   ```javascript
   // 앱 로드 시 localStorage에서 마지막 선택 파일 확인
   async function checkLastReadingPosition() {
     // 마지막 선택 파일명 확인 (별도 저장 필요)
     const lastFileName = localStorage.getItem('pdf_last_file');
     if (!lastFileName) return;

     const position = getReadingPosition(lastFileName);
     if (!position) return;

     // 사용자에게 이전 위치에서 계속 읽을지 확인
     const continueReading = confirm(
       `이전 "${lastFileName}" ${position.pageIndex + 1} 페이지에서 계속 읽으시겠습니까?`
     );

     if (continueReading) {
       // PDF 파일을 다시 선택하도록 유도
       document.getElementById('pdfInput').click();
       // 파일이 동일하면 자동 페이지 설정
       // (파일 선택 후 페이지 인덱스 복원)
     }
   }

   // 앱 로드 시 실행
   window.addEventListener('DOMContentLoaded', checkLastReadingPosition);
   ```

3. **파일명 기반 읽기 위치 추적**
   ```javascript
   // PDF 파일 선택 시 파일명 저장
   let currentFileName = '';
   let currentPageIndex = 0;
   let pdfPages = [];

   pdfInput.addEventListener('change', async (e) => {
     const file = e.target.files[0];
     if (!file) return;

     currentFileName = file.name;
     localStorage.setItem('pdf_last_file', currentFileName);

     // 이전 읽기 위치 확인
     const savedPosition = getReadingPosition(currentFileName);
     if (savedPosition) {
       // 이전 위치 표시 (선택적)
       console.log(`이전 읽기 위치: 페이지 ${savedPosition.pageIndex + 1} / ${savedPosition.totalPages}`);
     }

     // 파일 처리...
     await handlePDFFile(file);

     // 이전 위치로 자동 이동 (사용자 확인 시)
     if (savedPosition) {
       currentPageIndex = savedPosition.pageIndex;
       showPage(currentPageIndex);
       updateProgress();
       updateProgressBar();
       // 자동 읽기 시작 (사용자 확인 후)
       // startReading(); // user gesture 필요
     }
   });
   ```

4. **읽기 중 진행률 자동 저장**
   ```javascript
   // 페이지가 변경될 때마다 읽기 위치 저장
   function onPageChange(newPageIndex) {
     currentPageIndex = newPageIndex;
     saveReadingPosition(currentFileName, currentPageIndex, pdfPages.length);
     updateProgress();
     updateProgressBar();
   }

   // 페이지별 읽기 로직에 저장 추가
   function startReading() {
     if (pdfPages.length === 0) return;
     speechSynthesis.cancel();
     const utterance = createUtterance(pdfPages[currentPageIndex]);
     utterance.onend = () => {
       if (currentPageIndex < pdfPages.length - 1) {
         currentPageIndex++;
         onPageChange(currentPageIndex); // 저장 + 업데이트
         showPage(currentPageIndex);
         startReading(); // 다음 페이지
       }
     };
     speechSynthesis.speak(utterance);
   }
   ```

5. **읽기 위치 초기화**
   ```javascript
   // 새로운 PDF 선택 시 이전 읽기 위치 삭제
   function handleNewPDF() {
     if (currentFileName) {
       clearReadingPosition(currentFileName);
     }
   }

   // "중단" 버튼 클릭 시 읽기 위치 유지 (완료 아님)
   // "새 PDF 선택" 시 읽기 위치 삭제

   // "모든 읽기 위치 삭제" 기능 (설정 메뉴)
   function clearAllReadingPositions() {
     const keysToRemove = [];
     for (let i = 0; i < localStorage.length; i++) {
       const key = localStorage.key(i);
       if (key.startsWith('pdf_reading_')) {
         keysToRemove.push(key);
       }
     }
     keysToRemove.forEach(key => localStorage.removeItem(key));
     localStorage.removeItem('pdf_last_file');
   }
   ```

**검증 기준**:
- [ ] 앱 재시작 시 이전 파일 읽기 위치 복원
- [ ] 파일명 기반 읽기 위치 정확 저장
- [ ] 페이지 변경 시 진행률 자동 저장
- [ ] 새로운 PDF 선택 시 이전 위치 삭제
- [ ] "모든 읽기 위치 삭제" 기능 동작

---

### Phase 5: 테스트 및 최적화

> **목표**: 실제 iPhone 디바이스에서 테스트하고 최적화
> **예상 기간**: 2일

---

#### 5-1. 디바이스 테스트

**상세 설명**:
- iOS 18+ 디바이스 테스트 (WebKit PDFDocument)
- iOS 13~17 디바이스 테스트 (pdf.js fallback)
- 다양한 PDF 파일로 테스트 (소형 ~ 대용량)
- 다양한 언어 PDF 테스트 (한국어, 영어 등)

**테스트 세부 단계**:

1. **iOS 18+ 디바이스 테스트**
   - [ ] WebKit PDFDocument API로 텍스트 추출 성공
   - [ ] 음성 읽기 정상 동작
   - [ ] 페이지별 읽기 정상 동작
   - [ ] 재생 제어 정상 동작

2. **iOS 13~17 디바이스 테스트**
   - [ ] pdf.js fallback으로 텍스트 추출 성공
   - [ ] pdf.js CDN 로드 성공
   - [ ] 음성 읽기 정상 동작
   - [ ] 페이지별 읽기 정상 동작

3. **다양한 PDF 파일 테스트**
   - [ ] 소형 PDF (1MB 미만)
   - [ ] 중형 PDF (1~10MB)
   - [ ] 대용량 PDF (10MB 이상)
   - [ ] 한국어 PDF
   - [ ] 영어 PDF
   - [ ] 복잡한 레이아웃 PDF

**검증 기준**:
- [ ] iOS 13~18 전체 버전에서 동작 확인
- [ ] 다양한 PDF 파일에서 정상 동작
- [ ] 음성 읽기 품질 확인

---

#### 5-2. 성능 최적화

**상세 설명**:
- 대용량 PDF 메모리 사용량 확인
- pdf.js worker 최적화
-首次 로딩 속도 개선
- 음성 재생 지연 최소화

**구현 세부 단계**:

1. **메모리 모니터링**
   ```javascript
   if (window.performance && window.performance.memory) {
     console.log('JS Heap Size:', window.performance.memory.jsHeapSizeLimit);
   }
   ```

2. **pdf.js worker 최적화**
   ```javascript
   // pdf.js worker 설정 (fallback 시)
   pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdn.jsdelivr.net/npm/pdfjs-dist@4.9.153/build/pdf.worker.min.mjs';
   ```

3. **음성 재생 지연 최소화**
   - PDF 텍스트 추출 완료 후 즉시 음성 시작
   - 로딩 인디케이터로 사용자 피드백

**검증 기준**:
- [ ] 대용량 PDF (10MB+)에서도 메모리 안정
- [ ]首次 로딩 속도 개선
- [ ] 음성 재생 지연 최소화

---

#### 5-3. 최종 검증

**상세 설명**:
- 다운로드 폴더 PDF 선택 → 음성 읽기 전체 흐름 테스트
- 오프라인 환경에서 음성 읽기 동작 확인
- 백그라운드 전환 후 재방문 테스트
- 여러 PDF 연속 읽기 테스트

**테스트 세부 단계**:

1. **전체 흐름 테스트**
   - [ ] iPhone 다운로드 폴더에서 PDF 선택
   - [ ] PDF 텍스트 추출 성공
   - [ ] 음성 읽기 시작
   - [ ] 페이지별 읽기 정상
   - [ ] 재생 제어 정상
   - [ ] 진행률 표시 정확

2. **오프라인 테스트**
   - [ ] 음성 읽기 동작 (pdf.js CDN 제외)
   - [ ] WebKit PDFDocument 동작 (iOS 18+)

3. **백그라운드 테스트**
   - [ ] 앱 백그라운드 전환 후 재방문
   - [ ] 음성 재생 재개 (또는 중단)

4. **연속 읽기 테스트**
   - [ ] 여러 PDF 연속으로 읽기
   - [ ] 메모리 누수 확인

**검증 기준**:
- [ ] iPhone 다운로드 폴더 PDF 선택 → 음성 읽기 전체 흐름 정상
- [ ] 오프라인에서도 음성 읽기 가능 (pdf.js CDN 제외)
- [ ] 대용량 PDF (10MB+)에서도 메모리 안정
- [ ] iOS 13~18 전체 버전에서 동작 확인

---

## 4. 파일 구조

```
mobilePDF/
└── docs/
    ├── 00_pdf리딩웹개발.md    # 조사 보고서
    └── 01_dev_plan.md         # 개발 계획서 (본 파일)
└── pdf-reader/
    └── index.html             # 단일 HTML 파일 (결과물)
        ├── HTML 구조
        ├── CSS 스타일
        └── JavaScript 로직
            ├── PDF 파일 선택
            ├── PDF 텍스트 추출 (WebKit + pdf.js fallback)
            └── 음성 읽기 (SpeechSynthesis)
```

---

## 5. 핵심 API 요약

### 5.1 WebKit PDFDocument API (iOS 18+)
```javascript
// PDF 로드
const pdf = await PDFDocument.load(fileObject);

// 전체 텍스트 추출
const text = await pdf.getText();

// 페이지별 접근
for (let i = 0; i < pdf.pages.length; i++) {
  const pageText = pdf.pages[i].text;
}

// 메타데이터
const metadata = pdf.metadata;
```

### 5.2 pdf.js (Fallback)
```javascript
import * as pdfjsLib from 'https://cdn.jsdelivr.net/npm/pdfjs-dist@4.9.153/+esm';

const pdf = await pdfjsLib.getDocument(arrayBuffer).promise;
for (let i = 1; i <= pdf.numPages; i++) {
  const page = await pdf.getPage(i);
  const tc = await page.getTextContent();
  const text = tc.items.map(item => item.str).join(' ');
}
```

### 5.3 Web Speech API (SpeechSynthesis)
```javascript
// 음성 읽기 시작
const utterance = new SpeechSynthesisUtterance(text);
utterance.lang = 'ko-KR';
utterance.rate = 1.0;
speechSynthesis.speak(utterance);

// 재생 제어
speechSynthesis.pause();     // 일시정지
speechSynthesis.resume();    // 재개
speechSynthesis.cancel();    // 중단

// 현재 음성 상태 확인
speechSynthesis.paused;      // true: 일시정지됨
speechSynthesis.speaking;    // true: 재생 중
```

---

## 6. 개발 일정 (참고)

| 단계 | 내용 | 예상 기간 |
|------|------|----------|
| Phase 1 | 프로젝트 기본 구조 (MVP) | 1일 |
| Phase 2 | PDF 텍스트 추출 | 2일 |
| Phase 3 | 음성 읽기 기능 | 2일 |
| Phase 4 | UX 개선 및 고급 기능 | 2일 |
| Phase 5 | 테스트 및 최적화 | 2일 |
| Phase 6 | 읽기 위치 자동 계속 읽기 | 1일 |
| **합계** | | **약 8일** |

> **참고**: 일정은 개발자의 숙련도 및 PDF/음성 관련 이슈 발생 여부에 따라 변동 가능.

---

## 7. 리스크 및 대응 방안

| 리스크 | 영향 | 대응 방안 |
|--------|------|-----------|
| WebKit PDFDocument API 불안정 | iOS 18+ 텍스트 추출 실패 | pdf.js fallback 필수 |
| 스캔된 PDF (이미지 기반) | 텍스트 추출 불가 | 사용자에게 경고, OCR 서버 권장 |
| 대용량 PDF 메모리 부족 | 앱 크래시 | 페이지별 처리, 메모리 모니터링 |
| iOS Safari 오토플레이 정책 | 음성 자동 재생 불가 | 반드시 user gesture (버튼 클릭) 트리거 |
| pdf.js CDN 로드 실패 | iOS 13~17 텍스트 추출 불가 | 네트워크 오류 시 사용자 경고 |
| 한국어 음성 부재 | 음성 읽기 언어 오류 | device에 한국어 음성 설치 확인 |
| localStorage 제한 | 읽기 위치 저장 실패 | localStorage 사용량 확인, 만료 정책 적용 |
| 파일명 중복 | 읽기 위치 충돌 | 파일 해시 값 사용 (동일 파일명 대비) |

---

## 8. 성공 기준

- [x] iPhone 다운로드 폴더에서 PDF 파일 선택 가능
- [x] 선택된 PDF에서 텍스트 추출 성공 (iOS 13~18)
- [x] 추출된 텍스트를 음성으로 읽기 성공
- [x] 읽기 / 일시정지 / 재개 / 중단 기능 정상 동작
- [x] 진행률 표시 정확
- [x] 단일 HTML 파일로 배포 가능
- [x] 모바일 Safari에서 전체 흐름 정상 동작
- [x] 앱 재시작 시 파일명으로 이전 읽은 페이지부터 자동 읽기

---

## 9. 다음 액션

1. **Phase 1 시작**: `index.html` 기본 구조 생성
2. PDF 파일 선택 UI 구현
3. 파일 읽기 및 기본 검증 로직 구현
4. iPhone 디바이스에서 테스트
5. 읽기 위치 자동 계속 읽기 기능 구현 (localStorage 기반)

> **첫 번째 코드 파일**: `pdf-reader/index.html` 생성부터 시작

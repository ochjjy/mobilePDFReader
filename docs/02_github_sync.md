# GitHub 저장소 동기화 (앱 공용)

> 여러 기기(iPhone · Mac 등)에서 같은 데이터를 쓰기 위한 방법. 서버 없이 **비공개 GitHub 저장소 하나**를 데이터 저장소로 쓰고, **앱마다 폴더**를 나눈다.
> 첫 적용: [pdf-reader/index.html](../pdf-reader/index.html) (읽기 위치 동기화, 2026-12-05)

---

## 1. 구조

```
app-data  (비공개 저장소)
├── README.md
├── pdf-reader/
│   └── positions.json     ← PDF 리딩 앱의 읽기 위치
└── <다른 앱 ID>/
    └── <파일>.json
```

- 앱은 GitHub Contents API(`api.github.com`)를 브라우저에서 직접 호출한다 (GitHub API는 CORS 허용, 서버 불필요)
- 앱은 **자기 폴더만** 읽고 쓴다 (코드 규칙. GitHub 권한은 저장소 단위까지만 나눌 수 있음)
- 저장할 때마다 커밋이 1개 생긴다. 커밋 메시지는 `<앱 ID>: <내용> (<기기>)` 형식
- 비용: 무료 (비공개 저장소 무료, API 한도 시간당 5,000회)

## 2. 처음 설정 (한 번)

1. 비공개 저장소 `app-data` 만들기 — **Add a README file 체크** (빈 저장소 방지)
2. Fine-grained 토큰 발급: https://github.com/settings/personal-access-tokens/new
   - Repository access: **Only select repositories → `app-data`**
   - Repository permissions: **Contents: Read and write** (Metadata 읽기는 자동 포함)
   - 토큰은 암호 앱 등에 보관. 저장소·대화·코드에 넣지 않는다 (로컬에 둘 때는 `.gitignore`된 `security/` 폴더)
3. 각 기기에서 앱의 "기기 간 동기화"에 저장소(`ochjjy/app-data`)와 토큰 입력 → [연결]

**토큰 공유**: GitHub Pages의 앱들은 모두 `https://ochjjy.github.io`(같은 출처)라 localStorage를 함께 쓴다. 한 앱에서 연결하면 같은 기기의 다른 앱도 바로 쓸 수 있다. 다른 주소에 올린 앱은 따로 입력해야 한다.

## 3. 모듈 — `GHSync`

`pdf-reader/index.html`의 "GitHub 동기화 모듈" 블록을 그대로 복사해 쓴다 (의존성 없음).

| 함수 | 설명 |
|------|------|
| `GHSync.getConfig()` / `setConfig({repo, token})` / `setConfig(null)` | 설정 읽기·저장·삭제 (localStorage `ghsync_config`) |
| `GHSync.enabled()` | 설정되어 있는지 |
| `GHSync.checkRepo()` | 저장소 접근 확인 (연결할 때) |
| `GHSync.readJSON(path)` | `{ data, sha }`. 파일이 없으면 `data = null` |
| `GHSync.writeJSON(path, data, sha, message)` | 파일 쓰기 (새 파일이면 `sha` 없이) |
| `GHSync.update(path, mutate, message)` | **읽기 → `mutate(현재 데이터)` → 쓰기**. `mutate`가 `null`을 돌려주면 쓰지 않음(커밋 안 만듦). 그 사이 다른 기기가 먼저 썼으면(409/422) 다시 읽어서 최대 3번 시도 |

오류는 `Error`(`message`는 한국어 안내, `status`는 HTTP 코드)로 던진다.

| 상황 | 안내 |
|------|------|
| 401 | 토큰이 올바르지 않거나 만료 |
| 403 | 토큰 권한 부족 (또는 요청 한도 초과) |
| 404 | 저장소 없음 / 토큰에 저장소 접근 권한 없음 |
| 네트워크 실패 | 네트워크에 연결할 수 없음 |

구현 시 주의:
- GitHub API 응답은 60초 캐시될 수 있다 → `fetch(..., { cache: 'no-store' })`
- 파일 내용은 base64. 한글이 있으므로 `TextEncoder`/`TextDecoder`로 UTF-8 변환 (`btoa` 단독 사용 불가)
- 경로는 `/`로 나눠 조각마다 `encodeURIComponent`

## 4. 데이터 합치기 규칙 (권장 패턴)

여러 기기가 같은 파일을 고치므로 **항목마다 시각(`time`)을 두고, 더 최근 것을 따른다**.

```js
await GHSync.update('my-app/data.json', (remote) => {
  const merged = merge(remote && remote.items, localItems());  // 항목별 최신 time 선택
  applyLocal(merged);                                           // 이 기기에도 반영
  if (remote && JSON.stringify(remote.items) === JSON.stringify(merged)) return null; // 변경 없음
  return { version: 1, app: 'my-app', items: merged };
}, 'my-app: 동기화 (' + device + ')');
```

- **삭제도 기록**한다: `{ deleted: true, time }` (tombstone). 지우기만 하면 다른 기기의 옛 항목이 다시 올라와 되살아난다. 삭제 기록은 일정 기간(PDF 앱: 90일) 뒤 정리
- **키·필드 순서를 고정**해서 저장한다 → 내용 비교(`JSON.stringify`)로 불필요한 커밋을 막음
- 저장 시점은 의미 있는 순간(일시정지, 화면 이동, 앱 나갈 때)과 일정 간격(PDF 앱: 읽는 중 60초)으로 제한 → 커밋 수 절약
- 동기화는 한 번에 하나만 실행하고, 진행 중 요청은 끝난 뒤 한 번 더 실행
- 실패해도 기기 안 저장(localStorage)은 계속 → 다음 동기화 때 반영

## 5. 다른 앱에 적용하는 순서

1. `GHSync` 블록 복사
2. 앱 ID(폴더 이름) 정하기 — 예: `todo`, `flashcards`. 저장소에 폴더를 미리 만들 필요 없음 (첫 저장 때 생김)
3. localStorage 키에 앱 접두어 사용 (같은 출처를 공유하므로 충돌 주의). 공용 키는 `ghsync_config` 하나
4. 데이터 형식에 `version`, `app` 필드를 두고, 항목마다 `time`
5. 연결 UI: 저장소·토큰 입력, 연결·지금 동기화·연결 해제, 상태 표시 (PDF 앱의 `connectSync()`, `renderSync()` 참고)
6. 데스크톱 테스트: Playwright `context.route('https://api.github.com/**', ...)`로 가짜 GitHub를 두고 두 컨텍스트(기기 2대)로 확인

## 6. 보안

| 항목 | 내용 |
|------|------|
| 저장소 | 비공개 → 본인만 볼 수 있음 |
| 토큰 범위 | `app-data` 저장소 하나, Contents 읽기·쓰기만. 유출돼도 다른 저장소·계정 설정은 안전 |
| 토큰 보관 | 각 기기 브라우저 localStorage. **`ochjjy.github.io`의 모든 페이지가 읽을 수 있음** → 이 주소의 페이지에 외부 광고·분석 스크립트를 넣지 않는다 |
| 외부 스크립트 | PDF 앱은 버전 고정한 pdf.js(jsDelivr)만 로드 |
| 해지 | GitHub에서 토큰 삭제 → 즉시 무효. 앱의 [연결 해제]는 이 기기에서 토큰만 지움 |
| 만료 | 토큰 만료 시 "토큰이 올바르지 않거나 만료" 표시 → 새 토큰 발급 후 [연결 해제] → 다시 연결 |

## 7. 한계

- 실시간 아님: 앱을 열 때·파일을 열 때·앱으로 돌아올 때·[지금 동기화] 때 갱신
- 기기 시계 기준으로 최신을 판단 (iPhone·Mac은 자동 시간 설정이라 문제 없음)
- 폴더 단위 권한 없음 (같은 토큰을 쓰는 앱은 서로의 폴더에 접근 가능)
- 파일 하나가 커지면 저장할 때마다 전체를 다시 올림 → 큰 데이터는 파일을 나눌 것

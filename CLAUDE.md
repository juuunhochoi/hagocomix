# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 개요

2026 하고싶은 만화전(하만전) 부스 안내도. 빌드 도구·패키지·테스트 없이 정적 파일(`index.html`, `styles.css`, `map.js`, `data.js`, `app.js`)만으로 동작하는 웹 페이지. 코드 주석과 UI 문구는 모두 한국어.

## 실행 / 확인

- 로컬 확인: `python3 -m http.server` 후 브라우저에서 `http://localhost:8000` (또는 `index.html`을 직접 열기)
- 문법 검사: `node --check app.js` (테스트·린트 설정은 없음)
- 원격: `origin` = GitHub `juuunhochoi/hagocomix`

## 구조

`index.html`이 `map.js` → `data.js` → `app.js` 순서로 일반 `<script>`를 불러옴(모듈 아님). 앞의 두 파일이 전역 상수를 만들고 `app.js`가 그것을 씀.

- **`map.js`**: `MAP`(지도 크기·여백), `BOOTH_AISLE`(부스별 통로 방향 → 선택 화살표 위치), `MAP_LAYER`(배경 벡터 SVG 문자열). 같은 그림이 `assets/map.svg`에도 독립 파일로 있으니 배경을 바꾸면 둘 다 맞출 것. 색은 `styles.css`의 `--map-ink` / `--map-zone` / `--map-bg` 변수.
- **`data.js`**: `BOOTHS` 배열. 부스마다 `no, name, authors, avatar, url, works[{title, price?, cover, author?}], x, y, w, h`. 좌표는 지도(1680×1020) 기준. `no: 0`은 '위탁판매 팝업' 구역(작품마다 `author`가 따로 있음, 번호 검색 대상에서 제외).
- **`crawl/`**: 원본 사이트(hagocomix.imweb.me)에서 수집한 원자료 JSON. `.gitignore`에 있어 커밋되지 않음. `data.js`는 이 자료를 정리한 결과물이며 앱은 `crawl/`을 읽지 않음.
- **`assets/`**: `booths/NN.webp`(부스 아바타), `covers/NN-i.webp`·`c-i.webp`(작품 표지, 위탁은 `c-`).
- **`app.js`**: 하나의 IIFE. `/* ==== */` 주석으로 구역이 나뉨: 즐겨찾기 → 유틸 → 지도 그리기 → 지도 이동/확대 → 부스 선택+하단 시트 → 즐겨찾기 사이드바 → 사진으로 내려받기(PNG) → 앱 안 브라우저 안내 → 검색 → 부스·작가 목록 사이드바 → 시작.

## 편집 페이지 (`admin/`)

- `admin/index.html`은 `index.html`을 복사해 만든 페이지라 **app.js가 찾는 id가 모두 있어야 함**. `index.html` 구조를 바꾸면 여기도 맞출 것.
- `admin.js`가 IndexedDB(`bookfair-admin`)의 편집본으로 `BOOTHS`를 고친 뒤 `../app.js`를 동적으로 불러옴. 이미지 경로는 편집본에서 저장소 기준(`assets/...`) 또는 새 사진 `img:아이디`(Blob은 IndexedDB), 화면용 `BOOTHS`에는 `../` / `blob:` 주소로 바꿔 넣음.
- app.js 연결 고리: `window.BOOTH_SELECT_HOOK`(있으면 하단 시트 대신 호출), `window.BOOTH_DESELECT_HOOK`, `window.MAP_LEFT_INSET`(지도 가운데 맞춤에서 왼쪽 패널 폭 제외), `window.APP = { selectBooth, deselect }`. 본 사이트에서는 모두 비어 있어 동작이 같음.
- 기준본(`base`, 마지막 저장 상태)과 편집본(`draft`)을 비교해 붉은 점(지도·번호 상자·편집 칸)을 찍음. 작품은 `_o`(기준본에서의 순서, 새 작품 -1)로 원래 작품과 비교하며, `_o`는 `clean()`으로 비교·저장 때 뺌.
- 저장 버튼: `buildPayload()`(data.js 글 + 새 사진 `uploads`) → `saveToServer()` → 성공하면 편집본이 기준본이 됨. **`saveToServer`는 아직 비어 있음(서버 없음)**: 기준본은 지금 IndexedDB `base`에만 저장됨. 서버를 붙이면 배포된 data.js가 기준본.
- 뒤로가기 버튼: `undoStack`(0.8초 안 연속 입력은 하나로 묶음). 저장하면 비움. 새 사진은 되살릴 수 있게 바로 지우지 않고 `gcImages()`가 저장·시작 때 정리.
- 사진은 144×144 / 300×450, WebP 0.8(안 되면 JPEG)로 줄임. 새 사진 경로는 `assets/{booths|covers}/NN-아이디.webp`(위탁은 `c-…`).

## 동작상 알아둘 점

- **즐겨찾기**: localStorage `bookfair-favorites-v1`에만 저장(`{booths, works, bought}`). 작품 키는 `"부스번호-작품인덱스"`(`workKey`). URL에는 저장하지 않음(공유 시 옮겨지지 않게 하려는 의도). 예전 버전의 `?fb=&fw=&fx=` 파라미터는 시작 시 주소에서 지움. 즐겨찾기를 바꾼 뒤에는 `onFavChange()`를 불러 저장·지도 색·별·사이드바를 함께 갱신.
- **딥링크**: 부스를 열면 주소가 `#부스번호`로 바뀌고, 시작 시 해시가 있으면 그 부스를 선택.
- **검색**: `norm()`으로 정규화한 뒤 시작 일치/포함 점수로 정렬. 초성 검색 지원(`choseong`, `isChoQuery`). 숫자는 부스 번호(두 자리 패딩 포함)로 매칭.
- **모바일 판정**: `isMobile()` = `(max-width: 699px)`, `styles.css`의 같은 브레이크포인트와 맞춰야 함.
- 휠 스크롤은 항상 확대/축소(별도 확대·축소 버튼 없음).

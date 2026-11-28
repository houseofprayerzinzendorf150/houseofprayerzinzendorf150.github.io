# 우디우시 WOODY_WOODSY — 소개 홈페이지

원목 소품 공방 **우디우시**의 작품 소개용 원페이지 사이트입니다.
결제·장바구니 없이 작품과 가격을 보여주고, 문의는 인스타그램 DM으로 연결합니다.

**홈페이지 주소:** https://woodywoodsy.github.io/
**저장소:** https://github.com/woodywoodsy/woodywoodsy.github.io

이 저장소는 GitHub Pages로 바로 게시되어 있습니다. 아래 파일을 고쳐서 올리면(push) 1~2분 뒤 홈페이지에 그대로 반영됩니다.
저장소 이름이 `woodywoodsy.github.io` 이므로 주소 끝에 저장소 이름이 붙지 않는 짧은 주소로 열립니다.

## 폴더 구성

```
index.html        홈페이지 본문 (글·가격·사진 순서)
styles.css        디자인(색·여백·글꼴)
script.js         메뉴, 사진 크게 보기, 스크롤 효과
images/           작품 사진 12장 + 파비콘
```

## 자주 바꾸는 곳

| 바꾸고 싶은 것 | 파일 | 방법 |
|---|---|---|
| 인스타그램 주소 | `index.html` | `https://www.instagram.com/woody_woodsy/` 를 모두 바꾸기 (링크 6곳) |
| 작품 이름·가격 | `index.html` | `꽃 육각 원목 합`, `58,000원`, `타원형 원목 소품 트레이`, `34,000원`, `띠자개 호두나무 합`, `128,000원`, `원목 꽃 소반`, `240,000원` 을 찾아 수정 |
| 작품 분류 탭 | `index.html` | `class="cat"` 버튼의 이름과 `data-filter`(all·tray·box·soban), 각 작품의 `data-category` 를 맞춰 수정 |
| 작품 설명 | `index.html` | `collection-desc` 문단 |
| 사진 | `images/` | 같은 파일 이름으로 사진을 바꿔 넣으면 그대로 반영됩니다 |
| 색·글꼴·여백 | `styles.css` | 맨 위 `:root` 의 색상값만 바꿔도 전체 분위기가 바뀝니다 |

색상 기준
- 종이색 배경 `#F7F5F0`
- 먹색 글자 `#231F1C`
- 나무색 강조 `#7C5B3F`

## 고치고 올리기

1. 파일을 수정합니다.
2. `git add -A && git commit -m "수정 내용" && git push origin main` 으로 올립니다.
3. 1~2분 뒤 https://woodywoodsy.github.io/ 에 반영됩니다. (사진·스타일을 바꿨는데 그대로면 브라우저 새로고침)

GitHub Pages는 공개 저장소에서 무료로 쓸 수 있고, 도메인(`.com`, `.kr`)을 따로 사지 않으면 비용은 들지 않습니다.

## 확인한 것

- PC(1440px), 모바일(390px)에서 가로 스크롤 없음
- 사진 12장 모두 정상 표시, 깨진 이미지 없음
- 분류 탭(전체·트레이·쟁반·합·박스·소반) 전환과 사진 크게 보기 동작 확인
- 사진 크게 보기(좌우 넘기기·ESC 닫기), 모바일 메뉴 동작 확인

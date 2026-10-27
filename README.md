# Blue Glass

푸른빛·반투명한 둥근 표면·배경 흐림으로 깊이를 만드는 개인 디자인 스타일입니다. 스타일 ID는 `blue-glass`, 버전은 `0.1.0`입니다.

![Blue Glass 첫 화면](previews/blue-glass/first-look.jpg)

[블로그](previews/blue-glass/blog-desktop.jpg) · [모바일](previews/blue-glass/blog-mobile.jpg) · [어두운 테마](previews/blue-glass/blog-dark.jpg) · [카드뉴스](previews/blue-glass/carousel-desktop.jpg)

## 규칙과 예시

[DESIGN.md](styles/blue-glass/DESIGN.md)에 색·글자·간격·모서리·흐림·그림자와 사용 이유를 기록합니다. JSON 형식 YAML front matter가 정확한 값의 원본이고, 어두운 모드는 같은 문서의 dark-colors와 dark-effects 블록에 둡니다.

공통 UI는 `styles/blue-glass/components.css`, 실행 예시는 `examples/blue-glass/`, 캡처는 `previews/blue-glass/`에 있습니다. 소개 패널과 긴 본문에 서로 다른 불투명도를 사용합니다.

## 화면 확인

저장소 폴더에서 아래 명령을 실행하고 `http://localhost:8080`을 엽니다. 외부 패키지·계정 없이 정적 HTML/CSS/JavaScript로 동작합니다.

```sh
python3 -m http.server 8080 --directory examples/blue-glass
```

- `index.html`: 스타일, 표면 불투명도·배경 흐림 조절
- `blog.html`과 `article.html`: 글 목록·검색·분류·긴 본문
- `components.html`: 버튼·입력·선택·오류·저장
- `carousel.html`: 카드뉴스 3장과 SVG

헤더의 ☾ 버튼은 테마, ▧ 버튼은 투명도 줄이기입니다. 설정은 현재 브라우저에만 저장합니다. 지원하는 브라우저에서 시스템의 투명도 줄이기를 반영합니다. 흐림 미지원 환경에서는 불투명 표면을 제공합니다.

## 재사용과 수정

`AGENTS.md`가 읽기 순서를 안내합니다. “styles/blue-glass/DESIGN.md와 guides/blog.md를 읽고 examples/blue-glass/article.html을 참고해 내 블로그에 적용해줘”처럼 요청할 수 있습니다. 소비 프로젝트에 스타일 ID와 버전을 기록합니다.

Node.js 20 이상에서 원본 값을 바꾸고 내보냅니다. 구조나 문구를 바꾸면 Python 생성기를 실행합니다.

```sh
node scripts/export.mjs blue-glass
python3 scripts/build-pages.py
npm run check
npm test
```

목록은 `catalog.json`에 있습니다. 새 초안은 `node scripts/new-style.mjs <id> --name "이름"`으로 만들 수 있습니다. [추가 가이드](CONTRIBUTING.md)를 참고하세요.

## 참고와 범위

- [MDN backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter): 배경 흐림 동작
- [MDN prefers-reduced-transparency](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-transparency): 시스템 설정과 지원 범위
- [Google Labs DESIGN.md](https://github.com/google-labs-code/design.md): 값과 이유를 기록하는 형식. effects 등은 자체 확장이며 전체 명세 호환성을 인증한 것은 아닙니다.

디자인·문구·코드·도형은 이번 작업에서 새로 작성했습니다. 외부 사진·상표 로고·외부 폰트를 포함하지 않습니다. 글과 날짜는 샘플이며 실제 사용자의 블로그·서버·계정에는 연결하지 않았습니다. [검증 기록](VERIFICATION.md)과 [변경 기록](CHANGELOG.md)을 관리합니다.

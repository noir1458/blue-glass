# Blue Glass

푸른빛·반투명 표면·둥근 모서리로 깊이를 만드는 글래스모피즘 디자인 시스템입니다. 배경은 부드럽게, 글자와 조작 요소는 선명하게 구성합니다.

`blue-glass` · **v0.1.1** · 정적 HTML / CSS / JavaScript

![Blue Glass — 색상·형태·컴포넌트 소개](previews/blue-glass/v0.1.1/overview-desktop.jpg)

[모바일 소개](previews/blue-glass/v0.1.1/overview-mobile.jpg) · [문서 목록](previews/blue-glass/v0.1.1/documents-desktop.jpg) · [모바일 문서](previews/blue-glass/v0.1.1/documents-mobile.jpg) · [어두운 테마](previews/blue-glass/v0.1.1/documents-dark.jpg) · [컴포넌트](previews/blue-glass/v0.1.1/components-desktop.jpg) · [카드뉴스](previews/blue-glass/v0.1.1/carousel-desktop.jpg) · [투명도 줄이기](previews/blue-glass/v0.1.1/reduced-transparency.jpg)

## 디자인 기준

| 요소 | 기본값과 규칙 |
| --- | --- |
| 바탕 / 글자 | `#EDF3FF` / `#142D50` |
| 강조 / 보조 색 | `#265CDD` / `#A3E7ED` / `#B9B6F8` |
| 표면 | 일반 흰색 68%, 본문·입력 흰색 90% |
| 배경 흐림 | 기본 24px, 투명도 줄이기에서 해제 |
| 글자 크기 | 전시 68px · 제목 48px · 절 30px · 본문 18px |
| 본문 행간 | 1.85 |
| 간격 | 4 · 8 · 16 · 24 · 32 · 48 · 64 · 96px |
| 모서리 | 큰 패널 28px · 작은 패널/입력 20px · 작은 요소 12px · 버튼 알약 형태 |
| 너비 / 바깥 여백 | 전체 1160px · 읽기 열 720px / 데스크톱 40px · 모바일 20px |

소개 영역에서는 반투명 패널을 겹치고, 긴 본문과 폼에서는 더 불투명한 표면을 사용합니다. 글자에는 투명도를 적용하지 않습니다. 밝은·어두운 테마와 수동 투명도 줄이기를 제공하며, 배경 흐림 미지원 환경에는 불투명 표면을 사용합니다.

정확한 밝은·어두운 테마 값과 사용 규칙은 [DESIGN.md](styles/blue-glass/DESIGN.md)에 있습니다. 시스템 서체를 사용하며 외부 폰트 요청은 없습니다.

## 화면과 구성 요소

예시 콘텐츠는 색상·타이포그래피·표면·컴포넌트·레이아웃을 설명합니다.

| 화면 | 확인할 내용 |
| --- | --- |
| [스타일 소개](examples/blue-glass/index.html) | 팔레트·글자·간격·형태·표면 효과 조절 |
| [문서 목록](examples/blue-glass/blog.html) | 목록 위계·검색·분류·빈 결과 |
| [디자인 문서](examples/blue-glass/article.html) | 반투명 표면과 배경 흐림, 문단·목차·코드·표 |
| [타이포그래피](examples/blue-glass/article-typography.html) | 글자 크기·행간·읽기 너비 |
| [레이아웃](examples/blue-glass/article-layout.html) | 간격·경계·반응형 구성 |
| [컴포넌트](examples/blue-glass/components.html) | 버튼·라벨·입력·선택·초점·오류·완료 |
| [카드뉴스](examples/blue-glass/carousel.html) | 1080 × 1350 비율의 디자인 원칙 3장과 SVG |

폼은 컴포넌트 이름·분류·표시 범위·상태 라벨을 조작하는 데모입니다. 입력값과 테마 선택은 현재 브라우저에 저장합니다.

![Blue Glass — 디자인 문서의 본문 구성](previews/blue-glass/v0.1.1/article-desktop.jpg)

## 실행과 수정

저장소에서 다음 명령을 실행하고 `http://localhost:8080`을 엽니다.

```sh
python3 -m http.server 8080 --directory examples/blue-glass
```

색상·글자·간격 값은 DESIGN.md에서, 공통 UI는 `styles/blue-glass/components.css`에서 수정합니다. 문서 예시의 원본은 `examples/blue-glass/docs.json`입니다.

```sh
node scripts/export.mjs blue-glass
python3 scripts/build-pages.py
npm run check
npm test
```

내보내기·검증에는 Node.js 20 이상, 문서 생성에는 Python 3를 사용합니다. 생성된 CSS와 다운로드용 DESIGN.md는 원본에서 다시 만듭니다.

## 파일 안내

| 경로 | 내용 |
| --- | --- |
| [DESIGN.md](styles/blue-glass/DESIGN.md) | 디자인 값과 사용 이유의 원본 |
| [공통 UI](styles/blue-glass/components.css) | 컴포넌트와 상태 스타일 |
| [문서 콘텐츠](examples/blue-glass/docs.json) | 디자인 설명과 본문 구조 |
| `examples/blue-glass/assets/site.css` | 예시 화면의 배치 |
| `previews/blue-glass/v0.1.1/` | 현재 버전의 실제 화면 캡처 |
| [catalog.json](catalog.json) | 스타일 ID·버전·경로 |
| [guides](guides/) | 문서·웹 UI·카드뉴스 적용 가이드 |

다른 화면에 적용할 때는 DESIGN.md와 해당 매체 가이드를 함께 사용하고 스타일 ID·버전을 기록합니다. 새 스타일 추가는 [CONTRIBUTING.md](CONTRIBUTING.md), 수정 순서는 [AGENTS.md](AGENTS.md)를 따릅니다.

## 참고

- [MDN backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter): 배경 흐림의 동작
- [MDN prefers-reduced-transparency](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-transparency): 시스템 투명도 설정과 지원 범위
- [Google Labs DESIGN.md](https://github.com/google-labs-code/design.md): 디자인 값과 이유를 함께 기록하는 형식

effects·dark-effects 등 일부 블록은 이 저장소의 확장입니다. [검증 기록](VERIFICATION.md)과 [변경 기록](CHANGELOG.md)을 관리합니다.

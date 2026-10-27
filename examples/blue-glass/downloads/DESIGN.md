---
{
  "name": "Blue Glass",
  "description": "푸른빛과 반투명한 둥근 표면, 배경 흐림과 겹침으로 깊이를 만드는 디자인 스타일. 버전 0.1.1.",
  "colors": {
    "background": "#edf3ff",
    "surface": "rgba(255, 255, 255, 0.68)",
    "surface-strong": "rgba(255, 255, 255, 0.9)",
    "surface-solid": "#f6f9ff",
    "text": "#142d50",
    "muted": "#4f6481",
    "line": "rgba(255, 255, 255, 0.8)",
    "control-border": "#7489a6",
    "accent": "#265cdd",
    "tag-text": "#204bad",
    "accent-soft": "rgba(38, 92, 221, 0.1)",
    "on-accent": "#ffffff",
    "cyan": "#a3e7ed",
    "violet": "#b9b6f8",
    "focus": "#265cdd",
    "danger": "#aa2339",
    "success": "#16614b",
    "code-background": "#102646",
    "code-text": "#dcebff"
  },
  "typography": {
    "display": {
      "fontFamily": "Arial, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif",
      "fontSize": "68px",
      "fontWeight": 750,
      "lineHeight": 1.18,
      "letterSpacing": "-0.055em"
    },
    "h1": {
      "fontFamily": "Arial, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif",
      "fontSize": "48px",
      "fontWeight": 700,
      "lineHeight": 1.25,
      "letterSpacing": "-0.045em"
    },
    "h2": {
      "fontFamily": "Arial, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif",
      "fontSize": "30px",
      "fontWeight": 700,
      "lineHeight": 1.4,
      "letterSpacing": "-0.035em"
    },
    "body": {
      "fontFamily": "Arial, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif",
      "fontSize": "18px",
      "fontWeight": 400,
      "lineHeight": 1.85,
      "letterSpacing": "-0.015em"
    },
    "small": {
      "fontFamily": "Arial, Apple SD Gothic Neo, Noto Sans KR, Malgun Gothic, sans-serif",
      "fontSize": "14px",
      "fontWeight": 400,
      "lineHeight": 1.7,
      "letterSpacing": "0em"
    },
    "mono": {
      "fontFamily": "SFMono-Regular, Consolas, Liberation Mono, monospace",
      "fontSize": "13px",
      "fontWeight": 400,
      "lineHeight": 1.6,
      "letterSpacing": "0em"
    }
  },
  "rounded": {
    "sm": "12px",
    "md": "20px",
    "lg": "28px",
    "full": "999px"
  },
  "spacing": {
    "xs": "4px",
    "sm": "8px",
    "md": "16px",
    "lg": "24px",
    "xl": "32px",
    "2xl": "48px",
    "3xl": "64px",
    "4xl": "96px"
  },
  "effects": {
    "panel-blur": "24px",
    "panel-shadow": "0 18px 52px rgba(47, 76, 128, 0.13), inset 0 1px 0 rgba(255, 255, 255, 0.55)",
    "control-shadow": "0 8px 24px rgba(38, 92, 221, 0.18)",
    "glass-rgb": "255, 255, 255"
  }
}
---

## Overview

Blue Glass는 푸른빛, 유리처럼 겹치는 반투명 표면, 둥근 모서리를 사용하는 디자인 스타일이다. 스타일 ID는 `blue-glass`, 버전은 `0.1.1`이다. 문서·웹 인터페이스·카드뉴스의 예시를 같은 규칙으로 만든다.

글래스모피즘은 배경의 색과 구조가 표면 뒤로 비치며 깊이를 만드는 데 사용한다. 글자나 아이콘에 전체 opacity를 적용하지 않는다. 본문과 입력은 독립된 진한 색으로 유지한다.

## Colors

상단 JSON 형식 YAML front matter가 정확한 값의 원본이다. 내보내기는 `node scripts/export.mjs blue-glass`를 사용한다. 생성한 CSS를 직접 수정하지 않는다.

전체 바탕은 옅은 푸른색이다. 배경의 청록·보라색은 표면의 투명함을 드러내는 장식이다. 본문은 짙은 남색, 행동은 선명한 파란색이다. `surface`는 전시용 유리 표면, `surface-strong`은 읽는 영역, `surface-solid`는 불투명 대체 표면이다. `control-border`는 입력의 식별을 담당하며 밝은 장식용 line과 구분한다.

색 대비는 실제 배경과 합성된 표면을 기준으로 확인한다. 본문 아래에 강한 장식이나 이미지를 새로 넣으면 해당 조합을 다시 확인한다.

### Dark mode

```json dark-colors
{
  "background": "#0b1530",
  "surface": "rgba(24, 42, 75, 0.76)",
  "surface-strong": "rgba(24, 42, 75, 0.94)",
  "surface-solid": "#172a49",
  "text": "#eaf4ff",
  "muted": "#b4c7e2",
  "line": "rgba(172, 201, 247, 0.22)",
  "control-border": "#7893b8",
  "accent": "#a1c4ff",
  "tag-text": "#b8d2ff",
  "accent-soft": "rgba(137, 182, 255, 0.14)",
  "on-accent": "#102344",
  "cyan": "#126373",
  "violet": "#423a8c",
  "focus": "#a1c4ff",
  "danger": "#ffadbb",
  "success": "#9fe4cc",
  "code-background": "#0b1831",
  "code-text": "#e1eeff"
}
```

### Dark effects

```json dark-effects
{"glass-rgb":"24, 42, 75"}
```

## Typography

외부 폰트를 불러오지 않고 시스템 고딕을 사용한다. 전시 제목은 68px, 페이지 제목 48px, 절 제목 30px, 본문 18px다. 700px 이하에서는 전시 제목 42px, 페이지 제목 34px로 줄인다. 본문은 모바일에서도 18px, 행간 1.85를 유지한다.

긴 한글 문장과 영문·숫자·코드를 함께 확인한다. 대비와 글자 굵기를 배경 효과보다 우선한다. 메타 정보와 도움말도 14px 이상을 기본으로 한다.

## Layout

전체 콘텐츠는 최대 1160px, 읽기 열은 최대 720px다. 바깥 여백은 데스크톱 40px, 모바일 20px다. 간격은 4·8·16·24·32·48·64·96px를 사용한다.

헤더와 표면을 배경에서 띄우되 모든 내용에 패널을 중첩하지 않는다. 큰 유리 패널 안에 다시 backdrop-filter 패널을 반복하지 않는다. 겹치는 전시 패널은 소개 영역에서만 사용한다.

블로그 목록은 제목과 설명을 충분히 보여주고, 본문은 더 불투명한 한 개의 표면에서 읽게 한다. 코드와 넓은 표는 영역 안에서만 가로 스크롤한다.

## Elevation & Depth

전시 표면은 24px 배경 흐림, 흰 경계, 약한 그림자와 상단 안쪽 빛으로 구분한다. backdrop-filter는 표면 뒤를 흐리고 글자는 흐리지 않는다. 부모 전체에 opacity를 설정하지 않는다.

장식은 정적인 그라데이션과 도형으로 만든다. 상시 움직이는 배경이나 포인터 추적 효과는 기본에 포함하지 않는다. prefers-reduced-motion을 존중한다.

`backdrop-filter`를 지원하지 않는 환경에서는 불투명 표면을 기본으로 보여준다. 시스템의 prefers-reduced-transparency 또는 사용자의 ‘투명도 줄이기’ 선택에서는 흐림을 끄고 표면을 불투명하게 바꾼다. 시스템 감지는 지원 브라우저에서만 적용되므로 수동 선택도 제공한다.

## Shapes

주요 패널 28px, 작은 패널과 입력 20px, 작은 요소 12px, 버튼과 분류는 알약 형태를 사용한다. 1px의 흰 경계는 장식이며 입력은 별도의 식별 가능한 테두리를 쓴다. 키보드 초점은 3px 파란 외곽선과 충분한 간격으로 표현한다.

## Components

- 버튼: 주된 행동은 파란색 채움과 on-accent 글자. 보조 행동은 유리 표면과 진한 글자. 최소 높이 44px를 확보한다.
- 링크: 본문에서는 밑줄을 제공한다. 제목 링크는 의미를 드러내는 제목 전체를 사용한다.
- 입력: 라벨을 입력 가까이 둔다. 오류는 문구·색·테두리로 함께 표시하고 수정할 입력으로 초점을 옮긴다.
- 분류: 선택 여부를 색·채움과 aria-pressed로 제공한다.
- 본문: surface-strong을 기본으로 하며 글자를 반투명하게 만들지 않는다.
- 유리 예시: 투명도 조절은 전시 패널에만 적용한다. 입력 영역과 전체 읽기 화면의 대비는 유지한다.
- 테마·투명도 줄이기: 선택을 브라우저에 저장한다. 저장이 불가능해도 화면과 버튼은 동작한다.
- 코드: 읽기 쉬운 불투명 배경과 고정폭 글자를 사용하고, 복사 결과를 알려준다.

## Do's and Don'ts

Do: 색이 있는 배경 위에 유리 표면을 놓는다. 읽는 영역은 더 불투명하게 만든다. 모바일과 어두운 모드에서 합성된 대비를 확인한다. 흐림이 없는 대체 상태도 확인한다. 실제 예시와 값을 함께 전달한다.

Don't: 글자에 opacity를 적용하지 않는다. 강한 사진이나 무늬를 긴 본문 뒤에 넣지 않는다. 겹치는 모든 요소에 backdrop-filter를 추가하지 않는다. 흐림만으로 경계를 표현하지 않는다. 장식용 흰 테두리를 입력 식별의 유일한 단서로 사용하지 않는다.

## Medium adaptations

블로그는 guides/blog.md, 웹서비스는 guides/webapp.md, 카드뉴스는 guides/carousel.md를 읽는다. 색과 형태는 공유하고 정보량·글자 크기·배치는 매체마다 조정한다.

## References

- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter : 배경 흐림과 backdrop root의 동작 참고.
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-transparency : 시스템의 투명도 줄이기 감지와 지원 범위 참고.
- https://github.com/google-labs-code/design.md : 값과 이유를 함께 기록하는 방식 참고. effects와 매체 가이드는 자체 확장이다.

## Example content

예시 문서는 색상·타이포그래피·표면·컴포넌트·레이아웃만 설명한다. 문서 목록과 본문은 `examples/blue-glass/docs.json`에서 생성한다. 폼은 컴포넌트 라벨과 상태를 설명하는 데모다.

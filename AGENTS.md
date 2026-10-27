# Blue Glass

현재 스타일은 `blue-glass` / Blue Glass 0.1.0이다. `catalog.json`과 `styles/blue-glass/DESIGN.md`를 먼저 읽는다. 적용 매체의 guides와 examples/blue-glass, previews/blue-glass를 함께 확인한다.

- 정확한 값은 DESIGN.md가 원본이다. `node scripts/export.mjs blue-glass`로 CSS·문서·카드뉴스를 갱신한다.
- 공통 UI는 styles/blue-glass/components.css, 예시 레이아웃은 examples/blue-glass/assets/site.css에서 관리한다.
- 큰 배경 흐림과 반투명 패널을 쌓는 효과는 소개 영역에서 사용한다. 읽기와 입력 영역의 대비를 우선한다.
- 테마, 투명도 줄이기, 흐림 미지원 상태, 긴 한글, 키보드 초점과 모바일을 확인한다.
- 완료 전 npm run check와 npm test를 실행한다. 새 스타일 도구의 초안은 ready로 소개하지 않는다.
- 샘플 글을 사용자의 실제 글로 소개하지 않는다. 기존 블로그나 계정과 연결하려면 실제 프로젝트 구조를 먼저 확인한다.

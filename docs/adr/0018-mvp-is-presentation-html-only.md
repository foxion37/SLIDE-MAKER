---
status: proposed
---

# MVP는 16:9 presentation HTML 모드만 지원한다

SLIDE-MAKER MVP는 slides-grab의 `presentation` 좌표계와 HTML 장표만 지원하며 내부 mode 이름을 `presentation-html`로 고정한다. image-native와 card-news는 manifest·구성본·디자인 프로필·검증 의미가 달라 초기 계약에 포함하지 않는다. 관련 코드나 파일 형식을 완전히 금지하는 것이 아니라 post-MVP 재설계 대상으로 명시한다.

PDF·PNG 중심의 출고가 허용되는 요청만 MVP에 적합하다. 팀원이 Google Slides나 Figma에서 즉시 공동 편집해야 하는 요청, 기존 PPTX를 그대로 수정해야 하는 요청은 WIQI의 해당 제작 흐름으로 라우팅한다. 실험적 PPTX 변환 성공은 native collaborative deck 요구를 충족한 것으로 보지 않는다.

세부 자격 조건과 질문은 `docs/mvp-routing.md`가 정본이다.

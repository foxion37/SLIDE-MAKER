---
status: proposed
---

# raw 디자인 출처를 960×540 resolved profile로 컴파일한다

템플릿 팩, 조직 디자인 시스템, 번들 스타일과 `DESIGN.slides.md`는 직접 장표에서 함께 해석하지 않는다. Design Resolver가 우선순위와 충돌을 해결해 하나의 resolved design profile과 로컬 compiled assets를 만들고, 구성 승인·장표 생성·계약 검토는 저장된 artifact bytes의 외부 SHA-256에 결합한다. artifact 내부에는 자신의 hash를 저장하지 않는다. 따라서 raw source의 문서 drift나 중복 규칙이 런타임 권한을 갖지 않는다.

MVP 좌표계는 slides-grab presentation HTML의 960×540 CSS pixel이다. BSS 1920×1080 시스템은 0.5 scale adapter로 컴파일하고 최소 글자 크기와 선 두께에는 접근성 하한을 다시 적용한다. 원격 폰트·이미지·CSS는 모두 로컬 asset으로 물질화하고 hash를 고정한다. 로컬 번들이 불가능한 라이선스는 승인된 대체 자산을 요구한다.

SLIDE-MAKER의 근거·접근성·렌더 불변 규칙은 어떤 profile도 약화할 수 없다. 배경색 수나 accent 수처럼 generic slides-grab heuristic과 profile의 의도적 표현이 충돌할 때는 versioned profile rule과 승인 예외가 우선한다. 레이아웃 확장은 resolved profile의 `allowed`, `approval-required`, `forbidden` 정책을 따른다.

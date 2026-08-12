---
status: proposed
---

# 작업 phase와 낡음·drift·receipt 상태를 직교 축으로 관리한다

작업 진행은 `phase`로 표현하되 live vault 낡음, 승인 구성과 장표의 차이, 품질 영수증 유효성과 기준 버전은 독립 축으로 관리한다. 볼트가 바뀌었다고 검증된 장표 작업본이 자동으로 draft가 되지는 않으며, CSS만 수정했다고 원본 승인 상태가 사라지지도 않는다. 반대로 phase가 높더라도 현재 파일 hash와 다른 승인이나 영수증은 사용할 수 없다.

`workspaceBaseVersion`은 현재 작업공간이 출발한 부모 버전만 뜻한다. 마지막 스냅샷, 마지막 출고와 최신 버전은 목록에서 별도로 계산한다. export는 불변 버전에 붙는 기록이므로 workspace phase에 `exported` 상태를 추가하지 않는다.

구체적인 축, 전이와 불변식은 `docs/state-model.md`가 정본이며 `workspace-state.json`은 JSON Schema의 `WorkspaceState`를 따른다.

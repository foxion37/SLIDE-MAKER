---
status: proposed
---

# 덱 프로젝트를 디렉터리와 최소 manifest로 구성한다

덱 프로젝트는 데이터베이스나 별도 서버 상태가 아니라 이식 가능한 디렉터리다. 프로젝트 루트의 `deck.json`은 스키마 버전, 프로젝트 식별자와 제목, 생성 시각, 볼트 참조, `workspace/` 경로와 현재 버전 포인터만 갖는 최소 manifest다. 장표 내용, 디자인 규칙, 출처 목록, 검증 결과나 내보내기 결과를 manifest에 다시 복제하지 않는다. 해당 파일과 도구별 상태가 각각의 정본이다.

기본 구조는 다음과 같다.

```text
<deck-project>/
  deck.json
  workspace/
    slide-outline.md
    DESIGN.slides.md
    slide-01.html
    slide-02.html
    assets/
    .slide-maker/
      source-manifest.json
      source-snapshot/
      workspace-state.json
    .slides-grab/
  versions/
    <version-id>/
      version.json
      deck/
  exports/
    export-log.jsonl
    <version-id>/
      <export-id>/
```

`workspace/`는 변경 가능하며 그 자체를 `slides-grab --slides-dir`에 전달한다. slides-grab이 요구하는 `slide-outline.md`, 루트의 `slide-*.html`, `assets/`와 `.slides-grab/` 계약을 바꾸지 않는다. SLIDE-MAKER는 자신의 원본 명세와 원본 스냅샷, 수명주기 상태만 `.slide-maker/`에 저장한다. 두 도구는 상대 도구의 숨김 상태를 직접 수정하거나 같은 정보를 별도 형식으로 복제하지 않는다.

재생성은 새 임시 작업공간에서 시작한다. 기존 작업공간의 `.slides-grab/`을 복제하지 않고 승인된 템플릿과 디자인 입력만 slides-grab 공개 계약으로 다시 만든다. 임시 작업공간의 검증이 성공하면 현재 `workspace/`로 전환하며, 실패하면 기존 작업공간을 그대로 유지한다. 통합 버전과 검증 기준은 `docs/integrations/slides-grab-contract.md`에 고정한다.

재생성 또는 사용자가 요청한 저장 지점에서는 작업공간을 `versions/<version-id>/deck/`에 고정하고 `version.json`에 생성 원인, 부모 버전, 작업공간 파일 해시 집합, 원본 명세 해시, 구성본 해시와 디자인 프로필 해시를 기록한다. 출고 때는 `docs/atomic-shipping.md`에 따라 검토한 workspace tree를 먼저 staging version으로 고정하고 relocation verification을 통과한 뒤 해당 불변 버전에서만 artifact를 만든다. 버전 스냅샷과 manifest는 생성 후 변경하지 않는다. 내보내기 기록은 버전을 수정하지 않도록 `exports/export-log.jsonl`에 추가하며 버전 식별자, 덱 정본 해시, 명령과 옵션, 결과 파일 경로·해시, 시각과 성공 여부를 연결한다.

각 출고 실행은 `exports/<version-id>/<export-id>/`의 고유 디렉터리를 사용한다. 같은 버전의 재내보내기도 새 export id를 만들며 기존 결과를 덮어쓰지 않는다. 로그의 hash가 가리키는 파일은 해당 출고 실행 디렉터리에서 불변으로 유지한다.

이미지 기반 장표와 HTML 장표를 하나의 구조화된 장표 DB로 정규화하지 않는다. 버전은 불투명한 파일 트리 스냅샷이며, 모드별 실제 파일이 정본이다. 대용량 에셋 중복 제거와 버전 정리는 사용량을 측정한 뒤 별도 결정한다. 그 전에도 버전별 전체·에셋 크기와 프로젝트 전체 크기를 계산해 보여주고 임계값을 넘으면 새 버전 생성 전에 경고한다. 자동 삭제는 하지 않는다. 변경되지 않은 작업공간의 중복 버전을 만들지 않으며 같은 버전 재내보내기는 새 export id만 추가한다.

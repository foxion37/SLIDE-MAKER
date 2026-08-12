---
status: proposed
---

# 검토 evidence를 고정된 상대경로 layout으로 mirror한다

Quality Orchestrator는 semantic·render 보고서, 두 시각 검토, review images, slides-grab receipt와 그 normalized evidence를 `workspace/.slide-maker/evidence/` 아래에 mirror한다. 모든 HashRef는 contract별 evidence root 기준 상대 경로를 사용하고 absolute path나 외부 report path를 허용하지 않는다.

shipping freeze는 canonical content tree를 version `deck/`에, evidence mirror를 version `evidence/`에 byte-copy한다. 두 root의 내부 relative layout이 같으므로 receipt와 evidence contract의 path를 rewrite하지 않는다. relocation verification은 각 HashRef가 version evidence root 안의 regular file을 가리키고 hash·size가 맞는지 확인한다.

구체적인 root 표와 layout은 `docs/path-roots.md`가 정본이다.

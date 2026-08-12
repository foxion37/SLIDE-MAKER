---
status: proposed
---

# content tree를 명시적으로 hash하고 composite receipt만 출고 권한으로 사용한다

workspace와 version의 content tree hash에는 장표·에셋·원본·구성·resolved profile 같은 정본만 포함한다. approval, state, quality receipt, slides-grab gate receipt와 review preview 같은 파생 파일은 제외해 자기 참조를 막는다. path 정규화, 정렬과 byte encoding은 `docs/canonical-hashing.md`를 따른다.

slides-grab receipt는 독립 출고 권한이 아니라 composite quality receipt의 typed evidence다. Quality Orchestrator가 upstream receipt, 장표·asset fingerprint, 정확한 reviewed PNG records와 render settings를 `SlidesGrabEvidence` artifact로 정규화한다. 출고 시 composite receipt의 PASS summary, Critical 0건, content tree hash와 이 artifact의 file hash만 검증한다. upstream tool의 export lock은 defense-in-depth adapter 조건이며 제품 정책의 두 번째 권한이 아니다.

주장 drift는 같은 문서의 claim display canonicalization으로 계산한다. 표시 텍스트와 typed media references만 hash하고 CSS·좌표는 제외한다.

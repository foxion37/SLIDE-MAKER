---
status: proposed
---

# 검토한 tree를 불변 버전으로 고정한 뒤 그 버전에서만 출고한다

출고 게이트 승인 후 현재 workspace tree hash를 staging version으로 복사하고 hash가 같은지 확인한 뒤 atomic rename으로 불변 버전을 만든다. composite quality receipt, 검토 이미지, source manifest, outline, resolved profile와 slides-grab receipt는 모두 version 내부의 상대 경로로 물질화한다. 위치 이동 후 같은 hash와 dependency 폐쇄성을 다시 확인한다.

PDF·PNG와 선택 변환물은 mutable workspace가 아니라 이 불변 버전 경로에서만 만든다. 기본 PNG는 version에 고정된 검토 이미지 bytes이고 visual PDF도 같은 bytes만 사용한다. export는 별도 staging 디렉터리에서 완료한 뒤 atomic rename하고 append-only log에 기록한다. 같은 tree hash의 버전은 중복 생성하지 않으며 재내보내기는 같은 version 아래 새 export id만 만든다.

구체적인 순서, 실패 복구와 pointer 의미는 `docs/atomic-shipping.md`가 정본이다.

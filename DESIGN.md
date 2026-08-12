# SLIDE-MAKER 설계

> **상태: 미승인 설계 초안**
> 사용자 답변으로 확정된 범위는 `CONTEXT.md`와 `status: accepted` ADR만 정본이다. 이 문서는 후속 종합 편집과 사용자 승인을 받기 전까지 구현 기준이 아니다.

범위: 구현·설치 전 제품 및 시스템 설계
정본 용어: [`CONTEXT.md`](./CONTEXT.md)
결정 기록: [`docs/adr/`](./docs/adr/)

## 1. 목적

SLIDE-MAKER는 Obsidian 볼트의 자료를 근거가 추적되는 발표 자료로 구성하고, 사람이 이야기와 디자인을 승인한 뒤 검증된 HTML·PDF·PNG로 출고하는 제작 도구다.

이 도구의 핵심 가치는 단순한 Markdown→슬라이드 변환이 아니다.

- 어떤 원본을 사용했는지 재현한다.
- 원문 사실, 계산, 해석과 새 제안을 구분한다.
- 생성 후 사람의 편집을 보존한다.
- 이야기 구조와 디자인 방향을 중요한 경계에서 승인받는다.
- 렌더 오류뿐 아니라 근거·디자인·청중 적합성까지 검증한다.
- 출고한 파일이 어떤 덱 버전에서 나왔는지 증명한다.

## 2. 제품 경계

### 책임지는 것

- 시작 노트와 명시적 임베드 해석
- 일반 wikilink의 원본 후보 제시
- 포함·제외·반출 승인과 원본 스냅샷
- 청중·목적·발표 제약을 반영한 구성본 생성
- 디자인 프로필과 레이아웃 문법 적용
- HTML 장표 작업본 생성
- 작업본 편집, 버전 보존과 낡음 감지
- 의미·렌더·계약·청중 품질 게이트
- HTML 정본에서 PDF·PNG 및 선택적 변환물 생성

### 책임지지 않는 것

- 볼트 파일 수정
- 볼트 변경의 실시간 자동 반영
- 구성본과 장표 작업본의 양방향 자동 동기화
- 버전 간 사용자 편집 자동 병합
- 자유 형식의 구조화된 슬라이드 데이터베이스
- 초기 버전의 Google Slides 직접 생성
- 초기 버전의 image-native와 card-news
- PPTX 또는 Figma 변환의 완전한 편집성 보장
- 초기 버전의 대용량 에셋 중복 제거와 버전 정리

## 3. 핵심 원칙

1. **볼트는 읽기 전용 입력이다.**
2. **원본 범위는 명시적으로 승인한다.**
3. **구성 승인 전에는 구성본, 장표 생성 후에는 장표 작업본이 편집 기준이다.**
4. **재생성은 기존 작업본을 덱 버전으로 보존한 뒤 새 작업본을 만든다.**
5. **HTML 장표와 로컬 에셋이 덱 정본이다.**
6. **사람 승인은 되돌리기 비용이 바뀌는 세 지점에서만 받는다.**
7. **차단 결함은 승인으로 우회하지 않는다.**
8. **도구별 파일 정본을 중복 상태로 복제하지 않는다.**

## 4. 사용자 흐름

```text
시작 노트 선택
  ↓
원본 해석 및 후보 수집
  ↓
[원본 게이트]
  ↓
원본 스냅샷
  ↓
청중·목적·발표 제약 입력
  ↓
구성본 + 디자인 프로필 제안
  ↓
[구성 게이트]
  ↓
장표 작업본 생성
  ↓
의미 검증 → 렌더 검증
  ↓
계약 검토 → 청중 검토
  ↓
자동 수정 루프
  ↓
[출고 게이트]
  ↓
덱 버전 + 덱 정본 고정
  ↓
PDF + PNG 출고
```

볼트 원본이 바뀐 기존 프로젝트는 `원본 새로고침 → 원본 게이트 → 구성 게이트 → 장표 생성`으로 다시 진입한다. 낡음 상태만으로 기존 작업본이 자동 변경되지는 않는다.

## 5. 승인 게이트

### 원본 게이트

사용자가 확인하는 항목:

- 시작 노트
- 자동 포함된 명시적 임베드
- 선택한 일반 wikilink와 자료 보강 결과
- 모호하거나 해석되지 않은 링크
- 제외 자료와 제외 이유
- 개인 자료·바이너리 첨부의 파일별 반출 승인

결과: 승인된 원본 명세와 원본 스냅샷.

반출 승인은 content hash에 결합한다. 여러 파일은 한 화면에서 일괄 선택할 수 있지만 원본 명세에는 파일별 결정으로 남는다. bytes가 바뀌면 이전 승인은 효력을 잃는다. 민감 자료 여부는 버전된 path·frontmatter·media-type 규칙으로 판정한다.

### 구성 게이트

사용자가 함께 확인하는 항목:

- 청중과 발표 목적
- 핵심 주장과 요구 행동
- 발표 시간, 유형, 질의응답, 필수 섹션과 허용 장수 범위
- 장표 역할·순서·예상 발표 시간
- 주장별 근거 수준
- 디자인 프로필과 레이아웃 문법

결과: 승인된 `slide-outline.md`와 resolved design profile.

`DESIGN.slides.md`는 사용자가 편집하는 최상위 디자인 입력이다. 이를 template pack·조직 시스템·번들 기본값과 컴파일한 `.slide-maker/resolved-design-profile.json`을 실제로 승인한다. resolved profile의 사람이 읽는 요약이 필요하면 편집 입력과 구분되는 `DESIGN.resolved.md`를 생성한다.

### 출고 게이트

사용자가 확인하는 항목:

- 의미 검증 결과
- 렌더 검증 결과
- 계약 검토 보고서
- 청중 검토 보고서
- 전체 덱 썸네일과 개별 장표 PNG
- 차단 결함 0건과 유효한 검토 영수증

결과: 덱 정본 고정과 기본 배포물 생성 승인.

승인 직후 mutable workspace에서 직접 export하지 않는다. [`docs/atomic-shipping.md`](./docs/atomic-shipping.md)에 따라 검토한 tree를 불변 버전으로 atomic freeze하고 relocation verification을 통과한 뒤 그 버전에서만 출고한다.

atomic publish는 파일 fsync와 rename만으로 끝내지 않고 destination parent directory도 fsync한다.

## 6. 원본 해석 계약

### 자동 포함

- 사용자가 지정한 시작 노트
- 시작 노트와 포함된 노트의 명시적 `![[...]]` 임베드
- 임베드는 순환을 막고 기본 깊이 3까지 재귀 해석

### 후보로만 제시

- 일반 `[[wikilink]]`
- 사용자가 요청한 자료 보강 검색 결과

### 기본 제외

- backlink
- `<!-- wiqi:backlinks:start -->` 블록 내부 링크
- 코드 블록과 inline code의 유사 링크
- 자동 생성 또는 시스템 운영 링크

### 링크 해석 순서

1. 확장자를 포함한 볼트 상대 경로
2. 확장자를 생략한 볼트 상대 경로
3. 현재 노트 기준 상대 경로
4. 유일한 basename
5. 유일한 frontmatter alias
6. 복수 후보이면 `ambiguous`
7. 찾지 못하면 `unresolved`

모호한 링크는 임의 선택하지 않는다. `realpath`로 정규화해 symlink 중복을 제거한다.

### 임베드 범위

- heading·block 임베드: 전체 대상 파일을 스냅샷하고 렌더 범위만 fragment로 제한
- 이미지·PDF·HTML: 원본 bytes와 hash 보존
- Canvas: 초기 버전에서는 원본을 보존하고 `unsupported`로 표시
- 개인 경로 또는 바이너리: 반출 승인 후에만 작업공간으로 복사

## 7. 원본 명세

원본 명세 항목은 안정적인 `sourceId`, 역할, 볼트 상대 canonical path, snapshot 상대 경로, 원문 link, media type, content hash, 해석 방법, 포함 결정, 부모·깊이, source locator와 반출 승인을 가진다. 명세 전체는 생성 시각, vault 참조, nullable git HEAD와 resolver config hash를 가진다. 포함·제외·보류 목록은 각 item의 `decision`에서 계산하며 중복 저장하지 않는다.

파일의 내용 hash가 같고 경로만 바뀌었을 때 같은 hash의 후보가 유일하면 이동으로 간주해 경로를 고친다. 복수이면 이동으로 단정하지 않고 원본 게이트에 후보로 표시한다. 같은 경로의 내용 hash가 바뀌면 낡음 상태로 표시한다.

기계 정본은 [`docs/contracts/slide-maker.schema.json`](./docs/contracts/slide-maker.schema.json)의 `SourceManifest`다. 같은 hash가 여러 파일에 존재하면 이동으로 단정하지 않고 후보로 표시한다. `canonicalPath`는 symlink를 해석한 뒤 vault root 안에 있음을 확인한 볼트 상대 경로이며 root 밖으로 나가는 symlink는 거부한다.

## 8. 구성본 계약

구성본은 다음을 포함한다.

- 덱 제목
- 청중
- 발표 목적
- 발표 후 원하는 행동
- 발표 제약
- 핵심 주장
- 디자인 프로필 참조
- 각 장표의 역할, 메시지, 근거, 시각 방향과 예상 시간
- 본문과 부록 구분
- 전체 장수와 예상 발표 시간

각 사실성 문장은 아래 근거 수준 중 하나를 가진다.

| 수준 | 사용 조건 |
|---|---|
| 직접 근거 | 원문에 명시된 사실이나 문장을 의미 변경 없이 사용 |
| 계산 근거 | 입력 수치와 산식으로 결과를 재현 가능 |
| 해석 근거 | 사용 자료와 추론을 설명 가능 |
| 제안 | 새 권고임을 문구나 장표 역할에서 명시 |
| 미확인 주장 | 구성 게이트 통과 불가 |

자료가 발표 제약을 넘으면 글자를 축소하지 않는다. 장표를 분리하거나 보조 근거를 부록으로 이동한다.

사람이 읽는 `slide-outline.md`와 별도로 같은 내용을 담은 `.slide-maker/outline.json`을 둔다. 기계 정본은 JSON Schema의 `Outline`이며 source·claim·slide 식별자, source locator, 계산식·입력·단위, 해석 premise·inference와 가시 출처를 저장한다. Markdown과 JSON이 달라지면 JSON을 다시 만들고 구성 게이트를 재승인한다.

## 9. 디자인 계약

덱마다 구성 게이트 전에 디자인 프로필 하나를 승인한다.

프로필 출처:

1. 실제 채워진 덱에서 가져온 템플릿 팩
2. 검증된 조직 디자인 시스템
3. 번들 스타일
4. 승인된 사용자 정의 `DESIGN.slides.md`

디자인 프로필은 다음을 고정한다.

- 색과 대비
- 글꼴·크기·위계
- 안전 영역과 공간
- 이미지·차트 처리
- 대표 표현
- 금지 요소
- 지원 레이아웃 문법

레이아웃 문법은 표지, 섹션, 주장, 비교, 지표, 차트, 타임라인, 이미지, 인용과 마무리 같은 콘텐츠 역할을 구조화한다. 기존 문법으로 해결할 수 없는 경우에만 레이아웃 확장을 허용하고 이유와 새 제약을 기록한다.

raw template·조직 시스템·번들 스타일을 장표에 직접 섞지 않는다. Design Resolver가 [`docs/design-profile-compilation.md`](./docs/design-profile-compilation.md)에 따라 960×540 좌표계, 로컬 font·asset, 최종 token, layout 정책과 gate 예외를 가진 `.slide-maker/resolved-design-profile.json`으로 컴파일한다. 이 resolved profile만 장표 생성과 계약 검토의 정본이다.

## 10. 장표 생성과 편집 기준

구성 게이트 전에는 구성본이 내용의 기준이다. 승인된 구성본에서 장표를 생성한 순간 기준이 장표 작업본으로 전환된다.

- HTML 모드: 루트의 `slide-*.html`과 로컬 에셋을 직접 편집
- image-native 모드: 래퍼 HTML, 장표 이미지와 생성 메타데이터를 함께 관리
- 장표 편집은 구성본에 자동 역반영하지 않음
- 승인된 구성과 다른 메시지·근거·역할은 구성 차이로 표시
- 장표 의미가 바뀌면 기존 근거 수준과 근거 연결을 재검토

구성본의 사실성 문장은 안정적인 주장 식별자를 갖고 장표 semantic element가 이를 참조한다. 승인된 표시 텍스트·수치·미디어 참조 hash가 달라지거나 식별자 없는 semantic content가 추가되면 의미 변경 후보로 표시한다. CSS·위치·크기만 바뀐 경우는 의미 변경 후보가 아니다. image-native 장표가 바뀌면 해당 장표의 모든 주장을 다시 검토한다.

## 11. 재생성과 버전

### 구성 재생성

- 현재 작업공간을 덱 버전으로 자동 보존
- 현재 승인된 원본 스냅샷에서 구성본을 다시 생성
- 구성 게이트를 다시 수행
- 새 장표 작업본 생성

### 원본 새로고침

- 현재 작업공간을 덱 버전으로 자동 보존
- 최신 볼트 bytes에서 원본 후보와 임베드를 다시 해석
- 변경·추가·삭제·이동 자료와 새 반출 대상을 원본 게이트에서 승인
- 새 원본 스냅샷에서 구성본을 다시 생성
- 구성 게이트를 다시 수행
- 새 장표 작업본 생성

### 장표 재생성

- 현재 작업공간을 덱 버전으로 자동 보존
- 승인된 구성본은 유지
- 디자인 프로필 또는 표현만 바꾸어 새 장표 작업본 생성

초기 버전에는 자동 병합이 없다. 이전 사용자 수정은 버전에서 복구할 수 있지만 새 작업본에 자동 적용하지 않는다.

버전 복원은 현재 dirty 작업본을 먼저 edit snapshot으로 보존하고 선택한 불변 버전을 임시 workspace에 복사·검증한 뒤 atomic swap한다. `workspaceBaseVersion`은 복원한 version으로 바뀌며 첫 편집에서 기존 품질 영수증은 stale이 된다.

## 12. 프로젝트 디렉터리

```text
<deck-project>/
  deck.json
  workspace/
    slide-outline.md
    DESIGN.slides.md
    DESIGN.resolved.md
    slide-01.html
    slide-02.html
    assets/
    .slide-maker/
      source-manifest.json
      source-snapshot/
      outline.json
      resolved-design-profile.json
      approvals/
      evidence/
        quality-receipt.json
        slides-grab-evidence.json
      workspace-state.json
    .slides-grab/
  versions/
    <version-id>/
      version.json
      deck/
      evidence/
  exports/
    export-log.jsonl
    <version-id>/
      <export-id>/
```

### `deck.json`

최소 필드:

```json
{
  "contract": "deck-project",
  "payload": {
    "schemaVersion": 1,
    "projectId": "stable-id",
    "title": "덱 제목",
    "createdAt": "ISO-8601",
    "vault": {
      "rootRef": "볼트 참조",
      "seed": "시작 노트 상대 경로"
    },
    "workspace": "workspace",
    "currentVersion": null
  }
}
```

나머지 기계 계약은 [`docs/contracts/README.md`](./docs/contracts/README.md)와 JSON Schema 번들을 따른다.

### 소유권

- SLIDE-MAKER: `deck.json`, `.slide-maker/`, `versions/`, `exports/`
- slides-grab: 장표 렌더·편집 파일과 `.slides-grab/`
- 공유 파일: `slide-outline.md`, `DESIGN.slides.md`, `slide-*.html`, `assets/`

한 도구가 다른 도구의 숨김 상태를 직접 수정하지 않는다.

### slides-grab 기준점

통합 계약은 [`docs/integrations/slides-grab-contract.md`](./docs/integrations/slides-grab-contract.md)에 고정한다. 설계 시점의 기준은 slides-grab `1.0.0`, commit `745c931c8f5556d8b9fdfe6718c8a507f6223935`다. 버전을 바꾸면 adapter 구현보다 먼저 contract test를 다시 통과해야 한다.

재생성은 현재 작업공간을 버전으로 보존한 뒤 새 임시 작업공간에서 수행한다. 이전 `.slides-grab/`의 editor session, gate receipt와 생성 이력을 그대로 복사하지 않으며, 승인된 템플릿과 디자인 입력만 공개 계약을 통해 다시 만든다. 새 작업공간의 기술 검증이 성공한 뒤 현재 `workspace/`로 전환한다.

## 13. 품질 게이트

### 1단계: 의미 검증

차단 조건:

- 승인되지 않은 원본 또는 반출 자료 사용
- 필수 섹션 누락
- 미확인 주장
- 수치·인용·외부 사실·이미지·차트의 근거 결손
- 해결되지 않은 의미 변경 후보 또는 주장 식별자 없는 사실성 콘텐츠
- 승인된 구성본에서 설명되지 않는 장표

### 2단계: 렌더 검증

`slides-grab validate`로 확인한다.

차단 조건:

- 누락·원격·절대 경로 에셋
- 프레임 밖 오버플로
- 잘린 의미 텍스트
- 그려지지 않은 canvas
- 지원하지 않는 비디오 경로
- 저장된 편집기 런타임 오염

겹침 가능성과 템플릿 밀도는 경고다. 독립된 계약 검토가 정상 또는 결함으로 분류하며 사용자는 출고 게이트에서 그 분류를 확인하고 거부할 수 있다.

### 3단계: 계약 검토

렌더 PNG를 기준으로 확인한다.

- 디자인 프로필 준수
- 레이아웃 문법 준수
- 안전 영역·최소 글자 크기·대비
- 출처·권리 표시
- 덱 전체 시각 리듬

### 4단계: 청중 검토

썸네일과 개별 장표를 함께 확인한다.

- 한 장표 한 주장
- 이야기 흐름과 정보 위계
- 발표 거리에서의 가독성
- 과밀·반복 여부
- 설득력과 청중 적합성

두 시각 검토는 모두 `PASS`, 미해결 Critical 0건이어야 한다.

### 검토 영수증

다음 해시를 함께 기록한다.

- 원본 명세
- 구성본
- 디자인 프로필
- 장표 파일
- 로컬 에셋
- 검토 PNG
- 의미·렌더 결과
- 계약·청중 검토 보고서

하나라도 바뀌면 기존 영수증은 효력을 잃는다. 변경의 영향 단계부터 검사를 다시 수행해 새 영수증을 만든다. 일부 검사 결과를 재사용할 수 있어도 이전 영수증 자체를 부분 유효 상태로 유지하지 않는다.

계약 검토와 청중 검토에 사용된 gate-preview PNG가 검토 이미지다. 출고 게이트는 새로 렌더하지 않고 이 파일을 그대로 보여준다. 기본 PNG는 검토 이미지와 byte가 같고, 시각 충실도 PDF는 PNG stream을 재인코딩하지 않고 `720 × 405 pt` page에 그대로 embed한다. PDF에서 복원한 embedded PNG stream의 hash, 순서와 크기를 다시 검증한다.

composite quality receipt가 유일한 제품 출고 권한이다. 네 품질 단계의 typed PASS/Critical summary, 정확한 review image records와 typed slides-grab evidence artifact를 포함한다. slides-grab receipt는 evidence artifact 안의 증거이며 독립 제품 권한이 아니다. content tree와 claim hash 알고리즘은 [`docs/canonical-hashing.md`](./docs/canonical-hashing.md)를 따른다.

모든 report·review image·receipt HashRef는 [`docs/path-roots.md`](./docs/path-roots.md)의 contract별 evidence root를 따른다. freeze는 workspace evidence layout을 version evidence layout으로 그대로 mirror하므로 path를 rewrite하지 않는다.

## 14. 출처 표시

- 수치·직접 인용·외부 사실: 장표 하단의 짧은 가시 출처
- 이미지·차트: 출처와 필요한 권리·라이선스
- 내부 요약·해석: 발표자 노트와 원본 명세
- 모든 사실성 콘텐츠: 기계적인 근거 연결
- 로컬 절대 경로: 장표에 노출하지 않음

## 15. 산출물

### 덱 정본

검증된 HTML 장표 작업본과 로컬 에셋을 불변 버전으로 고정한 file tree.

### 기본 배포물

- 검토 이미지와 byte가 같은 슬라이드별 PNG
- 검토 이미지만 페이지로 묶은 시각 충실도 PDF

### 선택 배포물

- 검색 가능한 PDF

### 실험적 변환물

- editable-text PPTX
- raster PPTX
- Figma 가져오기용 PPTX

Google Slides는 후속 연동이다. 실험적 변환 실패는 덱 완성 실패가 아니지만 정본 검증 또는 기본 PDF 생성 실패는 완성 실패다.

내보내기는 `exports/<version-id>/<export-id>/`에 기록한다. 재내보내기는 새 export id를 만들며 기존 결과를 덮어쓰지 않는다.

## 16. 내부 모듈 경계

| 모듈 | 책임 | 반환 계약 |
|---|---|---|
| Vault Resolver | Markdown AST, link·embed 해석, 후보와 모호성 탐지 | 원본 후보 집합 |
| Source Curator | 포함·제외·반출 결정을 적용 | 원본 명세 |
| Snapshotter | 승인 원본의 텍스트·bytes·hash 보존 | 원본 스냅샷 |
| Narrative Planner | 발표 제약과 근거 수준을 적용 | 구성본 |
| Design Resolver | 프로필 출처와 레이아웃 문법 고정 | 디자인 프로필 |
| Deck Materializer | 작업공간에 장표와 에셋 생성 | 장표 작업본 |
| Lifecycle Manager | 작업공간, 버전, 낡음 상태 관리 | 프로젝트·버전 상태 |
| Quality Orchestrator | 네 품질 단계와 영수증 관리 | 검토 영수증 |
| Export Coordinator | 유효한 영수증 tree를 불변 버전으로 고정하고 해당 버전에서 배포물 생성 | 버전·내보내기 기록 |

Vault Resolver는 장표를 생성하지 않는다. Narrative Planner는 파일 수명주기를 관리하지 않는다. slides-grab은 볼트·원본 명세를 해석하지 않는다. Export Coordinator는 품질 게이트를 우회하지 않는다.

## 17. 상태 전이

작업 상태는 하나의 선형 값이 아니라 다음 직교 축으로 관리한다.

```text
phase
sourceStaleness
compositionDrift
qualityReceiptStatus
workspaceBaseVersion
workspaceTreeHash
```

`phase`는 `source-draft → source-approved → outline-draft → composition-approved → slides-draft → technically-valid → visually-reviewed → ready-to-ship`의 진행 지점만 나타낸다. 볼트 낡음은 phase를 자동으로 낮추지 않고, 구성 차이와 검토 영수증 유효성도 별도 축에서 계산한다. export는 workspace phase가 아니라 불변 버전의 기록이다.

전체 전이표와 불변식은 [`docs/state-model.md`](./docs/state-model.md)를 따른다.

## 18. MVP

### 포함

- WIQI 시작 노트 1개
- 명시적 임베드와 사용자가 선택한 직접 wikilink
- Markdown·이미지·PDF·HTML 원본 스냅샷
- HTML 모드
- 16:9 `presentation-html` 모드만 지원
- 디자인 프로필 1개 이상
- 구성본·HTML 장표·로컬 에셋 생성
- 덱 프로젝트와 불변 버전
- 낡음 감지
- 세 승인 게이트
- 네 품질 단계
- PDF·PNG 출고
- 고정된 slides-grab 기준점에 대한 contract test

### 제외

- 실시간 동기화
- 자동 병합
- Canvas 렌더
- image-native
- card-news
- Google Slides API
- 원격 협업 UI
- 버전 GC와 에셋 dedup
- PPTX 편집성 보장
- 볼트 전체 자동 자료 포함

MVP 자격 조건과 Google Slides·Figma·기존 PPTX 흐름으로의 이관 규칙은 [`docs/mvp-routing.md`](./docs/mvp-routing.md)를 따른다.

## 19. 설계 완료 조건

구현 계획으로 넘어가기 전에 다음이 모두 참이어야 한다.

- 제품 경계와 비목표가 분명하다.
- 도메인 용어가 `CONTEXT.md`에 정의되어 있다.
- 원본·구성본·프로젝트·검토 영수증의 최소 계약이 정해져 있다.
- 세 승인 게이트와 네 품질 단계가 정해져 있다.
- 재생성·버전·낡음 상태의 동작이 정해져 있다.
- 디자인 프로필과 레이아웃 확장 규칙이 정해져 있다.
- 정본과 배포물의 차이가 정해져 있다.
- 각 되돌리기 어려운 결정이 ADR에 기록되어 있다.
- 사용자에게 보이는 상태와 실패 행동이 [`docs/acceptance-criteria.md`](./docs/acceptance-criteria.md)에 정의되어 있다.

## 20. 의도적으로 미룬 결정

다음은 위 계약을 바꾸지 않고 구현 계획에서 선택할 수 있다.

- CLI 명령 이름과 UX
- 구현 언어와 패키지 구조
- AI 모델·제공자
- Markdown AST 라이브러리
- 버전 식별자 형식
- 기본 디자인 프로필의 시각 방향
- 자동 수정 루프의 최대 횟수
- Google Slides 연동 방식
- 자동 병합, 버전 GC와 에셋 dedup

최대 횟수·비용의 숫자는 미룰 수 있지만 자동 수정이 수렴하지 않을 때 정상 작업본을 보존하고 결함·시도 이력과 수동 선택지를 돌려주는 행동은 고정한다. 버전 GC를 미루더라도 버전별·프로젝트 전체 저장공간은 표시하고 자동 삭제하지 않는다.

## 21. ADR 색인

- `0001`: 덱 프로젝트와 불변 버전
- `0002`: 원본 범위와 출처 추적
- `0003`: 구성본에서 장표 작업본으로 기준 전환
- `0004`: HTML 정본과 계층형 산출물
- `0005`: 디자인 프로필과 레이아웃 문법
- `0006`: 세 인간 승인 게이트
- `0007`: 주장 유형별 출처 표시
- `0008`: 생성 주장의 근거 수준
- `0009`: 발표 시간·용도 기반 장수
- `0010`: 디렉터리 프로젝트와 manifest
- `0011`: 네 단계 품질 게이트
- `0012`: 검토 이미지와 기본 배포물의 동일성
- `0013`: 원본 새로고침과 재생성 경계
- `0014`: hash 기반 반출 승인과 주장 재검토
- `0015`: 직교 작업공간 상태
- `0016`: resolved 디자인 프로필
- `0017`: 불변 버전 원자적 출고
- `0018`: presentation HTML 전용 MVP
- `0019`: canonical hash와 composite 출고 권한
- `0020`: evidence 상대경로 mirror
- `0021`: atomic rename 후 부모 directory fsync

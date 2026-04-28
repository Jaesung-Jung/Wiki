# CUPERTINO.md

이 문서는 `aaaaalexis/obsidian-cupertino` 테마를 기준으로 Obsidian Wiki 문서를 작성할 때 참고할 테마 기능과 작성 패턴을 정리합니다.

테마 전용 클래스는 보통 노트의 YAML frontmatter `cssclasses`에 추가합니다.

```yaml
---
cssclasses:
  - wide
  - table-lines
  - row-hover
---
```

## Cupertino 테마 개요

Cupertino는 Apple 플랫폼 느낌의 간결한 Obsidian 테마입니다. 모바일 터치 환경, 낮은 시각적 소음, 정돈된 타이포그래피와 간격을 강점으로 하며, 플러그인 없이도 여러 문서 표현 기능을 제공합니다.

Cupertino는 Minimal 테마의 여러 filter/helper class를 지원합니다. 따라서 문서 작성 시 단순 Markdown을 유지하되, 필요한 곳에만 클래스와 이미지 필터를 붙여 읽기 경험을 개선합니다.

## 배너

노트 상단에 큰 대표 이미지를 넣을 때 사용합니다.

```markdown
![[cover.jpg|banner]]
```

- `banner`: 이미지를 노트 배너로 표시합니다.
- `banner-fade`: 배너 가장자리에 페이드 효과를 추가합니다. `banner`와 함께 사용합니다.
- `y0`, `y5`, ..., `y100`: 배너 이미지의 세로 초점을 조정합니다. `banner`와 함께 사용합니다.
- `banner-icon`: 콜아웃을 이용해 노트 아이콘으로 이모지나 글자를 표시합니다.
- `banner-title`: `banner-icon` 사용 시 인라인 제목을 아이콘 옆으로 이동합니다.

```markdown
![[cover.jpg|banner banner-fade y35]]

> [!banner-icon] W
```

## 문서 폭

긴 표, 이미지, 데이터베이스 뷰처럼 기본 문서 폭보다 넓은 공간이 필요한 노트에 사용합니다.

- `wide`: 노트 전체를 넓은 줄 폭으로 표시합니다.
- `max`: 노트 전체를 최대 줄 폭으로 표시합니다.
- `table-100`, `bases-100`, `img-100`: 표, Bases, 이미지를 패널 폭 100%로 확장합니다.
- `table-max`, `bases-max`, `img-max`: 표, Bases, 이미지를 최대 줄 폭으로 확장합니다.
- `table-wide`, `bases-wide`, `img-wide`: 표, Bases, 이미지를 wide 줄 폭으로 확장합니다.

사용 예:

```yaml
---
cssclasses:
  - wide
  - table-wide
  - img-wide
---
```

## 카드 레이아웃

Dataview 표나 목록을 카드형 갤러리처럼 보여줄 때 사용합니다. 인물, 책, 프로젝트, 자료 모음, 링크 컬렉션 문서에 적합합니다.

- `cards`: Dataview table을 카드 레이아웃으로 표시합니다.
- `list-cards`: 일반 bullet list를 카드 레이아웃으로 표시합니다.
- `cards-align-bottom`: 카드의 마지막 요소를 하단 정렬합니다.
- `cards-cover`: 카드 이미지를 지정 영역에 꽉 차게 표시합니다.
- `cards-16-9`, `cards-1-1`, `cards-2-1`, `cards-2-3`: 카드 이미지 비율을 지정합니다.
- `cards-cols-1`부터 `cards-cols-8`: 카드 열 개수를 강제로 지정합니다.

```yaml
---
cssclasses:
  - cards
  - cards-cover
  - cards-16-9
  - cards-cols-3
---
```

## 임베드

다른 노트를 현재 노트 안에 넣을 때 시각적 강조를 줄이거나 제목을 숨길 수 있습니다.

- `embed-strict`: 임베드 배경을 제거합니다.
- `embed-hide-title`: 임베드된 파일 제목을 숨깁니다.

```yaml
---
cssclasses:
  - embed-strict
  - embed-hide-title
---
```

## 이미지 필터

이미지 링크 끝에 해시 필터를 붙입니다.

```markdown
![[diagram.png#invert]]
![[portrait.jpg#circle]]
```

- `#blend`: 이미지를 배경과 자연스럽게 섞습니다.
- `#invert`: 다크 모드에서 이미지를 반전합니다. 밝은 배경의 차트나 필기 이미지에 적합합니다.
- `#invertW`: 라이트 모드에서 이미지를 반전합니다. 어두운 배경의 차트나 필기 이미지에 적합합니다.
- `#circle`: 이미지를 원형으로 자릅니다.
- `#outline`: 이미지 주변에 외곽선을 추가합니다.
- `#interface`: 이미지 뒤에 그림자를 추가합니다. UI 스크린샷에 적합합니다.

## 이미지 그리드

여러 이미지를 연속으로 보여주는 문서에는 `img-grid` 클래스를 사용합니다.

```yaml
---
cssclasses:
  - img-grid
---
```

```markdown
![[image-1.jpg]]
![[image-2.jpg]]
![[image-3.jpg]]
```

## 표 스타일

표 중심 문서에는 아래 클래스를 조합합니다.

- `table-nowrap`: 표 셀 줄바꿈을 막습니다.
- `table-wrap`: 표 셀 줄바꿈을 강제합니다.
- `table-center`: 줄 폭보다 작은 표를 가운데 정렬합니다.
- `table-numbers`: 행 번호를 추가합니다.
- `table-tabular`: 숫자를 표 형식 고정폭으로 표시합니다.
- `table-small`: 표 글자를 작게 표시합니다.
- `table-tiny`: 표 글자를 더 작게 표시합니다.
- `table-lines`: 모든 표 셀에 테두리를 추가합니다.
- `row-lines`: 행 사이에 선을 추가합니다.
- `col-lines`: 열 사이에 선을 추가합니다.
- `row-alt`: 교차 행 배경을 추가합니다.
- `col-alt`: 교차 열 배경을 추가합니다.
- `row-hover`: 마우스 hover 시 행을 강조합니다.
- `bases-row-alt`: Bases table view의 교차 행 배경을 추가합니다.
- `bases-col-alt`: Bases table view의 교차 열 배경을 추가합니다.

추천 조합:

```yaml
---
cssclasses:
  - table-wide
  - table-small
  - table-lines
  - row-alt
  - row-hover
---
```

## 대체 체크박스

작업 목록에는 기본 체크박스 외에 의미가 있는 상태 문자를 사용할 수 있습니다.

```markdown
- [ ] 할 일
- [/] 진행 중
- [x] 완료
- [-] 취소
- [>] 전달됨
- [<] 일정 잡힘
- [?] 질문
- [!] 중요
- [*] 별표
- ["] 인용
- [l] 위치
- [b] 북마크
- [i] 정보
- [S] 저축
- [I] 아이디어
- [p] 장점
- [c] 단점
- [f] 긴급
- [k] 핵심
- [w] 성공
- [u] 상승
- [d] 하락
- [+] 추가
- [B] 브레인스토밍
- [a] 알람
- [n] 노트
- [R] 리뷰
- [t] 시간
- [P] 전화
- [L] 좋아함
```

## 작성 패턴

### 개념 문서

개념 설명 위주의 문서는 폭을 넓히지 말고 기본 폭을 유지합니다. 수식, 도표, 비교 표가 많을 때만 `wide`, `table-wide`, `img-wide`를 추가합니다.

### 인덱스와 목록 문서

자료 목록, 프로젝트 목록, 북마크 모음은 `list-cards` 또는 `cards`를 검토합니다. 카드가 많으면 `cards-cols-3` 또는 `cards-cols-4`처럼 열 개수를 지정합니다.

### 시각 자료 문서

스크린샷은 `#interface`, 인물 사진은 `#circle`, 다크 모드에서 보기 어려운 차트는 `#invert`를 우선 검토합니다. 여러 이미지를 갤러리처럼 나열하면 `img-grid`를 사용합니다.

### 데이터 문서

표가 핵심인 문서는 `table-small`, `table-lines`, `row-alt`, `row-hover`를 기본 후보로 검토합니다. 행과 열이 많은 표는 `table-nowrap`와 `table-100`을 함께 사용할 수 있습니다.

## 주의 사항

- 테마 기능을 과도하게 쓰지 않습니다. 내용 이해에 도움이 될 때만 추가합니다.
- `cssclasses`는 노트 전체에 적용되므로, 한 문서에 너무 많은 클래스를 넣지 않습니다.
- 이미지 필터는 개별 이미지 링크에 붙이고, 표/카드/폭 관련 기능은 frontmatter `cssclasses`에 넣습니다.
- Dataview 또는 Bases가 필요한 예시는 해당 플러그인/기능 사용 가능 여부를 확인한 뒤 작성합니다.
- Obsidian에서 보기 좋은 문서가 목표이므로 GitHub Markdown 렌더링과 완전히 같을 필요는 없습니다.

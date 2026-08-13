# notion-template

커리큘럼을 노션(Notion) 학습 페이지로 바꾸는 Claude 스킬.

결과물의 기준은 요약 메모가 아니라 **그것만 읽고 따라 하면 학습이 완결되는 독립 교재**다.
각 페이지는 한 줄 요약 → 개념 → 함정 → 실습 → 스스로 확인 → 내 메모 구조를 따른다.

## 두 가지 모드

| | 커리큘럼 모드 | 단일 개념 모드 |
|---|---|---|
| 대상 | 과목 전체 (여러 날/챕터, 강의, 책) | 개념 하나~몇 개 |
| 구조 | 노션 데이터베이스 + 교시별 페이지 | 일반 페이지 1~5개 |
| 절차 | 커리큘럼 파싱 → 방향 질문 → DB 세팅 → 골조 생성 → Day 단위로 본문 채움 | 위치 확인 → 범위 설계 → 작성 |

## 설계 원칙

1. **필연의 연쇄로 쓴다** — 각 개념은 앞 단계에서 부딪힌 문제의 답으로 등장한다.
2. **함정을 가르친다** — 공식 문서에 없어도 실무에서 반드시 걸리는 실수를 경고 콜아웃으로 담는다.
3. **손을 움직이게 한다** — 복붙 가능한 명령과 체크리스트, 일부러 실패를 재현하는 실험을 넣는다.
4. **쓴 다음 다시 읽는다** — 페이지를 만든 뒤 `notion-fetch`로 재조회해 렌더링 손상을 확인한다.
   노션의 손상 대부분은 도구가 성공을 반환한 뒤에만 드러나기 때문이다.

## 구성

```
SKILL.md                        스킬 본문 — 모드 판단, 워크플로우, 안전 규칙
references/page-template.md     페이지 구조, 콜아웃 색상 규약, 노션 문법 함정
references/curriculum-mode.md   커리큘럼 모드 상세 절차, DB 스키마
```

## 요구사항

- Notion MCP 서버 (`notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`)
- 웹 문서 조회 도구 — 기술 문법·기본값을 공식 문서로 검증하는 데 쓴다

## 설치

Claude Code 사용자 스킬 디렉터리에 넣는다.

```bash
git clone https://github.com/kjbddo/notion-template-skill.git ~/.claude/skills/notion-template
```

## 사용

`notion-template` 을 직접 언급해 호출한다. "정리해줘" 같은 표현만으로는 실행되지 않는다.

```
/notion-template Docker 커리큘럼을 노션 DB로 정리
```

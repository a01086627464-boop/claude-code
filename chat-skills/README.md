# Superpowers 스킬 — 일반 Claude 채팅용

[obra/superpowers](https://github.com/obra/superpowers)의 스킬을 Claude Code가 아닌 일반 Claude 채팅(claude.ai 웹·앱)에서 쓸 수 있게 고친 버전입니다. 원본은 `.claude/skills/`에 그대로 있습니다.

## 업로드 방법

1. `dist/` 폴더에서 원하는 스킬의 zip 파일을 받습니다. 하나의 zip이 하나의 스킬입니다.
   - `superpowers-chat-skills-all.zip`은 10개 zip을 한 번에 받기 위한 묶음입니다. 업로드하기 전에 압축을 풀어 안의 zip을 하나씩 올리세요.
2. claude.ai 설정에서 Skills를 관리하는 곳(보통 Capabilities 쪽)으로 갑니다.
3. zip을 업로드하고 스킬을 켭니다.
4. 대화 내용이 스킬 설명과 맞으면 Claude가 그 스킬을 불러 씁니다. "brainstorming 스킬로 같이 생각해 보자"처럼 직접 요청해도 됩니다.

메뉴 이름과 위치는 바뀔 수 있습니다. 플랜이나 조직 설정에 따라 스킬 업로드가 막혀 있을 수 있습니다.

## 포함된 스킬 (10개)

| 스킬 | 언제 쓰나 |
|------|-----------|
| using-superpowers | 모든 대화의 시작. 나머지 스킬을 언제 쓸지 안내합니다. 먼저 올리는 것을 권합니다. |
| brainstorming | 기능, 문서, 행사, 사업 아이디어 등 무언가를 새로 만들기 전 |
| writing-plans | 설계가 정해진 뒤, 단계별 실행 계획 작성 |
| executing-plans | 작성한 계획을 대화 안에서 하나씩 실행 |
| test-driven-development | 코드를 작성할 때 테스트를 먼저 |
| systematic-debugging | 버그, 오류 메시지, 예상과 다른 동작을 만났을 때 |
| verification-before-completion | "완료됐다"고 말하기 전에 실제로 확인 |
| requesting-code-review | 완성된 코드를 요구사항에 비추어 검토 |
| receiving-code-review | 받은 코드 리뷰 의견에 대응 |
| writing-skills | 새 스킬을 만들거나 고칠 때 |

## 채팅용으로 바꾼 점

- **서브에이전트 대신 별도 검토 단계:** 원본이 새 에이전트에게 맡기던 검토(brainstorming의 빌더 체크, 코드 리뷰, 최종 리뷰)는 Claude가 따로 표시한 단계에서 직접 합니다. 자기 검토라는 점은 사용자에게 밝힙니다. 더 독립적인 검토가 필요하면 새 대화에 붙여 넣을 프롬프트를 줍니다.
- **git과 파일 경로 대신 파일·블록 전달:** 설계 문서와 계획은 파일(파일 생성이 가능할 때)이나 복사할 수 있는 블록으로 줍니다. 커밋 단계는 사용자가 git을 쓸 때만 해당합니다.
- **코드를 실행할 수 없을 때:** 결과를 지어내지 않습니다. "실행하지 못함"이라고 밝히고, 실행할 명령과 기대 결과를 줍니다.
- **진행 기록:** executing-plans는 헬퍼 스크립트와 git 대신, 답변에 진행 체크리스트와 결정 사항(Ruling)을 남기는 방식으로 다시 썼습니다.
- **brainstorming의 시각 자료:** 브라우저 서버 대신 아티팩트나 파일로 목업을 보여 줍니다.
- `superpowers:` 접두어를 빼고 스킬 이름만으로 서로를 가리키게 했습니다.

## 뺀 스킬 (5개)

일반 채팅에는 없는 기능이 꼭 필요해서 제외했습니다. Claude Code에서는 계속 쓸 수 있습니다.

- `subagent-driven-development`, `dispatching-parallel-agents`: 서브에이전트가 필요합니다.
- `using-git-worktrees`, `finishing-a-development-branch`: git 저장소 작업이 전제입니다.
- `diagnosing-superpowers`: 로컬 세션 기록 파일을 읽어야 합니다.

## 라이선스

원본은 Jesse Vincent의 MIT 라이선스입니다. 각 스킬 폴더에 `LICENSE`를 넣어 두었습니다.

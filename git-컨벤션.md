## title 및 emoji

<html>
<body>
<!--StartFragment-->

| title                                           | emoji | readme                       | 설명              | 예시                                                                |
| ----------------------------------------------- | ----- | ---------------------------- | --------------- | ----------------------------------------------------------------- |
| init                                            | 🎉    | tada                         | 프로젝트 시작         | 프로젝트 시작                                                           |
| feat: 새로운 기능 추가                                 | ✨     | sparkles                     | 새 기능            | 기능 추가 완료(이 커밋까지 하는 순간 기능 구현 완료)                                   |
|                                                 | 🔨    | hammer                       | 개발 스크립트 추가/수정   | 기능 추가된 거는 아닌데, 기능 추가를 위한 코드가 추가됐을 때?(기능 완료 전) .kt 코드가 바뀐 것. 로직 추가 |
| design: UI 수정                                   | 💄    | lipstick                     | UI/스타일 파일 추가/수정 | 리소스 추가, 애니메이션 추가                                                  |
| fix: 버그 수정                                      | 🐛    |  | 버그 수정           | ex. Test 코드 실행 도중 발생한 오류 수정                                       |
| docs: 문서 수정                                     | 📝    | memo                         | 문서 추가 / 수정      | README.md 수정                                                      |
| refactor: 프로덕션 코드 리팩터링                          | ♻️    | recycle                      | 코드 리팩토링         | 이름 변경 등                                                           |
| test: 테스트 추가, 테스트 코드 리팩터링, 프로덕션 코드 변경 없음        | ✅     | white_check_mark             | 테스트 추가/수정       | 테스트 코드 추가하거나 수정                                                   |
| chore: 빌드 테스크 업데이트, 패키지 매니저 환경설정, 프로덕션 코드 변경 없음 | 🔧    | wrench                       | 구성 파일 변경        | build.gralde, Manifest 수정                                         |

<!--EndFragment-->

</body>
</html>

## commit 메시지

title: What

(body) (선택 사항) What : 커밋 안에서 어떤 작업을 구체적으로 설명한다.

(footer) #이슈번호

### 작성 예시

> :lipstick: design: 로그인 화면 ui 리소스 추가
> 
> - 회원가입 버튼 추가
> - 로그인 버튼 추가
> 
> Issue #123

## git branch 전략

> 해당 [링크](https://techblog.woowahan.com/2553/)의 깃 플로우 전략을 바탕으로 진행합니다.

### repository 구성

- 현재 작성된 문서의 repository를 upstream으로 두고, 각자 fork합니다.
- 각자 fork된 repository를 로컬로 clone 하여 작업을 진행합니다.

### 브랜치

- main : 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치

### 브랜치 네이밍 컨벤션

- feature 브랜치
  - feature/epic
- 작업 브랜치
  - 자유롭게 ('-'(하이픈)으로 구분자 사용) ex. invite-promise

### 칸반 보드

주차 별 스프린트 계획 시 backlog를 작성합니다.(이슈 작성)
각 보드에 들어가는 내용은 다음과 같습니다.

- BackLog : 이번 주 할 모든 이슈(주차 시작 시에 작성) <- 이슈
- Ready : 이슈에서 설계 <- 이슈
- In progress : 직접 개발하고 있는 상태 <- 이슈
- In Review : PR 올리고 review 기다리는 상태 <- PR
- Done : PR이 완료되어 merge된 상태 혹은 close된 상태 <- 이슈, PR

### 작업 방식

1. upstream/feature/user 브랜치를 생성합니다.(feature 브랜치는 epic을 기반으로 합니다.)
2. feature/user에서 작업 브랜치를 생성합니다.
3. 생성한 브랜치들을 로컬로 가져온 후 로컬에서 작업을 진행합니다.
4. 만약 커밋이 불필요하게 어려 개로 나뉘어져 있다면 squash를 합니다. (선택 사항)
5. 해당 작업 브랜치에서 작업한 내용을 커밋한 뒤 완료되면, 브랜치를 머지하지 않고 PR대기로 상태를 변경합니다.
6. 작업 브랜치를 upstream/feature-user에 rebase합니다.
7. 작업 브랜치의 모든 작업이 완료되면 자신의 origin 작업 branch 에 push 합니다.
8. 작업한 내용을 upstream의 feature 브랜치로 PR를 올립니다.
9. 리뷰가 끝나고 approve를 받으면 feature branch로 Merge 후(⚠️Rebase 아님) 작업 상태를 '완료'로 변경합니다.
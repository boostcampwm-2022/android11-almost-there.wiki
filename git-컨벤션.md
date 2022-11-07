# Git 컨벤션
## title 및 emoji
<html>
<body>
<!--StartFragment-->

title | emoji | 설명 | 예시
-- | -- | -- | --
init | 🎉 | 프로젝트 시작 | 프로젝트 시작
feat: 새로운 기능 추가 | ✨ | 새 기능 | 기능 추가 완료(이 커밋까지 하는 순간 기능 구현 완료)
  | 🔨 | 개발 스크립트 추가/수정 | 기능 추가된 거는 아닌데, 기능 추가를 위한 코드가 추가됐을 때?(기능 완료 전) .kt 코드가 바뀐 것. 로직 추가
design: UI 수정 | 💄 | UI/스타일 파일 추가/수정 | 리소스 추가, 애니메이션 추가
fix: 버그 수정 | 🐛 | 버그 수정 | ex. Test 코드 실행 도중 발생한 오류 수정
docs: 문서 수정 | 📝 | 문서 추가 / 수정 | README.md 수정
refactor: 프로덕션 코드 리팩터링 | ♻️ | 코드 리팩토링 | 이름 변경 등
test: 테스트 추가, 테스트 코드 리팩터링, 프로덕션 코드 변경 없음 | ✅ | 테스트 추가/수정 | 테스트 코드 추가하거나 수정
chore: 빌드 테스크 업데이트, 패키지 매니저 환경설정, 프로덕션 코드 변경 없음 | 🔧 | 구성 파일 변경 | build.gralde, Manifest 수정


<!--EndFragment-->
</body>
</html>

## commit 메시지
title: What

(body) (선택 사항) What : 커밋 안에서 어떤 작업을 구체적으로 설명한다.

(footer) (선택 사항) Jira ID (링크 달림)

### 작성 예시

> :lipstick: design: 로그인 화면 ui 리소스 추가
> 
> - 회원가입 버튼 추가
> - 로그인 버튼 추가
> 
> JIRA-12-feature

















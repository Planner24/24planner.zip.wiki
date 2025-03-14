> ### Git/GitHub 규칙

1. 커밋 컨벤션
    - Git Hooks(Husky)을 활용해서 Jira 이슈 ID를 추가한다.
    - 커밋 시작이 영문인 경우, 첫 글자는 대문자로 작성한다.
    - 커밋 메세지 규칙: **`[이슈ID] 타입: 개발내용`**
        - feat: 새로운 기능 추가
        - fix: 버그 수정
        - docs: 문서 수정
        - style: 디자인 변경
        - refactor: 코드 리팩토링
        - test: 테스트 코드
        - chore: 빌드, 설정 변경
2. 브랜치 전략
	- main 브랜치는 항상 배포할 수 있는 상태를 유지하며, 직접 커밋하지 않는다.
	- GitHub 브랜치와 이슈는 연동하여 함께 관리하며, 반드시 Jira로 브랜치를 생성한다.
	- 브랜치 이름 규칙: `feature/이슈ID-개발내용`
		- 브랜치 이름은 영어로 작성한다. ex) feature/P24-1-husky-setting
3. Pull Request 규칙
	- PR 제목 규칙: `[이슈ID] 타입: 이슈 제목`
		- ex) `[P24-1]chore: Husky & Github 설정`
	- PR 내용 규칙
		- 관련 Jira 이슈에 이슈ID만 작성하기
	- PR 시 추가로 지정할 사항
		- reviewers: 팀원 전체에게 요청하기
		- assignees: 본인 할당하기
		- label: 추가하기 (없는 경우 생성)

4. Merge 규칙
	- 반드시 1명 이상의 review를 받은 후 merge할 수 있도록 제한한다.
	- 커밋이 1개인 경우, PR 제목이 커밋으로 자동으로 변경되므로 PR 요청자가 작성한 제목으로 변경해준다.

> ### Jira 규칙

1. 개발 프로세스는 Jira 이슈 생성을 통해 시작한다.
2. GitHub 브랜치와 Jira 이슈를 연동하여 함께 관리한다.
3. 이슈 이름 규칙
	- 프론트엔드는 `FE`, 백엔드는 `BE`로 요약하여 작성한다. 
		- ex) `[FE] 프로젝트 초기 설정`
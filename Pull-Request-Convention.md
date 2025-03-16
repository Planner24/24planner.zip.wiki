1. PR 제목 규칙: `[이슈ID] 타입: 이슈 제목`
	- ex) `[P24-1]chore: Husky & Github 설정`

2. PR 내용 규칙
	- 관련 Jira 이슈에 이슈ID만 작성하기
	- PR 시 추가로 지정할 사항

		 - reviewers: 팀원 전체에게 요청하기
		 - assignees: 본인 할당하기
		 - label: 추가하기 (없는 경우 생성)

> ### Merge 규칙

1. 반드시 1명 이상의 review를 받은 후 merge할 수 있도록 제한한다.
2. 커밋이 1개인 경우 PR 제목이 커밋으로 자동으로 변경되므로, merge 시 PR 요청자가 작성한 제목으로 변경한다.
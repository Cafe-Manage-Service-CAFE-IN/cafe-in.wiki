## Commit Message Form

### [emoji type] Description #IssueNum

- 커밋 메세지는 한국어로 짧고 직관적으로 작성하기
- 커밋 메세지 뒤에 이슈넘버를 붙여 추적하기 좋도록 하기
- 자세한 사항은 깃 이슈에 작성하기

## Commit Convention with Git-moi
|Emoji|Commit Type|Situation|sample|
|---|---|---|---|
|🎉 `:tada:`|init|가장 첫 커밋 / 브랜치 첫 커밋|[🎉 init]|
|✨ `:sparkles:`|feat|새로운 기능, UI 등|[✨ feat]|
|🍱 `:bento:`|assets| assets 파일 추가 및 수정|[🍱 assets]|
|🐛 `:bug:`|fix or bug|버그 수정/리포트|[🐛 bug]|
|📝 `:memo:`|docs|문서화|[📝 docs]|
|🎨 `:art:`|style|컴포넌트 스타일 및 테마 변경 등 수정 사항 + 마크업 변경| [🎨 style]|
|⚡ `:zap:️`|code review|코드 리뷰 수용|[⚡ code review]|
|🔨 `:hammer:`|refactor|구조 변경, 리팩토링|[🔨 refactor]|
|✅ `:white_check_mark:`|test|테스트 코드 작성 및 수정|[✅ test]|
|⏪ | revert | 이전 작업 취소|[⏪ revert]|
|🔥 `:fire:`|remove or edit|파일 삭제 및 수정|[🔥 remove / edit]|
|⚙️ `:gear:`|chore|화면 및 로직의 변화가 없는 작업(기능상 변화 X ex. 파일 구조나 위치 변경)|[⚙️ chore]|
|🔧 `:wrench:`|setting|Eslint, dependency, config 파일 등의 수정 사항|[🔧 setting ]|
|🔀 `:twisted_rightwards_arrows:` |merge| 브랜치 병합 |[🔀 merge]


- [🔥 remove / edit] -> [⚙️ chore]로 통일해서 사용해도 됨.

- [🔀 merge] -> 브랜치 병합 시 커밋 메세지 예시 "develop(public) <- develop(yujin)"

<br>

### 아래 이미지 클릭하여 Gitmoji Extension 설치하러 가기

<a href="https://marketplace.visualstudio.com/items?itemName=seatonjiang.gitmoji-vscode"> 
<img width="500" alt="스크린샷 2023-03-10 오전 2 26 17" src="https://user-images.githubusercontent.com/33420714/224107031-392e0d9b-5929-4a8e-a082-2d353c1996b4.png">
</a>

<p> 해당 익스텐션을 설치하면 source control에서 쉽게 깃모지를 사용할 수 있습니다. </p>
<img width="500" alt="스크린샷 2023-03-10 오전 2 29 06" src="https://user-images.githubusercontent.com/33420714/224107828-ca680e58-1f63-4562-9589-359cd1b2f629.png">
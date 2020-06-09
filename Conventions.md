## 1. Git Convention

- `Commit Message` is written in English, and `Issue / Pull Request / Wiki` is written in both English and Korean.

### 1.1. Commit Message

- Write it down in the form of **an instruction statement**.
- Omit an article.
- Use only the following verbs as much as possible
  - `Fix` : Use if incorrect behavior has been corrected.
  - `Add` : Use when there are additional codes or tests, examples, documents, etc.
  - `Remove` : Use when a code is deleted.
  - `Refactor` : Use when there is a front correction.
- For other messages, refer to the [English dictionary for commit message](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html).

### 1.2. Issue / Pull Request

- `Issue` should focus on **Troubleshooting**. (ex. conflict)
- `PR` should focus on **Solution**. (ex. Subfile generation)
- `Reviewer Approved` PR is merged by the author.

### 1.3. Code Review

- Code that has not been reviewed cannot be merged to master.
- Four code reviews are required per each PR. (So, basically all people other than who wrote the code)

### 1.4. Kanban Board

All project progress is managed by the Kanban board.

- `To do` : New Issue.
- `In Progress` : Issue resolution in progress. (writing code, etc.)
  - The issue card, which started resolution work, moves directly here and shares the work status with the team members.
- `Review In Progress` : PR application and waiting.
- `Reviewer Approved` : Reviewer Approved and waiting Merge.
- `Done` : Merge completed and issues resolved

### 1.5. Branch

- Set the Branch name to `Function/42login`. (ex. `reademe/taelee`)
- It starts with a lowercase letter.
<br>

## 2. Code Convention
  - (To be discussed)
<br>
<br>

---

## 1. Git Convention

- `Commit Message`는 영문으로, `Issue / Pull Request / Wiki`는 영문과 한글을 병기한다.

### 1.1. Commit Message

- 명령문 형식으로 적는다.
- 관사는 생략한다.
- 되도록 다음 동사만 사용한다.
  - `Fix` : 올바르지 않은 동작을 고친 경우에 사용한다.
  - `Add` : 코드나 테스트, 예제, 문서 등의 추가가 있을 때 사용한다.
  - `Remove` : 코드의 삭제가 있을 때 사용한다.
  - `Refactor` : 전면 수정이 있을 때 사용한다.
- 이것 외 메세지는 [commit message 영어사전](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)을 참고하여 작성한다.

### 1.2. Issue / Pull Request

- 이슈는 **문제점** 위주로 제목을 작성한다. (ex. 충돌 발생)
- PR은 **해결방안** 위주로 제목을 작성한다. (ex. 서브파일 생성)
- `Reviewer Approved` 된 PR은 작성자가 merge 한다. 

### 1.3. Code Review

- 리뷰를 받지 않은 코드는 master에 merge 할 수 없다.
- 코드리뷰는 4명에게 받는 것을 원칙으로 한다.

### 1.4. Kanban Board

모든 프로젝트 진행 상황은 칸반보드로 관리한다.

- `To do` : 신규 이슈
- `In Progress` : 이슈 해결 진행 중
  - 작업을 시작한 이슈 카드는 이곳으로 직접 옮겨 작업현황을 팀원들과 공유한다.
- `Review In Progress` : PR 신청 및 대기중
- `Reviewer Approved` : 리뷰어 승인 및 merge 대기중
- `Done` : merge 완료 및 이슈 해결

### 1.5. Branch

- 브랜치 이름은 `기능/42login` 으로 설정한다. (ex. `reademe/taelee`)
- 소문자로 시작한다.
<br>

## 2. Code Convention
  - (작성 예정)
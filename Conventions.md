## 1. Git Convention

`Commit Message`는 영문으로, `Issue / Pull Request / Wiki`는 영문과 한글을 병기한다.

#### 1.1. Commit Message

- 명령문 형식으로 적는다.
- 관사는 생략한다.
- 되도록 다음 동사만 사용한다.
  - `Fix` : 올바르지 않은 동작을 고친 경우에 사용한다.
  - `Add` : 코드나 테스트, 예제, 문서 등의 추가가 있을 때 사용한다.
  - `Remove` : 코드의 삭제가 있을 때 사용한다.
  - `Refactor` : 전면 수정이 있을 때 사용한다.
- 이것 외 메세지는 [commit message 영어사전](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)을 참고하여 작성한다.

#### 1.2. Issue / Pull Request

- 이슈는 **문제점** 위주로 제목을 작성한다. (ex. 충돌 발생)
- PR은 **해결방안** 위주로 제목을 작성한다. (ex. 서브파일 생성)
- 당일 작업사항은 당일에 PR한다.
- `Reviewer Approved` 된 PR은 작성자가 merger 한다. 
- merge 된 branch는 자동으로 

#### 1.3. Code Review

- 코드리뷰는 세 명 이상에게 받는 것을 원칙으로 한다.
- 리뷰를 받지 않은 코드는 master에 merge 할 수 없다.

#### 1.4. Kanban Board

모든 프로젝트 진행 상황은 칸반보드로 관리한다.

- `To do` : 신규 이슈
- `In Progress` : 이슈 해결 진행 중
  - 작업을 시작한 이슈 카드는 이곳으로 직접 옮겨 작업현황을 팀원들과 공유한다.
- `Review In Progress` : PR 신청 및 대기중
- `Reviewer Approved` : 리뷰어 승인 및 merge 대기중
- `Done` : merge 완료 및 이슈 해결



## 2. Code Convention
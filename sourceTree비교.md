1. uncommited 된 소스 되돌리기
  - sourceTree : discard
  - git cli  : git co 파일명

2. commited 된 소스 되돌리기
 - sourceTree : reset
 - git cli : git reset --옵션 


3. commited 된 소스에서 버전이력은 그대로 관리하면서 이전 상태로 돌아가고 싶을떄

- sourceTree : Reverse commit
- git cli : git revert <되돌릴커밋>


4. 충돌 ( if new brach의 내용을 master로 병합할려고 할때 ) 
- sourceTree : 소스수정후 -> master branch이동후 new branch 우클릭- > Resolve Conflict -> Mark Resolved
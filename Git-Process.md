## Git Process

* **git pull (개발 전에 무조건!!)**
* git checkout -b branchName
* 작업 진행
* git push
* pr 작성 후 승인 시 깃헙에서 merge
* git checkout develop
* git pull
* git branch -D branchName


### 01-14 (금) 이전 Commit들이 계속 딸려오는 문제 해결

한가지 이유는 remote의 develop/origin과 로컬에서의 develop이 달라서 생기는 문제였습니다.

로컬 develop 삭제하기
> git branch -D develop (기존 local develop 삭제)  
> git pull origin develop (remote develop 가져오기)  
> git checkout develop

로컬 터미널에선 merge할 일이 없습니다  
특히 로컬 develop에선 절대 merge하시면 안됩니다  
# [Git-flow](http://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)


### Repositories 구조

- upstream (Upstream Repository) : 프로젝트 remote
- origin (Origin Repository) : upstream을 fork한 레포

![image](https://user-images.githubusercontent.com/40619551/68527652-9450f780-032c-11ea-81ee-b2fa6fd2914f.png)



### 브랜치 종류

- master : 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치
- release : 이번 출시 버전을 준비하는 브랜치
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치

![image](https://user-images.githubusercontent.com/40619551/68527668-dbd78380-032c-11ea-9903-4422cc19b0e6.png)

### Youngstargram 브랜치 전략

- local의 develop 브랜치에서 feature 브랜치를 새로 만든다.
- feature 브랜치에서 기능 구현을 완료하면 local의 develop 브랜치로 `--no-ff`옵션으로 merge한다.
- local의 develop 브랜치에서 origin의 develop 브랜치로 push한다.
- origin:develop에서 upstream:develop로 PR을 보낸다.
- 다시 local의 develop 브랜치에서 새로 feature 브랜치를 만들어 작업을 진행한다.

---

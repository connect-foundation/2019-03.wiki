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

깃 워크플로우 정리

- 메인 브랜치들

메인 브랜치는 마스터와 디벨롭브랜치 두 개가 존재 이 두 브랜치는 안 없어질 애들
마스터의 헤드는 항상 production-ready 상태를 의미한다.

디벨롭 브랜치의 헤드는 항상 다음 릴리즈를 위해서 마지막으로 전달된 개발 변경사항을 의미한다.

디벨론 브랜치에있는 소스코드가 안정된 지점에 이르고 릴리즈될 준비가 되었다면 모든 변경사항은 마스터 브랜치로 머지되어야하고 릴리즈 넘버가 태그되어야 한다.
어떻게 진행되는지는 추후 더 알아보자

그러므로 모든 변경사항들이 마스터에 머지될 때, 이것은 definition에 의한 새로운 상품 릴리즈이다.(??definition이 뭐지?)

- 서포팅 브랜치들

마스터와 디벨롭같은 메인브랜치들과 함께 개발 모델은 다양한 서포팅 브랜치들을 사용한다 팀 멤버들이 함께 개발하고 기능을 추적하고 상품 릴리즈를 준비하고 상품의 문제를 신속하게 고치기 위해
메인 브랜치와 달리 이 브랜치들은 항상 제한된 라이프타임(영원하지 않고 맡은바를 마치면 없어진다는 이야기 같음)을 가진다 결국에는 없어질 것이기 때문에

우리가 쓸 다양한 브랜치들은 아마 1. feature branches, 2. Release branches, 3. Hotfix branches 들이다.

각각의 브랜치들은 구체적인 목적을 가지고 있고 어느 브랜치에서 비롯되었고 어느 브랜치에 머지되어야 하는지 엄격한 룰을 가지고 있다.

이 브랜치들이 기술적 관점에서 특별하다는 것은 절대 아니다. 브랜치의 타입은 어떻게 쓰이냐에 따라 범주화 된다. 물론 그것들은 오래되고 평범한 깃의 브랜치들일 뿐이다.

- 피쳐 브랜치

디벨롭 브랜치로부터 분리되어야함
디벨롭 브랜치로 머지되어야함
브랜치의 네이밍 컨벤션 : 마스터 디벨롭 릴리즈-* 또는 핫픽스-*이것들 빼고 다됨

피쳐 브랜치(간혹 토픽 브랜치라고도 불림) 미래에 릴리즈를 하기위해 새로운 기능을 만들 때 사용한다. 
기능 개발을 시작할 때 언제 이 브랜치가 통합될지는 잘 모를 수 있다. 미래의 출시를 위해서나 또는 기능이 버려질 때 언제든지 머지 될 수 있다.

피쳐 브랜치는 일반적으로 origin에는 없고 개발 레포에만 존재한다. 

피쳐 브랜치 만드는법

새로운 피쳐 개발을 시작할때 디벨롭 브랜치에서 브랜치를 분리한다.
$ git checkout -b myfeature develop
Switched to a new branch "myfeature"

개발끝난 피쳐브랜치 통합하는법 

개발이 끝난 기능은 다가올 릴리즈를 위해서 디벨롭 브랜치에 머지되어야한다.
$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff myfeature
Updating ea1b82a..05e9557
(Summary of changes)
$ git branch -d myfeature
Deleted branch myfeature (was 05e9557).
$ git push origin develop

--no-ff 플래그를 쓰는 이유는 패스트 포워드로 동작할 수 있더라도 머지할 때 새로운 커밋 객체를 만들기 위함이다. 이는 피쳐 브랜치가 존재했다는 정보를 잃지 않게 해주고 추가된 피쳐의 모든 커밋을 모아준다.(?)
이 둘의 차이를 그림으로 비교하고싶으면 원글의 그림을 참고

그림 중 후자의 경우 깃 히스토리에서 어떤 커밋 객체가 피쳐를 구현했는지 볼 수 없다. - 당신은 모든 로그 메세지를 읽어야만 할 것이다. 기능 전체를 되돌리고 싶을때 후자의 경우 머리가 아프다 전자의 경우 쉽게 해결할 수 있는 반면에.
그렇다, 전자는 몇 개의 비어있는(쓸모없는) 커밋 객체를 생성하겠지만 그로 인해 얻는 것이 더 크다.

릴리즈 브랜치

디벨롭 브랜치로부터 분리되어야함
디벨롭 브랜치 그리고 마스터로 머지되어야함
브랜치의 네이밍 컨벤션 : release-*

릴리즈 브랜치는 새로운 상품 릴리즈의 준비를 돕는다. 마지막까지 세부사항들을 확인한다.
게다가 사소한 버그를 고치고 릴리즈를 위한 준비하도록한다. 이러한 일들을 릴리즈 브랜치에서 함으로써 디벨롭 브랜치는 다음 큰 릴리즈를위해 기능을 받아들이기에 명확하다.

디벨롭에서 릴리즈 브랜치가 분리되는 순간은 새로운 릴리즈를 위한 요구사항들이 (거의) 개발되어 반영되었을 때이다.
최소한 릴리즈를 위한 기능들은 디벨롭 브랜치에 머지되어있어야한다 이 순간에. 모든 피처들이 다가올 릴리즈를 목표로 하고 있지는 않을 수 있다 - 그것들은 릴리즈 브랜치가 갈라져 나올 때 까지 기다려야한다.

다가오는 릴리즈의 버전 넘버가 정해졌을 때 릴리즈 브랜치가 시작되는 시점이다 - not any earlier(더 일찍?). 그때까지는 디벨롭 브랜치가 다음 릴리즈의 요구사항을 반영하고있다. 하지만 이는 릴리즈 브랜치가 시작되기 전까지는 다음 릴리즈가 0.3버전이될지 1.0버전이될지 명확하지 않다.
이러한 결정은 릴리즈 브랜치가 시작될 때 결정되며 프로젝트 규칙이나 버전 넘버링 룰에의해 수행된다.

릴리즈 브랜치 만들기

릴리즈 브랜치는 디벨롭 브랜치로부터 만들어진다. 예를 들어 현재 1.1.5 버전으로 제품이 릴리즈 되어있고 우린 대규모 릴리즈를 앞두고 있다. 디벨롭은 다음 릴리즈르 위해서 준비된 상태이고 우린 다음 버전을 1.2버전으로 결정했다. 그래서 우리는 릴리즈 브랜치를 분리하고 새로운 버전 넘버를 반영해 이름을 지었다.
$ git checkout -b release-1.2 develop
Switched to a new branch "release-1.2"
$ ./bump-version.sh 1.2
Files modified successfully, version bumped to 1.2.
$ git commit -a -m "Bumped version number to 1.2"
[release-1.2 74d9424] Bumped version number to 1.2
1 files changed, 1 insertions(+), 1 deletions(-)

새로 브랜치를 만들고 전환 후 우린 새로운 버전을 부여했다. bump-version.sh는 새로운 버전을 반영하기 위해 작업 복사본의 일부 파일을 수정하는 가상의 쉘 스크립트이다.(물론 해당 지점에서 수동으로 일부 파일을 수정해줄 수 있다.)
그리고 부여된 번호가 커밋되었다.

이 새로운 브랜치는 릴리즈가 확실히 출시될 때까지 잠시동안만 존재할 것이다. 그 시간동안 버그 수정이 이 브랜치에 적용될 것이다(디벨롭 브랜치에서 행해지기보다). 새로운 큰 기능이 이 브랜치에서 추가되는 것은 엄격하게 금지된다. 새로운 큰 기능은 디벨롭에 머지되어야만한다 그리고 다음 대규모 릴리즈를 기다려야한다.

릴리즈 브랜치 마무리하기

릴리즈 브랜치가 진짜 릴리즈 준비가 되었을 때 특정 행동들이 수행되어한다. 첫 번째, 릴리즈 브랜치는 마스터 브랜치로 머지된다.(마스터에 있는 모든 커밋은 새 릴리즈이어야 하기 때문이다. 기억하라)
다음, 마스터에 있는 커밋은 버전의 기록들을 위해 쉬운 미래의 참조로 태그되어야 한다.
마지막으로 릴리즈 브랜치에서 만들어진 변화들은 디벨롭 브랜치에 머지되어야한다. 그래야 다음 릴리즈에서도 버그 수정이 반영될 것이기 때문이다.

깃에서 이루어져야할 첫 두 단계는 다음과 같다

$ git checkout master
Switched to branch 'master'
$ git merge --no-ff release-1.2
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.2

릴리즈는 완료되었다 그리고 미래의 참조를 위해 태그도 작성되었다.

edit: 당신은 원한다면 태그를 암호화하기위해 -s 또는 -u <key> 플래그를 사용할 수 있다.

릴리즈 브랜치에에서 만들어진 변화를 유지하기위해 우리는 디벨롭 브랜치에 머지해야한다.

$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff release-1.2
Merge made by recursive.
(Summary of changes)

이 단계에서 conflict(충돌)(아마도 심지어 우리가 버전 넘버를 바꿨기 때문에)가 날 것이다. 만약 그렇다면 고치고 커밋해라.

이제 우리는 진짜로 할꺼 다했고 이제 릴리브 브랜치가 더 이상 필요없기 때문에 릴리즈 브랜치를 없앨것이다.

$ git branch -d release-1.2
Deleted branch release-1.2 (was ff452fe).


핫픽스 브랜치

마스터 브랜치로부터 분리되어야함.
반드시 디벨롭과 마스터 브랜치로 머지되어야함
브랜치 네이밍 컨벤션: hotfix-*

핫픽스 브랜치도 새로운 제품이 릴리즈될 준비가 되었다는 점에서 릴리즈 브랜치와 유사하다(계획된 것은 아니지만!).
핫픽스 브랜치는 현재 서비스되는 제품에서 우리가 원치 않는 상태가 발생하여 즉각적으로 조치가 필요할 때 생긴다.
즉시 조치가 되어야할 정도로 치명적인 버그가 서비스 중인 제품에서 발생했을 때 핫픽스 브랜치는 마스터 브랜치에 해당하는 제품 버전의 태그에서 분리된다.

본질은 다른사람이 빠르게 제품 수정을 준비하는 동안 다른 팀 멤버들이 계속 작업을 할 수 있다는 점에 있다.

핫픽스 브랜치 생성

핫픽스 브랜치는 마스터 브랜치로부터 생성된다. 예를 들어서 1.2버전을 현재 서비스중인 제품 버전이라하고 현재 치명적인 버그를 발생시키고 있다고하자.
우리는 핫픽스 브랜치를 분리하고 문제를 고쳐야한다

$ git checkout -b hotfix-1.2.1 master
Switched to a new branch "hotfix-1.2.1"
$ ./bump-version.sh 1.2.1
Files modified successfully, version bumped to 1.2.1.
$ git commit -a -m "Bumped version number to 1.2.1"
[hotfix-1.2.1 41e61bb] Bumped version number to 1.2.1
1 files changed, 1 insertions(+), 1 deletions(-)

브랜치를 분리한 후 버전을 부여하는것을 잊지말아라!

그리고 버그를 고친 후 수정사항을 하나 또는 더 많은 분리된 커밋으로 커밋하라

$ git commit -m "Fixed severe production problem"
[hotfix-1.2.1 abbe5d6] Fixed severe production problem
5 files changed, 32 insertions(+), 17 deletions(-)

핫픽스 브랜치 마무리하기

끝났을 때, 버그에 대한 수정사항은 마스터에 머지되어야한다. 그리고 다음 출시 시에 버그 수정내용이 포함되도록 디벨롭에도 머지되어야한다.
이것은 릴리즈 브랜치를 마무리할 때와 완전 비슷하다.

먼저 마스터와 태그를 표시하자

$ git checkout master
Switched to branch 'master'
$ git merge --no-ff hotfix-1.2.1
Merge made by recursive.
(Summary of changes)
$ git tag -a 1.2.1

edit: 당신은 원한다면 태그를 암호화하기위해 -s 또는 -u <key> 플래그를 사용할 수 있다.

다음 디벨롭에도 버그픽스를 포함시키자

$ git checkout develop
Switched to branch 'develop'
$ git merge --no-ff hotfix-1.2.1
Merge made by recursive.
(Summary of changes)



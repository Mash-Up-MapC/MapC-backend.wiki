## Coding conventions
* commit 전 항상 IDE의 `Reformat`, `Optimize imports` 기능 사용

<br>

## Git

### branch 전략
* git flow를 따른다
* [git-flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/index.ko_KR.html)

### branch naming
* `is<issue number>-issue name`
* ex) 이슈가 개발 규칙 정하기라면 -> is16-defining-development-rules

### commit message
* `[#<issue number>] [behavior(upper case)] message`
  * ex) `[#16] [FIX] 개발 규칙 오타 수정`
* 현재 시제 사용
  * ex) Add feature not Added feature
* 첫줄은 72문자 이하로 제한
* 첫줄 이후 자유롭게 기술

> #### commit message에 issue number를 붙이는 이유?
> 어떤 commit이 해당 issue로 인해 진행되고 있음을 tracking하기 위해서

<br>

## 개발 프로세스
1. issue 생성
2. issue 기반 branch 생성
3. issue와 관련된 feature 개발 완료
   * 개인별 repo or branch에서는 commit 각자 스타일에 맞춰
4. merge commit 생성시(PR) commit message rule에 맞춰서 sqash merge를 위해 commit history 단장
5. PR이 주요 branch로 merge되기 위한 조건
   * 최소 1명의 review의 approve
   * CI로 인한 build success
   * test case 작성 - optional 
6. merge 후 feature branch 제거
7. issue close

<br>

## 코드 리뷰시
* 리뷰를 통해 수정시 해당 comment에 수정한 commit hash를 포함한 답글을 남긴다
```
format
... Fixed in <commit hash>

example)
reviewer: Please check guide line http://....
reviewee: ..... Fixed in #ffeedf43
```

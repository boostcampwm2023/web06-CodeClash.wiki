# 브랜치

main, dev, feature의 세 가지 종류로 활용한다.

| 브랜치 이름 | 용도 |
| --- | --- |
| main | 배포용 브랜치 |
| dev-api-server | api 서버 개발 브랜치 |
| dev-scoring-server | 채점 서버 개발 브랜치 |
| dev-fe | 프론트엔드 개발 브랜치 |

dev 브랜치들을 기반으로 feature 브랜치에서 기능을 개발하고 dev에 다시 합친다.
테스트를 완료한 후 문제없다면 main에 최종적으로 합친다.

## feature 브랜치 네이밍 

> feature-`{fe or be}`-`{개발 기능}`


**예시**<br> 
feature-fe-gameitem<br>
feature-be-login


* 전부 소문자로 작성하기
* `{개발 기능}` 내부에서 구분도 `-`를 사용, ex) feature-fe-gameitem-music

# 커밋

> [`{FE or BE}`] `{커밋 타입}`: `{커밋 제목}`

**전부 소문자로 작성하기**
**가독성을 위해 커밋 제목은 최대한 한글로 작성하기**

커밋 타입
```
feat : 새로운 기능 추가
fix : 버그 수정
docs : 문서 수정
style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
refactor : 코드 리펙토링
test : 테스트 코드, 리펙토링 테스트 코드 추가
chore : 빌드 업무 수정, 패키지 매니저 수정
init: 프로젝트 초기 설정
```


**예시**<br>
[FE] feature: 화면을 깜빡이게 하는 아이템 추가<br>
[BE] fix: 방에서 나올 때 로비의 유저 정보가 갱신되지 않는 문제 수정

# PR

> [`{FE or BE}`] `{PR 타입}`: `{PR 제목}`

**PR 타입 첫 글자는 대문자로 작성하기!!!**

PR 타입
```
feature : 새로운 기능 추가
fix : 버그 수정
docs : 문서 수정
style : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
refactor : 코드 리펙토링
test : 테스트 코드, 리펙토링 테스트 코드 추가
chore : 빌드 업무 수정, 패키지 매니저 수정
init: 프로젝트 초기 설정
```

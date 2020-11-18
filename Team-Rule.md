# Team Rule

## PR 형식
* PR 제목은 한 작업에 대하여 함축적이도록 한다.
  * 예: `create component`, `create feature social-login`
* *PR에 하나의 커밋만 존재한다면 되도록 그 커밋 제목을 인용한다*
* PR본문에 해당 pr과 관련된 이슈를 삽입할 것
  * 예: `component 작성 완료 #9 #10 #11`

## Commit 형식
* 제목과 본문을 나눠서 기록
* 제목에는 누가봐도 뭘했는지 알아 볼 수 있도록
* 본문은 상세내용
* 제목은 50자 이내, 본문은 72자 이내.

(예시)
```
git commit -m 'commit 제목

본문 시작
얼마나 쓰든
상관없음
본문 종료'
```

### commit제목 형식
create feature SignIn

fix typo

update feature SignIn

SignIn 기능 수정

### commit본문 형식
무엇무엇을 위해서 이것을 제작 했습니다. -> X

무엇무엇을 위해 제작함. -> O

(음슴체 또는 명령문?)

## 이슈형식
(완성. 추후 캡쳐본으로 변경)

## branch이름 형식
* SignIn/16
* fix-ReadMe/18

branch PR이 merge 된 후에는 local에서 삭제후 삭제한 내용을 commit.


## 변수 이름
camelCase

## 컴포넌트 이름 or 생성자 or Class 이름
PascalCase

## node && npm 버전 통일
node: 12.18.4

npm: 6.14.6

## lint 설정
eslint - recommended

## 환경변수 설정

1. .env파일과 dotenv 라이브러리를 사용하여 관리
2. .env.example 파일 생성.

## Project내용에 대한 정보공개 범위

1. 공개하기 애매한 내용은(혼자 판단이 안되는 내용) 슬랙에 공유 후 공개하기.
2. api부분은 문서링크 공개는 할수 없으며, 공유시에는 캡처(링크부분은 도메인 부분 생략).
3. commit또는 pr하기전 공개되도 되는 정보들만 있는지 확인.

# 매일 협업은 최대 22시를 넘기지 않기로

# 저녁시간을 최소 1시간30분 보장할 것
#(예: 18시부터 19시30분까지(유동적으로))

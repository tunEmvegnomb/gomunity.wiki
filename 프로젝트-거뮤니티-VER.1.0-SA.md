# 🤔기획
## 💡 버전 1.0 에서의 거뮤니티는?

1. 회원가입
2. 로그인(JWT)
3. 패치노트 공지 게시판(황영상의 욕심)
4. 질문게시판
    - 질문 글 작성
    - 댓글 작성

## 👨‍💻 기능 별 분류

### 🚩 자료

- 공부자료를 전부 접근할 수는 없음(내배캠 자료는 우리 맘대로 배포할 수 없기에..)
- 교육자료는 각 스택 별로 카테고리를 나누어 목록화
- 하나의 페이지 안에 영상, 문서, 꿀팁 자료들이 있음(전부 있지 않을 수도 있음)

예시) 교육자료 사용 플로우

Django → 1. 장고 프로젝트 만들기 → 영상 , 문서, 꿀팁

DRF

HTML

### 🚩 커뮤니티

1. 개발자 노트(공지사항)
    - 패치 노트 알림
    - 사용 방법
2. 자유게시판
3. 스택 별 게시판
4. 취업게시판
5. 개발자 밈 게시판
6. 프로젝트/스터디 모집 게시판
7. 추천게시판
8. 일기장
9. 인연도 만나
10. 다이어트 기록
11. 음악 추천도 하고
12. 건강도 챙겨

### 🚩 질문 게시판

- 질문은 스택 별로 분류된 게시판을 가지고 있음
- 사용자는 질문 글을 작성할 수 있음
- 사용자는 특정 사용자를 멘션할 수 있음
    - 멘션된 사용자는 웹에서 알림이 뜸
- 사용자는 질문 글에 코멘트를 달아 답변할 수 있음
    - 답변해서 채택되면 레벨 포인트를 획득
    - 질문자가 마음에 든 답변을 채택할 수 있음
    - 레벨 포인트를 쌓아 거북이에서 토끼등급으로 진화

# 🎨목업

[https://www.figma.com/file/6hnKHbg1pDqLxVf7H22NNJ/Gomunity?node-id=0%3A1](https://www.figma.com/file/6hnKHbg1pDqLxVf7H22NNJ/Gomunity?node-id=0%3A1)

![Gomunity – Figma - Chrome 2022-07-07 오후 9_21_15.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8de44da7-c7bd-448f-942b-bbd7f3cf10ea/Gomunity__Figma_-_Chrome_2022-07-07_오후_9_21_15.png)

# 🙌그라운드 룰

## 🎯하드스킬

### 기술스택

1. Frontend
    - HTML
    - CSS
    - Javascript
2. Backend
    - Django
    - DRF(Django Rest Framework)
3. Database
    - AWS EC2
    - AWS S3
    - AWS IAM
    - AWS Cloudfront
    - Docker
4. 기타
    - Visual Studio Code
    

### 컨벤션

- github branch 전략
    - develop
        - develop-signup
        - develop-mainpage
        - develop-article-question
    - release
        - release-ver.1.0
        
- 커밋 메시지 규칙
    - ADD - 중간중간에 뭐 하나라도 추가되었다면 적기
    - FEAT - 기능이 완성되었다면 적기
    - FIX - 버그 수정했다면 적기
    - WIP - 작업 중이라면 적기
    - STYLE - 누락된 부분, 코드 변경이 거의 없는 자잘한 내용 수정
    
    커밋을 하는 이유는 나중에 너무 커다란 기능이 되었을 때, 되돌릴 수가 없음!
    
    잘게잘게 커밋하고, 안되면 다시 돌아가기 기능을 꼭 써보기!
    
    - 예) 회원가입 중에 변수 nickname을 추가했을 때,
        - ADD - nickname 변수 추가
    - 예)  회원가입 중에 데이터베이스는 들어가는데 완성된 건 아닌 상황 이라면,
        - WIP - 회원가입 중 DB 삽입까지 성공, 전체 기능은 미완성

- 코드 자체 컨벤션
    - 클래스는 파스칼(ClassName)
    - 나머지는 스네이크(variable_name)
    

## 🎯소프트스킬

### 팀 규칙

1. 토요일 일요일은 개발을 강요하지 않기
    - 각자 개인 사정이 있기 때문에 자율적으로 함
2. 질문은 언제든지 자유롭게 하기
3. 기능마다 코드를 리뷰하고 모두가 작성할 줄 알고 넘어가기!
4. 짜증내지않고 따듯하게 대해주기 서로 사랑하기
5. 작업한 내용이 끝나면 아직 안끝난 팀원에게 붙기!

### 팀 학습계획

**(*/ω＼*)오전 9시부터 12시까지는 함께 원격강의 듣는 시간** 

공부할 내용(필요하다고 생각하는 부분에 자기 이름 적어주세요)

- 장고 심화 `필수`
- 도커 `필수`
- 거북이반 : 황영상 김희정 김태인 한건희
- 알고리즘 `7/16부터 필수`
- Vanilla JavaScript : 황영상 김희정 김태인 한건희
- 프론트 기초 : 황영상 김희정 김태인 한건희
- 파이썬 기초 : 황영상 김희정 김태인 한건희
- 기타 복습

# 💾ERD

## [[VER.1.0-Entity-Relation-Diagram](https://www.notion.so/VER-1-0-Entity-Relation-Diagram-144efd02382649618362fda4f33d9053)](https://www.notion.so/VER-1-0-Entity-Relation-Diagram-144efd02382649618362fda4f33d9053)

## ☝ 앱구조

```python
|---Project
|
|-----user
|-----qna
|-----webmaster
```

# 🙄일정

## 💡 버전 1.0의 거뮤니티는 언제까지 작업해야 할까?(~0712)

### ✨ 백엔드 작업일정(전부 넷이서 함께함)

1. 회원가입, 로그인
2. 게시판 생성
3. 댓글 작성

### ☝ 프론트엔드 작업일정?

1. 회원가입페이지
2. 로그인페이지
3. 게시판페이지

# 🙋‍♂️역할분담

전원이 백엔드 프론트엔드를 함께함!

- 회원가입, 로그인에 대한 이해도가 전반적으로 부족함 (엄마 나 또 같이해 ㅠ )
- ERD 설계가 원만하지 않음
- 프론트엔드에 대한 적용지식 부족

# 📜API 개발명세
https://documenter.getpostman.com/view/19965228/UzQpwndu
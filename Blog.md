## 코드 작성 과정, 오류 해결 과정을 정리해서 작성한 [blog](https://haedal-uni.github.io/) 글 모음집.

<br>

### Excel
#### 데이터 저장
엑셀에 저장된 데이터를 가지고 db에 저장하는 과정 정리

[DB 저장하기](https://haedal-uni.github.io/posts/DB-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0/)        

<br><br>

### Study
#### 단어 학습하기 기능 구현 

[단어 학습하기](https://haedal-uni.github.io/posts/%EB%8B%A8%EC%96%B4-%ED%95%99%EC%8A%B5%ED%95%98%EA%B8%B0/)

<br><br>

#### 단어 학습하기 - Redis Cache
1. 오늘 학습할 단어는 당일 동안 계속 조회될 수 있어야 한다.

2. 자정 이후에는 새로운 학습 단어 목록이 제공되어야 한다.

3. 데이터베이스(DB) 조회를 최소화해야 한다.

[Redis Cache를 활용한 학습 데이터](https://haedal-uni.github.io/posts/Redis-Cache%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%95%99%EC%8A%B5-%EB%8D%B0%EC%9D%B4%ED%84%B0/)         
  
<br><br>

#### 단어 학습하기 기능 개선
사용자가 하루에 학습해야 할 10개의 단어 중 일부(예: 8개)만 학습했을 경우

퀴즈는 이미 학습한 단어에 대해서만 제공되어야 한다.

[단어 학습 기능 개선](https://haedal-uni.github.io/posts/%EB%8B%A8%EC%96%B4-%ED%95%99%EC%8A%B5-%EA%B8%B0%EB%8A%A5-%EA%B0%9C%EC%84%A0/)

<br><br>

### Quiz
#### Quiz 저장하기
Batch Insert로 저장

[Quiz 저장하기](https://haedal-uni.github.io/posts/Quiz-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0/)

<br><br>

#### Quiz 조회하기

## 코드 작성 과정, 오류 해결 과정을 정리해서 작성한 [blog](https://haedal-uni.github.io/) 글 모음집.

<br>

## Excel
### 데이터 저장
엑셀에 저장된 데이터를 가지고 db에 저장하는 과정 정리

[DB 저장하기](https://haedal-uni.github.io/posts/DB-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0/)        

<br><br>

## Study
### 단어 학습하기 기능 구현 

[단어 학습하기](https://haedal-uni.github.io/posts/%EB%8B%A8%EC%96%B4-%ED%95%99%EC%8A%B5%ED%95%98%EA%B8%B0/)

<br><br>

### 단어 학습하기 - Redis Cache
1. 오늘 학습할 단어는 당일 동안 계속 조회될 수 있어야 한다.

2. 자정 이후에는 새로운 학습 단어 목록이 제공되어야 한다.

3. 데이터베이스(DB) 조회를 최소화해야 한다.

[Redis Cache를 활용한 학습 데이터](https://haedal-uni.github.io/posts/Redis-Cache%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%95%99%EC%8A%B5-%EB%8D%B0%EC%9D%B4%ED%84%B0/)         
  
<br><br>

### 단어 학습하기 기능 개선
사용자가 하루에 학습해야 할 10개의 단어 중 일부(예: 8개)만 학습했을 경우

퀴즈는 이미 학습한 단어에 대해서만 제공되어야 한다.

[단어 학습 기능 개선](https://haedal-uni.github.io/posts/%EB%8B%A8%EC%96%B4-%ED%95%99%EC%8A%B5-%EA%B8%B0%EB%8A%A5-%EA%B0%9C%EC%84%A0/)

<br><br>

### TTS(Text to Speech)
영어 학습 시 예문을 음성으로 들을 수 있도록 TTS 적용

[Text to speech](https://haedal-uni.github.io/posts/Text-to-Speech/)

<br><br>

## Quiz
### Quiz 저장하기
Batch Insert로 저장

[Quiz 저장하기](https://haedal-uni.github.io/posts/Quiz-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0/)

<br><br>

### Quiz 조회하기
`ORDER BY RAND()` 대신 `ROW_NUMBER()`를 활용해 id의 비연속성 문제 해결과 랜덤 형식의 퀴즈 출제 

[Quiz 조회하기](https://haedal-uni.github.io/posts/Quiz-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0/)     

<br><br>  

### 문제 수정 : Levenshtein distance
빈칸 채우기 문제에서 단어의 변형이 예문에 포함된 경우 빈칸이 아닌 단어 그대로 출력되는 문제 

[Levenshtein distance를 활용한 빈칸 채우기](https://haedal-uni.github.io/posts/Levenshtein-distance%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%B9%88%EC%B9%B8-%EC%B1%84%EC%9A%B0%EA%B8%B0/)   

<br><br>  

### Quiz 정답 체크
사용자가 퀴즈에서 정답을 한번에 맞췄을 경우 db에 정답 상태(correct=true)를 저장

[Quiz 정답 체크](https://haedal-uni.github.io/posts/Quiz-%EC%A0%95%EB%8B%B5-%EC%B2%B4%ED%81%AC/)         


<br><br> 

## MyPage
학습 시간 및 풀이 시간, 학습 레벨 시각화

[MyPage](https://haedal-uni.github.io/posts/MyPage/)   

<br><br> 

### 차트 이미지로 띄우기

[Python을 활용한 파이차트 이미지 생성](https://haedal-uni.github.io/posts/Python%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%8C%8C%EC%9D%B4%EC%B0%A8%ED%8A%B8-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%83%9D%EC%84%B1/)   


<br><br> 

## 검색어 자동 완성
redis cache를 이용해 검색어에 맞는 단어와 뜻 조회

[검색어 자동 완성](https://haedal-uni.github.io/posts/%EA%B2%80%EC%83%89%EC%96%B4-%EC%9E%90%EB%8F%99%EC%99%84%EC%84%B1/)

<br><br> 


## 챗봇 구현
Python-SocketIO와 NLTK를 사용한 챗봇 구현

[Socketio와 nltk를 사용한 챗봇 구현](https://haedal-uni.github.io/posts/SocketIO%EC%99%80-NLTK%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%9C-%EC%B1%97%EB%B4%87-%EA%B5%AC%ED%98%84/)

<br><br> 


## AI 활용

<img src="https://github.com/user-attachments/assets/2cf5c796-f73e-4826-89a0-cad4ff6c87a5" width="50%"/>

[사용자 패턴 분석](https://haedal-uni.github.io/posts/%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%95%99%EC%8A%B5-%ED%8C%A8%ED%84%B4-%EB%B6%84%EC%84%9D/)


<br><br> 

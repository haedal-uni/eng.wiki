## db 저장하기
ExcelService
- `saveWord()` : 단어 저장
- `saveMeaning()` : 단어 뜻 저장
- `saveSentence()` : 예문, 예문 뜻, level(0, 1, 2) 저장

<br><br>

---

## 학습할 단어 조회하기
- `getStudyWord()` : 
  `@Cacheable`을 적용하여 db 조회 최소화
    
  - Study에 가장 최근에 저장된 날짜가 오늘 날짜가 아닐 경우 

    JPQL을 사용하여 LIMIT 대신 Pageable을 적용하고 
   
    각 사용자별로 학습할 10개의 단어를 조회하여 List<StudyResponseDto> 형태로 반환 + study에 데이터 저장
  - 오늘 날짜 일 경우 Study 테이블에서 조회 

<br><br>

---
# 4장 데이터의 추가, 삭제, 갱신

## 16강 행추가하기 - INSERT

    SYNTAX - INSERT INTO 테이블명 VALUES(값1, 값2 ...)

### 1. INSERT로 행 추가하기

클라이언트에서 서버로 데이터를 전송하는 형식

테이블의 행 단위로 데이터를 추가, 반환되는 결과값 없음

### 2. 값을 저장할 열 지정하기

    SYNTAX - INSERT INTO 테이블명 (칼럼1, 칼럼2 ...) VALUES (값1, 값2 ...)

### 3. NOT NULL 제약

NULL 값으로 두고 싶은 경우 NULL로 지정 가능

다만 열에 대해 NOT NULL 제약이 걸려 있는 경우는 NULL값은 허용되지 않음

### 4. DEFAULT 

명시적으로 값을 지정하지 않았을 경우 사용하는 초기값

- 암묵적 DEFAULT 저장

    디폴트 값으로 저장할 열을 INSERT 명령문에서 별도 지정하지 않는 경우

    열을 지정하지 않을시 DEFAULT 값으로 행이 추가됨

## 17강 삭제하기 - DELETE

    SYNTAX - DELETE FROM 테이블명 WHERE 조건식

### 1. DELETE로 행 삭제하기 

SELECT처럼 WHERE구 지정할 수 있으나 생략할 경우에는 모든 행 대상으로 동작

### 2. DELETE 명령구 

MySQL의 경우 ORDER BY와 LIMIT구 사용이 가능하지만, ORDER BY의 경우 의미가 없기에 다른 DB에서는 사용이 불가

## 18강 데이터 갱신하기 - UPDATE

    SYNTAX - UPDATE 테이블명 SET 열1 = 값1, 열2 = 값2 WHERE 조건식

### 1. UPDATE로 데이터 갱신하기

DELETE와 다르게 셀 단위로 데이터 갱신이 가능

WHERE구에 조건을 지정해서 일치하는 행만 갱신이 가능, 생략시 모든 행 갱신 

SET구의 = 연산자는 비교 연산자가 아닌 대입 연산자

복수의 값 갱신시 ,로 구분

### 2. UPDATE로 갱신할 경우 주의사항

증가연산과 같은 형식 

### 3. 복수열 갱신

    - set 구의 실행 순서

    SELECT로 테이블 확인, 그 다음에 UPDATE 실행

## 19강 물리삭제와 논리삭제

### 1. 두 종류의 삭제방법

물리삭제 : SQL의 DELETE 명령을 사용해 직접 데이터 삭제

논리삭제 : 테이블에 삭제 플래그 같은 열을 미리 준비

그 다음 실제 삭제 대신에 UPDATE명령을 이용해 삭제 플레그 값을 유효하게 갱신해두자는 발상 -> 결과적으로는 행이 삭제된것처럼 보임

실제 삭제 하지 않기에 간단히 되돌릴 수 있으나, 삭제해도 저장공간이 늘어나지 않고 검색속도가 떨어지는 단점이 있음

### 2. 삭제 방법 선택하기

상황에 맞게 선택하는게 중요하다. 개인정보 -> 물리삭제. 주문취소 -> 논리삭제

# 5장 집계와 서브쿼리

## 20강 행 개수 구하기 - COUNT

### 1. COUNT로 행 개수 구하기

집합 함수. 특정 방법으로 집합을 계산하여 결과값 반환

COUNT 함수는 인수로 주어진 집합의 개수를 반환

SELECT구에 쓰면 WHERE 구 유무에 관계없이 하나의 행을 반환

### 2. 집계함수와 NULL값

COUNT 인수로 열명을 지정할 수 있음

열명을 지정하면 그 열에 한해서 행의 개수를 구할 수 있음

NULL값이 있을경우 이를 제외하고 처리 -> NULL값 무시

### 3. DISTINCT로 중복 제거

유일한 값을 가짐

### 4. 집계함수에서 DISTINCT

DISTINCT, COUNT, WHERE조건 구 셋다 쓸수 없음 -> COUNT안에 인수로 DISTINCT를 넣을수는 있음

## 21강 COUNT 이외의 집계 함수

    SUM // AVG // MIN // MAX

### 1. SUM으로 합계 구하기 

SUM 집계함수에 지정되는 집합은 수치형만 가능. 문자열은 지정 불가

NULL 값 무시. 제거한 뒤에 합계 냄

### 2. AVG로 평균내기 

SUM(quantity) / COUNT(quantity) = AVG(quantity)

AVG도 NULL값은 무시. 0으로 간주해서 평균을 내고 싶다면 CASE를 사용해서 NULL을 0으로 변환한뒤 AVG 계산

### 3. MIN, MAX로 최솟값, 최댓값 구하기

문자열, 날짜시간형에도 사용 가능. NULL은 무시

## 22강 그룹화 - GROUP BY 

    SYNTAX - SELECT * FROM 테이블명 GROUP BY 열명

### 1. GROUP BY로 그룹화

복수지정도 가능. DISTINCT 지정했을 때와 같은 결과

    DISTINCT와 차이는?

    DISTINCT는 집계하지 않고 그냥 값 반환

### 2. HAVING 구로 조건 지정

SELECT의 WHERE구와 동일

HAVING하고 WHERE 동시에 사용이 가능 

### 3. 복수열의 그룹화 

GROUP BY에서 지정한 열 이외의 열은 집계 함수를 사용하지 않는채 SELECT 구에 지정할 수 없음

### 4. 결과값 정렬

GROUP BY 지정해도 정렬 가능

## 23강 서브쿼리

상부가 아닌 하부의 부수적인 질문을 의미

SQL의 WHERE구에서 주로 사용

### 1. DELETE의 WHERE구에서 서브쿼리 사용하기 

어떤 조건 속에서 행을 삭제하려고 한다면 -> SELECT 돌려서 해당 조건의 행을 먼저 찾을거임

이때 SELECT와 DELETE를 적절하게 결합한 것이 바로 서브쿼리

### 2. 스칼라 값

- 서브쿼리 패턴

    1) 하나의 값을 반환하는 패턴

        SELECT MIN(a) FROM sample54;

    2) 복수의 행이 반환되지만 열은 하나인 패턴

        SELECT no FROM sample54;

    3) 하나의 행이 반환되지만 열이 복수인 패턴

        SELECT MIN(a), MAX(no) FROM sample54;

    4) 복수의 행, 복수의 열이 반환되는

        SELECT no, a FROM sample54;

    SELECT 명령이 하나의 값만 반환하는 것을 '스칼라 값을 반환한다'고 한다

= 연산자를 사용하여 비교할 경우에는 스칼라 값끼리 비교할 필요가 있다

### 3. SELECT 구에서 서브쿼리 사용하기

문법적으로 서브쿼리는 하나의 항목으로 취급됨

서브쿼리 사용시 스칼라 서브쿼리로 되어있는지 확인이 필요함 -> 여러행이 RETURN될 경우 에러가 뜸

" SQL Error [1242] [21000]: Subquery returns more than 1 row "

MySQL 사용시 

    SELECT (SELECT COUNT(*) FROM sample51) AS sq1, (SELECT COUNT(*) FROM sample52) AS sq2

Oracle 사용시

    SELECT (SELECT COUNT(*) FROM sample51) AS sq1, (SELECT COUNT(*) FROM sample52) AS sq2 FROM DUAL

### 4. SET구에서 서브쿼리 사용하기

스칼라 값으로 반환하도록 스칼라 서브쿼리를 사용할 필요가 있음

실제로 별로 사용되지 않음

### 5. FROM 구에서 서브쿼리 사용하기

SELECT나 SET 구에서는 스칼라 서브쿼리를 지정해야 하지만 FROM구에 기술할 경우에는 스칼라 값을 반환하지 않아도 됨

물론 스칼라여도 상관 없음 

    SYNTAX - SELECT * FROM (SELECT * FROM sample54) sq;

이를 네스티드(nested), 중첩구조, 내표구조라고 부름

각 테이블에도 AS로 키워드 지정가능(Oracle은 AS 지정시 오류)

중첩구조는 몇단계든 상관없음

### 6. INSERT 명령과 서브쿼리  

VALUES 구의 서브쿼리 이용시 자료형이 일치해야함

    SYNTAX - INSERT INTO sample54 SELECT 1,2;

## 24강 상관 서브쿼리

    SYNTAX - EXISTS (SELECT 명령)

EXISTS 술어 사용시 서브쿼리가 반환하는 결과값이 있는지 조사할 수 있음

반드시 스칼라값만 반환해야하는 이유는 없음

### 1. EXISTS

서브쿼리를 사용해 검색할 때 '데이터가 존재하는지 아닌지' 판별하기 위한 조건을 지정할 수 있음

EXISTS 술어에 서브쿼리를 지정하면 서브쿼리가 행을 반환할 경우에 참을 돌려줌

한줄이라고 그 이상이라도 참이 됨

반환되는 경우가 없는 경우에는 거짓이 됨

### 2. NOT EXISTS

없음의 경우 행이 존재하지 않는 상태가 참이되므로 이때는 NOT EXISTS 사용

### 3. 상관 서브쿼리 

열의 이름이 같다면은 어떤 테이블의 열인지 명시해줘야함 

A.id = B.id 이거 안해주면 " Column 'created_at' in field list is ambiguous " 에러 발생함

### 4. IN 

스칼라끼리 비교는 = 연산자 사용

집합과 비교 할 시에는 IN 연산자 사용

포함되지 않는 경우 NOT IN 연산자 사용

IN은 NULL값이 있더라도 무시하지 않음 NULL = NULL 연산도 불가

IS NULL 연산이 필요함

![image](https://user-images.githubusercontent.com/98438197/168514384-d01fa651-bad1-4928-9273-b4467c355e0e.png)

공부한 책 : SQL 첫걸음. 아사이 아츠시 지음. 한빛미디어

링크 : https://search.kyobobook.co.kr/web/search?vPstrKeyWord=SQL%2520%25EC%25B2%25AB%25EA%25B1%25B8%25EC%259D%258C&orderClick=LAG
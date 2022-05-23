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
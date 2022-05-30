# 7장 복수의 테이블 다루기

## 31강 집합 연산

관계형 모델에서의 관계형은 수학 집합론의 관계형에서 유래

DB의 데이터를 집합으로 간주해 다루기 쉽게 하자는 것

### 1. SQL과 집합

벤다이어그램처럼 하나의 원 = 하나의 집합

하나의 행이 곧 하나의 요소

반한된 결과 전체를 하나의 집합

### 2. UNION으로 합집합 구하기

집합 A와 B의 합집합

겹치는 결과값은 하나로

SYNTAX - SELECT COL1 FROM TABLE1 A UNION SELECT COL1 FROM TABLE2 B

UNION으로 두개의 SELECT 명령을 하나로 연계해 질의 결과를 얻을 수 있음

단 이경우 열의 이름은 서로 달라도 열 개수와 자료형이 같아야함 

완전히 다른 열 구성을 가진 테이블을 묶을 수는 없음

- UNION을 사용할 때의 ORDER BY

    각 SELECT마다 ORDER를 줄 수 없음 -> 맨 마지막에 한번만 줘야함

- UNION ALL
    
    중복값을 제거하지 않고 2개의 SELECT 명령과 결과를 그냥 합치고 싶은 경우

    UNION의 경우 기본 동작이 DISTINCT. UNION DISTINCT라는 문법은 허용되지 않음

    UNION은 중복값에 대한 검사 및 처리가 필요함 UNION ALL이 성능적으로 유리할 때가 있음

    중복값이 없는 경우에는 UNION ALL을 사용하는게 좋은 성능을 보임

### 3. 교집합과 차집합

    교집합 - INTERSECT 

    차집합 - EXCEPT (Oracle의 경우 MINUS)

## 32강 테이블 결합

집합연산이 row를 늘리는 거라면 결합은 column을 늘리는 것 

### 1. 곱집합과 교차결합

곱집합 : 적집합 or Cartacian product 라고도 불림

모든 데이터들의 곱

- Cross join

    테이블을 두 개를 지정할 경우 모두 곱집함으로 계산됨

    FROM구의 복수 테이블을 지정하면 교차집합이 실행됨

- UNION ALL과 결합 연결과의 차이

    확대 방향이 다르다. UNION으로 합집합을 구했을 경우에는 세로 방향으로 더해지고, FROM을 통해 테이블 결합시 가로 방향으로 더해짐

### 2. 내부결합

교차 결합보다 많이 사용됨

수학에서 집합은 유일한 요소로 구성 -> 중복값을 갖지 않는다는 것

RDB에서도 데이터가 유일한 값을 가지는 것을 권장 = 기본키(Primary Key)를 가지도록 하는 게 좋음    

다른 테이블의 데이터를 참조해야 하는 경우 참조할 테이블의 기본키와 동일한 이름과 자료형의 열을 만들어서 행을 연결하는 경우가 많음

WHERE 구 조건 지정을 위해서는 해당 칼럼의 값이 같다는 조건이 필요

### 3. INNER JOIN으로 결합하기





![image](https://user-images.githubusercontent.com/98438197/168514384-d01fa651-bad1-4928-9273-b4467c355e0e.png)

공부한 책 : SQL 첫걸음. 아사이 아츠시 지음. 한빛미디어

링크 : https://search.kyobobook.co.kr/web/search?vPstrKeyWord=SQL%2520%25EC%25B2%25AB%25EA%25B1%25B8%25EC%259D%258C&orderClick=LAG
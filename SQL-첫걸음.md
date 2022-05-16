1일차!(~75 page)

# 1장 데이터베이스와 SQL
## 1강 데이터 베이스

데이터 : 컴퓨터 안에 기록되어 있는 숫자를 의미

데이터베이스 : 데이터의 집합 / 컴퓨터 안에 기록된 모든것(넓은 의미)

    일반적으로 통용되는 개념 : 특정 데이터를 확인하고 싶을때 간단하게 찾아낼 수 있도록 정리된 형태

    영구적 보존을 위해 비휘발정 저장장치에 저장

DBMS : 데이터 베이스를 효율적으로 관리하는 소프트웨어

    DBMS가 필요한 이유  

    - 생산성 : 생산성 향상의 도모. 데이터 검색, 추가, 삭제, 갱신과 같은 처리는 어떤 시스템에서든 이루어짐. 시스템 구축시 기본 기능부터 구현하는것이 비용 효율적

    - 기능성 : 데이터베이스를 다루는 기능 제공. 복수유저 요청에 응답. 데이터 저장 및 검색, 관리, 확장

    - 신뢰성 : 많은 요청에 대응 여러 하드웨어로 구성하여 신뢰성, 성능 향상(클러스터구성, 부하 분산) import, export가능, 간단한 백업 기능

데이터베이스를 조작하는 언어 SQL : DBMS와 대화에 필요한 것(RDBMS의 경우)

    - DML : Data Manipulation Language. 데이터의 추가 삭제 갱신 등 SQL의 가장 기본 명령어 셋 // SELECT INSERT DELETE UPDATE

    - DDL : Data Definition Language. 데이터베이스 객체를 생성,삭제하는 명령어. 스키마정의 및 조작. Auto Commint // CREATE ALTER DROP RENAME COMMENT TRUNCATE 

    - DCL : Data Control Language. 데이터제어 명령어(접근권한,transaction) // GRANT REVOKE COMMIT ROLLBACK

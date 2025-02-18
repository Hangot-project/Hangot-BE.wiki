해당글은 아래 글에 대한 일부분을 구체화 하였습니다.    
[검색 쿼리 분석](https://github.com/HY-DATA-project/HY-DATA-BE/wiki/%EA%B2%80%EC%83%89-%EC%BF%BC%EB%A6%AC-%EB%B6%84%EC%84%9D)

# 테이블 구조
현재 테이블에 대해 대략적인 구조는 다음과 같습니다.    

<img width="400" alt="스크린샷 2025-02-14 오후 6 12 52" src="https://github.com/user-attachments/assets/0f2e7985-3cb3-4af9-ad1d-01fce48e292c">

# 목표
목표는 dataset에 대하여 인기순으로 정렬할때 최적화하여 조회하는 방법을 찾는 것 입니다.            
인기순은 조회순,스크랩,다운로드 값을 기반으로 가중치를 이용하여 계산됩니다.    
> 인기 : view + 5 * scrap + 7 * download     


# 실행계획 분석

먼저 실행될 쿼리는 다음과 같습니다.    

```sql
SELECT d.* from dataset d
order by ((d.view+(5*d.scrap))+(7*d.download)) desc LIMIT 10;
```

**실행계획 분석**  

```
-> Limit: 10 row(s)  (cost=103183 rows=10) (actual time=2325..2325 rows=10 loops=1)
    -> Sort: ((d.`view` + (5 * d.scrap)) + (7 * d.download)) DESC, limit input to 10 row(s) per chunk  (cost=103183 rows=991682) (actual time=2325..2325 rows=10 loops=1)
        -> Table scan on d  (cost=103183 rows=991682) (actual time=0.198..1959 rows=1e+6 loops=1)
```

현재 view,scrap,download에 각각 단일 인덱싱이 되어있지만 이들을 합한 것은 인덱싱을 활용할 수 없어 테이블을 풀스캔 하여 정렬을 진행하고 있습니다.    
여러 컬럼들을 합해서 정렬하는 경우에는 실제 컬럼에만 사용할 수 있는 일반 인덱싱을 사용하지 못합니다.       

# 해결 방안

이를 최적화 하기위해는 컬럼 추가,가상컬럼,함수기반 인덱싱 방법이 있습니다.   
각각 어떤 특징이 있는지 알아보겠습니다.        

## 컬럼 추가

실제로 컬럼을 추가하고 인덱싱을 적용하는 방법입니다.    

**장점**
- 직관적이다

**단점**
- 첫 적용시 모든 컬럼에 대해 계산하고 컬럼에 값을 넣어줘야 하기에 과정이 번거롭
- 조회할 필요가 없는 데이터를 디스크에 저장해야한다
- 컬럼들 값이 하나라도 변동될때마다 직접 갱신을 해줘야 한다

## 가상 컬럼 생성

MySQL에서 제공하는 `가상 컬럼`에 인덱싱을 적용하는 방식입니다.     
가상 컬럼에는 `VIRTUAL`과 `STORED` 방식이 있습니다.

### VIRTUAL

실제 컬럼과 달리 디스크에 저장하지 않고 조회할 때 실시간으로 계산하여 반환하는 방식입니다. 
다음과 같은 쿼리로 생성할 수 있습니다.       

```sql
ALTER TABLE dataset ADD COLUMN popular INT AS (view + 5*scrap + 7*download) VIRTUAL;
```

해당방식의 문제는 값이 변동되도 인덱싱이 갱신되지 않습니다.    
따라서 view,scrap,download 같이 수시로 변동되는 값을 기반으로 만든 인기순에는 적용하기 어렵습니다.    

### STORED

실제 컬럼과 같이 디스크에 저장되고 INSERT 및 UPDATE시 컬럼값을 갱신합니다.    
다음과 같은 쿼리로 생성할 수 있습니다.       

```sql
ALTER TABLE dataset ADD COLUMN popular INT AS (view + 5*scrap + 7*download) STORED;
```

**장점**
- 첫 적용시에도 계산을 해주어 컬럼에 값을 넣기 때문에 과정이 간단하다
- 컬럼값이 변동되어도 직접 갱신하지 않아도 된다

**단점**
- 조회할 필요가 없는 데이터를 디스크에 저장해야한다


## 함수 기반 인덱싱

함수 자체를 인덱싱을 적용하는 방법입니다.    
다음과 같은 쿼리로 생성할 수 있습니다.       

```sql
CREATE INDEX idx_popular on dataset((view + 5 * scrap + 7 * download));
``` 

**장점**
- 테이블을 수정하지 않고 적용할 수 있다
- 조회할 필요없는 데이터를 디스크에 따로 저장하지 않아도 된다

**단점**
- MySQL 8.0 이상부터 지원한다
- order

**참고자료**    
[CREATE TABLE and Generated Columns](https://dev.mysql.com/doc/refman/8.4/en/create-table-generated-columns.html7)
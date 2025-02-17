해당글은 아래 글에 대한 일부분을 구체화 하였습니다.    
[검색 쿼리 분석](https://github.com/HY-DATA-project/HY-DATA-BE/wiki/%EA%B2%80%EC%83%89-%EC%BF%BC%EB%A6%AC-%EB%B6%84%EC%84%9D)

# 테이블 구조
현재 테이블에 대해 대략적인 구조는 다음과 같습니다.    

<img width="400" alt="스크린샷 2025-02-14 오후 6 12 52" src="https://github.com/user-attachments/assets/0f2e7985-3cb3-4af9-ad1d-01fce48e292c" />

# 목표
목표는 특정 주제(dataset_theme.theme)와 특정 파일 확장자(resource.type)를 가진 dataset을 최적의 쿼리로 조회하는 것입니다.    
dataset_theme와 resource 테이블의 차이점은 dataset과의 관계에서 찾을 수 있습니다.     
- dataset_theme는 dataset과 1:N 관계를 가집니다.
- resource는 dataset과 1:1 관계를 가집니다.

우선, dataset_theme 테이블을 중심으로 조회 방식을 분석해보겠습니다.       
데이터를 조회할 때는 `JOIN` 또는 `서브쿼리 (IN,EXISTS)` 를 사용할 수 있습니다.    
각 방법의 차이점을 비교하여 어떤 방식이 최적의 성능을 제공하는지 알아보겠습니다.    

> 현재는 dataset.created_date에 대해서만 index는 적용되어 있습니다.  

# 쿼리 비교

## IN
### 특징과 실행할 쿼리
IN 연산자는 서브쿼리에 대한 결과 컬럼이 메인 쿼리에 존재하는지를 판별합니다.   
다음과 같은 쿼리로 실행될 수 있습니다.         
```sql
SELECT d.*
FROM dataset d
WHERE d.dataset_id IN (
    SELECT dt.dataset_id
    FROM dataset_theme as dt
    WHERE dt.theme = '입학'
) order by d.created_date desc limit 10;
```

### 실행 순서
실행 순서는 다음과 같습니다.
```
-> Limit: 10 row(s)  (actual time=7250..7250 rows=10 loops=1)
    -> Sort: d.created_date DESC, limit input to 10 row(s) per chunk  (actual time=7250..7250 rows=10 loops=1)
        -> Stream results  (cost=159004 rows=187894) (actual time=2250..7219 rows=204802 loops=1)
            -> Nested loop inner join  (cost=159004 rows=187894) (actual time=2250..6922 rows=204802 loops=1)
                -> Filter: (`<subquery2>`.dataset_id is not null)  (cost=37579 rows=187894) (actual time=2250..2286 rows=204802 loops=1)
                    -> Table scan on <subquery2>  (cost=216069..218421 rows=187894) (actual time=2250..2274 rows=204802 loops=1)
                        -> Materialize with deduplication  (cost=216069..216069 rows=187894) (actual time=2250..2250 rows=204802 loops=1)
                            -> Filter: (dt.dataset_id is not null)  (cost=172776 rows=187894) (actual time=3.36..1956 rows=204802 loops=1)
                                -> Filter: (dt.theme = '입학')  (cost=172776 rows=187894) (actual time=3.36..1943 rows=204802 loops=1)
                                    -> Table scan on dt  (cost=172776 rows=1.69e+6) (actual time=3.36..1405 rows=1.84e+6 loops=1)
                -> Single-row index lookup on d using PRIMARY (dataset_id = `<subquery2>`.dataset_id)  (cost=102636 rows=1) (actual time=0.0225..0.0225 rows=1 loops=204802)
```
1. dataset_theme 에서 theme = '입학' 인 행의 dataset_id 인 임시 테이블 생성 & dataset_id 중복 행 제거
2. dataset 테이블에서 해당 dataset_id 행 조회
3. created_date에 따라 내림차순 정렬
4. limit으로 상위 10개 값 반환

1번 과정은 theme를 단일 인덱싱을 하면 최적화를 진행할 수 있습니다.       
하지만 1번 과정에 대하여 결과값이 너무 많아 2번 과정에서 204802번을 단일 조회 하는 지연이 발생합니다.     

실행계획에 `Materialize`는 임시테이블을 캐싱하는 방식의 최적화 기법입니다.    

## EXISTS

### 특징과 실행할 쿼리
EXISTS 연산자는 메인쿼리에 대해서 서브쿼리가 존재하는지 확인합니다.    
다음과 같은 쿼리로 실행될 수 있습니다.         
```sql
SELECT d.*
FROM dataset d
WHERE EXISTS (
    SELECT 1
    FROM dataset_theme as dt
    WHERE dt.theme = '입학' and d.id = dt.dataset_id
) order by d.created_date desc limit 10;
```
EXISTS 연산자는 메인쿼리에 대하여 서브 쿼리 결과값이 존재하는지를 확인합니다.    

### 실행 순서
실제 실행 순서는 다음과 같습니다.
```
-> Limit: 10 row(s)  (actual time=8027..8027 rows=10 loops=1)
    -> Sort: d.created_date DESC, limit input to 10 row(s) per chunk  (actual time=8027..8027 rows=10 loops=1)
        -> Stream results  (cost=217775 rows=204487) (actual time=2026..7990 rows=204802 loops=1)
            -> Nested loop inner join  (cost=217775 rows=204487) (actual time=2026..7669 rows=204802 loops=1)
                -> Filter: (`<subquery2>`.dataset_id is not null)  (cost=40897 rows=204487) (actual time=2026..2070 rows=204802 loops=1)
                    -> Table scan on <subquery2>  (cost=232487..235045 rows=204487) (actual time=2026..2054 rows=204802 loops=1)
                        -> Materialize with deduplication  (cost=232487..232487 rows=204487) (actual time=2026..2026 rows=204802 loops=1)
                            -> Filter: (dt.dataset_id is not null)  (cost=185370 rows=204487) (actual time=2.55..1665 rows=204802 loops=1)
                                -> Filter: (dt.theme = '입학')  (cost=185370 rows=204487) (actual time=2.55..1652 rows=204802 loops=1)
                                    -> Table scan on dt  (cost=185370 rows=1.84e+6) (actual time=2.54..973 rows=1.84e+6 loops=1)
                -> Single-row index lookup on d using PRIMARY (dataset_id = `<subquery2>`.dataset_id)  (cost=156429 rows=1) (actual time=0.0272..0.0272 rows=1 loops=204802)
```
메인 쿼리가 먼저 실행될거라는 예상과 다르게 IN 연산자와 똑같이 서브 쿼리가 먼저 실행되고 똑같은 순서대로 진행이 되었습니다.    
이는 mysql 옵티마이저가 판단하여 실행 한 것인데 옵티마이저는 `테이블 통계 정보`에 따라 테이블크기,index,카디널리티등의 정보를 기반으로 실행 순서를 최적화합니다.    
현재 서브쿼리에는 dataset_theme 컬럼에 대한 where절이 존재하는데(WHERE dt.theme = '입학') 옵티마이저는 이를 먼저 실행하여 필터링 부터 하는게 더 빠르다고 판단했기 때문입니다.        

## JOIN

### 특징과 실행할 쿼리
INNER JOIN은 테이블을 합쳐서 조회합니다.   
dataset 과 dataset_theme 테이블은 1:N관계이므로 join을 하게되면 여러 dataset이 나올 수 있기때문에 따로 DISTINCT를 추가해야합니다.    
주제에 대한 조건은 다음과 같은 쿼리가 실행됩니다.    

```sql
SELECT DISTINCT d.*
FROM dataset d
join dataset_theme dt on dt.dataset_id = d.dataset_id
WHERE dt.theme = '입학'
ORDER BY d.created_date DESC
LIMIT 10;
```

### 실행 순서
실제 실행 순서는 다음과 같습니다.
```
-> Limit: 10 row(s)  (actual time=8645..8645 rows=10 loops=1)
    -> Sort: d.created_date DESC, limit input to 10 row(s) per chunk  (actual time=8645..8645 rows=10 loops=1)
        -> Table scan on <temporary>  (cost=392942..395501 rows=204487) (actual time=8338..8552 rows=204802 loops=1)
            -> Temporary table with deduplication  (cost=392942..392942 rows=204487) (actual time=8338..8338 rows=204802 loops=1)
                -> Nested loop inner join  (cost=345826 rows=204487) (actual time=2.23..7283 rows=204802 loops=1)
                    -> Filter: ((dt.theme = '입학') and (dt.dataset_id is not null))  (cost=187797 rows=204487) (actual time=2.21..622 rows=204802 loops=1)
                        -> Table scan on dt  (cost=187797 rows=1.84e+6) (actual time=2.2..482 rows=1.84e+6 loops=1)
                    -> Single-row index lookup on d using PRIMARY (dataset_id = dt.dataset_id)  (cost=0.673 rows=1) (actual time=0.0324..0.0324 rows=1 loops=204802)
```
1. dataset_theme 에서 theme = '입학' 인 행 필터링
2. dataset 테이블에서 해당 dataset_id 행 조회
3. 임시테이블을 생성하여 중복 제거
4. created_date에 따라 내림차순 정렬
5. limit으로 상위 10개 값 반환      

큰 흐름은 비슷하지만 서브쿼리를 사용할때는 `Materizalization` 최적화가 적용되었지만 join은 테이블을 합치는 것이 목적이기 때문에 적용될 수 없음을 확인할 수 있습니다.    
그로 인해 위의 서브쿼리 방식에 비해 실행시간이 조금 지연되었습니다.       
# 중간 점검

현재 테이블 구조상 3가지 방법 모두 전체적인 흐름 및 실행시간도 모두 약 8초정도에 근접한 결과가 나와 최적화가 필요합니다.      

공통적으로 data_theme에서 해당 theme를 찾는것이 오래걸리는게 첫번째 문제인데 이는 인덱싱을 활용할 수 있습니다.    

하지만 단일 인덱싱을 수행하게 되면 다음과 같은 흐름으로 진행됩니다.   
1. 논 클러스터드 인덱스에서 theme에 대한 id 반환
2. 클러스터드 인덱스에서 id를 통해 dataset_id 추출
3. dataset_id를 통해 dataset 테이블에서 조회

`커버링 인덱싱`를 이용하면 1,2 과정을 줄일 수 있습니다.    

## 커버링 인덱싱

커버링 인덱싱은 논 클러스터드 인덱스에서 원하는 값을 바로 조회하여 클러스터드 인덱스 까지 조회하지 않는 경우를 뜻 합니다.      
현재 상황에서 dataset_theme 테이블 내에 필요한 값은 theme랑 dataset_id 이기때문에 두 값을 복합 인덱싱 하면 됩니다.    

```sql
CREATE INDEX idx_theme_dataset ON dataset_theme (theme, dataset_id);
```

특정 theme에 대한 dataset_id를 조회해야 하므로, 인덱스의 첫 번째 컬럼으로 theme을 배치합니다.    

## 적용 결과

인덱싱을 적용하고 똑같이 쿼리를 실행해보았습니다.    
차례대로 in,exists,join 입니다.   

<img width="496" src="https://github.com/user-attachments/assets/90ba1f7e-05b0-4d44-835a-b47859ac4b27" />

서브쿼리를 사용한 1,2번은 0.2초로 많이 개선되었습니다.    
하지만 join문은 5초로 크게 개선 되지 못하였습니다.      

커버링 인덱싱을 하기전에는 큰 흐름의 차이가 없다고 판단하였는데, 어떤 차이가 있는지 확인해 보겠습니다.    

## join 문은 비교적 덜 개선된 이유

차이를 알아보기 위해 서브쿼리와 조인 상황에 대해서 실행계획을 확인해보았습니다.   

### 서브쿼리 실행계획
```
-> Limit: 10 row(s)  (cost=522492 rows=10) (actual time=463..464 rows=10 loops=1)
    -> Nested loop inner join  (cost=522492 rows=4.23e+6) (actual time=463..464 rows=10 loops=1)
        -> Index scan on d using idx_dataset_created_date (reverse)  (cost=0.066 rows=10) (actual time=1.69..2.52 rows=43 loops=1)
        -> Single-row index lookup on <subquery2> using <auto_distinct_key> (dataset_id = d.dataset_id)  (cost=140854..140854 rows=1) (actual time=10.7..10.7 rows=0.233 loops=43)
            -> Materialize with deduplication  (cost=140853..140853 rows=423324) (actual time=461..461 rows=204802 loops=1)
                -> Filter: (dt.dataset_id is not null)  (cost=43313 rows=423324) (actual time=1.5..183 rows=204802 loops=1)
                    -> Filter: (dt.theme = '입학')  (cost=43313 rows=423324) (actual time=1.5..171 rows=204802 loops=1)
                        -> Covering index lookup on dt using idx_theme_dataset (theme = '입학')  (cost=43313 rows=423324) (actual time=1.5..141 rows=204802 loops=1)
```
### join 실행계획
```
-> Limit: 10 row(s)  (actual time=5856..5856 rows=10 loops=1)
    -> Sort: d.created_date DESC, limit input to 10 row(s) per chunk  (actual time=5856..5856 rows=10 loops=1)
        -> Table scan on <temporary>  (cost=464333..469627 rows=423324) (actual time=5364..5742 rows=204802 loops=1)
            -> Temporary table with deduplication  (cost=464333..464333 rows=423324) (actual time=5364..5364 rows=204802 loops=1)
                -> Nested loop inner join  (cost=366793 rows=423324) (actual time=1.18..2571 rows=204802 loops=1)
                    -> Filter: ((dt.theme = '입학') and (dt.dataset_id is not null))  (cost=43313 rows=423324) (actual time=1.02..374 rows=204802 loops=1)
                        -> Covering index lookup on dt using idx_theme_dataset (theme = '입학')  (cost=43313 rows=423324) (actual time=1.01..196 rows=204802 loops=1)
                    -> Single-row index lookup on d using PRIMARY (dataset_id = dt.dataset_id)  (cost=0.664 rows=1) (actual time=0.00988..0.0103 rows=1 loops=204802)
```

### 실행계획 분석

**공통점**
- theme에 대해서 커버링 인덱스가 적용되었습니다.
> Covering index lookup on dt using idx_theme_dataset (theme = '입학')

**차이점**
- 중첩 루프 조인 실행 순서가 다릅니다.
> Nested loop inner join
- created_date에 대한 인덱싱 적용 여부가 다릅니다.
> Index scan on d using idx_dataset_created_date (reverse)

커버링 인덱스는 두 쿼리 모두 성공적으로 동작하였습니다.    

차이가 존재하는 이유는 근본적인 서브쿼리와 join문의 반환되는 결과 값의 차이에서 알 수 있습니다.     
서브 쿼리는 `메인 쿼리의 결과를 가져오는 것`이 목적입니다.   
그래서 위의 실행계획을 보면 메인 쿼리에 있는 dataset 테이블에 대해서 created_date를 index scan을 진행하고 임시테이블로 조건을 만족하는지 하나씩 확인합니다.    
이 과정에서 중첩 루프 조인이 사용되지만 limit가 10이기 때문에 43번안에 원하는 결과값을 얻을 수 있었습니다.    


하지만 join문은 `테이블 결합`이 목적입니다.      
그래서 dataset과 dataset_theme의 테이블을 합치는 작업을 진행하였고, 이 과정에서 2040802번의 루프가 반복되었습니다.    
또한 중첩된 임시 테이블에 대해서는 dataset 테이블에 인덱싱을 사용할 수 없기에 정렬하는데 추가비용이 소모되었습니다.   

> join문은 dataset_theme에 대한 테이블 정보도 조회가능하다는 장점이있습니다.     
  하지만 서브쿼리도 10개의 결과값에 대해서만 추가 조회하면 되기 때문에 현재 상황에선 큰 이점이 되진 못합니다.      

## 파일 확장자 적용
위와 같이 커버링인덱스를 활용하여 서브쿼리를 테스트해보았는데 예상과 달리 IN,EXISTS 연산자에서 차이를 보였습니다.    

### IN 연산자 실행계획

```
-> Limit: 10 row(s)  (actual time=2344..2344 rows=10 loops=1)
    -> Sort: d.created_date DESC, limit input to 10 row(s) per chunk  (actual time=2344..2344 rows=10 loops=1)
        -> Stream results  (cost=209581 rows=229604) (actual time=0.503..2322 rows=110226 loops=1)
            -> Nested loop inner join  (cost=209581 rows=229604) (actual time=0.46..1453 rows=110226 loops=1)
                -> Filter: ((r.`type` = 'csv') and (r.dataset_id is not null))  (cost=23493 rows=229604) (actual time=0.142..197 rows=110226 loops=1)
                    -> Covering index lookup on r using idx_type_dataset (type = 'csv')  (cost=23493 rows=229604) (actual time=0.137..33.7 rows=110226 loops=1)
                -> Single-row index lookup on d using PRIMARY (dataset_id = r.dataset_id)  (cost=0.71 rows=1) (actual time=0.0106..0.0106 rows=1 loops=110226)
```

### EXISTS 연산자 실행계획
```
-> Limit: 10 row(s)  (cost=328772 rows=10) (actual time=78.4..78.4 rows=10 loops=1)
    -> Nested loop inner join  (cost=328772 rows=2.3e+6) (actual time=78.4..78.4 rows=10 loops=1)
        -> Index scan on d using idx_dataset_created_date (reverse)  (cost=0.0667 rows=10) (actual time=0.793..0.833 rows=10 loops=1)
        -> Constant row from <subquery2>  (cost=76397..76397 rows=1) (actual time=7.76..7.76 rows=1 loops=10)
            -> Materialize with deduplication  (cost=76397..76397 rows=229604) (actual time=77.6..77.6 rows=1 loops=1)
                -> Filter: (r.`type` = 'csv')  (cost=23493 rows=229604) (actual time=0.049..65.7 rows=110226 loops=1)
                    -> Covering index lookup on r using idx_type_dataset (type = 'csv')  (cost=23493 rows=229604) (actual time=0.0465..55.7 rows=110226 loops=1)
```

### 실행계획 분석

**공통점**
- type에 대해서 커버링 인덱스가 적용되었습니다.
> Covering index lookup on r using idx_type_dataset (type = 'csv')

**차이점**
- Materialization 최적화가 Exists 경우에만 적용되었습니다.
> Materialize with deduplication
- 중첩 루프 조인 실행 순서가 다릅니다.
> Nested loop inner join
- created_date에 대한 인덱싱 적용 여부가 다릅니다.
> Index scan on d using idx_dataset_created_date (reverse) 

서브쿼리를 사용하였는데 theme에 대해서 join을 사용했을때와 비슷한 실행계획이 나왔습니다.    
중요하게 봐야할 차이점은 `Materialization 최적화` 적용 여부입니다.    

theme에 대해서는 IN,EXISTS 연산자 모두 Materialization 최적화가 적용되었습니다.   
현재 상황과 어떤 차이점이 있는지 알아보기 위해 Materialization 최적화가 무엇인지 더 자세히 살펴보겠습니다.  

## Materialization 최적화



Materialization 최적화는 내부에 임시테이블을 만드는 것 입니다.   


# 결론

서브쿼리와 커버링 인덱싱을 활용하여 8초->0.4초의 성능 개선을 이룰 수 있었습니다.

### 참고자료

[클러스터드 인덱스 & 논 클러스터드 인덱스](https://www.tpointtech.com/mysql-clustered-vs-non-clustered-index)     
[Optimizing Subqueries with Materialization](https://dev.mysql.com/doc/refman/8.4/en/subquery-materialization.html)     
[Optimizing Derived Tables, View References, and Common Table Expressions with Merging or Materialization](https://dev.mysql.com/doc/refman/8.4/en/derived-table-optimization.html)
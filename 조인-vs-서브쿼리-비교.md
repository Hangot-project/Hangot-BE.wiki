## 테이블 구조
현재 테이블에 대해 대략적인 구조는 다음과 같습니다.    

<img width="200" src="https://github.com/user-attachments/assets/8b4f00c3-b313-4bbd-bdea-dd7368905ebd" />

## 목표
목표는 특정 theme인 dataset을 가지고 오는 것 입니다.    
일반적으로 다른 테이블에 대한 정보를 이용하여 조회를 할때는 inner join 이나 서브쿼리(exists,in)을 이용할 수 있는데, 각각 어떤 차이가 있는지 비교해 보았습니다.   

## 쿼리 비교

### IN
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
IN 연산자는 서브 쿼리에 대한 결과값을 통해 메인쿼리를 실행하는 것이기 때문에 서브 쿼리의 값이 크면 성능이 좋지 않을 수 있습니다.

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
1. dataset_theme 에서 theme = '입학' 인 행의 dataset_id 인 임시 테이블 생성
2. dataset 테이블에서 해당 dataset_id 행 조회
3. created_date에 따라 내림차순 정렬
4. limit으로 상위 10개 값 반환

1번 과정은 theme를 indexing을 하면 최적화를 진행할 수 있습니다.       
하지만 1번 과정에 대하여 결과값이 너무 많아 2번 과정에서 204802번을 단일 조회 하는 지연이 발생합니다.    

### EXISTS

EXISTS 연산자는 메인쿼리에 대해서 서브쿼리가 존재하는지 확인합니다.    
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
IN 연산자는 서브 쿼리에 대한 결과값을 통해 메인쿼리를 실행하는 것이기 때문에 서브 쿼리의 값이 크면 성능이 좋지 않을 수 있습니다.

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
1. dataset_theme 에서 theme = '입학' 인 행의 dataset_id 인 임시 테이블 생성
2. dataset 테이블에서 해당 dataset_id 행 조회
3. created_date에 따라 내림차순 정렬
4. limit으로 상위 10개 값 반환

1번 과정은 theme를 indexing을 하면 최적화를 진행할 수 있습니다.       
하지만 1번 과정에 대하여 결과값이 너무 많아 2번 과정에서 204802번을 단일 조회 하는 곳에 부하가 생깁니다.    


### INNER JOIN


주제에 대한 조건은 다음과 같은 쿼리가 실행됩니다.
```sql
SELECT d.*
FROM dataset d
WHERE EXISTS (
    SELECT 1 
    FROM dataset_theme as dt
    WHERE dt.theme = '입학' AND dt.dataset_id = d.dataset_id
)
ORDER BY d.created_date DESC
LIMIT 10;
```
<img width="460" src="https://github.com/user-attachments/assets/f4d46da0-6912-41a4-8c9a-2074fcc0a629" />

6.9초정도의 실행시간이 소모되어 개선이 필요합니다.

우선 주제에 대한 정보는 `dataset_theme` 테이블이라는 별도의 테이블에 존재합니다.    
또한 dataset:dataset_theme는 1:N 관계 즉, 한 데이터셋은 여러 주제를 가지고 있을 수 있습니다.    
   
다른 테이블에 대한 정보를 참고하여 조건을 걸때는 `join`이나`subquery`를 이용할 수 있는데 


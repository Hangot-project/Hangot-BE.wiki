
## 문제 상황

### 문제 정의
파일 데이터를 파싱하여 DB에 저장하는 과정에서, 특정 대용량 파일 처리 시 OutOfMemoryError (OOM)가 발생하여 서비스 다운이 야기되었습니다.

### 문제 재현
운영 환경과 동일한 500MB의 힙사이즈로 설정하여 OOM을 재현했습니다.

```java
메세지 수령: : {"datasetId":"20506","resourceUrl":"https://www.data.go.kr/cmm/cmm/fileDownload.do?atchFileId=FILE_000000003198942&fileDetailSn=1&dataNm=%ED%95%9C%EA%B5%AD%EC%8A%B9%EA%B0%95%EA%B8%B0%EC%95%88%EC%A0%84%EA%B3%B5%EB%8B%A8_%EC%8A%B9%EA%B0%95%EA%B8%B0+%EA%B2%80%EC%82%AC+%EA%B2%B0%EA%B3%BC_20250630","sourceUrl":"https://www.data.go.kr/data/15112639/fileData.do","type":"CSV"}
/*작업중 OOM 발생 */
```

해당 파일은 6,000,000행 x 11열 크기의 대용량 CSV 파일입니다. 메시지 큐를 통해 최대 3개의 작업을 동시에 처리할 수 있는 환경이었지만, 단 한 개의 대용량 파일만 처리해도 OOM이 발생하여 서버가 다운되는 현상이 나타났습니다.

## 원인 분석

VisualVM을 통한 메모리 사용량 분석 및 힙 덤프 분석 결과, String 객체가 대량으로 메모리에 적재되는 것이 OOM의 주요 원인임을 확인했습니다.

**메모리 사용량**

<img width="60%" alt="스크린샷 2025-07-31 오전 11 56 33" src="https://github.com/user-attachments/assets/2218a70e-4a2a-49f5-bad0-1aebce520d01" />


**힙 덤프**

<img width="40%" alt="스크린샷 2025-07-31 오후 12 16 13" src="https://github.com/user-attachments/assets/117f4123-b261-4601-871a-f51177ac2c96" />
<img width="40%" alt="스크린샷 2025-07-31 오후 12 19 53" src="https://github.com/user-attachments/assets/20a62dd2-d072-4e61-b322-673ace3959b3" />


## 기존 구조 및 한계

기존 CsvParser는 파일의 모든 데이터를 메모리에 적재한 후 DB에 저장하는 방식을 사용했습니다.

```java
//기존 방식: 전체 데이터를 메모리에 적재
public class CsvParser {
    public ParsedData parse(Path path) {
		    
	//파싱한 모든 데이터 적재
	List<String> header = new ArrayList<>();
        List<List<String>> rows = new ArrayList<>();
        
        while ((nextRecord = csvReader.readNext()) != null) {
            if (isFirstRow) {
                header.addAll(Arrays.asList(nextRecord));
            } else {
                rows.add(Arrays.asList(nextRecord));
            }
        }
        
        return new ParsedData(header, rows); 
    }
}
```

이 방식은 파일 크기가 커질수록 메모리 사용량이 선형적으로 증가하며, 결국 JVM 힙을 초과하여 OOM을 발생시켰습니다

## 개선 방안

OOM 문제 해결 및 메모리 최적화를 위해 청킹(Chunking) 방식을 도입했습니다. 핵심 개선 목표는 다음과 같습니다.

- 10,000개의 행(row) 단위로 데이터를 나누어 DB에 저장합니다.

- CsvParser는 오직 파싱만을 담당하며, DB 저장 로직에 대한 의존성을 가지지 않도록 SRP 원칙을 준수합니다.

이러한 목표를 달성하기 위해 콜백(Callback) 패턴을 활용한 CsvParser를 구현했습니다.

### 개선된 CsvParser (청크 방식)

```java
// 개선된 방식: Callback 기반 Chunk 처리로 메모리 사용량 제어
public class CsvParser{
    public void parseWithCallback(Path path, Consumer<List<String>> headerCallback, Consumer<List<List<String>>> chunkCallback, int chunkSize) {
        List<List<String>> temp = new ArrayList<>(); // 임시 메모리 적재 버퍼

        while ((nextRecord = csvReader.readNext()) != null) {
            if (isFirstRow) {
                List<String> header = Arrays.asList(nextRecord);
                headerCallback.accept(header); // 헤더 콜백 호출
            } else {
                temp.add(Arrays.asList(nextRecord));
                // 청크 사이즈를 넘기면 콜백으로 반환하고 메모리 정리
                if (temp.size() >= chunkSize) {
                    chunkCallback.accept(new ArrayList<>(temp)); // 청크 데이터 콜백 호출
                    temp.clear(); // 임시 버퍼 메모리 정리
                }
            }
        }
        // 마지막 남은 청크 처리 (파일 끝에 도달했으나 청크 크기 미만일 경우)
        if (!temp.isEmpty()) {
            chunkCallback.accept(new ArrayList<>(temp));
            temp.clear();
        }
    }
}
```

**주요 변경 사항**
- parseWithCallback 메서드를 추가하여 Consumer 타입의 콜백 함수를 인자로 받습니다.

- 파일을 읽으면서 chunkSize 만큼의 데이터를 temp 리스트에 임시로 저장합니다.

- temp 리스트의 크기가 chunkSize에 도달하면 chunkCallback.accept()를 통해 현재 청크 데이터를 외부에 전달하고, temp.clear()를 호출하여 메모리를 즉시 해제합니다.

- 이를 통해 CsvParser는 DB 저장 로직을 모르고, 파싱된 데이터를 필요한 시점에 외부로 넘겨주는 역할만 수행합니다.

## 결과

### 메모리 관점
<img width="60%"  alt="스크린샷 2025-07-31 오후 12 38 05" src="https://github.com/user-attachments/assets/50934caf-64b5-45f2-8951-8d3530a97f41" />

메모리 사용량이 대폭 감소하고 안정화되었습니다. 

대용량 파일 처리 시에도 JVM 힙이 500MB를 초과하지 않고 예측 가능한 범위 내에서 메모리가 사용됨을 확인했습니다.

### 성능 관점

600만 행 CSV 파일 처리 시간이 약 27초로 측정되었습니다.


```java
2025-07-31 12:37:48.798  INFO 8215 --- [ntContainer#0-1] c.h.f.i.DataIngestionConsumer            : 메세지 수령: : {"datasetId":"20506","resourceUrl":"https://www.data.go.kr/cmm/cmm/fileDownload.do?atchFileId=FILE_000000003198942&fileDetailSn=1&dataNm=%ED%95%9C%EA%B5%AD%EC%8A%B9%EA%B0%95%EA%B8%B0%EC%95%88%EC%A0%84%EA%B3%B5%EB%8B%A8_%EC%8A%B9%EA%B0%95%EA%B8%B0+%EA%B2%80%EC%82%AC+%EA%B2%B0%EA%B3%BC_20250630","sourceUrl":"https://www.data.go.kr/data/15112639/fileData.do","type":"CSV"}
2025-07-31 12:38:15.348  INFO 8215 --- [ntContainer#0-1] c.h.f.i.DataIngestionConsumer            : 메세지 처리 완료: {"datasetId":"20506","resourceUrl":"https://www.data.go.kr/cmm/cmm/fileDownload.do?atchFileId=FILE_000000003198942&fileDetailSn=1&dataNm=%ED%95%9C%EA%B5%AD%EC%8A%B9%EA%B0%95%EA%B8%B0%EC%95%88%EC%A0%84%EA%B3%B5%EB%8B%A8_%EC%8A%B9%EA%B0%95%EA%B8%B0+%EA%B2%80%EC%82%AC+%EA%B2%B0%EA%B3%BC_20250630","sourceUrl":"https://www.data.go.kr/data/15112639/fileData.do","type":"CSV"}  
```
현재 시스템은 매일 새벽 2시에 약 400개의 파일을 크롤링하여 처리하며, 모든 데이터가 동일하게 크지는 않지만, 이 기준(27초/건)으로 단순 계산 시 약 3시간이 소요될 수 있습니다. 그러나 메시지 큐의 동시성(concurrency) 조절을 통해 여러 파일을 동시에 처리하여 전체 처리 시간을 단축할 수 있습니다. 서비스 특성상 실시간성보다는 시스템의 안정성을 우선시 되기에 이 정도의 처리 시간은 수용 가능하다고 판단했습니다.

## 추후 고려할 수 있는 사항

청킹 방식 도입으로 OOM 문제를 크게 개선했지만, 특정 극단적인 데이터 형태나 동시 처리량 증가 시 OOM 발생 가능성이 여전히 존재할 수 있습니다.

데이터 크기 문제

- 매우 긴 문자열(셀) 데이터: String 객체는 글자수에 따라 메모리 크기가 달라지므로, 한 셀에 매우 긴 문자열이 포함된 경우 개별 String 객체가 많은 메모리를 차지할 수 있습니다.
- 매우 많은 열(column) 데이터: 열의 개수가 과도하게 많은 파일은 청크 단위로 처리하더라도 한 행(List<String>) 자체가 차지하는 메모리가 커질 수 있습니다.

해결방안

- 행 단위 Read에서 셀 단위로 Read방식으로 변경

동시 처리 수 문제
- 메시지 큐의 동시 처리 개수를 지나치게 늘리면, 각 작업이 사용하는 메모리는 예측 가능해도 전체 JVM이 사용하는 메모리 합계가 임계치를 초과하여 다시 OOM이 발생할 가능성이 있습니다.

해결방안 

- 모니터링을 통해 동적으로 동시성 수치 조절
- 파싱 서버 Scale-out
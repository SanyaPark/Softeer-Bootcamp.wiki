# Python Multi-Processing

## Multiprocessing 모듈
- Threading 모듈과 달리 GIL의 영향을 받지 않아 cpu-bound 작업에 효과적

### multiprocessing.Pool
**multiprocessing.Pool(processes=None, initializer=None, initargs=())**
* Processes: 생성할 프로세스 개수. 기본값은 CPU코어 수
* Initializer: 각 프로세스가 시작될 때 호출할 초기화 함수
* initargs: 초기화 함수에 전달할 파라미터 튜플

**pool.map(func, iterable, chunksize=None)**
* func: 각 입력에 대해 실행할 함수
* iterable: 함수에 전달할 파라미터
    * M1의 경우에 {name : time}을 넣기 위해 iterable=list(dict.items())로 설정
* chunksize: 각 프로세스에 할당되는 데이터 묶음의 크기. 
    * 작을수록 작은 덩어리로 나뉘며, 이는 작은 작업들이 빠르게 완료될 때 유용
* map 메서드는 리스트 각 요소에 대해 work_log를 병렬로 호출


### Pool.map의 작업 분배 원리
- 입력 리스트를 균등분배로 각 프로세스에 전달
- - 각 요소는 튜플 형태로 전달되며 work_log 함수는 이를 해체해 사용
- ‘순서대로’ 분배하므로 항상 최적 실행시간을 보장하진 않음
- - 고르게 하려면 map 대신 Pool.starmap이나 더 유연한 방법을 사용가능
- - 동적 작업 할당: Pool.imap() -> 프로세스가 작업 완료 시 바로 새 작업 할당됨
- - 또는 apply_sync를 사용
작업 종료된 프로세스는 다른 프로세스를 기다리지 않고 다음 작업을 받는다<br>
모든 작업 완료 후, map은 결과를 원래 리스트 순서에 맞게 반환한다.

## Process
 ###프로세스 간 통신 (IPC)
- Queue, Pipe등을 이용해 직접 구현해야 함
- IPC 매커니즘을 통해 데이터 공유 가능

Process.start()로 프로세스 시작<br>
Process.join()으로 모든 프로세스가 종료될 때 까지 대기

**join()을 호출하지 않으면?**
* join()은 해당 프로세스 종료 시 까지 부모 프로세스를 블락시킴
* 문제 1. 부모 프로세스가 먼저 종료될 수 있음
* 2. 출력 순서 예측 불가 (부모, 자식이 독립적으로 행동함)
* 3. 좀비 프로세스
* 4. 데이터 불일치


### 시도했으나 실패한 방법: (pool에서 큐를 파라미터로 전달 시도)
pool.starmap(push_task, [(tasks_to_accomplish, i)for i in range(10)])     

RuntimeError: Queue objects should only be shared between processes through inheritance 이런 오류 메세지가 나왔어. 해결 방법을 설명해줘!
문제의 원인
1. multiprocessing.Queue의 특성:
    * Queue는 기본적으로 프로세스 간의 데이터 통신을 위해 설계되었습니다.
    * 하지만 multiprocessing.Pool에서 Queue 객체를 전달할 때, 프로세스가 직접 Queue 객체를 상속하지 않으면 이 오류가 발생합니다.
2. 직접 전달 제한:
    * Pool.map은 작업을 분산하면서 각 프로세스에 데이터를 **피클링(pickling)**하여 전달합니다.
    * Queue 객체는 피클링이 지원되지 않으므로 이를 직접적으로 전달하려고 하면 문제가 발생합니다.
    * 
결론
* 이 에러는 Queue 객체를 피클링 불가능한 상태로 전달하려고 할 때 발생합니다.
* 해결책:
    1. Manager.Queue로 변경하여 공유 가능한 Queue를 사용.
    2. multiprocessing.Process를 사용하여 직접 프로세스를 관리.
    3. Pool.map에서 반환값을 활용하여 Queue 없이 결과를 관리.

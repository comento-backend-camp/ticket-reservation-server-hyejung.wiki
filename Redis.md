## 1. Redis 개요

### Redis의 의미

Remote dictionary server 라는 의미

- Remote = 원격
- dictionary = hashMap(Key-value) 형태의 자료구조
- server = 서버

원격 hashMap 자료구조 형태의 서버이고, 데이터베이스

다양한 자료구조 제공

**In-memory Data Structure Store** : 메모리에 저장하는 방식

## 2. Cache

Cache : 나중의 요청에 대한 **결과를 미리 저장**했다가 **빠르게 사용**하는 것

where? 어디에!

**메모리 계층구조** 

![메모리계층구조](https://upload.wikimedia.org/wikipedia/commons/c/c6/%EB%A9%94%EB%AA%A8%EB%A6%AC%EA%B3%84%EC%B8%B5%EA%B5%AC%EC%A1%B0%EA%B7%B8%EB%A6%BC1.png)

CPU 캐시(SRAM)는 용량이 적고 비싸므로 DB로 사용하긴 부적합

메모리(DRAM)은 용량은 적당히 크고, 적당히 비쌈. But 휘발성

하드디스크(or SSD)는 비교적 느리지만 저렴하고, 용량이 큼. **비휘발성**

보통 Database는 컴퓨터가 꺼지더라도 저장해야 하므로 → HDD or SDD에 저장

기술이 발전하면서 메모리(DRAM)에 저장하여 빠르게 데이터에 접근하면 어떨까?!라는 개념에서 등장하게 된 게 Redis!

**In-memory Database(Cache)**
→ Database보다 더 빠른 Memory에 더 자주 접근하고, 덜 자주 바뀌는 데이터를 저장하자!

## 3. Redis의 자료구조

1. Collection 이라는 자료구조 제공
    1. String : 자바의 Map Entry랑 동일한 형태의 자료구조
        1. Key-Value 타입
        2. set <Key> <Value>
        3. Get <Key>
        4. Del <Key>
    2. List : 자바의 LinkedList랑 동일한 형태의 자료구조
        1. Key-List 형태
        2. Lush & RPush <Key> <Elements ... >
        3. Lpop & Rpop <Key>
        4. Lrange <Key> <Start> <End>
        5. Lindex <Key> <Index>
    3. Set : 자바의 HashSet과 동일한 형태의 자료구조
        1. Key-Set 형태
        2. Sadd <Key> <Element>
        3. Smembers <Key>
        4. Sismemeber <Key> <Element>
        5. Srem <Key> <Element>
    4. Sorted Set : 자바의 TreeSet과 동일한 형태의 자료구조
        1. Key-Set 형태
        2. Zadd <Key> <Score> <Element> //score로 순서 지정
        3. Zrange <Key> <Start> <End>
        4. Zrangebyscore <Key> <min> <max>
        5. Zrem <Key> <Element>
    5. Hash : 자바의 HashMap or Object
        1. Key-Hash 형태
        2. Hset <Key> <Sub-key> <Sub-value>
        3. Hget <Key> <Sub-key>
        4. Hgeta <Key>

### Java와 Redis의 차이

ex 1

자바에서 HashMap으로 자료구조를 만들어서 거기다가 데이터를 저장하면 이것도 In-memory store 방식인데 왜 이렇게 안하나?!

→ 서버가 여러 대인 경우 Consistency(일관성) 문제 발생 
   //서버마다 데이터가 다르므로

→ 멀티 스레드 환경에서 Race Condition(경쟁 상태) 발생

> **Race Condition**
>
> 공유 자원에 대해서 여러 개의 프로세스가 동시에 접근을 시도하는 상태
>
> **여러 개의 스레드가 Context Switching에 따라 원하지 않는 결과가 발생하는 것**
> 
> 입력 변화의 타미밍이나 순서가 예상과 다르게 작동하여 정상적인 결과가 나오지 않게 될 위험을 '경쟁 위험'이라 함

이러한 문제 때문에 Redis를 이용

Redis는

- 기본적으로 싱글 스레드 사용
- Redis 자료구조는 **Atomic** Critical Section에 대한 동기화 제공
- Critical Section (임계구역) : 둘 이상의 스레드가 동시에 접근해서는 안되는 공유 자원
- 서로 다른 여러 Transaction Read/Write 동기화

### Redis의 Single Threaded

네트워크로부터 요청을 받아 명령어를 처리 할 때 명령어를 형성하고, 이를 처리하는 과정이 **싱글 스레드** 형식으로 동작

명령이 오랜 시간이 걸리는 경우, 남은 요청들이 대기하다가 서버가 down 될 수 있음

→ 빨리빨리 처리해야 함

→ 전체 데이터를 다루는 명령어는 시간 복잡도 O(N) 걸리므로 주의해야 함
    ex. KEYS, Flush, GetAll 연산 등

### Redis의 메모리 관리

1. 메모리 파편화
    - 메모리를 할당받고 해제하는 과정에서 발생하는 빈 공간 발생
    - 컴퓨터는 실제 사용하고 있는 부분보다 더 많이 사용하는 것처럼 착각
    - 이로 인해 프로세스 죽는 문제 발생할 수 있음
    - **Redis를 사용한다면, 메모리를 적당히 여유있게 사용해야 함**
2. 가상메모리 Swap
    - 프로세스를 메모리에 올릴 때 자주 사용하는 일부만 올림
3. Replication - Fork
    - Redis는 휘발성을 가지는 메모리 상의 데이터 저장소임
    - 항상 유실될 수 있음을 알고 있어야 함
    - 그래서 데이터를 복사하는 (fork) 기능을 제공함
    - 프로세스를 동일하게 복사해서 사용하는 fork는 메모리 상의 공간이 있을 경우에는 정상적으로 작동되지만, 메모리 상의 공간이 없다면 서버가 down될 수 있음
    - **fork 연산 사용 시 주의해야 하고, 메모리를 여유있게 사용해야 함!**
4. Redis Persistent, RDB, AOF 
    - Redis를 저장소처럼 사용
5. Redis Cluster 
    - 메모리가 제한되어 있으므로 **주기적으로 Scale out, Back up 필요**
6. Constant Hashing 
    - 클러스터링 된 서버들을 어떻게 고르게 부하를 분산시킬지에 대한 알고리즘
7. Data Grid
    - 데이터베이스를 사용하지 않고, In-memory 방식으로만 사용하는 방식
    - Spring Gemfire, Hazlecast 으로 제공함

등등...

### 어디서 Redis를 쓰나요?

1. **여러 서버에서 같은 데이터를 공유할 때**
2. Single Server라면, **Atomic 자료구조 & Cache의 용도**로 사용
3. 개발의 단순화 or 사용의 단순화를 위해 사용

## 4. Redis 주의사항

1. Single Thread 서버
    1. 시간 복잡도를 고려하여 명령어 사용
2. In-memory store
    1. In-memory 방식이므로 OS에 대한 기본 배경 지식이 필요

---

# 참고 사이트

[[10분 테코톡] 🤔디디의 Redis](https://www.youtube.com/watch?v=Gimv7hroM8A)
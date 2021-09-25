## @RequestParam

RequestParam을 포맷하는데 사용할 ISO 패턴 enum 타입으로 정의되어 있다고 한다.

### pattern

iso 형식으로 표시되지 않는 날짜 시간 패턴을 받고자 할 때 사용한다.

데이터 타입 사용자 정의 패턴으로 패턴은 엄격하게 지켜줘야 한다

### **pattern example**

- **yyyy-MM-dd** (ex. 2020-06-23)
- **yyyy-MM-dd HH:mm:ss** : (ex. 2020-06-23 18:03:32)
- **yyyy-MM-dd HH:mm:ssZ** : (ex. 2020-06-23-18:03:32+09:00)

## 방법

받고자 하는 Date 타입 앞에 @DateTimeFormat(pattern = "yyyy-MM-dd") Date 타입의 포맷을 지정

```java
public ResponseEntity showPerformanceInfo(@Valid @RequestParam(value = "date", required = true)
                                                  @DateTimeFormat(pattern = "yyyy-MM-dd") Date date,
                                              @Valid @RequestParam(value = "title", required = false) String title) {
`.....
}
```

## 참고

[@RequestParam Date 타입 받기](https://catsbi.oopy.io/89e257a6-09e8-4d7e-922b-f83039505f39)
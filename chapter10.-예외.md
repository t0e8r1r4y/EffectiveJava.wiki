# chapter10. 예외

## 예외는 진짜 예외 상황에만 사용해라 ( 아이템 69 )
> 예외는 예외 상황에서 쓸 의도로 설계되었다. 정상적인 제어 흐름에서 사용해서는 안 되며, 이를 프로그래머에게 강요하는 API를 만들어서도 안된다.

- 정상적인 제어흐름의 예시로 반복문 탐색을 이야기 한다. 아래 예시는 정상적인 제어 흐름으로 range의 index 마지막에 도달하면 종료가 된다.
```JAVA
for (Mountain m : range)
  m.climb();
```
- 위 흐름을 아래와 같이 쓴다면 적절하지 못하다.
```JAVA
try{
  int i = 0;
  while(true)
    range[i++].climb();
} catch (ArrayIndexOutOfBoundsException e) {
}
```
- 코드를 try-catch 블록 안에 넣으면 JVM이 적용할 수 있는 최적화가 제한 된다.
- 배열을 순회하는 표준 관용구는 중복 검사를 수행하지 않는다. JVM이 알아서 최적화해 없애준다.


<br/>


- 또 다른 예시이다. 적절한 예시는 아래와 같다.
```JAVA
for( Interator<Foo> i = collection.iterator(); i.hasNext(); ){
  Foo foo = i.next();
  ...
}
```
- 위 적절한 예시를 부적절하게 작성하면 아래 코드가 된다.
```JAVA
try{
  Iterator<Foo> i = collection.iterator();
  while(true) {
    Foo foo = i.next();
    ...
  }
} catch( NoSuchElementException e ) {
}
```
- 책에서는 상태 검사 메서드 대신 사용 가능한 선택지로 옵셔널 혹은 null 같은 특수한 값을 반환하는 방안도 제시한다.
  - 외부 동기화 없이 멀티 스레드가 동시에 접근할 수 있거나 외부 요인으로 상태가 변할 수 있다면 옵셔널이나 특정 값을 사용한다.
  - 성능이 중요한 상황에서 상태 검사 메서드가 상태 의존적 메서드의 작업 일부를 중복 수행한다면 옵셔널이나 특정 값을 선택한다.
  - 다른 모든 경우엔 상태 검사 메서드 방식이 조금 더 낫다. 가독성과 잘못 사용한 경우 디버깅이 용이하다.

<br/>


## 복구할 수 있는 상황에는 검사 예외를, 프로그래밍 오류에는 런타임 예외를 사용하라 ( 아이템 70 )
> 복구할 수 있는 상황이면 검사 예외를, 프로그래밍 오류라면 비검사 예외를 던지자.  
> 확실하지 않다면 비검사 예외를 던지자.  
> 검사 예외도 아니고 런타임 예외도 아닌 throwable은 정의하지도 말자  
> 검사 예외라면 복구에 필요한 정보를 알려주는 메서드도 제공하자.  

<br/>

## 필요 없는 검사 예외 사용은 피하라 ( 아이템 71 )
> API 호출자가 예외 상황에서 복구할 방법이 없다면 비검사 예외를 던지자.  
> 복구가 가능하고 호출자가 그 처리를 해주길 바란다면, 옵셔널을 고민하고, 옵셔널만으로는 충분한 정보를 제공할 수 없을 때만 검사 예외를 던지자.

<br/>

## 표준 예외를 사용하라 ( 아이템 72 )
> 표준 예외를 사용하자. 인수 값이 무엇이든 실패했을 거라면 IllegalStateException을, 그렇지 않으면 IllegalArgumentException을 던지자.  
> Exception, RuntimeException, Throwable, Error는 직접 재사용하지 말자.

| 예외 | 주요 쓰임 |
| ----- | ----- |
| IllegalArgumentException | 허용하지 않는 값이 인수로 건네졌을 때(null 처리는 아래 예외로) |
| IllegalStateException | 객체가 메서드를 수행하기에 적절하지 않은 상태일 때 |
| NullPointerException | null을 허용하지 않는 메서드에 null을 건냈을 때 |
| IndexOutOfBoundsException | 인덱스가 범위를 넘어섰을 때 |
| ConcurrentModificationException | 허용하지 않는 동시 수정이 발견됐을 때 |
| UnsupportedOperationException | 호출한 메서드를 지원하지 않을 때 |

<br/>

## 추상화 수준에 맞는 예외를 던져라 ( 아이템 73 )

<br/>


## 메서드가 던지는 모든 예외를 문서화하라 ( 아이템 74 )
> 검사 예외는 항상 따로따로 선언하고, 각 예외가 발생하는 상황을 자바독의 @throws 태그를 사용하여 정확히 문서화하자.

<br/>

## 예외의 상세 메시지에 실패 관련 정보를 담으라 ( 아이템 75 )

<br/>

## 가능한 한 실패 원자적으로 만들어라 ( 아이템 76 )
> 호출된 메서드가 실패하더라도 해당 객체는 메서드 호출 전 상태를 유지해야 한다.

<br/>

## 예외를 무시하지 말라 ( 아이템 77 )
> 예외를 무시하면 디버깅 할 방법이 없어진다.


<br/>


```JAVA
try {
... (로직코드)
} catch (SomeException e) {
}
```

- 위 예시처럼 catch 로직을 비우면 예외가 존재할 이유가 없다.
- 이럴 경우 어느 위치에서 어떤 이유로 예외가 생겼는지 디버깅 할 길이 전혀없다. 그러므로 반드시 예외 처리 로직에는 무언가를 남겨야 한다.
- 단 저자는 예외를 무시해야 하는 경우가 있으며, 예외를 무시하기로 했다면 catch 블록 안에 그렇게 결정한 이유를 주석으로 남기고 예외 변수의 이름도 ignored로 바꿔야 한다.

```JAVA
int numColors = 4;
try {
  numColors = f.get(1L, TimeUnit.SECONDS);
} catch (TimeoutException | ExecutionException ignored) {
  
}
```
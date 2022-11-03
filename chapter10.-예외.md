# chapter10. 예외

## 사전지식
![java예외](https://user-images.githubusercontent.com/91730236/199632792-f52424ad-812a-4dce-a0ab-565318478223.png)

#### 검사와 비검사
- Java의 예외처리는 Throwable을 모두 상속하고 있으며 크게 Exception과 Error로 나뉜다.
- Exception은 Checked형의 `검사 예외`이고,
- Error, RuntimeException은 UnChecked형의 `비검사 예외`이다.

#### 검사 예외
- 개발자가 명시해야 하는 부분은 검사 예외인 Exception으로 어플리케이션 수행 중에 일어날법한 예외를 검사하고 대비하라는 목적으로 사용한다,
- 대표적으로 InterruptedException이며 sleep() 메서드는 interrupt() 함수 호출 시 interruptedException이 발생 할 수 있으니 대비해야 한다.
- 과도하게 예외 검출을 하면 시스템의 성능이 떨어진다.

#### 비검사 예외
- Error는 시스템적인 예외를 의미하고 개발자가 예외를 잡지 말라고 하며 심각한 상황에서 발생하는 예외를 의미한다.
- 일반적으로 JVM이 자원부족, 불변식 깨짐 등 더 이상 수행을 계속할 수 없는 상황을 나타낼 때 사용한다.
- Exception을 상속 받았지만 RuntimeException은 Unckecked로 비검사 예외이다.


<br/>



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

- java에서 문제 상황을 알리는 타입(throwable)으로 `검사 예외`, `런타임 예외`, `에러`를 제공한다. 각각의 사용에 대한 기준은 아래와 같다.
  - 호출하는 쪽에서 복구하리라 여겨지는 상황이라면 검사 예외를 사용하라.
  - 프로그래밍 오류를 나타낼 때는 런타임 예외를 사용하자
  - Error 클래스를 상속해 하위 클래스를 만드는 일은 업계에 널리 퍼진 규약처럼 사용하지 않는다.

- 대부분 구현하는 비검사 throwable은 모두 RuntimeException의 하위 클래스여야 한다.
- Error는 상속하지 말아야 할 뿐 아니라, throw 문으로 직접 던지는 일도 없어야 한다. ( AssertionError는 예외다. )

- `검사 예외`를 사용시 주의사항
  - 검사 예외는 일반적으로 복구할 수 있는 조건일 때 발생한다. 따라서 호출자가 예외 상황에서 벗어나는 데 필요한 정보를 알려주는 메서드를 함께 제공하는 것이 중요하다.

<br/>

## 필요 없는 검사 예외 사용은 피하라 ( 아이템 71 )
> API 호출자가 예외 상황에서 복구할 방법이 없다면 비검사 예외를 던지자.  
> 복구가 가능하고 호출자가 그 처리를 해주길 바란다면, 옵셔널을 고민하고, 옵셔널만으로는 충분한 정보를 제공할 수 없을 때만 검사 예외를 던지자.

- 프로그래머가 의미있는 조치를 취할 수 있거나, API를 제대로 사용해도 발생할 수 있는 예외라면 검사 예외를 사용하는 것을 고려할 수 있다.
- 다만 위 상황에 해당하지 않는다면 비검사 예외를 사용하는 것이 좋다.
- 검사 예외를 사용할 때 검사 예외가 단 하나뿐이라면 오직 그 예외 때문에 API 사용자는 try catch 블록을 추가해야하고 스트림에서 직접 사용하지 못하게 된다. 이런 상황에서는 검사 예외를 안던지는 방법을 고민해 볼 수 있다.
  - 예외 대신 적절한 결과 타입을 담은 옵셔널을 반환하는 것!
  - 검사 예외를 던지는 메서드를 2개로 쪼개 비검사 예외로 바꾸는 방법도 있다.
  ```JAVA
  // 리팩터링 전
  try{
    obj.action(args);
  } catch( TheCheckedException e ) {
     ...// 예외 상황에 대처한다.
  }
  ```
  ```JAVA
  // 리팩터링 후
  if(obj.actionPermitted(args)) { // 상태 검사 메서드를 사용한다.
    obj.action(args);
  } else {
    ....// 예외 상황에 대처한다.
  }
  ```
  - 다만 위 리팩터링 방법은 상태 검사 메서드를  사용할 때 발생 할수 있는 문제점을 가지게 된다.
  - 가령 외부에서 상태를 변경할 수 있다면 상태 검사 메서드가 정상적으로 동작되지 못하는 경우가 생긴다.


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

- Exception, RuntimeException, Throwable, Error는 직접 재사용하는 것이 아닌, 사용자가 정의한 예외의 추상 클래스라고 생각을 해야한다.

<br/>

## 추상화 수준에 맞는 예외를 던져라 ( 아이템 73 )
> 예외 번역 : 상위 계층에서는 저수준 예외를 잡아 자신의 추상화 수준에 맞는 예외로 바꿔 던진다.  
> 예외 연쇄 : 문제의 근본 원인인 저수준 예외를 고수준 예외에 실어 보내는 방식이다.

```JAVA
// 예외 번역
try {
  ... // 저수준 추상화를 이용한다.
} catch (LowerLevelException e) {
  throw new HigherLevelException(...);
}
```
```JAVA
// 예외 연쇄
try {
  ... // 저수준 추상화를 이용한다.
} catch (LowerLevelException cause) {
  throw new HigherLevelException(cause); // 저수준 예외를 고수준 예외에 실어 보낸다.
}
```
```JAVA
// 예외 연쇄용 생성자
class HigherLevelException extends Exception {
  HigherLevelException(Throwable cause) {
    super(cause);
  }
}
```


<br/>


## 메서드가 던지는 모든 예외를 문서화하라 ( 아이템 74 )
> 검사 예외는 항상 따로따로 선언하고, 각 예외가 발생하는 상황을 자바독의 @throws 태그를 사용하여 정확히 문서화하자.

- 메서드에서 직접적으로 Exception이나 Thrwable을 던진하고 선언해서는 안된다. 같은 맥락에서 발생할 여지가 있는 다른 예외들까지 삼켜버릴 수 있어 API 사용성을 크게 떨어뜨린다.
- 위 예외가 제외되는 메서드는 main 메서드다.
- 메서드가 던질 수 있는 예외를 각각 @throws 태그로 문서화하되, 비검사 예외는 메서드 선언의 throws 목록에 넣지 말자. 검사냐 비검사냐에 따라 API 사용자가 해야 할 일이 달라지므로 이 둘을 확실히 구분해주는게 좋다.
- 한 클래스에  정의된 많은 메서드가 같은 이유로 같은 예외를 던진다면 그 예외를 (각각의 메서드가 아닌) 클래스 설명에 추가하는 방법도 있다. NullPointerException이 가장 흔한 사례다.

<br/>

## 예외의 상세 메시지에 실패 관련 정보를 담으라 ( 아이템 75 )
> 실패의 순간을 포착하려면 발생한 예외에 관여된 모든 매개변수와 필드의 값을 실패 메시지에 담아야 한다.  

- 예외에 관련된 모든 매개변수와 필드의 값을 실패 메시지에 담되 너무 장황할 필요는 없다. 오히려 명료해야 한다.
- 보안과 관련된 정보는 담아서는 안된다. ( 당연 )
- 실패를 적절히 포착하려면 필요한 정보를 예외 생성자에서 모두 받아서 상세 메시지까지 미리 생성해놓는 방법도 괜찮다 -> 이런 방식을 사용하면 API 사용자에게 던지는 메시지도 일관성이 생긴다.
```JAVA
public  IndexOutOfBoundsException(int lowerBound, int upperBound, int index) {
  // 실패를 포착하는 상세 메시지를 생성한다.
  super(String.format("최소값: %d, 최대값: %d, 인덱스: %d", lowerBound, upperBound, index));

  // 프로그램에서 이용할 수 있도록 실패 정보를 저장해 둔다.
  this.lowerBound = lowerBound;
  this.upperBound = upperBound;
  this.index = index;
}
```

<br/>

## 가능한 한 실패 원자적으로 만들어라 ( 아이템 76 )
> 호출된 메서드가 실패하더라도 해당 객체는 메서드 호출 전 상태를 유지해야 한다.

- 불변 객체를 반든다. 메서드가 실패하면 새로운 객체가 만들어지지는 않을 수 있으나 기존 객체가 불안정한 상태를 가지는 일은 절대 없다.
- 가변 객체의 메서드를 실패 원자적으로 만드는 가장 흔한 방법은 작업 수행에 앞서 매개변수의 유효성을 검사하는 것이다.
```JAVA
public Object pop(){
  if( size == 0 ) {
    throw new EmptyStackException();
    Object result = elements[--size];
    elements[size] = null; // 다 쓴 참조 해제
    return result;
  }
}
```
- 실패할 가능성이 있는 모든 코드를, 객체의 상태를 바꾸는 코드보다 앞에 배치하도록 한다.
- 작업 도중 발생하는 실패를 가로채는 복구코드를 작성하여 작업 전 상태로 되돌리는 방법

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
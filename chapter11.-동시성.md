# chapter11. 동시성

<br/>

## 사전지식
- [프로세스와 쓰레드](https://github.com/t0e8r1r4y/blogContents/blob/main/OSConcepts/ProcessAndThread.md)
- 쓰레드와 [동시성제어](https://github.com/t0e8r1r4y/blogContents/blob/main/OSConcepts/Concurrency.md)
- 특정 언어에만 종속되는 이야기가 아니기 때문에 보편적인 개념과 언어적 특성을 구분해서 정리하는게 중요해보인다.
- 너무 깊이를 추구하면 논문이나 커널, 운영체제까지 deep하게 가야되므로, 어플리케이션 개발 단계에서는 관련 라이브러리의 동작 정도만 이해하는게 좋다.
- java spring과 관련해서는 관련 스택을 정리하였습니다. [링크](https://github.com/t0e8r1r4y/springframework/tree/main/Concurrency)

<br/>

## 공유 중인 가변 데이터는 동기화해 사용하라 ( 아이템 78 )

<br/>

## 과도한 동기화는 피하라 ( 아이템 79 )

<br/>

## 스레드보다는 실행자, 태스크, 스트림을 애용하라 ( 아이템 80 )

<br/>

## wait와 notifiy보다는 동시성 유틸리티를 애용하라 ( 아이템 81 )

<br/>

## 스레드 안전성 수준을 문서화하라 ( 아이템 82 )


<br/>


## 지연 초기화는 신중히 사용하라 ( 아이템 83 )


<br/>



## 프로그램의 동작을 스레드 스케줄러에 기대지 말라 ( 아이템 84 )
> 견고성과 이식성을 모두 해치는 행위다.  
> Thread.yield와 thread 우선순위에 의존해서도 안된다.

- 정확성이나 성능이 스레드 스케줄러에 따라 달라지는 프로그램이라면 다른 플랫폼에 이식하기 어렵다.
- 스레드는 당장 처리해야 할 작업이 없다면 실행해서는 안된다. 그래서 thread pool 크기를 적절히 설정하고 작업은 짧게 유지해야 된다.
- 스레드는 `busy waiting` 상태가 되면 안 된다. 특히 스케줄링 우선순위에 따라서 우선순위가 낮은 쓰레드는 시스템에 hang이 걸릴 수 있다.
- 이럴경우 Thread.yield 메서드를 사용해서 해결하려고하면 이식성이 떨어질 수 있다.

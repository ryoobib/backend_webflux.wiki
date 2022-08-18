# Spring weblfux

Spring 5에서 새롭게 추가된 모듈이다.

Webflux는 클라이언트-서버 구조에서 reactive 스타일의 어플리케이션 개발을 도와주는 모듈이다.

## 사용 이유

배달의 민족에서는 가게 노출 시스템에 WebFlux를 도입하였다. 가게 노출 시스템은 배달의 민족 앱 내에서도 가장 많은 트래픽을 소화하는 시스템이다. 

하나의 사용자 요청을 처리하기 위해 수십여개의 외부 시스템에 대한 요청이 필요한 시스템에서 어떻게 가장 빠르게 응답을 줄 수 있을까? 수많은 요청을 처리해야 할 때, 어떻게 스레드 지옥에서 벗어날 수 있을까?  

이 물음에 대한 해결 방안 중 하나가 WebFlux이다. 기존의 spring MVC 에서는 하나의 요청에 하나의 스레드로 처리하기 때문에 트래픽이 몰리면 많은 스레드가 생겨난다. 그리고 스레드가 전환될 때 컨텍스트 스위칭 비용이 발생하게 되는데, 스레드의 수가 많을 수록 비용이 커지게 되어 적절한 스레드의 수를 유지해야 하는 문제가 발생한다. 반면에 WebFlux는 이벤트 기반의 asyn + non-blocking 방식으로 리소스를 효율적으로 사용한다.

무조건적으로 WebFlux가 빠르고 좋은 것은 아니다. WebFlux 프로젝트의 비즈니스 로직이 모두 async + non-blocking 방식이라면 빠르지만 이렇게 되기는 쉽지 않다. 

## 특징

- Netty 지원
> NIO ( Non-Blocking Input Output ) 클라이언트-서버 프레임워크
- 비동기 non-blocking 방식
- back pressure

### Netty

기존의 소켓 프로그래밍은 클라이언트가 접속하게 되면 스레드를 할당해야 하는데, 많은 클라이언트가 접속하게 될 경우 그 숫자만큼 스레드를 생성해야 해서 리소스의 낭비로 이어지고, 컨텍스트 스위칭과 관련한 문제와 입출력 데이터에 관련한 무한 대기 현상이 발생하는 문제가 있었다.

이러한 네트워크 문제 때문에 등장한 것이 NIO 방식이다.

네트워크 리소스 사용률을 세부적으로 제어하는 Non-blocking 호출이 포함되어 있어, 내부적으로 시스템의 이벤트 통지 API를 이용해 Non-blocking 소켓을 등록하면 해당 소켓의 정보를 통해 무한 대기 현상을 피할 수 있다.

![image](https://user-images.githubusercontent.com/61505572/185287292-5871aab1-fd9f-44f3-a17b-426a61b36172.png)

> 이미지 출처 : https://narup.tistory.com/118

위의 그림에서 볼 수 있듯이, Selector에서 입출력을 하고 있는 소켓의 집합 상태를 확인하기 위해 이벤트 통지 API를 사용하기 때문에 클라이언트 당 스레드를 생성하지 않고, 필요할 때마다 스레드에게 통지한다. 이를 통해 비동기적인 통신 구조를 갖출 수 있으며, 적은 수의 스레드로 더 많은 connection을 가질 수 있어서 메모리 측면에서 효율적이고 컨텍스트 스위칭에 대한 오버헤드가 줄어들게 된다.


* 특징

1. 디자인

단일 API로 blocking과 non-blocking 방식의 여러 전송 유형을 지원하며, 단순하지만 강력한 스레딩 모델을 제공한다.

2. 이용 편의성

JDK 5/6+을 제외한 추가 의존성이 필요 없다.

3. 성능

코어 자바 API 보다 높은 처리량과 짧은 지연시간을 갖는다. 폴링과 재사용을 통한 리소스 소비를 감소시켰고, 메모리 복사를 최소화하였다.

> 폴링이란? <br/> 프로그램이 충돌 회피 또는 동기화 처리 등을 목적으로 다른 프로그램의 상태를 주기적으로 검사하여 일정한 조건을 만족할 때 송수신 등의 자료 처리를 하는 방식이다.

4. 견고성

저속, 고속 또는 과부하 연결로 인한 OOM이 잘 발생하지 않는다.

> OOM 이란? <br/> out of memory의 줄임말로 어플리케이션이 대량의 메모리를 이용하여 시스템 메모리가 부족해지면, os에 따라 해당 어플리케이션은 강제로 종료된다.

요청을 처리하는 스레드 수가 굉장히 적기 때문에 고속 네트워크 상의 NIO 어플리케이션에서 일반적인 읽기/쓰기 비율 불균형이 발생하지 않는다.

5. 보안

완벽한 SSL/TLS 을 지원한다.

* 구성 요소

**Channel**

하나 이상의 이상의 입출력 작업을 수행할 수 있는 하드웨어 장치, 파일, 네트워크 소켓, 프로그램 컴포넌트와 같은 엔티티에 대한 open 연결을 뜻한다.

**Callback**

다른 메소드로 자신에 대한 참조를 제공하는 메소드이다. 이벤트를 처리할 때 Netty 내부적으로 콜백을 이용하는데, 이때 ChannelHandler 인터페이스를 통해 이벤트를 처리한다.

**Future**

작업이 완료가 될 경우, 어플리케이션에 알린다. 작업이 완료되는 미래의 어떤 시점에 그 결과를 접근할 수 있게 해준다. 하지만 자바의 Future는 결과를 얻기 위해서는 반드시 blocking해야 한다. 그래서 Netty는 non-blocking 작업이 실행되었을 때 이용할 수 있는 자체 구현 ChannelFuture를 제공한다.

**Event와 Handler**

Netty는 작업 상태의 변화를 알리기 위해 이벤트를 이용하고, 발생한 이벤트를 기준으로 Handler를 통해 트리거한다.

**Event Loop**

유저가 입출력을 요구할 경우의 흐름

![image](https://user-images.githubusercontent.com/61505572/185289611-77f6cbc2-e87d-4bab-9238-7e44562d6a48.png)

> 이미지 출처 : https://narup.tistory.com/118

**PipeLine**

이벤트 루프에서 이벤트를 받아 핸들러에게 전달하는 역할

![image](https://user-images.githubusercontent.com/61505572/185289677-de92dc32-91f0-4554-a7f7-ecdb4baaa9a1.png)

> 이미지 출처 : https://narup.tistory.com/118

**정리**

![image](https://user-images.githubusercontent.com/61505572/185289745-ec891e1e-9dab-49e7-8820-773c34a5c016.png)

> 이미지 출처 : https://narup.tistory.com/118

### Back Pressure

빠른 Publisher - 느린 Subscriber 문제를 해결하는 원리이다.

Publisher의 일방적 데이터 push가 아니라, Subscriber가 처리할 수 있을 만큼의 데이터만 Subscriber의 요청에 의해서 전달해주는 것이다.

## 1. Spring Webflux vs. Spring MVC

* Spring MVC

하나의 요청에 하나의 스레드가 할당된다.

sync + blocking 방식으로 동작한다.

* Spring WebFlux

여러 요청에 하나의 스레드가 할당된다.

async + non-blocking 방식으로 동작한다.

## 2. DB

non-blocking으로 동작하기 위해 webflux를 사용하는데, DB가 blocking 방식이라면 WebFlux를 사용할 이유가 없다. 그래서 reactive를 지원하는 DB를 사용해야 하는데, 본 프로젝트에서는 MongoDB를 사용했다.

## 3. 리액터

Spring WebFlux에서 사용하는 Reactive 라이브러리가 리액터이다. 리액터는 Reactive Streams의 구현체이다.

* Flux

0 ~ N개의 데이터 전달

* Mono

0 ~ 1개의 데이터 전달

Flux도 0 ~ 1개의 데이터 전달이 가능하지만, Mono가 존재하는 이유는 무엇일까? 데이터 요청에 대한 결과가 있을 수도 없고 하나의 결과 값만 받는 것이 분명한 경우, List나 Array를 사용하지 않는 것처럼 다중 결과 값이 아닌 하나의 결과만 받게 될 경우 Mono를 사용한다.
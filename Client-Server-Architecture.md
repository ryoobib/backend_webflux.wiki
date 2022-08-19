# Client-Server 아키텍처

![image](https://user-images.githubusercontent.com/61505572/185621262-7b11be2d-11e0-4e61-9c0f-8d6b2c25dd9e.png)

![image](https://user-images.githubusercontent.com/61505572/185623047-60afeb60-6013-4f35-a092-00b80fdcfc13.png)


1. Client가 요청을 보낸다.
2. Spring Security에서 url을 먼저 캐치한다.
3. Spring Security를 통과한 url은 Netty 서버로 전달된다.
4. Netty 서버는 이벤트 루프 기반으로 동작한다.
5. Netty 서버에서 HttpHandler를 통해 DispathcerHandler에게 요청을 위임한다.
6. DispatcherHandler는 DispatcherServlet과 유사한 역할을 한다. 따라서 RouterFunction Mapping을 통해 url을 갖는 router를 찾고, RouterFucntion Adapter에게 실질적으로 찾아오라고 시킨다.
7. Router 클래스의 route()를 실행한다.
8. 연관된 Handler 클래스를 찾아 실행한다.
9. 연관된 Service 클래스를 찾아 실행한다.
10. 연관된 Repository 클래스를 찾아 실행한다.
11. Docker 컨테이너로부터 데이터를 읽거나 써야 한다면, Docker Demon에게 REST API로 요청한다.
12. Docker Demon은 MongoDB에서 값을 찾는다. 
13. 역순으로 클라이언트에게 결과를 반환한다.

Node.js와 마찬가지로 reactive programming이기에 event loop 방식으로 동작한다.

따라서 한 개의 요청에 한 개의 스레드가 할당 되는 것이 아니라, 여러 개의 요청에 한 개의 스레드가 할당된다. 본 프로젝트에서는 3개의 thread가 돌고 있다. 읽기/쓰기 작업 같이 백그라운드에서 동작하는 요청은 스레드 풀에 있는 스레드에게 할당하고 처리된 작업은 태스크 큐로 넘어간다. 이벤트 루프가 태스크 큐에 있는 작업을 다시 콜스택에 올리면서 결과가 최종적으로 클라이언트에게 돌아간다. 

## 정리!

1. 클라이언트가 요청을 보낸다.
2. Netty 서버의 이벤트 루프에 의해 스레드 풀에 있는 스레드에게 작업을 할당한다.
3. 작업이 완료되면 태스크 큐로 옮긴다.
4. 이벤트 루프가 콜스택으로 태스크를 올린다.
5. 콜스택에 있던 콜백을 실행함으로써 클라이언트에게 결과를 반환한다.

따라서 여러 요청을 동시에 처리할 수 있다.

https://dreamchaser3.tistory.com/12

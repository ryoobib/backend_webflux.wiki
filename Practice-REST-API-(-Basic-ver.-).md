# WebFlux 기반 REST API 구현

## 1. 의존성 추가하기

```` bash
plugins {
    id 'org.springframework.boot' version '2.7.1'
    id 'io.spring.dependency-management' version '1.0.11.RELEASE'
    id "org.springdoc.openapi-gradle-plugin" version "1.3.4"
    id 'java'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'
sourceCompatibility = '11'

configurations {
    compileOnly {
        extendsFrom annotationProcessor
    }
}

repositories {
    mavenCentral()
}

dependencies {

    implementation 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive' 
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
    implementation 'org.springframework.boot:spring-boot-starter-webflux'

    compileOnly 'org.projectlombok:lombok'

    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'io.projectreactor:reactor-test'


}

tasks.named('test') {
    useJUnitPlatform()
}
````

## 2. Router 작성하기

```` bash

@Configuration
public class UserRouter {

  @Bean
  public RouterFunction<ServerResponse> routeUser(UserHandler userHandler) {
    return RouterFunctions
        .route(GET("/api/user")
        , userHandler::getAllUser)
        .andRoute(GET("/api/user/{id}")
        , userHandler::getUser)
        .andRoute(POST("api/user")
        , userHandler::createUser)
        .andRoute(PUT("api/user/{id}")
        , userHandler::modifyUser)
        .andRoute(DELETE("api/user/{id}")
        , userHandler::deleteUser);
  }
}
````

Router 클래스는 Controller에서의 endpoint와 http mehtod 매핑을 담당한다.

## 3. Handler 작성하기

```` bash

@Component
public class UserHandler {

  private final UserRepository userRepository;

  public UserHandler(UserRepository userRepository) {
    this.userRepository = userRepository;
  }


  public Mono<ServerResponse> getAllUser(ServerRequest request) {
    return ServerResponse.ok()
        .contentType(MediaType.APPLICATION_JSON)
        .body(userRepository.findAll(), User.class);
  }

  public Mono<ServerResponse> getUser(ServerRequest request) {
    String id = request.pathVariable("id");

    return userRepository.findById(id)
        .flatMap(user -> ServerResponse.ok()
            .contentType(MediaType.APPLICATION_JSON)
            .body(fromValue(user))
        ).switchIfEmpty(ServerResponse.notFound().build());
  }

  public Mono<ServerResponse> createUser(ServerRequest request) {
    Mono<User> unsavedUser = request.bodyToMono(User.class);

    return unsavedUser
        .flatMap(user -> userRepository.save(user)
            .flatMap(savedUser -> ServerResponse.accepted()
                .contentType(MediaType.APPLICATION_JSON)
                .body(fromValue(savedUser))
            )
        ).switchIfEmpty(ServerResponse.status(HttpStatus.NOT_ACCEPTABLE).build());
  }

  public Mono<ServerResponse> modifyUser(ServerRequest request) {
    Mono<User> unsavedUser = request.bodyToMono(User.class);
    String id = request.pathVariable("id");

    Mono<User> updatedUser = unsavedUser.flatMap(user ->
        userRepository.findById(id)
            .flatMap(oldUser -> {
              user.setId(id);
              return userRepository.save(user);
            }));

    return updatedUser
        .flatMap(user ->
        ServerResponse.accepted()
            .contentType(MediaType.APPLICATION_JSON)
            .body(fromValue(user))
        ).switchIfEmpty(ServerResponse.notFound().build());
  }

  public Mono<ServerResponse> deleteUser(ServerRequest request) {
    String id = request.pathVariable("id");
    Mono<Void> deleted = userRepository.deleteById(id);

    return ServerResponse.ok()
        .contentType(MediaType.APPLICATION_JSON)
        .body(deleted, Void.class);
  }
}

````

서비스 로직을 분리하지 않은 초기 버전 코드입니다.

## 4. Repository 작성하기

```` bash
@Repository
public interface UserRepository extends ReactiveMongoRepository<User, String> {

  Mono<User> findByName(String name);

  Boolean existsByName(String name);
}
````

## 5. User 작성하기

```` bash

@Getter
@Setter
@Document
public class User {

  @Id
  private String id;
  private String name;
  private String email;
  private String password;
}

````

몽고디비는 @Entity 어노테이션이 아닌 @Document 어노테이션을 작성해야 한다. PK로 사용할 필드에 @Id 를 붙여줘야 한다. 

> Integer나 Long으로 데이터 타입을 했을 때, auto-increment가 되지 않았다. 그래서 String 으로 변경하였다.


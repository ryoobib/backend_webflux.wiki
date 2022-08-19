# 스프링 시큐리티 적용하기

spring security 적용 후의 흐름은 다음과 같다.

1. api/user/login url을 통해 name, password를 POST 요청한다.
2. 로그인 후, token을 발급한다.
3. 토큰을 이용해 원하는 서비스를 호출한다.

## 1. build.gradle 의존성 추가하기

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


    implementation 'org.springdoc:springdoc-openapi-webflux-ui:1.6.9'

    compileOnly 'org.projectlombok:lombok'

    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'io.projectreactor:reactor-test'
    
    // 아래 의존성 추가하기
    implementation group: 'io.jsonwebtoken', name: 'jjwt-api', version: '0.11.2'
    implementation group: 'io.jsonwebtoken', name: 'jjwt-impl', version: '0.11.2'
    implementation group: 'io.jsonwebtoken', name: 'jjwt-jackson', version: '0.11.2'
    implementation group : 'com.auth0', name: 'java-jwt', version: '3.14.0'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    testImplementation 'org.springframework.security:spring-security-test'

    annotationProcessor "org.springframework.boot:spring-boot-configuration-processor"
}

tasks.named('test') {
    useJUnitPlatform()
}

````

## 2. SecurityConfig.class 작성하기

```` bash
@Configuration
@RequiredArgsConstructor
@EnableWebFluxSecurity
@EnableReactiveMethodSecurity
public class SecurityConfig {

  private final AuthenticationManager authenticationManager;
  private final SecurityContextRepository securityContextRepository;


  @Value("${app.public_routes}")
  private String[] publicRoutes;

  @Bean
  public ReactiveUserDetailsService userDetailsService(UserRepository userRepository) {
    return username -> userRepository.findByName(username)
        .map(user -> User.withDefaultPasswordEncoder()
            .username(user.getName())
            .password(user.getPassword())
            .authorities(user.getRoles().toArray(new String[0]))
            .build());
  }

  @Bean
  public SecurityWebFilterChain securityWebFilterChain(ServerHttpSecurity http, AuthenticationManager authManager) {
    return http.cors().disable()
        .exceptionHandling()
        .authenticationEntryPoint((swe, e) -> Mono.fromRunnable(() -> {
          swe.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
        })).accessDeniedHandler((swe, e) -> Mono.fromRunnable(() -> {
          swe.getResponse().setStatusCode(HttpStatus.FORBIDDEN);
        })).and()
        .csrf().disable()
        .authenticationManager(authenticationManager)
        .securityContextRepository(securityContextRepository)
        .authorizeExchange()
        .pathMatchers(publicRoutes).permitAll()
        .pathMatchers(HttpMethod.OPTIONS).permitAll()
        .anyExchange().authenticated()
        .and()
        .build();
  }

}

````

보안에 필요한 것들을 작성하는 클래스이다.
- AuthenticationManager
- SecurityContextRepository
- public_routes // 허용할 url

`@EnableReactiveMethodSecurity` 어노테이션은 DefaultMethodSecurityExpressionHandler 클래스를 어플리케이션 컨텍스트에 등록해준다.

**ServerHttpSecurity** <br/>
 스프링 시큐리티의 HttpSecurity와 비슷한 webflux 용 클래스이다. 이 클래스를 이용하여 모든 요청에 대해 인증 여부 체크를 정의할 수 있다. 

SecurityWebFilterChain 클래스를 생성하기 전에 DefaultMethodSecurityExpressionHandler 클래스가 먼저 구성되어야 한다.

`authenticationEntryPoint()` : 어플리케이션이 인증을 요청할 때 해야 할 일들을 정의한다.

`accessDeniedHandler()` : 인증된 사용자가 필요한 권한을 갖고 있지 않을 때, 해야 할 일들을 정의한다.

`@EnableWebFluxSecurity` 어노테이션은 아래와 같이 자동으로 SecurityWebFilterChain 클래스를 구성한다.

```` bash
@Bean
public SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
    http
         .authorizeExchange()
              .anyExchange().authenticated()
                   .and()
              .httpBasic().and()
              .formLogin();
    return http.build();
}
`````
출처: https://sthwin.tistory.com/24 [멋진세계:티스토리]

## 3. AuthenticationManage.class 작성하기

```` bash
@Component
@RequiredArgsConstructor
public class AuthenticationManager implements ReactiveAuthenticationManager {

  private final JwtProvider jwtProvider;

  @Override
  @SuppressWarnings("unchecked")
  public Mono<Authentication> authenticate(Authentication authentication) {
    String authToken = authentication.getCredentials().toString();
    String username = jwtProvider.getUsernameFromToken(authToken);
    return Mono.just(jwtProvider.validateToken(authToken))
        .filter(valid -> valid)
        .switchIfEmpty(Mono.empty())
        .map(valid -> {
          Claims claims = jwtProvider.getAllClaimsFromToken(authToken);
          List<String> rolesMap = claims.get("role", List.class);
          return new UsernamePasswordAuthenticationToken(
              username,
              null,
              rolesMap.stream().map(SimpleGrantedAuthority::new).collect(Collectors.toList())
          );
        });
  }
}

````

## 4. SecurityContextRepository.class 작성하기

```` bash
@Component
public class SecurityContextRepository implements ServerSecurityContextRepository {

  private static final Logger logger = LoggerFactory.getLogger(SecurityContextRepository.class);

  private static final String TOKEN_PREFIX = "Bearer ";

  @Autowired
  private AuthenticationManager authenticationManager;

  @Override
  public Mono save(ServerWebExchange swe, SecurityContext sc) {
    throw new UnsupportedOperationException("Not supported yet.");
  }

  @Override
  public Mono load(ServerWebExchange swe) {
    ServerHttpRequest request = swe.getRequest();
    String authHeader = request.getHeaders().getFirst(HttpHeaders.AUTHORIZATION);
    String authToken = null;
    if (authHeader != null && authHeader.startsWith(TOKEN_PREFIX)) {
      authToken = authHeader.replace(TOKEN_PREFIX, "");
    }else {
      logger.warn(authHeader + " header value");
      logger.warn("couldn't find bearer string, will ignore the header.");
    }
    if (authToken != null) {
      Authentication auth = new UsernamePasswordAuthenticationToken(authToken, authToken);
      return this.authenticationManager.authenticate(auth).map(SecurityContextImpl::new);
    } else {
      return Mono.empty();
    }
  }

}

````

요청이 들어올 때마다 `load` 함수가 동작한다.

## 5. JwtProvider.class 작성하기

```` bash
@Component
@RequiredArgsConstructor
public class JwtProvider {
  @Value("${spring.jwt.secret}")
  private String secret;

  @Value("${spring.jwt.expiration}")
  private String expirationTime;

  private Key key;

  @PostConstruct
  public void init() {
    this.key = Keys.hmacShaKeyFor(secret.getBytes());
  }

  public Claims getAllClaimsFromToken(String token) {
    return Jwts.parserBuilder().setSigningKey(key).build().parseClaimsJws(token).getBody();
  }

  public String getUsernameFromToken(String token) {
    return getAllClaimsFromToken(token).getSubject();
  }

  public Date getExpirationDateFromToken(String token) {
    return getAllClaimsFromToken(token).getExpiration();
  }

  private Boolean isTokenExpired(String token) {
    final Date expiration = getExpirationDateFromToken(token);
    return expiration.before(new Date());
  }

  public String generateToken(User user) {
    Map<String, Object> claims = new HashMap<>();
    claims.put("role", user.getRoles());
    return doGenerateToken(claims, user.getName());
  }

  private String doGenerateToken(Map<String, Object> claims, String username) {
    Long expirationTimeLong = Long.parseLong(expirationTime); //in second
    final Date createdDate = new Date();
    final Date expirationDate = new Date(createdDate.getTime() + expirationTimeLong * 1000);

    return Jwts.builder()
        .setClaims(claims)
        .setSubject(username)
        .setIssuedAt(createdDate)
        .setExpiration(expirationDate)
        .signWith(key)
        .compact();
  }

  public Boolean validateToken(String token) {
    return !isTokenExpired(token);
  }
}
````

JWT 토큰을 만드는 클래스이다.

## 6. PwEncoder.class 작성하기

```` bash
@Component
public class PwEncoder implements PasswordEncoder {

  @Value("${spring.password.encoder.secret}")
  private String secret;

  @Value("${spring.password.encoder.iteration}")
  private Integer iteration;

  @Value("${spring.password.encoder.keylength}")
  private Integer keylength;


  @Override
  public String encode(CharSequence cs) {
    try {
      byte[] result = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA512")
          .generateSecret(new PBEKeySpec(cs.toString().toCharArray(), secret.getBytes(), iteration, keylength))
          .getEncoded();
      return Base64.getEncoder().encodeToString(result);
    } catch (NoSuchAlgorithmException | InvalidKeySpecException ex) {
      throw new RuntimeException(ex);
    }
  }

  @Override
  public boolean matches(CharSequence cs, String string) {
    return encode(cs).equals(string);
  }
}

````

평문으로 넘어온 비밀번호를 암호화해서 저장하고 비교하는 역할을 한다.

## 7. UserRouter.class 에 login() 추가하기

```` bash
  @Bean
  @LoginApiInfo
  public RouterFunction<ServerResponse> login(AuthHandler authHandler) {
    return RouterFunctions
        .route(POST("/api/user/login")
        , authHandler::login);
  }
````

## 8. AuthHandler.class 작성하기

```` bash
@Component
@CrossOrigin
@Slf4j
@RequiredArgsConstructor
public class AuthHandler {

  private final SecurityService securityService;

  public Mono<ServerResponse> login(ServerRequest request) {
    Mono<Request> dto = request.bodyToMono(Request.class);

    Mono<Token> response =  dto
        .flatMap(d -> securityService.authenticate(d.getName(), d.getPassword())
        .map(token -> {
          Token t = new Token();
          BeanUtils.copyProperties(token, t);
          return t;
        }));
    return ServerResponse.ok().body(response, Token.class);
  }
}
````

login() 기능을 담당하는 핸들러를 만든다. 

## 9. SecurityService.class 작성하기

```` bash
@Component
@RequiredArgsConstructor
public class SecurityService implements Serializable {
  private final UserRepository userRepository;
  private final PasswordEncoder passwordEncoder;

  @Value("${spring.jwt.secret}")
  private String secret;

  @Value("${spring.jwt.expiration}")
  private String defaultExpirationTimeInSecondsConf;

  public Token generateAccessToken(User user) {
    var claims = new HashMap<String, Object>() {{
      put("role", user.getRoles());
    }};

    return doGenerateToken(claims, user.getName(), user.getId());
  }

  private Token doGenerateToken(Map<String, Object> claims, String issuer, String subject) {
    var expirationTimeInMilliseconds = Long.parseLong(defaultExpirationTimeInSecondsConf) * 1000;
    var expirationDate = new Date(new Date().getTime() + expirationTimeInMilliseconds);

    return doGenerateToken(expirationDate, claims, issuer, subject);
  }

  private Token doGenerateToken(Date expirationDate, Map<String, Object> claims, String issuer, String subject) {
    var createdDate = new Date();
    var token = Jwts.builder()
        .setClaims(claims)
        .setIssuer(issuer)
        .setSubject(subject)
        .setIssuedAt(createdDate)
        .setId(UUID.randomUUID().toString())
        .setExpiration(expirationDate)
        .signWith(SignatureAlgorithm.HS256, Base64.getEncoder().encodeToString(secret.getBytes()))
        .compact();

    return Token.builder()
        .token(token)
        .issuedAt(createdDate)
        .expiresAt(expirationDate)
        .build();
  }

  public Mono<Token> authenticate(String username, String password) {
    return userRepository.findByName(username)
        .flatMap(user -> {
          if (!user.isEnabled())
            return Mono.error(new ApiException(ApiExceptionEnum.DUPLICATION_VALUE_EXCEPTION));

          if (!passwordEncoder.encode(password).equals(user.getPassword()))
            return Mono.error(new ApiException(ApiExceptionEnum.BAD_REQUEST_EXCEPTION));

          return Mono.just(generateAccessToken(user).toBuilder()
              .userId(user.getId())
              .build());
        })
        .switchIfEmpty(Mono.error(new ApiException(ApiExceptionEnum.USER_NOT_FOUND_EXCEPTION)));
  }
}
````

토큰을 생성한다.

## 10. UserHandler.class의 getUser() 수정하기

```` bash
@PreAuthorize("hasRole('USER')")
  public Mono<ServerResponse> getUser(ServerRequest request) {


    Mono<User> user = request.principal()
        .flatMap(auth -> userService.getUserById(auth.getName()));


    return ServerResponse.ok()
        .contentType(MediaType.APPLICATION_JSON)
        .body(user, User.class);
  }
````

token에서 user의 정보를 가져오기 위해서 위에 보이는 로직으로 처리했다.

## 데모

* 회원가입
![image](https://user-images.githubusercontent.com/61505572/185614268-08204494-c17f-4cb1-9643-2e2d8ddbe699.png)

* 로그인하기
![image](https://user-images.githubusercontent.com/61505572/185614334-6bae60d5-9a30-48f5-8943-b71e4be5c941.png)

* 유저 정보 불러오기
![image](https://user-images.githubusercontent.com/61505572/185614238-7f4dd193-b7ae-4dbd-b9d9-fb7cc701605e.png)

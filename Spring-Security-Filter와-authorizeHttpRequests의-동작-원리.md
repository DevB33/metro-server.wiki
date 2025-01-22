# 문제 상황

특정 경로에 대해서는 인증을 위한 **Custom Filter이 영향을 미치지 않기**를 원했습니다. <br/>
그래서 `SecurityConfig.java`를 다음과 같이 작성했습니다.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity, AccessTokenProvider jwtProvider) throws Exception {
        httpSecurity
                .csrf(AbstractHttpConfigurer::disable)
                .httpBasic(AbstractHttpConfigurer::disable)
                .authorizeHttpRequests(authorize -> authorize
                        .requestMatchers("/auth/login", "/h2-console/**").permitAll()
                        .anyRequest().authenticated()
                )
                .headers((headerConfig) ->
                        headerConfig.frameOptions((frameOptionsConfig -> frameOptionsConfig.disable())))
                .addFilterBefore(
                        new AuthenticationFilter(jwtProvider),
                        UsernamePasswordAuthenticationFilter.class
                );

        return httpSecurity.build();
    }
}
```

authorizeHttpRequests를 위와 같이 사용하였습니다. <br/>
하지만 해당 경로의 API는 계속 AuthenticationFilter에서 **예외를 던졌습니다**.<br/>
해당 Filter는 헤더에서 JWT를 추출하여 인증 과정을 진행합니다.<br/>

이에 대한 문제가 있어서 Spring Security Filter 순서와 `authorizeHttpRequest`에 대해 학습했습니다.

<br/>

# Spring Security

### Spring Security Filters

![security1](https://github.com/user-attachments/assets/b776a2c9-babc-4958-b1de-810ee3c2e18e)

- `DelegatingFilterProxy`가 빈으로 등록되어 Spring Filter에 들어가 있습니다
    - 내부적으로 Filter 자료형의 delegate가 있고 이는 FilterChainProxy입니다
- `FilterChainProxy` 도 빈으로 등록되어 내부적으로 FilterChain을 가집니다
    - 전체 Filter Chain을 실행시키는 메서드를 구현하고 있습니다
- `SecurityFilterChain`은 내부적으로 `matches`와 `getFilters` 메서드를 가집니다

![security2](https://github.com/user-attachments/assets/a69abbae-879a-4512-80b3-544cdcf30053)

- 위의 필터에서 AuthenticationManager를 통해 인증 할지 안 할지 정합니다
- 이를 통해 인증이 진행되고 Authenticated에 따라 어떤 작업을 할 지 정해집니다

### authorizeHttpRequest에서 authenticated() 하기

```java
public AuthorizeHttpRequestsConfigurer<H>.AuthorizationManagerRequestMatcherRegistry authenticated() {
    return this.access(AuthenticatedAuthorizationManager.authenticated());
}
```

- authenticated 메서드가 AuthenticationManager의 동작을 제어합니다
- 이를 통해 위의 구현에서 인증 로직이 실행되는 URL을 지정할 수 있게 됩니다

<br/>

# 해결 방법

### Filter에 화이트 리스트 추가하기

```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {

    if (isWhitelisted(request.getRequestURI())) {
        filterChain.doFilter(request, response);
        return;
    }

    /* 인증 로직 */
}

private boolean isWhitelisted(String path) {
    for (Pattern pattern : WHITE_LIST) {
        if (pattern.matcher(path).matches()) {
            return true;
        }
    }
    return false;
}
```

위와 같이 통과되어야 하는 경로에 대한 Pattern을 가지고 체크했습니다. <br/>
이를 통해 **Filter에 들어가더라도 빠져나올 수 있게** (인증이 처리되지 않도록) 구현할 수 있습니다.

```java
@Override
protected boolean shouldNotFilter(HttpServletRequest request) {
    String path = request.getRequestURI();
    for (Pattern pattern : WHITE_LIST) {
        if (pattern.matcher(path).matches()) {
            return true;
        }
    }
    return false;
}
```

위와 같이 `OncePerRequestFilter`의 `shouldNotFilter`를 구현해도 됩니다.

### `AbstractAuthenticationProcessingFilter`  상속 받기

```java
public class AuthenticationFilter extends AbstractAuthenticationProcessingFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {
            /* 인증 로직 */
    }
}
```

위와 같이 통과되어야 하는 경로에 대해서 통과하며 제대로 실행됩니다.
이를 통해 **인증에 관한 Filter 자체에 들어가지 않도록** 구현할 수 있습니다.
하지만 보통의 구현 방식에서는 이를 사용하지 않습니다. (왜 그럴까요..?)

<br/>

# 출처
[Spring Security Docs](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
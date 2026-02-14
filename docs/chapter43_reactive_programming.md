# Chapter 43: Reactive Programming with Spring Boot

## Introduction to Reactive Programming

Reactive programming is a programming paradigm that focuses on asynchronous data streams and the propagation of change. This chapter covers building reactive applications using Spring Boot, Reactor, and WebFlux.

### Key Topics Covered

- Reactive programming concepts and principles
- Spring WebFlux for reactive web applications
- Reactor library fundamentals
- Non-blocking I/O operations
- Reactive Streams specification
- Error handling in reactive applications
- Testing reactive code
- Integration with databases

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ReactiveApplication {
    public static void main(String[] args) {
        SpringApplication.run(ReactiveApplication.class, args);
    }
}
```

## Spring WebFlux Fundamentals

### WebFlux Configuration

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.web.reactive.config.EnableWebFlux;
import org.springframework.web.reactive.function.server.RouterFunction;
import org.springframework.web.reactive.function.server.ServerResponse;

@SpringBootApplication
@EnableWebFlux
public class WebFluxApplication {
    public static void main(String[] args) {
        SpringApplication.run(WebFluxApplication.class, args);
    }
}
```

### Router Functions

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.reactive.function.server.RouterFunction;
import org.springframework.web.reactive.function.server.ServerResponse;

import static org.springframework.web.reactive.function.server.RequestPredicates.*;
import static org.springframework.web.reactive.function.server.RouterFunctions.route;

@Configuration
public class RouterConfig {
    
    @Bean
    public RouterFunction<ServerResponse> userRoutes(UserHandler handler) {
        return route(GET("/users"), handler::getAllUsers)
                .andRoute(GET("/users/{id}"), handler::getUserById)
                .andRoute(POST("/users"), handler::createUser)
                .andRoute(PUT("/users/{id}"), handler::updateUser)
                .andRoute(DELETE("/users/{id}"), handler::deleteUser);
    }
}
```

### Handler Functions

```java
import org.springframework.stereotype.Component;
import org.springframework.web.reactive.function.server.ServerRequest;
import org.springframework.web.reactive.function.server.ServerResponse;
import reactor.core.publisher.Mono;

@Component
public class UserHandler {
    
    public Mono<ServerResponse> getAllUsers(ServerRequest request) {
        // Return all users as Flux<User>
        return ServerResponse.ok().body(userService.findAll(), User.class);
    }
    
    public Mono<ServerResponse> getUserById(ServerRequest request) {
        Long id = Long.valueOf(request.pathVariable("id"));
        return userService.findById(id)
                .flatMap(user -> ServerResponse.ok().body(Mono.just(user), User.class))
                .switchIfEmpty(ServerResponse.notFound().build());
    }
    
    public Mono<ServerResponse> createUser(ServerRequest request) {
        return request.bodyToMono(User.class)
                .flatMap(userService::save)
                .flatMap(user -> ServerResponse.created(URI.create("/users/" + user.getId()))
                        .body(Mono.just(user), User.class));
    }
}
```

## Reactor Library Basics

### Mono and Flux Creation

```java
import reactor.core.publisher.Mono;
import reactor.core.publisher.Flux;
import java.time.Duration;

public class ReactorBasics {
    
    public void monoExamples() {
        // Create Mono from value
        Mono<String> monoValue = Mono.just("Hello");
        
        // Create empty Mono
        Mono<String> emptyMono = Mono.empty();
        
        // Create Mono from supplier
        Mono<String> deferredMono = Mono.fromSupplier(() -> "Deferred Value");
        
        // Create Mono with delay
        Mono<String> delayedMono = Mono.delay(Duration.ofSeconds(1))
                .thenReturn("Delayed Value");
    }
    
    public void fluxExamples() {
        // Create Flux from collection
        Flux<String> fluxFromIterable = Flux.fromIterable(Arrays.asList("A", "B", "C"));
        
        // Create Flux with range
        Flux<Integer> fluxRange = Flux.range(1, 10);
        
        // Create Flux with interval
        Flux<Long> fluxInterval = Flux.interval(Duration.ofSeconds(1))
                .take(5);
    }
}
```

### Reactive Operators

```java
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

public class ReactorOperators {
    
    public void transformationOperators() {
        Flux<String> numbers = Flux.range(1, 10)
                .map(i -> "Number: " + i)
                .filter(s -> s.contains("5"))
                .take(3);
        
        // FlatMap for transforming and flattening
        Flux<String> flatMapped = Flux.just(1, 2, 3)
                .flatMap(i -> Mono.just("Item: " + i))
                .map(String::toUpperCase);
    }
    
    public void errorHandling() {
        // Handle errors gracefully
        Mono<String> errorHandling = Mono.error(new RuntimeException("Something went wrong"))
                .onErrorReturn("Default Value")
                .onErrorResume(throwable -> Mono.just("Recovered Value"));
        
        // Retry operations
        Flux<String> retryable = Flux.interval(Duration.ofSeconds(1))
                .flatMap(i -> {
                    if (i < 3) return Mono.error(new RuntimeException("Retry"));
                    return Mono.just("Success: " + i);
                })
                .retry(3); // Retry up to 3 times
    }
}
```

## Non-blocking Database Operations

### Reactive Repository with Spring Data R2DBC

```java
import org.springframework.data.r2dbc.repository.Query;
import org.springframework.data.repository.reactive.ReactiveCrudRepository;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

public interface UserRepository extends ReactiveCrudRepository<User, Long> {
    
    @Query("SELECT * FROM users WHERE email = :email")
    Mono<User> findByEmail(@Param("email") String email);
    
    @Query("SELECT * FROM users WHERE age > :age")
    Flux<User> findUsersOlderThan(@Param("age") int age);
    
    @Query("UPDATE users SET last_login = NOW() WHERE id = :id")
    Mono<Integer> updateLastLogin(@Param("id") Long id);
}
```

### Reactive Service Implementation

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Service
public class UserService {
    
    @Autowired
    private UserRepository userRepository;
    
    public Mono<User> getUserById(Long id) {
        return userRepository.findById(id)
                .switchIfEmpty(Mono.error(new UserNotFoundException("User not found with id: " + id)));
    }
    
    public Flux<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    public Mono<User> createUser(User user) {
        return userRepository.save(user);
    }
    
    public Mono<User> updateUser(Long id, User userDetails) {
        return getUserById(id)
                .map(user -> {
                    user.setName(userDetails.getName());
                    user.setEmail(userDetails.getEmail());
                    return user;
                })
                .flatMap(userRepository::save);
    }
    
    public Mono<Void> deleteUser(Long id) {
        return userRepository.deleteById(id);
    }
}
```

## Reactive HTTP Client

### WebClient Configuration

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.reactive.function.client.WebClient;

@Configuration
public class WebClientConfig {
    
    @Bean
    public WebClient webClient() {
        return WebClient.builder()
                .codecs(configurer -> configurer.defaultCodecs().maxInMemorySize(1024 * 1024))
                .build();
    }
}
```

### Reactive HTTP Calls

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;

@Service
public class ExternalApiService {
    
    @Autowired
    private WebClient webClient;
    
    public Mono<String> fetchUserData(Long userId) {
        return webClient.get()
                .uri("https://api.example.com/users/{id}", userId)
                .retrieve()
                .bodyToMono(String.class);
    }
    
    public Mono<User> fetchUserWithRetry(Long userId) {
        return webClient.get()
                .uri("https://api.example.com/users/{id}", userId)
                .retrieve()
                .bodyToMono(User.class)
                .retry(3) // Retry up to 3 times
                .onErrorMap(WebClientResponseException.class, ex -> 
                    new ExternalServiceException("External service error: " + ex.getMessage()));
    }
    
    public Flux<User> fetchAllUsers() {
        return webClient.get()
                .uri("https://api.example.com/users")
                .retrieve()
                .bodyToFlux(User.class);
    }
}
```

## Error Handling in Reactive Applications

### Custom Exception Handling

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalReactiveExceptionHandler {
    
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleUserNotFound(UserNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            System.currentTimeMillis()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
    
    @ExceptionHandler(ExternalServiceException.class)
    public ResponseEntity<ErrorResponse> handleExternalServiceError(ExternalServiceException ex) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.SERVICE_UNAVAILABLE.value(),
            ex.getMessage(),
            System.currentTimeMillis()
        );
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).body(error);
    }
}
```

### Error Response Model

```java
public class ErrorResponse {
    private int status;
    private String message;
    private long timestamp;
    
    public ErrorResponse(int status, String message, long timestamp) {
        this.status = status;
        this.message = message;
        this.timestamp = timestamp;
    }
    
    // Getters and setters
    public int getStatus() { return status; }
    public void setStatus(int status) { this.status = status; }
    
    public String getMessage() { return message; }
    public void setMessage(String message) { this.message = message; }
    
    public long getTimestamp() { return timestamp; }
    public void setTimestamp(long timestamp) { this.timestamp = timestamp; }
}
```

## Testing Reactive Code

### Unit Testing with Reactor Test

```java
import org.junit.jupiter.api.Test;
import reactor.core.publisher.Flux;
import reactor.test.StepVerifier;

public class ReactiveServiceTest {
    
    @Test
    public void testGetUsers() {
        // Mock service
        UserService userService = Mockito.mock(UserService.class);
        
        // Create test data
        Flux<User> expectedUsers = Flux.just(
            new User(1L, "John", "john@example.com"),
            new User(2L, "Jane", "jane@example.com")
        );
        
        // Mock behavior
        Mockito.when(userService.getAllUsers()).thenReturn(expectedUsers);
        
        // Verify the result
        StepVerifier.create(userService.getAllUsers())
                .expectNextCount(2)
                .verifyComplete();
    }
    
    @Test
    public void testErrorHandling() {
        UserService userService = Mockito.mock(UserService.class);
        
        Mockito.when(userService.getUserById(1L))
                .thenReturn(Mono.error(new UserNotFoundException("User not found")));
        
        StepVerifier.create(userService.getUserById(1L))
                .expectError(UserNotFoundException.class)
                .verify();
    }
}
```

### Integration Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.web.reactive.server.WebTestClient;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class ReactiveIntegrationTest {
    
    @Autowired
    private WebTestClient webTestClient;
    
    @Test
    public void testGetAllUsers() {
        webTestClient.get()
                .uri("/users")
                .exchange()
                .expectStatus().isOk()
                .expectBodyList(User.class)
                .hasSize(2);
    }
    
    @Test
    public void testCreateUser() {
        User newUser = new User(null, "New User", "newuser@example.com");
        
        webTestClient.post()
                .uri("/users")
                .bodyValue(newUser)
                .exchange()
                .expectStatus().isCreated()
                .expectBody(User.class)
                .value(user -> {
                    assertThat(user.getId()).isNotNull();
                    assertThat(user.getName()).isEqualTo("New User");
                });
    }
}
```

This completes Chapter 43 on Reactive Programming with Spring Boot. The next chapters will cover deployment strategies, advanced topics, and more.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter43_reactive_programming.md

# Visual Studio Code Open Tabs
.clinerules
memory-bank/projectbrief.md
memory-bank/productContext.md
memory-bank/activeContext.md
memory-bank/systemPatterns.md
memory-bank/techContext.md
memory-bank/progress.md
README.md
docs/chapter01_introduction.md
docs/chapter02_basics.md
docs/chapter03_datatypes.md
docs/chapter04_operators.md
docs/chapter05_controlflow.md
docs/chapter06_methods.md
docs/chapter11_collections_framework.md
docs/chapter07_oop.md
docs/chapter08_inheritance_polymorphism.md
docs/chapter09_packages_access_modifiers.md
docs/chapter13_database_handling.md
docs/chapter14_spring_boot_basics.md
docs/chapter16_spring_boot_rest_apis.md
docs/chapter17_spring_boot_security.md
docs/chapter18_spring_boot_testing.md
docs/chapter19_spring_boot_apis.md
docs/chapter20_spring_boot_security.md
docs/chapter21_spring_boot_testing.md
docs/chapter22_spring_boot_mvc.md
docs/chapter23_spring_boot_data_jpa.md
docs/chapter24_spring_boot_rest_apis.md
docs/chapter25_spring_boot_testing.md
docs/chapter26_spring_boot_security.md
docs/chapter27_spring_boot_mvc.md
docs/chapter28_spring_boot_data_jpa.md
docs/chapter29_spring_boot_rest_apis.md
docs/chapter15_spring_boot_data_jpa.md
docs/chapter30_spring_boot_security.md
docs/chapter31_spring_boot_testing.md
docs/chapter32_spring_boot_mvc.md
docs/chapter33_spring_boot_data_jpa.md
docs/chapter34_spring_boot_rest_apis.md
docs/chapter35_spring_boot_security.md
docs/chapter36_spring_boot_testing.md
docs/chapter37_spring_boot_mvc.md
docs/chapter38_spring_boot_rest_apis.md
docs/chapter39_database_handling.md
docs/chapter40_spring_security.md
docs/chapter41_spring_boot_advanced.md
docs/chapter42_microservices.md
docs/chapter43_reactive_programming.md
docs/chapter10_exception_handling.md
docs/chapter12_streams_api.md

# Current Time
2/10/2026, 3:16:27 PM (Europe/Berlin, UTC+1:00)

# Context Window Usage
30,932 / 4.096K tokens used (755%)

# Current Mode
ACT MODE
</environment_details>
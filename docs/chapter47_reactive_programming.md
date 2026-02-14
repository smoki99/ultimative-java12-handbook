# Chapter 47: Reactive Programming with Spring Boot

## Introduction to Reactive Programming

Reactive programming is a programming paradigm that focuses on asynchronous data streams and the propagation of change. This chapter explores how to implement reactive applications using Spring Boot with Project Reactor and WebFlux.

### Key Topics Covered

- Reactive Programming Fundamentals
- Spring WebFlux Architecture
- Reactive Data Access
- Reactive Streams and Backpressure
- Error Handling in Reactive Applications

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

## Reactive Programming Fundamentals

### Understanding Reactive Streams

```java
// Basic reactive stream example
@Service
public class ReactiveUserService {
    
    private final UserRepository userRepository;
    
    public ReactiveUserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    // Reactive method returning Mono (single value)
    public Mono<User> getUserById(Long id) {
        return userRepository.findById(id)
            .switchIfEmpty(Mono.error(new UserNotFoundException("User not found: " + id)));
    }
    
    // Reactive method returning Flux (multiple values)
    public Flux<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    // Combining reactive streams
    public Mono<UserProfile> getUserProfile(Long userId) {
        return getUserById(userId)
            .flatMap(user -> {
                // Get user's orders
                return orderRepository.findByUserId(userId)
                    .collectList()
                    .map(orders -> new UserProfile(user, orders));
            });
    }
}

// Reactive controller
@RestController
@RequestMapping("/api/reactive/users")
public class ReactiveUserController {
    
    private final ReactiveUserService userService;
    
    public ReactiveUserController(ReactiveUserService userService) {
        this.userService = userService;
    }
    
    @GetMapping("/{id}")
    public Mono<ResponseEntity<User>> getUser(@PathVariable Long id) {
        return userService.getUserById(id)
            .map(ResponseEntity::ok)
            .switchIfEmpty(Mono.just(ResponseEntity.notFound().build()));
    }
    
    @GetMapping
    public Flux<User> getAllUsers() {
        return userService.getAllUsers();
    }
}
```

### Reactive Stream Operators

```java
// Various reactive operators usage
@Service
public class ReactiveProcessingService {
    
    private final WebClient webClient;
    private final UserRepository userRepository;
    
    public ReactiveProcessingService(WebClient webClient, UserRepository userRepository) {
        this.webClient = webClient;
        this.userRepository = userRepository;
    }
    
    // Transform and combine streams
    public Mono<String> processUserData(Long userId) {
        return userRepository.findById(userId)
            .flatMap(user -> {
                // Get user's orders from external service
                return webClient.get()
                    .uri("/api/orders/user/{userId}", userId)
                    .retrieve()
                    .bodyToFlux(Order.class)
                    .collectList()
                    .map(orders -> {
                        // Process and aggregate data
                        int totalOrders = orders.size();
                        double totalAmount = orders.stream()
                            .mapToDouble(Order::getAmount)
                            .sum();
                        
                        return String.format("User %s has %d orders totaling %.2f", 
                            user.getUsername(), totalOrders, totalAmount);
                    });
            })
            .onErrorMap(WebClientResponseException.class, ex -> 
                new ProcessingException("Failed to process user data: " + ex.getMessage()));
    }
    
    // Handle backpressure and buffering
    public Flux<User> getUserStreamWithBackpressure() {
        return userRepository.findAll()
            .onBackpressureBuffer(1000) // Buffer up to 1000 items
            .sample(Duration.ofSeconds(1)) // Sample every second
            .limitRate(10); // Limit rate to 10 items per second
    }
    
    // Retry and circuit breaker patterns
    public Mono<User> getUserWithRetry(Long id) {
        return userRepository.findById(id)
            .retryWhen(
                Retry.backoff(3, Duration.ofSeconds(1))
                    .maxBackoff(Duration.ofSeconds(10))
                    .jitter(0.5)
                    .maxAttempts(5)
            )
            .timeout(Duration.ofSeconds(30));
    }
}
```

## Spring WebFlux Architecture

### Functional Endpoints

```java
// Functional WebFlux approach
@Configuration
public class ReactiveRouterConfig {
    
    @Bean
    public RouterFunction<ServerResponse> userRoutes(UserHandler handler) {
        return route()
            .GET("/api/reactive/users/{id}", handler::getUser)
            .GET("/api/reactive/users", handler::getAllUsers)
            .POST("/api/reactive/users", handler::createUser)
            .PUT("/api/reactive/users/{id}", handler::updateUser)
            .DELETE("/api/reactive/users/{id}", handler::deleteUser)
            .build();
    }
}

// Functional handler
@Component
public class UserHandler {
    
    private final ReactiveUserService userService;
    
    public UserHandler(ReactiveUserService userService) {
        this.userService = userService;
    }
    
    public Mono<ServerResponse> getUser(ServerRequest request) {
        Long id = Long.valueOf(request.pathVariable("id"));
        return userService.getUserById(id)
            .flatMap(user -> ServerResponse.ok().json().bodyValue(user))
            .switchIfEmpty(ServerResponse.notFound().build());
    }
    
    public Mono<ServerResponse> getAllUsers(ServerRequest request) {
        return ServerResponse.ok()
            .json()
            .body(userService.getAllUsers().collectList());
    }
    
    public Mono<ServerResponse> createUser(ServerRequest request) {
        return request.bodyToMono(CreateUserRequest.class)
            .flatMap(userService::createUser)
            .flatMap(user -> ServerResponse.created(URI.create("/api/reactive/users/" + user.getId()))
                .json()
                .bodyValue(user));
    }
}

// Reactive server configuration
@Configuration
@EnableWebFlux
public class WebFluxConfig implements WebFluxConfigurer {
    
    @Override
    public void configureHttpMessageCodecs(ServerCodecConfigurer configurer) {
        configurer.defaultCodecs().maxInMemorySize(1024 * 1024); // 1MB max memory
    }
    
    @Bean
    public WebClient webClient() {
        return WebClient.builder()
            .codecs(config -> config.defaultCodecs().maxInMemorySize(1024 * 1024))
            .build();
    }
}
```

### Reactive HTTP Client

```java
// Reactive WebClient usage
@Service
public class ReactiveApiClient {
    
    private final WebClient webClient;
    
    public ReactiveApiClient(WebClient webClient) {
        this.webClient = webClient;
    }
    
    // Single request with error handling
    public Mono<ApiResponse> fetchUserData(Long userId) {
        return webClient.get()
            .uri("/api/users/{id}", userId)
            .retrieve()
            .bodyToMono(ApiResponse.class)
            .onErrorMap(WebClientResponseException.class, ex -> 
                new ApiClientException("API call failed: " + ex.getMessage()))
            .retryWhen(
                Retry.backoff(3, Duration.ofSeconds(1))
                    .maxBackoff(Duration.ofSeconds(5))
            );
    }
    
    // Parallel requests with aggregation
    public Mono<UserData> fetchUserDataParallel(List<Long> userIds) {
        List<Mono<ApiResponse>> userRequests = userIds.stream()
            .map(id -> fetchUserData(id))
            .collect(Collectors.toList());
            
        return Flux.merge(userRequests)
            .collectList()
            .map(responses -> new UserData(responses));
    }
    
    // Streaming responses
    public Flux<StreamItem> streamData() {
        return webClient.get()
            .uri("/api/stream")
            .retrieve()
            .bodyToFlux(StreamItem.class)
            .timeout(Duration.ofSeconds(30))
            .onErrorResume(WebClientResponseException.class, ex -> {
                System.err.println("Stream error: " + ex.getMessage());
                return Flux.empty();
            });
    }
}
```

## Reactive Data Access

### Reactive Repository Patterns

```java
// Reactive repository interface
@Repository
public interface ReactiveUserRepository extends ReactiveCrudRepository<User, Long> {
    
    @Query("SELECT u FROM User u WHERE u.email = :email")
    Mono<User> findByEmail(@Param("email") String email);
    
    @Query("SELECT u FROM User u WHERE u.createdAt > :date")
    Flux<User> findByCreatedAfter(@Param("date") Instant date);
    
    // Custom reactive methods
    @Modifying
    @Query("UPDATE User u SET u.lastLogin = :timestamp WHERE u.id = :id")
    Mono<Integer> updateLastLogin(@Param("id") Long id, @Param("timestamp") Instant timestamp);
}

// Reactive service with database operations
@Service
@Transactional(readOnly = true)
public class ReactiveDatabaseService {
    
    private final ReactiveUserRepository userRepository;
    private final ReactiveOrderRepository orderRepository;
    
    public ReactiveDatabaseService(ReactiveUserRepository userRepository, 
                                 ReactiveOrderRepository orderRepository) {
        this.userRepository = userRepository;
        this.orderRepository = orderRepository;
    }
    
    // Transactional reactive operations
    @Transactional
    public Mono<User> createUserWithOrders(CreateUserRequest request) {
        return userRepository.save(new User(request.getUsername(), request.getEmail()))
            .flatMap(user -> {
                // Create orders for user
                List<Order> orders = request.getOrders().stream()
                    .map(orderReq -> new Order(orderReq.getProductId(), 
                        orderReq.getQuantity(), user.getId()))
                    .collect(Collectors.toList());
                
                return orderRepository.saveAll(orders)
                    .then(Mono.just(user));
            });
    }
    
    // Complex reactive queries
    public Flux<UserSummary> getUserSummaries() {
        return userRepository.findAll()
            .flatMap(user -> {
                return orderRepository.countByUserId(user.getId())
                    .map(count -> new UserSummary(user, count));
            });
    }
    
    // Reactive pagination
    public Mono<Page<User>> getUsersPaginated(Pageable pageable) {
        return userRepository.findAll(pageable)
            .collectList()
            .flatMap(users -> {
                long total = users.size();
                return Mono.just(new PageImpl<>(users, pageable, total));
            });
    }
}
```

### Reactive Database Configuration

```java
// Reactive database configuration
@Configuration
@EnableReactiveMongoRepositories(basePackages = "com.example.reactive.repository")
public class ReactiveMongoConfig {
    
    @Bean
    public MongoClient mongoClient() {
        return MongoClients.create("mongodb://localhost:27017");
    }
    
    @Bean
    public ReactiveMongoDatabaseFactory reactiveMongoDatabaseFactory() {
        return new SimpleReactiveMongoDatabaseFactory(mongoClient(), "reactive-db");
    }
    
    @Bean
    public ReactiveMongoTemplate reactiveMongoTemplate() {
        return new ReactiveMongoTemplate(reactiveMongoDatabaseFactory());
    }
    
    // Connection pool configuration
    @Bean
    public MongoTransactionManager transactionManager(ReactiveMongoDatabaseFactory factory) {
        return new MongoTransactionManager(factory);
    }
}

// Reactive JDBC configuration
@Configuration
@EnableR2dbcRepositories(basePackages = "com.example.reactive.repository")
public class ReactiveJdbcConfig {
    
    @Bean
    public ConnectionFactory connectionFactory() {
        return ConnectionFactories.get(
            "r2dbc:h2:mem:///testdb?options=DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE");
    }
    
    @Bean
    public R2dbcTransactionManager transactionManager(ConnectionFactory connectionFactory) {
        return new R2dbcTransactionManager(connectionFactory);
    }
}
```

## Reactive Streams and Backpressure

### Backpressure Handling Strategies

```java
// Backpressure handling examples
@Service
public class BackpressureService {
    
    // Buffer strategy - collect items and emit them periodically
    public Flux<User> handleBuffering(Flux<User> userStream) {
        return userStream
            .onBackpressureBuffer(1000, 
                () -> System.out.println("Buffer overflow - dropping items"),
                BackpressureOverflowStrategy.DROP_OLDEST)
            .sample(Duration.ofSeconds(1))
            .limitRate(10);
    }
    
    // Drop strategy - drop items when buffer is full
    public Flux<User> handleDropping(Flux<User> userStream) {
        return userStream
            .onBackpressureDrop(user -> System.out.println("Dropping user: " + user.getUsername()))
            .limitRate(50);
    }
    
    // Latest strategy - keep only the latest item
    public Flux<User> handleLatest(Flux<User> userStream) {
        return userStream
            .onBackpressureLatest()
            .sample(Duration.ofSeconds(2));
    }
    
    // Reactive streaming with progress tracking
    public Flux<ProgressItem> streamWithProgress(Flux<User> userStream) {
        AtomicLong processedCount = new AtomicLong(0);
        
        return userStream
            .doOnNext(user -> {
                long count = processedCount.incrementAndGet();
                if (count % 100 == 0) {
                    System.out.println("Processed " + count + " users");
                }
            })
            .map(user -> new ProgressItem(user, processedCount.get()));
    }
}

// Reactive controller with backpressure handling
@RestController
@RequestMapping("/api/reactive/stream")
public class StreamController {
    
    private final BackpressureService backpressureService;
    
    public StreamController(BackpressureService backpressureService) {
        this.backpressureService = backpressureService;
    }
    
    @GetMapping("/users")
    public Flux<User> getUsersStream(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "100") int size) {
        
        // Create a stream with backpressure handling
        Flux<User> userStream = userRepository.findAll()
            .skip(page * size)
            .take(size);
            
        return backpressureService.handleBuffering(userStream);
    }
    
    @GetMapping("/progress")
    public Flux<ProgressItem> getProgressStream() {
        return backpressureService.streamWithProgress(
            userRepository.findAll()
                .delayElements(Duration.ofMillis(100)) // Simulate slow data source
        );
    }
}
```

## Error Handling in Reactive Applications

### Comprehensive Error Management

```java
// Custom reactive error handling
@Component
public class ReactiveErrorHandler {
    
    // Global error handling for reactive streams
    public <T> Mono<T> handleErrors(Mono<T> mono) {
        return mono
            .onErrorMap(NotFoundException.class, ex -> 
                new ResourceNotFoundException("Resource not found: " + ex.getMessage()))
            .onErrorMap(IllegalArgumentException.class, ex -> 
                new ValidationException("Invalid input: " + ex.getMessage()))
            .onErrorResume(WebClientResponseException.class, ex -> {
                if (ex.getStatusCode() == HttpStatus.UNAUTHORIZED) {
                    return Mono.error(new AuthenticationException("Authentication failed"));
                } else if (ex.getStatusCode() == HttpStatus.FORBIDDEN) {
                    return Mono.error(new AuthorizationException("Access denied"));
                }
                return Mono.error(new ApiClientException("API error: " + ex.getMessage()));
            })
            .onErrorResume(Exception.class, ex -> {
                System.err.println("Unexpected error: " + ex.getMessage());
                return Mono.error(new InternalServerException("Internal server error"));
            });
    }
    
    // Retry with exponential backoff
    public <T> Mono<T> retryWithBackoff(Mono<T> mono) {
        return mono.retryWhen(
            Retry.backoff(5, Duration.ofSeconds(1))
                .maxBackoff(Duration.ofSeconds(30))
                .jitter(0.5)
                .maxAttempts(10)
                .transientErrors(true)
        );
    }
    
    // Circuit breaker for reactive streams
    public <T> Mono<T> withCircuitBreaker(Mono<T> mono, String circuitName) {
        return CircuitBreaker.ofDefaults(circuitName)
            .run(mono)
            .onErrorResume(Exception.class, ex -> {
                System.err.println("Circuit breaker tripped for " + circuitName);
                return Mono.error(new ServiceUnavailableException("Service unavailable"));
            });
    }
}

// Reactive service with comprehensive error handling
@Service
public class RobustReactiveService {
    
    private final ReactiveUserService userService;
    private final ReactiveErrorHandler errorHandler;
    
    public RobustReactiveService(ReactiveUserService userService, 
                               ReactiveErrorHandler errorHandler) {
        this.userService = userService;
        this.errorHandler = errorHandler;
    }
    
    // Method with comprehensive error handling
    public Mono<UserProfile> getUserProfileWithHandling(Long userId) {
        return errorHandler.handleErrors(
                userService.getUserById(userId)
                    .flatMap(user -> {
                        return orderRepository.findByUserId(userId)
                            .collectList()
                            .map(orders -> new UserProfile(user, orders));
                    })
            )
            .onErrorResume(ResourceNotFoundException.class, ex -> {
                // Log and return default profile
                System.out.println("User not found: " + userId);
                return Mono.just(new UserProfile());
            })
            .timeout(Duration.ofSeconds(30))
            .retryWhen(
                Retry.backoff(3, Duration.ofSeconds(2))
                    .maxBackoff(Duration.ofSeconds(10))
                    .jitter(0.3)
            );
    }
    
    // Batch processing with error recovery
    public Flux<UserProfile> processBatchWithRecovery(List<Long> userIds) {
        return Flux.fromIterable(userIds)
            .flatMap(userId -> getUserProfileWithHandling(userId)
                .onErrorResume(Exception.class, ex -> {
                    System.err.println("Failed to process user " + userId + ": " + ex.getMessage());
                    return Mono.just(new UserProfile()); // Return empty profile
                }))
            .onErrorContinue((ex, item) -> {
                System.err.println("Continuing after error: " + ex.getMessage());
            });
    }
}
```

This completes Chapter 47 on Reactive Programming with Spring Boot. The next chapters will cover database handling, Swagger integration, and advanced topics.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter47_reactive_programming.md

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
docs/chapter
# Chapter 46: Microservices with Spring Boot

## Introduction to Microservices

Microservices architecture has become a popular approach for building scalable and maintainable applications. This chapter explores how to build, deploy, and manage microservices using Spring Boot and related technologies.

### Key Topics Covered

- Microservices Architecture Patterns
- Spring Cloud Components
- Service Discovery and Registration
- API Gateway Implementation
- Circuit Breaker Patterns
- Distributed Tracing

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MicroserviceApplication {
    public static void main(String[] args) {
        SpringApplication.run(MicroserviceApplication.class, args);
    }
}
```

## Microservices Architecture Patterns

### Service Decomposition Strategies

```java
// Domain-driven design approach for service boundaries
@Service
@RequiredArgsConstructor
public class UserService {
    
    private final UserRepository userRepository;
    private final EmailService emailService;
    private final AuditService auditService;
    
    @Transactional
    public User createUser(CreateUserRequest request) {
        // Business logic for user creation
        User user = new User();
        user.setUsername(request.getUsername());
        user.setEmail(request.getEmail());
        user.setCreatedAt(Instant.now());
        
        User savedUser = userRepository.save(user);
        
        // Send welcome email
        emailService.sendWelcomeEmail(user.getEmail());
        
        // Log audit
        auditService.logUserCreation(savedUser.getId(), "CREATE");
        
        return savedUser;
    }
    
    public User getUserById(Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException("User not found: " + id));
    }
}

// Service boundary - Order Management
@Service
@RequiredArgsConstructor
public class OrderService {
    
    private final OrderRepository orderRepository;
    private final PaymentService paymentService;
    private final InventoryService inventoryService;
    
    @Transactional
    public Order createOrder(CreateOrderRequest request) {
        // Validate inventory
        if (!inventoryService.isAvailable(request.getProductId(), request.getQuantity())) {
            throw new InsufficientInventoryException("Insufficient inventory for product: " + request.getProductId());
        }
        
        // Process payment
        PaymentResult payment = paymentService.processPayment(request.getPaymentDetails());
        if (!payment.isSuccessful()) {
            throw new PaymentFailedException("Payment failed: " + payment.getErrorMessage());
        }
        
        // Create order
        Order order = new Order();
        order.setUserId(request.getUserId());
        order.setProductId(request.getProductId());
        order.setQuantity(request.getQuantity());
        order.setStatus(OrderStatus.PENDING);
        order.setCreatedAt(Instant.now());
        
        Order savedOrder = orderRepository.save(order);
        
        return savedOrder;
    }
}
```

### Service Communication Patterns

```java
// Synchronous REST API communication
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    private final UserService userService;
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        User user = userService.getUserById(id);
        return ResponseEntity.ok(user);
    }
    
    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody CreateUserRequest request) {
        User user = userService.createUser(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(user);
    }
}

// Asynchronous messaging with Spring Cloud Stream
@Component
public class OrderEventHandler {
    
    @StreamListener("order-created")
    public void handleOrderCreated(OrderCreatedEvent event) {
        // Process order creation asynchronously
        processOrder(event.getOrder());
    }
    
    @StreamListener("payment-confirmed")
    public void handlePaymentConfirmed(PaymentConfirmedEvent event) {
        // Update inventory when payment is confirmed
        updateInventory(event.getOrderId());
    }
}
```

## Spring Cloud Components

### Service Discovery with Eureka

```java
// Eureka Server Configuration
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}

// Client service registration
@SpringBootApplication
@EnableDiscoveryClient
public class UserMicroserviceApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserMicroserviceApplication.class, args);
    }
}

// Service configuration
@Configuration
public class ServiceConfig {
    
    @Bean
    @LoadBalanced
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

### Configuration Server with Spring Cloud Config

```java
// Config Server
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}

// Client configuration
@SpringBootApplication
@EnableDiscoveryClient
@RefreshScope
public class MicroserviceApplication {
    // Service implementation
}

// Configuration properties
@ConfigurationProperties(prefix = "user-service")
public class UserServiceProperties {
    private String apiEndpoint;
    private int timeout;
    private boolean cacheEnabled;
    
    // Getters and setters
    public String getApiEndpoint() { return apiEndpoint; }
    public void setApiEndpoint(String apiEndpoint) { this.apiEndpoint = apiEndpoint; }
    
    public int getTimeout() { return timeout; }
    public void setTimeout(int timeout) { this.timeout = timeout; }
    
    public boolean isCacheEnabled() { return cacheEnabled; }
    public void setCacheEnabled(boolean cacheEnabled) { this.cacheEnabled = cacheEnabled; }
}
```

## API Gateway Implementation

### Spring Cloud Gateway Configuration

```java
// API Gateway configuration
@Configuration
public class GatewayConfig {
    
    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("user-service", r -> r.path("/api/users/**")
                .uri("lb://user-service"))
            .route("order-service", r -> r.path("/api/orders/**")
                .uri("lb://order-service"))
            .route("product-service", r -> r.path("/api/products/**")
                .uri("lb://product-service"))
            .build();
    }
}

// Gateway filters
@Component
public class LoggingGatewayFilterFactory extends AbstractGatewayFilterFactory<LoggingGatewayFilterFactory.Config> {
    
    public LoggingGatewayFilterFactory() {
        super(Config.class);
    }
    
    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> {
            ServerHttpRequest request = exchange.getRequest();
            
            // Log request
            System.out.println("Request: " + request.getMethod() + " " + request.getURI());
            
            return chain.filter(exchange).then(Mono.fromRunnable(() -> {
                // Log response
                ServerHttpResponse response = exchange.getResponse();
                System.out.println("Response Status: " + response.getStatusCode());
            }));
        };
    }
    
    public static class Config {
        private String message;
        
        public String getMessage() { return message; }
        public void setMessage(String message) { this.message = message; }
    }
}
```

### Rate Limiting and Security

```java
// Rate limiting configuration
@Configuration
@EnableConfigurationProperties(RateLimitProperties.class)
public class RateLimitConfig {
    
    @Bean
    public KeyResolver userKeyResolver() {
        return exchange -> Mono.just(exchange.getRequest().getHeaders().getFirst("X-User-ID"));
    }
    
    @Bean
    public RateLimiter<String> rateLimiter() {
        return RateLimiter.of("user-limiter", 
            Bucket4j.burstyBurst(100, Duration.ofMinutes(1)));
    }
}

// Security configuration
@Configuration
@EnableWebSecurity
public class GatewaySecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/users/**").hasRole("USER")
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.decoder(jwtDecoder()))
            );
        return http.build();
    }
}
```

## Circuit Breaker Patterns

### Resilience4j Integration

```java
// Circuit breaker configuration
@Configuration
public class CircuitBreakerConfig {
    
    @Bean
    public CircuitBreaker userCircuitBreaker() {
        return CircuitBreaker.ofDefaults("user-service");
    }
    
    @Bean
    public TimeLimiter timeLimiter() {
        return TimeLimiter.of(Duration.ofSeconds(5));
    }
}

// Service with circuit breaker
@Service
public class UserServiceWithCircuitBreaker {
    
    private final RestTemplate restTemplate;
    
    @CircuitBreaker(name = "user-service", fallbackMethod = "getDefaultUser")
    @Retry(name = "user-service", maxAttempts = 3)
    @Timeout(name = "user-service", timeoutDuration = Duration.ofSeconds(10))
    public User getUserById(Long id) {
        String url = "http://user-service/api/users/" + id;
        return restTemplate.getForObject(url, User.class);
    }
    
    // Fallback method
    public User getDefaultUser(Long id, Exception ex) {
        System.out.println("Fallback called for user: " + id + ", error: " + ex.getMessage());
        return new User(); // Return default user or null
    }
}

// Custom circuit breaker configuration
@Component
public class CustomCircuitBreakerConfig {
    
    @Bean
    public CircuitBreakerRegistry circuitBreakerRegistry() {
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .permittedNumberOfCallsInHalfOpenState(10)
            .slidingWindowSize(100)
            .build();
            
        return CircuitBreakerRegistry.of(config);
    }
}
```

## Distributed Tracing

### Spring Cloud Sleuth and Zipkin Integration

```java
// Tracing configuration
@Configuration
public class TracingConfig {
    
    @Bean
    public Sampler defaultSampler() {
        return Sampler.alwaysSample();
    }
    
    @Bean
    @Primary
    public TraceContext.Injector<HttpHeaders> traceContextInjector() {
        return new TraceContext.Injector<HttpHeaders>() {
            @Override
            public void inject(TraceContext context, HttpHeaders httpHeaders) {
                // Inject tracing headers
                httpHeaders.add("X-B3-TraceId", context.traceIdString());
                httpHeaders.add("X-B3-SpanId", context.spanIdString());
            }
        };
    }
}

// Service with tracing
@RestController
@RequestMapping("/api/traced")
public class TracedController {
    
    private final UserService userService;
    
    @GetMapping("/users/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        // This method will be traced automatically
        User user = userService.getUserById(id);
        return ResponseEntity.ok(user);
    }
    
    @GetMapping("/health")
    public ResponseEntity<String> health() {
        // Traced service call
        String result = externalService.checkHealth();
        return ResponseEntity.ok(result);
    }
}

// Custom tracing filter
@Component
public class TracingFilter implements Filter {
    
    private final Tracer tracer;
    
    public TracingFilter(Tracer tracer) {
        this.tracer = tracer;
    }
    
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        Span currentSpan = tracer.currentSpan();
        
        if (currentSpan != null) {
            // Add custom tags
            currentSpan.tag("request.method", httpRequest.getMethod());
            currentSpan.tag("request.path", httpRequest.getRequestURI());
        }
        
        chain.doFilter(request, response);
    }
}
```

This completes Chapter 46 on Microservices with Spring Boot. The next chapters will cover security, database handling, and more advanced topics.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter46_microservices.md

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
docs/chapter44_deployment_strategies.md
docs/chapter45_advanced_spring_boot.md
docs/chapter46_microservices.md
docs/chapter10_exception_handling.md
docs/chapter12_streams_api.md

# Current Time
2/10/2026, 3:33:22 PM (Europe/Berlin, UTC+1:00)

# Context Window Usage
28,965 / 4.096K tokens used (707%)

# Current Mode
ACT MODE
</environment_details>
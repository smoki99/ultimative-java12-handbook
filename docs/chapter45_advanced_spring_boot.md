# Chapter 45: Advanced Spring Boot Features

## Introduction to Advanced Spring Boot

Spring Boot provides powerful features that go beyond basic application development. This chapter explores advanced topics including custom auto-configuration, spring factories, conditional configuration, and performance optimization techniques.

### Key Topics Covered

- Custom Auto-Configuration
- Spring Factories and SPI
- Conditional Configuration
- Performance Optimization
- Testing Advanced Features
- Application Events and Listeners
- Custom starters

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class AdvancedSpringBootApplication {
    public static void main(String[] args) {
        SpringApplication.run(AdvancedSpringBootApplication.class, args);
    }
}
```

## Custom Auto-Configuration

### Creating a Custom Starter

```java
// Auto-configuration class
@Configuration
@ConditionalOnClass(MyService.class)
@EnableConfigurationProperties(MyServiceProperties.class)
public class MyServiceAutoConfiguration {
    
    @Autowired
    private MyServiceProperties properties;
    
    @Bean
    @ConditionalOnMissingBean
    public MyService myService() {
        MyService service = new MyService();
        service.setBaseUrl(properties.getBaseUrl());
        service.setTimeout(properties.getTimeout());
        return service;
    }
    
    @Bean
    @ConditionalOnProperty(name = "my.service.enabled", havingValue = "true", matchIfMissing = true)
    public MyServiceHealthIndicator myServiceHealthIndicator(MyService myService) {
        return new MyServiceHealthIndicator(myService);
    }
}
```

### Configuration Properties

```java
@ConfigurationProperties(prefix = "my.service")
public class MyServiceProperties {
    
    private String baseUrl = "http://localhost:8080";
    private int timeout = 5000;
    private boolean enabled = true;
    private List<String> endpoints = new ArrayList<>();
    
    // Getters and setters
    public String getBaseUrl() { return baseUrl; }
    public void setBaseUrl(String baseUrl) { this.baseUrl = baseUrl; }
    
    public int getTimeout() { return timeout; }
    public void setTimeout(int timeout) { this.timeout = timeout; }
    
    public boolean isEnabled() { return enabled; }
    public void setEnabled(boolean enabled) { this.enabled = enabled; }
    
    public List<String> getEndpoints() { return endpoints; }
    public void setEndpoints(List<String> endpoints) { this.endpoints = endpoints; }
}
```

### Spring Boot Starter Configuration

```properties
# application.properties
my.service.base-url=https://api.example.com
my.service.timeout=10000
my.service.enabled=true
my.service.endpoints[0]=/users
my.service.endpoints[1]=/orders
```

```yaml
# application.yml
my:
  service:
    base-url: https://api.example.com
    timeout: 10000
    enabled: true
    endpoints:
      - /users
      - /orders
```

## Spring Factories and SPI

### Creating a Custom Spring Factory

```java
// Service provider interface
public interface NotificationService {
    void sendNotification(String message);
    boolean isAvailable();
}

// Implementation 1
@Component
@Profile("email")
public class EmailNotificationService implements NotificationService {
    
    @Value("${notification.email.host}")
    private String host;
    
    @Override
    public void sendNotification(String message) {
        System.out.println("Sending email: " + message);
    }
    
    @Override
    public boolean isAvailable() {
        return true;
    }
}

// Implementation 2
@Component
@Profile("sms")
public class SmsNotificationService implements NotificationService {
    
    @Value("${notification.sms.api-key}")
    private String apiKey;
    
    @Override
    public void sendNotification(String message) {
        System.out.println("Sending SMS: " + message);
    }
    
    @Override
    public boolean isAvailable() {
        return true;
    }
}
```

### Spring Factories Configuration

```java
// META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
org.springframework.boot.autoconfigure.condition.ConditionalOnClass
org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean
org.springframework.boot.autoconfigure.condition.ConditionalOnProperty
```

### Service Loader Usage

```java
public class NotificationServiceLoader {
    
    public static List<NotificationService> loadServices() {
        ServiceLoader<NotificationService> loader = ServiceLoader.load(NotificationService.class);
        List<NotificationService> services = new ArrayList<>();
        for (NotificationService service : loader) {
            services.add(service);
        }
        return services;
    }
    
    public static NotificationService getDefaultService() {
        ServiceLoader<NotificationService> loader = ServiceLoader.load(NotificationService.class);
        Iterator<NotificationService> iterator = loader.iterator();
        if (iterator.hasNext()) {
            return iterator.next();
        }
        return null;
    }
}
```

## Conditional Configuration

### Custom Conditional Annotations

```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Conditional(OnFeatureFlagCondition.class)
public @interface ConditionalOnFeatureFlag {
    String value();
    boolean enabled() default true;
}

public class OnFeatureFlagCondition implements SpringBootCondition {
    
    @Override
    public ConditionOutcome getMatchOutcome(ConditionContext context, AnnotatedTypeMetadata metadata) {
        String featureFlag = metadata.getString("value");
        boolean enabled = metadata.getBoolean("enabled", true);
        
        // Check if feature flag is enabled in configuration
        boolean featureEnabled = context.getEnvironment()
            .getProperty("features." + featureFlag, Boolean.class, false);
            
        if (featureEnabled && enabled) {
            return ConditionOutcome.match(
                "Feature flag '" + featureFlag + "' is enabled");
        }
        
        return ConditionOutcome.noMatch(
            "Feature flag '" + featureFlag + "' is disabled");
    }
}
```

### Using Conditional Configuration

```java
@Configuration
public class FeatureConfiguration {
    
    @Bean
    @ConditionalOnFeatureFlag(value = "new-user-flow", enabled = true)
    public NewUserFlowService newUserFlowService() {
        return new NewUserFlowService();
    }
    
    @Bean
    @ConditionalOnFeatureFlag(value = "legacy-auth", enabled = false)
    public LegacyAuthService legacyAuthService() {
        return new LegacyAuthService();
    }
}
```

## Performance Optimization

### Caching Configuration

```java
@Configuration
@EnableCaching
public class CacheConfiguration {
    
    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager cacheManager = new CaffeineCacheManager();
        cacheManager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterWrite(10, TimeUnit.MINUTES)
            .recordStats());
        return cacheManager;
    }
    
    @Bean
    @Cacheable("users")
    public User getUserById(Long id) {
        // Expensive database operation
        return userRepository.findById(id);
    }
}
```

### Async Processing Configuration

```java
@Configuration
@EnableAsync
public class AsyncConfiguration {
    
    @Bean("taskExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}

@Service
public class AsyncService {
    
    @Async("taskExecutor")
    public CompletableFuture<String> processAsync(String input) {
        // Simulate async work
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return CompletableFuture.completedFuture("Processed: " + input);
    }
}
```

## Application Events and Listeners

### Custom Application Events

```java
// Event class
public class UserRegistrationEvent extends ApplicationEvent {
    
    private final User user;
    private final String ipAddress;
    
    public UserRegistrationEvent(Object source, User user, String ipAddress) {
        super(source);
        this.user = user;
        this.ipAddress = ipAddress;
    }
    
    public User getUser() { return user; }
    public String getIpAddress() { return ipAddress; }
}

// Event listener
@Component
public class UserRegistrationEventListener {
    
    @EventListener
    public void handleUserRegistration(UserRegistrationEvent event) {
        System.out.println("User registered: " + event.getUser().getUsername());
        logUserActivity(event);
        sendWelcomeEmail(event);
    }
    
    private void logUserActivity(UserRegistrationEvent event) {
        // Log to database or external system
        userActivityService.log(event.getUser(), "REGISTRATION", event.getIpAddress());
    }
    
    private void sendWelcomeEmail(UserRegistrationEvent event) {
        // Send welcome email
        emailService.sendWelcomeEmail(event.getUser());
    }
}
```

### Application Startup Events

```java
@Component
public class ApplicationStartupListener implements ApplicationListener<ApplicationStartedEvent> {
    
    @Override
    public void onApplicationEvent(ApplicationStartedEvent event) {
        System.out.println("Application started at: " + new Date());
        
        // Initialize caches
        initializeCaches();
        
        // Load configuration data
        loadConfigurationData();
    }
    
    private void initializeCaches() {
        // Pre-populate caches
        cacheManager.getCache("users").put("admin", getUserById("admin"));
    }
    
    private void loadConfigurationData() {
        // Load static configuration data
        configService.loadStaticData();
    }
}
```

## Testing Advanced Features

### Integration Tests with Test Containers

```java
@SpringBootTest
@Testcontainers
class UserServiceIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:13")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
    
    @Autowired
    private UserService userService;
    
    @Test
    void testUserCreation() {
        User user = new User("testuser", "test@example.com");
        User savedUser = userService.createUser(user);
        
        assertThat(savedUser.getId()).isNotNull();
        assertThat(savedUser.getUsername()).isEqualTo("testuser");
    }
}
```

### Mocking Complex Dependencies

```java
@ExtendWith(MockitoExtension.class)
class AdvancedServiceTest {
    
    @Mock
    private ExternalApiService externalApiService;
    
    @Mock
    private CacheManager cacheManager;
    
    @InjectMocks
    private AdvancedService advancedService;
    
    @Test
    void testComplexBusinessLogic() {
        // Setup mocks
        when(externalApiService.getData(anyString()))
            .thenReturn(CompletableFuture.completedFuture("mocked data"));
        
        Cache cache = mock(Cache.class);
        when(cacheManager.getCache("results")).thenReturn(cache);
        when(cache.get(any(), any())).thenReturn("cached result");
        
        // Execute
        String result = advancedService.processData("input");
        
        // Verify
        verify(externalApiService).getData("input");
        verify(cache).get("input", String.class);
        assertThat(result).isEqualTo("processed mocked data");
    }
}
```

This completes Chapter 45 on Advanced Spring Boot Features. The next chapters will cover security, microservices, and more.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter45_advanced_spring_boot.md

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
docs/chapter10_exception_handling.md
docs/chapter12_streams_api.md

# Current Time
2/10/2026, 3:27:15 PM (Europe/Berlin, UTC+1:00)

# Context Window Usage
28,034 / 4.096K tokens used (685%)

# Current Mode
ACT MODE
</environment_details>
# Chapter 21: Spring Boot Testing

## Introduction to Spring Boot Testing

Testing is a fundamental part of software development that ensures your application works as expected and helps maintain code quality. Spring Boot provides comprehensive testing support through various frameworks and tools.

### Why Testing Matters

Effective testing helps:
- Catch bugs early in the development cycle
- Ensure code reliability and stability
- Facilitate refactoring with confidence
- Document how components should behave
- Prevent regression when adding new features
- Validate that business logic works correctly

Spring Boot testing capabilities include unit testing, integration testing, and end-to-end testing frameworks.

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ApplicationTests {
    
    @Test
    void contextLoads() {
        // Basic test to ensure Spring context loads correctly
    }
}
```

## Unit Testing with JUnit 5

### Basic Unit Testing Setup

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    void testFindUserById() {
        // Given
        Long userId = 1L;
        User expectedUser = new User("John", "john@example.com");
        when(userRepository.findById(userId)).thenReturn(Optional.of(expectedUser));
        
        // When
        User actualUser = userService.findUserById(userId);
        
        // Then
        assertEquals(expectedUser, actualUser);
        verify(userRepository).findById(userId);
    }
    
    @Test
    void testFindUserByIdNotFound() {
        // Given
        Long userId = 1L;
        when(userRepository.findById(userId)).thenReturn(Optional.empty());
        
        // When & Then
        assertThrows(UserNotFoundException.class, () -> {
            userService.findUserById(userId);
        });
    }
}
```

### Testing Service Layer

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

class OrderServiceTest {
    
    @Mock
    private OrderRepository orderRepository;
    
    @Mock
    private PaymentService paymentService;
    
    @InjectMocks
    private OrderService orderService;
    
    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
    }
    
    @Test
    void testPlaceOrder_Success() {
        // Given
        OrderRequest request = new OrderRequest();
        request.setUserId(1L);
        request.setItems(Arrays.asList(new OrderItem("item1", 2)));
        
        Order expectedOrder = new Order();
        expectedOrder.setId(1L);
        expectedOrder.setStatus("PLACED");
        
        when(orderRepository.save(any(Order.class))).thenReturn(expectedOrder);
        when(paymentService.processPayment(any(PaymentRequest.class)))
            .thenReturn(new PaymentResponse(true, "transaction-123"));
        
        // When
        OrderResult result = orderService.placeOrder(request);
        
        // Then
        assertTrue(result.isSuccess());
        assertEquals("PLACED", result.getOrder().getStatus());
        verify(orderRepository).save(any(Order.class));
        verify(paymentService).processPayment(any(PaymentRequest.class));
    }
    
    @Test
    void testPlaceOrder_PaymentFailure() {
        // Given
        OrderRequest request = new OrderRequest();
        request.setUserId(1L);
        
        when(paymentService.processPayment(any(PaymentRequest.class)))
            .thenReturn(new PaymentResponse(false, "payment failed"));
        
        // When & Then
        assertThrows(PaymentException.class, () -> {
            orderService.placeOrder(request);
        });
    }
}
```

## Integration Testing

### REST Controller Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(UserController.class)
class UserControllerIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testGetUserById() throws Exception {
        // Given
        Long userId = 1L;
        User user = new User("John", "john@example.com");
        when(userService.findUserById(userId)).thenReturn(user);
        
        // When & Then
        mockMvc.perform(get("/api/users/{id}", userId)
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("John"))
                .andExpect(jsonPath("$.email").value("john@example.com"));
    }
    
    @Test
    void testCreateUser() throws Exception {
        // Given
        User user = new User("Jane", "jane@example.com");
        User savedUser = new User("Jane", "jane@example.com");
        savedUser.setId(2L);
        
        when(userService.createUser(any(User.class))).thenReturn(savedUser);
        
        // When & Then
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"name\":\"Jane\",\"email\":\"jane@example.com\"}"))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").value(2L))
                .andExpect(jsonPath("$.name").value("Jane"));
    }
}
```

### Database Integration Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.test.context.TestPropertySource;
import static org.assertj.core.api.Assertions.*;

@DataJpaTest
@TestPropertySource(locations = "classpath:application-test.properties")
class UserRepositoryIntegrationTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    void testFindByUsername() {
        // Given
        User user = new User("John", "john@example.com");
        entityManager.persistAndFlush(user);
        
        // When
        Optional<User> found = userRepository.findByUsername("John");
        
        // Then
        assertThat(found).isPresent();
        assertThat(found.get().getEmail()).isEqualTo("john@example.com");
    }
    
    @Test
    void testFindByEmail() {
        // Given
        User user = new User("Jane", "jane@example.com");
        entityManager.persistAndFlush(user);
        
        // When
        User found = userRepository.findByEmail("jane@example.com");
        
        // Then
        assertThat(found).isNotNull();
        assertThat(found.getName()).isEqualTo("Jane");
    }
    
    @Test
    void testFindAllUsers() {
        // Given
        entityManager.persistAndFlush(new User("John", "john@example.com"));
        entityManager.persistAndFlush(new User("Jane", "jane@example.com"));
        
        // When
        List<User> users = userRepository.findAll();
        
        // Then
        assertThat(users).hasSize(2);
    }
}
```

## Testing with TestContainers

### Docker-based Integration Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.testcontainers.containers.MySQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import static org.assertj.core.api.Assertions.*;

@Testcontainers
@SpringBootTest
class DatabaseIntegrationTest {
    
    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");
    
    @Test
    void testDatabaseConnection() {
        // Test container is automatically started and stopped
        assertThat(mysql.isRunning()).isTrue();
        
        // Your database tests here
        // The container provides a real database for integration testing
    }
}
```

### Testing with Mocked External Services

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.web.client.RestTemplate;
import static org.mockito.Mockito.*;
import static org.assertj.core.api.Assertions.*;

@SpringBootTest
class ExternalServiceIntegrationTest {
    
    @MockBean
    private RestTemplate restTemplate;
    
    @Test
    void testExternalApiCall() {
        // Given
        String apiUrl = "https://api.example.com/users/1";
        UserApiResponse response = new UserApiResponse("John", "john@example.com");
        
        when(restTemplate.getForObject(apiUrl, UserApiResponse.class))
            .thenReturn(response);
        
        // When
        ExternalUserService service = new ExternalUserService(restTemplate);
        User user = service.fetchUser(1L);
        
        // Then
        assertThat(user.getName()).isEqualTo("John");
        verify(restTemplate).getForObject(apiUrl, UserApiResponse.class);
    }
}
```

## Testing Configuration and Profiles

### Profile-based Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import static org.assertj.core.api.Assertions.*;

@SpringBootTest
@ActiveProfiles("test")
class TestProfileTest {
    
    @Test
    void testWithTestProfile() {
        // This test runs with the 'test' profile
        // Configuration from application-test.yml is used
    }
}

// Application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
```

### Test-Specific Configuration

```java
import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Primary;
import org.springframework.test.context.TestPropertySource;

@TestConfiguration
public class TestConfig {
    
    @Bean
    @Primary
    public UserService mockUserService() {
        return Mockito.mock(UserService.class);
    }
    
    @Bean
    @Primary
    public PaymentService mockPaymentService() {
        return Mockito.mock(PaymentService.class);
    }
}

@SpringBootTest(classes = {TestConfig.class})
class TestWithCustomConfiguration {
    
    @Autowired
    private UserService userService;
    
    @Test
    void testWithMockServices() {
        // Services are mocked as configured in TestConfig
        verify(userService).someMethod();
    }
}
```

## Advanced Testing Techniques

### Testing Asynchronous Methods

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.scheduling.annotation.Async;
import static org.awaitility.Awaitility.*;
import static java.util.concurrent.TimeUnit.*;

@SpringBootTest
class AsyncServiceTest {
    
    @Test
    void testAsyncMethod() {
        // Given
        String input = "test";
        
        // When
        CompletableFuture<String> future = asyncService.processData(input);
        
        // Then
        await().atMost(5, SECONDS).until(() -> {
            return future.isDone();
        });
        
        assertThat(future.get()).contains("processed");
    }
}
```

### Testing Exception Handling

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import static org.mockito.Mockito.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(UserController.class)
class ExceptionHandlingTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testUserNotFoundException() throws Exception {
        // Given
        Long userId = 1L;
        when(userService.findUserById(userId)).thenThrow(new UserNotFoundException("User not found"));
        
        // When & Then
        mockMvc.perform(get("/api/users/{id}", userId)
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.message").value("User not found"));
    }
    
    @Test
    void testBadRequestException() throws Exception {
        // When & Then
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{}")) // Invalid JSON
                .andExpect(status().isBadRequest());
    }
}
```

### Performance Testing with JMH

```java
import org.openjdk.jmh.annotations.*;
import org.springframework.boot.test.context.SpringBootTest;
import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MILLISECONDS)
@State(Scope.Thread)
public class ServicePerformanceTest {
    
    @Benchmark
    public void testUserServicePerformance() {
        // Your performance test code here
        userService.findUserById(1L);
    }
    
    @Benchmark
    public void testDatabaseQueryPerformance() {
        // Database query performance test
        userRepository.findAll();
    }
}
```

This concludes Chapter 21 on Spring Boot Testing. The chapter covers essential testing concepts including unit testing with JUnit 5, integration testing, REST controller testing, database testing with TestContainers, profile-based testing, advanced techniques for asynchronous methods and exception handling, and performance testing.
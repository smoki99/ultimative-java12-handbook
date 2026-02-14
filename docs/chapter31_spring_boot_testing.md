# Chapter 31: Spring Boot Testing

## Introduction to Spring Boot Testing

Testing is a crucial part of software development that ensures code quality, reliability, and maintainability. Spring Boot provides comprehensive testing support through its testing framework, making it easier to write unit tests, integration tests, and end-to-end tests.

### Types of Testing in Spring Boot

- Unit testing: Testing individual components in isolation
- Integration testing: Testing components working together
- End-to-end testing: Testing complete application workflows
- Mock testing: Using mock objects to isolate dependencies

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

## Unit Testing with JUnit and Mockito

### Basic Unit Testing Setup

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class UserServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    public void testFindUserById_Success() {
        // Given
        User user = new User(1L, "John Doe", "john@example.com");
        when(userRepository.findById(1L)).thenReturn(java.util.Optional.of(user));
        
        // When
        User result = userService.findUserById(1L);
        
        // Then
        assertNotNull(result);
        assertEquals("John Doe", result.getName());
        verify(userRepository).findById(1L);
    }
    
    @Test
    public void testFindUserById_NotFound() {
        // Given
        when(userRepository.findById(1L)).thenReturn(java.util.Optional.empty());
        
        // When & Then
        assertThrows(UserNotFoundException.class, () -> userService.findUserById(1L));
        verify(userRepository).findById(1L);
    }
}
```

### Testing Service Layer with Mocks

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class OrderServiceTest {
    
    @Mock
    private OrderRepository orderRepository;
    
    @Mock
    private EmailService emailService;
    
    @InjectMocks
    private OrderService orderService;
    
    @Test
    public void testCreateOrder_Success() {
        // Given
        Order order = new Order(1L, "Product A", 2, 25.0);
        Order savedOrder = new Order(1L, "Product A", 2, 25.0);
        
        when(orderRepository.save(any(Order.class))).thenReturn(savedOrder);
        
        // When
        Order result = orderService.createOrder(order);
        
        // Then
        assertNotNull(result);
        assertEquals("Product A", result.getProductName());
        verify(orderRepository).save(order);
        verify(emailService).sendOrderConfirmation(anyString());
    }
    
    @Test
    public void testGetOrdersByStatus() {
        // Given
        List<Order> orders = Arrays.asList(
            new Order(1L, "Product A", 2, 25.0),
            new Order(2L, "Product B", 1, 30.0)
        );
        
        when(orderRepository.findByStatus("PENDING")).thenReturn(orders);
        
        // When
        List<Order> result = orderService.getOrdersByStatus("PENDING");
        
        // Then
        assertEquals(2, result.size());
        verify(orderRepository).findByStatus("PENDING");
    }
}
```

## Integration Testing with @SpringBootTest

### Complete Application Integration Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class UserIntegrationTest {
    
    @LocalServerPort
    private int port;
    
    private final TestRestTemplate restTemplate = new TestRestTemplate();
    
    @Test
    public void testGetUserById_Success() {
        // When
        ResponseEntity<User> response = restTemplate.getForEntity(
            "http://localhost:" + port + "/api/users/1", 
            User.class
        );
        
        // Then
        assertEquals(HttpStatus.OK, response.getStatusCode());
        assertNotNull(response.getBody());
        assertEquals("John Doe", response.getBody().getName());
    }
    
    @Test
    public void testCreateUser_Success() {
        // Given
        User newUser = new User(null, "Jane Smith", "jane@example.com");
        
        // When
        ResponseEntity<User> response = restTemplate.postForEntity(
            "http://localhost:" + port + "/api/users", 
            newUser, 
            User.class
        );
        
        // Then
        assertEquals(HttpStatus.CREATED, response.getStatusCode());
        assertNotNull(response.getBody());
        assertEquals("Jane Smith", response.getBody().getName());
    }
}
```

### Testing with Test Containers

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.junit.jupiter.api.Assertions.*;

@Testcontainers
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class DatabaseIntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:13")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");
    
    @Test
    public void testDatabaseConnection() {
        // Test that our application can connect to the containerized database
        // This will use the container's configuration automatically
        assertNotNull(postgres.getJdbcUrl());
        assertEquals("testdb", postgres.getDatabaseName());
    }
}
```

## Testing REST Controllers

### Controller Layer Testing with MockMvc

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
public class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    public void testGetUserById_Success() throws Exception {
        // Given
        User user = new User(1L, "John Doe", "john@example.com");
        when(userService.findUserById(1L)).thenReturn(user);
        
        // When & Then
        mockMvc.perform(get("/api/users/1")
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("John Doe"))
                .andExpect(jsonPath("$.email").value("john@example.com"));
    }
    
    @Test
    public void testCreateUser_Success() throws Exception {
        // Given
        User user = new User(1L, "Jane Smith", "jane@example.com");
        when(userService.createUser(any(User.class))).thenReturn(user);
        
        // When & Then
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{ \"name\": \"Jane Smith\", \"email\": \"jane@example.com\" }"))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.name").value("Jane Smith"));
    }
    
    @Test
    public void testGetUserById_NotFound() throws Exception {
        // Given
        when(userService.findUserById(999L)).thenThrow(new UserNotFoundException("User not found"));
        
        // When & Then
        mockMvc.perform(get("/api/users/999")
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isNotFound());
    }
}
```

## Testing with Test Data and Fixtures

### Using @BeforeEach for Test Setup

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.TestPropertySource;

import java.util.Arrays;
import java.util.List;

@SpringBootTest
@TestPropertySource(locations = "classpath:application-test.properties")
public class TestDataIntegrationTest {
    
    private List<User> testUsers;
    private List<Order> testOrders;
    
    @BeforeEach
    public void setUpTestData() {
        testUsers = Arrays.asList(
            new User(1L, "John Doe", "john@example.com"),
            new User(2L, "Jane Smith", "jane@example.com"),
            new User(3L, "Bob Johnson", "bob@example.com")
        );
        
        testOrders = Arrays.asList(
            new Order(1L, "Product A", 2, 25.0),
            new Order(2L, "Product B", 1, 30.0)
        );
    }
    
    @Test
    public void testGetAllUsers() {
        // Test that we can retrieve all users from our test data
        assertEquals(3, testUsers.size());
        assertEquals("John Doe", testUsers.get(0).getName());
    }
}
```

### Custom Test Annotations

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@SpringBootTest
@TestPropertySource(locations = "classpath:application-test.properties")
@ActiveProfiles("test")
public @interface IntegrationTest {
}

@IntegrationTest
public class UserIntegrationTests {
    
    @Test
    public void testUserOperations() {
        // This test will run with test configuration
        // and active test profile
    }
}
```

## Advanced Testing Techniques

### Testing Asynchronous Methods

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.scheduling.annotation.Async;

import java.util.concurrent.CompletableFuture;
import java.util.concurrent.TimeUnit;

import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest
public class AsyncServiceTest {
    
    @Autowired
    private AsyncService asyncService;
    
    @Test
    public void testAsyncMethod() throws Exception {
        // When
        CompletableFuture<String> future = asyncService.performAsyncOperation();
        
        // Then
        assertTrue(future.isDone());
        assertEquals("Result", future.get(5, TimeUnit.SECONDS));
    }
}
```

### Testing with Different Profiles

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;

@SpringBootTest
@ActiveProfiles("dev")
public class DevProfileTest {
    
    @Test
    public void testDevConfiguration() {
        // This test runs with dev profile configuration
        // Different database connections, logging levels, etc.
    }
}

@SpringBootTest
@ActiveProfiles("test")
public class TestProfileTest {
    
    @Test
    public void testTestConfiguration() {
        // This test runs with test profile configuration
        // In-memory database, mock services, etc.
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
public class ExceptionHandlingTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    public void testHandleUserNotFoundException() throws Exception {
        // Given
        when(userService.findUserById(999L)).thenThrow(new UserNotFoundException("User not found"));
        
        // When & Then
        mockMvc.perform(get("/api/users/999")
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.message").value("User not found"))
                .andExpect(jsonPath("$.timestamp").exists());
    }
    
    @Test
    public void testHandleBadRequestException() throws Exception {
        // When & Then
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{ \"name\": \"\", \"email\": \"invalid-email\" }"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.message").value("Validation failed"));
    }
}
```

## Performance and Load Testing

### Basic Performance Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

@SpringBootTest
public class PerformanceTest {
    
    @Test
    public void testConcurrentUserOperations() throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(10);
        
        long startTime = System.currentTimeMillis();
        
        // Submit 100 concurrent requests
        for (int i = 0; i < 100; i++) {
            final int userId = i;
            executor.submit(() -> {
                try {
                    // Simulate user operation
                    performUserOperation(userId);
                } catch (Exception e) {
                    throw new RuntimeException(e);
                }
            });
        }
        
        executor.shutdown();
        executor.awaitTermination(30, TimeUnit.SECONDS);
        
        long endTime = System.currentTimeMillis();
        System.out.println("Total time for 100 operations: " + (endTime - startTime) + "ms");
    }
    
    private void performUserOperation(int userId) {
        // Simulate actual operation
        try {
            Thread.sleep(10);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

### Testing with JMeter-like Scenarios

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.ResponseEntity;

import java.util.concurrent.atomic.AtomicInteger;

@SpringBootTest
public class LoadTest {
    
    private final AtomicInteger successCount = new AtomicInteger(0);
    private final AtomicInteger failureCount = new AtomicInteger(0);
    
    @Test
    public void testHighLoadScenario() throws Exception {
        // Simulate high load scenario
        int totalRequests = 1000;
        int concurrentThreads = 50;
        
        ExecutorService executor = Executors.newFixedThreadPool(concurrentThreads);
        
        for (int i = 0; i < totalRequests; i++) {
            final int requestId = i;
            executor.submit(() -> {
                try {
                    // Simulate API call
                    ResponseEntity<String> response = makeApiCall(requestId);
                    if (response.getStatusCode().is2xxSuccessful()) {
                        successCount.incrementAndGet();
                    } else {
                        failureCount.incrementAndGet();
                    }
                } catch (Exception e) {
                    failureCount.incrementAndGet();
                }
            });
        }
        
        executor.shutdown();
        executor.awaitTermination(60, TimeUnit.SECONDS);
        
        System.out.println("Success: " + successCount.get());
        System.out.println("Failures: " + failureCount.get());
    }
    
    private ResponseEntity<String> makeApiCall(int requestId) {
        // Simulate actual API call
        return ResponseEntity.ok("Request " + requestId + " processed");
    }
}
```

This concludes Chapter 31 on Spring Boot Testing. The chapter covers comprehensive testing topics including unit testing with JUnit and Mockito, integration testing with @SpringBootTest, controller testing with MockMvc, test data management, advanced testing techniques, and performance testing strategies.
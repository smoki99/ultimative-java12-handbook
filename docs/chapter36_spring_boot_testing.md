# Chapter 36: Spring Boot Testing

## Introduction to Spring Boot Testing

Testing is a crucial part of software development that ensures code quality, reliability, and maintainability. Spring Boot provides comprehensive testing support through its testing modules, making it easy to write unit tests, integration tests, and end-to-end tests for your applications.

### Key Testing Concepts

- **Unit Testing**: Testing individual components in isolation
- **Integration Testing**: Testing how components work together
- **End-to-End Testing**: Testing complete application workflows
- **Test Coverage**: Ensuring sufficient code coverage
- **Mocking**: Replacing real dependencies with mock objects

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

## Setting Up Testing Dependencies

### Maven Dependencies

```xml
<!-- pom.xml -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.security</groupId>
        <artifactId>spring-security-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.7</version>
            <executions>
                <execution>
                    <goals>
                        <goal>prepare-agent</goal>
                    </goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals>
                        <goal>report</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

## Unit Testing with JUnit 5

### Basic Unit Test Structure

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest
class UserServiceTest {
    
    @Test
    void testCreateUser() {
        // Arrange
        User user = new User("John", "john@example.com");
        
        // Act
        User result = userService.createUser(user);
        
        // Assert
        assertNotNull(result.getId());
        assertEquals("John", result.getName());
        assertEquals("john@example.com", result.getEmail());
    }
    
    @Test
    void testFindUserByIdNotFound() {
        // Arrange
        Long userId = 999L;
        
        // Act & Assert
        assertThrows(UserNotFoundException.class, () -> {
            userService.findById(userId);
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

import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class UserServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @InjectMocks
    private UserService userService;
    
    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
    }
    
    @Test
    void testFindUserById_Success() {
        // Arrange
        Long userId = 1L;
        User expectedUser = new User("John", "john@example.com");
        when(userRepository.findById(userId)).thenReturn(Optional.of(expectedUser));
        
        // Act
        User result = userService.findById(userId);
        
        // Assert
        assertEquals(expectedUser, result);
        verify(userRepository).findById(userId);
    }
    
    @Test
    void testFindUserById_NotFound() {
        // Arrange
        Long userId = 1L;
        when(userRepository.findById(userId)).thenReturn(Optional.empty());
        
        // Act & Assert
        assertThrows(UserNotFoundException.class, () -> userService.findById(userId));
        verify(userRepository).findById(userId);
    }
    
    @Test
    void testCreateUser() {
        // Arrange
        User user = new User("John", "john@example.com");
        User savedUser = new User(1L, "John", "john@example.com");
        when(userRepository.save(user)).thenReturn(savedUser);
        
        // Act
        User result = userService.createUser(user);
        
        // Assert
        assertEquals(savedUser, result);
        verify(userRepository).save(user);
    }
}
```

## Integration Testing

### Testing with Test Containers

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

@Testcontainers
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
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
    
    @Test
    void testCreateUserIntegration() {
        // Test logic here
        User user = new User("John", "john@example.com");
        User savedUser = userService.createUser(user);
        
        assertNotNull(savedUser.getId());
        assertEquals("John", savedUser.getName());
    }
}
```

### Testing REST Controllers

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
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testGetUserById() throws Exception {
        // Arrange
        Long userId = 1L;
        User user = new User(userId, "John", "john@example.com");
        when(userService.findById(userId)).thenReturn(user);
        
        // Act & Assert
        mockMvc.perform(get("/api/users/{id}", userId)
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.id").value(userId))
                .andExpect(jsonPath("$.name").value("John"))
                .andExpect(jsonPath("$.email").value("john@example.com"));
        
        verify(userService).findById(userId);
    }
    
    @Test
    void testCreateUser() throws Exception {
        // Arrange
        User user = new User("John", "john@example.com");
        User savedUser = new User(1L, "John", "john@example.com");
        when(userService.createUser(any(User.class))).thenReturn(savedUser);
        
        // Act & Assert
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{ \"name\": \"John\", \"email\": \"john@example.com\" }"))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").value(1L))
                .andExpect(jsonPath("$.name").value("John"));
        
        verify(userService).createUser(any(User.class));
    }
}
```

## Mocking and Stubbing

### Using Mockito for Mocking

```java
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;

import java.util.Arrays;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class OrderServiceTest {
    
    @Mock
    private OrderRepository orderRepository;
    
    @Mock
    private PaymentService paymentService;
    
    @InjectMocks
    private OrderService orderService;
    
    @Test
    void testProcessOrder_Success() {
        // Arrange
        Order order = new Order(1L, "John", 100.0);
        when(orderRepository.findById(1L)).thenReturn(Optional.of(order));
        when(paymentService.processPayment(any(PaymentRequest.class))).thenReturn(true);
        
        // Act
        boolean result = orderService.processOrder(1L);
        
        // Assert
        assertTrue(result);
        verify(orderRepository).findById(1L);
        verify(paymentService).processPayment(any(PaymentRequest.class));
    }
    
    @Test
    void testProcessOrder_PaymentFailed() {
        // Arrange
        Order order = new Order(1L, "John", 100.0);
        when(orderRepository.findById(1L)).thenReturn(Optional.of(order));
        when(paymentService.processPayment(any(PaymentRequest.class))).thenReturn(false);
        
        // Act
        boolean result = orderService.processOrder(1L);
        
        // Assert
        assertFalse(result);
        verify(orderRepository).findById(1L);
        verify(paymentService).processPayment(any(PaymentRequest.class));
    }
    
    @Test
    void testGetOrdersByUser() {
        // Arrange
        String userName = "John";
        List<Order> orders = Arrays.asList(
            new Order(1L, userName, 100.0),
            new Order(2L, userName, 200.0)
        );
        when(orderRepository.findByUserName(userName)).thenReturn(orders);
        
        // Act
        List<Order> result = orderService.getOrdersByUser(userName);
        
        // Assert
        assertEquals(2, result.size());
        verify(orderRepository).findByUserName(userName);
    }
}
```

## Testing with Different Spring Profiles

### Profile-Specific Test Configuration

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;

@SpringBootTest
@ActiveProfiles("test")
class UserServiceTest {
    
    @Test
    void testUserCreationWithTestProfile() {
        // This test will use the test profile configuration
        User user = new User("John", "john@example.com");
        User savedUser = userService.createUser(user);
        
        assertNotNull(savedUser.getId());
    }
}

// application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
    username: sa
    password: 
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    properties:
      hibernate:
        format_sql: true
```

## Testing Security Features

### Testing Authentication and Authorization

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(AdminController.class)
class AdminControllerSecurityTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    @WithMockUser(username = "admin", roles = {"ADMIN"})
    void testAdminEndpoint_AccessGranted() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isOk());
    }
    
    @Test
    @WithMockUser(username = "user", roles = {"USER"})
    void testAdminEndpoint_AccessDenied() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isForbidden());
    }
    
    @Test
    void testAdminEndpoint_Unauthenticated() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isUnauthorized());
    }
}
```

### Testing JWT Authentication

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(AuthController.class)
class AuthControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private AuthService authService;
    
    @Test
    void testLogin_Success() throws Exception {
        // Arrange
        LoginRequest loginRequest = new LoginRequest("user", "password");
        String token = "jwt-token";
        when(authService.authenticate(any(LoginRequest.class))).thenReturn(token);
        
        // Act & Assert
        mockMvc.perform(post("/api/auth/login")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{ \"username\": \"user\", \"password\": \"password\" }"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.token").value(token));
    }
    
    @Test
    void testLogin_InvalidCredentials() throws Exception {
        // Arrange
        LoginRequest loginRequest = new LoginRequest("user", "wrongpassword");
        when(authService.authenticate(any(LoginRequest.class)))
            .thenThrow(new AuthenticationException("Invalid credentials"));
        
        // Act & Assert
        mockMvc.perform(post("/api/auth/login")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{ \"username\": \"user\", \"password\": \"wrongpassword\" }"))
                .andExpect(status().isUnauthorized());
    }
}
```

## Test Coverage and Reporting

### Configuring Code Coverage

```xml
<!-- pom.xml -->
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.7</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### Test Coverage Configuration

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class CodeCoverageTest {
    
    @Test
    void testBusinessLogic() {
        // This method should be covered by unit tests
        String result = businessService.processData("test");
        assertNotNull(result);
    }
    
    @Test
    void testEdgeCase() {
        // Test edge cases for better coverage
        String result = businessService.processData(null);
        assertNull(result);
    }
}
```

## Best Practices for Testing

### Writing Effective Tests

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class BestPracticesTest {
    
    @Test
    void testWithDescriptiveName() {
        // Arrange
        String input = "valid input";
        User expected = new User("John", "john@example.com");
        
        // Act
        User result = userService.processInput(input);
        
        // Assert
        assertEquals(expected, result);
    }
    
    @Test
    void testMultipleScenarios() {
        // Test positive scenario
        assertTrue(service.isValid("valid"));
        
        // Test negative scenario
        assertFalse(service.isValid(null));
        
        // Test edge case
        assertFalse(service.isValid(""));
    }
    
    @Test
    void testExceptionHandling() {
        assertThrows(IllegalArgumentException.class, () -> {
            service.processInvalidInput(null);
        });
    }
}
```

### Test Organization and Structure

```java
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;

class UserServiceTest {
    
    @Nested
    class CreateUserTests {
        
        @Test
        void testCreateUser_Success() {
            // Test successful user creation
        }
        
        @Test
        void testCreateUser_InvalidEmail() {
            // Test validation with invalid email
        }
    }
    
    @Nested
    class FindUserTests {
        
        @Test
        void testFindUserById_Success() {
            // Test finding existing user
        }
        
        @Test
        void testFindUserById_NotFound() {
            // Test finding non-existent user
        }
    }
}
```

## Performance Testing

### Load Testing with JMeter

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class PerformanceTest {
    
    @Test
    void testApiPerformance() {
        // This would typically be run with external tools like JMeter or Gatling
        // for actual load testing scenarios
        
        // Example of what you might test:
        // - Response times under load
        // - Concurrent request handling
        // - Memory usage patterns
    }
}
```

## Continuous Integration Testing

### GitHub Actions Configuration

```yaml
# .github/workflows/test.yml
name: Test and Build

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Set up JDK 17
      uses: actions/setup-java@v2
      with:
        java-version: '17'
        distribution: 'adopt'
    
    - name: Build with Maven
      run: mvn clean package
    
    - name: Run Tests
      run: mvn test
    
    - name: Generate Coverage Report
      run: mvn jacoco:report
    
    - name: Upload Coverage to Codecov
      uses: codecov/codecov-action@v1
```

## Test Automation and CI/CD

### Integration with Build Tools

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class CiCdIntegrationTest {
    
    @Test
    void testApplicationStartup() {
        // Verify application starts without errors
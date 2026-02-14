# Chapter 18: Spring Boot Testing

## Introduction to Spring Boot Testing

Testing is a crucial aspect of software development that ensures code quality, reliability, and maintainability. Spring Boot provides comprehensive testing support through its testing modules, making it easy to write unit tests, integration tests, and end-to-end tests for your applications.

### Why Testing is Important

Testing in Spring Boot applications helps you:
- Verify that your application works as expected
- Catch bugs early in the development process
- Ensure code changes don't break existing functionality
- Document how your application should behave
- Make refactoring safer and more confident
- Improve code quality and design

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ApplicationTests {
    
    @Test
    void contextLoads() {
        // This test verifies that the Spring context loads successfully
    }
}
```

## Testing Dependencies

### Required Dependencies

```xml
<dependencies>
    <!-- Spring Boot Starter Test -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    
    <!-- JUnit 5 -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    
    <!-- Mockito -->
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <scope>test</scope>
    </dependency>
    
    <!-- Spring Boot Test -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-test</artifactId>
        <scope>test</scope>
    </dependency>
    
    <!-- Spring Security Test -->
    <dependency>
        <groupId>org.springframework.security</groupId>
        <artifactId>spring-security-test</artifactId>
        <scope>test</scope>
    </dependency>
    
    <!-- Testcontainers (for integration tests) -->
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## Unit Testing with Mockito

### Basic Unit Test Structure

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
}
```

### Mocking Dependencies

```java
import org.junit.jupiter.api.Test;
import org.mockito.Mock;
import org.springframework.boot.test.context.SpringBootTest;

import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest
class EmailServiceTest {
    
    @Mock
    private EmailClient emailClient;
    
    private EmailService emailService;
    
    @BeforeEach
    void setUp() {
        emailService = new EmailService(emailClient);
    }
    
    @Test
    void testSendEmail() {
        // Given
        String to = "user@example.com";
        String subject = "Test Subject";
        String body = "Test Body";
        
        // When
        emailService.sendEmail(to, subject, body);
        
        // Then
        verify(emailClient).sendEmail(to, subject, body);
    }
    
    @Test
    void testSendEmailWithException() {
        // Given
        String to = "user@example.com";
        String subject = "Test Subject";
        String body = "Test Body";
        
        doThrow(new RuntimeException("Email failed"))
            .when(emailClient).sendEmail(anyString(), anyString(), anyString());
        
        // When & Then
        assertThrows(RuntimeException.class, () -> {
            emailService.sendEmail(to, subject, body);
        });
    }
}
```

## Integration Testing

### Spring Boot Integration Test

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

import static org.assertj.core.api.Assertions.*;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class UserControllerIntegrationTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    void testGetUserById() {
        // When
        ResponseEntity<User> response = restTemplate.getForEntity("/api/users/1", User.class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().getId()).isEqualTo(1L);
    }
    
    @Test
    void testCreateUser() {
        // Given
        User newUser = new User("Jane", "jane@example.com");
        
        // When
        ResponseEntity<User> response = restTemplate.postForEntity("/api/users", newUser, User.class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().getName()).isEqualTo("Jane");
    }
}
```

### Testing with @DataJpaTest

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;

import static org.assertj.core.api.Assertions.*;

@DataJpaTest
class UserRepositoryTest {
    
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
        User found = userRepository.findByUsername("John");
        
        // Then
        assertThat(found).isNotNull();
        assertThat(found.getName()).isEqualTo("John");
    }
    
    @Test
    void testFindByEmail() {
        // Given
        User user = new User("Jane", "jane@example.com");
        entityManager.persistAndFlush(user);
        
        // When
        Optional<User> found = userRepository.findByEmail("jane@example.com");
        
        // Then
        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("Jane");
    }
}
```

## REST Controller Testing

### Mocking Web Layer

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
        User savedUser = new User(2L, "Jane", "jane@example.com");
        when(userService.createUser(any(User.class))).thenReturn(savedUser);
        
        // When & Then
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"name\":\"Jane\",\"email\":\"jane@example.com\"}"))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").value(2L))
                .andExpect(jsonPath("$.name").value("Jane"));
    }
    
    @Test
    void testDeleteUser() throws Exception {
        // Given
        Long userId = 1L;
        doNothing().when(userService).deleteUser(userId);
        
        // When & Then
        mockMvc.perform(delete("/api/users/{id}", userId))
                .andExpect(status().isNoContent());
    }
}
```

## Testing with Testcontainers

### Database Integration Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.testcontainers.containers.MySQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.assertj.core.api.Assertions.*;

@SpringBootTest
@Testcontainers
class DatabaseIntegrationTest {
    
    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");
    
    @Test
    void testDatabaseConnection() {
        // Test that database connection works with Testcontainers
        assertThat(mysql.isRunning()).isTrue();
        // Your database tests here
    }
}
```

### Testing with Embedded Database

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.assertj.core.api.Assertions.*;

@SpringBootTest
@Testcontainers
class PostgreSQLIntegrationTest {
    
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
    void testPostgreSQLConnection() {
        assertThat(postgres.isRunning()).isTrue();
        // Your PostgreSQL tests here
    }
}
```

## Security Testing

### Testing Authentication and Authorization

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.security.test.context.support.WithUserDetails;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
class SecurityIntegrationTest {
    
    @Test
    @WithMockUser(roles = "USER")
    void testUserAccess() throws Exception {
        mockMvc.perform(get("/api/user/profile"))
                .andExpect(status().isOk());
    }
    
    @Test
    @WithMockUser(roles = "ADMIN")
    void testAdminAccess() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isOk());
    }
    
    @Test
    void testUnauthenticatedAccess() throws Exception {
        mockMvc.perform(get("/api/user/profile"))
                .andExpect(status().isUnauthorized());
    }
    
    @Test
    @WithMockUser(roles = "USER")
    void testInsufficientPermissions() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isForbidden());
    }
}
```

## Mocking External Services

### Testing with RestTemplate

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.ResponseEntity;
import org.springframework.web.client.RestTemplate;

import static org.mockito.Mockito.*;
import static org.assertj.core.api.Assertions.*;

@SpringBootTest
class ExternalServiceIntegrationTest {
    
    @MockBean
    private RestTemplate restTemplate;
    
    private ExternalService externalService;
    
    @BeforeEach
    void setUp() {
        externalService = new ExternalService(restTemplate);
    }
    
    @Test
    void testGetExternalData() {
        // Given
        String url = "https://api.example.com/data";
        Data expectedData = new Data("test");
        ResponseEntity<Data> response = ResponseEntity.ok(expectedData);
        
        when(restTemplate.getForEntity(url, Data.class)).thenReturn(response);
        
        // When
        Data result = externalService.getExternalData(url);
        
        // Then
        assertThat(result).isEqualTo(expectedData);
        verify(restTemplate).getForEntity(url, Data.class);
    }
}
```

## Test Utilities and Helpers

### Custom Test Annotations

```java
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit.jupiter.SpringExtension;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@ExtendWith(SpringExtension.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public @interface IntegrationTest {
    // Custom test annotation for integration tests
}

@IntegrationTest
class MyIntegrationTests {
    
    @Test
    void testSomething() {
        // This test runs with the custom integration test configuration
    }
}
```

### Test Data Builders

```java
public class TestDataBuilder {
    
    public static User userBuilder() {
        return new User("John", "john@example.com");
    }
    
    public static User userBuilder(String name, String email) {
        return new User(name, email);
    }
    
    public static List<User> userListBuilder(int count) {
        return IntStream.range(0, count)
                .mapToObj(i -> new User("User" + i, "user" + i + "@example.com"))
                .collect(Collectors.toList());
    }
}

// Usage in tests
@Test
void testUserList() {
    List<User> users = TestDataBuilder.userListBuilder(5);
    assertEquals(5, users.size());
}
```

## Performance and Load Testing

### Testing with @DirtiesContext

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.annotation.DirtiesContext;

@SpringBootTest
@DirtiesContext(classMode = DirtiesContext.ClassMode.BEFORE_EACH_TEST_METHOD)
class PerformanceTest {
    
    @Test
    void testPerformanceWithCleanContext() {
        // This test runs with a fresh application context
        // Useful for performance testing where you want to avoid state pollution
    }
}
```

### Testing Configuration Properties

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.TestPropertySource;

import static org.assertj.core.api.Assertions.*;

@SpringBootTest
@TestPropertySource(properties = {
    "app.config.feature.enabled=true",
    "app.config.timeout=5000"
})
class ConfigurationTest {
    
    @Autowired
    private AppConfig config;
    
    @Test
    void testConfigurationProperties() {
        assertThat(config.isFeatureEnabled()).isTrue();
        assertThat(config.getTimeout()).isEqualTo(5000);
    }
}
```

## Test Coverage and Best Practices

### Code Coverage with JaCoCo

```xml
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

### Test Organization

```java
// Test class structure
class UserServiceTest {
    
    // Setup methods
    @BeforeEach
    void setUp() { /* ... */ }
    
    @AfterEach
    void tearDown() { /* ... */ }
    
    // Test methods - organized by functionality
    @Nested
    class CreateUserTests {
        @Test
        void testCreateUserWithValidData() { /* ... */ }
        
        @Test
        void testCreateUserWithInvalidData() { /* ... */ }
    }
    
    @Nested
    class FindUserTests {
        @Test
        void testFindUserById() { /* ... */ }
        
        @Test
        void testFindUserByName() { /* ... */ }
    }
}
```

This concludes Chapter 18 on Spring Boot Testing. The chapter covers comprehensive testing strategies including unit testing with Mockito, integration testing, REST controller testing, security testing, and best practices for maintaining high-quality tests in Spring Boot applications.
# Chapter 25: Spring Boot Testing

## Introduction to Spring Boot Testing

Testing is a crucial part of software development, especially in enterprise applications. Spring Boot provides comprehensive testing support that makes it easy to write unit tests, integration tests, and end-to-end tests for your applications.

### Testing Principles in Spring Boot

Effective testing should:
- Test business logic in isolation
- Mock external dependencies
- Verify application behavior under different conditions
- Ensure code quality and prevent regressions
- Cover both positive and negative test cases
- Use appropriate test frameworks and tools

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

## Unit Testing with JUnit 5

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
public class UserServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    public void getUserById_WhenUserExists_ShouldReturnUser() {
        // Given
        Long userId = 1L;
        User expectedUser = new User("john", "john@example.com", "John", "Doe");
        when(userRepository.findById(userId)).thenReturn(Optional.of(expectedUser));
        
        // When
        Optional<User> actualUser = userService.getUserById(userId);
        
        // Then
        assertTrue(actualUser.isPresent());
        assertEquals(expectedUser.getUsername(), actualUser.get().getUsername());
        verify(userRepository).findById(userId);
    }
    
    @Test
    public void getUserById_WhenUserDoesNotExist_ShouldReturnEmpty() {
        // Given
        Long userId = 1L;
        when(userRepository.findById(userId)).thenReturn(Optional.empty());
        
        // When
        Optional<User> actualUser = userService.getUserById(userId);
        
        // Then
        assertFalse(actualUser.isPresent());
        verify(userRepository).findById(userId);
    }
    
    @Test
    public void saveUser_WhenValidUser_ShouldSaveAndReturnUser() {
        // Given
        User userToSave = new User("john", "john@example.com", "John", "Doe");
        User savedUser = new User("john", "john@example.com", "John", "Doe");
        savedUser.setId(1L);
        
        when(userRepository.save(any(User.class))).thenReturn(savedUser);
        
        // When
        User result = userService.saveUser(userToSave);
        
        // Then
        assertNotNull(result.getId());
        assertEquals("john", result.getUsername());
        verify(userRepository).save(userToSave);
    }
}
```

### Testing Service Layer Methods

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
public class UserServiceTest {
    
    @Mock
    private UserRepository userRepository;
    
    @Mock
    private PasswordEncoder passwordEncoder;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    public void createUser_WhenUserDoesNotExist_ShouldCreateAndReturnUser() {
        // Given
        User user = new User("john", "john@example.com", "John", "Doe");
        User savedUser = new User("john", "john@example.com", "John", "Doe");
        savedUser.setId(1L);
        
        when(userRepository.findByUsername("john")).thenReturn(Optional.empty());
        when(passwordEncoder.encode("password")).thenReturn("encodedPassword");
        when(userRepository.save(any(User.class))).thenReturn(savedUser);
        
        // When
        User result = userService.createUser(user, "password");
        
        // Then
        assertNotNull(result.getId());
        assertEquals("john", result.getUsername());
        assertEquals("encodedPassword", result.getPassword());
        verify(userRepository).findByUsername("john");
        verify(passwordEncoder).encode("password");
        verify(userRepository).save(any(User.class));
    }
    
    @Test
    public void createUser_WhenUserAlreadyExists_ShouldThrowException() {
        // Given
        User user = new User("john", "john@example.com", "John", "Doe");
        when(userRepository.findByUsername("john")).thenReturn(Optional.of(new User()));
        
        // When & Then
        assertThrows(ResourceAlreadyExistsException.class, 
                    () -> userService.createUser(user, "password"));
        verify(userRepository).findByUsername("john");
    }
    
    @Test
    public void updateUser_WhenUserExists_ShouldUpdateAndReturnUser() {
        // Given
        Long userId = 1L;
        User existingUser = new User("john", "john@example.com", "John", "Doe");
        existingUser.setId(userId);
        
        User updatedUser = new User("john_doe", "john.doe@example.com", "Johnny", "Doe");
        User savedUser = new User("john_doe", "john.doe@example.com", "Johnny", "Doe");
        savedUser.setId(userId);
        
        when(userRepository.findById(userId)).thenReturn(Optional.of(existingUser));
        when(userRepository.save(any(User.class))).thenReturn(savedUser);
        
        // When
        User result = userService.updateUser(userId, updatedUser);
        
        // Then
        assertEquals("john_doe", result.getUsername());
        assertEquals("john.doe@example.com", result.getEmail());
        verify(userRepository).findById(userId);
        verify(userRepository).save(any(User.class));
    }
}
```

## Integration Testing with @DataJpaTest

### Testing Repository Layer

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;
import static org.assertj.core.api.Assertions.*;

@DataJpaTest
public class UserRepositoryTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private UserRepository userRepository;
    
    @Test
    public void findUserByUsername_WhenUserExists_ShouldReturnUser() {
        // Given
        User user = new User("john", "john@example.com", "John", "Doe");
        entityManager.persistAndFlush(user);
        
        // When
        Optional<User> foundUser = userRepository.findByUsername("john");
        
        // Then
        assertThat(foundUser).isPresent();
        assertThat(foundUser.get().getUsername()).isEqualTo("john");
        assertThat(foundUser.get().getEmail()).isEqualTo("john@example.com");
    }
    
    @Test
    public void findUserByUsername_WhenUserDoesNotExist_ShouldReturnEmpty() {
        // When
        Optional<User> foundUser = userRepository.findByUsername("nonexistent");
        
        // Then
        assertThat(foundUser).isNotPresent();
    }
    
    @Test
    public void saveUser_WhenUserSaved_ShouldPersistAndReturnUser() {
        // Given
        User user = new User("jane", "jane@example.com", "Jane", "Smith");
        
        // When
        User savedUser = userRepository.save(user);
        
        // Then
        assertThat(savedUser.getId()).isNotNull();
        assertThat(savedUser.getUsername()).isEqualTo("jane");
        assertThat(savedUser.getEmail()).isEqualTo("jane@example.com");
    }
}
```

### Testing with @SpringBootTest

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import static org.assertj.core.api.Assertions.*;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class UserIntegrationTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    public void getAllUsers_WhenCalled_ShouldReturnUsers() {
        // When
        ResponseEntity<User[]> response = restTemplate.getForEntity("/api/users", User[].class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().length).isGreaterThanOrEqualTo(0);
    }
    
    @Test
    public void getUserById_WhenUserExists_ShouldReturnUser() {
        // When
        ResponseEntity<User> response = restTemplate.getForEntity("/api/users/1", User.class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().getId()).isEqualTo(1L);
    }
    
    @Test
    public void createUser_WhenValidUser_ShouldCreateAndReturnCreatedUser() {
        // Given
        User user = new User("newuser", "newuser@example.com", "New", "User");
        
        // When
        ResponseEntity<User> response = restTemplate.postForEntity("/api/users", user, User.class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().getUsername()).isEqualTo("newuser");
    }
}
```

## Testing REST Controllers with MockMvc

### Controller Test Setup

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
    public void getAllUsers_WhenCalled_ShouldReturnUsers() throws Exception {
        // Given
        List<User> users = Arrays.asList(
            new User("john", "john@example.com", "John", "Doe"),
            new User("jane", "jane@example.com", "Jane", "Smith")
        );
        
        when(userService.getAllUsers()).thenReturn(users);
        
        // When & Then
        mockMvc.perform(get("/api/users")
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(2))
                .andExpect(jsonPath("$[0].username").value("john"))
                .andExpect(jsonPath("$[1].username").value("jane"));
    }
    
    @Test
    public void getUserById_WhenUserExists_ShouldReturnUser() throws Exception {
        // Given
        User user = new User("john", "john@example.com", "John", "Doe");
        user.setId(1L);
        
        when(userService.getUserById(1L)).thenReturn(Optional.of(user));
        
        // When & Then
        mockMvc.perform(get("/api/users/1")
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.id").value(1L))
                .andExpect(jsonPath("$.username").value("john"))
                .andExpect(jsonPath("$.email").value("john@example.com"));
    }
    
    @Test
    public void getUserById_WhenUserDoesNotExist_ShouldReturnNotFound() throws Exception {
        // Given
        when(userService.getUserById(999L)).thenReturn(Optional.empty());
        
        // When & Then
        mockMvc.perform(get("/api/users/999")
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isNotFound());
    }
    
    @Test
    public void createUser_WhenValidUser_ShouldCreateAndReturnCreatedUser() throws Exception {
        // Given
        User user = new User("newuser", "newuser@example.com", "New", "User");
        User savedUser = new User("newuser", "newuser@example.com", "New", "User");
        savedUser.setId(1L);
        
        when(userService.saveUser(any(User.class))).thenReturn(savedUser);
        
        // When & Then
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(asJsonString(user)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").value(1L))
                .andExpect(jsonPath("$.username").value("newuser"));
    }
    
    @Test
    public void createUser_WhenInvalidUser_ShouldReturnBadRequest() throws Exception {
        // Given
        User invalidUser = new User("", "", "", "");
        
        // When & Then
        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(asJsonString(invalidUser)))
                .andExpect(status().isBadRequest());
    }
    
    private static String asJsonString(final Object obj) {
        try {
            return new ObjectMapper().writeValueAsString(obj);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}
```

## Testing with Test Containers

### Database Integration Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import static org.assertj.core.api.Assertions.*;

@Testcontainers
@SpringBootTest
public class DatabaseIntegrationTest {
    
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
    public void testDatabaseConnection() {
        // This test will use the containerized PostgreSQL database
        // Database operations can be tested here
        assertThat(postgres.isRunning()).isTrue();
    }
}
```

## Testing Asynchronous Operations

### Async Service Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import java.util.concurrent.CompletableFuture;
import static org.mockito.Mockito.*;

@SpringBootTest
@ActiveProfiles("test")
public class AsyncServiceTest {
    
    @Autowired
    private AsyncUserService asyncUserService;
    
    @Test
    public void processUserAsync_WhenCalled_ShouldCompleteSuccessfully() throws Exception {
        // Given
        User user = new User("john", "john@example.com", "John", "Doe");
        
        // When
        CompletableFuture<User> future = asyncUserService.processUserAsync(user);
        User result = future.get(); // This will block until completion
        
        // Then
        assertNotNull(result);
        assertEquals("john", result.getUsername());
    }
    
    @Test
    public void processUsersBatch_WhenCalled_ShouldProcessAllUsers() throws Exception {
        // Given
        List<User> users = Arrays.asList(
            new User("user1", "user1@example.com", "User", "One"),
            new User("user2", "user2@example.com", "User", "Two")
        );
        
        // When
        CompletableFuture<Void> future = asyncUserService.processUsersBatch(users);
        future.get(); // Wait for completion
        
        // Then - Verify behavior
        // Assertions here
    }
}
```

## Test Coverage and Best Practices

### Achieving High Test Coverage

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;

@SpringBootTest
@ActiveProfiles("test")
public class ComprehensiveTest {
    
    @Test
    public void testAllUserOperations() {
        // Test create, read, update, delete operations
        // Test edge cases and error conditions
        // Test boundary conditions
        // Test concurrent access scenarios
    }
    
    @Test
    public void testBusinessLogic() {
        // Test complex business logic
        // Test validation rules
        // Test data transformation logic
        // Test exception handling
    }
    
    @Test
    public void testPerformance() {
        // Test performance under load
        // Test response times
        // Test memory usage
    }
}
```

### Mocking External Services

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.web.client.RestTemplate;

@SpringBootTest
public class ExternalServiceTest {
    
    @MockBean
    private RestTemplate restTemplate;
    
    @Test
    public void callExternalApi_WhenCalled_ShouldReturnData() {
        // Given
        String apiUrl = "https://api.example.com/data";
        String expectedResponse = "{\"id\":1,\"name\":\"Test\"}";
        
        when(restTemplate.getForObject(apiUrl, String.class)).thenReturn(expectedResponse);
        
        // When
        String result = externalService.callApi(apiUrl);
        
        // Then
        assertEquals(expectedResponse, result);
    }
}
```

This concludes Chapter 25 on Spring Boot Testing. The chapter covers comprehensive testing strategies including unit testing with Mockito, integration testing with @DataJpaTest and @SpringBootTest, REST controller testing with MockMvc, and advanced testing patterns like TestContainers and asynchronous testing.
# Chapter 22: Spring Boot MVC

## Introduction to Spring Boot MVC

Model-View-Controller (MVC) is a fundamental architectural pattern that separates an application into three interconnected components. Spring Boot provides excellent support for building MVC applications with minimal configuration.

### Understanding MVC Pattern

The MVC pattern helps organize application logic by separating:
- **Model**: Represents the data and business logic
- **View**: Handles the presentation layer (UI)
- **Controller**: Manages user input and coordinates between Model and View

Spring Boot's MVC implementation provides powerful features for building web applications with RESTful APIs and traditional web pages.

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

## Controller Implementation

### Basic Controller Setup

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.http.ResponseEntity;
import java.util.List;

@RestController
@RequestMapping("/api/users")
public class UserController {
    
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @GetMapping
    public List<User> getAllUsers() {
        return userService.findAll();
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        return userService.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody User user) {
        User savedUser = userService.save(user);
        return ResponseEntity.status(201).body(savedUser);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<User> updateUser(@PathVariable Long id, @RequestBody User user) {
        if (!userService.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        user.setId(id);
        User updatedUser = userService.save(user);
        return ResponseEntity.ok(updatedUser);
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        if (!userService.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        userService.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

### Advanced Controller Features

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.validation.annotation.Validated;
import javax.validation.Valid;
import javax.validation.constraints.Min;
import java.io.IOException;

@RestController
@RequestMapping("/api/products")
@Validated
public class ProductController {
    
    private final ProductService productService;
    
    public ProductController(ProductService productService) {
        this.productService = productService;
    }
    
    @GetMapping
    public Page<Product> getProducts(
            @RequestParam(defaultValue = "0") @Min(0) int page,
            @RequestParam(defaultValue = "10") @Min(1) int size,
            @RequestParam(required = false) String category,
            @RequestParam(required = false) String sortBy) {
        return productService.findPaginated(page, size, category, sortBy);
    }
    
    @GetMapping("/search")
    public List<Product> searchProducts(@RequestParam String query) {
        return productService.search(query);
    }
    
    @PostMapping("/{id}/image")
    public ResponseEntity<String> uploadImage(
            @PathVariable Long id,
            @RequestParam("file") MultipartFile file) throws IOException {
        String imageUrl = productService.uploadImage(id, file);
        return ResponseEntity.ok(imageUrl);
    }
    
    @GetMapping("/export")
    public ResponseEntity<byte[]> exportProducts() {
        byte[] data = productService.exportToExcel();
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_OCTET_STREAM);
        headers.setContentDispositionFormData("attachment", "products.xlsx");
        return new ResponseEntity<>(data, headers, 200);
    }
}
```

## Request Mapping and Parameters

### Different Types of Request Mappings

```java
@RestController
@RequestMapping("/api")
public class MappingController {
    
    // Basic GET mapping
    @GetMapping("/hello")
    public String hello() {
        return "Hello World!";
    }
    
    // Path variable mapping
    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
    
    // Path variable with custom name
    @GetMapping("/users/by-name/{userName}")
    public User getUserByName(@PathVariable("userName") String name) {
        return userService.findByName(name);
    }
    
    // Query parameter mapping
    @GetMapping("/search")
    public List<User> search(
            @RequestParam String q,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        return userService.search(q, page, size);
    }
    
    // Multiple query parameters
    @GetMapping("/filter")
    public List<User> filter(
            @RequestParam(required = false) String name,
            @RequestParam(required = false) String email,
            @RequestParam(required = false) Integer age) {
        return userService.filter(name, email, age);
    }
    
    // Request body mapping
    @PostMapping("/users")
    public User createUser(@RequestBody @Valid User user) {
        return userService.save(user);
    }
    
    // Header parameter mapping
    @GetMapping("/protected")
    public String protectedResource(@RequestHeader("Authorization") String auth) {
        return "Protected content";
    }
}
```

## Exception Handling

### Global Exception Handler

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;

@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleUserNotFound(
            UserNotFoundException ex, WebRequest request) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            request.getDescription(false)
        );
        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }
    
    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(
            ValidationException ex, WebRequest request) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.BAD_REQUEST.value(),
            ex.getMessage(),
            request.getDescription(false)
        );
        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneric(
            Exception ex, WebRequest request) {
        ErrorResponse error = new ErrorResponse(
            HttpStatus.INTERNAL_SERVER_ERROR.value(),
            "Internal server error",
            request.getDescription(false)
        );
        return new ResponseEntity<>(error, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}

// Error response structure
public class ErrorResponse {
    private int status;
    private String message;
    private String details;
    
    public ErrorResponse(int status, String message, String details) {
        this.status = status;
        this.message = message;
        this.details = details;
    }
    
    // Getters and setters
}
```

## View Resolution and Templates

### Thymeleaf Template Integration

```java
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

@Controller
public class WebController {
    
    private final UserService userService;
    
    public WebController(UserService userService) {
        this.userService = userService;
    }
    
    @GetMapping("/")
    public String home(Model model) {
        model.addAttribute("users", userService.findAll());
        return "home";
    }
    
    @GetMapping("/users")
    public String users(Model model) {
        model.addAttribute("users", userService.findAll());
        return "users";
    }
    
    @GetMapping("/users/new")
    public String newUserForm(Model model) {
        model.addAttribute("user", new User());
        return "user-form";
    }
    
    @PostMapping("/users")
    public String saveUser(@ModelAttribute User user, Model model) {
        userService.save(user);
        model.addAttribute("success", "User saved successfully!");
        return "redirect:/users";
    }
}
```

### Template Example (Thymeleaf)

```html
<!-- home.html -->
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Spring Boot MVC</title>
</head>
<body>
    <h1>Welcome to Spring Boot MVC</h1>
    
    <div th:if="${users}">
        <h2>Users (${users.size()})</h2>
        <ul>
            <li th:each="user : ${users}" th:text="${user.name}"></li>
        </ul>
    </div>
    
    <a href="/users/new">Add New User</a>
</body>
</html>
```

## Request and Response Handling

### Advanced Request Processing

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.http.ResponseEntity;
import org.springframework.http.HttpHeaders;
import java.util.Map;

@RestController
@RequestMapping("/api/data")
public class DataController {
    
    @PostMapping("/upload")
    public ResponseEntity<Map<String, Object>> uploadFile(
            @RequestParam("file") MultipartFile file,
            @RequestParam(required = false) String description) {
        
        // Validate file
        if (file.isEmpty()) {
            return ResponseEntity.badRequest().build();
        }
        
        // Process file
        String fileName = file.getOriginalFilename();
        long fileSize = file.getSize();
        
        Map<String, Object> response = Map.of(
            "fileName", fileName,
            "fileSize", fileSize,
            "description", description,
            "status", "uploaded"
        );
        
        return ResponseEntity.ok(response);
    }
    
    @GetMapping("/download/{id}")
    public ResponseEntity<byte[]> downloadFile(@PathVariable String id) {
        byte[] data = fileService.download(id);
        
        HttpHeaders headers = new HttpHeaders();
        headers.add(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=" + id);
        
        return ResponseEntity.ok()
                .headers(headers)
                .body(data);
    }
    
    @PatchMapping("/users/{id}")
    public ResponseEntity<User> partialUpdate(
            @PathVariable Long id,
            @RequestBody Map<String, Object> updates) {
        User user = userService.partialUpdate(id, updates);
        return ResponseEntity.ok(user);
    }
}
```

## CORS and Security Configuration

### CORS Configuration

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig {
    
    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**")
                        .allowedOrigins("http://localhost:3000", "https://yourdomain.com")
                        .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                        .allowedHeaders("*")
                        .allowCredentials(true)
                        .maxAge(3600);
            }
        };
    }
}
```

### Security Integration

```java
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityCustomizer;
import org.springframework.security.web.SecurityFilterChain;

@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .cors(cors -> cors.configurationSource(request -> {
                CorsConfiguration config = new CorsConfiguration();
                config.setAllowedOrigins(Arrays.asList("*"));
                config.setAllowedMethods(Arrays.asList("*"));
                config.setAllowedHeaders(Arrays.asList("*"));
                return config;
            }))
            .csrf(csrf -> csrf.disable());
        
        return http.build();
    }
}
```

This concludes Chapter 22 on Spring Boot MVC. The chapter covers essential MVC concepts including controller implementation, request mapping with various parameter types, exception handling, view resolution with templates, advanced request/response handling, and CORS/security integration.
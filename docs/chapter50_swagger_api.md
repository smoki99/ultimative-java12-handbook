# Chapter 50: Swagger and API Documentation

## Introduction to API Documentation with Swagger

API documentation is crucial for building maintainable and user-friendly applications. This chapter covers comprehensive API documentation using Swagger/OpenAPI with Spring Boot.

### Key Topics Covered

- Setting up Swagger in Spring Boot
- Documenting REST APIs with OpenAPI annotations
- Configuring Swagger UI
- Advanced documentation features
- Versioning APIs
- Security documentation

## Setting Up Swagger in Spring Boot

To get started with Swagger in a Spring Boot application, you'll need to add the necessary dependencies to your project.

### Maven Dependencies

```xml
<dependencies>
    <!-- Spring Boot Web Starter -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    
    <!-- Swagger/OpenAPI Dependencies -->
    <dependency>
        <groupId>io.springfox</groupId>
        <artifactId>springfox-swagger2</artifactId>
        <version>3.0.0</version>
    </dependency>
    
    <dependency>
        <groupId>io.springfox</groupId>
        <artifactId>springfox-swagger-ui</artifactId>
        <version>3.0.0</version>
    </dependency>
    
    <!-- Alternative: Springdoc OpenAPI (Recommended for newer projects) -->
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-ui</artifactId>
        <version>1.6.14</version>
    </dependency>
</dependencies>
```

### Gradle Dependencies

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    
    // Swagger dependencies
    implementation 'io.springfox:springfox-swagger2:3.0.0'
    implementation 'io.springfox:springfox-swagger-ui:3.0.0'
    
    // Alternative: Springdoc OpenAPI (Recommended for newer projects)
    implementation 'org.springdoc:springdoc-openapi-ui:1.6.14'
}
```

## Basic Swagger Configuration

### Using Springfox (Legacy approach)

```java
@Configuration
@EnableSwagger2
public class SwaggerConfig {
    
    @Bean
    public Docket api() {
        return new Docket(DocumentationType.SWAGGER_2)
                .select()
                .apis(RequestHandlerSelectors.basePackage("com.example.controller"))
                .paths(PathSelectors.any())
                .build()
                .apiInfo(apiInfo());
    }
    
    private ApiInfo apiInfo() {
        return new ApiInfoBuilder()
                .title("My Application API")
                .description("API documentation for My Spring Boot Application")
                .version("1.0.0")
                .license("MIT License")
                .licenseUrl("https://opensource.org/licenses/MIT")
                .contact(new Contact("Developer Team", "https://example.com", "dev@example.com"))
                .build();
    }
}
```

### Using Springdoc OpenAPI (Recommended approach)

```java
@Configuration
public class OpenApiConfig {
    
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("My Application API")
                        .version("1.0.0")
                        .description("API documentation for My Spring Boot Application")
                        .license(new License().name("MIT License").url("https://opensource.org/licenses/MIT"))
                        .contact(new Contact()
                                .name("Developer Team")
                                .url("https://example.com")
                                .email("dev@example.com")))
                .servers(Arrays.asList(
                        new Server().url("http://localhost:8080").description("Development server"),
                        new Server().url("https://api.example.com").description("Production server")
                ));
    }
}
```

## Documenting REST Controllers

### Basic Controller Documentation

```java
@RestController
@RequestMapping("/api/users")
@Api(tags = "User Management", description = "Operations related to user management")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    @ApiOperation(value = "Get all users", notes = "Returns a list of all users in the system")
    @ApiResponses(value = {
        @ApiResponse(code = 200, message = "Successfully retrieved users"),
        @ApiResponse(code = 500, message = "Internal server error")
    })
    public ResponseEntity<List<User>> getAllUsers() {
        List<User> users = userService.findAll();
        return ResponseEntity.ok(users);
    }
    
    @GetMapping("/{id}")
    @ApiOperation(value = "Get user by ID", notes = "Returns a specific user based on the ID provided")
    @ApiImplicitParam(name = "id", value = "User ID", required = true, dataType = "Long", paramType = "path")
    @ApiResponses(value = {
        @ApiResponse(code = 200, message = "Successfully retrieved user"),
        @ApiResponse(code = 404, message = "User not found"),
        @ApiResponse(code = 500, message = "Internal server error")
    })
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        User user = userService.findById(id);
        return user != null ? ResponseEntity.ok(user) : ResponseEntity.notFound().build();
    }
    
    @PostMapping
    @ApiOperation(value = "Create a new user", notes = "Creates a new user in the system")
    @ApiResponses(value = {
        @ApiResponse(code = 201, message = "User created successfully"),
        @ApiResponse(code = 400, message = "Invalid input data"),
        @ApiResponse(code = 500, message = "Internal server error")
    })
    public ResponseEntity<User> createUser(@Valid @RequestBody User user) {
        User savedUser = userService.save(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(savedUser);
    }
    
    @PutMapping("/{id}")
    @ApiOperation(value = "Update a user", notes = "Updates an existing user in the system")
    @ApiResponses(value = {
        @ApiResponse(code = 200, message = "User updated successfully"),
        @ApiResponse(code = 404, message = "User not found"),
        @ApiResponse(code = 400, message = "Invalid input data"),
        @ApiResponse(code = 500, message = "Internal server error")
    })
    public ResponseEntity<User> updateUser(@PathVariable Long id, @Valid @RequestBody User user) {
        User updatedUser = userService.update(id, user);
        return updatedUser != null ? ResponseEntity.ok(updatedUser) : ResponseEntity.notFound().build();
    }
    
    @DeleteMapping("/{id}")
    @ApiOperation(value = "Delete a user", notes = "Deletes a specific user from the system")
    @ApiResponses(value = {
        @ApiResponse(code = 204, message = "User deleted successfully"),
        @ApiResponse(code = 404, message = "User not found"),
        @ApiResponse(code = 500, message = "Internal server error")
    })
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        boolean deleted = userService.delete(id);
        return deleted ? ResponseEntity.noContent().build() : ResponseEntity.notFound().build();
    }
}
```

### Using Springdoc OpenAPI Annotations (Modern approach)

```java
@RestController
@RequestMapping("/api/users")
@Tag(name = "User Management", description = "Operations related to user management")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    @Operation(summary = "Get all users", description = "Returns a list of all users in the system")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Successfully retrieved users"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<List<User>> getAllUsers() {
        List<User> users = userService.findAll();
        return ResponseEntity.ok(users);
    }
    
    @GetMapping("/{id}")
    @Operation(summary = "Get user by ID", description = "Returns a specific user based on the ID provided")
    @Parameter(description = "User ID", required = true, example = "1")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Successfully retrieved user"),
        @ApiResponse(responseCode = "404", description = "User not found"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<User> getUserById(@PathVariable @Parameter(description = "User ID") Long id) {
        User user = userService.findById(id);
        return user != null ? ResponseEntity.ok(user) : ResponseEntity.notFound().build();
    }
    
    @PostMapping
    @Operation(summary = "Create a new user", description = "Creates a new user in the system")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "201", description = "User created successfully"),
        @ApiResponse(responseCode = "400", description = "Invalid input data"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<User> createUser(@Valid @RequestBody @Parameter(description = "User object to be created") User user) {
        User savedUser = userService.save(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(savedUser);
    }
    
    @PutMapping("/{id}")
    @Operation(summary = "Update a user", description = "Updates an existing user in the system")
    @Parameter(description = "User ID", required = true, example = "1")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "User updated successfully"),
        @ApiResponse(responseCode = "404", description = "User not found"),
        @ApiResponse(responseCode = "400", description = "Invalid input data"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<User> updateUser(@PathVariable @Parameter(description = "User ID") Long id, 
                                         @Valid @RequestBody @Parameter(description = "Updated user object") User user) {
        User updatedUser = userService.update(id, user);
        return updatedUser != null ? ResponseEntity.ok(updatedUser) : ResponseEntity.notFound().build();
    }
    
    @DeleteMapping("/{id}")
    @Operation(summary = "Delete a user", description = "Deletes a specific user from the system")
    @Parameter(description = "User ID", required = true, example = "1")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "204", description = "User deleted successfully"),
        @ApiResponse(responseCode = "404", description = "User not found"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<Void> deleteUser(@PathVariable @Parameter(description = "User ID") Long id) {
        boolean deleted = userService.delete(id);
        return deleted ? ResponseEntity.noContent().build() : ResponseEntity.notFound().build();
    }
}
```

## Advanced Documentation Features

### Request and Response Models Documentation

```java
@ApiModel(description = "User entity representing a system user")
public class User {
    
    @ApiModelProperty(value = "Unique identifier of the user", example = "1", position = 1)
    private Long id;
    
    @ApiModelProperty(value = "First name of the user", example = "John", required = true, position = 2)
    @NotBlank(message = "First name is required")
    @Size(min = 2, max = 50, message = "First name must be between 2 and 50 characters")
    private String firstName;
    
    @ApiModelProperty(value = "Last name of the user", example = "Doe", required = true, position = 3)
    @NotBlank(message = "Last name is required")
    @Size(min = 2, max = 50, message = "Last name must be between 2 and 50 characters")
    private String lastName;
    
    @ApiModelProperty(value = "Email address of the user", example = "john.doe@example.com", required = true, position = 4)
    @NotBlank(message = "Email is required")
    @Email(message = "Email should be valid")
    private String email;
    
    @ApiModelProperty(value = "Date of birth of the user", example = "1990-01-01", position = 5)
    private LocalDate dateOfBirth;
    
    @ApiModelProperty(value = "User's role in the system", example = "USER", allowableValues = "USER,ADMIN,MODERATOR", position = 6)
    @Enumerated(EnumType.STRING)
    private UserRole role;
    
    // Constructors
    public User() {}
    
    public User(String firstName, String lastName, String email) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.email = email;
    }
    
    // Getters and setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    
    public String getFirstName() { return firstName; }
    public void setFirstName(String firstName) { this.firstName = firstName; }
    
    public String getLastName() { return lastName; }
    public void setLastName(String lastName) { this.lastName = lastName; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public LocalDate getDateOfBirth() { return dateOfBirth; }
    public void setDateOfBirth(LocalDate dateOfBirth) { this.dateOfBirth = dateOfBirth; }
    
    public UserRole getRole() { return role; }
    public void setRole(UserRole role) { this.role = role; }
}

// Enum documentation
@ApiModel(description = "User roles in the system")
public enum UserRole {
    @ApiModelProperty(value = "Standard user with basic permissions")
    USER,
    
    @ApiModelProperty(value = "Administrator with full permissions")
    ADMIN,
    
    @ApiModelProperty(value = "Moderator with limited administrative permissions")
    MODERATOR
}
```

### Advanced Controller with Complex Operations

```java
@RestController
@RequestMapping("/api/users")
@Tag(name = "User Management", description = "Operations related to user management")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    @Operation(summary = "Get all users with pagination and filtering", 
              description = "Returns a paginated list of users with optional filtering capabilities")
    @Parameters({
        @Parameter(name = "page", description = "Page number (0-based)", example = "0"),
        @Parameter(name = "size", description = "Number of items per page", example = "10"),
        @Parameter(name = "sort", description = "Sort criteria (field,asc|desc)", example = "id,asc"),
        @Parameter(name = "firstName", description = "Filter by first name", example = "John"),
        @Parameter(name = "lastName", description = "Filter by last name", example = "Doe"),
        @Parameter(name = "email", description = "Filter by email", example = "john@example.com")
    })
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Successfully retrieved users"),
        @ApiResponse(responseCode = "400", description = "Invalid pagination parameters"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<Page<User>> getAllUsers(
            @Parameter(description = "Page number (0-based)") @RequestParam(defaultValue = "0") int page,
            @Parameter(description = "Number of items per page") @RequestParam(defaultValue = "10") int size,
            @Parameter(description = "Sort criteria") @RequestParam(defaultValue = "id,asc") String sort,
            @Parameter(description = "Filter by first name") @RequestParam(required = false) String firstName,
            @Parameter(description = "Filter by last name") @RequestParam(required = false) String lastName,
            @Parameter(description = "Filter by email") @RequestParam(required = false) String email) {
        
        Pageable pageable = PageRequest.of(page, size, Sort.by(sort.split(",")));
        Page<User> users = userService.findAllWithFilters(firstName, lastName, email, pageable);
        return ResponseEntity.ok(users);
    }
    
    @GetMapping("/search")
    @Operation(summary = "Search users by criteria", description = "Searches for users based on multiple criteria")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Successfully found matching users"),
        @ApiResponse(responseCode = "400", description = "Invalid search parameters"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<List<User>> searchUsers(
            @Parameter(description = "Search term to match in first name, last name, or email") 
            @RequestParam(required = false) String searchTerm,
            @Parameter(description = "Minimum age for filtering") 
            @RequestParam(required = false) Integer minAge,
            @Parameter(description = "Maximum age for filtering") 
            @RequestParam(required = false) Integer maxAge) {
        
        List<User> users = userService.searchUsers(searchTerm, minAge, maxAge);
        return ResponseEntity.ok(users);
    }
    
    @PostMapping("/bulk")
    @Operation(summary = "Create multiple users", description = "Creates multiple users in a single request")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "201", description = "Users created successfully"),
        @ApiResponse(responseCode = "400", description = "Invalid input data"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<List<User>> createBulkUsers(
            @Parameter(description = "List of users to be created") 
            @RequestBody @Valid List<User> users) {
        
        List<User> createdUsers = userService.createBulk(users);
        return ResponseEntity.status(HttpStatus.CREATED).body(createdUsers);
    }
    
    @GetMapping("/statistics")
    @Operation(summary = "Get user statistics", description = "Returns statistical information about users")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "Successfully retrieved statistics"),
        @ApiResponse(responseCode = "500", description = "Internal server error")
    })
    public ResponseEntity<UserStatistics> getUserStatistics() {
        UserStatistics stats = userService.getStatistics();
        return ResponseEntity.ok(stats);
    }
}
```

## Security Documentation

### API Security with Swagger

```java
@Configuration
public class OpenApiConfig {
    
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("My Application API")
                        .version("1.0.0")
                        .description("API documentation for My Spring Boot Application")
                        .license(new License().name("MIT License").url("https://opensource.org/licenses/MIT"))
                        .contact(new Contact()
                                .name("Developer Team")
                                .url("https://example.com")
                                .email("dev@example.com")))
                .components(new Components()
                        .addSecuritySchemes("bearerAuth", new SecurityScheme()
                                .type(SecurityScheme.Type.HTTP)
                                .scheme("bearer")
                                .bearerFormat("JWT")
                                .description
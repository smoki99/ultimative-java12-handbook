# Chapter 14: Spring Boot Basics

## Introduction to Spring Boot

Spring Boot is an extension of the Spring framework that simplifies the creation of stand-alone, production-grade Spring-based applications. It provides opinionated defaults and auto-configuration to reduce the amount of boilerplate code needed.

### What is Spring Boot?

Spring Boot makes it easy to create stand-alone, production-grade Spring-based Applications that you can "just run". It takes an opinionated view of the Spring platform and third-party libraries so you can get started with minimum setup and configuration.

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

## Setting Up Spring Boot

### Prerequisites

Before starting with Spring Boot, ensure you have:
- Java 8 or higher installed
- An IDE (IntelliJ IDEA, Eclipse, or VS Code)
- Maven or Gradle build tool

### Creating a Spring Boot Project

#### Using Spring Initializr (Recommended)

You can create a Spring Boot project using the official Spring Initializr website or your IDE's built-in Spring Boot support.

```xml
<!-- For Maven projects - pom.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.7.0</version>
        <relativePath/>
    </parent>
    
    <groupId>com.example</groupId>
    <artifactId>my-spring-boot-app</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>my-spring-boot-app</name>
    
    <properties>
        <java.version>12</java.version>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

## Core Concepts

### Spring Boot Annotations

#### @SpringBootApplication

The `@SpringBootApplication` annotation is a convenience annotation that combines:
- `@SpringBootConfiguration`
- `@EnableAutoConfiguration`
- `@ComponentScan`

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

#### Component Scanning

Spring Boot automatically scans for components in the package and sub-packages of your main application class.

```java
import org.springframework.stereotype.Component;

@Component
public class MyService {
    public String getMessage() {
        return "Hello from Spring Boot!";
    }
}
```

### Auto-Configuration

Spring Boot's auto-configuration automatically configures your Spring application based on the dependencies you have added to the project.

```java
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
import org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration;

// Exclude auto-configuration for specific features
@SpringBootApplication(exclude = {
    DataSourceAutoConfiguration.class,
    HibernateJpaAutoConfiguration.class
})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

## Spring Boot Application Structure

### Standard Directory Layout

```
src/
└── main/
    ├── java/
    │   └── com/example/demo/
    │       ├── DemoApplication.java
    │       ├── controller/
    │       │   └── HelloController.java
    │       ├── service/
    │       │   └── HelloService.java
    │       └── model/
    │           └── User.java
    └── resources/
        ├── application.properties
        └── static/
            └── index.html
```

### Main Application Class

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## Configuration

### application.properties

Spring Boot uses `application.properties` or `application.yml` for configuration.

```properties
# application.properties
server.port=8080
spring.application.name=my-spring-boot-app

# Database configuration
spring.datasource.url=jdbc:h2:~/test
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver

# JPA/Hibernate configuration
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
```

### Environment-Specific Configuration

```properties
# application-dev.properties
server.port=8081
logging.level.com.example=DEBUG

# application-prod.properties
server.port=80
logging.level.com.example=WARN
```

## Creating REST Controllers

### Basic REST Controller

```java
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api")
public class HelloController {
    
    @GetMapping("/hello")
    public String hello() {
        return "Hello, Spring Boot!";
    }
    
    @GetMapping("/hello/{name}")
    public String hello(@PathVariable String name) {
        return "Hello, " + name + "!";
    }
    
    @PostMapping("/echo")
    public String echo(@RequestBody String message) {
        return "You said: " + message;
    }
}
```

### Controller with Request Parameters

```java
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping
    public List<User> getUsers(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size,
            @RequestParam(required = false) String sortBy) {
        // Implementation here
        return new ArrayList<>();
    }
    
    @GetMapping("/{id}")
    public User getUserById(@PathVariable Long id) {
        // Implementation here
        return new User();
    }
    
    @PostMapping
    public User createUser(@RequestBody User user) {
        // Implementation here
        return user;
    }
}
```

## Dependency Injection

### Using @Autowired

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class UserService {
    
    @Autowired
    private UserRepository userRepository;
    
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
}

@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    public List<User> getAllUsers() {
        return userService.getAllUsers();
    }
}
```

### Constructor Injection (Recommended)

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class UserService {
    
    private final UserRepository userRepository;
    
    // Constructor injection - recommended approach
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
}
```

## Testing with Spring Boot

### Unit Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
class DemoApplicationTests {
    
    @Test
    void contextLoads() {
        // Test that the application context loads correctly
    }
}
```

### REST Controller Testing

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(HelloController.class)
class HelloControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void helloShouldReturnMessage() throws Exception {
        mockMvc.perform(get("/api/hello")
                .accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(content().string("Hello, Spring Boot!"));
    }
}
```

## Spring Boot Actuator

### Enabling Actuator

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Actuator Endpoints

```properties
# application.properties
management.endpoints.web.exposure.include=health,info,metrics,beans
management.endpoint.health.show-details=always
```

## Spring Boot Profiles

### Using Profiles

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

@Component
@Profile("dev")
public class DevDatabaseConfig {
    
    @Value("${dev.database.url}")
    private String databaseUrl;
    
    // Configuration for development environment
}

@Component
@Profile("prod")
public class ProdDatabaseConfig {
    
    @Value("${prod.database.url}")
    private String databaseUrl;
    
    // Configuration for production environment
}
```

## Building and Running

### Running the Application

```bash
# Using Maven
mvn spring-boot:run

# Using Gradle
./gradlew bootRun

# Building executable JAR
mvn clean package
java -jar target/my-spring-boot-app-0.0.1-SNAPSHOT.jar
```

## Common Spring Boot Starters

### Essential Starters

```xml
<!-- Web application -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Data JPA -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- Test utilities -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- Validation -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

This completes Chapter 14 on Spring Boot Basics. The chapter covers the fundamental concepts of Spring Boot including project setup, core annotations, configuration, REST controllers, dependency injection, testing, and common starters needed for building Spring Boot applications.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter14_spring_boot_basics.md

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
docs/chapter10_exception_handling.md
docs/chapter12_streams_api.md
docs/chapter14_spring_boot_basics.md

# Current Time
2/10/2026, 12:05:15 PM (Europe/Berlin, UTC+1:00)

# Context Window Usage
31,716 / 4.096K tokens used (769%)

# Current Mode
ACT MODE
</environment_details>
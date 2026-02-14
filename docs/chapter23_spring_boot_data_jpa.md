# Chapter 23: Spring Boot Data JPA

## Introduction to Spring Boot Data JPA

Spring Data JPA is a powerful framework that simplifies data access in Spring applications by providing a high-level abstraction over JPA (Java Persistence API). It reduces boilerplate code and provides easy-to-use repository patterns for database operations.

### Understanding JPA and Spring Data

JPA is a Java specification for managing relational data in applications. Spring Data JPA builds upon this by:
- Providing repository interfaces with automatic implementation
- Supporting method name queries
- Offering pagination and sorting capabilities
- Enabling easy integration with Spring's dependency injection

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

## Setting Up JPA Configuration

### Dependencies and Configuration

```xml
<!-- Maven dependencies -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

```properties
# application.properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# H2 Console (for development)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

### Entity Definition

```java
import javax.persistence.*;
import java.time.LocalDateTime;
import java.util.List;

@Entity
@Table(name = "users")
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, unique = true)
    private String username;
    
    @Column(nullable = false)
    private String email;
    
    @Column(name = "first_name")
    private String firstName;
    
    @Column(name = "last_name")
    private String lastName;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Order> orders;
    
    // Constructors
    public User() {}
    
    public User(String username, String email, String firstName, String lastName) {
        this.username = username;
        this.email = email;
        this.firstName = firstName;
        this.lastName = lastName;
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
    }
    
    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public String getFirstName() { return firstName; }
    public void setFirstName(String firstName) { this.firstName = firstName; }
    
    public String getLastName() { return lastName; }
    public void setLastName(String lastName) { this.lastName = lastName; }
    
    public LocalDateTime getCreatedAt() { return createdAt; }
    public void setCreatedAt(LocalDateTime createdAt) { this.createdAt = createdAt; }
    
    public LocalDateTime getUpdatedAt() { return updatedAt; }
    public void setUpdatedAt(LocalDateTime updatedAt) { this.updatedAt = updatedAt; }
    
    public List<Order> getOrders() { return orders; }
    public void setOrders(List<Order> orders) { this.orders = orders; }
}
```

## Repository Interfaces

### Basic Repository Operations

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;
import java.util.List;
import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Method name query - finds by username
    Optional<User> findByUsername(String username);
    
    // Method name query - finds by email
    Optional<User> findByEmail(String email);
    
    // Method name query - finds users by first name
    List<User> findByFirstName(String firstName);
    
    // Method name query - finds users by last name starting with
    List<User> findByLastNameStartingWith(String lastName);
    
    // Method name query - finds users created after date
    List<User> findByCreatedAtAfter(LocalDateTime date);
    
    // Custom JPQL query
    @Query("SELECT u FROM User u WHERE u.email LIKE %:domain%")
    List<User> findUsersByEmailDomain(@Param("domain") String domain);
    
    // Native SQL query
    @Query(value = "SELECT * FROM users WHERE created_at > :date", nativeQuery = true)
    List<User> findUsersCreatedAfter(@Param("date") LocalDateTime date);
    
    // Method name query with multiple conditions
    List<User> findByFirstNameAndLastName(String firstName, String lastName);
    
    // Method name query with OR condition
    List<User> findByFirstNameOrLastName(String firstName, String lastName);
}
```

### Advanced Repository Features

```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;
import java.util.List;
import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Pagination and sorting
    Page<User> findByFirstNameContaining(String firstName, Pageable pageable);
    
    // Sorting with custom sort
    List<User> findByEmailContaining(String email, Sort sort);
    
    // Count queries
    long countByFirstNameStartingWith(String firstName);
    
    // Custom update query
    @Modifying
    @Query("UPDATE User u SET u.updatedAt = CURRENT_TIMESTAMP WHERE u.id = :id")
    void updateUserTimestamp(@Param("id") Long id);
    
    // Custom delete query
    @Modifying
    @Query("DELETE FROM User u WHERE u.createdAt < :date")
    void deleteOldUsers(@Param("date") LocalDateTime date);
    
    // Complex JPQL with joins
    @Query("SELECT u FROM User u JOIN u.orders o WHERE o.total > :amount")
    List<User> findUsersWithOrdersAboveAmount(@Param("amount") Double amount);
    
    // Projection queries
    @Query("SELECT new com.example.dto.UserSummary(u.username, u.email) " +
           "FROM User u WHERE u.createdAt > :date")
    List<UserSummary> findUserSummaries(@Param("date") LocalDateTime date);
}
```

## Entity Relationships

### One-to-Many Relationship

```java
import javax.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

@Entity
@Table(name = "orders")
public class Order {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "order_date")
    private LocalDateTime orderDate;
    
    @Column(name = "total_amount")
    private BigDecimal totalAmount;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;
    
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<OrderItem> orderItems;
    
    // Constructors
    public Order() {}
    
    public Order(User user, BigDecimal totalAmount) {
        this.user = user;
        this.totalAmount = totalAmount;
        this.orderDate = LocalDateTime.now();
    }
    
    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    
    public LocalDateTime getOrderDate() { return orderDate; }
    public void setOrderDate(LocalDateTime orderDate) { this.orderDate = orderDate; }
    
    public BigDecimal getTotalAmount() { return totalAmount; }
    public void setTotalAmount(BigDecimal totalAmount) { this.totalAmount = totalAmount; }
    
    public User getUser() { return user; }
    public void setUser(User user) { this.user = user; }
    
    public List<OrderItem> getOrderItems() { return orderItems; }
    public void setOrderItems(List<OrderItem> orderItems) { this.orderItems = orderItems; }
}
```

### Many-to-Many Relationship

```java
import javax.persistence.*;
import java.util.List;

@Entity
@Table(name = "products")
public class Product {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    private String description;
    private BigDecimal price;
    
    @ManyToMany(mappedBy = "products")
    private List<Category> categories;
    
    @ManyToMany(cascade = {CascadeType.PERSIST, CascadeType.MERGE})
    @JoinTable(
        name = "product_tags",
        joinColumns = @JoinColumn(name = "product_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private List<Tag> tags;
    
    // Constructors
    public Product() {}
    
    public Product(String name, String description, BigDecimal price) {
        this.name = name;
        this.description = description;
        this.price = price;
    }
    
    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }
    
    public BigDecimal getPrice() { return price; }
    public void setPrice(BigDecimal price) { this.price = price; }
    
    public List<Category> getCategories() { return categories; }
    public void setCategories(List<Category> categories) { this.categories = categories; }
    
    public List<Tag> getTags() { return tags; }
    public void setTags(List<Tag> tags) { this.tags = tags; }
}
```

## Service Layer Implementation

### Repository Usage in Services

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;
import java.util.Optional;

@Service
@Transactional
public class UserService {
    
    private final UserRepository userRepository;
    private final OrderRepository orderRepository;
    
    @Autowired
    public UserService(UserRepository userRepository, OrderRepository orderRepository) {
        this.userRepository = userRepository;
        this.orderRepository = orderRepository;
    }
    
    // Basic CRUD operations
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    public Optional<User> getUserById(Long id) {
        return userRepository.findById(id);
    }
    
    public User saveUser(User user) {
        return userRepository.save(user);
    }
    
    public void deleteUser(Long id) {
        userRepository.deleteById(id);
    }
    
    // Custom business logic
    public List<User> getUsersByFirstName(String firstName) {
        return userRepository.findByFirstName(firstName);
    }
    
    public Page<User> getUsersWithPagination(Pageable pageable) {
        return userRepository.findAll(pageable);
    }
    
    public long countUsers() {
        return userRepository.count();
    }
    
    // Complex queries
    public List<User> getUsersWithEmailDomain(String domain) {
        return userRepository.findUsersByEmailDomain(domain);
    }
    
    public Optional<User> getUserByUsername(String username) {
        return userRepository.findByUsername(username);
    }
    
    public void updateUserTimestamp(Long userId) {
        userRepository.updateUserTimestamp(userId);
    }
}
```

## Transaction Management

### Transactional Services

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.support.TransactionTemplate;
import java.util.List;

@Service
@Transactional(readOnly = true)
public class OrderService {
    
    private final OrderRepository orderRepository;
    private final UserRepository userRepository;
    private final TransactionTemplate transactionTemplate;
    
    public OrderService(OrderRepository orderRepository, 
                       UserRepository userRepository,
                       TransactionTemplate transactionTemplate) {
        this.orderRepository = orderRepository;
        this.userRepository = userRepository;
        this.transactionTemplate = transactionTemplate;
    }
    
    @Transactional
    public Order createOrder(Long userId, List<OrderItem> items) {
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new UserNotFoundException("User not found"));
        
        Order order = new Order(user, calculateTotal(items));
        order.setOrderItems(items);
        
        return orderRepository.save(order);
    }
    
    @Transactional
    public void processBulkOrders(List<Long> orderIds) {
        // Custom transaction logic
        orderRepository.updateStatusForOrders(orderIds, "PROCESSED");
        // Additional processing...
    }
    
    // Read-only transaction
    @Transactional(readOnly = true)
    public List<Order> getRecentOrders(Long userId, int limit) {
        return orderRepository.findRecentByUserId(userId, limit);
    }
    
    // Propagation behavior
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void updateOrderStatus(Long orderId, String status) {
        orderRepository.updateStatus(orderId, status);
    }
    
    private BigDecimal calculateTotal(List<OrderItem> items) {
        return items.stream()
                .map(item -> item.getPrice().multiply(BigDecimal.valueOf(item.getQuantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

## Query Optimization and Performance

### Efficient Query Patterns

```java
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;
import java.util.List;

@Repository
public interface OptimizedUserRepository extends JpaRepository<User, Long> {
    
    // Fetch joins for lazy loading optimization
    @Query("SELECT u FROM User u LEFT JOIN FETCH u.orders WHERE u.id = :id")
    Optional<User> findUserWithOrders(@Param("id") Long id);
    
    // Projection for specific fields only
    @Query("SELECT new com.example.dto.UserEmailProjection(u.id, u.email) " +
           "FROM User u WHERE u.createdAt > :date")
    List<UserEmailProjection> findEmailsByCreationDate(@Param("date") LocalDateTime date);
    
    // Native query with pagination
    @Query(value = "SELECT * FROM users WHERE email LIKE %:domain% ORDER BY created_at DESC",
           countQuery = "SELECT COUNT(*) FROM users WHERE email LIKE %:domain%",
           nativeQuery = true)
    Page<User> findUsersByDomain(@Param("domain") String domain, Pageable pageable);
    
    // Query with hints for performance
    @Query("SELECT u FROM User u WHERE u.username LIKE :username")
    @QueryHints(@QueryHint(name = "org.hibernate.fetchSize", value = "50"))
    List<User> findUsersWithHint(@Param("username") String username);
}
```

This concludes Chapter 23 on Spring Boot Data JPA. The chapter covers essential JPA concepts including entity mapping, repository interfaces with various query methods, relationship mapping, service layer implementation, transaction management, and query optimization techniques.
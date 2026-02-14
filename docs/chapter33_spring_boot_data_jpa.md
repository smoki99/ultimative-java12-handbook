# Chapter 33: Spring Boot Data JPA

## Introduction to Spring Data JPA

Spring Data JPA is part of the larger Spring Data project that provides a convenient way to access data in Java applications. It simplifies data access layer development by reducing boilerplate code and providing powerful query capabilities.

### Key Features of Spring Data JPA

- **Reduced Boilerplate**: Eliminates the need for implementing basic CRUD operations
- **Method Query Creation**: Automatically generates queries from method names
- **Repository Pattern**: Provides a clean separation between data access logic and business logic
- **Transaction Management**: Built-in support for transaction handling
- **Integration with Spring**: Seamless integration with other Spring components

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
<!-- pom.xml -->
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

### Application Properties Configuration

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

## Entity Classes and Annotations

### Basic Entity Mapping

```java
import javax.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "users")
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "first_name", nullable = false, length = 50)
    private String firstName;
    
    @Column(name = "last_name", nullable = false, length = 50)
    private String lastName;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    @Enumerated(EnumType.STRING)
    @Column(name = "status")
    private UserStatus status;
    
    // Constructors
    public User() {}
    
    public User(String firstName, String lastName, String email) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.email = email;
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
        this.status = UserStatus.ACTIVE;
    }
    
    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    
    public String getFirstName() { return firstName; }
    public void setFirstName(String firstName) { this.firstName = firstName; }
    
    public String getLastName() { return lastName; }
    public void setLastName(String lastName) { this.lastName = lastName; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public LocalDateTime getCreatedAt() { return createdAt; }
    public void setCreatedAt(LocalDateTime createdAt) { this.createdAt = createdAt; }
    
    public LocalDateTime getUpdatedAt() { return updatedAt; }
    public void setUpdatedAt(LocalDateTime updatedAt) { this.updatedAt = updatedAt; }
    
    public UserStatus getStatus() { return status; }
    public void setStatus(UserStatus status) { this.status = status; }
}

public enum UserStatus {
    ACTIVE, INACTIVE, SUSPENDED
}
```

### Advanced Entity Relationships

```java
import javax.persistence.*;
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
    
    // Many-to-One relationship with User
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;
    
    // One-to-Many relationship with OrderItem
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<OrderItem> orderItems;
    
    @Enumerated(EnumType.STRING)
    private OrderStatus status;
    
    // Constructors
    public Order() {}
    
    public Order(User user, BigDecimal totalAmount) {
        this.user = user;
        this.totalAmount = totalAmount;
        this.orderDate = LocalDateTime.now();
        this.status = OrderStatus.PENDING;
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
    
    public OrderStatus getStatus() { return status; }
    public void setStatus(OrderStatus status) { this.status = status; }
}

public enum OrderStatus {
    PENDING, CONFIRMED, SHIPPED, DELIVERED, CANCELLED
}
```

## Repository Interfaces

### Basic Repository Implementation

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Method name query - automatically generated
    List<User> findByFirstName(String firstName);
    
    List<User> findByEmailContaining(String email);
    
    User findByEmail(String email);
    
    // Custom query using @Query annotation
    @Query("SELECT u FROM User u WHERE u.email = :email AND u.status = :status")
    User findActiveUserByEmail(@Param("email") String email, @Param("status") UserStatus status);
    
    // Native SQL query
    @Query(value = "SELECT * FROM users WHERE email LIKE %:keyword%", nativeQuery = true)
    List<User> findUsersByEmailKeyword(@Param("keyword") String keyword);
    
    // Count queries
    long countByStatus(UserStatus status);
    
    boolean existsByEmail(String email);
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

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    
    // Pagination and sorting
    Page<Order> findByUser(User user, Pageable pageable);
    
    List<Order> findByStatus(OrderStatus status, Sort sort);
    
    // Complex queries with multiple conditions
    @Query("SELECT o FROM Order o WHERE o.user = :user AND o.status IN :statuses")
    List<Order> findOrdersByUserAndStatuses(@Param("user") User user, 
                                          @Param("statuses") List<OrderStatus> statuses);
    
    // Update operations
    @Modifying
    @Query("UPDATE Order o SET o.status = :status WHERE o.id = :id")
    void updateOrderStatus(@Param("id") Long id, @Param("status") OrderStatus status);
    
    // Delete operations
    @Modifying
    @Query("DELETE FROM Order o WHERE o.status = :status AND o.orderDate < :date")
    void deleteOldOrders(@Param("status") OrderStatus status, @Param("date") LocalDateTime date);
    
    // Derived queries with complex conditions
    List<Order> findByOrderDateBetween(LocalDateTime start, LocalDateTime end);
    
    List<Order> findByTotalAmountGreaterThan(BigDecimal amount);
    
    List<Order> findByUserEmailContaining(String email);
}
```

## Service Layer Implementation

### Business Logic with JPA Repositories

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;

@Service
@Transactional
public class UserService {
    
    @Autowired
    private UserRepository userRepository;
    
    public User createUser(String firstName, String lastName, String email) {
        // Check if user already exists
        if (userRepository.existsByEmail(email)) {
            throw new RuntimeException("User with email " + email + " already exists");
        }
        
        User user = new User(firstName, lastName, email);
        return userRepository.save(user);
    }
    
    public Optional<User> getUserById(Long id) {
        return userRepository.findById(id);
    }
    
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    public Page<User> getUsers(Pageable pageable) {
        return userRepository.findAll(pageable);
    }
    
    public User updateUser(Long id, String firstName, String lastName, String email) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("User not found with id: " + id));
        
        // Check if email is already taken by another user
        if (userRepository.existsByEmail(email) && 
            !user.getEmail().equals(email)) {
            throw new RuntimeException("Email " + email + " is already taken");
        }
        
        user.setFirstName(firstName);
        user.setLastName(lastName);
        user.setEmail(email);
        user.setUpdatedAt(LocalDateTime.now());
        
        return userRepository.save(user);
    }
    
    public void deleteUser(Long id) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("User not found with id: " + id));
        userRepository.delete(user);
    }
    
    public List<User> findActiveUsers() {
        return userRepository.findByStatus(UserStatus.ACTIVE);
    }
    
    public long getActiveUserCount() {
        return userRepository.countByStatus(UserStatus.ACTIVE);
    }
}
```

### Order Service with Complex Operations

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

@Service
@Transactional
public class OrderService {
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private UserRepository userRepository;
    
    public Order createOrder(Long userId, List<OrderItem> items) {
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new RuntimeException("User not found with id: " + userId));
        
        BigDecimal totalAmount = calculateTotal(items);
        Order order = new Order(user, totalAmount);
        
        // Set the order reference in order items
        for (OrderItem item : items) {
            item.setOrder(order);
        }
        
        order.setOrderItems(items);
        return orderRepository.save(order);
    }
    
    public Page<Order> getUserOrders(Long userId, Pageable pageable) {
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new RuntimeException("User not found with id: " + userId));
        
        return orderRepository.findByUser(user, pageable);
    }
    
    public List<Order> getRecentOrders(int days) {
        LocalDateTime cutoffDate = LocalDateTime.now().minusDays(days);
        return orderRepository.findByOrderDateAfter(cutoffDate);
    }
    
    public void updateOrderStatus(Long orderId, OrderStatus status) {
        orderRepository.updateOrderStatus(orderId, status);
    }
    
    public List<Order> getOrdersByStatus(OrderStatus status) {
        return orderRepository.findByStatus(status);
    }
    
    private BigDecimal calculateTotal(List<OrderItem> items) {
        return items.stream()
                .map(item -> item.getPrice().multiply(BigDecimal.valueOf(item.getQuantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

## Transaction Management

### Transactional Service Methods

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class TransactionalService {
    
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private OrderRepository orderRepository;
    
    // Default transactional behavior (REQUIRED)
    @Transactional
    public void createUserData(User user, List<Order> orders) {
        User savedUser = userRepository.save(user);
        
        for (Order order : orders) {
            order.setUser(savedUser);
            orderRepository.save(order);
        }
    }
    
    // Read-only transaction
    @Transactional(readOnly = true)
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    // Transaction with specific isolation level
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public User updateUserEmail(Long userId, String newEmail) {
        User user = userRepository.findById(userId).orElseThrow();
        user.setEmail(newEmail);
        return userRepository.save(user);
    }
    
    // Propagation behavior examples
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void createAuditRecord(String message) {
        // This will always create a new transaction
        AuditLog log = new AuditLog(message, LocalDateTime.now());
        auditRepository.save(log);
    }
}
```

## Query Optimization and Performance

### Efficient Query Patterns

```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface OptimizedUserRepository extends JpaRepository<User, Long> {
    
    // Using @Query with specific columns (projection)
    @Query("SELECT new com.example.dto.UserSummary(u.id, u.firstName, u.lastName, u.email) " +
           "FROM User u WHERE u.status = :status")
    List<UserSummary> findUserSummariesByStatus(@Param("status") UserStatus status);
    
    // Fetch joins for eager loading
    @Query("SELECT o FROM Order o JOIN FETCH o.user WHERE o.id = :id")
    Optional<Order> findOrderWithUser(@Param("id") Long id);
    
    // Using native queries with pagination
    @Query(value = "SELECT * FROM users WHERE status = :status ORDER BY created_at DESC", 
           countQuery = "SELECT COUNT(*) FROM users WHERE status = :status",
           nativeQuery = true)
    Page<User> findUsersByStatusWithPagination(@Param("status") UserStatus status, Pageable pageable);
    
    // Batch operations
    @Modifying
    @Query("UPDATE User u SET u.status = :status WHERE u.createdAt < :date")
    int updateOldUsersStatus(@Param("status") UserStatus status, @Param("date") LocalDateTime date);
}
```

### DTO Projections

```java
import java.time.LocalDateTime;

public class UserSummary {
    private Long id;
    private String firstName;
    private String lastName;
    private String email;
    private LocalDateTime createdAt;
    
    public UserSummary(Long id, String firstName, String lastName, String email) {
        this.id = id;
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
}
```

## Advanced JPA Features

### Auditing and Entity Listeners

```java
import org.springframework.data.annotation.CreatedBy;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedBy;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import javax.persistence.*;
import java.time.LocalDateTime;

@EntityListeners(AuditingEntityListener.class)
@MappedSuperclass
public abstract class Auditable {
    
    @CreatedDate
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    @CreatedBy
    @Column(name = "created_by", updatable = false)
    private String createdBy;
    
    @LastModifiedBy
    @Column(name = "updated_by")
    private String updatedBy;
    
    // Getters and setters
    public LocalDateTime getCreatedAt() { return createdAt; }
    public void setCreatedAt(LocalDateTime createdAt) { this.createdAt = createdAt; }
    
    public LocalDateTime getUpdatedAt() { return updatedAt; }
    public void setUpdatedAt(LocalDateTime updatedAt) { this.updatedAt = updatedAt; }
    
    public String getCreatedBy() { return createdBy; }
    public void setCreatedBy(String createdBy) { this.createdBy = createdBy; }
    
    public String getUpdatedBy() { return updatedBy; }
    public void setUpdatedBy(String updatedBy) { this.updatedBy = updatedBy; }
}

@Entity
@Table(name = "products")
public class Product extends Auditable {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(length = 1000)
    private String description;
    
    // Other fields...
}
```

### Custom Repository Implementations

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.repository.NoRepositoryBean;

// Marker interface for custom repositories
@NoRepositoryBean
public interface CustomRepository<T, ID> extends JpaRepository<T, ID> {
    List<T> findByCustomCriteria(String criteria);
}

// Implementation class
public class CustomRepositoryImpl<T, ID> implements CustomRepository<T, ID> {
    
    // Custom implementation
    @Override
    public List<T> findByCustomCriteria(String criteria) {
        // Custom logic here
        return null;
    }
}
```

## Advanced Query Examples: Joins, Outer Joins, and Subqueries

### Join Operations

Join operations in Spring Data JPA allow you to retrieve related data from multiple tables based on relationships defined in your entities.

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    
    // Inner Join - Basic example
    @Query("SELECT o FROM Order o JOIN o.user u WHERE u.email = :email")
    List<Order> findOrdersByUserEmail(@Param("email") String email);
    
    // Join with additional conditions
    @Query("SELECT o FROM Order o JOIN o.user u WHERE u.email = :email AND o.status = :status")
    List<Order> findOrdersByUserEmailAndStatus(@Param("email") String email, 
                                              @Param("status") OrderStatus status);
    
    // Join with multiple relationships
    @Query("SELECT oi FROM OrderItem oi JOIN oi.order o JOIN o.user u WHERE u.email = :email")
    List<OrderItem> findOrderItemsByUserEmail(@Param("email") String email);
    
    // Fetch join to avoid N+1 problem
    @Query("SELECT o FROM Order o JOIN FETCH o.user WHERE o.id = :id")
    Optional<Order> findOrderWithUser(@Param("id") Long id);
    
    // Join with aggregation
    @Query("SELECT u.email, COUNT(o) FROM User u JOIN u.orders o GROUP BY u.email")
    List<Object[]> getUserOrderCounts();
}
```

### Outer Join Operations

Outer joins are useful when you want to include records even if they don't have matching records in the joined table.

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Left Outer Join - includes all users, even those without orders
    @Query("SELECT u, o FROM User u LEFT JOIN u.orders o WHERE o IS NULL")
    List<Object[]> findUsersWithoutOrders();
    
    // Right Outer Join - includes all orders, even those without users (requires proper mapping)
    @Query("SELECT o, u FROM Order o RIGHT JOIN o.user u WHERE u IS NULL")
    List<Object[]> findOrdersWithoutUsers();
    
    // Left join with conditions
    @Query("SELECT u, o FROM User u LEFT JOIN u.orders o ON o.status = :status WHERE o IS NOT NULL")
    List<Object[]> findUsersWithSpecificStatusOrders(@Param("status") OrderStatus status);
    
    // Using native SQL for complex outer joins (when JPQL doesn't suffice)
    @Query(value = "SELECT u.id, u.first_name, u.last_name, COUNT(o.id) as order_count " +
                   "FROM users u LEFT JOIN orders o ON u.id = o.user_id " +
                   "GROUP BY u.id, u.first_name, u.last_name", 
           nativeQuery = true)
    List<Object[]> findUsersWithOrderCounts();
}
```

### Subquery Examples

Subqueries allow you to use the result of one query as part of another query.

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    
    // Subquery in WHERE clause - Find orders with amount greater than average
    @Query("SELECT o FROM Order o WHERE o.totalAmount > (SELECT AVG(o2.totalAmount) FROM Order o2)")
    List<Order> findOrdersAboveAverage();
    
    // Subquery with IN clause
    @Query("SELECT o FROM Order o WHERE o.user.id IN " +
           "(SELECT u.id FROM User u WHERE u.status = :status)")
    List<Order> findOrdersByUserStatus(@Param("status") UserStatus status);
    
    // Correlated subquery - Find orders where user has more than X orders
    @Query("SELECT o FROM Order o WHERE (SELECT COUNT(o2) FROM Order o2 WHERE o2.user = o.user) > :count")
    List<Order> findOrdersByUserOrderCount(@Param("count") int count);
    
    // Subquery with aggregation in SELECT
    @Query("SELECT u.email, " +
           "(SELECT COUNT(o.id) FROM Order o WHERE o.user = u) as order_count " +
           "FROM User u")
    List<Object[]> findUsersWithOrderCounts();
    
    // Complex subquery - Find users who have placed orders in the last 30 days
    @Query("SELECT u FROM User u WHERE EXISTS " +
           "(SELECT 1 FROM Order o WHERE o.user = u AND o.orderDate >= :date)")
    List<User> findUsersWithRecentOrders(@Param("date") LocalDateTime date);
    
    // Subquery with multiple conditions
    @Query("SELECT o FROM Order o WHERE o.totalAmount IN " +
           "(SELECT MAX(o2.totalAmount) FROM Order o2 GROUP BY o2.user)")
    List<Order> findMaxOrderAmountPerUser();
}
```

### Advanced Native SQL Queries

For complex operations that are difficult to express in JPQL, you can use native SQL queries.

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface AdvancedQueryRepository extends JpaRepository<User, Long> {
    
    // Complex native query with joins and subqueries
    @Query(value = "SELECT u.*, " +
                   "(SELECT COUNT(o.id) FROM orders o WHERE o.user_id = u.id) as order_count " +
                   "FROM users u " +
                   "WHERE u.id IN (SELECT user_id FROM orders WHERE total_amount > :amount) " +
                   "ORDER BY order_count DESC", 
           nativeQuery = true)
    List<Object[]> findUsersWithHighValueOrders(@Param("amount") BigDecimal amount);
    
    // Complex outer join with multiple conditions using native SQL
    @Query(value = "SELECT u.id, u.first_name, u.last_name, " +
                   "COALESCE(SUM(o.total_amount), 0) as total_spent " +
                   "FROM users u " +
                   "LEFT JOIN orders o ON u.id = o.user_id " +
                   "WHERE u.created_at >= :date " +
                   "GROUP BY u.id, u.first_name, u.last_name " +
                   "ORDER BY total_spent DESC", 
           nativeQuery = true)
    List<Object[]> findUsersWithSpendingSummary(@Param("date") LocalDateTime date);
}
```

### Performance Considerations for Complex Queries

When working with joins and subqueries, it's important to consider performance implications:

```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface PerformanceOptimizedRepository extends JpaRepository<Order, Long> {
    
    // Use fetch joins to avoid N+1 problem
    @Query("SELECT o FROM Order o JOIN FETCH o.user u JOIN FETCH o.orderItems oi " +
           "WHERE o.status = :status AND o.orderDate >= :date")
    List<Order> findOrdersWithDetails(@Param("status") OrderStatus status, 
                                     @Param("date") LocalDateTime date);
    
    // Pagination with complex queries
    @Query("SELECT o FROM Order o JOIN o.user u WHERE u.email = :email AND o.status = :status")
    Page<Order> findUserOrdersWithPagination(@Param("email") String email,
                                           @Param("status") OrderStatus status,
                                           Pageable pageable);
    
    // Using @NamedQueries for frequently used complex queries
    // (These would be defined in entity classes)
}
```

This concludes Chapter 33 on Spring Boot Data JPA. The chapter covers comprehensive JPA topics including entity mapping, repository patterns, service layer implementation, transaction management, query optimization and advanced query examples with joins, outer joins, and subqueries.

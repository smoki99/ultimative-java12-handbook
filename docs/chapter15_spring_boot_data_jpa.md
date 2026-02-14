# Chapter 15: Spring Boot Data JPA

## Introduction to Spring Data JPA

Spring Data JPA is part of the larger Spring Data project and provides a powerful way to work with relational databases in Spring applications. It simplifies data access layer development by reducing boilerplate code.

### What is Spring Data JPA?

Spring Data JPA is a powerful data access technology that provides a repository abstraction for working with relational databases. It allows you to create repository interfaces that automatically implement common data access operations without writing boilerplate code.

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    // No implementation needed - Spring will create it automatically
}
```

## Setting Up JPA in Spring Boot

### Dependencies

```xml
<dependencies>
    <!-- Spring Boot Starter Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    
    <!-- H2 Database (for testing) -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
    
    <!-- MySQL Driver (optional) -->
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### Configuration

```properties
# application.properties
spring.datasource.url=jdbc:h2:~/testdb
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver

spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

## Entity Mapping

### Basic Entity

```java
import javax.persistence.*;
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
    
    @Column(name = "email", unique = true, nullable = false)
    private String email;
    
    @Column(name = "created_at")
    private LocalDateTime createdAt;
    
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
    
    // Constructors
    public User() {}
    
    public User(String firstName, String lastName, String email) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.email = email;
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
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
}
```

### Advanced Entity Mapping

```java
import javax.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;

@Entity
@Table(name = "products")
@NamedQueries({
    @NamedQuery(
        name = "Product.findByPriceRange",
        query = "SELECT p FROM Product p WHERE p.price BETWEEN :minPrice AND :maxPrice"
    )
})
public class Product {
    
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "product_seq")
    @SequenceGenerator(name = "product_seq", sequenceName = "product_sequence", allocationSize = 1)
    private Long id;
    
    @Column(name = "product_name", nullable = false)
    private String productName;
    
    @Column(name = "price", precision = 10, scale = 2)
    private BigDecimal price;
    
    @Column(name = "description", columnDefinition = "TEXT")
    private String description;
    
    @Enumerated(EnumType.STRING)
    @Column(name = "category")
    private ProductCategory category;
    
    @Temporal(TemporalType.DATE)
    @Column(name = "release_date")
    private LocalDate releaseDate;
    
    @Lob
    @Column(name = "image_data")
    private byte[] imageData;
    
    @OneToMany(mappedBy = "product", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Review> reviews;
    
    @ManyToMany
    @JoinTable(
        name = "product_tags",
        joinColumns = @JoinColumn(name = "product_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private List<Tag> tags;
    
    // Constructors, Getters and Setters...
}

public enum ProductCategory {
    ELECTRONICS, CLOTHING, BOOKS, HOME
}
```

## Repository Interfaces

### Basic Repository

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    // Method name query - Spring will automatically generate the query
    List<User> findByFirstName(String firstName);
    
    List<User> findByEmailContaining(String email);
    
    User findByEmail(String email);
    
    // Custom query with @Query annotation
    @Query("SELECT u FROM User u WHERE u.email = :email AND u.firstName = :firstName")
    User findUserByEmailAndFirstName(@Param("email") String email, 
                                   @Param("firstName") String firstName);
    
    // Native SQL query
    @Query(value = "SELECT * FROM users WHERE email LIKE %:domain%", nativeQuery = true)
    List<User> findByEmailDomain(@Param("domain") String domain);
}
```

### Advanced Repository Methods

```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    
    // Pagination and sorting
    Page<Product> findByCategory(ProductCategory category, Pageable pageable);
    
    List<Product> findByPriceBetween(BigDecimal minPrice, BigDecimal maxPrice);
    
    // Custom queries with sorting
    @Query("SELECT p FROM Product p WHERE p.price > :minPrice ORDER BY p.price DESC")
    List<Product> findExpensiveProducts(@Param("minPrice") BigDecimal minPrice);
    
    // Complex queries with joins
    @Query("SELECT p FROM Product p JOIN p.reviews r WHERE r.rating >= :rating")
    List<Product> findProductsWithMinimumRating(@Param("rating") Integer rating);
    
    // Modifying queries (UPDATE, DELETE)
    @Modifying
    @Query("UPDATE Product p SET p.price = p.price * :factor WHERE p.category = :category")
    int updatePricesByCategory(@Param("category") ProductCategory category, 
                              @Param("factor") Double factor);
    
    @Modifying
    @Query("DELETE FROM Product p WHERE p.releaseDate < :date")
    int deleteOldProducts(@Param("date") LocalDate date);
}
```

## Service Layer Implementation

### Basic Service

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.util.List;
import java.util.Optional;

@Service
public class UserService {
    
    @Autowired
    private UserRepository userRepository;
    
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
    
    public List<User> getUsersByFirstName(String firstName) {
        return userRepository.findByFirstName(firstName);
    }
    
    public User getUserByEmail(String email) {
        return userRepository.findByEmail(email);
    }
}
```

### Advanced Service with Transactions

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;

@Service
@Transactional
public class ProductService {
    
    @Autowired
    private ProductRepository productRepository;
    
    @Autowired
    private ReviewRepository reviewRepository;
    
    public Product createProduct(Product product) {
        return productRepository.save(product);
    }
    
    @Transactional(readOnly = true)
    public List<Product> getProductsByCategory(ProductCategory category) {
        return productRepository.findByCategory(category, Pageable.unpaged()).getContent();
    }
    
    @Transactional
    public void updateProductPrice(Long productId, BigDecimal newPrice) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new RuntimeException("Product not found"));
        
        product.setPrice(newPrice);
        productRepository.save(product);
    }
    
    @Transactional
    public void deleteProductWithReviews(Long productId) {
        // Delete associated reviews first
        reviewRepository.deleteByProductId(productId);
        // Then delete the product
        productRepository.deleteById(productId);
    }
    
    public List<Product> findExpensiveProducts(BigDecimal minPrice) {
        return productRepository.findExpensiveProducts(minPrice);
    }
}
```

## Controller Implementation

### REST Controller with JPA

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.List;
import java.util.Optional;

@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    public List<User> getAllUsers() {
        return userService.getAllUsers();
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        Optional<User> user = userService.getUserById(id);
        return user.map(ResponseEntity::ok)
                  .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping
    public User createUser(@RequestBody User user) {
        return userService.saveUser(user);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<User> updateUser(@PathVariable Long id, @RequestBody User userDetails) {
        Optional<User> user = userService.getUserById(id);
        if (user.isPresent()) {
            User updatedUser = user.get();
            updatedUser.setFirstName(userDetails.getFirstName());
            updatedUser.setLastName(userDetails.getLastName());
            updatedUser.setEmail(userDetails.getEmail());
            return ResponseEntity.ok(userService.saveUser(updatedUser));
        } else {
            return ResponseEntity.notFound().build();
        }
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ResponseEntity.noContent().build();
    }
    
    @GetMapping("/search")
    public List<User> searchUsers(@RequestParam String firstName) {
        return userService.getUsersByFirstName(firstName);
    }
}
```

## Query Methods and Naming Conventions

### Method Name Query Patterns

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

public interface UserRepository extends JpaRepository<User, Long> {
    
    // findBy + PropertyName
    List<User> findByFirstName(String firstName);
    
    // findBy + PropertyName + (IgnoreCase)
    List<User> findByFirstNameIgnoreCase(String firstName);
    
    // findBy + PropertyName + (Containing)
    List<User> findByEmailContaining(String email);
    
    // findBy + PropertyName + (StartingWith)
    List<User> findByFirstNameStartingWith(String prefix);
    
    // findBy + PropertyName + (EndingWith)
    List<User> findByLastNameEndingWith(String suffix);
    
    // findBy + PropertyName + (Between)
    List<User> findByAgeBetween(Integer minAge, Integer maxAge);
    
    // findBy + PropertyName + (LessThan/GreaterThan)
    List<User> findByAgeLessThan(Integer age);
    List<User> findByAgeGreaterThan(Integer age);
    
    // findBy + PropertyName + (IsNull/IsNotNull)
    List<User> findByEmailIsNull();
    List<User> findByEmailIsNotNull();
    
    // findBy + Multiple Properties
    List<User> findByFirstNameAndLastName(String firstName, String lastName);
    List<User> findByFirstNameOrLastName(String firstName, String lastName);
    
    // Sorting with OrderBy
    List<User> findByFirstNameOrderByAgeAsc(String firstName);
    List<User> findByFirstNameOrderByAgeDesc(String firstName);
    
    // Pagination
    Page<User> findByAgeGreaterThan(Integer age, Pageable pageable);
}
```

## Advanced JPA Features

### Entity Relationships

```java
@Entity
@Table(name = "orders")
public class Order {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;
    
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    private List<OrderItem> orderItems;
    
    @Enumerated(EnumType.STRING)
    private OrderStatus status;
    
    @Column(name = "order_date")
    private LocalDateTime orderDate;
    
    // Constructors, Getters and Setters...
}

@Entity
@Table(name = "order_items")
public class OrderItem {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;
    
    @Column(name = "quantity")
    private Integer quantity;
    
    @Column(name = "unit_price")
    private BigDecimal unitPrice;
    
    // Constructors, Getters and Setters...
}

public enum OrderStatus {
    PENDING, CONFIRMED, SHIPPED, DELIVERED, CANCELLED
}
```

### Custom Repository Implementation

```java
// Custom repository interface
public interface UserRepositoryCustom {
    List<User> findUsersByCustomCriteria(String criteria);
    long countActiveUsers();
}

// Custom repository implementation
@Repository
public class UserRepositoryImpl implements UserRepositoryCustom {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    @Override
    public List<User> findUsersByCustomCriteria(String criteria) {
        String jpql = "SELECT u FROM User u WHERE u.firstName LIKE :criteria OR u.lastName LIKE :criteria";
        return entityManager.createQuery(jpql, User.class)
                           .setParameter("criteria", "%" + criteria + "%")
                           .getResultList();
    }
    
    @Override
    public long countActiveUsers() {
        String jpql = "SELECT COUNT(u) FROM User u WHERE u.createdAt > :date";
        return entityManager.createQuery(jpql, Long.class)
                           .setParameter("date", LocalDateTime.now().minusMonths(1))
                           .getSingleResult();
    }
}

// Extend the main repository
public interface UserRepository extends JpaRepository<User, Long>, UserRepositoryCustom {
    // Main repository methods...
}
```

## Performance Optimization

### Fetch Strategies

```java
@Entity
public class User {
    
    @Id
    private Long id;
    
    @Column(name = "username")
    private String username;
    
    // Eager fetching - loads immediately
    @OneToMany(mappedBy = "user", fetch = FetchType.EAGER)
    private List<Order> orders;
    
    // Lazy fetching - loads on demand (default)
    @OneToOne(mappedBy = "user", fetch = FetchType.LAZY)
    private UserProfile profile;
    
    // Fetching with @JoinColumn
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;
}
```

### Query Optimization

```java
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    
    // Using @Query with hints for better performance
    @Query("SELECT p FROM Product p WHERE p.category = :category")
    @QueryHints(@QueryHint(name = "org.hibernate.fetchSize", value = "50"))
    List<Product> findByCategoryWithFetchSize(@Param("category") ProductCategory category);
    
    // Projection for better performance (only select needed fields)
    @Query("SELECT new com.example.dto.ProductSummary(p.id, p.productName, p.price) " +
           "FROM Product p WHERE p.price > :minPrice")
    List<ProductSummary> findProductSummaries(@Param("minPrice") BigDecimal minPrice);
    
    // Using @Modifying with batch operations
    @Modifying(flushAutomatically = true, clearAutomatically = true)
    @Query("UPDATE Product p SET p.price = p.price * :factor WHERE p.category = :category")
    int updatePrices(@Param("category") ProductCategory category, 
                     @Param("factor") Double factor);
}
```

This completes Chapter 15 on Spring Boot Data JPA. The chapter covers the fundamental concepts of working with JPA in Spring Boot including entity mapping, repository interfaces, service layer implementation, controller integration, query methods, advanced features like relationships and custom repositories, and performance optimization techniques.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter15_spring_boot_data_jpa.md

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
docs/chapter14_spring_boot_basics.md
docs/chapter10_exception_handling.md
docs/chapter12_streams_api.md
docs/chapter15_spring_boot_data_jpa.md

# Current Time
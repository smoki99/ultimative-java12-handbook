# Chapter 48: Database Handling with Spring Boot

## Introduction to Database Handling

Database handling is a critical aspect of any enterprise application. This chapter covers comprehensive database integration with Spring Boot, including JPA, Hibernate, data access patterns, and database best practices.

### Key Topics Covered

- Spring Data JPA Fundamentals
- Database Configuration and Connection Pooling
- Entity Relationships and Mapping
- Query Optimization and Performance
- Transaction Management

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DatabaseApplication {
    public static void main(String[] args) {
        SpringApplication.run(DatabaseApplication.class, args);
    }
}
```

## Spring Data JPA Fundamentals

### Entity Definition and Mapping

```java
// Basic entity definition
@Entity
@Table(name = "users")
@NamedEntityGraph(
    name = "User.withOrders",
    attributeNodes = @NamedAttributeNode(value = "orders", fetchType = FetchType.LAZY)
)
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "username", nullable = false, unique = true)
    private String username;
    
    @Column(name = "email", nullable = false, unique = true)
    private String email;
    
    @Column(name = "created_at")
    @CreationTimestamp
    private Instant createdAt;
    
    @Column(name = "updated_at")
    @UpdateTimestamp
    private Instant updatedAt;
    
    @Column(name = "is_active")
    private Boolean isActive = true;
    
    // Bi-directional relationship
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    @OrderBy("createdAt DESC")
    private List<Order> orders = new ArrayList<>();
    
    // Constructors
    public User() {}
    
    public User(String username, String email) {
        this.username = username;
        this.email = email;
    }
    
    // Getters and setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public Instant getCreatedAt() { return createdAt; }
    public void setCreatedAt(Instant createdAt) { this.createdAt = createdAt; }
    
    public Instant getUpdatedAt() { return updatedAt; }
    public void setUpdatedAt(Instant updatedAt) { this.updatedAt = updatedAt; }
    
    public Boolean getIsActive() { return isActive; }
    public void setIsActive(Boolean isActive) { this.isActive = isActive; }
    
    public List<Order> getOrders() { return orders; }
    public void setOrders(List<Order> orders) { this.orders = orders; }
}

// Embedded entity
@Embeddable
public class Address {
    
    @Column(name = "street")
    private String street;
    
    @Column(name = "city")
    private String city;
    
    @Column(name = "zip_code")
    private String zipCode;
    
    @Column(name = "country")
    private String country;
    
    // Constructors
    public Address() {}
    
    public Address(String street, String city, String zipCode, String country) {
        this.street = street;
        this.city = city;
        this.zipCode = zipCode;
        this.country = country;
    }
    
    // Getters and setters
    public String getStreet() { return street; }
    public void setStreet(String street) { this.street = street; }
    
    public String getCity() { return city; }
    public void setCity(String city) { this.city = city; }
    
    public String getZipCode() { return zipCode; }
    public void setZipCode(String zipCode) { this.zipCode = zipCode; }
    
    public String getCountry() { return country; }
    public void setCountry(String country) { this.country = country; }
}

// Entity with embedded composite key
@Entity
@Table(name = "user_addresses")
@IdClass(UserAddressId.class)
public class UserAddress {
    
    @Id
    @Column(name = "user_id")
    private Long userId;
    
    @Id
    @Column(name = "address_type")
    private String addressType;
    
    @Embedded
    private Address address;
    
    @Column(name = "is_primary")
    private Boolean isPrimary = false;
    
    // Constructors
    public UserAddress() {}
    
    public UserAddress(Long userId, String addressType, Address address) {
        this.userId = userId;
        this.addressType = addressType;
        this.address = address;
    }
    
    // Getters and setters
    public Long getUserId() { return userId; }
    public void setUserId(Long userId) { this.userId = userId; }
    
    public String getAddressType() { return addressType; }
    public void setAddressType(String addressType) { this.addressType = addressType; }
    
    public Address getAddress() { return address; }
    public void setAddress(Address address) { this.address = address; }
    
    public Boolean getIsPrimary() { return isPrimary; }
    public void setIsPrimary(Boolean isPrimary) { this.isPrimary = isPrimary; }
}

// Composite key class
@Embeddable
public class UserAddressId implements Serializable {
    
    private Long userId;
    private String addressType;
    
    // Constructors
    public UserAddressId() {}
    
    public UserAddressId(Long userId, String addressType) {
        this.userId = userId;
        this.addressType = addressType;
    }
    
    // Getters and setters
    public Long getUserId() { return userId; }
    public void setUserId(Long userId) { this.userId = userId; }
    
    public String getAddressType() { return addressType; }
    public void setAddressType(String addressType) { this.addressType = addressType; }
    
    // Equals and hashCode
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof UserAddressId)) return false;
        UserAddressId that = (UserAddressId) o;
        return Objects.equals(userId, that.userId) && 
               Objects.equals(addressType, that.addressType);
    }
    
    @Override
    public int hashCode() {
        return Objects.hash(userId, addressType);
    }
}
```

### Repository Patterns and Query Methods

```java
// Basic repository interface
@Repository
public interface UserRepository extends JpaRepository<User, Long>, 
                                       JpaSpecificationExecutor<User> {
    
    // Derived query methods
    List<User> findByUsernameContainingIgnoreCase(String username);
    
    List<User> findByEmailContainingIgnoreCase(String email);
    
    @Query("SELECT u FROM User u WHERE u.createdAt >= :date")
    List<User> findUsersCreatedAfter(@Param("date") Instant date);
    
    @Query(value = "SELECT * FROM users WHERE is_active = true ORDER BY created_at DESC LIMIT :limit", 
           nativeQuery = true)
    List<User> findActiveUsersWithLimit(@Param("limit") int limit);
    
    // Named queries
    @Query(name = "User.findByEmail")
    Optional<User> findByEmail(@Param("email") String email);
    
    // Custom query with pagination
    @Query("SELECT u FROM User u WHERE u.isActive = true")
    Page<User> findActiveUsers(Pageable pageable);
    
    // Query with projection
    @Query("SELECT new com.example.dto.UserSummary(u.id, u.username, u.email) " +
           "FROM User u WHERE u.isActive = true")
    List<UserSummary> findActiveUserSummaries();
}

// Custom repository implementation
@Repository
public class UserRepositoryImpl implements UserRepositoryCustom {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    @Override
    public List<User> findUsersWithOrders() {
        String jpql = "SELECT DISTINCT u FROM User u LEFT JOIN FETCH u.orders WHERE u.orders IS NOT EMPTY";
        return entityManager.createQuery(jpql, User.class).getResultList();
    }
    
    @Override
    public List<User> findUsersByCriteria(UserSearchCriteria criteria) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<User> query = cb.createQuery(User.class);
        Root<User> root = query.from(User.class);
        
        List<Predicate> predicates = new ArrayList<>();
        
        if (criteria.getUsername() != null && !criteria.getUsername().isEmpty()) {
            predicates.add(cb.like(cb.lower(root.get("username")), 
                                 "%" + criteria.getUsername().toLowerCase() + "%"));
        }
        
        if (criteria.getEmail() != null && !criteria.getEmail().isEmpty()) {
            predicates.add(cb.like(cb.lower(root.get("email")), 
                                 "%" + criteria.getEmail().toLowerCase() + "%"));
        }
        
        if (criteria.isActive() != null) {
            predicates.add(cb.equal(root.get("isActive"), criteria.isActive()));
        }
        
        query.where(predicates.toArray(new Predicate[0]));
        query.orderBy(cb.desc(root.get("createdAt")));
        
        return entityManager.createQuery(query).getResultList();
    }
}

// Custom repository interface
public interface UserRepositoryCustom {
    List<User> findUsersWithOrders();
    List<User> findUsersByCriteria(UserSearchCriteria criteria);
}

// Search criteria class
public class UserSearchCriteria {
    private String username;
    private String email;
    private Boolean isActive;
    
    // Constructors
    public UserSearchCriteria() {}
    
    public UserSearchCriteria(String username, String email, Boolean isActive) {
        this.username = username;
        this.email = email;
        this.isActive = isActive;
    }
    
    // Getters and setters
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    public Boolean getIsActive() { return isActive; }
    public void setIsActive(Boolean isActive) { this.isActive = isActive; }
}
```

## Database Configuration and Connection Pooling

### Database Configuration Properties

```java
// Database configuration with connection pooling
@Configuration
@EnableTransactionManagement
public class DatabaseConfig {
    
    @Bean
    @Primary
    @ConfigurationProperties(prefix = "spring.datasource")
    public DataSource dataSource() {
        return new HikariDataSource();
    }
    
    @Bean
    @Primary
    @ConfigurationProperties(prefix = "spring.jpa")
    public LocalContainerEntityManagerFactoryBean entityManagerFactory() {
        LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
        em.setDataSource(dataSource());
        em.setPackagesToScan("com.example.entity");
        em.setJpaVendorAdapter(new HibernateJpaVendorAdapter());
        
        Properties properties = new Properties();
        properties.setProperty("hibernate.hbm2ddl.auto", "validate");
        properties.setProperty("hibernate.dialect", "org.hibernate.dialect.MySQL8Dialect");
        properties.setProperty("hibernate.show_sql", "false");
        properties.setProperty("hibernate.format_sql", "true");
        properties.setProperty("hibernate.jdbc.batch_size", "20");
        properties.setProperty("hibernate.order_inserts", "true");
        properties.setProperty("hibernate.order_updates", "true");
        
        em.setJpaProperties(properties);
        return em;
    }
    
    @Bean
    @Primary
    public PlatformTransactionManager transactionManager() {
        JpaTransactionManager transactionManager = new JpaTransactionManager();
        transactionManager.setEntityManagerFactory(entityManagerFactory().getObject());
        return transactionManager;
    }
}

// Application properties configuration
/*
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/myapp?useSSL=false&serverTimezone=UTC
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:password}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# Connection Pool Configuration (HikariCP)
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1800000
spring.datasource.hikari.leak-detection-threshold=60000

# JPA Configuration
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.jdbc.batch_size=20
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
spring.jpa.properties.hibernate.query.timeout=30
spring.jpa.properties.hibernate.cache.use_second_level_cache=false

# Hibernate Statistics (for development)
spring.jpa.properties.hibernate.generate_statistics=true
spring.jpa.properties.hibernate.session_factory.statistics_enabled=true
*/
```

### Advanced Connection Pooling Configuration

```java
// Custom connection pool configuration
@Configuration
public class ConnectionPoolConfig {
    
    @Bean
    @Primary
    public DataSource dataSource() {
        HikariConfig config = new HikariConfig();
        
        // Basic configuration
        config.setJdbcUrl("jdbc:mysql://localhost:3306/myapp");
        config.setUsername("root");
        config.setPassword("password");
        config.setDriverClassName("com.mysql.cj.jdbc.Driver");
        
        // Pool configuration
        config.setMaximumPoolSize(25);
        config.setMinimumIdle(5);
        config.setConnectionTimeout(30000);
        config.setIdleTimeout(600000);
        config.setMaxLifetime(1800000);
        config.setLeakDetectionThreshold(60000);
        
        // Connection validation
        config.setConnectionTestQuery("SELECT 1");
        config.setValidationTimeout(5000);
        
        // Pool settings
        config.setPoolName("MyAppHikariPool");
        config.setRegisterMbeans(true);
        
        // Custom properties
        config.addDataSourceProperty("cachePrepStmts", "true");
        config.addDataSourceProperty("prepStmtCacheSize", "250");
        config.addDataSourceProperty("prepStmtCacheSqlLimit", "2048");
        config.addDataSourceProperty("useServerPrepStmts", "true");
        config.addDataSourceProperty("rewriteBatchedStatements", "true");
        config.addDataSourceProperty("cacheCallableStmts", "true");
        
        return new HikariDataSource(config);
    }
    
    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        JdbcTemplate template = new JdbcTemplate(dataSource);
        template.setFetchSize(1000);
        template.setMaxRows(10000);
        return template;
    }
    
    @Bean
    public NamedParameterJdbcTemplate namedParameterJdbcTemplate(DataSource dataSource) {
        return new NamedParameterJdbcTemplate(dataSource);
    }
}

// Monitoring and metrics configuration
@Component
public class DatabaseMetricsCollector {
    
    private final MeterRegistry meterRegistry;
    private final HikariDataSource dataSource;
    
    public DatabaseMetricsCollector(MeterRegistry meterRegistry, 
                                  @Autowired(required = false) HikariDataSource dataSource) {
        this.meterRegistry = meterRegistry;
        this.dataSource = dataSource;
        
        if (dataSource != null) {
            registerMetrics();
        }
    }
    
    private void registerMetrics() {
        // Register HikariCP metrics
        HikariPoolMXBean poolBean = dataSource.getHikariPoolMXBean();
        
        Gauge.builder("hikaricp.connections.active")
            .description("Active connections")
            .register(meterRegistry, poolBean::getActiveConnections);
            
        Gauge.builder("hikaricp.connections.idle")
            .description("Idle connections")
            .register(meterRegistry, poolBean::getIdleConnections);
            
        Gauge.builder("hikaricp.connections.total")
            .description("Total connections")
            .register(meterRegistry, poolBean::getTotalConnections);
    }
}
```

## Entity Relationships and Mapping

### One-to-Many and Many-to-One Relationships

```java
// Parent entity with one-to-many relationship
@Entity
@Table(name = "orders")
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "order_type", discriminatorType = DiscriminatorType.STRING)
public abstract class Order {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "order_date")
    private Instant orderDate;
    
    @Column(name = "total_amount")
    private BigDecimal totalAmount;
    
    @Column(name = "status")
    private String status;
    
    // Many-to-one relationship with User
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    @JsonIgnore
    private User user;
    
    // One-to-many relationship with OrderItem
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, 
               fetch = FetchType.LAZY, orphanRemoval = true)
    @OrderColumn(name = "item_order")
    private List<OrderItem> items = new ArrayList<>();
    
    // Constructors
    public Order() {}
    
    public Order(Instant orderDate, BigDecimal totalAmount, String status) {
        this.orderDate = orderDate;
        this.totalAmount = totalAmount;
        this.status = status;
    }
    
    // Getters and setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    
    public Instant getOrderDate() { return orderDate; }
    public void setOrderDate(Instant orderDate) { this.orderDate = orderDate; }
    
    public BigDecimal getTotalAmount() { return totalAmount; }
    public void setTotalAmount(BigDecimal totalAmount) { this.totalAmount = totalAmount; }
    
    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }
    
    public User getUser() { return user; }
    public void setUser(User user) { this.user = user; }
    
    public List<OrderItem> getItems() { return items; }
    public void setItems(List<OrderItem> items) { this.items = items; }
    
    // Helper methods
    public void addItem(OrderItem item) {
        this.items.add(item);
        item.setOrder(this);
    }
    
    public void removeItem(OrderItem item) {
        this.items.remove(item);
        item.setOrder(null);
    }
}

// Child entity with many-to-one relationship
@Entity
@Table(name = "order_items")
public class OrderItem {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "quantity")
    private Integer quantity;
    
    @Column(name = "unit_price")
    private BigDecimal unitPrice;
    
    @Column(name = "total_price")
    private BigDecimal totalPrice;
    
    // Many-to-one relationship with Order
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", nullable = false)
    @JsonIgnore
    private Order order;
    
    // Many-to-one relationship with Product
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name
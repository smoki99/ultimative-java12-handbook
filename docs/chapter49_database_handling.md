# Chapter 49: Database Handling with Spring Boot (Continued)

## Query Optimization and Performance

### JPQL and Native Queries

```java
// Advanced JPQL queries with performance considerations
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {
    
    // Efficient pagination with projection
    @Query("SELECT new com.example.dto.OrderSummary(o.id, o.orderDate, o.totalAmount, o.status) " +
           "FROM Order o WHERE o.user.id = :userId ORDER BY o.orderDate DESC")
    Page<OrderSummary> findUserOrdersWithSummary(@Param("userId") Long userId, Pageable pageable);
    
    // Batch processing for large datasets
    @Query("SELECT o FROM Order o WHERE o.status = :status AND o.orderDate < :date")
    List<Order> findOrdersForProcessing(@Param("status") String status, 
                                       @Param("date") Instant date, 
                                       Pageable pageable);
    
    // Subquery optimization
    @Query("SELECT o FROM Order o WHERE o.user.id IN " +
           "(SELECT u.id FROM User u WHERE u.isActive = true) " +
           "AND o.totalAmount > :amount")
    List<Order> findActiveUserOrdersAboveAmount(@Param("amount") BigDecimal amount);
    
    // Join fetch for eager loading with performance control
    @Query("SELECT o FROM Order o LEFT JOIN FETCH o.items oi LEFT JOIN FETCH oi.product " +
           "WHERE o.id = :orderId")
    Optional<Order> findOrderWithItemsAndProducts(@Param("orderId") Long orderId);
    
    // Native query with performance hints
    @Query(value = "SELECT o.*, u.username, p.name as product_name " +
                   "FROM orders o " +
                   "JOIN users u ON o.user_id = u.id " +
                   "LEFT JOIN order_items oi ON o.id = oi.order_id " +
                   "LEFT JOIN products p ON oi.product_id = p.id " +
                   "WHERE o.status = :status " +
                   "ORDER BY o.order_date DESC " +
                   "LIMIT :limit", nativeQuery = true)
    List<OrderWithDetails> findOrdersWithDetails(@Param("status") String status, 
                                               @Param("limit") int limit);
}

// DTO for query results
public class OrderSummary {
    private Long id;
    private Instant orderDate;
    private BigDecimal totalAmount;
    private String status;
    
    public OrderSummary(Long id, Instant orderDate, BigDecimal totalAmount, String status) {
        this.id = id;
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
}

// Performance monitoring aspect
@Aspect
@Component
public class QueryPerformanceAspect {
    
    private static final Logger logger = LoggerFactory.getLogger(QueryPerformanceAspect.class);
    
    @Around("@annotation(com.example.annotation.PerformanceMonitor)")
    public Object monitorQueryExecution(ProceedingJoinPoint joinPoint) throws Throwable {
        long startTime = System.currentTimeMillis();
        
        try {
            Object result = joinPoint.proceed();
            long endTime = System.currentTimeMillis();
            long executionTime = endTime - startTime;
            
            if (executionTime > 1000) { // Log queries taking more than 1 second
                logger.warn("Slow query execution: {} ms", executionTime);
            }
            
            return result;
        } finally {
            // Additional cleanup or logging
        }
    }
}

// Custom annotation for performance monitoring
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface PerformanceMonitor {
    String value() default "";
}
```

### Database Indexing and Schema Optimization

```java
// Optimized entity with proper indexing
@Entity
@Table(name = "orders", 
       indexes = {
           @Index(name = "idx_orders_user_date", columnList = "user_id, order_date"),
           @Index(name = "idx_orders_status_date", columnList = "status, order_date"),
           @Index(name = "idx_orders_total_amount", columnList = "total_amount")
       })
@NamedNativeQuery(
    name = "Order.findOrdersByUserAndStatus",
    query = "SELECT * FROM orders WHERE user_id = :userId AND status = :status ORDER BY order_date DESC",
    resultClass = Order.class
)
public class Order {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "order_date", nullable = false)
    private Instant orderDate;
    
    @Column(name = "total_amount", nullable = false, precision = 10, scale = 2)
    private BigDecimal totalAmount;
    
    @Column(name = "status", nullable = false, length = 20)
    private String status;
    
    // Optimized many-to-one relationship with fetch strategy
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false, updatable = false)
    @JsonIgnore
    private User user;
    
    // Optimized one-to-many relationship with cascade and fetch settings
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, 
               fetch = FetchType.LAZY, orphanRemoval = true)
    @OrderColumn(name = "item_order")
    private List<OrderItem> items = new ArrayList<>();
    
    // Additional optimized fields
    @Column(name = "currency_code", length = 3, nullable = false)
    private String currencyCode = "USD";
    
    @Column(name = "tax_amount", precision = 10, scale = 2)
    private BigDecimal taxAmount;
    
    @Column(name = "shipping_cost", precision = 10, scale = 2)
    private BigDecimal shippingCost;
    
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
    
    public String getCurrencyCode() { return currencyCode; }
    public void setCurrencyCode(String currencyCode) { this.currencyCode = currencyCode; }
    
    public BigDecimal getTaxAmount() { return taxAmount; }
    public void setTaxAmount(BigDecimal taxAmount) { this.taxAmount = taxAmount; }
    
    public BigDecimal getShippingCost() { return shippingCost; }
    public void setShippingCost(BigDecimal shippingCost) { this.shippingCost = shippingCost; }
    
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

// Repository with optimized queries for specific use cases
@Repository
public class OrderRepositoryCustomImpl implements OrderRepositoryCustom {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    @Override
    @PerformanceMonitor("findOrdersByUserAndStatus")
    public List<Order> findOrdersByUserAndStatus(Long userId, String status) {
        String jpql = "SELECT o FROM Order o WHERE o.user.id = :userId AND o.status = :status " +
                     "ORDER BY o.orderDate DESC";
        
        return entityManager.createQuery(jpql, Order.class)
                          .setParameter("userId", userId)
                          .setParameter("status", status)
                          .getResultList();
    }
    
    @Override
    @PerformanceMonitor("findRecentOrdersWithItems")
    public List<Order> findRecentOrdersWithItems(int limit) {
        String jpql = "SELECT DISTINCT o FROM Order o LEFT JOIN FETCH o.items " +
                     "WHERE o.status IN ('PENDING', 'PROCESSING') " +
                     "ORDER BY o.orderDate DESC";
        
        return entityManager.createQuery(jpql, Order.class)
                          .setMaxResults(limit)
                          .getResultList();
    }
    
    @Override
    public List<Order> findOrdersWithPaginationAndSorting(Long userId, String status, 
                                                         Pageable pageable) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Order> query = cb.createQuery(Order.class);
        Root<Order> root = query.from(Order.class);
        
        // Add where clause
        Predicate predicate = cb.conjunction();
        if (userId != null) {
            predicate = cb.and(predicate, cb.equal(root.get("user").get("id"), userId));
        }
        if (status != null && !status.isEmpty()) {
            predicate = cb.and(predicate, cb.equal(root.get("status"), status));
        }
        
        query.where(predicate);
        query.orderBy(cb.desc(root.get("orderDate")));
        
        TypedQuery<Order> typedQuery = entityManager.createQuery(query);
        typedQuery.setFirstResult((int) pageable.getOffset());
        typedQuery.setMaxResults(pageable.getPageSize());
        
        return typedQuery.getResultList();
    }
}
```

## Transaction Management

### Advanced Transaction Patterns

```java
// Service layer with advanced transaction management
@Service
@Transactional
public class OrderService {
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private InventoryService inventoryService;
    
    @Autowired
    private PaymentService paymentService;
    
    // Complex business transaction with multiple operations
    @Transactional(rollbackFor = Exception.class, propagation = Propagation.REQUIRED)
    public Order createOrder(OrderRequest request) throws OrderProcessingException {
        try {
            // Validate order
            validateOrderRequest(request);
            
            // Create order entity
            Order order = new Order(Instant.now(), request.getTotalAmount(), "PENDING");
            
            // Set user relationship
            User user = findUserById(request.getUserId());
            order.setUser(user);
            
            // Process order items
            for (OrderItemRequest itemRequest : request.getItems()) {
                Product product = findProductById(itemRequest.getProductId());
                
                // Check inventory before creating order item
                if (!inventoryService.checkAvailability(product.getId(), itemRequest.getQuantity())) {
                    throw new InsufficientInventoryException("Insufficient inventory for product: " + product.getName());
                }
                
                OrderItem item = new OrderItem();
                item.setProduct(product);
                item.setQuantity(itemRequest.getQuantity());
                item.setUnitPrice(product.getPrice());
                item.setTotalPrice(product.getPrice().multiply(BigDecimal.valueOf(itemRequest.getQuantity())));
                
                order.addItem(item);
            }
            
            // Calculate totals
            calculateOrderTotals(order);
            
            // Save order (this will be part of the same transaction)
            Order savedOrder = orderRepository.save(order);
            
            // Process payment
            PaymentResult paymentResult = paymentService.processPayment(
                new PaymentRequest(savedOrder.getId(), savedOrder.getTotalAmount())
            );
            
            if (!paymentResult.isSuccessful()) {
                throw new PaymentProcessingException("Payment failed: " + paymentResult.getErrorMessage());
            }
            
            // Update inventory (this should be part of the same transaction)
            for (OrderItem item : order.getItems()) {
                inventoryService.reserveStock(item.getProduct().getId(), item.getQuantity());
            }
            
            // Update order status
            savedOrder.setStatus("CONFIRMED");
            return orderRepository.save(savedOrder);
            
        } catch (Exception e) {
            // Transaction will be rolled back automatically due to @Transactional
            throw new OrderProcessingException("Failed to create order", e);
        }
    }
    
    // Read-only transaction for performance optimization
    @Transactional(readOnly = true)
    public Page<Order> getUserOrders(Long userId, Pageable pageable) {
        return orderRepository.findUserOrdersWithSummary(userId, pageable);
    }
    
    // Transaction with specific isolation level
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public void updateOrderStatus(Long orderId, String newStatus) {
        Order order = orderRepository.findById(orderId)
                                   .orElseThrow(() -> new OrderNotFoundException("Order not found: " + orderId));
        
        // Validate status transition
        validateStatusTransition(order.getStatus(), newStatus);
        
        order.setStatus(newStatus);
        orderRepository.save(order);
    }
    
    // Transaction with timeout setting
    @Transactional(timeout = 30) // 30 seconds timeout
    public void processBulkOrders(List<Long> orderIds) {
        for (Long orderId : orderIds) {
            try {
                Order order = orderRepository.findById(orderId)
                                           .orElseThrow(() -> new OrderNotFoundException("Order not found: " + orderId));
                
                if ("PENDING".equals(order.getStatus())) {
                    // Process each order with individual transaction
                    processSingleOrder(order);
                }
            } catch (Exception e) {
                // Log error but continue processing other orders
                log.error("Failed to process order: {}", orderId, e);
            }
        }
    }
    
    // Transaction with custom rollback rules
    @Transactional(rollbackFor = {PaymentProcessingException.class, InsufficientInventoryException.class})
    public void cancelOrder(Long orderId) throws OrderCancellationException {
        try {
            Order order = orderRepository.findById(orderId)
                                       .orElseThrow(() -> new OrderNotFoundException("Order not found: " + orderId));
            
            if (!"PENDING".equals(order.getStatus())) {
                throw new OrderCancellationException("Only PENDING orders can be cancelled");
            }
            
            // Release inventory
            for (OrderItem item : order.getItems()) {
                inventoryService.releaseStock(item.getProduct().getId(), item.getQuantity());
            }
            
            // Cancel payment if already processed
            if ("PAID".equals(order.getStatus())) {
                paymentService.refundPayment(orderId);
            }
            
            // Update status
            order.setStatus("CANCELLED");
            orderRepository.save(order);
            
        } catch (Exception e) {
            throw new OrderCancellationException("Failed to cancel order: " + orderId, e);
        }
    }
    
    // Transaction propagation example
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logOrderEvent(Long orderId, String eventType) {
        // This will create a new transaction even if called from within another transaction
        OrderEvent event = new OrderEvent();
        event.setOrderId(orderId);
        event.setEventType(eventType);
        event.setTimestamp(Instant.now());
        
        // Save event (this will be in its own transaction)
        orderEventRepository.save(event);
    }
    
    private void validateOrderRequest(OrderRequest request) throws OrderProcessingException {
        if (request.getUserId() == null) {
            throw new OrderProcessingException("User ID is required");
        }
        if (request.getItems() == null || request.getItems().isEmpty()) {
            throw new OrderProcessingException("Order must have at least one item");
        }
        if (request.getTotalAmount() == null) {
            throw new OrderProcessingException("Total amount is required");
        }
    }
    
    private User findUserById(Long userId) throws OrderProcessingException {
        // Implementation to find user
        return userRepository.findById(userId)
                           .orElseThrow(() -> new OrderProcessingException("User not found: " + userId));
    }
    
    private Product findProductById(Long productId) throws OrderProcessingException {
        // Implementation to find product
        return productRepository.findById(productId)
                              .orElseThrow(() -> new OrderProcessingException("Product not found: " + productId));
    }
    
    private void calculateOrderTotals(Order order) {
        BigDecimal subtotal = BigDecimal.ZERO;
        for (OrderItem item : order.getItems()) {
            subtotal = subtotal.add(item.getTotalPrice());
        }
        
        // Calculate tax and shipping
        BigDecimal taxAmount = subtotal.multiply(BigDecimal.valueOf(0.08)); // 8% tax
        BigDecimal shippingCost = BigDecimal.valueOf(9.99); // Flat rate shipping
        
        order.setTaxAmount(taxAmount);
        order.setShippingCost(shippingCost);
        order.setTotalAmount(subtotal.add(taxAmount).add(shippingCost));
    }
    
    private void validateStatusTransition(String currentStatus, String newStatus) throws OrderProcessingException {
        // Implementation for status validation
        if (currentStatus == null || newStatus == null) {
            throw new OrderProcessingException("Status cannot be null");
        }
        
        // Add business logic for valid status transitions
        // Example: PENDING -> CONFIRMED -> SHIPPED -> DELIVERED
    }
}

// Transaction configuration with custom settings
@Configuration
@EnableTransactionManagement
public class TransactionConfig {
    
    @Bean
    public PlatformTransactionManager transactionManager(EntityManagerFactory entityManagerFactory) {
        JpaTransactionManager transactionManager = new JpaTransactionManager();
        transactionManager.setEntityManagerFactory(entityManagerFactory);
        transactionManager.setDefaultTimeout(30); // 30 seconds default timeout
        return transactionManager;
    }
    
    @Bean
    @Primary
    public TransactionTemplate transactionTemplate(PlatformTransactionManager transactionManager) {
        TransactionTemplate template = new TransactionTemplate(transactionManager);
        template.setIsolationLevel(TransactionDefinition.ISOLATION_READ_COMMITTED);
        template.setTimeout(30); // 30 seconds
        return template;
    }
}

// Custom exception classes for transaction handling
public class OrderProcessingException extends RuntimeException {
    public OrderProcessingException(String message) {
        super(message);
    }
    
    public OrderProcessingException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class OrderNotFoundException extends RuntimeException {
    public OrderNotFoundException(String message) {
        super(message);
    }
}

public class PaymentProcessingException extends RuntimeException {
    public PaymentProcessingException(String message) {
        super(message);
    }
    
    public PaymentProcessingException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class InsufficientInventoryException extends RuntimeException {
    public InsufficientInventoryException(String message) {
        super(message);
    }
}

public class OrderCancellationException extends RuntimeException {
    public OrderCancellationException(String message) {
        super(message);
    }
    
    public OrderCancellationException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

# Chapter 50: Swagger and API Documentation

## Introduction to API Documentation with Swagger

API documentation is crucial for building maintainable and user-friendly applications. This chapter covers comprehensive API documentation using Swagger/OpenAPI with Spring Boot.

### Key Topics Covered

-
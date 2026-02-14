# Chapter 13: Database Handling with JDBC

## Introduction to Database Connectivity

Java Database Connectivity (JDBC) is an API that enables Java applications to interact with databases. It provides a standard way to connect to various database management systems and execute SQL statements.

### What is JDBC?

JDBC (Java Database Connectivity) is a Java API that provides methods for accessing and manipulating data stored in databases. It acts as a bridge between Java applications and different types of databases through a set of interfaces and classes.

```java
import java.sql.*;

public class JDBCDemo {
    public static void main(String[] args) {
        // JDBC connection example (will be expanded in later sections)
        String url = "jdbc:mysql://localhost:3306/mydb";
        String username = "user";
        String password = "password";
        
        try {
            Connection conn = DriverManager.getConnection(url, username, password);
            System.out.println("Connected to database!");
            conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

## Setting Up JDBC

### Required Dependencies

For JDBC operations, you need the appropriate JDBC driver for your database system.

```xml
<!-- For Maven projects - MySQL example -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
</dependency>

<!-- For PostgreSQL -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.6.0</version>
</dependency>

<!-- For H2 (in-memory database for testing) -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.2.224</version>
</dependency>
```

### JDBC Driver Loading

```java
import java.sql.*;

public class JDBCDriverSetup {
    public static void main(String[] args) {
        // Modern approach - automatic driver loading (JDBC 4.0+)
        try {
            // No need to explicitly load drivers in modern JDBC
            Connection conn = DriverManager.getConnection(
                "jdbc:h2:~/test", 
                "sa", 
                ""
            );
            System.out.println("Connected successfully!");
            conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

## Basic Database Operations

### Connection Management

```java
import java.sql.*;

public class DatabaseConnection {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USERNAME, PASSWORD);
    }
    
    public static void main(String[] args) {
        try (Connection conn = getConnection()) {
            if (conn != null) {
                System.out.println("Connected to database successfully!");
                System.out.println("Database: " + conn.getMetaData().getDatabaseProductName());
            }
        } catch (SQLException e) {
            System.err.println("Connection failed: " + e.getMessage());
        }
    }
}
```

### CRUD Operations

#### Create Operation (INSERT)

```java
import java.sql.*;

public class InsertData {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static void insertUser(String name, String email) {
        String sql = "INSERT INTO users (name, email) VALUES (?, ?)";
        
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            
            pstmt.setString(1, name);
            pstmt.setString(2, email);
            
            int rowsAffected = pstmt.executeUpdate();
            System.out.println("Rows inserted: " + rowsAffected);
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        insertUser("John Doe", "john@example.com");
        insertUser("Jane Smith", "jane@example.com");
    }
}
```

#### Read Operation (SELECT)

```java
import java.sql.*;

public class SelectData {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static void selectAllUsers() {
        String sql = "SELECT id, name, email FROM users ORDER BY id";
        
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            
            System.out.println("ID\tName\t\tEmail");
            System.out.println("-----------------------------");
            
            while (rs.next()) {
                int id = rs.getInt("id");
                String name = rs.getString("name");
                String email = rs.getString("email");
                
                System.out.printf("%d\t%s\t\t%s%n", id, name, email);
            }
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void selectUserById(int id) {
        String sql = "SELECT id, name, email FROM users WHERE id = ?";
        
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            
            pstmt.setInt(1, id);
            
            try (ResultSet rs = pstmt.executeQuery()) {
                if (rs.next()) {
                    String name = rs.getString("name");
                    String email = rs.getString("email");
                    System.out.printf("Found user - ID: %d, Name: %s, Email: %s%n", 
                                    id, name, email);
                } else {
                    System.out.println("User not found with ID: " + id);
                }
            }
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        selectAllUsers();
        System.out.println();
        selectUserById(1);
    }
}
```

#### Update Operation

```java
import java.sql.*;

public class UpdateData {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static void updateUser(int id, String name, String email) {
        String sql = "UPDATE users SET name = ?, email = ? WHERE id = ?";
        
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            
            pstmt.setString(1, name);
            pstmt.setString(2, email);
            pstmt.setInt(3, id);
            
            int rowsAffected = pstmt.executeUpdate();
            System.out.println("Rows updated: " + rowsAffected);
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        updateUser(1, "John Updated", "john.updated@example.com");
    }
}
```

#### Delete Operation

```java
import java.sql.*;

public class DeleteData {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static void deleteUser(int id) {
        String sql = "DELETE FROM users WHERE id = ?";
        
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            
            pstmt.setInt(1, id);
            
            int rowsAffected = pstmt.executeUpdate();
            System.out.println("Rows deleted: " + rowsAffected);
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        deleteUser(2);
    }
}
```

## Database Connection Pooling

### Why Use Connection Pooling?

Connection pooling helps manage database connections efficiently by reusing existing connections instead of creating new ones for each operation.

```java
import java.sql.*;
import javax.sql.DataSource;
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;

public class ConnectionPooling {
    private static DataSource dataSource;
    
    static {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:h2:~/test");
        config.setUsername("sa");
        config.setPassword("");
        config.setMaximumPoolSize(10);
        config.setMinimumIdle(2);
        config.setConnectionTimeout(30000);
        config.setIdleTimeout(600000);
        config.setMaxLifetime(1800000);
        
        dataSource = new HikariDataSource(config);
    }
    
    public static Connection getConnection() throws SQLException {
        return dataSource.getConnection();
    }
    
    public static void main(String[] args) {
        try (Connection conn = getConnection()) {
            System.out.println("Got connection from pool: " + conn);
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

## Transaction Management

### Working with Transactions

Transactions ensure data consistency and integrity in database operations.

```java
import java.sql.*;

public class TransactionExample {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static void transferMoney(int fromAccount, int toAccount, double amount) {
        String sql1 = "UPDATE accounts SET balance = balance - ? WHERE id = ?";
        String sql2 = "UPDATE accounts SET balance = balance + ? WHERE id = ?";
        
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD)) {
            // Disable auto-commit
            conn.setAutoCommit(false);
            
            try (PreparedStatement pstmt1 = conn.prepareStatement(sql1);
                 PreparedStatement pstmt2 = conn.prepareStatement(sql2)) {
                
                // Deduct from source account
                pstmt1.setDouble(1, amount);
                pstmt1.setInt(2, fromAccount);
                pstmt1.executeUpdate();
                
                // Add to destination account
                pstmt2.setDouble(1, amount);
                pstmt2.setInt(2, toAccount);
                pstmt2.executeUpdate();
                
                // Commit transaction
                conn.commit();
                System.out.println("Transfer completed successfully!");
                
            } catch (SQLException e) {
                // Rollback on error
                conn.rollback();
                System.err.println("Transfer failed: " + e.getMessage());
                throw e;
            }
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        transferMoney(1, 2, 100.0);
    }
}
```

## Prepared Statements vs Statement

### Benefits of PreparedStatement

```java
import java.sql.*;

public class PreparedStatementExample {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static void demonstratePreparedStatement() {
        // Bad practice - Statement (vulnerable to SQL injection)
        String badSql = "SELECT * FROM users WHERE name = '" + "John'" + 
                       " AND email = '" + "john@example.com'";
        
        // Good practice - PreparedStatement (safe from SQL injection)
        String goodSql = "SELECT * FROM users WHERE name = ? AND email = ?";
        
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
             PreparedStatement pstmt = conn.prepareStatement(goodSql)) {
            
            pstmt.setString(1, "John");
            pstmt.setString(2, "john@example.com");
            
            try (ResultSet rs = pstmt.executeQuery()) {
                while (rs.next()) {
                    System.out.println("User found: " + rs.getString("name"));
                }
            }
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void batchProcessing() {
        String sql = "INSERT INTO users (name, email) VALUES (?, ?)";
        
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            
            // Add multiple records to batch
            pstmt.setString(1, "User 1");
            pstmt.setString(2, "user1@example.com");
            pstmt.addBatch();
            
            pstmt.setString(1, "User 2");
            pstmt.setString(2, "user2@example.com");
            pstmt.addBatch();
            
            // Execute batch
            int[] results = pstmt.executeBatch();
            System.out.println("Batch executed. Rows affected: " + results.length);
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        demonstratePreparedStatement();
        batchProcessing();
    }
}
```

## Database Metadata

### Getting Database Information

```java
import java.sql.*;

public class DatabaseMetadata {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static void getDatabaseInfo() {
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD)) {
            DatabaseMetaData metaData = conn.getMetaData();
            
            System.out.println("Database Product Name: " + metaData.getDatabaseProductName());
            System.out.println("Database Version: " + metaData.getDatabaseProductVersion());
            System.out.println("Driver Name: " + metaData.getDriverName());
            System.out.println("Driver Version: " + metaData.getDriverVersion());
            System.out.println("Username: " + metaData.getUserName());
            System.out.println("URL: " + metaData.getURL());
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void getTableInfo() {
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD)) {
            DatabaseMetaData metaData = conn.getMetaData();
            
            // Get tables in the database
            try (ResultSet rs = metaData.getTables(null, null, null, new String[]{"TABLE"})) {
                System.out.println("Tables in database:");
                while (rs.next()) {
                    System.out.println("- " + rs.getString("TABLE_NAME"));
                }
            }
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        getDatabaseInfo();
        System.out.println();
        getTableInfo();
    }
}
```

## Exception Handling

### Proper JDBC Exception Handling

```java
import java.sql.*;

public class JDBCTraining {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    public static void handleDatabaseExceptions() {
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD)) {
            // Database operations here
            Statement stmt = conn.createStatement();
            ResultSet rs = stmt.executeQuery("SELECT * FROM non_existent_table");
            
        } catch (SQLSyntaxErrorException e) {
            System.err.println("SQL syntax error: " + e.getMessage());
            System.err.println("SQL State: " + e.getSQLState());
            System.err.println("Error Code: " + e.getErrorCode());
        } catch (SQLException e) {
            System.err.println("Database error: " + e.getMessage());
            System.err.println("SQL State: " + e.getSQLState());
            System.err.println("Error Code: " + e.getErrorCode());
        }
    }
    
    public static void main(String[] args) {
        handleDatabaseExceptions();
    }
}
```

## Best Practices

### JDBC Best Practices

```java
import java.sql.*;

public class JDBCBestPractices {
    private static final String URL = "jdbc:h2:~/test";
    private static final String USERNAME = "sa";
    private static final String PASSWORD = "";
    
    // 1. Always use try-with-resources
    public static void properResourceManagement() {
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
             PreparedStatement pstmt = conn.prepareStatement("SELECT * FROM users")) {
            
            try (ResultSet rs = pstmt.executeQuery()) {
                while (rs.next()) {
                    // Process results
                }
            }
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
    
    // 2. Use connection pooling in production
    public static void useConnectionPooling() {
        // This would be implemented with a proper connection pool like HikariCP
        System.out.println("Use connection pooling for production applications");
    }
    
    // 3. Validate input before database operations
    public static void validateInput(String name, String email) {
        if (name == null || name.trim().isEmpty()) {
            throw new IllegalArgumentException("Name cannot be null or empty");
        }
        
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email format");
        }
    }
    
    // 4. Handle transactions properly
    public static void properTransactionHandling() {
        try (Connection conn = DriverManager.getConnection(URL, USERNAME, PASSWORD)) {
            conn.setAutoCommit(false);
            
            // Perform database operations
            
            conn.commit();
        } catch (SQLException e) {
            // Rollback on error
            try {
                if (conn != null) {
                    conn.rollback();
                }
            } catch (SQLException ex) {
                ex.printStackTrace();
            }
            e.printStackTrace();
        }
    }
    
    public static void main(String[] args) {
        properResourceManagement();
        useConnectionPooling();
        validateInput("John", "john@example.com");
        properTransactionHandling();
    }
}
```

This completes Chapter 13 on Database Handling with JDBC. The chapter covers essential JDBC concepts including connection management, CRUD operations, transaction handling, prepared statements, and best practices for database connectivity in Java applications.

</final_file_content>

IMPORTANT: For any future changes to this file, use the final_file_content shown above as your reference. This content reflects the current state of the file, including any auto-formatting (e.g., if you used single quotes but the formatter converted them to double quotes). Always base your SEARCH/REPLACE operations on this final version to ensure accuracy.

<environment_details>
# Visual Studio Code Visible Files
docs/chapter13_database_handling.md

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
docs/chapter10_exception_handling.md
docs/chapter12_streams_api.md
docs/chapter13_database_handling.md

# Current Time
2/10/2026, 11:50:30 AM (Europe/Berlin, UTC+1:00)

# Context Window Usage
31,
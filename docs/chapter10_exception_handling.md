# Chapter 10: Exception Handling

## Introduction to Exceptions

Exceptions in Java are objects that represent errors or exceptional conditions that occur during program execution. They provide a way to handle runtime errors gracefully and maintain program stability.

### What is an Exception?

An exception is an event that disrupts the normal flow of a program's execution. Instead of crashing the entire application, exceptions allow you to catch and handle these errors in a controlled manner.

```java
public class ExceptionExample {
    public static void main(String[] args) {
        int[] numbers = {1, 2, 3};
        
        // This will throw an ArrayIndexOutOfBoundsException
        System.out.println(numbers[5]); // Error!
    }
}
```

## Exception Hierarchy

Java has a hierarchical structure for exceptions. All exception classes inherit from the `Throwable` class.

```
Throwable
├── Error
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   └── ... other system errors
└── Exception
    ├── RuntimeException
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   ├── IllegalArgumentException
    │   ├── NumberFormatException
    │   └── ... other runtime exceptions
    └── Other Exceptions
        ├── IOException
        ├── SQLException
        ├── ClassNotFoundException
        └── ... other checked exceptions
```

## Types of Exceptions

### 1. Checked Exceptions

Checked exceptions are checked at compile-time. Methods that can throw checked exceptions must either handle them or declare them in their throws clause.

```java
import java.io.*;

public class CheckedExample {
    // Method that throws a checked exception
    public void readFile(String filename) throws IOException {
        FileReader file = new FileReader(filename);
        BufferedReader reader = new BufferedReader(file);
        String line = reader.readLine();
        System.out.println(line);
        reader.close();
    }
    
    // Method that handles the exception
    public void safeReadFile(String filename) {
        try {
            readFile(filename);
        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        }
    }
}
```

### 2. Unchecked Exceptions

Unchecked exceptions are not checked at compile-time. They typically result from programming errors.

```java
public class UncheckedExample {
    public void divide(int a, int b) {
        if (b == 0) {
            // This throws an ArithmeticException (unchecked)
            throw new ArithmeticException("Cannot divide by zero");
        }
        System.out.println(a / b);
    }
    
    public void arrayAccess() {
        int[] numbers = {1, 2, 3};
        try {
            // This throws ArrayIndexOutOfBoundsException (unchecked)
            System.out.println(numbers[5]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array index out of bounds: " + e.getMessage());
        }
    }
}
```

## Try-Catch-Finally Block

### Basic Try-Catch Structure

```java
public class TryCatchExample {
    public static void main(String[] args) {
        try {
            // Code that might throw an exception
            int result = 10 / 0;
            System.out.println("Result: " + result);
        } catch (ArithmeticException e) {
            // Handle the exception
            System.out.println("Cannot divide by zero!");
            System.out.println("Exception: " + e.getMessage());
        }
        System.out.println("Program continues...");
    }
}
```

### Multiple Catch Blocks

```java
public class MultipleCatchExample {
    public static void main(String[] args) {
        try {
            int[] numbers = {1, 2, 3};
            int index = Integer.parseInt(args[0]); // Could throw NumberFormatException
            int result = 10 / numbers[index];      // Could throw ArrayIndexOutOfBoundsException or ArithmeticException
            System.out.println("Result: " + result);
        } catch (NumberFormatException e) {
            System.out.println("Invalid number format");
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array index out of bounds");
        } catch (ArithmeticException e) {
            System.out.println("Mathematical error: " + e.getMessage());
        } catch (Exception e) {
            // Catch-all for any other exception
            System.out.println("Unexpected error: " + e.getMessage());
        }
    }
}
```

### Try-with-Resources (Java 7+)

```java
import java.io.*;

public class TryWithResourcesExample {
    public static void readFile(String filename) {
        // Automatic resource management - no need for finally block
        try (FileReader file = new FileReader(filename);
             BufferedReader reader = new BufferedReader(file)) {
            
            String line = reader.readLine();
            System.out.println(line);
            
        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        }
        // Resources are automatically closed here
    }
    
    public static void processMultipleFiles(String[] filenames) {
        for (String filename : filenames) {
            try (FileReader file = new FileReader(filename);
                 BufferedReader reader = new BufferedReader(file)) {
                
                String line = reader.readLine();
                System.out.println(filename + ": " + line);
                
            } catch (IOException e) {
                System.out.println("Error processing " + filename + ": " + e.getMessage());
            }
        }
    }
}
```

## Throwing Exceptions

### Throwing Built-in Exceptions

```java
public class ThrowExample {
    public static void validateAge(int age) {
        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
        if (age > 150) {
            throw new IllegalArgumentException("Age cannot be greater than 150");
        }
        System.out.println("Valid age: " + age);
    }
    
    public static int divide(int a, int b) {
        if (b == 0) {
            throw new ArithmeticException("Division by zero is not allowed");
        }
        return a / b;
    }
}
```

### Creating Custom Exceptions

```java
// Custom checked exception
class InsufficientFundsException extends Exception {
    private double amount;
    
    public InsufficientFundsException(double amount) {
        super("Insufficient funds for withdrawal of: $" + amount);
        this.amount = amount;
    }
    
    public double getAmount() {
        return amount;
    }
}

// Custom unchecked exception
class InvalidAccountException extends RuntimeException {
    public InvalidAccountException(String message) {
        super(message);
    }
}

public class BankAccount {
    private double balance;
    
    public BankAccount(double initialBalance) {
        this.balance = initialBalance;
    }
    
    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException(amount);
        }
        balance -= amount;
        System.out.println("Withdrawn: $" + amount);
    }
    
    public void validateAccount(String accountNumber) {
        if (accountNumber == null || accountNumber.isEmpty()) {
            throw new InvalidAccountException("Invalid account number");
        }
        // Validation logic here
    }
}
```

## Exception Propagation

### Method Chaining and Exception Propagation

```java
public class ExceptionPropagation {
    
    public static void method1() {
        method2();
    }
    
    public static void method2() {
        method3();
    }
    
    public static void method3() {
        // Exception is propagated up the call stack
        int result = 10 / 0; // ArithmeticException
    }
    
    public static void main(String[] args) {
        try {
            method1();
        } catch (ArithmeticException e) {
            System.out.println("Caught in main: " + e.getMessage());
            // Stack trace shows where the exception originated
            e.printStackTrace();
        }
    }
}
```

### Handling Exceptions at Different Levels

```java
public class MultiLevelHandling {
    
    public static void processFile(String filename) throws IOException {
        // This method declares that it can throw IOException
        FileReader file = new FileReader(filename);
        BufferedReader reader = new BufferedReader(file);
        String line = reader.readLine();
        System.out.println(line);
        reader.close();
    }
    
    public static void safeProcessFile(String filename) {
        try {
            processFile(filename);
        } catch (IOException e) {
            // Handle at this level
            System.out.println("File processing failed: " + e.getMessage());
        }
    }
    
    public static void main(String[] args) {
        // Method 1: Let it propagate
        try {
            processFile("nonexistent.txt");
        } catch (IOException e) {
            System.out.println("Caught in main: " + e.getMessage());
        }
        
        // Method 2: Handle locally
        safeProcessFile("anotherfile.txt");
    }
}
```

## Best Practices for Exception Handling

### 1. Use Specific Exception Types

```java
public class ExceptionBestPractices {
    
    // Good: Catch specific exceptions
    public void goodExample() {
        try {
            int result = Integer.parseInt("abc");
        } catch (NumberFormatException e) {
            System.out.println("Invalid number format");
        }
    }
    
    // Bad: Catch generic Exception
    public void badExample() {
        try {
            int result = Integer.parseInt("abc");
        } catch (Exception e) {
            System.out.println("Error occurred"); // Too broad!
        }
    }
    
    // Good: Handle multiple specific exceptions
    public void handleMultipleExceptions(String input) {
        try {
            int number = Integer.parseInt(input);
            int result = 100 / number;
            System.out.println("Result: " + result);
        } catch (NumberFormatException e) {
            System.out.println("Input is not a valid number");
        } catch (ArithmeticException e) {
            System.out.println("Division by zero");
        }
    }
}
```

### 2. Don't Ignore Exceptions

```java
public class NoIgnoreExceptions {
    
    // Bad: Ignoring exceptions
    public void badApproach() {
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            // Do nothing - BAD!
        }
    }
    
    // Good: Properly handle or log exceptions
    public void goodApproach() {
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Math error occurred: " + e.getMessage());
            // Or log the exception properly
            // logger.error("Math error", e);
        }
    }
    
    // Good: Re-throw or wrap exceptions appropriately
    public void properExceptionHandling(String filename) throws IOException {
        try {
            FileReader file = new FileReader(filename);
            // Process file...
        } catch (IOException e) {
            // Log the original exception
            System.out.println("Failed to read file: " + filename);
            // Re-throw with additional context
            throw new IOException("Error processing file: " + filename, e);
        }
    }
}
```

### 3. Provide Meaningful Error Messages

```java
public class MeaningfulMessages {
    
    public void validateUserInput(String email) throws IllegalArgumentException {
        if (email == null) {
            throw new IllegalArgumentException("Email cannot be null");
        }
        if (email.isEmpty()) {
            throw new IllegalArgumentException("Email cannot be empty");
        }
        if (!email.contains("@")) {
            throw new IllegalArgumentException("Invalid email format: " + email);
        }
    }
    
    public void processUserData(String userData) throws InvalidDataException {
        try {
            // Process data...
            int age = Integer.parseInt(userData);
            if (age < 0) {
                throw new InvalidDataException("Age cannot be negative: " + age);
            }
        } catch (NumberFormatException e) {
            throw new InvalidDataException("Invalid age format: " + userData, e);
        }
    }
}

class InvalidDataException extends Exception {
    public InvalidDataException(String message) {
        super(message);
    }
    
    public InvalidDataException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 4. Use Finally for Cleanup

```java
public class FinallyExample {
    
    public static void readFileWithFinally(String filename) {
        FileReader file = null;
        BufferedReader reader = null;
        
        try {
            file = new FileReader(filename);
            reader = new BufferedReader(file);
            String line = reader.readLine();
            System.out.println(line);
        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        } finally {
            // Cleanup code - always executes
            try {
                if (reader != null) {
                    reader.close();
                }
                if (file != null) {
                    file.close();
                }
            } catch (IOException e) {
                System.out.println("Error closing resources: " + e.getMessage());
            }
        }
    }
    
    // Modern approach with try-with-resources
    public static void readFileModern(String filename) {
        try (FileReader file = new FileReader(filename);
             BufferedReader reader = new BufferedReader(file)) {
            
            String line = reader.readLine();
            System.out.println(line);
            
        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        }
        // Resources automatically closed
    }
}
```

## Exception Handling in Practice

### Complete Example: File Processing Application

```java
import java.io.*;
import java.util.ArrayList;
import java.util.List;

public class FileProcessor {
    
    public static List<String> readLinesFromFile(String filename) 
            throws FileNotFoundException, IOException {
        List<String> lines = new ArrayList<>();
        
        try (BufferedReader reader = new BufferedReader(new FileReader(filename))) {
            String line;
            while ((line = reader.readLine()) != null) {
                lines.add(line);
            }
        } catch (FileNotFoundException e) {
            System.out.println("File not found: " + filename);
            throw e; // Re-throw to let caller handle
        } catch (IOException e) {
            System.out.println("Error reading file: " + filename);
            throw e; // Re-throw to let caller handle
        }
        
        return lines;
    }
    
    public static void processFile(String filename) {
        try {
            List<String> lines = readLinesFromFile(filename);
            System.out.println("File contains " + lines.size() + " lines");
            
            for (int i = 0; i < lines.size(); i++) {
                System.out.println("Line " + (i + 1) + ": " + lines.get(i));
            }
        } catch (FileNotFoundException e) {
            System.out.println("Cannot process file - it doesn't exist");
        } catch (IOException e) {
            System.out.println("Error processing file: " + e.getMessage());
        }
    }
    
    public static void main(String[] args) {
        // Test with existing file
        processFile("sample.txt");
        
        // Test with non-existing file
        processFile("nonexistent.txt");
    }
}
```

### Exception Handling in Web Applications

```java
public class WebExceptionHandler {
    
    public String handleUserLogin(String username, String password) {
        try {
            validateInput(username, password);
            authenticateUser(username, password);
            return "Login successful";
        } catch (InvalidInputException e) {
            return "Invalid input: " + e.getMessage();
        } catch (AuthenticationException e) {
            return "Authentication failed: " + e.getMessage();
        } catch (Exception e) {
            // Log unexpected errors
            System.err.println("Unexpected error during login: " + e.getMessage());
            return "System error occurred";
        }
    }
    
    private void validateInput(String username, String password) 
            throws InvalidInputException {
        if (username == null || username.trim().isEmpty()) {
            throw new InvalidInputException("Username cannot be empty");
        }
        if (password == null || password.length() < 6) {
            throw new InvalidInputException("Password must be at least 6 characters");
        }
    }
    
    private void authenticateUser(String username, String password) 
            throws AuthenticationException {
        // Simulate authentication logic
        if (!"admin".equals(username) || !"password123".equals(password)) {
            throw new AuthenticationException("Invalid credentials");
        }
    }
}

class InvalidInputException extends Exception {
    public InvalidInputException(String message) {
        super(message);
    }
}

class AuthenticationException extends Exception {
    public AuthenticationException(String message) {
        super(message);
    }
}
```

This chapter has covered the essential concepts of exception handling in Java. Proper exception handling is crucial for creating robust, reliable applications that can gracefully handle errors and unexpected conditions without crashing.
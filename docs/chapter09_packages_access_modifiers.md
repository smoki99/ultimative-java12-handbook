# Chapter 9: Packages and Access Modifiers

## Understanding Packages

Packages in Java are a mechanism for organizing classes and interfaces into namespaces. They help avoid naming conflicts and provide access control.

### Package Declaration

```java
// File: com/example/animals/Dog.java
package com.example.animals;

public class Dog {
    private String name;
    
    public Dog(String name) {
        this.name = name;
    }
    
    public void bark() {
        System.out.println(name + " barks: Woof!");
    }
}
```

### Package Structure

```
src/
├── com/
│   └── example/
│       ├── animals/
│       │   ├── Dog.java
│       │   └── Cat.java
│       ├── vehicles/
│       │   ├── Car.java
│       │   └── Motorcycle.java
│       └── utils/
│           ├── MathUtils.java
│           └── StringUtils.java
└── Main.java
```

### Import Statements

```java
// Importing specific classes
import com.example.animals.Dog;
import com.example.vehicles.Car;

// Importing all classes from a package
import com.example.animals.*;

// Importing from java.lang package (automatically imported)
import java.util.ArrayList;
import java.io.File;

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog("Buddy");
        Car car = new Car("Toyota");
        
        // Using classes from java.util
        ArrayList<String> list = new ArrayList<>();
    }
}
```

## Access Modifiers

Access modifiers control the visibility of classes, methods, and variables. Java provides four levels of access:

### 1. Public Access Modifier

```java
public class PublicClass {
    public String publicField = "Public Field";
    public int publicMethod() {
        return 42;
    }
}

// Any class can access public members
public class AnotherClass {
    public void accessPublicMembers() {
        PublicClass obj = new PublicClass();
        System.out.println(obj.publicField); // OK
        System.out.println(obj.publicMethod()); // OK
    }
}
```

### 2. Protected Access Modifier

```java
// Parent class in same package
class Parent {
    protected String protectedField = "Protected Field";
    
    protected void protectedMethod() {
        System.out.println("Protected method called");
    }
}

// Child class in same package
public class Child extends Parent {
    public void accessProtectedMembers() {
        // Can access protected members from parent
        System.out.println(protectedField); // OK
        protectedMethod(); // OK
    }
}

// Access from different package (only through inheritance)
package com.example.other;

import com.example.Parent;

public class ExternalClass extends Parent {
    public void accessProtectedMembers() {
        // Can access protected members through inheritance
        System.out.println(protectedField); // OK
        protectedMethod(); // OK
    }
}
```

### 3. Default (Package-Private) Access Modifier

```java
// No explicit modifier - default access
class DefaultClass {
    String defaultField = "Default Field";
    int defaultMethod() {
        return 100;
    }
}

public class UsageClass {
    public void useDefaultMembers() {
        DefaultClass obj = new DefaultClass();
        // Can access from same package
        System.out.println(obj.defaultField); // OK
        System.out.println(obj.defaultMethod()); // OK
    }
}

// This will cause compilation error if in different package
/*
package com.example.other;

public class OtherClass {
    public void useDefaultMembers() {
        DefaultClass obj = new DefaultClass();
        // Cannot access from different package
        System.out.println(obj.defaultField); // Compilation error
    }
}
*/
```

### 4. Private Access Modifier

```java
public class PrivateClass {
    private String privateField = "Private Field";
    private int privateMethod() {
        return 200;
    }
    
    public void accessPrivateMembers() {
        // Can access private members within the same class
        System.out.println(privateField); // OK
        System.out.println(privateMethod()); // OK
    }
    
    public String getPrivateField() {
        return privateField;
    }
    
    public void setPrivateField(String value) {
        this.privateField = value;
    }
}

// Accessing private members from outside the class
public class ExternalClass {
    public void usePrivateMembers() {
        PrivateClass obj = new PrivateClass();
        // Cannot directly access private members
        // System.out.println(obj.privateField); // Compilation error
        // System.out.println(obj.privateMethod()); // Compilation error
        
        // Must use public methods
        System.out.println(obj.getPrivateField());
        obj.setPrivateField("New Value");
    }
}
```

## Access Modifier Summary Table

| Modifier | Same Class | Same Package | Subclass | Different Package |
|----------|------------|--------------|----------|-------------------|
| public | Yes | Yes | Yes | Yes |
| protected | Yes | Yes | Yes | No |
| default | Yes | Yes | No | No |
| private | Yes | No | No | No |

## Practical Example: Bank Account System

```java
// Package: com.example.bank
package com.example.bank;

// Public class - accessible from anywhere
public class BankAccount {
    // Private fields - only accessible within this class
    private String accountNumber;
    private double balance;
    
    // Protected field - accessible within same package and subclasses
    protected String accountType;
    
    // Package-private field - accessible within same package
    String ownerName;
    
    // Public field - accessible from anywhere
    public static final String BANK_NAME = "Java Bank";
    
    // Constructor
    public BankAccount(String accountNumber, double initialBalance) {
        this.accountNumber = accountNumber;
        this.balance = initialBalance;
        this.accountType = "Savings";
        this.ownerName = "Unknown";
    }
    
    // Public methods - accessible from anywhere
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: $" + amount);
        }
    }
    
    public boolean withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("Withdrawn: $" + amount);
            return true;
        }
        return false;
    }
    
    // Protected method - accessible within same package and subclasses
    protected void applyInterest() {
        balance *= 1.02; // 2% interest
        System.out.println("Interest applied");
    }
    
    // Package-private method - accessible within same package
    void displayAccountInfo() {
        System.out.println("Account: " + accountNumber);
        System.out.println("Balance: $" + balance);
        System.out.println("Owner: " + ownerName);
    }
    
    // Getter methods (public)
    public double getBalance() {
        return balance;
    }
    
    public String getAccountNumber() {
        return accountNumber;
    }
}

// Subclass in same package - can access protected members
class SavingsAccount extends BankAccount {
    private double interestRate;
    
    public SavingsAccount(String accountNumber, double initialBalance, double interestRate) {
        super(accountNumber, initialBalance);
        this.interestRate = interestRate;
        // Can access protected field from parent
        this.accountType = "Savings";
    }
    
    // Override parent method and call super
    @Override
    public void applyInterest() {
        super.applyInterest(); // Call parent method
        balance *= (1 + interestRate); // Apply additional rate
        System.out.println("Savings interest applied");
    }
}
```

## Advanced Package Concepts

### 1. Nested Packages

```java
// File: com/example/banking/transaction/Transfer.java
package com.example.banking.transaction;

import com.example.bank.BankAccount;

public class Transfer {
    public static void transfer(BankAccount from, BankAccount to, double amount) {
        if (from.withdraw(amount)) {
            to.deposit(amount);
            System.out.println("Transfer completed");
        } else {
            System.out.println("Transfer failed - insufficient funds");
        }
    }
}
```

### 2. Package-Private Access in Practice

```java
// File: com/example/banking/internal/AccountValidator.java
package com.example.banking.internal;

import com.example.bank.BankAccount;

class AccountValidator {
    // Package-private method - only accessible within same package
    static boolean isValid(BankAccount account) {
        return account.getAccountNumber() != null && 
               !account.getAccountNumber().isEmpty();
    }
    
    // Package-private class - only accessible within same package
    static class ValidationException extends Exception {
        public ValidationException(String message) {
            super(message);
        }
    }
}

// File: com/example/banking/AccountService.java
package com.example.banking;

import com.example.bank.BankAccount;
import com.example.banking.internal.AccountValidator;

public class AccountService {
    public boolean validateAccount(BankAccount account) {
        // Can access package-private members from same package
        return AccountValidator.isValid(account);
    }
}
```

## Best Practices for Packages and Access Modifiers

### 1. Minimize Access Scope

```java
// Good: Use appropriate access modifiers
public class Student {
    private String name;        // Private - only this class can access
    protected int age;          // Protected - same package + subclasses
    String studentId;           // Package-private - same package only
    public double gpa;          // Public - anywhere
    
    // Private method - implementation detail
    private void calculateGrade() {
        // Implementation here
    }
    
    // Protected method - for inheritance
    protected void updateRecord() {
        // Implementation here
    }
    
    // Package-private method - for same package use
    void displayInfo() {
        System.out.println("Name: " + name);
    }
    
    // Public method - external interface
    public void study() {
        System.out.println(name + " is studying");
    }
}
```

### 2. Use Package Structure for Organization

```java
// File: com/example/ecommerce/model/Product.java
package com.example.ecommerce.model;

public class Product {
    private String name;
    private double price;
    private String category;
    
    public Product(String name, double price, String category) {
        this.name = name;
        this.price = price;
        this.category = category;
    }
    
    // Getters and setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public double getPrice() { return price; }
    public void setPrice(double price) { this.price = price; }
    public String getCategory() { return category; }
    public void setCategory(String category) { this.category = category; }
}

// File: com/example/ecommerce/service/ProductService.java
package com.example.ecommerce.service;

import com.example.ecommerce.model.Product;

public class ProductService {
    // Business logic for products
    public void processProduct(Product product) {
        // Implementation here
    }
}

// File: com/example/ecommerce/utils/StringUtils.java
package com.example.ecommerce.utils;

public class StringUtils {
    public static boolean isValid(String input) {
        return input != null && !input.trim().isEmpty();
    }
}
```

### 3. Proper Package Naming Conventions

```java
// Good package naming conventions
package com.company.project.module.submodule;
package org.apache.commons.lang;
package java.util;
package javax.swing;

// Avoid these naming conventions
/*
package com.company.project.module.submodule.v1; // Version numbers
package com.company.project.module.submodule.test; // Test packages
package com.company.project.module.submodule.utils; // Generic utils
*/
```

## Working with Java Standard Library Packages

```java
import java.util.*;           // Import all classes from util package
import java.util.ArrayList;   // Import specific class
import java.util.HashMap;     // Import specific class
import java.io.*;             // Import all classes from io package
import java.lang.String;      // Import specific class (lang is auto-imported)

// Commonly used packages in Java applications
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Date;
import java.util.Calendar;

import java.io.File;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;

import java.net.URL;
import java.net.HttpURLConnection;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;
import java.sql.ResultSet;

import java.math.BigDecimal;
import java.math.BigInteger;

import java.text.SimpleDateFormat;
import java.text.ParseException;
```

## Testing Access Modifiers

```java
// File: com/example/test/AccessTest.java
package com.example.test;

import com.example.bank.BankAccount;
import com.example.bank.SavingsAccount;

public class AccessTest {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("12345", 1000.0);
        
        // Public members - accessible from anywhere
        System.out.println(BankAccount.BANK_NAME); // OK
        
        // Private members - NOT accessible from here
        // account.balance; // Compilation error
        // account.getBalance(); // This works because it's public
        
        // Protected members - only accessible through inheritance or same package
        // account.accountType; // Compilation error (unless in same package)
        
        // Package-private members - only accessible within same package
        // account.ownerName; // Compilation error (unless in same package)
        
        // Test methods
        account.deposit(500.0);
        System.out.println("Balance: " + account.getBalance());
        
        SavingsAccount savings = new SavingsAccount("67890", 2000.0, 0.03);
        savings.applyInterest(); // Can call protected method through inheritance
    }
}
```

This chapter has covered the essential concepts of packages and access modifiers in Java. Understanding these concepts is crucial for creating well-structured, maintainable, and secure Java applications. Proper use of packages and access modifiers helps in organizing code, controlling access to components, and implementing good object-oriented design principles.
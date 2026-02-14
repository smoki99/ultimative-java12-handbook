# Chapter 7: Object-Oriented Programming Concepts

## What is Object-Oriented Programming (OOP)?

Object-Oriented Programming is a programming paradigm that organizes software design around objects and data rather than functions and logic. It emphasizes the use of classes and objects to structure code in a modular and reusable way.

## Four Pillars of OOP

### 1. Encapsulation

Encapsulation is the bundling of data (attributes) and methods (functions) that operate on that data within a single unit (class). It also involves restricting direct access to some of an object's components, which is a means of preventing accidental interference and misuse.

```java
public class BankAccount {
    private double balance; // Private attribute
    
    public BankAccount(double initialBalance) {
        this.balance = initialBalance;
    }
    
    public void deposit(double amount) {
        if (amount > 0) {
            this.balance += amount;
        }
    }
    
    public double getBalance() {
        return this.balance;
    }
    
    public boolean withdraw(double amount) {
        if (amount > 0 && amount <= this.balance) {
            this.balance -= amount;
            return true;
        }
        return false;
    }
}
```

### 2. Abstraction

Abstraction is the process of hiding complex implementation details and showing only the essential features of an object. It helps reduce complexity and improve efficiency.

```java
// Abstract class
abstract class Animal {
    protected String name;
    
    public Animal(String name) {
        this.name = name;
    }
    
    // Abstract method - must be implemented by subclasses
    public abstract void makeSound();
    
    // Concrete method - can be inherited as-is
    public void sleep() {
        System.out.println(name + " is sleeping");
    }
}

// Concrete class implementing abstract class
class Cat extends Animal {
    public Cat(String name) {
        super(name);
    }
    
    @Override
    public void makeSound() {
        System.out.println(name + " says Meow!");
    }
}
```

### 3. Inheritance

Inheritance allows a class to acquire properties and methods from another class. The class that inherits is called the subclass, and the class being inherited from is called the superclass.

```java
// Parent class
class Vehicle {
    protected String brand;
    protected int year;
    
    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }
    
    public void startEngine() {
        System.out.println("Engine started");
    }
    
    public void displayInfo() {
        System.out.println("Brand: " + brand + ", Year: " + year);
    }
}

// Child class inheriting from Vehicle
class Car extends Vehicle {
    private int doors;
    
    public Car(String brand, int year, int doors) {
        super(brand, year); // Call parent constructor
        this.doors = doors;
    }
    
    // Method overriding
    @Override
    public void displayInfo() {
        super.displayInfo(); // Call parent method
        System.out.println("Doors: " + doors);
    }
    
    public void honk() {
        System.out.println("Car is honking");
    }
}
```

### 4. Polymorphism

Polymorphism allows objects of different types to be treated as instances of the same type through a common interface. It enables one interface to be used for a general class of actions.

```java
// Parent class
class Shape {
    public void draw() {
        System.out.println("Drawing a shape");
    }
    
    public double calculateArea() {
        return 0;
    }
}

// Child classes
class Circle extends Shape {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a circle");
    }
    
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

class Rectangle extends Shape {
    private double width, height;
    
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a rectangle");
    }
    
    @Override
    public double calculateArea() {
        return width * height;
    }
}

// Polymorphism in action
public class ShapeDemo {
    public static void main(String[] args) {
        Shape[] shapes = {
            new Circle(5.0),
            new Rectangle(4.0, 6.0)
        };
        
        for (Shape shape : shapes) {
            shape.draw(); // Polymorphic method call
            System.out.println("Area: " + shape.calculateArea());
        }
    }
}
```

## Classes and Objects

### Class Definition

```java
public class Student {
    // Attributes/Fields
    private String name;
    private int age;
    private String studentId;
    
    // Constructor
    public Student(String name, int age, String studentId) {
        this.name = name;
        this.age = age;
        this.studentId = studentId;
    }
    
    // Methods
    public void study() {
        System.out.println(name + " is studying");
    }
    
    public void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("ID: " + studentId);
    }
    
    // Getters and Setters
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        this.name = name;
    }
    
    public int getAge() {
        return age;
    }
    
    public void setAge(int age) {
        this.age = age;
    }
}
```

### Object Creation

```java
public class Main {
    public static void main(String[] args) {
        // Creating objects
        Student student1 = new Student("Alice", 20, "S001");
        Student student2 = new Student("Bob", 22, "S002");
        
        // Using objects
        student1.displayInfo();
        student1.study();
        
        student2.displayInfo();
        student2.study();
    }
}
```

## Constructors

### Default Constructor

```java
public class Person {
    private String name;
    
    // Default constructor
    public Person() {
        this.name = "Unknown";
    }
}
```

### Parameterized Constructor

```java
public class Person {
    private String name;
    private int age;
    
    // Parameterized constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

### Constructor Overloading

```java
public class Rectangle {
    private double width;
    private double height;
    
    // Default constructor
    public Rectangle() {
        this.width = 1.0;
        this.height = 1.0;
    }
    
    // One parameter constructor
    public Rectangle(double side) {
        this.width = side;
        this.height = side;
    }
    
    // Two parameter constructor
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }
}
```

## This Keyword

```java
public class Student {
    private String name;
    private int age;
    
    public Student(String name, int age) {
        // Using 'this' to distinguish between parameters and instance variables
        this.name = name;
        this.age = age;
    }
    
    public void display() {
        System.out.println("Name: " + this.name);
        System.out.println("Age: " + this.age);
    }
    
    // Method chaining using 'this'
    public Student setName(String name) {
        this.name = name;
        return this; // Return current object for chaining
    }
    
    public Student setAge(int age) {
        this.age = age;
        return this;
    }
}
```

## Static vs Instance Members

### Static Members

```java
public class Counter {
    private static int count = 0; // Static variable
    private int instanceCount = 0; // Instance variable
    
    public Counter() {
        count++; // Increment static variable
        instanceCount++; // Increment instance variable
    }
    
    public static int getCount() { // Static method
        return count;
    }
    
    public int getInstanceCount() { // Instance method
        return instanceCount;
    }
}
```

## Inner Classes

### Non-Static Inner Class

```java
public class OuterClass {
    private String outerField = "Outer field";
    
    public class InnerClass {
        public void display() {
            System.out.println(outerField); // Can access outer class members
        }
    }
    
    public void createInner() {
        InnerClass inner = new InnerClass();
        inner.display();
    }
}
```

### Static Nested Class

```java
public class OuterClass {
    private static String staticField = "Static field";
    
    public static class StaticNestedClass {
        public void display() {
            System.out.println(staticField); // Can access static outer members
        }
    }
}
```

## Packages

### Package Declaration

```java
// File: com/example/Person.java
package com.example;

public class Person {
    private String name;
    
    public Person(String name) {
        this.name = name;
    }
    
    public String getName() {
        return name;
    }
}
```

### Using Packages

```java
// File: com/example/Main.java
package com.example;

import com.example.Person; // Import specific class

public class Main {
    public static void main(String[] args) {
        Person person = new Person("Alice");
        System.out.println(person.getName());
    }
}
```

## Access Modifiers Summary

| Modifier | Same Class | Same Package | Subclass | Different Package |
|----------|------------|--------------|----------|-------------------|
| public   | Yes        | Yes          | Yes      | Yes               |
| protected| Yes        | Yes          | Yes      | No                |
| default  | Yes        | Yes          | No       | No                |
| private  | Yes        | No           | No       | No                |

## Best Practices for OOP

### 1. Follow Single Responsibility Principle
```java
// Good: Each class has one responsibility
class User {
    private String name;
    private String email;
    
    // User management methods
}

class EmailService {
    public void sendEmail(String to, String subject, String body) {
        // Email sending logic
    }
}

// Less preferred: Multiple responsibilities
class User {
    private String name;
    private String email;
    
    public void sendEmail(String to, String subject, String body) {
        // Email sending logic mixed with user management
    }
}
```

### 2. Use Composition Over Inheritance When Possible
```java
// Good: Composition
class Engine {
    public void start() {
        System.out.println("Engine started");
    }
}

class Car {
    private Engine engine;
    
    public Car() {
        this.engine = new Engine();
    }
    
    public void start() {
        engine.start();
    }
}

// Rather than inheritance
class Car extends Engine {
    // This is less flexible and more tightly coupled
}
```

### 3. Design for Extensibility
```java
// Good: Open for extension, closed for modification
abstract class PaymentProcessor {
    public abstract boolean processPayment(double amount);
    
    // Common functionality that can be reused
    protected void logTransaction(double amount) {
        System.out.println("Processing payment of $" + amount);
    }
}

class CreditCardProcessor extends PaymentProcessor {
    @Override
    public boolean processPayment(double amount) {
        logTransaction(amount); // Reuse parent functionality
        // Credit card specific logic
        return true;
    }
}
```

### 4. Use Interfaces for Contracts
```java
// Interface defines contract
interface Drawable {
    void draw();
    double calculateArea();
}

// Classes implement the interface
class Circle implements Drawable {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing circle");
    }
    
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}
```

This completes the chapter on Object-Oriented Programming concepts. These fundamental principles form the backbone of Java programming and will be essential for understanding more advanced topics.
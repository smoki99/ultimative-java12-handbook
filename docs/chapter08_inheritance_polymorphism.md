# Chapter 8: Inheritance and Polymorphism

## Understanding Inheritance

Inheritance is one of the fundamental concepts in object-oriented programming that allows a class to acquire properties and methods from another class. The class that inherits is called the **subclass** (or child class), and the class being inherited from is called the **superclass** (or parent class).

### Basic Inheritance Syntax

```java
// Superclass (Parent class)
public class Animal {
    protected String name;
    protected int age;
    
    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public void eat() {
        System.out.println(name + " is eating");
    }
    
    public void sleep() {
        System.out.println(name + " is sleeping");
    }
    
    public void makeSound() {
        System.out.println(name + " makes a sound");
    }
}

// Subclass (Child class)
public class Dog extends Animal {
    private String breed;
    
    public Dog(String name, int age, String breed) {
        // Call the superclass constructor
        super(name, age);
        this.breed = breed;
    }
    
    // Override the makeSound method
    @Override
    public void makeSound() {
        System.out.println(name + " barks: Woof! Woof!");
    }
    
    // Add new method specific to Dog
    public void fetch() {
        System.out.println(name + " is fetching the ball");
    }
}
```

### Inheritance Hierarchy

```java
// Grandparent class
public class Vehicle {
    protected String brand;
    protected int year;
    
    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }
    
    public void start() {
        System.out.println("Vehicle started");
    }
    
    public void stop() {
        System.out.println("Vehicle stopped");
    }
}

// Parent class
public class Car extends Vehicle {
    private int doors;
    
    public Car(String brand, int year, int doors) {
        super(brand, year);
        this.doors = doors;
    }
    
    public void honk() {
        System.out.println("Car is honking");
    }
}

// Child class
public class SportsCar extends Car {
    private double topSpeed;
    
    public SportsCar(String brand, int year, int doors, double topSpeed) {
        super(brand, year, doors);
        this.topSpeed = topSpeed;
    }
    
    @Override
    public void start() {
        System.out.println("Sports car roars to life!");
    }
    
    public void nitroBoost() {
        System.out.println("Nitro boost activated!");
    }
}
```

## The super Keyword

The `super` keyword is used to refer to the immediate parent class object. It's particularly useful for:

1. Calling parent class constructors
2. Accessing parent class methods that are overridden
3. Accessing parent class variables

```java
public class Employee {
    protected String name;
    protected double salary;
    
    public Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }
    
    public void work() {
        System.out.println(name + " is working");
    }
    
    public void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Salary: $" + salary);
    }
}

public class Manager extends Employee {
    private String department;
    private int teamSize;
    
    public Manager(String name, double salary, String department, int teamSize) {
        // Call parent constructor
        super(name, salary);
        this.department = department;
        this.teamSize = teamSize;
    }
    
    @Override
    public void work() {
        // Call parent method
        super.work();
        System.out.println("Manager " + name + " is managing the " + department + " department");
    }
    
    @Override
    public void displayInfo() {
        // Call parent method
        super.displayInfo();
        System.out.println("Department: " + department);
        System.out.println("Team Size: " + teamSize);
    }
}
```

## Method Overriding

Method overriding occurs when a subclass provides a specific implementation of a method that is already defined in its parent class.

```java
public class Shape {
    public void draw() {
        System.out.println("Drawing a shape");
    }
    
    public double calculateArea() {
        return 0;
    }
    
    public double calculatePerimeter() {
        return 0;
    }
}

public class Circle extends Shape {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    // Overriding draw method
    @Override
    public void draw() {
        System.out.println("Drawing a circle with radius " + radius);
    }
    
    // Overriding calculateArea method
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
    
    // Overriding calculatePerimeter method
    @Override
    public double calculatePerimeter() {
        return 2 * Math.PI * radius;
    }
}

public class Rectangle extends Shape {
    private double width;
    private double height;
    
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a rectangle " + width + "x" + height);
    }
    
    @Override
    public double calculateArea() {
        return width * height;
    }
    
    @Override
    public double calculatePerimeter() {
        return 2 * (width + height);
    }
}
```

## Method Overloading vs Overriding

```java
public class Calculator {
    // Method overloading - same method name, different parameters
    public int add(int a, int b) {
        return a + b;
    }
    
    public double add(double a, double b) {
        return a + b;
    }
    
    public int add(int a, int b, int c) {
        return a + b + c;
    }
    
    // Method overriding - same method name and parameters in subclass
    public void display() {
        System.out.println("Calculator display");
    }
}

public class ScientificCalculator extends Calculator {
    @Override
    public void display() {
        System.out.println("Scientific calculator display");
    }
    
    // Additional overloaded methods
    public double power(double base, double exponent) {
        return Math.pow(base, exponent);
    }
    
    public double sqrt(double number) {
        return Math.sqrt(number);
    }
}
```

## Access Control in Inheritance

```java
public class Parent {
    public String publicField = "Public Field";
    protected String protectedField = "Protected Field";
    String packageField = "Package Field"; // Default (package-private)
    private String privateField = "Private Field";
    
    public void publicMethod() {
        System.out.println("Public method");
    }
    
    protected void protectedMethod() {
        System.out.println("Protected method");
    }
    
    void packageMethod() {
        System.out.println("Package method");
    }
    
    private void privateMethod() {
        System.out.println("Private method");
    }
}

public class Child extends Parent {
    public void accessMembers() {
        // Can access public, protected, and package fields/methods
        System.out.println(publicField);      // OK
        System.out.println(protectedField);   // OK
        System.out.println(packageField);     // OK
        
        publicMethod();      // OK
        protectedMethod();   // OK
        packageMethod();     // OK
        
        // Cannot access private members
        // privateField;    // Compilation error
        // privateMethod(); // Compilation error
    }
}
```

## Abstract Classes

Abstract classes are classes that cannot be instantiated and are meant to be subclassed. They can contain both abstract methods (without implementation) and concrete methods (with implementation).

```java
// Abstract class
public abstract class Animal {
    protected String name;
    
    public Animal(String name) {
        this.name = name;
    }
    
    // Concrete method
    public void sleep() {
        System.out.println(name + " is sleeping");
    }
    
    // Abstract method - must be implemented by subclasses
    public abstract void makeSound();
    
    // Abstract method with parameters
    public abstract double getAverageLifespan();
}

// Concrete subclass
public class Lion extends Animal {
    private String habitat;
    
    public Lion(String name, String habitat) {
        super(name);
        this.habitat = habitat;
    }
    
    @Override
    public void makeSound() {
        System.out.println(name + " roars loudly!");
    }
    
    @Override
    public double getAverageLifespan() {
        return 15.0; // Lion average lifespan in years
    }
    
    public void hunt() {
        System.out.println(name + " is hunting in " + habitat);
    }
}

// Another concrete subclass
public class Parrot extends Animal {
    private int wingSpan;
    
    public Parrot(String name, int wingSpan) {
        super(name);
        this.wingSpan = wingSpan;
    }
    
    @Override
    public void makeSound() {
        System.out.println(name + " squawks: Squawk!");
    }
    
    @Override
    public double getAverageLifespan() {
        return 8.0; // Parrot average lifespan in years
    }
    
    public void fly() {
        System.out.println(name + " is flying with " + wingSpan + " cm wingspan");
    }
}
```

## Interfaces

Interfaces define contracts that classes must follow. They can contain method signatures, default methods, static methods, and constants.

```java
// Interface definition
public interface Drawable {
    // Abstract method (no implementation)
    void draw();
    
    // Default method (has implementation)
    default void displayInfo() {
        System.out.println("This is a drawable object");
    }
    
    // Static method
    static void printType() {
        System.out.println("Drawable interface type");
    }
}

public interface Movable {
    // Abstract method
    void move();
    
    // Default method
    default void stop() {
        System.out.println("Movement stopped");
    }
}

// Class implementing multiple interfaces
public class Circle implements Drawable, Movable {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a circle with radius " + radius);
    }
    
    @Override
    public void move() {
        System.out.println("Circle is moving");
    }
    
    // Can override default methods if needed
    @Override
    public void displayInfo() {
        System.out.println("Circle drawable object");
    }
}
```

## Multiple Inheritance with Interfaces

Java doesn't support multiple inheritance with classes, but it supports multiple inheritance with interfaces.

```java
public interface Swimmable {
    void swim();
    
    default void getWet() {
        System.out.println("Getting wet while swimming");
    }
}

public interface Flyable {
    void fly();
    
    default void takeOff() {
        System.out.println("Taking off to fly");
    }
}

// Class implementing multiple interfaces
public class Duck implements Swimmable, Flyable {
    @Override
    public void swim() {
        System.out.println("Duck is swimming");
    }
    
    @Override
    public void fly() {
        System.out.println("Duck is flying");
    }
    
    // Can override default methods
    @Override
    public void getWet() {
        System.out.println("Duck getting wet in water");
    }
}
```

## Polymorphism in Action

Polymorphism allows objects of different types to be treated as instances of the same type through a common interface.

```java
public class PolymorphismDemo {
    public static void main(String[] args) {
        // Polymorphic array
        Animal[] animals = {
            new Dog("Buddy", 3, "Golden Retriever"),
            new Cat("Whiskers", 2),
            new Lion("Simba", "Savannah")
        };
        
        // Polymorphic method calls
        for (Animal animal : animals) {
            animal.makeSound(); // Calls appropriate overridden method
            animal.eat();       // Calls parent method
            animal.sleep();     // Calls parent method
            System.out.println("---");
        }
        
        // Method overloading in action
        Calculator calc = new Calculator();
        System.out.println(calc.add(5, 3));         // int version
        System.out.println(calc.add(5.5, 3.2));     // double version
        System.out.println(calc.add(1, 2, 3));      // three parameters version
        
        // Interface polymorphism
        Drawable[] drawables = {
            new Circle(5.0),
            new Rectangle(4.0, 6.0)
        };
        
        for (Drawable drawable : drawables) {
            drawable.draw();    // Polymorphic method call
            drawable.displayInfo(); // Default method from interface
        }
    }
}
```

## Key Points to Remember

### 1. Inheritance Rules
- A class can only extend one class (single inheritance)
- A class can implement multiple interfaces
- The `super` keyword is used to access parent members
- Constructor chaining must be handled properly

### 2. Method Overriding Rules
- Method signature must be identical
- Access modifier cannot be more restrictive
- Return type must be the same or covariant (subtype)
- Cannot override static methods

### 3. Abstract Class Rules
- Cannot be instantiated
- Can contain both abstract and concrete methods
- Subclasses must implement all abstract methods
- Can have constructors

### 4. Interface Rules
- All methods are implicitly public and abstract (unless default/static)
- Can contain constants (public static final)
- Can have default and static methods
- Multiple interfaces can be implemented
- Interfaces can extend other interfaces

This chapter has covered the essential concepts of inheritance and polymorphism, which are crucial for building flexible and maintainable object-oriented programs. These concepts allow you to create reusable code and design systems that can easily adapt to new requirements.
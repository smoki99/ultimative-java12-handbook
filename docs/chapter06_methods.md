# Chapter 6: Methods and Functions

## What are Methods?

Methods (also called functions in other programming languages) are blocks of code that perform specific tasks. They help organize code into reusable, manageable pieces and promote code reusability and modularity.

## Method Syntax

```java
[access_modifier] [static] [return_type] method_name([parameters]) {
    // Method body
    // Statements to execute
    return value; // Optional, only if return_type is not void
}
```

## Access Modifiers

### public
Accessible from anywhere.

```java
public void displayMessage() {
    System.out.println("Hello from public method");
}
```

### private
Accessible only within the same class.

```java
private void secretMethod() {
    System.out.println("This is a secret method");
}
```

### protected
Accessible within the same package and subclasses.

```java
protected void protectedMethod() {
    System.out.println("Protected method");
}
```

### default (no modifier)
Accessible only within the same package.

```java
void defaultMethod() {
    System.out.println("Default access method");
}
```

## Static Methods

Static methods belong to the class rather than any specific instance.

```java
public static int add(int a, int b) {
    return a + b;
}

// Called using class name
int result = Calculator.add(5, 3); // No need to create an instance
```

## Method Overloading

Multiple methods with the same name but different parameters.

```java
public void display(String message) {
    System.out.println(message);
}

public void display(String message, int times) {
    for (int i = 0; i < times; i++) {
        System.out.println(message);
    }
}

public void display(int number) {
    System.out.println("Number: " + number);
}

// Usage
display("Hello");
display("Hello", 3);
display(42);
```

## Method Parameters

### Simple Parameters
```java
public void greet(String name) {
    System.out.println("Hello, " + name);
}
```

### Multiple Parameters
```java
public void calculate(int a, int b, String operation) {
    switch (operation) {
        case "add":
            System.out.println(a + b);
            break;
        case "multiply":
            System.out.println(a * b);
            break;
    }
}
```

### Variable Arguments (Varargs)
```java
public void printNumbers(int... numbers) {
    for (int number : numbers) {
        System.out.println(number);
    }
}

// Usage
printNumbers(1, 2, 3, 4, 5);
printNumbers(10, 20);
```

## Return Values

### Void Methods
```java
public void sayHello() {
    System.out.println("Hello!");
    // No return statement needed
}
```

### Methods with Return Values
```java
public int add(int a, int b) {
    return a + b;
}

public String getGreeting(String name) {
    return "Hello, " + name;
}
```

## Method Call Examples

### Calling Instance Methods
```java
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
    
    public static int multiply(int a, int b) {
        return a * b;
    }
}

// Usage
Calculator calc = new Calculator();
int sum = calc.add(5, 3); // Instance method call
int product = Calculator.multiply(5, 3); // Static method call
```

## Recursive Methods

Methods that call themselves.

```java
public int factorial(int n) {
    if (n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
}

// Usage
int result = factorial(5); // Returns 120
```

## Scope and Lifetime of Variables

### Local Variables
```java
public void methodExample() {
    int localVar = 10; // Local to this method
    System.out.println(localVar);
}
// localVar is not accessible outside this method
```

### Method Parameters
```java
public void process(int param) {
    // param is a local variable
    System.out.println("Parameter value: " + param);
}
```

## Best Practices

### 1. Use Descriptive Method Names
```java
// Good: Clear and descriptive
public boolean isUserLoggedIn() {
    return loggedIn;
}

public void saveUserData() {
    // Save user data logic
}

// Less clear
public boolean check() {
    return loggedIn;
}

public void doSomething() {
    // Logic here
}
```

### 2. Keep Methods Small and Focused
```java
// Good: Single responsibility
public String formatName(String firstName, String lastName) {
    return firstName + " " + lastName;
}

public String getFormattedEmail(String username, String domain) {
    return username + "@" + domain;
}

// Less preferred: Multiple responsibilities
public void processUser(String firstName, String lastName, String username, String domain) {
    // Format name
    String fullName = firstName + " " + lastName;
    // Format email
    String email = username + "@" + domain;
    // Save to database
    // Send notification
}
```

### 3. Use Parameters Wisely
```java
// Good: Clear parameters
public double calculateArea(double length, double width) {
    return length * width;
}

// Less clear: Too many parameters
public double calculateArea(double l, double w, double h, double d, double p, double q) {
    // Complex logic
    return 0;
}
```

### 4. Avoid Side Effects
```java
// Good: Pure function (no side effects)
public int add(int a, int b) {
    return a + b;
}

// Less preferred: Side effects
public int addWithLogging(int a, int b) {
    System.out.println("Adding " + a + " and " + b);
    return a + b;
}
```

### 5. Document Your Methods
```java
/**
 * Calculates the sum of two integers.
 * 
 * @param a first number to add
 * @param b second number to add
 * @return the sum of a and b
 */
public int add(int a, int b) {
    return a + b;
}
```

## Method Overriding

When a subclass provides a specific implementation of a method that is already defined in its parent class.

```java
class Animal {
    public void makeSound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("Dog barks");
    }
}

// Usage
Animal animal = new Dog();
animal.makeSound(); // Output: Dog barks
```

## Abstract Methods

Methods declared without implementation in abstract classes.

```java
abstract class Shape {
    public abstract double calculateArea();
    
    public void displayInfo() {
        System.out.println("This is a shape");
    }
}

class Circle extends Shape {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}
```

## Final Methods

Methods that cannot be overridden by subclasses.

```java
class Parent {
    public final void display() {
        System.out.println("This method cannot be overridden");
    }
}

class Child extends Parent {
    // This would cause compilation error:
    // public void display() { } // Cannot override final method
}
```

## Method Chaining

Calling multiple methods in a single statement.

```java
public class StringBuilderExample {
    public static void main(String[] args) {
        String result = new StringBuilder()
            .append("Hello")
            .append(" ")
            .append("World")
            .toString();
            
        System.out.println(result); // Output: Hello World
    }
}
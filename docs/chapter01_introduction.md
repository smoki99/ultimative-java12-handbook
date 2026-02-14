# Chapter 1: Introduction to Java and Java 12 Features

## What is Java?

Java is a high-level, class-based, object-oriented programming language that is designed to have as few implementation dependencies as possible. It is a general-purpose programming language intended to let programmers write once, run anywhere (WORA), meaning that compiled Java code can run on all platforms that support Java without the need for recompilation.

Java was developed by Sun Microsystems (which was later acquired by Oracle Corporation) and released in 1://1995. It was designed with the philosophy of "write once, run anywhere" (WORA), which means that compiled Java code can run on all platforms that support Java without the need for recompilation.

## Key Features of Java

### 1. Platform Independence
Java achieves platform independence through the Java Virtual Machine (JVM). The JVM is a virtual machine that enables a computer to run Java programs without requiring platform-specific compilation.

### 2. Object-Oriented Programming
Java is fundamentally object-oriented, supporting concepts like:
- Encapsulation
- Inheritance
- Polymorphism
- Abstraction

### 3. Robust and Secure
Java provides strong memory management, exception handling, and security features that make it robust for enterprise applications.

### 4. Multithreaded
Java supports multithreading, allowing multiple threads to execute simultaneously within a single program.

### 5. Dynamic
Java is dynamic in nature, meaning it can be extended at runtime.

## Java 12 Features

Java 12, released in March 2019, introduced several new features and enhancements:

### 1. Switch Expressions (Preview)
Enhanced switch expressions that allow more concise and expressive code:
```java
// Before Java 12
int result = 0;
switch (day) {
    case "MONDAY":
    case "TUESDAY":
    case "WEDNESDAY":
        result = 6;
        break;
    case "THURSDAY":
        result = 7;
        break;
    default:
        result = 8;
}

// Java 12+ Switch Expressions
int result = switch (day) {
    case "MONDAY", "TUESDAY", "WEDNESDAY" -> 6;
    case "THURSDAY" -> 7;
    default -> 8;
};
```

### 2. Compact Number Formatting
New API for compact number formatting:
```java
NumberFormat formatter = NumberFormat.getCompactNumberInstance(
    Locale.US, NumberFormat.Style.SHORT);
String result = formatter.format(1000); // "1K"
```

### 3. Shenandoah GC (Experimental)
Shenandoah garbage collector for low-pause-time garbage collection.

## Setting Up Java Development Environment

### Prerequisites
- JDK 12 or higher installed
- IDE (IntelliJ IDEA, Eclipse, VS Code, etc.)
- Build tools (Maven, Gradle)

### Installation Steps
1. Download JDK 12 from Oracle website or OpenJDK
2. Install JDK and set JAVA_HOME environment variable
3. Add Java to PATH
4. Verify installation with `java -version` and `javac -version`

## Basic Java Program Structure

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

### Key Components:
- **Class Declaration**: `public class HelloWorld`
- **Main Method**: Entry point of the application
- **System.out.println()**: Output statement
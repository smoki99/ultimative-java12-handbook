# Chapter 2: Java Basics and Syntax

## Java Identifiers

Identifiers are names used to identify variables, methods, classes, packages, and interfaces in Java. They must follow these rules:
- Must start with a letter, underscore (_), or dollar sign ($)
- Cannot start with a digit
- Cannot contain spaces or special characters
- Are case-sensitive
- Cannot be Java keywords

### Valid Identifiers:
```java
int myVariable = 10;
double _privateVar = 20.5;
String $temp = "Hello";
```

### Invalid Identifiers:
```java
// int 1variable = 10; // Invalid - starts with digit
// int my-variable = 10; // Invalid - contains hyphen
// int class = 10; // Invalid - keyword
```

## Java Keywords

Java keywords are reserved words that have special meanings in the language. They cannot be used as identifiers.

### Common Java Keywords:
```java
// Control flow
if, else, for, while, do, switch, case, break, continue, return

// Data types
int, double, float, char, boolean, byte, short, long, void

// Access modifiers
public, private, protected

// Class-related
class, interface, extends, implements, abstract, final, static, synchronized, native, strictfp

// Object-related
new, this, super, instanceof

// Exception handling
try, catch, finally, throw, throws, assert

// Other
import, package, volatile, transient, const, goto
```

## Java Literals

Literals are constant values that are written directly in the source code:

### Numeric Literals:
```java
int decimal = 100;        // Decimal
int octal = 0144;         // Octal (starts with 0)
int hex = 0x64;           // Hexadecimal (starts with 0x)
long bigNumber = 1000000L; // Long literal (ends with L)
float f = 3.14F;          // Float literal (ends with F)
double d = 3.14159D;      // Double literal (ends with D)
```

### Character Literals:
```java
char ch1 = 'A';
char ch2 = '\n';          // Escape sequence
char ch3 = '\u0041';      // Unicode escape
```

### String Literals:
```java
String str1 = "Hello World";
String str2 = "Hello \"World\""; // Escape quotes
String str3 = "Line 1\nLine 2";  // Newline
```

### Boolean Literals:
```java
boolean isTrue = true;
boolean isFalse = false;
```

## Java Comments

Comments are used to document code and are ignored by the compiler:

### Single-line Comments:
```java
// This is a single-line comment
int x = 10; // This comment is after code
```

### Multi-line Comments:
```java
/*
This is a multi-line comment
It can span multiple lines
*/
int y = 20;
```

### Documentation Comments:
```java
/**
 * This is a documentation comment
 * @param name the name to greet
 * @return a greeting message
 */
public String greet(String name) {
    return "Hello, " + name;
}
```

## Java Statements

Java statements are complete units of execution:

### Expression Statements:
```java
int x = 10;        // Assignment
x = x + 5;         // Arithmetic operation
System.out.println("Hello"); // Method call
```

### Control Flow Statements:
```java
if (x > 0) {
    System.out.println("Positive");
}

for (int i = 0; i < 10; i++) {
    System.out.println(i);
}

while (x > 0) {
    x--;
}
```

## Java Blocks

Blocks are groups of statements enclosed in curly braces:

```java
public class Example {
    public static void main(String[] args) {
        // This is a block
        {
            int a = 10;
            int b = 20;
            System.out.println(a + b);
        }
        
        // Another block
        {
            String message = "Hello";
            System.out.println(message);
        }
    }
}
```

## Java Whitespace

Whitespace in Java includes:
- Spaces
- Tabs
- Newlines
- Comments

Whitespace is used to separate tokens but doesn't affect program execution:

```java
int x=10;     // Valid - no spaces
int   x   =   10;  // Also valid - multiple spaces
int x = 10;   // Standard format
```

## Java Case Sensitivity

Java is case-sensitive, meaning that identifiers with different cases are treated as different:

```java
int number = 10;
int Number = 20;
int NUMBER = 30;

// These are all different variables
System.out.println(number);  // Prints 10
System.out.println(Number);  // Prints 20
System.out.println(NUMBER);  // Prints 30
```

## Java Naming Conventions

### Class Names:
- Start with uppercase letter
- Use PascalCase
```java
public class StudentRecord { }
public class DatabaseConnection { }
```

### Method Names:
- Start with lowercase letter
- Use camelCase
```java
public void calculateTotal() { }
public void getUserName() { }
```

### Variable Names:
- Start with lowercase letter
- Use camelCase
```java
int studentAge = 20;
String userName = "John";
```

### Constants:
- All uppercase letters with underscores
```java
public static final int MAX_SIZE = 100;
public static final String DEFAULT_NAME = "Unknown";
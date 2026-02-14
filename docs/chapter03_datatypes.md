# Chapter 3: Data Types and Variables

## Java Data Types Overview

Java is a statically-typed language, which means that variables must be declared with their data types before they can be used. Java has two categories of data types:

1. **Primitive Data Types** - Built-in data types provided by Java
2. **Reference Data Types** - User-defined types (classes, interfaces, arrays)

## Primitive Data Types

### Numeric Integer Types

#### byte
- Size: 8 bits (1 byte)
- Range: -128 to 127
- Default value: 0
```java
byte b = 100;
byte minByte = -128;
byte maxByte = 127;
```

#### short
- Size: 16 bits (2 bytes)
- Range: -32,768 to 32,767
- Default value: 0
```java
short s = 1000;
short minShort = -32768;
short maxShort = 32767;
```

#### int
- Size: 32 bits (4 bytes)
- Range: -2,147,483,648 to 2,147,483,647
- Default value: 0
```java
int i = 100000;
int minInt = -2147483648;
int maxInt = 2147483647;
```

#### long
- Size: 64 bits (8 bytes)
- Range: -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807
- Default value: 0L
- Suffix: L or l (recommended: uppercase L)
```java
long l = 1000000000000L;
long bigNumber = 9223372036854775807L;
```

### Numeric Floating-Point Types

#### float
- Size: 32 bits (4 bytes)
- Range: Approximately ±3.40282347 × 10^38
- Default value: 0.0f
- Suffix: F or f (recommended: lowercase f)
```java
float f = 234.5f;
float smallFloat = 3.40282347E38F;
```

#### double
- Size: 64 bits (8 bytes)
- Range: Approximately ±1.7976931348623157 × 10^308
- Default value: 0.0d
- Suffix: D or d (optional, default is double)
```java
double d = 123.456;
double bigDouble = 1.7976931348623157E308D;
```

### Character Type

#### char
- Size: 16 bits (2 bytes)
- Range: 0 to 65,535 (Unicode characters)
- Default value: '\u0000' (null character)
- Enclosed in single quotes
```java
char ch = 'A';
char digit = '5';
char special = '@';
char unicodeChar = '\u0041'; // Unicode for 'A'
```

### Boolean Type

#### boolean
- Size: Not precisely defined (implementation-dependent)
- Values: true or false
- Default value: false
```java
boolean isJavaFun = true;
boolean isFish = false;
boolean isValid = (5 > 3); // Expression result
```

## Variable Declaration and Initialization

### Basic Syntax:
```java
// Type variableName = value;
int age = 25;
String name = "John";
double salary = 50000.50;
char grade = 'A';
boolean isEmployed = true;
```

### Multiple Variable Declaration:
```java
int x, y, z;           // Declare multiple variables
x = 10; y = 20; z = 30; // Initialize separately

int a = 5, b = 10, c = 15; // Declare and initialize together

String firstName, lastName, middleName;
firstName = "John";
lastName = "Doe";
middleName = "Smith";
```

### Constants (Final Variables):
```java
final int MAX_VALUE = 100;
final String COMPANY_NAME = "TechCorp";
final double PI = 3.14159;

// MAX_VALUE = 200; // This would cause compilation error
```

## Type Casting

### Implicit Casting (Widening)
Automatic conversion from smaller to larger data types:
```java
int intValue = 100;
long longValue = intValue;     // int to long
float floatValue = intValue;   // int to float
double doubleValue = intValue; // int to double

char charValue = 'A';
int intFromChar = charValue;   // char to int (ASCII value)
```

### Explicit Casting (Narrowing)
Manual conversion from larger to smaller data types:
```java
double doubleValue = 100.5;
int intValue = (int) doubleValue;    // double to int (truncates decimal)
float floatValue = (float) doubleValue; // double to float

int intFromChar = 65;
char charFromInt = (char) intFromChar; // int to char
```

## Type Conversion Methods

### Using Wrapper Classes:
```java
// String to numeric conversion
String strNumber = "123";
int num = Integer.parseInt(strNumber);
double d = Double.parseDouble(strNumber);

// Numeric to String conversion
int number = 456;
String str = String.valueOf(number);
String str2 = Integer.toString(number);
```

## Variable Scope

### Local Variables:
```java
public void method() {
    int localVar = 10; // Only accessible within this method
}
```

### Instance Variables:
```java
public class Student {
    String name;        // Instance variable
    int age;            // Instance variable
}
```

### Static Variables:
```java
public class Counter {
    static int count = 0; // Shared among all instances
}
```

## Best Practices for Variables

1. **Use meaningful names**:
```java
// Good
int studentAge = 20;
String userName = "John";

// Avoid
int a = 20;
String u = "John";
```

2. **Follow naming conventions**:
```java
// Class names - PascalCase
public class StudentRecord { }

// Variable names - camelCase
private String studentName;
private int studentAge;

// Constants - UPPER_CASE_WITH_UNDERSCORES
public static final int MAX_SIZE = 100;
```

3. **Initialize variables properly**:
```java
// Good practice
int count = 0;
String message = "";
boolean isActive = false;

// Avoid uninitialized variables
int uninitialized;
// Using uninitialized variable will cause compilation error
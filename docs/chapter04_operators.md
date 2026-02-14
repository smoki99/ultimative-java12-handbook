# Chapter 4: Operators and Expressions

## What are Operators?

Operators are special symbols that perform operations on variables and values. In Java, operators are used to manipulate data and variables, perform calculations, make comparisons, and control program flow.

## Types of Operators

Java supports various types of operators:

1. **Arithmetic Operators**
2. **Relational Operators**
3. **Logical Operators**
4. **Bitwise Operators**
5. **Assignment Operators**
6. **Unary Operators**
7. **Ternary Operator**
8. **Instanceof Operator**

## Arithmetic Operators

Arithmetic operators are used to perform basic mathematical operations.

### Basic Arithmetic Operators
```java
int a = 10;
int b = 5;

int sum = a + b;        // Addition: 15
int difference = a - b; // Subtraction: 5
int product = a * b;    // Multiplication: 50
int quotient = a / b;   // Division: 2
int remainder = a % b;  // Modulus (remainder): 0

// Increment and Decrement
a++;    // Post-increment: a = 11
++b;    // Pre-increment: b = 6
a--;    // Post-decrement: a = 10
--b;    // Pre-decrement: b = 5
```

### Division with Floating-Point Numbers
```java
int x = 10;
int y = 3;
double result = x / y;   // Result is 3.0 (integer division)
double preciseResult = (double) x / y; // Result is 3.333...
```

## Relational Operators

Relational operators compare two values and return a boolean result.

```java
int a = 10;
int b = 20;

boolean isEqual = (a == b);        // Equal to: false
boolean isNotEqual = (a != b);     // Not equal to: true
boolean isGreater = (a > b);       // Greater than: false
boolean isLess = (a < b);          // Less than: true
boolean isGreaterOrEqual = (a >= b); // Greater than or equal to: false
boolean isLessOrEqual = (a <= b);  // Less than or equal to: true
```

## Logical Operators

Logical operators are used to combine conditional statements.

### AND Operator (&&)
Returns true if both conditions are true.
```java
int age = 25;
boolean hasLicense = true;

if (age >= 18 && hasLicense) {
    System.out.println("Can drive");
}
// Output: Can drive
```

### OR Operator (||)
Returns true if at least one condition is true.
```java
int score = 85;
boolean isPassing = (score >= 60 || score >= 90);

if (isPassing) {
    System.out.println("Passed");
}
// Output: Passed
```

### NOT Operator (!)
Returns the opposite boolean value.
```java
boolean isTrue = true;
boolean isFalse = !isTrue; // false

int x = 5;
boolean isNotFive = !(x == 5); // false
```

## Bitwise Operators

Bitwise operators work on bits and perform bit-by-bit operations.

### AND (&)
```java
int a = 5;  // Binary: 101
int b = 3;  // Binary: 011
int result = a & b; // Binary: 001 = 1
```

### OR (|)
```java
int a = 5;  // Binary: 101
int b = 3;  // Binary: 011
int result = a | b; // Binary: 111 = 7
```

### XOR (^)
```java
int a = 5;  // Binary: 101
int b = 3;  // Binary: 011
int result = a ^ b; // Binary: 110 = 6
```

### NOT (~)
```java
int a = 5;  // Binary: 101
int result = ~a; // Binary: ...1111010 = -6 (two's complement)
```

### Left Shift (<<)
```java
int a = 5;   // Binary: 101
int result = a << 1; // Binary: 1010 = 10
```

### Right Shift (>>)
```java
int a = 10;  // Binary: 1010
int result = a >> 1; // Binary: 101 = 5
```

### Unsigned Right Shift (>>>)
```java
int a = -10; // Binary: ...11110110
int result = a >>> 2; // Binary: ...00111101 = 63
```

## Assignment Operators

Assignment operators are used to assign values to variables.

### Basic Assignment (=)
```java
int x = 10;
x = 20; // Assigns 20 to x
```

### Compound Assignment Operators
```java
int a = 10;

a += 5;   // Equivalent to: a = a + 5 (15)
a -= 3;   // Equivalent to: a = a - 3 (12)
a *= 2;   // Equivalent to: a = a * 2 (24)
a /= 4;   // Equivalent to: a = a / 4 (6)
a %= 2;   // Equivalent to: a = a % 2 (0)
```

## Unary Operators

Unary operators work with a single operand.

### Plus (+) and Minus (-)
```java
int positive = +5;   // Positive: 5
int negative = -5;   // Negative: -5
```

### Increment and Decrement
```java
int x = 5;

// Post-increment: returns value, then increments
int result1 = x++;  // result1 = 5, x = 6

// Pre-increment: increments, then returns value
int result2 = ++x;  // x = 7, result2 = 7

// Post-decrement
int result3 = x--;  // result3 = 7, x = 6

// Pre-decrement
int result4 = --x;  // x = 5, result4 = 5
```

## Ternary Operator

The ternary operator is a shorthand way to write if-else statements.

### Syntax:
```java
variable = (condition) ? value1 : value2;
```

### Examples:
```java
int age = 20;
String status = (age >= 18) ? "Adult" : "Minor";
System.out.println(status); // Output: Adult

int score = 85;
char grade = (score >= 90) ? 'A' : 
             (score >= 80) ? 'B' : 
             (score >= 70) ? 'C' : 'D';
```

## Instanceof Operator

The instanceof operator checks if an object is an instance of a specific class or interface.

```java
String str = "Hello";
Object obj = str;

if (obj instanceof String) {
    System.out.println("obj is a String");
}
// Output: obj is a String

Integer num = 100;
if (num instanceof Integer) {
    System.out.println("num is an Integer");
}
// Output: num is an Integer
```

## Operator Precedence

Operators have a specific order of precedence that determines how expressions are evaluated.

### Precedence Order (from highest to lowest):
1. **Postfix**: expr++, expr--
2. **Unary**: +, -, ++expr, --expr, ~, !
3. **Multiplicative**: *, /, %
4. **Additive**: +, -
5. **Shift**: <<, >>, >>>
6. **Relational**: <, >, <=, >=, instanceof
7. **Equality**: ==, !=
8. **Logical AND**: &
9. **Logical OR**: |
10. **Ternary**: ? :
11. **Assignment**: =, +=, -=, *=, /=, %=, &=, |=, ^=, <<=, >>=, >>>=

### Example:
```java
int result = 10 + 5 * 2;        // Result: 20 (multiplication first)
int result2 = (10 + 5) * 2;     // Result: 30 (parentheses first)
int result3 = 10 + 5 * 2 - 3;   // Result: 12 (left to right evaluation)
```

## Best Practices

### 1. Use Parentheses for Clarity
```java
// Good: Clear and readable
int result = (a + b) * c;

// Avoid: Can be confusing
int result = a + b * c;
```

### 2. Be Careful with Division by Zero
```java
int dividend = 10;
int divisor = 0;

// This will cause ArithmeticException
// int result = dividend / divisor;

// Better approach
if (divisor != 0) {
    int result = dividend / divisor;
} else {
    System.out.println("Cannot divide by zero");
}
```

### 3. Use Appropriate Data Types
```java
// For integer division, use integers
int quotient = 10 / 3;  // Result: 3

// For precise decimal results, use floating-point
double preciseQuotient = 10.0 / 3.0;  // Result: 3.333...
```

### 4. Understand Short-Circuit Evaluation
```java
int x = 5;
int y = 0;

// Short-circuit evaluation - y != 0 is not evaluated if x > 10
if (x > 10 && y != 0) {
    System.out.println("This won't execute");
}

// Both conditions are evaluated
if (x > 10 & y != 0) {
    System.out.println("This won't execute either");
}
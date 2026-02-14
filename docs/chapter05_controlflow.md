# Chapter 5: Control Flow Statements

## What are Control Flow Statements?

Control flow statements are used to control the execution flow of a program. They allow you to make decisions, repeat actions, and alter the normal sequential execution of code based on conditions or requirements.

## Types of Control Flow Statements

Java provides several types of control flow statements:

1. **Selection Statements** (if-else)
2. **Iteration Statements** (loops)
3. **Jump Statements** (break, continue, return)

## Selection Statements

### if Statement
The simplest form of selection statement that executes a block of code if a condition is true.

```java
int age = 20;

if (age >= 18) {
    System.out.println("You are an adult");
}
// Output: You are an adult
```

### if-else Statement
Executes one block of code if the condition is true, and another if it's false.

```java
int score = 75;

if (score >= 60) {
    System.out.println("Passed");
} else {
    System.out.println("Failed");
}
// Output: Passed
```

### if-else if-else Statement
Allows for multiple conditions to be checked in sequence.

```java
int grade = 85;

if (grade >= 90) {
    System.out.println("A Grade");
} else if (grade >= 80) {
    System.out.println("B Grade");
} else if (grade >= 70) {
    System.out.println("C Grade");
} else {
    System.out.println("D Grade");
}
// Output: B Grade
```

### Nested if Statements
Using if statements inside other if statements.

```java
int age = 25;
boolean hasLicense = true;

if (age >= 18) {
    if (hasLicense) {
        System.out.println("Can drive legally");
    } else {
        System.out.println("Need a license to drive");
    }
} else {
    System.out.println("Too young to drive");
}
// Output: Can drive legally
```

## Iteration Statements (Loops)

### for Loop
Used when you know the number of iterations in advance.

```java
// Basic for loop
for (int i = 0; i < 5; i++) {
    System.out.println("Iteration: " + i);
}
// Output:
// Iteration: 0
// Iteration: 1
// Iteration: 2
// Iteration: 3
// Iteration: 4

// For loop with arrays
int[] numbers = {1, 2, 3, 4, 5};
for (int i = 0; i < numbers.length; i++) {
    System.out.println("Number: " + numbers[i]);
}
```

### Enhanced for Loop (for-each)
Simpler way to iterate through arrays or collections.

```java
int[] numbers = {10, 20, 30, 40, 50};

// For each loop
for (int number : numbers) {
    System.out.println("Number: " + number);
}
// Output:
// Number: 10
// Number: 20
// Number: 30
// Number: 40
// Number: 50
```

### while Loop
Executes as long as a condition is true.

```java
int count = 0;

while (count < 5) {
    System.out.println("Count: " + count);
    count++;
}
// Output:
// Count: 0
// Count: 1
// Count: 2
// Count: 3
// Count: 4
```

### do-while Loop
Executes at least once, then continues while the condition is true.

```java
int count = 0;

do {
    System.out.println("Count: " + count);
    count++;
} while (count < 5);
// Output:
// Count: 0
// Count: 1
// Count: 2
// Count: 3
// Count: 4
```

## Jump Statements

### break Statement
Exits from a loop or switch statement immediately.

```java
// Break in for loop
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;
    }
    System.out.println("Number: " + i);
}
// Output:
// Number: 0
// Number: 1
// Number: 2
// Number: 3
// Number: 4

// Break in switch statement
int day = 3;
switch (day) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    default:
        System.out.println("Other day");
}
// Output: Wednesday
```

### continue Statement
Skips the current iteration of a loop and continues with the next iteration.

```java
// Continue in for loop
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) {
        continue;
    }
    System.out.println("Odd number: " + i);
}
// Output:
// Odd number: 1
// Odd number: 3
// Odd number: 5
// Odd number: 7
// Odd number: 9
```

### return Statement
Exits a method and optionally returns a value.

```java
public static int add(int a, int b) {
    if (a < 0 || b < 0) {
        return -1; // Return early
    }
    return a + b;
}

// Usage
int result = add(5, 3);  // Returns 8
int invalidResult = add(-1, 3);  // Returns -1
```

## Switch Statement

The switch statement is used to select one of many code blocks to execute.

```java
int dayOfWeek = 3;

switch (dayOfWeek) {
    case 1:
        System.out.println("Monday");
        break;
    case 2:
        System.out.println("Tuesday");
        break;
    case 3:
        System.out.println("Wednesday");
        break;
    case 4:
        System.out.println("Thursday");
        break;
    case 5:
        System.out.println("Friday");
        break;
    case 6:
        System.out.println("Saturday");
        break;
    case 7:
        System.out.println("Sunday");
        break;
    default:
        System.out.println("Invalid day");
}
// Output: Wednesday
```

### Switch with Fall-through
```java
int grade = 'B';

switch (grade) {
    case 'A':
        System.out.println("Excellent");
    case 'B':
        System.out.println("Good");
    case 'C':
        System.out.println("Average");
        break;
    default:
        System.out.println("Invalid grade");
}
// Output:
// Good
// Average
```

### Switch with String (Java 7+)
```java
String day = "Monday";

switch (day) {
    case "Monday":
        System.out.println("Start of the week");
        break;
    case "Friday":
        System.out.println("End of the week");
        break;
    default:
        System.out.println("Midweek");
}
// Output: Start of the week
```

## Loop Control with Labels

Labels can be used to control loops more precisely.

```java
outerLoop: for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i == 1 && j == 1) {
            break outerLoop; // Breaks out of the outer loop
        }
        System.out.println("i: " + i + ", j: " + j);
    }
}
// Output:
// i: 0, j: 0
// i: 0, j: 1
// i: 0, j: 2
// i: 1, j: 0
```

## Best Practices

### 1. Use Braces Consistently
```java
// Good: Always use braces
if (condition) {
    doSomething();
}

// Avoid: Inconsistent use of braces
if (condition)
    doSomething();
    doSomethingElse(); // This always executes
```

### 2. Prefer Enhanced for Loops When Possible
```java
// Good: More readable
for (String item : items) {
    System.out.println(item);
}

// Less preferred: Traditional for loop
for (int i = 0; i < items.length; i++) {
    System.out.println(items[i]);
}
```

### 3. Use Early Returns to Simplify Logic
```java
// Good: Early return reduces nesting
public boolean isValid(int value) {
    if (value < 0) {
        return false;
    }
    if (value > 100) {
        return false;
    }
    return true;
}

// Less preferred: Deep nesting
public boolean isValid(int value) {
    if (value >= 0) {
        if (value <= 100) {
            return true;
        }
    }
    return false;
}
```

### 4. Avoid Infinite Loops
```java
// Good: Ensure loop termination
int count = 0;
while (count < 10) {
    System.out.println(count);
    count++; // Important: increment to prevent infinite loop
}

// Bad: Infinite loop
int count = 0;
while (count < 10) {
    System.out.println(count);
    // Missing increment - this would be an infinite loop
}
```

### 5. Use Meaningful Loop Variables
```java
// Good: Descriptive variable names
for (int studentIndex = 0; studentIndex < students.length; studentIndex++) {
    System.out.println(students[studentIndex]);
}

// Less clear
for (int i = 0; i < students.length; i++) {
    System.out.println(students[i]);
}
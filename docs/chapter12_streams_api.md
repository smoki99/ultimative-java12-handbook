# Chapter 12: Java Streams API

## Introduction to Streams

The Java Streams API, introduced in Java 8, provides a powerful and elegant way to process collections of data. It allows developers to perform functional-style operations on streams of elements, such as filtering, mapping, sorting, and aggregating.

### What are Streams?

Streams in Java are sequences of elements that support aggregate operations. Unlike collections, which store data, streams are not data structures themselves - they are a way to process data from sources like collections, arrays, or I/O channels.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamIntroduction {
    public static void main(String[] args) {
        List<String> fruits = Arrays.asList("Apple", "Banana", "Orange", "Grape");
        
        // Using streams to process data
        List<String> upperCaseFruits = fruits.stream()
                                            .map(String::toUpperCase)
                                            .collect(Collectors.toList());
        
        System.out.println("Original: " + fruits);
        System.out.println("Upper case: " + upperCaseFruits);
    }
}
```

## Stream Fundamentals

### Creating Streams

```java
import java.util.*;
import java.util.stream.Stream;

public class StreamCreation {
    public static void main(String[] args) {
        // 1. From Collection
        List<String> list = Arrays.asList("A", "B", "C");
        Stream<String> stream1 = list.stream();
        
        // 2. From Array
        String[] array = {"X", "Y", "Z"};
        Stream<String> stream2 = Arrays.stream(array);
        
        // 3. From Values
        Stream<String> stream3 = Stream.of("One", "Two", "Three");
        
        // 4. Empty Stream
        Stream<String> stream4 = Stream.empty();
        
        // 5. From IntStream, LongStream, DoubleStream
        IntStream intStream = IntStream.range(1, 6);
        LongStream longStream = LongStream.rangeClosed(1L, 5L);
        DoubleStream doubleStream = DoubleStream.of(1.0, 2.0, 3.0);
        
        // 6. From Iterator
        Stream<Integer> stream5 = Stream.iterate(0, n -> n + 2)
                                       .limit(10);
        
        // 7. From Generator
        Stream<String> stream6 = Stream.generate(() -> "Hello")
                                     .limit(5);
    }
}
```

### Stream Operations

Stream operations are divided into two categories:

1. **Intermediate Operations** - Return a new stream and can be chained together
2. **Terminal Operations** - Return a result or void, and terminate the stream pipeline

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamOperations {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        
        // Intermediate operations (lazy)
        Stream<Integer> intermediate = numbers.stream()
                                             .filter(n -> n % 2 == 0)  // Keep even numbers
                                             .map(n -> n * 2);        // Double them
        
        // Terminal operation (triggers execution)
        List<Integer> result = intermediate.collect(Collectors.toList());
        
        System.out.println("Result: " + result); // [4, 8, 12, 16, 20]
    }
}
```

## Intermediate Operations

### Filter Operation

Filter operations are used to select elements based on a predicate.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamFilter {
    public static void main(String[] args) {
        List<String> fruits = Arrays.asList("Apple", "Banana", "Orange", "Grape", "Kiwi");
        
        // Filter strings with length > 5
        List<String> longFruits = fruits.stream()
                                       .filter(fruit -> fruit.length() > 5)
                                       .collect(Collectors.toList());
        
        System.out.println("Long fruits: " + longFruits);
        
        // Multiple filters
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        List<Integer> evenGreaterThanFive = numbers.stream()
                                                  .filter(n -> n % 2 == 0)
                                                  .filter(n -> n > 5)
                                                  .collect(Collectors.toList());
        
        System.out.println("Even numbers > 5: " + evenGreaterThanFive);
    }
}
```

### Map Operation

Map operations transform each element of the stream into another form.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamMap {
    public static void main(String[] args) {
        List<String> fruits = Arrays.asList("Apple", "Banana", "Orange");
        
        // Transform to uppercase
        List<String> upperCase = fruits.stream()
                                      .map(String::toUpperCase)
                                      .collect(Collectors.toList());
        
        System.out.println("Upper case: " + upperCase);
        
        // Transform to lengths
        List<Integer> lengths = fruits.stream()
                                     .map(String::length)
                                     .collect(Collectors.toList());
        
        System.out.println("Lengths: " + lengths);
        
        // Nested operations - convert to list of objects
        List<Person> people = Arrays.asList(
            new Person("Alice", 30),
            new Person("Bob", 25),
            new Person("Charlie", 35)
        );
        
        List<String> personNames = people.stream()
                                        .map(Person::getName)
                                        .collect(Collectors.toList());
        
        System.out.println("Person names: " + personNames);
    }
}

class Person {
    private String name;
    private int age;
    
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public String getName() { return name; }
    public int getAge() { return age; }
}
```

### FlatMap Operation

FlatMap is used to flatten nested structures by converting each element into a stream and then flattening all streams into one.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamFlatMap {
    public static void main(String[] args) {
        List<List<String>> nestedLists = Arrays.asList(
            Arrays.asList("A", "B"),
            Arrays.asList("C", "D"),
            Arrays.asList("E", "F")
        );
        
        // Flatten nested lists
        List<String> flattened = nestedLists.stream()
                                           .flatMap(List::stream)
                                           .collect(Collectors.toList());
        
        System.out.println("Flattened: " + flattened);
        
        // String to character stream
        List<String> words = Arrays.asList("Hello", "World");
        List<Character> characters = words.stream()
                                         .flatMap(word -> word.chars().mapToObj(c -> (char) c))
                                         .collect(Collectors.toList());
        
        System.out.println("Characters: " + characters);
    }
}
```

### Sort Operation

Sort operations arrange elements in a specific order.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamSort {
    public static void main(String[] args) {
        List<String> fruits = Arrays.asList("Orange", "Apple", "Banana", "Grape");
        
        // Natural ordering (ascending)
        List<String> sortedAsc = fruits.stream()
                                      .sorted()
                                      .collect(Collectors.toList());
        
        System.out.println("Sorted ascending: " + sortedAsc);
        
        // Reverse ordering
        List<String> sortedDesc = fruits.stream()
                                       .sorted(Comparator.reverseOrder())
                                       .collect(Collectors.toList());
        
        System.out.println("Sorted descending: " + sortedDesc);
        
        // Custom sorting
        List<Person> people = Arrays.asList(
            new Person("Alice", 30),
            new Person("Bob", 25),
            new Person("Charlie", 35)
        );
        
        List<Person> sortedByAge = people.stream()
                                        .sorted(Comparator.comparing(Person::getAge))
                                        .collect(Collectors.toList());
        
        System.out.println("Sorted by age: " + sortedByAge);
    }
}
```

### Limit and Skip Operations

Limit and skip operations control the number of elements processed.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamLimitSkip {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        
        // Limit to first 5 elements
        List<Integer> limited = numbers.stream()
                                      .limit(5)
                                      .collect(Collectors.toList());
        
        System.out.println("Limited to 5: " + limited);
        
        // Skip first 3 elements
        List<Integer> skipped = numbers.stream()
                                      .skip(3)
                                      .collect(Collectors.toList());
        
        System.out.println("Skipped first 3: " + skipped);
        
        // Combination of limit and skip
        List<Integer> result = numbers.stream()
                                     .skip(2)
                                     .limit(5)
                                     .collect(Collectors.toList());
        
        System.out.println("Skip 2, limit 5: " + result);
    }
}
```

## Terminal Operations

### Collect Operation

Collect is the most commonly used terminal operation that gathers elements into a collection.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamCollect {
    public static void main(String[] args) {
        List<String> fruits = Arrays.asList("Apple", "Banana", "Orange", "Grape");
        
        // Collect to List
        List<String> list = fruits.stream()
                                 .collect(Collectors.toList());
        
        // Collect to Set (removes duplicates)
        Set<String> set = fruits.stream()
                               .collect(Collectors.toSet());
        
        // Collect to specific type of collection
        ArrayList<String> arrayList = fruits.stream()
                                          .collect(Collectors.toCollection(ArrayList::new));
        
        // Join elements
        String joined = fruits.stream()
                             .collect(Collectors.joining(", "));
        
        System.out.println("Joined: " + joined);
        
        // Group by operation
        List<Person> people = Arrays.asList(
            new Person("Alice", 30),
            new Person("Bob", 25),
            new Person("Charlie", 30)
        );
        
        Map<Integer, List<Person>> groupedByAge = people.stream()
                                                       .collect(Collectors.groupingBy(Person::getAge));
        
        System.out.println("Grouped by age: " + groupedByAge);
    }
}
```

### ForEach Operation

ForEach is used to iterate over elements.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamForEach {
    public static void main(String[] args) {
        List<String> fruits = Arrays.asList("Apple", "Banana", "Orange");
        
        // Simple forEach
        System.out.println("Simple forEach:");
        fruits.stream().forEach(System.out::println);
        
        // With lambda
        System.out.println("\nWith lambda:");
        fruits.stream().forEach(fruit -> System.out.println("Fruit: " + fruit));
        
        // ForEach with index (requires manual tracking)
        AtomicInteger index = new AtomicInteger(0);
        System.out.println("\nWith index:");
        fruits.stream().forEach(fruit -> {
            System.out.println(index.getAndIncrement() + ": " + fruit);
        });
    }
}
```

### Reduce Operation

Reduce operations combine elements into a single result.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamReduce {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        
        // Sum all numbers
        Optional<Integer> sum = numbers.stream()
                                      .reduce(Integer::sum);
        
        if (sum.isPresent()) {
            System.out.println("Sum: " + sum.get());
        }
        
        // With initial value
        int sumWithInit = numbers.stream()
                                .reduce(0, Integer::sum);
        
        System.out.println("Sum with initial: " + sumWithInit);
        
        // Product of all numbers
        Optional<Integer> product = numbers.stream()
                                          .reduce((a, b) -> a * b);
        
        if (product.isPresent()) {
            System.out.println("Product: " + product.get());
        }
        
        // Maximum value
        Optional<Integer> max = numbers.stream()
                                      .reduce(Integer::max);
        
        if (max.isPresent()) {
            System.out.println("Maximum: " + max.get());
        }
    }
}
```

### Match Operations

Match operations check if elements satisfy a predicate.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamMatch {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        
        // All match
        boolean allEven = numbers.stream()
                                .allMatch(n -> n % 2 == 0);
        
        System.out.println("All even: " + allEven);
        
        // Any match
        boolean anyEven = numbers.stream()
                                .anyMatch(n -> n % 2 == 0);
        
        System.out.println("Any even: " + anyEven);
        
        // None match
        boolean noneNegative = numbers.stream()
                                     .noneMatch(n -> n < 0);
        
        System.out.println("None negative: " + noneNegative);
        
        // Find first (returns Optional)
        Optional<Integer> firstEven = numbers.stream()
                                            .filter(n -> n % 2 == 0)
                                            .findFirst();
        
        if (firstEven.isPresent()) {
            System.out.println("First even: " + firstEven.get());
        }
    }
}
```

## Advanced Stream Features

### Distinct Operation

Distinct removes duplicate elements from the stream.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamDistinct {
    public static void main(String[] args) {
        List<String> fruits = Arrays.asList("Apple", "Banana", "Orange", "Apple", "Grape", "Banana");
        
        // Remove duplicates
        List<String> uniqueFruits = fruits.stream()
                                         .distinct()
                                         .collect(Collectors.toList());
        
        System.out.println("Unique fruits: " + uniqueFruits);
        
        // Distinct by property
        List<Person> people = Arrays.asList(
            new Person("Alice", 30),
            new Person("Bob", 25),
            new Person("Charlie", 30) // Same age as Alice
        );
        
        // Distinct by age
        List<Person> distinctByAge = people.stream()
                                          .distinct()
                                          .collect(Collectors.toList());
        
        System.out.println("Distinct people: " + distinctByAge);
    }
}
```

### Peek Operation

Peek is used for debugging and inspecting elements during stream processing.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamPeek {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        
        // Using peek for debugging
        List<Integer> result = numbers.stream()
                                     .peek(n -> System.out.println("Processing: " + n))
                                     .filter(n -> n % 2 == 0)
                                     .peek(n -> System.out.println("Filtered: " + n))
                                     .map(n -> n * 2)
                                     .peek(n -> System.out.println("Mapped: " + n))
                                     .collect(Collectors.toList());
        
        System.out.println("Final result: " + result);
    }
}
```

### Parallel Streams

Parallel streams enable parallel processing of data for better performance with large datasets.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamParallel {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        
        // Sequential stream
        long startTime = System.currentTimeMillis();
        int sumSequential = numbers.stream()
                                  .mapToInt(Integer::intValue)
                                  .sum();
        long sequentialTime = System.currentTimeMillis() - startTime;
        
        // Parallel stream
        startTime = System.currentTimeMillis();
        int sumParallel = numbers.parallelStream()
                               .mapToInt(Integer::intValue)
                               .sum();
        long parallelTime = System.currentTimeMillis() - startTime;
        
        System.out.println("Sequential sum: " + sumSequential + " (Time: " + sequentialTime + "ms)");
        System.out.println("Parallel sum: " + sumParallel + " (Time: " + parallelTime + "ms)");
        
        // Performance test with large dataset
        List<Integer> largeNumbers = IntStream.range(1, 1000000)
                                            .boxed()
                                            .collect(Collectors.toList());
        
        startTime = System.currentTimeMillis();
        int largeSumSequential = largeNumbers.stream()
                                            .mapToInt(Integer::intValue)
                                            .sum();
        long largeSequentialTime = System.currentTimeMillis() - startTime;
        
        startTime = System.currentTimeMillis();
        int largeSumParallel = largeNumbers.parallelStream()
                                         .mapToInt(Integer::intValue)
                                         .sum();
        long largeParallelTime = System.currentTimeMillis() - startTime;
        
        System.out.println("\nLarge dataset:");
        System.out.println("Sequential: " + largeSumSequential + " (Time: " + largeSequentialTime + "ms)");
        System.out.println("Parallel: " + largeSumParallel + " (Time: " + largeParallelTime + "ms)");
    }
}
```

### Stream Collectors

Advanced collectors for complex aggregations.

```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamCollectors {
    public static void main(String[] args) {
        List<Person> people = Arrays.asList(
            new Person("Alice", 30),
            new Person("Bob", 25),
            new Person("Charlie", 35),
            new Person("David", 25)
        );
        
        // Partitioning
        Map<Boolean, List<Person>> partitioned = people.stream()
                                                       .collect(Collectors.partitioningBy(person -> person.getAge() > 30));
        
        System.out.println("Partitioned by age > 30:");
        System.out.println("Over 30: " + partitioned.get(true));
        System.out.println("Under or equal to 30: " + partitioned.get(false));
        
        // Grouping by multiple attributes
        Map<Integer, Map<String, List<Person>>> groupedByAgeAndName = people.stream()
                                                                           .collect(Collectors.groupingBy(
                                                                               Person::getAge,
                                                                               Collectors.groupingBy(person -> 
                                                                                   person.getName().substring(0, 1))
                                                                           ));
        
        System.out.println("Grouped by age and first letter: " + groupedByAgeAndName);
        
        // Joining with custom separator
        String namesJoined = people.stream()
                                  .map(Person::getName)
                                  .collect(Collectors
# Chapter 11: Java Collections Framework

## Introduction to Collections

The Java Collections Framework (JCF) is a unified architecture for representing and manipulating collections. It provides a set of interfaces, implementations, and algorithms that allow developers to work with groups of objects efficiently.

### What are Collections?

Collections in Java are objects that can hold multiple elements of the same or different types. They provide a way to store, retrieve, manipulate, and operate on data collections.

```java
import java.util.*;

public class CollectionIntroduction {
    public static void main(String[] args) {
        // Example of a collection - ArrayList
        List<String> fruits = new ArrayList<>();
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Orange");
        
        System.out.println("Fruits: " + fruits);
        System.out.println("Size: " + fruits.size());
    }
}
```

## Collections Framework Overview

### Core Interfaces

The JCF is built around several core interfaces that define the behavior of different types of collections:

1. **Collection** - The root interface for all collections
2. **List** - Ordered collection with indexed access
3. **Set** - Collection that cannot contain duplicate elements
4. **Map** - Associates keys with values

```
Collection
├── List
│   ├── ArrayList
│   ├── LinkedList
│   └── Vector
├── Set
│   ├── HashSet
│   ├── LinkedHashSet
│   └── TreeSet
└── Queue
    ├── PriorityQueue
    └── Deque
        └── ArrayDeque

Map
├── HashMap
├── LinkedHashMap
├── TreeMap
└── Hashtable
```

## List Interface and Implementations

### ArrayList

ArrayList is a resizable array implementation that provides fast random access.

```java
import java.util.*;

public class ArrayListExample {
    public static void main(String[] args) {
        // Creating an ArrayList
        List<String> fruits = new ArrayList<>();
        
        // Adding elements
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Orange");
        fruits.add(1, "Grape"); // Insert at specific index
        
        System.out.println("Fruits: " + fruits);
        System.out.println("Size: " + fruits.size());
        
        // Accessing elements
        String firstFruit = fruits.get(0);
        System.out.println("First fruit: " + firstFruit);
        
        // Modifying elements
        fruits.set(0, "Mango");
        System.out.println("After modification: " + fruits);
        
        // Removing elements
        fruits.remove(1); // Remove by index
        fruits.remove("Orange"); // Remove by value
        
        // Iteration
        for (String fruit : fruits) {
            System.out.println(fruit);
        }
    }
}
```

### LinkedList

LinkedList implements both List and Deque interfaces using a doubly-linked list structure.

```java
import java.util.*;

public class LinkedListExample {
    public static void main(String[] args) {
        // Creating a LinkedList
        List<String> tasks = new LinkedList<>();
        
        // Adding elements
        tasks.add("Task 1");
        tasks.add("Task 2");
        tasks.addFirst("Task 0"); // Add to beginning
        tasks.addLast("Task 3");   // Add to end
        
        System.out.println("Tasks: " + tasks);
        
        // Accessing elements (slower than ArrayList for random access)
        String firstTask = tasks.getFirst();
        String lastTask = tasks.getLast();
        System.out.println("First task: " + firstTask);
        System.out.println("Last task: " + lastTask);
        
        // Removing elements
        tasks.removeFirst(); // Remove from beginning
        tasks.removeLast();  // Remove from end
        
        // Deque operations
        tasks.offerFirst("New Task"); // Add to front
        tasks.offerLast("Another Task"); // Add to back
    }
}
```

## Set Interface and Implementations

### HashSet

HashSet is backed by a hash table and provides fast performance for basic operations.

```java
import java.util.*;

public class HashSetExample {
    public static void main(String[] args) {
        // Creating a HashSet
        Set<String> uniqueFruits = new HashSet<>();
        
        // Adding elements (duplicates are automatically removed)
        uniqueFruits.add("Apple");
        uniqueFruits.add("Banana");
        uniqueFruits.add("Orange");
        uniqueFruits.add("Apple"); // Duplicate - will be ignored
        
        System.out.println("Unique fruits: " + uniqueFruits);
        System.out.println("Size: " + uniqueFruits.size());
        
        // Checking if element exists
        boolean hasBanana = uniqueFruits.contains("Banana");
        System.out.println("Has banana: " + hasBanana);
        
        // Removing elements
        uniqueFruits.remove("Orange");
        
        // Iteration
        for (String fruit : uniqueFruits) {
            System.out.println(fruit);
        }
    }
}
```

### TreeSet

TreeSet is a sorted Set implementation based on a tree structure.

```java
import java.util.*;

public class TreeSetExample {
    public static void main(String[] args) {
        // Creating a TreeSet (automatically sorted)
        Set<Integer> numbers = new TreeSet<>();
        
        numbers.add(5);
        numbers.add(2);
        numbers.add(8);
        numbers.add(1);
        numbers.add(3);
        
        System.out.println("Numbers in sorted order: " + numbers);
        
        // TreeSet operations
        Integer first = numbers.first(); // Smallest element
        Integer last = numbers.last();   // Largest element
        System.out.println("First: " + first + ", Last: " + last);
        
        // Subsets
        SortedSet<Integer> subset = numbers.headSet(5); // Elements less than 5
        System.out.println("Subset (less than 5): " + subset);
        
        // Iteration (in sorted order)
        for (Integer number : numbers) {
            System.out.println(number);
        }
    }
}
```

## Map Interface and Implementations

### HashMap

HashMap is the most commonly used Map implementation that provides fast performance.

```java
import java.util.*;

public class HashMapExample {
    public static void main(String[] args) {
        // Creating a HashMap
        Map<String, Integer> studentGrades = new HashMap<>();
        
        // Adding key-value pairs
        studentGrades.put("Alice", 85);
        studentGrades.put("Bob", 92);
        studentGrades.put("Charlie", 78);
        studentGrades.put("Alice", 90); // Updates existing key
        
        System.out.println("Student grades: " + studentGrades);
        
        // Accessing values
        Integer aliceGrade = studentGrades.get("Alice");
        System.out.println("Alice's grade: " + aliceGrade);
        
        // Checking if key exists
        boolean hasCharlie = studentGrades.containsKey("Charlie");
        System.out.println("Has Charlie: " + hasCharlie);
        
        // Getting all keys and values
        Set<String> keys = studentGrades.keySet();
        Collection<Integer> values = studentGrades.values();
        
        System.out.println("Keys: " + keys);
        System.out.println("Values: " + values);
        
        // Iteration
        for (Map.Entry<String, Integer> entry : studentGrades.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }
    }
}
```

### TreeMap

TreeMap is a sorted Map implementation based on a red-black tree.

```java
import java.util.*;

public class TreeMapExample {
    public static void main(String[] args) {
        // Creating a TreeMap (keys are sorted)
        Map<String, String> phoneBook = new TreeMap<>();
        
        phoneBook.put("Smith", "555-1234");
        phoneBook.put("Johnson", "555-5678");
        phoneBook.put("Williams", "555-9012");
        phoneBook.put("Brown", "555-3456");
        
        System.out.println("Phone book (sorted by name): " + phoneBook);
        
        // Getting a range of entries
        Map<String, String> subMap = phoneBook.headMap("Johnson"); // Entries before Johnson
        System.out.println("Sub map: " + subMap);
        
        // Iteration (in sorted order)
        for (String name : phoneBook.keySet()) {
            System.out.println(name + ": " + phoneBook.get(name));
        }
    }
}
```

## Queue Interface and Implementations

### PriorityQueue

PriorityQueue is an unbounded queue based on a priority heap.

```java
import java.util.*;

public class PriorityQueueExample {
    public static void main(String[] args) {
        // Creating a PriorityQueue
        Queue<Integer> priorityQueue = new PriorityQueue<>();
        
        // Adding elements
        priorityQueue.offer(10);
        priorityQueue.offer(5);
        priorityQueue.offer(20);
        priorityQueue.offer(3);
        
        System.out.println("Priority queue: " + priorityQueue);
        
        // Polling (removes and returns the head element)
        while (!priorityQueue.isEmpty()) {
            System.out.println("Polling: " + priorityQueue.poll());
        }
        
        // Custom priority with comparator
        Queue<String> customQueue = new PriorityQueue<>(Comparator.reverseOrder());
        customQueue.offer("Apple");
        customQueue.offer("Banana");
        customQueue.offer("Orange");
        
        System.out.println("Reverse order: " + customQueue);
    }
}
```

### Deque (Double Ended Queue)

Deque provides operations for adding and removing elements from both ends.

```java
import java.util.*;

public class DequeExample {
    public static void main(String[] args) {
        // Creating a Deque
        Deque<String> deque = new ArrayDeque<>();
        
        // Adding elements to both ends
        deque.offerFirst("First");
        deque.offerLast("Last");
        deque.push("Pushed"); // Add to front
        
        System.out.println("Deque: " + deque);
        
        // Removing elements from both ends
        String first = deque.pollFirst();  // Remove from front
        String last = deque.pollLast();    // Remove from back
        String popped = deque.pop();       // Remove from front
        
        System.out.println("Removed first: " + first);
        System.out.println("Removed last: " + last);
        System.out.println("Removed popped: " + popped);
        
        // Peek operations
        System.out.println("First element: " + deque.peekFirst());
        System.out.println("Last element: " + deque.peekLast());
    }
}
```

## Common Collection Operations

### Iteration Methods

```java
import java.util.*;

public class CollectionIteration {
    public static void main(String[] args) {
        List<String> fruits = Arrays.asList("Apple", "Banana", "Orange", "Grape");
        
        // 1. Traditional for loop
        System.out.println("Traditional for loop:");
        for (int i = 0; i < fruits.size(); i++) {
            System.out.println(fruits.get(i));
        }
        
        // 2. Enhanced for loop (for-each)
        System.out.println("\nEnhanced for loop:");
        for (String fruit : fruits) {
            System.out.println(fruit);
        }
        
        // 3. Iterator
        System.out.println("\nIterator:");
        Iterator<String> iterator = fruits.iterator();
        while (iterator.hasNext()) {
            String fruit = iterator.next();
            System.out.println(fruit);
        }
        
        // 4. Java 8 Streams
        System.out.println("\nStream forEach:");
        fruits.stream().forEach(System.out::println);
        
        // 5. Method reference with foreach
        System.out.println("\nMethod reference:");
        fruits.forEach(System.out::println);
    }
}
```

### Sorting Collections

```java
import java.util.*;

public class CollectionSorting {
    public static void main(String[] args) {
        List<String> fruits = new ArrayList<>();
        fruits.add("Orange");
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Grape");
        
        System.out.println("Before sorting: " + fruits);
        
        // Sort using Collections.sort()
        Collections.sort(fruits);
        System.out.println("After sorting: " + fruits);
        
        // Sort with custom comparator
        List<Integer> numbers = Arrays.asList(5, 2, 8, 1, 9);
        Collections.sort(numbers, Collections.reverseOrder());
        System.out.println("Reverse sorted: " + numbers);
        
        // Custom sorting for objects
        List<Person> people = new ArrayList<>();
        people.add(new Person("Alice", 30));
        people.add(new Person("Bob", 25));
        people.add(new Person("Charlie", 35));
        
        // Sort by age
        Collections.sort(people, Comparator.comparingInt(Person::getAge));
        System.out.println("Sorted by age: " + people);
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
    
    @Override
    public String toString() {
        return name + "(" + age + ")";
    }
}
```

### Utility Methods

```java
import java.util.*;

public class CollectionUtilities {
    public static void main(String[] args) {
        List<String> list1 = Arrays.asList("A", "B", "C");
        List<String> list2 = Arrays.asList("D", "E", "F");
        
        // Combining collections
        List<String> combined = new ArrayList<>();
        combined.addAll(list1);
        combined.addAll(list2);
        System.out.println("Combined: " + combined);
        
        // Converting array to list
        String[] array = {"One", "Two", "Three"};
        List<String> arrayList = Arrays.asList(array);
        System.out.println("Array as list: " + arrayList);
        
        // Checking if collections contain elements
        Set<String> set = new HashSet<>(Arrays.asList("A", "B", "C"));
        System.out.println("Contains 'A': " + set.contains("A"));
        System.out.println("Is empty: " + set.isEmpty());
        
        // Finding max and min
        List<Integer> numbers = Arrays.asList(1, 5, 3, 9, 2);
        System.out.println("Max: " + Collections.max(numbers));
        System.out.println("Min: " + Collections.min(numbers));
    }
}
```

## Performance Characteristics

### Time Complexities

| Operation | ArrayList | LinkedList | HashSet | HashMap | TreeSet | TreeMap |
|-----------|-----------|------------|---------|---------|---------|---------|
| Add | O(1) amortized | O(1) | O(1) avg | O(1) avg | O(log n) | O(log n) |
| Remove | O(n) | O(1) | O(1) avg | O(1) avg | O(log n) | O(log n) |
| Search | O(n) | O(n) | O(1) avg | O(1) avg | O(log n) | O(log n) |
| Iterator | O(n) | O(n) | O(n) | O(n) | O(n) | O(n) |

### Choosing the Right Collection

```java
import java.util.*;

public class CollectionChoice {
    
    // Use ArrayList when you need fast random access and frequent reads
    public static void useArrayList() {
        List<String> list = new ArrayList<>();
        // Fast get(index), set(index, value)
        // Slow insert/remove in middle
    }
    
    // Use LinkedList when you need frequent insertions/deletions at both ends
    public static void useLinkedList() {
        Deque<String> deque = new LinkedList<>();
        // Fast add/remove from both ends
        // Slow random access
    }
    
    // Use HashSet for fast lookups and when duplicates are not allowed
    public static void useHashSet() {
        Set<String> set = new HashSet<>();
        // Fast add, remove, contains operations
        // No ordering guarantee
    }
    
    // Use TreeSet for sorted data without duplicates
    public static void useTreeSet() {
        Set<String> sortedSet = new TreeSet<>();
        // Sorted data with O(log n) operations
        // Slower than HashSet but provides ordering
    }
    
    // Use HashMap for key-value pairs with fast lookups
    public static void useHashMap() {
        Map<String, Integer> map = new HashMap<>();
        // Fast get, put, remove by key
        // No ordering guarantee
    }
    
    // Use TreeMap for sorted key-value pairs
    public static void useTreeMap() {
        Map<String, Integer> sortedMap = new TreeMap<>();
        // Sorted by keys with O(log n) operations
        // Slower than HashMap but provides ordering
    }
}
```

## Advanced Collection Features

### Immutable Collections (Java 9+)

```java
import java.util.*;

public class ImmutableCollections {
    public static void main(String[] args) {
        // Creating immutable collections
        List<String> immutableList = List.of("A", "B", "C");
        Set<String> immutableSet = Set.of("X", "Y", "Z");
        Map<String, Integer> immutableMap = Map.of("One", 1, "Two", 2);
        
        // These collections cannot be modified
        // immutableList.add("D"); // Will throw UnsupportedOperationException
        
        System.out.println("Immutable list: " + immutableList);
        System.out.println("Immutable set: " + immutableSet);
        System.out.println("Immutable map: " + immutableMap);
    }
}
```

### Collections with Custom Comparators

```java
import java.util.*;

public class CustomComparators {
    public static void main(String[] args) {
        List<Person> people = new ArrayList<>();
        people.add(new Person("Alice", 30));
        people.add(new Person("Bob", 25));
        people.add(new Person("Charlie", 35));
        
        // Sort by name
        Collections.sort(people, Comparator.comparing(Person::getName));
        System.out.println("Sorted by name: " + people);
        
        // Sort by age (descending)
        Collections.sort(people, Comparator.comparingInt(Person::getAge).reversed());
        System.out.println("Sorted by age (desc): " + people);
        
        // Multiple criteria sorting
        List<Person> complexList = new ArrayList<>();
        complexList.add(new Person("Alice", 30));
        complexList.add(new Person("Bob", 30));
        complexList.add(new Person("Charlie", 25));
        
        Collections.sort(complexList, 
            Comparator.comparing(Person::getAge)
                     .thenComparing(Person::getName));
        System.out.println("Sorted by age then name: " + complexList);
    }
}
```

This chapter has provided a comprehensive overview of the Java Collections Framework. Understanding when and how to use different collection types is
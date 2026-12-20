> https://chatgpt.com/c/6b27de0c-e60c-83e8-bc9b-1b137b43af9b

# Java Developer Notes

### User

i am going to give u few topics make basic to advanced java developer notes covering all triciky cases

### ChatGPT

Absolutely. Give me the topics one by one or as a complete list. I'll prepare **Basic-to-Advanced Java Developer Notes** for every topic, covering theoretical concepts, practical implementation, tricky cases, and interview-level questions.

I'll follow this structure for each topic:

### Notes structure

1. **Fundamentals**

- Definition and purpose.
- Why and when to use it.
- Syntax and basic examples.

2. **Core concepts**

- Internal working and execution flow.
- Important rules and specifications.
- Different approaches and variations.

3. **Practical implementation**

- Complete Java code examples.
- Multiple implementation approaches.
- Real-world developer use cases.

4. **Tricky cases and edge cases**

- Null handling.
- Type conversions.
- Boundary conditions.
- Compile-time vs runtime errors.
- Mutability and immutability.
- Object references and memory behaviour.
- Unexpected outputs and corner cases.

5. **Advanced concepts**

- Internal implementation.
- Performance and time complexity wherever relevant.
- Best practices.
- Common pitfalls.
- Java version-specific behaviour where applicable.

6. **Interview preparation**

- Frequently asked interview questions.
- Output-based questions.
- Debugging questions.
- Scenario-based questions.
- Coding problems with solutions.

### Expected depth

(Basic → Advanced → Expert)

I'll ensure:

- No important subtopic is skipped.
- Code examples are compilable and explained.
- Tricky behaviours are demonstrated with actual outputs.
- Different approaches are compared rather than teaching only one method.
- Notes are useful for both Java development and technical interviews.

**Send me your first topic.** I'll build comprehensive notes rather than a short overview.

### User

enum defnition syntax declaration using in if switch for loop values ordinal and then enum 1 more variable like small(1) and how can u use that in sorting array list comparator for sorting based on enum

### ChatGPT

# Java Enums - Basic to Advanced Notes

An `enum` (enumeration) in Java is a special data type used to define a fixed set of named constants.

For example:

- Days of the week.
- Order status.
- Priority levels.
- Payment status.
- Support ticket severity.

Enums provide type safety, readability and maintainability compared with using ordinary strings or integers.

## 1. Enum declaration and syntax

**Syntax:**

```java
enum EnumName {
    CONSTANT1,
    CONSTANT2,
    CONSTANT3
}
```

**Example:**

```java
enum Day {
    MONDAY,
    TUESDAY,
    WEDNESDAY,
    THURSDAY,
    FRIDAY,
    SATURDAY,
    SUNDAY
}
```

Important points:

- Enum constants are implicitly `public static final`.
- Enum is a special class in Java.
- Every enum implicitly extends `java.lang.Enum`.
- You cannot extend an enum or inherit from another class.
- An enum can implement interfaces.
- Enum constructors cannot be public or protected.
- Enum constants are objects of the enum type.

## 2. Declaring and using enum variables

```java
enum Status {
    PENDING,
    APPROVED,
    REJECTED
}

public class Main {
    public static void main(String[] args) {

        Status s1 = Status.PENDING;

        System.out.println(s1);
        System.out.println(Status.APPROVED);
    }
}
```

Output:

```text
PENDING
APPROVED
```

**Important:** Enum comparisons should generally use `==` because each enum constant is a unique singleton instance.

```java
Status status = Status.APPROVED;

if (status == Status.APPROVED) {
    System.out.println("Application approved");
}
```

You can also use `.equals()`, but `==` is the preferred approach for enum comparison.

## 3. Enum with if-else

```java
enum Priority {
    LOW,
    MEDIUM,
    HIGH,
    CRITICAL
}

public class Main {
    public static void main(String[] args) {

        Priority p = Priority.HIGH;

        if (p == Priority.LOW) {
            System.out.println("Low priority");
        }
        else if (p == Priority.MEDIUM) {
            System.out.println("Medium priority");
        }
        else if (p == Priority.HIGH) {
            System.out.println("High priority");
        }
        else {
            System.out.println("Critical priority");
        }
    }
}
```

## 4. Enum with switch

Enums work directly with switch statements.

```java
enum PaymentStatus {
    PENDING,
    SUCCESS,
    FAILED
}

public class Main {
    public static void main(String[] args) {

        PaymentStatus status = PaymentStatus.SUCCESS;

        switch (status) {

            case PENDING:
                System.out.println("Payment pending");
                break;

            case SUCCESS:
                System.out.println("Payment successful");
                break;

            case FAILED:
                System.out.println("Payment failed");
                break;
        }
    }
}
```

**Tricky point:** Inside a traditional enum switch, use the constant name without the enum prefix.

```java
case SUCCESS:     // Correct
```

Not:

```java
case PaymentStatus.SUCCESS:  // Incorrect
```

Java 14+ also supports switch expressions:

```java
String result = switch (status) {
    case PENDING -> "Waiting";
    case SUCCESS -> "Completed";
    case FAILED -> "Failed";
};
```

## 5. Enum with for loop

Use `values()` to retrieve all enum constants.

```java
enum Direction {
    NORTH,
    SOUTH,
    EAST,
    WEST
}

public class Main {
    public static void main(String[] args) {

        for (Direction d : Direction.values()) {
            System.out.println(d);
        }
    }
}
```

Output:

```text
NORTH
SOUTH
EAST
WEST
```

You can also use a normal for loop:

```java
Direction[] directions = Direction.values();

for (int i = 0; i < directions.length; i++) {
    System.out.println(directions[i]);
}
```

## 6. Important built-in enum methods

Java provides several useful methods through `java.lang.Enum`.

| Method | Purpose |
| --- | --- |
| `values()` | Returns all enum constants |
| `valueOf()` | Gets enum constant using its exact name |
| `ordinal()` | Returns zero-based declaration position |
| `name()` | Returns exact declared constant name |
| `toString()` | Returns string representation |
| `compareTo()` | Compares declaration order |

**Example:**

```java
enum Size {
    SMALL,
    MEDIUM,
    LARGE,
    EXTRA_LARGE
}

public class Main {
    public static void main(String[] args) {

        Size s = Size.MEDIUM;

        System.out.println(s.name());
        System.out.println(s.ordinal());

        System.out.println(Size.valueOf("LARGE"));

        System.out.println(Size.SMALL.compareTo(Size.LARGE));
    }
}
```

Output:

```text
MEDIUM
1
LARGE
-2
```

### Understanding ordinal()

`ordinal()` returns the zero-based position of an enum constant.

| Enum | Ordinal |
| --- | --- |
| SMALL | 0 |
| MEDIUM | 1 |
| LARGE | 2 |
| EXTRA_LARGE | 3 |

**Tricky cases:**

```java
System.out.println(Size.SMALL.ordinal());  // 0
System.out.println(Size.LARGE.ordinal());  // 2
```

- Adding a new constant in the middle changes subsequent ordinal values.
- Never use ordinal as a permanent database ID.
- Never assume ordinal represents business priority unless declaration order is intentionally designed for that purpose.

## 7. Enum with an additional variable (Size.SMALL(1))

This is an important advanced concept.

You can associate additional data with every enum constant using a constructor and instance variable.

**Syntax:**

```java
enum EnumName {

    CONSTANT1(value1),
    CONSTANT2(value2),
    CONSTANT3(value3);

    private final int value;

    EnumName(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}
```

**Example:**

```java
enum Size {

    SMALL(1),
    MEDIUM(2),
    LARGE(3),
    EXTRA_LARGE(4);

    private final int value;

    Size(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}
```

Usage:

```java
public class Main {
    public static void main(String[] args) {

        Size s = Size.MEDIUM;

        System.out.println(s);
        System.out.println(s.getValue());
    }
}
```

Output:

```text
MEDIUM
2
```

### How does it work internally?

```java
SMALL(1),
MEDIUM(2),
LARGE(3);
```

Each enum constant is an object initialized using the enum constructor.

Conceptually:

- `SMALL` is an enum object with value `1`.
- `MEDIUM` is an enum object with value `2`.
- `LARGE` is an enum object with value `3`.

Important:

- Enum constructors execute when enum constants are initialized.
- You cannot create enum objects using `new`.
- Enum constructors cannot be public or protected.
- Fields should generally be `private final` when the associated data should not change.

## 8. Sorting ArrayList using enum - Comparator

This is one of the most important practical applications of enums.

Suppose you have a `Ticket` class with:

- Ticket ID
- Ticket name
- Priority (enum)

You want to sort tickets based on priority.

### Approach 1: Sorting using enum natural order

Enums implement `Comparable` internally. Their natural ordering is based on declaration order.

```java
enum Priority {
    LOW,
    MEDIUM,
    HIGH,
    CRITICAL
}

class Ticket {
    int id;
    String name;
    Priority priority;

    Ticket(int id, String name, Priority priority) {
        this.id = id;
        this.name = name;
        this.priority = priority;
    }

    @Override
    public String toString() {
        return id + " " + name + " " + priority;
    }
}
```

**Main method:**

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        ArrayList<Ticket> tickets = new ArrayList<>();

        tickets.add(new Ticket(1, "Login issue", Priority.HIGH));
        tickets.add(new Ticket(2, "Payment issue", Priority.LOW));
        tickets.add(new Ticket(3, "Server issue", Priority.CRITICAL));
        tickets.add(new Ticket(4, "UI issue", Priority.MEDIUM));

        tickets.sort(Comparator.comparing(t -> t.priority));

        tickets.forEach(System.out::println);
    }
}
```

Output:

```text
2 Payment issue LOW
4 UI issue MEDIUM
1 Login issue HIGH
3 Server issue CRITICAL
```

**Explanation:**

```java
tickets.sort(Comparator.comparing(t -> t.priority));
```

- `Comparator.comparing()` extracts the priority from each Ticket.
- Since Priority is an enum, its natural ordering is used.
- Natural ordering follows enum declaration order.

Equivalent:

```java
tickets.sort((a, b) ->
    a.priority.compareTo(b.priority)
);
```

### Approach 2: Sorting using an additional enum variable

Now consider this enum:

```java
enum Priority {

    LOW(4),
    MEDIUM(3),
    HIGH(2),
    CRITICAL(1);

    private final int value;

    Priority(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}
```

Here, the business priority is different from the declaration order.

| Priority | Value |
| --- | --- |
| LOW | 4 |
| MEDIUM | 3 |
| HIGH | 2 |
| CRITICAL | 1 |

You want CRITICAL first and LOW last.

**Comparator using getValue():**

```java
tickets.sort(
    Comparator.comparingInt(t -> t.priority.getValue())
);
```

Output:

```text
3 Server issue CRITICAL
1 Login issue HIGH
4 UI issue MEDIUM
2 Payment issue LOW
```

This is ascending numerical order of the custom enum value.

### Approach 3: Using Comparator.comparingInt with method reference

A cleaner alternative:

```java
tickets.sort(
    Comparator.comparingInt(t -> t.priority.getValue())
);
```

Or using a method reference:

```java
tickets.sort(
    Comparator.comparingInt(Ticket::getPriorityValue)
);
```

For this, add the following method inside `Ticket`:

```java
public int getPriorityValue() {
    return priority.getValue();
}
```

### Approach 4: Reverse sorting

If you have:

```java
tickets.sort(
    Comparator.comparingInt(t -> t.priority.getValue())
);
```

To reverse the order:

```java
tickets.sort(
    Comparator.comparingInt(
        (Ticket t) -> t.priority.getValue()
    ).reversed()
);
```

Alternatively, if you want highest numeric value first:

```java
tickets.sort(
    Comparator.comparingInt(
        (Ticket t) -> t.priority.getValue()
    ).reversed()
);
```

Remember: `reversed()` reverses the entire comparator.

### Approach 5: Sorting by enum and then another field

Suppose two tickets have the same priority. You want to sort them alphabetically by name.

```java
tickets.sort(
    Comparator.comparingInt(
        (Ticket t) -> t.priority.getValue()
    ).thenComparing(t -> t.name)
);
```

This performs:

1. Primary sorting by priority value.
2. Secondary sorting by ticket name when priority values are equal.

You can also reverse only the secondary sorting:

```java
tickets.sort(
    Comparator.comparingInt(
        (Ticket t) -> t.priority.getValue()
    )
    .thenComparing(
        t -> t.name,
        Comparator.reverseOrder()
    )
);
```

## 9. Natural enum ordering vs custom enum ordering

| Feature | Natural ordering | Custom ordering |
| --- | --- | --- |
| Method | `compareTo()` | `getValue()` |
| Based on | Declaration order | Custom field |
| Comparator | `comparing(t -> t.priority)` | `comparingInt(t -> t.priority.getValue())` |
| Flexibility | Limited | High |
| Changes when declaration order changes | Yes | No, unless values change |

**Interview trick:**

```java
enum Priority {
    LOW(10),
    HIGH(1),
    MEDIUM(5);
}
```

What is the result of:

```java
Priority.LOW.compareTo(Priority.HIGH);
```

Answer: `-1`, because LOW comes before HIGH in declaration order.

But:

```java
Priority.LOW.getValue() - Priority.HIGH.getValue();
```

Answer: `9`, because the custom values are 10 and 1.

These are two entirely different ordering mechanisms.

## 10. Advanced tricky cases and interview points

### Case 1: Can we override compareTo() in enum?

No.

```java
enum Priority {
    LOW, MEDIUM, HIGH;

    // Cannot override compareTo()
}
```

`compareTo()` is final in `java.lang.Enum`.

If you need custom ordering, use a `Comparator`.

### Case 2: Can enum implement Comparator?

Yes, technically. An enum can implement interfaces.

```java
enum Priority implements Comparator<Priority> {

    LOW(3),
    MEDIUM(2),
    HIGH(1);

    private final int value;

    Priority(int value) {
        this.value = value;
    }

    @Override
    public int compare(Priority a, Priority b) {
        return Integer.compare(a.value, b.value);
    }
}
```

Usage:

```java
tickets.sort(Priority.LOW);
```

This works because every enum constant is also an instance of `Comparator<Priority>`.

However, this is usually less readable than defining a separate comparator.

### Case 3: Sorting with null enum values

Suppose a ticket's priority can be null.

This can throw `NullPointerException`:

```java
tickets.sort(
    Comparator.comparing(t -> t.priority)
);
```

Handle null explicitly:

```java
tickets.sort(
    Comparator.comparing(
        (Ticket t) -> t.priority,
        Comparator.nullsLast(Comparator.naturalOrder())
    )
);
```

For custom values:

```java
tickets.sort(
    Comparator.comparing(
        (Ticket t) -> t.priority,
        Comparator.nullsLast(
            Comparator.comparingInt(Priority::getValue)
        )
    )
);
```

### Case 4: Converting String into enum

```java
Priority p = Priority.valueOf("HIGH");
```

Important: `valueOf()` is case-sensitive.

```java
Priority.valueOf("HIGH");  // Valid
Priority.valueOf("high");  // IllegalArgumentException
```

Safe conversion:

```java
Priority p = Priority.valueOf("high".toUpperCase());
```

For null or invalid input, handle exceptions appropriately.

### Case 5: Can enum have multiple variables?

Yes.

```java
enum Size {

    SMALL(1, "Small Size"),
    MEDIUM(2, "Medium Size"),
    LARGE(3, "Large Size");

    private final int code;
    private final String description;

    Size(int code, String description) {
        this.code = code;
        this.description = description;
    }

    public int getCode() {
        return code;
    }

    public String getDescription() {
        return description;
    }
}
```

Usage:

```java
System.out.println(Size.SMALL.getCode());
System.out.println(Size.SMALL.getDescription());
```

Output:

```text
1
Small Size
```

### Case 6: Can enum have methods?

Yes. Enums can contain:

- Constructors
- Instance variables
- Static variables
- Instance methods
- Static methods
- Abstract methods
- Overridden methods

Example:

```java
enum Operation {

    ADD {
        public int calculate(int a, int b) {
            return a + b;
        }
    },

    SUBTRACT {
        public int calculate(int a, int b) {
            return a - b;
        }
    };

    public abstract int calculate(int a, int b);
}
```

Usage:

```java
System.out.println(Operation.ADD.calculate(10, 5));
System.out.println(Operation.SUBTRACT.calculate(10, 5));
```

Output:

```text
15
5
```

---

## 11. Quick revision cheatsheet

| Requirement | Java syntax |
| --- | --- |
| Declare enum | `enum Day { MON, TUE }` |
| Access constant | `Day.MON` |
| Compare | `day == Day.MON` |
| Switch | `case MON:` |
| Iterate | `Day.values()` |
| Get name | `day.name()` |
| Get position | `day.ordinal()` |
| Convert String | `Day.valueOf("MON")` |
| Compare declaration order | `day1.compareTo(day2)` |
| Custom variable | `SMALL(1)` |
| Access custom variable | `size.getValue()` |
| Natural enum sorting | `Comparator.comparing(t -> t.priority)` |
| Custom enum sorting | `Comparator.comparingInt(t -> t.priority.getValue())` |
| Reverse sorting | `.reversed()` |
| Multiple sorting conditions | `.thenComparing()` |

## 12. Practice questions

Try these to test your understanding.

1. Create an enum `EmployeeRole` with `DEVELOPER`, `TESTER`, `MANAGER`. Use switch to display responsibilities.
2. Create an enum `OrderStatus` with custom integer codes. Convert a given integer code into its corresponding enum.
3. Create a `Student` class with an enum `Grade`. Sort students based on grade using:
  - Natural enum ordering.
  - Custom grade points.
4. Create a `SupportTicket` class with `Priority` enum containing custom values. Sort by priority and then by ticket ID.
5. What is the output?

```java
enum Level {
    HIGH(1),
    LOW(3),
    MEDIUM(2);

    int value;

    Level(int value) {
        this.value = value;
    }
}

public class Main {
    public static void main(String[] args) {

        System.out.println(Level.HIGH.ordinal());
        System.out.println(Level.HIGH.compareTo(Level.LOW));
        System.out.println(Level.HIGH.value);
        System.out.println(Level.HIGH.compareTo(Level.MEDIUM));
    }
}
```

**Expected output:**

```text
0
-1
1
-2
```

**Most important takeaway:** Never confuse `ordinal()` with your custom enum variable. For business-related sorting, prefer an explicit custom field and `Comparator.comparingInt()`.

### User

intro to collection framework map set list how it is implemented extended and all 3 types of set map and array list, types of set generic array list issue with raw type list iteration generic list array list methods arraylist iterations collection methods sort reverse max min frequency swap shuffle sorting using comparable sorting using comparator new class, Comparator.comparing() hashset interface methods overrriding of hashcode and equals methods for storing class objects in sets example give adding user defined objects in set HashMap hashmap linkedhashmap treemap methods of hashmap overring hashcode equals in classes to store in map sorting list of objects 3 methods give

### ChatGPT

# Java Collection Framework - Complete Basic to Advanced Developer Notes

(Basic → Intermediate → Advanced → Interview Level)

The Java Collection Framework (JCF) is one of the most important topics for Java developers. It provides predefined interfaces, classes and algorithms to store, retrieve, manipulate, search and sort groups of objects.

These notes cover the Collection Framework, List, Set, Map, ArrayList, HashSet, HashMap, LinkedHashMap, TreeMap, Generics, `equals()`, `hashCode()`, Comparable, Comparator and sorting techniques.

# 1. Introduction to Java Collection Framework

## 1.1 What is Collection Framework?

The Java Collection Framework is a unified architecture for representing and manipulating groups of objects.

It consists of three major components:

1. **Interfaces:** Define the structure and operations.
2. **Implementation classes:** Provide actual data structures.
3. **Algorithms:** Provide operations such as sorting, searching, reversing and shuffling.

Example:

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

System.out.println(list);
```

Output:

```text
[10, 20, 30]
```

## 1.2 Why do we need Collections?

Before Collections, arrays were commonly used to store multiple values.

```java
int[] arr = new int[5];
```

Problems with arrays:

- Fixed size.
- Cannot dynamically increase or decrease size.
- Limited built-in operations.
- Cannot directly store primitive types.
- Sorting and searching require additional implementation.

Collections solve these problems by providing dynamic data structures and predefined operations.

## 1.3 Collection Framework hierarchy

**Iterable**

**Collection**

**List**

Ordered, duplicates allowed

ArrayList

LinkedList

Vector

Stack

**Set**

Unique elements

HashSet

LinkedHashSet

TreeSet

**Queue**

Processing order

PriorityQueue

ArrayDeque

LinkedList

---

(Separate hierarchy)

**Map**

Key-value pairs; does not extend Collection

**HashMap**

Unordered

**LinkedHashMap**

Insertion order by default

**TreeMap**

Sorted keys

Important distinction:

- `Collection` is an interface.
- `Collections` is a utility class containing static methods.
- `Map` is not a child of `Collection`.
- `Iterable` is the parent interface of `Collection`.

## 1.4 List vs Set vs Map

| Feature | List | Set | Map |
| --- | --- | --- | --- |
| Stores | Elements | Unique elements | Key-value pairs |
| Duplicates | Allowed | Not allowed | Keys unique |
| Index-based access | Yes | No | No |
| Null | Implementation-dependent | Implementation-dependent | Implementation-dependent |
| Main implementations | ArrayList | HashSet | HashMap |

# 2. Generics in Java Collections

Generics allow us to specify what type of objects a collection can store.

## 2.1 Without Generics - Raw Type

```java
ArrayList list = new ArrayList();

list.add(10);
list.add("Java");
list.add(20.5);

System.out.println(list);
```

Output:

```text
[10, Java, 20.5]
```

Problem:

```java
for (Object obj : list) {
    Integer n = (Integer) obj;
    System.out.println(n);
}
```

This produces a `ClassCastException` when it encounters `"Java"`.

### What is a raw type?

A raw type is a generic class or interface used without specifying its type parameter.

```java
ArrayList list = new ArrayList();
```

It removes compile-time type safety.

Problems:

- Different data types can be inserted.
- Explicit type casting is required.
- Runtime `ClassCastException` can occur.
- Compiler warnings are generated.

## 2.2 With Generics

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

// list.add("Java"); // Compilation error

for (Integer n : list) {
    System.out.println(n);
}
```

Advantages:

- Type safety.
- No unnecessary casting.
- Compile-time error detection.
- Cleaner code.

## 2.3 Generic declarations

```java
List<Integer> a = new ArrayList<>();
List<String> b = new ArrayList<>();
List<Double> c = new ArrayList<>();
List<Employee> d = new ArrayList<>();
```

Important:

```java
List<int> list;       // Invalid
List<Integer> list;   // Valid
```

Generics work with reference types, not primitive types. Use wrapper classes.

## 2.4 Why use interface reference instead of class reference?

Recommended:

```java
List<Integer> list = new ArrayList<>();
```

Instead of:

```java
ArrayList<Integer> list = new ArrayList<>();
```

Reason:

You can change the implementation without changing the rest of your code.

```java
List<Integer> list = new LinkedList<>();
```

This is called programming to an interface.

# 3. List Interface

A List is an ordered collection that:

- Maintains insertion order.
- Allows duplicate elements.
- Supports index-based access.
- Allows multiple null elements in implementations such as ArrayList.

Main implementations:

1. ArrayList
2. LinkedList
3. Vector
4. Stack

# 4. ArrayList

## 4.1 What is ArrayList?

ArrayList is a resizable array implementation of the List interface.

It dynamically increases its capacity when additional elements are inserted.

```java
ArrayList<Integer> list = new ArrayList<>();
```

## 4.2 Internal implementation

ArrayList internally uses an array.

Conceptually:

```java
Object[] elementData;
```

When the current array capacity becomes insufficient, ArrayList creates a larger array and copies the existing elements.

In modern OpenJDK implementations, growth is approximately 1.5 times the previous capacity.

Example:

**ArrayList internal representation (conceptual)**

Elements are stored in contiguous array positions.

---

**When capacity is exceeded**

(Old array)  (New larger array)

Existing elements are copied into the new backing array.

Important implementation details:

- Default constructor creates an empty ArrayList.
- The default backing array is lazily allocated in common OpenJDK implementations.
- ArrayList maintains a separate logical size and backing-array capacity.
- Capacity and size are not the same.

Example:

```java
ArrayList<Integer> list = new ArrayList<>(20);

list.add(10);
list.add(20);

System.out.println(list.size()); // 2
```

Initial capacity: 20.

Current size: 2.

## 4.3 ArrayList time complexity

| Operation | Complexity |
| --- | --- |
| `get(index)` | O(1) |
| `set(index, value)` | O(1) |
| `add(value)` | O(1) amortized |
| `add(index, value)` | O(n) |
| `remove(index)` | O(n) |
| `contains(value)` | O(n) |
| `indexOf(value)` | O(n) |

## 4.4 ArrayList methods

| Method | Description |
| --- | --- |
| `add(e)` | Adds element |
| `add(index,e)` | Inserts at index |
| `get(index)` | Retrieves element |
| `set(index,e)` | Replaces element |
| `remove(index)` | Removes by index |
| `remove(Object)` | Removes by value |
| `size()` | Returns element count |
| `isEmpty()` | Checks emptiness |
| `contains(e)` | Checks existence |
| `indexOf(e)` | First occurrence |
| `lastIndexOf(e)` | Last occurrence |
| `clear()` | Removes all elements |
| `toArray()` | Converts to array |
| `subList(a,b)` | Returns a backed view |
| `addAll(c)` | Adds another collection |
| `removeAll(c)` | Removes matching elements |
| `retainAll(c)` | Retains matching elements |

## 4.5 ArrayList complete example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        ArrayList<Integer> list = new ArrayList<>();

        // Adding elements
        list.add(10);
        list.add(20);
        list.add(30);

        // Insert at index
        list.add(1, 15);

        // Access
        System.out.println(list.get(0));

        // Update
        list.set(0, 5);

        // Check
        System.out.println(list.contains(20));

        // Remove by index
        list.remove(2);

        // Remove by value
        list.remove(Integer.valueOf(30));

        // Size
        System.out.println(list.size());

        System.out.println(list);
    }
}
```

## 4.6 Important ArrayList tricky cases

**Case 1: Removing integer by index vs value**

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(10, 20, 30));

list.remove(1);
```

Output:

```text
[10, 30]
```

It removes the element at index 1.

To remove the value 20:

```java
list.remove(Integer.valueOf(20));
```

**Case 2: set() vs add()**

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.set(0, 20); // Valid
```

But:

```java
ArrayList<Integer> list = new ArrayList<>();

list.set(0, 20); // IndexOutOfBoundsException
```

`set()` replaces an existing element; it does not insert.

**Case 3: subList()**

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(10, 20, 30, 40));

List<Integer> sub = list.subList(1, 3);

System.out.println(sub);
```

Output:

```text
[20, 30]
```

The end index is exclusive.

Important: `subList()` returns a view backed by the original list, not an independent copy.

**Case 4: ArrayList allows duplicates and null**

```java
ArrayList<String> list = new ArrayList<>();

list.add("Java");
list.add("Java");
list.add(null);
list.add(null);
```

All four entries are allowed.

# 5. Iterating ArrayList - All Methods

There are several ways to iterate through a collection.

Consider:

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(10, 20, 30, 40));
```

### Method 1: Traditional for loop

```java
for (int i = 0; i < list.size(); i++) {
    System.out.println(list.get(i));
}
```

Use when index is required.

### Method 2: Enhanced for loop

```java
for (Integer n : list) {
    System.out.println(n);
}
```

Use when index is not required.

### Method 3: Iterator

```java
Iterator<Integer> it = list.iterator();

while (it.hasNext()) {
    System.out.println(it.next());
}
```

Iterator methods:

| Method | Purpose |
| --- | --- |
| `hasNext()` | Checks whether next element exists |
| `next()` | Returns next element |
| `remove()` | Removes last returned element |

Removing while iterating:

```java
Iterator<Integer> it = list.iterator();

while (it.hasNext()) {
    Integer n = it.next();

    if (n == 20) {
        it.remove();
    }
}
```

This is a safe way to remove elements during iteration.

### Method 4: ListIterator

ListIterator supports forward and backward traversal.

```java
ListIterator<Integer> it = list.listIterator();

while (it.hasNext()) {
    System.out.println(it.next());
}
```

Backward traversal:

```java
while (it.hasPrevious()) {
    System.out.println(it.previous());
}
```

Additional methods:

- `hasPrevious()`
- `previous()`
- `nextIndex()`
- `previousIndex()`
- `add()`
- `set()`
- `remove()`

Unlike Iterator, ListIterator allows modification and bidirectional traversal.

### Method 5: forEach()

```java
list.forEach(n -> System.out.println(n));
```

Using method reference:

```java
list.forEach(System.out::println);
```

### Method 6: Stream API

```java
list.stream()
    .forEach(System.out::println);
```

Filtering:

```java
list.stream()
    .filter(n -> n > 20)
    .forEach(System.out::println);
```

### Comparison

| Method | Index | Forward | Backward | Modification |
| --- | --- | --- | --- | --- |
| For loop | Yes | Yes | Possible | Yes |
| Enhanced for | No | Yes | No | Not safely through list |
| Iterator | No | Yes | No | Remove |
| ListIterator | Yes | Yes | Yes | Add, set, remove |
| forEach | No | Yes | No | Not directly |
| Stream | No | Yes | No | Avoid modifying source |

**Tricky case: ConcurrentModificationException**

```java
for (Integer n : list) {
    if (n == 20) {
        list.remove(n);
    }
}
```

This can throw `ConcurrentModificationException`.

Use Iterator's `remove()` or:

```java
list.removeIf(n -> n == 20);
```

---

# 6. Collections Utility Class

`Collections` is a utility class in `java.util`.

It provides static methods for manipulating collections.

Important distinction:

```java
Collection<Integer> c; // Interface
Collections.sort(list); // Utility class
```

## 6.1 Important Collections methods

| Method | Purpose |
| --- | --- |
| `sort(list)` | Sorts ascending |
| `reverse(list)` | Reverses order |
| `shuffle(list)` | Randomly shuffles |
| `max(list)` | Returns maximum |
| `min(list)` | Returns minimum |
| `frequency(list,x)` | Counts occurrences |
| `swap(list,i,j)` | Swaps elements |
| `rotate(list,d)` | Rotates elements |
| `fill(list,x)` | Replaces all elements |
| `copy(dest,src)` | Copies source into destination |
| `replaceAll(list,a,b)` | Replaces matching values |
| `binarySearch(list,x)` | Searches sorted list |
| `disjoint(a,b)` | Checks no common elements |
| `reverseOrder()` | Returns reverse comparator |
| `unmodifiableList(list)` | Creates unmodifiable view |

## 6.2 Complete example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        ArrayList<Integer> list =
            new ArrayList<>(Arrays.asList(
                10, 30, 20, 40, 20, 50
            ));

        // Sort
        Collections.sort(list);
        System.out.println(list);

        // Reverse
        Collections.reverse(list);
        System.out.println(list);

        // Maximum
        System.out.println(Collections.max(list));

        // Minimum
        System.out.println(Collections.min(list));

        // Frequency
        System.out.println(
            Collections.frequency(list, 20)
        );

        // Swap
        Collections.swap(list, 0, 1);
        System.out.println(list);

        // Shuffle
        Collections.shuffle(list);
        System.out.println(list);
    }
}
```

## 6.3 Tricky cases in Collections methods

**1. Collections.sort()**

```java
Collections.sort(list);
```

Works directly for elements implementing `Comparable`, such as Integer and String.

For custom objects, provide Comparable or Comparator.

**2. Collections.max() and min()**

```java
System.out.println(Collections.max(list));
```

Requires elements to be mutually comparable or a Comparator.

**3. Collections.binarySearch()**

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(10, 20, 30, 40));

System.out.println(Collections.binarySearch(list, 30));
```

Output:

```text
2
```

Important:

- List must be sorted using the same ordering used for searching.
- If element is not found, a negative value is returned.
- Do not assume the returned negative value is simply `-1`.

**4. Collections.copy()**

```java
List<Integer> src = Arrays.asList(10, 20, 30);

List<Integer> dest =
    new ArrayList<>(Arrays.asList(0, 0, 0));

Collections.copy(dest, src);
```

Output:

```text
[10, 20, 30]
```

Destination must already contain at least as many elements as source.

---

# 7. Sorting in Java - Comparable and Comparator

This is an extremely important topic for Java developers and interviews.

Java supports two major approaches to custom object sorting:

1. Comparable
2. Comparator

## 7.1 Comparable interface

Comparable is used to define the natural ordering of objects.

It belongs to:

```java
java.lang.Comparable
```

It has one important method:

```java
int compareTo(T obj);
```

### Example: Sorting employees by salary

```java
import java.util.*;

class Employee implements Comparable<Employee> {

    int id;
    String name;
    double salary;

    Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    @Override
    public int compareTo(Employee e) {
        return Double.compare(this.salary, e.salary);
    }

    @Override
    public String toString() {
        return id + " " + name + " " + salary;
    }
}
```

Main:

```java
public class Main {
    public static void main(String[] args) {

        ArrayList<Employee> list = new ArrayList<>();

        list.add(new Employee(1, "Arun", 50000));
        list.add(new Employee(2, "Bala", 30000));
        list.add(new Employee(3, "Charan", 40000));

        Collections.sort(list);

        list.forEach(System.out::println);
    }
}
```

Output:

```text
2 Bala 30000.0
3 Charan 40000.0
1 Arun 50000.0
```

### Understanding compareTo()

```java
return Double.compare(this.salary, e.salary);
```

The return value determines the ordering:

| Return value | Meaning |
| --- | --- |
| Negative | Current object comes first |
| Zero | Both are equal for ordering |
| Positive | Current object comes after |

For ascending salary:

```java
Double.compare(this.salary, e.salary);
```

For descending salary:

```java
Double.compare(e.salary, this.salary);
```

Avoid:

```java
return (int)(this.salary - e.salary);
```

It can produce incorrect comparisons because of truncation and precision loss.

## 7.2 Sorting by multiple fields using Comparable

Suppose salary is equal, then sort by employee name.

```java
@Override
public int compareTo(Employee e) {

    int result = Double.compare(this.salary, e.salary);

    if (result == 0) {
        return this.name.compareTo(e.name);
    }

    return result;
}
```

This sorts:

1. Salary ascending.
2. Name alphabetically when salaries are equal.

## 7.3 Comparator interface

Comparator provides external/custom ordering without modifying the original class.

It belongs to:

```java
java.util.Comparator
```

Important method:

```java
int compare(T o1, T o2);
```

### Example: Sorting Employee by salary

```java
Comparator<Employee> c = new Comparator<Employee>() {

    @Override
    public int compare(Employee e1, Employee e2) {
        return Double.compare(e1.salary, e2.salary);
    }
};

Collections.sort(list, c);
```

The difference is that Employee does not need to implement Comparable.

## 7.4 Comparator using lambda expression

```java
list.sort((e1, e2) ->
    Double.compare(e1.salary, e2.salary)
);
```

Descending:

```java
list.sort((e1, e2) ->
    Double.compare(e2.salary, e1.salary)
);
```

## 7.5 Comparator.comparing()

This is a very common modern Java sorting approach.

```java
list.sort(Comparator.comparing(e -> e.name));
```

Salary:

```java
list.sort(
    Comparator.comparing(e -> e.salary)
);
```

For numeric primitive keys, prefer `comparingInt`, `comparingLong` or `comparingDouble`.

```java
list.sort(
    Comparator.comparingDouble(e -> e.salary)
);
```

Descending:

```java
list.sort(
    Comparator.comparingDouble(
        (Employee e) -> e.salary
    ).reversed()
);
```

## 7.6 Comparator.thenComparing()

Sort by salary, then by name.

```java
list.sort(
    Comparator.comparingDouble((Employee e) -> e.salary)
        .thenComparing(e -> e.name)
);
```

Sort by salary descending and name ascending:

```java
list.sort(
    Comparator.comparingDouble(
        (Employee e) -> e.salary
    ).reversed()
    .thenComparing(e -> e.name)
);
```

**Important:** `reversed()` reverses the comparator built so far. If you want to reverse only a secondary field, apply it to that secondary comparator.

```java
list.sort(
    Comparator.comparingDouble((Employee e) -> e.salary)
        .thenComparing(
            e -> e.name,
            Comparator.reverseOrder()
        )
);
```

## 7.7 Comparable vs Comparator

| Comparable | Comparator |
| --- | --- |
| Natural ordering | Custom ordering |
| `compareTo()` | `compare()` |
| Implemented inside class | Can be separate |
| One natural ordering | Multiple ordering strategies |
| `Collections.sort(list)` | `Collections.sort(list, comparator)` |
| `java.lang` | `java.util` |

---

# 8. Sorting a List of Objects - Three Important Methods

Consider an Employee class with ID, name and salary.

```java
class Employee {

    int id;
    String name;
    double salary;

    Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    @Override
    public String toString() {
        return id + " " + name + " " + salary;
    }
}
```

### Method 1: Collections.sort() with Comparator

```java
Collections.sort(list,
    (e1, e2) -> Double.compare(e1.salary, e2.salary)
);
```

### Method 2: List.sort() with Comparator

```java
list.sort(
    (e1, e2) -> Double.compare(e1.salary, e2.salary)
);
```

### Method 3: Comparator.comparing()

```java
list.sort(
    Comparator.comparingDouble(e -> e.salary)
);
```

With multiple attributes:

```java
list.sort(
    Comparator.comparingDouble((Employee e) -> e.salary)
        .thenComparing(e -> e.name)
        .thenComparingInt(e -> e.id)
);
```

(Developer recommendation)

Use `Comparator.comparing()` and `thenComparing()` for most modern Java sorting requirements. They are readable and easy to extend.

# 9. Set Interface

## 9.1 What is Set?

Set is an interface that represents a collection of unique elements.

Characteristics:

- Duplicate elements are not allowed.
- No index-based access.
- Ordering depends on implementation.
- Supports null depending on implementation.

Three major Set implementations:

**HashSet**

No guaranteed order

**LinkedHashSet**

Insertion order

**TreeSet**

Sorted order

| Feature | HashSet | LinkedHashSet | TreeSet |
| --- | --- | --- | --- |
| Ordering | No guarantee | Insertion order | Sorted order |
| Internal structure | HashMap | LinkedHashMap | TreeMap |
| Duplicates | No | No | No |
| Null | One null allowed | One null allowed | Generally not allowed with natural ordering |
| Average add/search | O(1) | O(1) | O(log n) |

## 9.2 HashSet

HashSet is a Set implementation backed internally by a HashMap.

Example:

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        HashSet<Integer> set = new HashSet<>();

        set.add(10);
        set.add(20);
        set.add(30);
        set.add(10);

        System.out.println(set);
    }
}
```

Output: Contains only 10, 20 and 30. The iteration order is not guaranteed.

### HashSet methods

| Method | Description |
| --- | --- |
| `add(e)` | Adds element |
| `remove(e)` | Removes element |
| `contains(e)` | Checks element |
| `size()` | Returns size |
| `isEmpty()` | Checks empty |
| `clear()` | Removes all |
| `iterator()` | Returns iterator |
| `addAll(c)` | Adds all elements |
| `removeAll(c)` | Removes matching elements |
| `retainAll(c)` | Retains common elements |
| `removeIf(predicate)` | Removes matching elements |

Example:

```java
HashSet<Integer> set =
    new HashSet<>(Arrays.asList(10, 20, 30, 40));

set.add(50);

System.out.println(set.contains(20));

set.remove(30);

set.removeIf(n -> n > 30);

System.out.println(set);
```

## 9.3 LinkedHashSet

LinkedHashSet maintains insertion order.

```java
LinkedHashSet<Integer> set = new LinkedHashSet<>();

set.add(30);
set.add(10);
set.add(20);
set.add(30);

System.out.println(set);
```

Output:

```text
[30, 10, 20]
```

Use when you need uniqueness and insertion order.

## 9.4 TreeSet

TreeSet maintains elements in sorted order.

```java
TreeSet<Integer> set = new TreeSet<>();

set.add(50);
set.add(10);
set.add(30);
set.add(20);

System.out.println(set);
```

Output:

```text
[10, 20, 30, 50]
```

Internally, TreeSet uses a TreeMap, which is based on a Red-Black tree.

Important methods:

| Method | Purpose |
| --- | --- |
| `first()` | Smallest element |
| `last()` | Largest element |
| `higher(x)` | Smallest element strictly greater than x |
| `lower(x)` | Largest element strictly smaller than x |
| `ceiling(x)` | Smallest element greater than or equal to x |
| `floor(x)` | Largest element less than or equal to x |
| `pollFirst()` | Retrieves and removes first |
| `pollLast()` | Retrieves and removes last |
| `descendingSet()` | Reverse-order view |
| `headSet(x)` | Elements less than x by default |
| `tailSet(x)` | Elements greater than or equal to x |
| `subSet(a,b)` | Elements in range |

Example:

```java
TreeSet<Integer> set =
    new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50));

System.out.println(set.first());      // 10
System.out.println(set.last());       // 50
System.out.println(set.higher(30));   // 40
System.out.println(set.lower(30));    // 20
System.out.println(set.ceiling(25));  // 30
System.out.println(set.floor(25));    // 20
```

---

# 10. HashSet with User-Defined Objects

This is a very important concept.

Suppose you want to store Employee objects in a HashSet.

```java
class Employee {

    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

Main:

```java
HashSet<Employee> set = new HashSet<>();

set.add(new Employee(1, "Arun"));
set.add(new Employee(1, "Arun"));

System.out.println(set.size());
```

Output:

```text
2
```

Why?

Because Java compares user-defined objects using their default `equals()` and `hashCode()` implementations.

The default `equals()` checks object identity, not whether their fields are equal.

So both objects are considered different.

## 10.1 Understanding hashCode() and equals()

Two important methods from `Object`:

```java
public int hashCode()
public boolean equals(Object obj)
```

### hashCode()

Returns an integer hash code for an object.

Hash-based collections use this value to determine the bucket in which an object should be stored.

### equals()

Determines whether two objects should be treated as logically equal.

### How HashSet internally works

When adding an object:

1. HashSet calculates its hash code.
2. HashMap uses the hash to identify a bucket.
3. It checks for an existing key in that bucket.
4. If necessary, it compares using `equals()`.
5. If an equal element exists, the new element is not added.

**HashSet insertion flow**

`set.add(employee)`

Calculate `hashCode()`

Find corresponding bucket

Compare using `equals()` when needed

**Equal**

Do not insert

**Not equal**

Insert new object

## 10.2 Contract between equals() and hashCode()

Important rules:

1. If two objects are equal according to `equals()`, they must have the same hash code.
2. If two objects have the same hash code, they are not necessarily equal.
3. If `equals()` is overridden, `hashCode()` should also be overridden.
4. `equals()` should be reflexive, symmetric, transitive and consistent.
5. An object must not be modified in a way that changes its hash code while it is being used as a key in a HashSet or HashMap.

## 10.3 Correct implementation of equals() and hashCode()

```java
import java.util.*;

class Employee {

    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj)
            return true;

        if (obj == null || getClass() != obj.getClass())
            return false;

        Employee e = (Employee) obj;

        return this.id == e.id &&
               Objects.equals(this.name, e.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, name);
    }

    @Override
    public String toString() {
        return id + " " + name;
    }
}
```

Main:

```java
public class Main {
    public static void main(String[] args) {

        HashSet<Employee> set = new HashSet<>();

        set.add(new Employee(1, "Arun"));
        set.add(new Employee(1, "Arun"));
        set.add(new Employee(2, "Bala"));

        System.out.println(set.size());

        set.forEach(System.out::println);
    }
}
```

Output:

```text
2
```

Only two logically distinct employees are stored.

**Important:** The choice of fields in `equals()` and `hashCode()` determines what makes an employee unique. Here both ID and name are used. If employee ID alone defines identity, use only ID in both methods.

## 10.4 What happens if only equals() is overridden?

```java
@Override
public boolean equals(Object obj) {
    Employee e = (Employee) obj;
    return this.id == e.id;
}
```

But hashCode is not overridden.

Two logically equal objects can produce different hash codes, so HashSet may store both.

Always override both consistently.

## 10.5 Tricky case: Same hashCode but different objects

```java
@Override
public int hashCode() {
    return 1;
}
```

All objects now have the same hash code.

But if `equals()` correctly compares IDs, different IDs can still be stored.

HashSet handles hash collisions using equality checks.

A hash code is not a unique identifier.

# 11. Map Interface

## 11.1 What is Map?

Map is an interface used to store data in key-value pairs.

Each entry contains:

```text
Key → Value
```

Example:

```text
101 → Arun
102 → Bala
103 → Charan
```

Characteristics:

- Keys must be unique.
- Values can be duplicated.
- Each key maps to at most one value.
- Adding an existing key replaces its previous value.
- Map does not extend Collection.

## 11.2 Map hierarchy and implementations

The three major Map implementations:

**Map Interface**

**HashMap**

No guaranteed ordering

**LinkedHashMap**

Maintains insertion order by default

**TreeMap**

Sorted by keys

| Feature | HashMap | LinkedHashMap | TreeMap |
| --- | --- | --- | --- |
| Ordering | No guarantee | Insertion order by default | Sorted keys |
| Internal structure | Hash table | Hash table + linked list | Red-Black tree |
| Null key | One allowed | One allowed | Generally not with natural ordering |
| Null values | Multiple | Multiple | Multiple |
| Duplicate keys | Not allowed | Not allowed | Not allowed |
| Average get | O(1) | O(1) | O(log n) |
| Average put | O(1) | O(1) | O(log n) |

# 12. HashMap

## 12.1 What is HashMap?

HashMap is a Map implementation that stores key-value pairs using hashing.

```java
HashMap<Integer, String> map = new HashMap<>();
```

Example:

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        HashMap<Integer, String> map = new HashMap<>();

        map.put(101, "Arun");
        map.put(102, "Bala");
        map.put(103, "Charan");

        System.out.println(map);
    }
}
```

Output: The three key-value pairs are stored; their iteration order is not guaranteed.

## 12.2 Internal implementation of HashMap

HashMap internally uses an array of buckets.

Each bucket can contain one or more entries.

Conceptually:

```java
Node<K,V>[] table;
```

Each node stores:

- Hash
- Key
- Value
- Reference to next node (for linked collision handling)

Conceptual structure:

**HashMap bucket representation**

Illustrative bucket layout only; actual bucket positions depend on hashes and table capacity.

### How put() works

Suppose:

```java
map.put(101, "Arun");
```

Internally:

1. HashMap calls `hashCode()` on the key.
2. It processes the hash to determine the bucket index.
3. It checks whether the bucket already contains an entry with an equal key.
4. If the key exists, its value is updated.
5. Otherwise, a new entry is inserted.

### HashMap collision

A collision occurs when two different keys are mapped to the same bucket.

HashMap handles collisions using linked nodes and, under certain conditions, tree-based bins.

In modern OpenJDK implementations, a sufficiently populated bucket can be converted into a Red-Black tree, subject to capacity and threshold conditions.

Important OpenJDK implementation details:

- Default initial capacity: 16.
- Default load factor: 0.75.
- Resize threshold at capacity 16: 12 entries.
- Normal resizing approximately doubles capacity.
- Treeification threshold: 8 nodes, with additional table-capacity conditions.
- Untreeification threshold: 6 nodes.

These are implementation details, not universal guarantees of the Map interface.

## 12.3 HashMap methods

| Method | Description |
| --- | --- |
| `put(k,v)` | Inserts or updates |
| `get(k)` | Gets value |
| `getOrDefault(k,v)` | Gets value or default |
| `remove(k)` | Removes key |
| `containsKey(k)` | Checks key |
| `containsValue(v)` | Checks value |
| `putIfAbsent(k,v)` | Inserts only if absent or currently null |
| `putAll(map)` | Copies another Map |
| `replace(k,v)` | Replaces existing mapping |
| `replace(k,old,new)` | Conditional replacement |
| `compute(k,fn)` | Computes value |
| `computeIfAbsent(k,fn)` | Computes if absent or null |
| `computeIfPresent(k,fn)` | Computes if present and non-null |
| `merge(k,v,fn)` | Merges values |
| `keySet()` | Returns keys |
| `values()` | Returns values |
| `entrySet()` | Returns key-value entries |
| `size()` | Number of mappings |
| `isEmpty()` | Checks emptiness |
| `clear()` | Removes everything |

## 12.4 HashMap complete example

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        HashMap<Integer, String> map = new HashMap<>();

        // Insert
        map.put(101, "Arun");
        map.put(102, "Bala");
        map.put(103, "Charan");

        // Update existing key
        map.put(101, "Arun Kumar");

        // Retrieve
        System.out.println(map.get(101));

        // Default value
        System.out.println(map.getOrDefault(104, "Not Found"));

        // Check
        System.out.println(map.containsKey(102));
        System.out.println(map.containsValue("Bala"));

        // Remove
        map.remove(103);

        // Conditional insert
        map.putIfAbsent(104, "Deepak");

        // Replace
        map.replace(102, "Bala Kumar");

        System.out.println(map);
    }
}
```

## 12.5 Different ways to iterate HashMap

Consider:

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(101, "Arun");
map.put(102, "Bala");
map.put(103, "Charan");
```

**Method 1: Using keySet()**

```java
for (Integer key : map.keySet()) {
    System.out.println(key);
}
```

To get keys and values:

```java
for (Integer key : map.keySet()) {
    System.out.println(key + " " + map.get(key));
}
```

**Method 2: Using values()**

```java
for (String value : map.values()) {
    System.out.println(value);
}
```

**Method 3: Using entrySet()**

Recommended when both key and value are needed.

```java
for (Map.Entry<Integer, String> entry : map.entrySet()) {

    System.out.println(
        entry.getKey() + " " + entry.getValue()
    );
}
```

**Method 4: Using forEach()**

```java
map.forEach((key, value) ->
    System.out.println(key + " " + value)
);
```

**Method 5: Using Iterator**

```java
Iterator<Map.Entry<Integer, String>> it =
    map.entrySet().iterator();

while (it.hasNext()) {

    Map.Entry<Integer, String> entry = it.next();

    System.out.println(entry.getKey() + " " + entry.getValue());
}
```

Safe removal:

```java
while (it.hasNext()) {

    Map.Entry<Integer, String> entry = it.next();

    if (entry.getKey() == 102) {
        it.remove();
    }
}
```

## 12.6 Important HashMap tricky cases

**Case 1: Duplicate key**

```java
map.put(101, "Arun");
map.put(101, "Bala");

System.out.println(map.get(101));
```

Output:

```text
Bala
```

The existing value is replaced.

**Case 2: Duplicate values**

```java
map.put(101, "Arun");
map.put(102, "Arun");
```

Allowed. Values need not be unique.

**Case 3: Null key and null values**

```java
map.put(null, "Arun");
map.put(101, null);
map.put(102, null);
```

All are allowed in HashMap.

**Case 4: get() returns null**

```java
map.put(101, null);

System.out.println(map.get(101));
System.out.println(map.get(102));
```

Both print:

```text
null
```

You cannot determine from `get()` alone whether a key is absent or mapped to null.

Use:

```java
map.containsKey(101);
```

**Case 5: putIfAbsent()**

```java
map.put(101, null);

map.putIfAbsent(101, "Arun");

System.out.println(map.get(101));
```

Output:

```text
Arun
```

`putIfAbsent()` also inserts when the existing mapping has a null value.

---

# 13. LinkedHashMap

LinkedHashMap extends HashMap and maintains a predictable iteration order.

By default, it maintains insertion order.

Example:

```java
LinkedHashMap<Integer, String> map = new LinkedHashMap<>();

map.put(103, "Charan");
map.put(101, "Arun");
map.put(102, "Bala");

System.out.println(map);
```

Output:

```text
{103=Charan, 101=Arun, 102=Bala}
```

### Important features

- Maintains insertion order by default.
- Allows one null key.
- Allows multiple null values.
- Provides HashMap-like average lookup performance.
- Can also maintain access order.

### Access-order LinkedHashMap

Useful for implementing an LRU (Least Recently Used) cache.

```java
LinkedHashMap<Integer, String> map =
    new LinkedHashMap<>(16, 0.75f, true);

map.put(1, "A");
map.put(2, "B");
map.put(3, "C");

map.get(1);

System.out.println(map);
```

Output:

```text
{2=B, 3=C, 1=A}
```

Accessing key 1 moves it to the end.

### LRU cache example

```java
import java.util.*;

class LRUCache<K, V> extends LinkedHashMap<K, V> {

    private final int capacity;

    LRUCache(int capacity) {
        super(16, 0.75f, true);
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

Usage:

```java
LRUCache<Integer, String> cache = new LRUCache<>(3);

cache.put(1, "A");
cache.put(2, "B");
cache.put(3, "C");

cache.get(1);

cache.put(4, "D");

System.out.println(cache);
```

Output:

```text
{3=C, 1=A, 4=D}
```

Key 2 is removed because it was least recently used.

This simple implementation is not thread-safe.

---

# 14. TreeMap

TreeMap stores key-value pairs sorted according to key ordering.

Internally, it uses a Red-Black tree.

Example:

```java
TreeMap<Integer, String> map = new TreeMap<>();

map.put(103, "Charan");
map.put(101, "Arun");
map.put(102, "Bala");

System.out.println(map);
```

Output:

```text
{101=Arun, 102=Bala, 103=Charan}
```

### TreeMap methods

| Method | Description |
| --- | --- |
| `firstKey()` | Smallest key |
| `lastKey()` | Largest key |
| `higherKey(k)` | Next greater key |
| `lowerKey(k)` | Previous smaller key |
| `ceilingKey(k)` | Greater than or equal |
| `floorKey(k)` | Less than or equal |
| `pollFirstEntry()` | Removes smallest entry |
| `pollLastEntry()` | Removes largest entry |
| `headMap(k)` | Keys less than k by default |
| `tailMap(k)` | Keys greater than or equal to k |
| `subMap(a,b)` | Range from a inclusive to b exclusive |
| `descendingMap()` | Reverse-order view |

Example:

```java
TreeMap<Integer, String> map = new TreeMap<>();

map.put(10, "A");
map.put(20, "B");
map.put(30, "C");
map.put(40, "D");

System.out.println(map.firstKey());       // 10
System.out.println(map.lastKey());        // 40
System.out.println(map.higherKey(20));    // 30
System.out.println(map.lowerKey(20));     // 10
System.out.println(map.ceilingKey(25));   // 30
System.out.println(map.floorKey(25));     // 20
```

### Custom sorting in TreeMap

```java
TreeMap<Integer, String> map =
    new TreeMap<>(Comparator.reverseOrder());

map.put(10, "A");
map.put(30, "C");
map.put(20, "B");

System.out.println(map);
```

Output:

```text
{30=C, 20=B, 10=A}
```

### Tricky case: TreeMap with custom objects

TreeMap requires keys to be comparable using natural ordering or an explicitly supplied Comparator.

```java
TreeMap<Employee, String> map =
    new TreeMap<>(
        Comparator.comparingInt(e -> e.id)
    );
```

If two employees have the same ID, this comparator returns zero. TreeMap treats them as the same key for map ordering, even if `equals()` says they are different.

This is different from HashMap.

---

# 15. Overriding equals() and hashCode() for HashMap

This is another frequently asked interview question.

Suppose we use an Employee object as a HashMap key.

```java
HashMap<Employee, String> map = new HashMap<>();

map.put(new Employee(1, "Arun"), "Developer");
map.put(new Employee(1, "Arun"), "Tester");

System.out.println(map.size());
```

Without overriding `equals()` and `hashCode()`, the size is 2 because the two Employee objects are distinct references.

Let's implement them.

```java
import java.util.*;

class Employee {

    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj)
            return true;

        if (!(obj instanceof Employee))
            return false;

        Employee e = (Employee) obj;

        return id == e.id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}
```

Main:

```java
public class Main {
    public static void main(String[] args) {

        HashMap<Employee, String> map = new HashMap<>();

        map.put(new Employee(1, "Arun"), "Developer");
        map.put(new Employee(1, "Arun"), "Tester");

        System.out.println(map.size());
    }
}
```

Output:

```text
1
```

Why?

1. Both Employee objects have the same ID.
2. Their hash codes are equal.
3. `equals()` returns true.
4. HashMap identifies the same logical key.
5. The second value replaces the first value.

**Important distinction:**

HashMap uses `equals()` and `hashCode()` to identify keys, not values.

## 15.1 Mutable keys - Very important tricky case

```java
Employee e = new Employee(1, "Arun");

map.put(e, "Developer");

e.id = 2;

System.out.println(map.get(e));
```

This may return null because the object's hash code has changed after insertion.

Never modify fields used in `equals()` and `hashCode()` while the object is being used as a HashMap key or HashSet element.

Prefer immutable key classes.

---

# 16. HashMap Advanced Methods

These methods are especially useful in real-world development.

## 16.1 computeIfAbsent()

Creates a mapping only when a key is absent or currently mapped to null.

```java
HashMap<Integer, String> map = new HashMap<>();

map.computeIfAbsent(101, k -> "Arun");

System.out.println(map);
```

## 16.2 computeIfPresent()

Executes only when the key exists and has a non-null value.

```java
map.computeIfPresent(101,
    (key, value) -> value + " Kumar");
```

## 16.3 compute()

Computes a new value whether the key exists or not.

```java
map.compute(101,
    (key, value) -> value == null ? "New" : value + " Updated");
```

If the remapping function returns null, the mapping is removed.

## 16.4 merge()

Very useful for frequency counting.

```java
String[] words = {
    "Java", "Python", "Java", "C++", "Java", "Python"
};

HashMap<String, Integer> frequency = new HashMap<>();

for (String word : words) {
    frequency.merge(word, 1, Integer::sum);
}

System.out.println(frequency);
```

Result:

```text
Java=3
Python=2
C++=1
```

Alternative:

```java
frequency.put(word,
    frequency.getOrDefault(word, 0) + 1);
```

## 16.5 getOrDefault()

```java
System.out.println(map.getOrDefault(999, "Not Available"));
```

Returns the default if the key has no mapping.

Note: If the key exists and maps to null, `getOrDefault()` returns null rather than the default.

---

# 17. Collection vs Collections vs Map

| Feature | Collection | Collections | Map |
| --- | --- | --- | --- |
| Type | Interface | Utility class | Interface |
| Purpose | Stores elements | Utility algorithms | Key-value storage |
| Examples | List, Set, Queue | sort, reverse, max | HashMap, TreeMap |
| Package | java.util | java.util | java.util |

# 18. Important Interview Comparisons

## ArrayList vs LinkedList

| Feature | ArrayList | LinkedList |
| --- | --- | --- |
| Internal structure | Dynamic array | Doubly linked list |
| Random access | O(1) | O(n) |
| Adding at end | Amortized O(1) | O(1) |
| Inserting in middle | O(n) | O(n) to locate, O(1) to link |
| Memory | Less overhead | More overhead |
| Best use | Frequent access | Frequent operations at known positions |

## HashSet vs TreeSet

| Feature | HashSet | TreeSet |
| --- | --- | --- |
| Ordering | No guarantee | Sorted |
| Structure | HashMap | TreeMap |
| Search | Average O(1) | O(log n) |
| Null | One null | Generally no null with natural ordering |
| Custom ordering | Not maintained | Comparator supported |

## HashMap vs TreeMap vs LinkedHashMap

| Feature | HashMap | LinkedHashMap | TreeMap |
| --- | --- | --- | --- |
| Ordering | None guaranteed | Insertion/access | Sorted keys |
| Performance | Average O(1) | Average O(1) | O(log n) |
| Null key | One | One | Generally no |
| Internal structure | Hash table | Hash table + linked list | Red-Black tree |

## HashMap vs HashSet

- HashMap stores key-value pairs.
- HashSet stores unique elements.
- HashSet internally uses a HashMap.
- HashMap allows one null key.
- HashSet allows one null element.

---

# 19. Collection Interface - Important Methods

These methods are inherited by List, Set and Queue implementations.

| Method | Description |
| --- | --- |
| `add(e)` | Adds element |
| `addAll(c)` | Adds all elements |
| `remove(e)` | Removes element |
| `removeAll(c)` | Removes matching elements |
| `retainAll(c)` | Keeps common elements |
| `contains(e)` | Checks element |
| `containsAll(c)` | Checks all elements |
| `size()` | Number of elements |
| `isEmpty()` | Checks empty |
| `clear()` | Removes everything |
| `iterator()` | Returns iterator |
| `toArray()` | Converts to array |
| `removeIf(p)` | Removes elements matching predicate |
| `stream()` | Creates sequential stream |
| `parallelStream()` | Creates parallel stream |

### Example: Set operations

```java
Set<Integer> a = new HashSet<>(
    Arrays.asList(10, 20, 30, 40)
);

Set<Integer> b = new HashSet<>(
    Arrays.asList(30, 40, 50, 60)
);

// Union
Set<Integer> union = new HashSet<>(a);
union.addAll(b);

// Intersection
Set<Integer> intersection = new HashSet<>(a);
intersection.retainAll(b);

// Difference
Set<Integer> difference = new HashSet<>(a);
difference.removeAll(b);

System.out.println(union);
System.out.println(intersection);
System.out.println(difference);
```

Expected contents:

```text
Union:        [10, 20, 30, 40, 50, 60]
Intersection: [30, 40]
Difference:   [10, 20]
```

The iteration order shown is illustrative; HashSet does not guarantee it.

# 20. Important Advanced Collection Concepts

## 20.1 Fail-fast Iterator

Most standard ArrayList and HashMap iterators are fail-fast.

If a collection is structurally modified outside the iterator during iteration, the iterator may throw `ConcurrentModificationException`.

Example:

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(10, 20, 30));

Iterator<Integer> it = list.iterator();

while (it.hasNext()) {
    Integer n = it.next();

    list.add(40); // Unsafe
}
```

May throw:

```text
ConcurrentModificationException
```

The fail-fast mechanism is best-effort, not a synchronization guarantee.

## 20.2 Synchronized Collections

Collections provides synchronized wrappers:

```java
List<Integer> list =
    Collections.synchronizedList(new ArrayList<>());

Set<Integer> set =
    Collections.synchronizedSet(new HashSet<>());

Map<Integer, String> map =
    Collections.synchronizedMap(new HashMap<>());
```

For iteration, synchronize on the returned collection:

```java
synchronized (list) {
    for (Integer n : list) {
        System.out.println(n);
    }
}
```

## 20.3 Concurrent Collections

For multithreaded applications, Java provides:

| Class | Purpose |
| --- | --- |
| `ConcurrentHashMap` | Thread-safe Map |
| `CopyOnWriteArrayList` | Thread-safe List |
| `CopyOnWriteArraySet` | Thread-safe Set |
| `ConcurrentLinkedQueue` | Concurrent queue |
| `BlockingQueue` | Producer-consumer processing |

Example:

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();

map.put(101, "Arun");
map.put(102, "Bala");
```

Unlike HashMap, ConcurrentHashMap does not allow null keys or values.

## 20.4 Arrays.asList() vs List.of() vs ArrayList

| Feature | Arrays.asList() | List.of() | ArrayList |
| --- | --- | --- | --- |
| Fixed size | Yes | Yes | No |
| Add/remove | Not supported | Not supported | Supported |
| set() | Supported | Not supported | Supported |
| Null elements | Allowed | Not allowed | Allowed |
| Backed by array | Yes | Not necessarily | No |

Example:

```java
List<Integer> a = Arrays.asList(10, 20, 30);

a.set(0, 100);   // Valid
a.add(40);       // UnsupportedOperationException
```

```java
List<Integer> b = List.of(10, 20, 30);

b.set(0, 100);   // UnsupportedOperationException
b.add(40);       // UnsupportedOperationException
```

If you need a mutable ArrayList:

```java
List<Integer> c =
    new ArrayList<>(Arrays.asList(10, 20, 30));
```

---

# 21. Complete Sorting Reference - Java Developer Cheatsheet

| Requirement | Code |
| --- | --- |
| Integer ascending | `Collections.sort(list)` |
| Integer descending | `Collections.sort(list, Comparator.reverseOrder())` |
| String ascending | `Collections.sort(list)` |
| Object natural order | `Collections.sort(list)` |
| Object Comparator | `Collections.sort(list, comparator)` |
| Object using List.sort | `list.sort(comparator)` |
| Object using comparing | `list.sort(Comparator.comparing(Employee::getName))` |
| Numeric custom sorting | `Comparator.comparingInt(Employee::getAge)` |
| Double sorting | `Comparator.comparingDouble(Employee::getSalary)` |
| Reverse sorting | `comparator.reversed()` |
| Multiple conditions | `thenComparing()` |
| Null first | `Comparator.nullsFirst()` |
| Null last | `Comparator.nullsLast()` |
| Custom enum order | `Comparator.comparingInt(e -> e.priority.getValue())` |

# 22. Practice Problems - Basic to Advanced

Use these questions to test your knowledge. They are designed around the concepts covered above.



These are the most important concepts to master before moving to advanced Java development:

1. Collection is the parent interface of List, Set and Queue.
2. Map is a separate hierarchy.
3. ArrayList uses a dynamic array.
4. HashSet uses HashMap internally.
5. LinkedHashSet preserves insertion order.
6. TreeSet maintains sorted elements.
7. HashMap uses hashing and equality checks.
8. LinkedHashMap maintains insertion order by default.
9. TreeMap sorts keys using Comparable or Comparator.
10. Always override `equals()` and `hashCode()` consistently when defining logical equality for objects stored in hash-based collections.
11. Comparable defines natural ordering.
12. Comparator defines external/custom ordering.
13. `Comparator.comparing()` and `thenComparing()` are essential for multi-field sorting.
14. `Collections` is a utility class, not a collection interface.
15. Be careful with mutable keys, null values, raw types and concurrent modifications.

**Recommended learning order:** ArrayList → Generics → Iterators → Collections methods → Comparable → Comparator → HashSet → equals/hashCode → HashMap → LinkedHashMap → TreeMap → Advanced methods.

This sequence builds the foundation needed for Java backend development, DSA and technical interviews.

### User

lamda expression : functional interface lambda expressions predefined functional interfaces function interface, predicate functional interface consumer interface supplier interface all with example give single expression lambda multi expression from basic to advance elabore and give i know nothing about these topics

### ChatGPT

# Java Lambda Expressions & Functional Interfaces - Complete Beginner to Advanced Notes

These concepts are extremely important in modern Java development. They are used extensively in:

- Collection sorting using Comparator.
- ArrayList processing.
- Stream API.
- Filtering and transforming data.
- Spring Boot applications.
- Event handling.
- Multithreading.
- Functional programming.

We'll start from zero knowledge and gradually build up to advanced Java developer concepts.

(Java 8+ | Beginner → Advanced)

# 1. What is a Lambda Expression?

A Lambda Expression is a short way of writing an implementation of a Functional Interface without creating a separate class or writing an anonymous inner class.

In simple terms:

**Lambda expression = A concise way to implement a functional interface.**

Let's understand why it is needed.

## 1.1 Before Lambda Expressions

Suppose you want to create a method that performs an operation.

```java
interface MyInterface {
    void display();
}
```

To implement this interface, traditionally you create a class:

```java
class Demo implements MyInterface {

    @Override
    public void display() {
        System.out.println("Hello Java");
    }
}
```

Usage:

```java
public class Main {
    public static void main(String[] args) {

        Demo obj = new Demo();

        obj.display();
    }
}
```

Output:

```text
Hello Java
```

This works, but creating a separate class for a simple operation is unnecessary.

## 1.2 Using Anonymous Inner Class

Java allows us to implement an interface without creating a separate named class.

```java
public class Main {
    public static void main(String[] args) {

        MyInterface obj = new MyInterface() {

            @Override
            public void display() {
                System.out.println("Hello Java");
            }
        };

        obj.display();
    }
}
```

This is called an Anonymous Inner Class.

It reduces the need for a separate class, but the syntax is still lengthy.

## 1.3 Using Lambda Expression

Now the same implementation becomes:

```java
public class Main {
    public static void main(String[] args) {

        MyInterface obj = () -> {
            System.out.println("Hello Java");
        };

        obj.display();
    }
}
```

Output:

```text
Hello Java
```

This is a Lambda Expression.

Compare the three approaches:

**1. Traditional implementation**

```java
class Demo implements MyInterface {
    public void display() {
        System.out.println("Hello");
    }
}
```

---

**2. Anonymous inner class**

```java
MyInterface obj = new MyInterface() {
    public void display() {
        System.out.println("Hello");
    }
};
```

---

**3. Lambda expression**

```java
MyInterface obj = () -> System.out.println("Hello");
```

(Shortest implementation)

# 2. Lambda Expression Syntax

General syntax:

```java
(parameters) -> {
    // implementation
};
```

There are three important parts:

1. Parameters - Inputs to the method.
2. Arrow operator `->` - Separates parameters from the body.
3. Body - Code that executes.

Example:

```java
(a, b) -> {
    System.out.println(a + b);
}
```

Here:

- `a, b` are parameters.
- `->` is the lambda operator.
- `System.out.println(a + b)` is the body.

## 2.1 Lambda expression variations

There are several ways to write lambda expressions.

### Type 1: No parameters

```java
() -> System.out.println("Hello");
```

### Type 2: One parameter

```java
a -> System.out.println(a);
```

Parentheses are optional for a single parameter.

Also valid:

```java
(a) -> System.out.println(a);
```

### Type 3: Multiple parameters

```java
(a, b) -> System.out.println(a + b);
```

Parentheses are mandatory when there are multiple parameters.

### Type 4: Single statement

```java
(a, b) -> a + b
```

Curly braces and `return` are not required when using a single expression that returns a value.

### Type 5: Multiple statements

```java
(a, b) -> {
    int sum = a + b;
    int difference = a - b;

    System.out.println(sum);
    System.out.println(difference);
}
```

Curly braces are required for a block body.

### Type 6: Multiple statements with return

```java
(a, b) -> {
    int sum = a + b;
    return sum;
}
```

When using a block body with a return value, explicitly write `return`.

## 2.2 Important syntax differences

| Lambda | Meaning |
| --- | --- |
| `() -> 10` | No arguments, returns 10 |
| `a -> a * 2` | One argument, returns double |
| `(a,b) -> a+b` | Two arguments, returns sum |
| `a -> System.out.println(a)` | One argument, performs action |
| `() -> { ... }` | Multiple statements |
| `(a,b) -> { return a+b; }` | Multiple statements with return |

**Tricky case:**

This is invalid:

```java
(a, b) -> {
    int sum = a + b;
    sum;
}
```

A Java statement cannot simply end with a variable name like that. If a value needs to be returned, use `return sum;`.

# 3. What is a Functional Interface?

This is the most important concept to understand before using lambda expressions.

A Functional Interface is an interface that contains exactly one abstract method.

Example:

```java
@FunctionalInterface
interface Calculator {

    int add(int a, int b);

}
```

It has one abstract method: `add()`.

We can implement this interface using a lambda expression.

```java
public class Main {
    public static void main(String[] args) {

        Calculator c = (a, b) -> a + b;

        System.out.println(c.add(10, 20));
    }
}
```

Output:

```text
30
```

Understand what happens:

```java
Calculator c = (a, b) -> a + b;
```

The compiler knows:

- Calculator has one abstract method.
- That method accepts two integers.
- That method returns an integer.
- Therefore, the lambda expression implements `add()`.

You don't have to explicitly write the method name `add` in the lambda.

## 3.1 Why do we use @FunctionalInterface?

```java
@FunctionalInterface
interface MyInterface {
    void display();
}
```

`@FunctionalInterface` is an annotation that tells the compiler to verify that the interface satisfies functional-interface requirements.

If you add another abstract method:

```java
@FunctionalInterface
interface MyInterface {

    void display();

    void show();
}
```

Compilation error.

Because a functional interface cannot have two distinct abstract methods.

Technically, the annotation is optional. An interface can be a functional interface without it.

## 3.2 Can a Functional Interface contain multiple methods?

Yes!

It can contain:

- Exactly one abstract method.
- Multiple default methods.
- Multiple static methods.
- Methods inherited from Object, such as `toString()` and `equals()`.

Example:

```java
@FunctionalInterface
interface Calculator {

    int calculate(int a, int b);

    default void display() {
        System.out.println("Calculator");
    }

    static void info() {
        System.out.println("Information");
    }
}
```

This is valid.

Why?

Because only one method is an abstract method that needs to be implemented.

## 3.3 Creating your own Functional Interface

```java
@FunctionalInterface
interface MyFunction {

    void execute();
}
```

Usage:

```java
MyFunction f = () -> System.out.println("Executing");

f.execute();
```

Another example:

```java
@FunctionalInterface
interface Square {

    int calculate(int n);
}
```

Usage:

```java
Square s = n -> n * n;

System.out.println(s.calculate(5));
```

Output:

```text
25
```

Another example with multiple arguments:

```java
@FunctionalInterface
interface StringOperation {

    String combine(String a, String b);
}
```

```java
StringOperation op = (a, b) -> a + " " + b;

System.out.println(op.combine("Hello", "Java"));
```

Output:

```text
Hello Java
```

---

# 4. Predefined Functional Interfaces in Java

Java provides predefined functional interfaces inside the package:

```java
java.util.function
```

Instead of creating your own functional interfaces every time, Java provides reusable interfaces.

The four most important ones are:

# Function

T → R

Takes input and returns output.

apply()

# Predicate

T → boolean

Tests a condition.

test()

# Consumer

T → void

Consumes input, returns nothing.

accept()

# Supplier

() → T

Supplies a value without input.

get()

Let's understand each one in detail.

# 5. Function Functional Interface

## 5.1 What is Function?

`Function<T, R>` takes one input and returns one output.

It belongs to:

```java
java.util.function.Function
```

Syntax:

```java
Function<InputType, ReturnType> name = input -> result;
```

It has one abstract method:

```java
R apply(T t);
```

Here:

- `T` = Input type.
- `R` = Return type.

Think of it as:

**Input: 10**

**Function: n → n × n**

**Output: 100**

## 5.2 Basic Function example

```java
import java.util.function.Function;

public class Main {
    public static void main(String[] args) {

        Function<Integer, Integer> square = n -> n * n;

        System.out.println(square.apply(5));
        System.out.println(square.apply(10));
    }
}
```

Output:

```text
25
100
```

Explanation:

```java
Function<Integer, Integer> square = n -> n * n;
```

- Input type: Integer.
- Return type: Integer.
- `n -> n * n`: Lambda implementation.
- `apply(5)`: Executes the lambda with input 5.

## 5.3 Different Function examples

**Example 1: Integer to String**

```java
Function<Integer, String> f = n -> "Number: " + n;

System.out.println(f.apply(100));
```

Output:

```text
Number: 100
```

**Example 2: String to Integer**

```java
Function<String, Integer> f = s -> s.length();

System.out.println(f.apply("Java"));
```

Output:

```text
4
```

**Example 3: Multiple statements**

```java
Function<Integer, Integer> f = n -> {

    int result = n * n;

    if (result > 100) {
        return result;
    }

    return result + 10;
};

System.out.println(f.apply(5));
```

Output:

```text
35
```

**Example 4: Convert String to uppercase**

```java
Function<String, String> f = s -> s.toUpperCase();

System.out.println(f.apply("java developer"));
```

Output:

```text
JAVA DEVELOPER
```

## 5.4 Function methods

Function has important default and static methods.

| Method | Purpose |
| --- | --- |
| `apply()` | Executes function |
| `andThen()` | Executes current function, then another |
| `compose()` | Executes another function, then current |
| `identity()` | Returns function that returns its input |

### A. andThen()

Suppose you want:

1. Multiply a number by 2.
2. Add 10 to the result.

```java
Function<Integer, Integer> multiply = n -> n * 2;

Function<Integer, Integer> add = n -> n + 10;

Function<Integer, Integer> result =
    multiply.andThen(add);

System.out.println(result.apply(5));
```

Output:

```text
20
```

Execution:

```text
5 → multiply by 2 → 10 → add 10 → 20
```

### B. compose()

`compose()` executes the supplied function first.

```java
Function<Integer, Integer> multiply = n -> n * 2;

Function<Integer, Integer> add = n -> n + 10;

Function<Integer, Integer> result =
    multiply.compose(add);

System.out.println(result.apply(5));
```

Output:

```text
30
```

Execution:

```text
5 → add 10 → 15 → multiply by 2 → 30
```

**Difference between compose() and andThen():**

| Method | Execution order |
| --- | --- |
| `f.andThen(g)` | f first, then g |
| `f.compose(g)` | g first, then f |

### C. identity()

```java
Function<String, String> f = Function.identity();

System.out.println(f.apply("Java"));
```

Output:

```text
Java
```

It simply returns whatever is passed to it.

Useful in Streams and Map transformations.

---

# 6. Predicate Functional Interface

## 6.1 What is Predicate?

Predicate takes one input and returns a boolean value.

It is primarily used to test conditions.

Package:

```java
java.util.function.Predicate
```

Abstract method:

```java
boolean test(T t);
```

Syntax:

```java
Predicate<Type> name = value -> condition;
```

Think of Predicate as a question:

- Is the number even?
- Is the employee salary greater than 50,000?
- Does the name start with A?
- Is the age above 18?

## 6.2 Basic Predicate example

```java
import java.util.function.Predicate;

public class Main {
    public static void main(String[] args) {

        Predicate<Integer> isEven = n -> n % 2 == 0;

        System.out.println(isEven.test(10));
        System.out.println(isEven.test(15));
    }
}
```

Output:

```text
true
false
```

Notice the method:

```java
isEven.test(10);
```

Predicate uses `test()`, not `apply()`.

## 6.3 Different Predicate examples

**Example 1: Check positive number**

```java
Predicate<Integer> positive = n -> n > 0;

System.out.println(positive.test(10));
```

**Example 2: Check String length**

```java
Predicate<String> valid = s -> s.length() >= 5;

System.out.println(valid.test("Java"));
System.out.println(valid.test("Python"));
```

Output:

```text
false
true
```

**Example 3: Check employee salary**

```java
class Employee {

    String name;
    double salary;

    Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }
}
```

```java
Predicate<Employee> highSalary =
    e -> e.salary > 50000;

Employee e = new Employee("Arun", 60000);

System.out.println(highSalary.test(e));
```

Output:

```text
true
```

## 6.4 Predicate methods

Predicate provides three important logical operations.

| Method | Meaning |
| --- | --- |
| `test()` | Tests condition |
| `and()` | Logical AND |
| `or()` | Logical OR |
| `negate()` | Logical NOT |
| `isEqual()` | Static equality predicate |
| `not()` | Static negation (Java 11+) |

### A. and()

Check whether a number is positive AND even.

```java
Predicate<Integer> positive = n -> n > 0;

Predicate<Integer> even = n -> n % 2 == 0;

Predicate<Integer> result = positive.and(even);

System.out.println(result.test(10));
System.out.println(result.test(-10));
System.out.println(result.test(7));
```

Output:

```text
true
false
false
```

Both conditions must be true.

### B. or()

Check whether a number is negative OR even.

```java
Predicate<Integer> negative = n -> n < 0;

Predicate<Integer> even = n -> n % 2 == 0;

Predicate<Integer> result = negative.or(even);

System.out.println(result.test(-5));
System.out.println(result.test(7));
System.out.println(result.test(8));
```

Output:

```text
true
false
true
```

At least one condition must be true.

### C. negate()

Reverse the result.

```java
Predicate<Integer> even = n -> n % 2 == 0;

Predicate<Integer> odd = even.negate();

System.out.println(odd.test(5));
System.out.println(odd.test(6));
```

Output:

```text
true
false
```

### D. Predicate.isEqual()

```java
Predicate<String> p = Predicate.isEqual("Java");

System.out.println(p.test("Java"));
System.out.println(p.test("Python"));
```

Output:

```text
true
false
```

### E. Predicate.not() - Java 11+

```java
Predicate<String> empty = String::isEmpty;

Predicate<String> notEmpty = Predicate.not(empty);

System.out.println(notEmpty.test("Java"));
```

## 6.5 Combining multiple predicates

Consider a user registration system.

Requirements:

- Age must be at least 18.
- Salary must be above 20,000.
- Name must not be empty.

```java
class User {

    String name;
    int age;
    double salary;

    User(String name, int age, double salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
    }
}
```

```java
Predicate<User> ageCheck = u -> u.age >= 18;

Predicate<User> salaryCheck = u -> u.salary > 20000;

Predicate<User> nameCheck = u -> !u.name.isEmpty();

Predicate<User> validUser =
    ageCheck.and(salaryCheck).and(nameCheck);
```

Usage:

```java
User u = new User("Arun", 22, 30000);

System.out.println(validUser.test(u));
```

Output:

```text
true
```

This is a real-world use case of Predicate composition.

---

# 7. Consumer Functional Interface

## 7.1 What is Consumer?

Consumer accepts an input but does not return anything.

It is used when you want to perform an operation on an object.

Examples:

- Print an element.
- Store information in a database.
- Send an email.
- Log a message.
- Update an object.

Package:

```java
java.util.function.Consumer
```

Abstract method:

```java
void accept(T t);
```

Syntax:

```java
Consumer<Type> name = value -> operation;
```

Think of it as:

**Input: "Java"**

**Consumer: Print the input**

**No returned value**

## 7.2 Basic Consumer example

```java
import java.util.function.Consumer;

public class Main {
    public static void main(String[] args) {

        Consumer<String> print =
            s -> System.out.println(s);

        print.accept("Hello Java");
    }
}
```

Output:

```text
Hello Java
```

Remember:

- Function → `apply()`
- Predicate → `test()`
- Consumer → `accept()`

## 7.3 Different Consumer examples

**Example 1: Print a number**

```java
Consumer<Integer> c = n -> System.out.println(n);

c.accept(100);
```

**Example 2: Convert and print**

```java
Consumer<String> c = s -> System.out.println(s.toUpperCase());

c.accept("java");
```

**Example 3: Multiple statements**

```java
Consumer<Integer> c = n -> {

    int square = n * n;

    System.out.println("Number: " + n);
    System.out.println("Square: " + square);
};

c.accept(5);
```

Output:

```text
Number: 5
Square: 25
```

## 7.4 Consumer methods

Consumer provides:

- `accept()`
- `andThen()`

### andThen()

Execute one Consumer and then another Consumer.

```java
Consumer<String> first =
    s -> System.out.println("Name: " + s);

Consumer<String> second =
    s -> System.out.println("Length: " + s.length());

Consumer<String> result = first.andThen(second);

result.accept("Java");
```

Output:

```text
Name: Java
Length: 4
```

Execution:

```text
Input → First Consumer → Second Consumer
```

Important: If the first Consumer throws an exception, the second one is not executed.

## 7.5 Consumer with ArrayList

This is commonly used in Java development.

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(10, 20, 30, 40));

Consumer<Integer> c =
    n -> System.out.println(n * n);

list.forEach(c);
```

Output:

```text
100
400
900
1600
```

You can also directly write:

```java
list.forEach(n -> System.out.println(n * n));
```

---

# 8. Supplier Functional Interface

## 8.1 What is Supplier?

Supplier does not take any input but returns a value.

Package:

```java
java.util.function.Supplier
```

Abstract method:

```java
T get();
```

Syntax:

```java
Supplier<ReturnType> name = () -> value;
```

Think of it as a value provider.

**Supplier**

**Returns: "Hello Java"**

## 8.2 Basic Supplier example

```java
import java.util.function.Supplier;

public class Main {
    public static void main(String[] args) {

        Supplier<String> s = () -> "Hello Java";

        System.out.println(s.get());
    }
}
```

Output:

```text
Hello Java
```

Notice that Supplier uses `get()`.

## 8.3 Different Supplier examples

**Example 1: Generate random number**

```java
Supplier<Double> s = () -> Math.random();

System.out.println(s.get());
```

**Example 2: Generate current date**

```java
Supplier<LocalDate> s = () -> LocalDate.now();

System.out.println(s.get());
```

Import:

```java
import java.time.LocalDate;
```

**Example 3: Generate a new object**

```java
Supplier<ArrayList<Integer>> s = () -> new ArrayList<>();

ArrayList<Integer> list = s.get();

list.add(10);
list.add(20);

System.out.println(list);
```

Output:

```text
[10, 20]
```

Each call to `get()` executes the lambda again, so this Supplier creates a new ArrayList each time.

## 8.4 Supplier with multiple statements

```java
Supplier<Integer> s = () -> {

    int a = 10;
    int b = 20;

    int result = a + b;

    return result;
};

System.out.println(s.get());
```

Output:

```text
30
```

Supplier has no `andThen()` or `compose()` method like Function. It simply supplies a result using `get()`.

---

# 9. Comparison of Function, Predicate, Consumer and Supplier

This is the most important revision table.

| Feature | Function | Predicate | Consumer | Supplier |
| --- | --- | --- | --- | --- |
| Input | One | One | One | None |
| Output | Yes | Boolean | No | Yes |
| Return type | R | boolean | void | T |
| Main method | `apply()` | `test()` | `accept()` | `get()` |
| Main purpose | Transform | Test | Perform action | Generate value |

### Remember with these examples

```java
// FUNCTION: Input -> Output
Function<Integer, Integer> f = n -> n * 2;
f.apply(10);       // 20

// PREDICATE: Input -> Boolean
Predicate<Integer> p = n -> n > 10;
p.test(20);        // true

// CONSUMER: Input -> No output
Consumer<Integer> c = n -> System.out.println(n);
c.accept(20);      // Prints 20

// SUPPLIER: No input -> Output
Supplier<Integer> s = () -> 100;
s.get();           // 100
```

# 10. Other Predefined Functional Interfaces

Java provides more functional interfaces than just the four we discussed.

The following are especially important.

## 10.1 BiFunction

BiFunction accepts two inputs and returns one output.

```java
BiFunction<Integer, Integer, Integer> add =
    (a, b) -> a + b;

System.out.println(add.apply(10, 20));
```

Output:

```text
30
```

Syntax:

```java
BiFunction<T, U, R>
```

Abstract method:

```java
R apply(T t, U u);
```

Example: Combine two strings.

```java
BiFunction<String, String, String> combine =
    (a, b) -> a + " " + b;

System.out.println(combine.apply("Hello", "Java"));
```

Output:

```text
Hello Java
```

## 10.2 BiPredicate

Accepts two inputs and returns boolean.

```java
BiPredicate<Integer, Integer> greater =
    (a, b) -> a > b;

System.out.println(greater.test(20, 10));
```

Output:

```text
true
```

Example: Check whether two strings are equal.

```java
BiPredicate<String, String> same =
    (a, b) -> a.equals(b);
```

## 10.3 BiConsumer

Accepts two inputs and returns nothing.

```java
BiConsumer<String, Integer> display =
    (name, age) -> System.out.println(name + " " + age);

display.accept("Arun", 22);
```

Output:

```text
Arun 22
```

Useful for iterating through HashMap entries:

```java
map.forEach((key, value) ->
    System.out.println(key + " " + value)
);
```

## 10.4 UnaryOperator

UnaryOperator accepts one input and returns the same type.

It extends Function.

```java
UnaryOperator<Integer> square = n -> n * n;

System.out.println(square.apply(5));
```

Output:

```text
25
```

Declaration:

```java
UnaryOperator<T>
```

Equivalent to:

```java
Function<T, T>
```

## 10.5 BinaryOperator

BinaryOperator accepts two inputs of the same type and returns the same type.

It extends BiFunction.

```java
BinaryOperator<Integer> add = (a, b) -> a + b;

System.out.println(add.apply(10, 20));
```

Output:

```text
30
```

Declaration:

```java
BinaryOperator<T>
```

Equivalent to:

```java
BiFunction<T, T, T>
```

## 10.6 Complete comparison

| Interface | Inputs | Output | Main method |
| --- | --- | --- | --- |
| Function | 1 | Any type R | apply |
| Predicate | 1 | boolean | test |
| Consumer | 1 | void | accept |
| Supplier | 0 | Any type T | get |
| BiFunction | 2 | Any type R | apply |
| BiPredicate | 2 | boolean | test |
| BiConsumer | 2 | void | accept |
| UnaryOperator | 1 | Same type | apply |
| BinaryOperator | 2 | Same type | apply |

# 11. Lambda Expressions with Collections

Now let's connect these concepts with ArrayList, Set and Map.

This is where lambda expressions become really useful.

## 11.1 ArrayList with Predicate - Filtering

Suppose you want only even numbers.

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(10, 15, 20, 25, 30, 35));

Predicate<Integer> even = n -> n % 2 == 0;

for (Integer n : list) {

    if (even.test(n)) {
        System.out.println(n);
    }
}
```

Output:

```text
10
20
30
```

Using `removeIf()`:

```java
list.removeIf(n -> n % 2 != 0);
```

This removes all odd numbers from the original list.

## 11.2 ArrayList with Function - Transformation

Suppose you want to square every number.

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));

Function<Integer, Integer> square = n -> n * n;

ArrayList<Integer> result = new ArrayList<>();

for (Integer n : list) {
    result.add(square.apply(n));
}

System.out.println(result);
```

Output:

```text
[1, 4, 9, 16, 25]
```

## 11.3 ArrayList with Consumer - Processing

```java
ArrayList<String> names =
    new ArrayList<>(Arrays.asList("Arun", "Bala", "Charan"));

Consumer<String> print =
    name -> System.out.println("Hello " + name);

names.forEach(print);
```

Output:

```text
Hello Arun
Hello Bala
Hello Charan
```

## 11.4 ArrayList with Supplier - Object generation

```java
Supplier<Integer> randomNumber =
    () -> new Random().nextInt(100);

ArrayList<Integer> list = new ArrayList<>();

for (int i = 0; i < 5; i++) {
    list.add(randomNumber.get());
}

System.out.println(list);
```

Every call to `get()` generates a new random number.

## 11.5 HashMap with BiConsumer

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(101, "Arun");
map.put(102, "Bala");
map.put(103, "Charan");

BiConsumer<Integer, String> print =
    (id, name) -> System.out.println(id + " " + name);

map.forEach(print);
```

## 11.6 Comparator is also a Functional Interface

Remember your previous Collections topic.

Comparator has one abstract method:

```java
int compare(T o1, T o2);
```

Therefore, it is a functional interface.

Example:

```java
Comparator<Integer> c = (a, b) -> a - b;

ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(40, 10, 30, 20));

list.sort(c);

System.out.println(list);
```

Output:

```text
[10, 20, 30, 40]
```

Safer for integer comparison:

```java
Comparator<Integer> c = (a, b) -> Integer.compare(a, b);
```

Using `comparing()`:

```java
list.sort(Comparator.comparing(n -> n));
```

# 12. Method References in Java

Method references are a shorter form of lambda expressions when the lambda simply calls an existing method.

Operator:

```java
::
```

There are four major types.

## 12.1 Static method reference

Lambda:

```java
Function<String, Integer> f =
    s -> Integer.parseInt(s);
```

Method reference:

```java
Function<String, Integer> f =
    Integer::parseInt;
```

Both perform the same operation.

Another example:

```java
Consumer<String> c = System.out::println;

c.accept("Hello Java");
```

## 12.2 Instance method reference of a particular object

```java
class Demo {

    void display(String s) {
        System.out.println(s);
    }
}
```

```java
Demo d = new Demo();

Consumer<String> c = d::display;

c.accept("Hello");
```

Here `d` is the existing object whose method will be called.

## 12.3 Instance method reference of an arbitrary object

```java
Function<String, String> f = s -> s.toUpperCase();
```

Equivalent:

```java
Function<String, String> f = String::toUpperCase;
```

The object supplied as input becomes the object on which the method is invoked.

## 12.4 Constructor reference

```java
Supplier<ArrayList<Integer>> s = ArrayList::new;

ArrayList<Integer> list = s.get();
```

Equivalent:

```java
Supplier<ArrayList<Integer>> s =
    () -> new ArrayList<>();
```

### Method reference revision

| Type | Example |
| --- | --- |
| Static method | `Integer::parseInt` |
| Particular object method | `obj::display` |
| Arbitrary object method | `String::toUpperCase` |
| Constructor | `ArrayList::new` |

---

# 13. Variable Scope and Lambda Expressions

This is an important tricky interview topic.

## 13.1 Local variables in Lambda

```java
public class Main {

    public static void main(String[] args) {

        int x = 10;

        Function<Integer, Integer> f = n -> n + x;

        System.out.println(f.apply(5));
    }
}
```

Output:

```text
15
```

This is valid.

But:

```java
int x = 10;

Function<Integer, Integer> f = n -> n + x;

x = 20;
```

Compilation error.

Why?

A local variable captured by a lambda must be final or effectively final.

### What is effectively final?

A variable is effectively final if it is assigned once and never reassigned.

Valid:

```java
int x = 10;

Function<Integer, Integer> f = n -> n + x;
```

Invalid:

```java
int x = 10;

x = 20;

Function<Integer, Integer> f = n -> n + x;
```

## 13.2 Instance variables can be modified

```java
class Demo {

    int x = 10;

    void display() {

        Consumer<Integer> c = n -> {
            x = x + n;
        };

        c.accept(5);

        System.out.println(x);
    }
}
```

Output:

```text
15
```

Instance fields do not have the effectively-final restriction.

## 13.3 Lambda vs Anonymous Inner Class - this keyword

One important difference:

In a lambda expression, `this` refers to the enclosing object.

In an anonymous inner class, `this` refers to the anonymous inner-class object.

This matters when accessing instance variables and methods.

---

# 14. Advanced Lambda Concepts

## 14.1 Nested Lambda Expressions

You can use one lambda inside another lambda.

```java
Function<Integer, Function<Integer, Integer>> add =
    a -> b -> a + b;

System.out.println(add.apply(10).apply(20));
```

Output:

```text
30
```

Explanation:

- First `apply(10)` supplies the first input.
- It returns another Function.
- Second `apply(20)` supplies the second input.
- The result is 30.

This is called currying.

## 14.2 Lambda returning another lambda

```java
Function<String, Predicate<String>> startsWith =
    prefix -> name -> name.startsWith(prefix);

Predicate<String> p = startsWith.apply("A");

System.out.println(p.test("Arun"));
System.out.println(p.test("Bala"));
```

Output:

```text
true
false
```

This is useful when you want to create reusable filtering conditions.

## 14.3 Primitive Functional Interfaces

The normal generic interfaces use wrapper types.

For example:

```java
Function<Integer, Integer> f = n -> n * 2;
```

This can involve boxing and unboxing between `int` and `Integer`.

Java provides specialized functional interfaces for primitive values.

| Interface | Purpose |
| --- | --- |
| `IntFunction<R>` | int input, R output |
| `ToIntFunction<T>` | T input, int output |
| `IntPredicate` | int input, boolean output |
| `IntConsumer` | int input, void output |
| `IntSupplier` | no input, int output |
| `IntUnaryOperator` | int input, int output |
| `IntBinaryOperator` | two int inputs, int output |
| `LongPredicate` | long input, boolean output |
| `DoubleConsumer` | double input, void output |

Example:

```java
IntPredicate even = n -> n % 2 == 0;

System.out.println(even.test(10));
```

Another:

```java
IntUnaryOperator square = n -> n * n;

System.out.println(square.applyAsInt(5));
```

Another:

```java
ToIntFunction<String> length = s -> s.length();

System.out.println(length.applyAsInt("Java"));
```

These can avoid unnecessary boxing and unboxing.

## 14.4 Handling exceptions in Lambda Expressions

Consider:

```java
Function<String, Integer> f =
    s -> Integer.parseInt(s);
```

If the String contains invalid numeric data, `NumberFormatException` occurs.

You can handle it inside the lambda:

```java
Function<String, Integer> f = s -> {

    try {
        return Integer.parseInt(s);
    }
    catch (NumberFormatException e) {
        return 0;
    }
};
```

Usage:

```java
System.out.println(f.apply("100"));
System.out.println(f.apply("Java"));
```

Output:

```text
100
0
```

Important:

- Standard functional interfaces generally do not declare checked exceptions.
- Checked exceptions must be handled inside the lambda or through a custom functional interface.
- Runtime exceptions can propagate normally.

# 15. Lambda Expressions with Stream API

Lambda expressions are heavily used with Streams.

A Stream processes collections in a functional style.

Suppose:

```java
ArrayList<Integer> list =
    new ArrayList<>(Arrays.asList(10, 15, 20, 25, 30, 35));
```

## 15.1 filter() - Uses Predicate

```java
list.stream()
    .filter(n -> n % 2 == 0)
    .forEach(System.out::println);
```

Output:

```text
10
20
30
```

`filter()` accepts a Predicate.

## 15.2 map() - Uses Function

```java
list.stream()
    .map(n -> n * n)
    .forEach(System.out::println);
```

Output:

```text
100
225
400
625
900
1225
```

`map()` accepts a Function.

## 15.3 forEach() - Uses Consumer

```java
list.stream()
    .forEach(n -> System.out.println(n));
```

`forEach()` accepts a Consumer.

## 15.4 orElseGet() - Uses Supplier

```java
Optional<Integer> result =
    list.stream()
        .filter(n -> n > 100)
        .findFirst();

int value = result.orElseGet(() -> 0);

System.out.println(value);
```

Output:

```text
0
```

`orElseGet()` accepts a Supplier.

## 15.5 Complete example combining all four

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class Main {

    public static void main(String[] args) {

        ArrayList<Integer> list =
            new ArrayList<>(Arrays.asList(10, 15, 20, 25, 30, 35));

        // Predicate
        Predicate<Integer> even = n -> n % 2 == 0;

        // Function
        Function<Integer, Integer> square = n -> n * n;

        // Consumer
        Consumer<Integer> print = n -> System.out.println(n);

        // Supplier
        Supplier<Integer> defaultValue = () -> 0;

        Integer result = list.stream()

            .filter(even)

            .map(square)

            .findFirst()

            .orElseGet(defaultValue);

        System.out.println("First squared even number: " + result);

        list.stream()
            .filter(even)
            .map(square)
            .forEach(print);
    }
}
```

Output:

```text
First squared even number: 100
100
400
900
```

Understand the flow:

**ArrayList**

10, 15, 20, 25, 30, 35

**filter() - Predicate**

Keep even numbers

**map() - Function**

Square each number

**forEach() - Consumer**

Print the result

This is the foundation of Java Stream API.

---

# 16. Common Tricky Cases and Interview Questions

### 1. Can we use a lambda expression without a Functional Interface?

No, a lambda expression needs a target functional interface type to determine its parameter and return types.

```java
Runnable r = () -> System.out.println("Hello");
```

### 2. Can a functional interface have a default method?

Yes.

```java
@FunctionalInterface
interface Demo {

    void show();

    default void display() {
        System.out.println("Display");
    }
}
```

### 3. Can a functional interface have a static method?

Yes.

```java
@FunctionalInterface
interface Demo {

    void show();

    static void print() {
        System.out.println("Static");
    }
}
```

### 4. Can we have two abstract methods?

Not if both are distinct abstract methods that need implementation.

```java
@FunctionalInterface
interface Demo {

    void show();

    void display(); // Compilation error
}
```

### 5. Can lambda expressions access local variables?

Yes, provided captured local variables are final or effectively final.

### 6. Can lambda expressions modify instance variables?

Yes.

### 7. What is the difference between apply(), test(), accept() and get()?

| Method | Interface |
| --- | --- |
| `apply()` | Function |
| `test()` | Predicate |
| `accept()` | Consumer |
| `get()` | Supplier |

### 8. Can we use multiple statements in a lambda?

Yes, using curly braces.

```java
Function<Integer, Integer> f = n -> {

    int a = n * 2;
    int b = a + 10;

    return b;
};
```

### 9. What happens if a Consumer is chained using andThen()?

The first Consumer executes, followed by the second Consumer.

### 10. Difference between map() and filter()?

| map() | filter() |
| --- | --- |
| Transforms elements | Filters elements |
| Uses Function | Uses Predicate |
| Output can have different type | Output retains element type |
| One output per input normally | Zero or one retained element per input |

### 11. Is Comparator a Functional Interface?

Yes. It has one abstract method `compare()`.

### 12. Can lambda expressions throw exceptions?

Yes. Runtime exceptions can be thrown normally. Checked exceptions must be handled or declared through a suitable custom functional interface.

### 13. Is a lambda expression an anonymous class?

No. A lambda expression is a distinct language feature. The JVM commonly implements lambda expressions using `invokedynamic` and method handles rather than creating an anonymous inner class in the traditional way.

### 14. What is the difference between Function and UnaryOperator?

```java
Function<Integer, String> f = n -> "Number " + n;
```

Input and output types can differ.

```java
UnaryOperator<Integer> u = n -> n * 2;
```

Input and output types must be the same.

---

# 17. Complete Revision Cheatsheet

**Four main functional interfaces**

```java
Function<Integer,Integer> f = n -> n * 2;
Predicate<Integer> p = n -> n > 10;
Consumer<Integer> c = n -> System.out.println(n);
Supplier<Integer> s = () -> 100;
```

---

**Methods**

```java
f.apply(10);
p.test(10);
c.accept(10);
s.get();
```

---

**Composition**

```java
f.andThen(g);
f.compose(g);

p.and(q);
p.or(q);
p.negate();

c.andThen(d);
```

---

**Collection integration**

```java
list.removeIf(n -> n < 10);

list.forEach(n -> System.out.println(n));

list.sort((a, b) -> Integer.compare(a, b));

list.stream()
    .filter(n -> n > 10)
    .map(n -> n * 2)
    .forEach(System.out::println);
```

# 18. Practice Problems - Basic to Advanced

Try solving these without looking at the examples.



[Reset tracker]

## 19. Recommended learning sequence

Since these concepts form the foundation for Streams and modern Java backend development, learn them in this order:

| Order | Topic | Priority |
| --- | --- | --- |
| 1 | Lambda syntax | Essential |
| 2 | Functional Interface | Essential |
| 3 | Function | Essential |
| 4 | Predicate | Essential |
| 5 | Consumer | Essential |
| 6 | Supplier | Essential |
| 7 | BiFunction, BiPredicate, BiConsumer | High |
| 8 | UnaryOperator, BinaryOperator | High |
| 9 | Method References | High |
| 10 | Lambda variable scope | High |
| 11 | Primitive Functional Interfaces | Medium |
| 12 | Stream API integration | Essential |

**One important distinction to remember:**

- Lambda tells Java *how to implement an operation*.
- Functional Interface defines *what operation must be implemented*.
- Predefined functional interfaces provide *reusable contracts*.
- Streams use these functional interfaces to *process collections declaratively*.

Once you understand these four ideas, Java 8+ functional programming becomes much easier.

### User

springboot add get all update delete get simple crud operations @Entity dto also @Repository @Service command line runner simple give code for each dont miss single spring data jpa hsql db do using optional if optional empty non empty add in repository like that no rest api just crud operations only

### ChatGPT

# Spring Boot CRUD using Spring Data JPA + HSQLDB

We’ll build a **simple command-line Spring Boot application** with complete CRUD operations:

1. Add employee
2. Get all employees
3. Get employee by ID using `Optional`
4. Update employee using `Optional`
5. Delete employee using `Optional`

No REST controller, no API endpoints. We’ll execute everything using `CommandLineRunner`.

## 1. Project structure

```text
springboot-crud/
 └── src/main/
     ├── java/com/example/crud/
     │   ├── CrudApplication.java
     │   ├── entity/
     │   │   └── Employee.java
     │   ├── dto/
     │   │   └── EmployeeDTO.java
     │   ├── repository/
     │   │   └── EmployeeRepository.java
     │   └── service/
     │       └── EmployeeService.java
     └── resources/
         └── application.properties
```

## 2. Dependencies

Use Spring Boot with these dependencies:

- Spring Data JPA
- HSQLDB
- Spring Boot Starter

For Maven, add these dependencies inside `pom.xml`:

```xml
<dependencies>
    <!-- Spring Boot application -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- HSQLDB -->
    <dependency>
        <groupId>org.hsqldb</groupId>
        <artifactId>hsqldb</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

Use the Spring Boot parent/version generated by Spring Initializr.

## 3. application.properties

### `application.properties`

```properties
# HSQLDB in-memory database
spring.datasource.url=jdbc:hsqldb:mem:employeedb
spring.datasource.driver-class-name=org.hsqldb.jdbc.JDBCDriver
spring.datasource.username=SA
spring.datasource.password=

# Hibernate / JPA
spring.jpa.database-platform=org.hibernate.dialect.HSQLDialect
spring.jpa.hibernate.ddl-auto=create-drop

# Display SQL queries
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

`create-drop` creates the tables when the application starts and drops them when it shuts down. Since this is an in-memory database, data is not retained after shutdown.

## 4. Entity class

**Employee.java**

```java
package com.example.crud.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "employees")
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String department;

    private double salary;

    public Employee() {
    }

    public Employee(String name, String department, double salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    // Getters and setters

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDepartment() {
        return department;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public double getSalary() {
        return salary;
    }

    public void setSalary(double salary) {
        this.salary = salary;
    }

    @Override
    public String toString() {
        return "Employee{" +
                "id=" + id +
                ", name='" + name + '\'' +
                ", department='" + department + '\'' +
                ", salary=" + salary +
                '}';
    }
}
```

**Important annotations:**

| Annotation | Purpose |
| --- | --- |
| `@Entity` | Marks the class as a JPA entity |
| `@Table` | Specifies the database table name |
| `@Id` | Specifies the primary key |
| `@GeneratedValue` | Automatically generates the ID |
| `@Column` | Customizes a column (optional) |

For Spring Boot 3.x, use `jakarta.persistence.*`. For Spring Boot 2.x, use `javax.persistence.*`.

## 5. DTO class

**EmployeeDTO.java**

DTO means Data Transfer Object. It carries data between the service and the caller without exposing the entity directly.

```java
package com.example.crud.dto;

public class EmployeeDTO {

    private Long id;
    private String name;
    private String department;
    private double salary;

    public EmployeeDTO() {
    }

    public EmployeeDTO(Long id, String name,
                       String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    // Getters and setters

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDepartment() {
        return department;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public double getSalary() {
        return salary;
    }

    public void setSalary(double salary) {
        this.salary = salary;
    }

    @Override
    public String toString() {
        return "EmployeeDTO{" +
                "id=" + id +
                ", name='" + name + '\'' +
                ", department='" + department + '\'' +
                ", salary=" + salary +
                '}';
    }
}
```

## 6. Repository layer

**EmployeeRepository.java**

```java
package com.example.crud.repository;

import com.example.crud.entity.Employee;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

}
```

You don't need to implement the methods yourself. `JpaRepository` provides CRUD operations.

| Method | Purpose | Return type |
| --- | --- | --- |
| `save(entity)` | Insert or update | `Employee` |
| `findAll()` | Get all records | `List<Employee>` |
| `findById(id)` | Find by primary key | `Optional<Employee>` |
| `existsById(id)` | Check whether ID exists | `boolean` |
| `deleteById(id)` | Delete by ID | `void` |
| `delete(entity)` | Delete entity | `void` |
| `count()` | Count records | `long` |

**Important Optional point:**

```java
Optional<Employee> employee = repository.findById(1L);
```

- If the employee exists, the Optional contains the employee.
- If the employee doesn't exist, it returns `Optional.empty()`.
- `findById()` does not return `null`.

## 7. Service layer

This is where we implement the CRUD business logic and convert between Entity and DTO.

**EmployeeService.java**

```java
package com.example.crud.service;

import com.example.crud.dto.EmployeeDTO;
import com.example.crud.entity.Employee;
import com.example.crud.repository.EmployeeRepository;

import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;
import java.util.stream.Collectors;

@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    // ENTITY TO DTO CONVERSION
    private EmployeeDTO convertToDTO(Employee employee) {

        return new EmployeeDTO(
                employee.getId(),
                employee.getName(),
                employee.getDepartment(),
                employee.getSalary()
        );
    }

    // DTO TO ENTITY CONVERSION
    private Employee convertToEntity(EmployeeDTO dto) {

        return new Employee(
                dto.getName(),
                dto.getDepartment(),
                dto.getSalary()
        );
    }

    // 1. ADD EMPLOYEE
    public EmployeeDTO addEmployee(EmployeeDTO dto) {

        Employee employee = convertToEntity(dto);

        Employee savedEmployee = repository.save(employee);

        return convertToDTO(savedEmployee);
    }

    // 2. GET ALL EMPLOYEES
    public List<EmployeeDTO> getAllEmployees() {

        List<Employee> employees = repository.findAll();

        return employees.stream()
                .map(this::convertToDTO)
                .collect(Collectors.toList());
    }

    // 3. GET EMPLOYEE BY ID
    public Optional<EmployeeDTO> getEmployeeById(Long id) {

        Optional<Employee> optional = repository.findById(id);

        if (optional.isPresent()) {

            Employee employee = optional.get();

            return Optional.of(convertToDTO(employee));

        } else {

            return Optional.empty();
        }
    }

    // 4. UPDATE EMPLOYEE
    public Optional<EmployeeDTO> updateEmployee(
            Long id, EmployeeDTO dto) {

        Optional<Employee> optional = repository.findById(id);

        if (optional.isPresent()) {

            Employee employee = optional.get();

            employee.setName(dto.getName());
            employee.setDepartment(dto.getDepartment());
            employee.setSalary(dto.getSalary());

            Employee updatedEmployee = repository.save(employee);

            return Optional.of(convertToDTO(updatedEmployee));

        } else {

            return Optional.empty();
        }
    }

    // 5. DELETE EMPLOYEE
    public boolean deleteEmployee(Long id) {

        Optional<Employee> optional = repository.findById(id);

        if (optional.isPresent()) {

            Employee employee = optional.get();

            repository.delete(employee);

            return true;

        } else {

            return false;
        }
    }
}
```

## 8. CommandLineRunner - Execute CRUD operations

`CommandLineRunner` executes code automatically after the Spring application starts.

**CrudApplication.java**

```java
package com.example.crud;

import com.example.crud.dto.EmployeeDTO;
import com.example.crud.service.EmployeeService;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.util.List;
import java.util.Optional;

@SpringBootApplication
public class CrudApplication implements CommandLineRunner {

    private final EmployeeService service;

    public CrudApplication(EmployeeService service) {
        this.service = service;
    }

    public static void main(String[] args) {

        SpringApplication.run(CrudApplication.class, args);
    }

    @Override
    public void run(String... args) throws Exception {

        // 1. ADD EMPLOYEES

        System.out.println("\n--- ADD EMPLOYEES ---");

        EmployeeDTO emp1 = new EmployeeDTO(
                null, "Arun", "IT", 50000
        );

        EmployeeDTO emp2 = new EmployeeDTO(
                null, "Kumar", "HR", 40000
        );

        EmployeeDTO saved1 = service.addEmployee(emp1);
        EmployeeDTO saved2 = service.addEmployee(emp2);

        System.out.println("Added: " + saved1);
        System.out.println("Added: " + saved2);

        // 2. GET ALL EMPLOYEES

        System.out.println("\n--- GET ALL EMPLOYEES ---");

        List<EmployeeDTO> employees = service.getAllEmployees();

        employees.forEach(System.out::println);

        // 3. GET EMPLOYEE BY ID

        System.out.println("\n--- GET EMPLOYEE BY ID ---");

        Optional<EmployeeDTO> optional =
                service.getEmployeeById(saved1.getId());

        if (optional.isPresent()) {

            System.out.println("Employee found: " + optional.get());

        } else {

            System.out.println("Employee not found");
        }

        // 4. UPDATE EMPLOYEE

        System.out.println("\n--- UPDATE EMPLOYEE ---");

        EmployeeDTO updateDTO = new EmployeeDTO(
                null, "Arun Kumar", "Development", 65000
        );

        Optional<EmployeeDTO> updated =
                service.updateEmployee(saved1.getId(), updateDTO);

        if (updated.isPresent()) {

            System.out.println("Updated: " + updated.get());

        } else {

            System.out.println("Employee not found. Cannot update.");
        }

        // 5. DELETE EMPLOYEE

        System.out.println("\n--- DELETE EMPLOYEE ---");

        boolean deleted = service.deleteEmployee(saved2.getId());

        if (deleted) {

            System.out.println("Employee deleted successfully");

        } else {

            System.out.println("Employee not found. Cannot delete.");
        }

        // 6. GET ALL AFTER UPDATE AND DELETE

        System.out.println("\n--- FINAL EMPLOYEE LIST ---");

        service.getAllEmployees().forEach(System.out::println);
    }
}
```

## 9. Understanding Optional - Important for CRUD

Spring Data JPA's `findById()` returns `Optional<Employee>`.

Here are three common ways to handle it.

**Method 1: isPresent() and get()**

```java
Optional<Employee> optional = repository.findById(1L);

if (optional.isPresent()) {
    Employee employee = optional.get();
    System.out.println(employee);
} else {
    System.out.println("Not found");
}
```

**Method 2: ifPresentOrElse()**

```java
repository.findById(1L)
    .ifPresentOrElse(
        employee -> System.out.println(employee),
        () -> System.out.println("Not found")
    );
```

**Method 3: orElse()**

```java
Employee employee = repository.findById(1L)
        .orElse(null);

if (employee != null) {
    System.out.println(employee);
} else {
    System.out.println("Not found");
}
```

`orElse()` returns the existing value or the fallback value. You can also use `orElseThrow()` when a missing record should cause an exception.

### Optional methods to remember

| Method | Description |
| --- | --- |
| `isPresent()` | Checks whether a value exists |
| `isEmpty()` | Checks whether a value is absent |
| `get()` | Retrieves the value |
| `orElse(value)` | Returns value or fallback |
| `orElseGet(supplier)` | Returns value or lazily generates fallback |
| `orElseThrow()` | Throws exception if empty |
| `ifPresent(consumer)` | Executes code if present |
| `ifPresentOrElse()` | Handles both present and empty cases |
| `map(function)` | Transforms the contained value |
| `filter(predicate)` | Keeps the value only if condition matches |

## 10. CRUD flow - Understand the architecture

**CommandLineRunner**

Calls service methods

**EmployeeService**

Business logic, Optional handling, Entity ↔ DTO conversion

**EmployeeRepository**

JpaRepository CRUD methods

**HSQLDB**

Employees table

## 11. Quick CRUD revision

| Operation | Repository method | Service logic |
| --- | --- | --- |
| Add | `save()` | DTO → Entity → save → DTO |
| Get all | `findAll()` | Entity list → DTO list |
| Get by ID | `findById()` | Optional present/empty |
| Update | `findById()` + `save()` | Find → modify fields → save |
| Delete | `findById()` + `delete()` | Find → delete or return false |

**Important points:**

- `save()` handles both insert and update depending on the entity's ID and persistence state.
- `findById()` returns an `Optional`, not an entity directly.
- `findAll()` returns a `List`, which can be empty.
- `deleteById()` does not give you a boolean indicating whether a record existed. Checking `findById()` first gives you that control.
- DTOs are not database tables; entities are mapped to database tables.
- `@Repository` is optional when extending `JpaRepository` because Spring Data automatically creates the repository bean, but keeping it is fine for clarity.

**Run the application:**

```bash
mvn spring-boot:run
```

This gives you a complete Spring Boot + Spring Data JPA + HSQLDB CRUD application without REST APIs.

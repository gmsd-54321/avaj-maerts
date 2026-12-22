> https://chatgpt.com/c/6b2ab0b5-670c-83ee-80e9-e468cb8495a7

# java notes

### User

just explain what i say from basic to advanced dont go more topics just these topics only
enum defnition syntax declaration using in if switch for loop values ordinal and then enum 1 more variable like small(1) and how can u use that in sorting array list comparator for sorting based on enum explain underlying concepts behind it also

### ChatGPT

# Java Enum - From Basic to Advanced

An **enum (enumeration)** in Java is a special data type used to represent a fixed set of predefined constants.

For example:

- Days of a week: MONDAY, TUESDAY, WEDNESDAY...
- Directions: NORTH, SOUTH, EAST, WEST.
- Sizes: SMALL, MEDIUM, LARGE.
- Order status: PENDING, PROCESSING, COMPLETED.

Instead of storing these values as strings or integers, we can use an enum.

## 1. Enum definition and syntax

**Definition:** An enum is a special Java type that represents a collection of fixed, named constants.

Syntax:

```java
enum EnumName {
    CONSTANT1,
    CONSTANT2,
    CONSTANT3
}
```

Example:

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

Here:

- `Day` is the enum type.
- `MONDAY`, `TUESDAY`, etc. are enum constants.
- Enum constants are implicitly `public static final`.
- Each constant is an object of the `Day` enum type.

### Declaring an enum variable

```java
enum Day {
    MONDAY, TUESDAY, WEDNESDAY
}

public class Main {
    public static void main(String[] args) {

        Day today = Day.MONDAY;

        System.out.println(today);
    }
}
```

Output:

```text
MONDAY
```

Understand:

```java
Day today = Day.MONDAY;
```

- `Day` → Data type.
- `today` → Variable name.
- `Day.MONDAY` → Enum constant assigned to the variable.

Unlike a String, you cannot assign an arbitrary value.

```java
Day today = Day.MONDAY;  // Valid

// Day today = "MONDAY"; // Invalid
// Day today = Day.JANUARY; // Invalid
```

This is called **type safety**.

---

## 2. Using enum inside if-else

You can compare enum constants using `==`.

Example:

```java
enum Day {
    MONDAY, TUESDAY, WEDNESDAY
}

public class Main {
    public static void main(String[] args) {

        Day today = Day.MONDAY;

        if (today == Day.MONDAY) {
            System.out.println("Start of working week");
        }
        else if (today == Day.TUESDAY) {
            System.out.println("Second working day");
        }
        else {
            System.out.println("Another day");
        }
    }
}
```

Output:

```text
Start of working week
```

**Why use `==`?**

Each enum constant is a unique, predefined object. Therefore, `==` checks whether both references point to the same enum constant.

---

## 3. Using enum inside switch

Enums work directly with switch statements.

```java
enum Day {
    MONDAY, TUESDAY, WEDNESDAY, SUNDAY
}

public class Main {
    public static void main(String[] args) {

        Day today = Day.SUNDAY;

        switch (today) {

            case MONDAY:
                System.out.println("Working day");
                break;

            case TUESDAY:
                System.out.println("Working day");
                break;

            case WEDNESDAY:
                System.out.println("Working day");
                break;

            case SUNDAY:
                System.out.println("Holiday");
                break;
        }
    }
}
```

Output:

```text
Holiday
```

**Important:** Inside the switch, you write `SUNDAY`, not `Day.SUNDAY`.

---

## 4. Using enum inside for loop

There is a predefined method called `values()`.

It returns an array containing all enum constants in their declaration order.

Example:

```java
enum Size {
    SMALL, MEDIUM, LARGE, EXTRA_LARGE
}

public class Main {
    public static void main(String[] args) {

        for (Size s : Size.values()) {
            System.out.println(s);
        }
    }
}
```

Output:

```text
SMALL
MEDIUM
LARGE
EXTRA_LARGE
```

### Understanding values()

```java
Size.values()
```

Returns:

```java
[SMALL, MEDIUM, LARGE, EXTRA_LARGE]
```

You can also use a normal for loop:

```java
Size[] sizes = Size.values();

for (int i = 0; i < sizes.length; i++) {
    System.out.println(sizes[i]);
}
```

---

## 5. ordinal() method

Every enum constant has an ordinal position.

The `ordinal()` method returns the zero-based position of the constant in its enum declaration.

Example:

```java
enum Size {
    SMALL, MEDIUM, LARGE, EXTRA_LARGE
}

public class Main {
    public static void main(String[] args) {

        System.out.println(Size.SMALL.ordinal());
        System.out.println(Size.MEDIUM.ordinal());
        System.out.println(Size.LARGE.ordinal());
        System.out.println(Size.EXTRA_LARGE.ordinal());
    }
}
```

Output:

```text
0
1
2
3
```

Understand:

| Enum constant | ordinal() |
| --- | --- |
| SMALL | 0 |
| MEDIUM | 1 |
| LARGE | 2 |
| EXTRA_LARGE | 3 |

**Important difference:**

- `values()` returns all enum constants.
- `ordinal()` returns the position of one enum constant.

You can use ordinal for comparisons:

```java
if (Size.SMALL.ordinal() < Size.LARGE.ordinal()) {
    System.out.println("Small comes before Large");
}
```

However, avoid using ordinal as a permanent business identifier. If you change the declaration order, the ordinal values also change.

---

# 6. Enum with additional variables (SMALL(1), MEDIUM(2))

Now let's understand the important advanced concept.

Suppose you want the following:

```java
SMALL(1),
MEDIUM(2),
LARGE(3)
```

Here, each enum constant has an additional integer value.

Why would we need this?

Consider a sorting problem.

You have products with different sizes:

| Product | Size |
| --- | --- |
| Product A | LARGE |
| Product B | SMALL |
| Product C | MEDIUM |

You want to sort them based on size:

```text
SMALL → MEDIUM → LARGE
```

Instead of relying on ordinal positions, you can explicitly assign a numerical value to each enum constant.

### Step 1: Define enum with a variable

```java
enum Size {

    SMALL(1),
    MEDIUM(2),
    LARGE(3);

    private int value;

    Size(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}
```

Let's understand every line.

**1. Assigning values**

```java
SMALL(1),
MEDIUM(2),
LARGE(3);
```

These are enum constants with constructor arguments.

**2. Instance variable**

```java
private int value;
```

Each enum constant has its own `value`.

Conceptually:

| Constant | value |
| --- | --- |
| SMALL | 1 |
| MEDIUM | 2 |
| LARGE | 3 |

**3. Constructor**

```java
Size(int value) {
    this.value = value;
}
```

The constructor receives the integer and assigns it to the instance variable.

For example:

```java
SMALL(1)
```

Conceptually invokes:

```java
Size(1)
```

Similarly:

```java
MEDIUM(2)
```

Conceptually invokes:

```java
Size(2)
```

**Important concepts:**

- Enum constructors are implicitly private.
- You cannot create enum objects using `new`.
- Enum constants are created automatically by Java.
- Each constant has its own instance fields.
- The enum constructor executes when the enum constants are initialized.

**4. Getter method**

```java
public int getValue() {
    return value;
}
```

This allows us to retrieve the assigned value.

Example:

```java
public class Main {
    public static void main(String[] args) {

        System.out.println(Size.SMALL.getValue());
        System.out.println(Size.MEDIUM.getValue());
        System.out.println(Size.LARGE.getValue());
    }
}
```

Output:

```text
1
2
3
```

Notice the difference:

```java
Size.SMALL.ordinal();   // 0

Size.SMALL.getValue();  // 1
```

`ordinal()` is automatically generated based on declaration order.

`getValue()` returns the value that you explicitly assigned.

---

# 7. Sorting ArrayList using enum and Comparator

Now let's apply everything.

**Problem:**

You have an ArrayList of products. Each product has:

- Product name
- Product size (enum)

Sort the products based on their size:

```text
SMALL → MEDIUM → LARGE
```

### Step 1: Create enum

```java
enum Size {

    SMALL(1),
    MEDIUM(2),
    LARGE(3);

    private int value;

    Size(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}
```

### Step 2: Create Product class

```java
class Product {

    String name;
    Size size;

    Product(String name, Size size) {
        this.name = name;
        this.size = size;
    }

    public String getName() {
        return name;
    }

    public Size getSize() {
        return size;
    }

    @Override
    public String toString() {
        return name + " - " + size;
    }
}
```

Here:

```java
Size size;
```

The size variable can only contain one of the predefined enum constants.

### Step 3: Create ArrayList

```java
ArrayList<Product> products = new ArrayList<>();

products.add(new Product("Shirt A", Size.LARGE));
products.add(new Product("Shirt B", Size.SMALL));
products.add(new Product("Shirt C", Size.MEDIUM));
products.add(new Product("Shirt D", Size.SMALL));
```

Initially:

```text
Shirt A - LARGE
Shirt B - SMALL
Shirt C - MEDIUM
Shirt D - SMALL
```

### Step 4: Understand Comparator

A Comparator is an interface used to define custom sorting logic.

Its important method is:

```java
int compare(T o1, T o2);
```

It compares two objects.

The return value determines their ordering:

| Return value | Meaning |
| --- | --- |
| Negative | First object comes before second |
| Zero | Both are equal for this comparison |
| Positive | First object comes after second |

For example:

```java
Integer.compare(1, 3);
```

Returns a negative number because 1 is smaller than 3.

### Step 5: Sort using Comparator and enum value

```java
products.sort(
    (p1, p2) ->
        Integer.compare(
            p1.getSize().getValue(),
            p2.getSize().getValue()
        )
);
```

Let's understand this expression:

```java
p1.getSize().getValue()
```

It retrieves the numerical value of the first product's enum.

For example:

```java
Shirt A → LARGE → 3
Shirt B → SMALL → 1
```

The comparator effectively performs:

```java
Integer.compare(3, 1);
```

Since 3 is greater than 1, Shirt A comes after Shirt B.

### Complete working program

```java
import java.util.*;

enum Size {

    SMALL(1),
    MEDIUM(2),
    LARGE(3);

    private int value;

    Size(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}

class Product {

    String name;
    Size size;

    Product(String name, Size size) {
        this.name = name;
        this.size = size;
    }

    public String getName() {
        return name;
    }

    public Size getSize() {
        return size;
    }

    @Override
    public String toString() {
        return name + " - " + size;
    }
}

public class Main {

    public static void main(String[] args) {

        ArrayList<Product> products = new ArrayList<>();

        products.add(new Product("Shirt A", Size.LARGE));
        products.add(new Product("Shirt B", Size.SMALL));
        products.add(new Product("Shirt C", Size.MEDIUM));
        products.add(new Product("Shirt D", Size.SMALL));

        // Sorting based on enum value

        products.sort((p1, p2) ->
            Integer.compare(
                p1.getSize().getValue(),
                p2.getSize().getValue()
            )
        );

        for (Product p : products) {
            System.out.println(p);
        }
    }
}
```

Output:

```text
Shirt B - SMALL
Shirt D - SMALL
Shirt C - MEDIUM
Shirt A - LARGE
```

---

## 8. Same sorting using Comparator.comparing()

There is another way to write the same comparator.

```java
products.sort(
    Comparator.comparingInt(
        p -> p.getSize().getValue()
    )
);
```

This does exactly the same sorting.

Understand:

```java
Comparator.comparingInt()
```

It creates a comparator based on an integer value extracted from each object.

Here:

```java
p -> p.getSize().getValue()
```

is a lambda expression that extracts the integer value from the product.

You can also use:

```java
products.sort(
    Comparator.comparingInt(
        p -> p.getSize().ordinal()
    )
);
```

This works too, but uses declaration position rather than your explicitly assigned value.

### Descending order

If you want:

```text
LARGE → MEDIUM → SMALL
```

Use:

```java
products.sort(
    Comparator.comparingInt(
        p -> p.getSize().getValue()
    ).reversed()
);
```

---

## 9. Important concepts to remember

| Concept | Purpose |
| --- | --- |
| `enum` | Defines fixed constants |
| `values()` | Returns all enum constants |
| `ordinal()` | Returns zero-based declaration position |
| `name()` | Returns the constant name as String |
| `valueOf()` | Converts a matching String into an enum constant |
| Enum constructor | Initializes each constant |
| Enum instance variable | Stores additional information per constant |
| Getter | Retrieves the stored information |
| `Comparator` | Defines custom sorting logic |
| `Integer.compare()` | Compares two integer values |
| `Comparator.comparingInt()` | Creates a comparator based on an integer key |
| `reversed()` | Reverses sorting order |

## 10. Practice questions (only on these concepts)

Try implementing these to verify your understanding.

1. Create an enum `TrafficLight` with RED, YELLOW and GREEN. Print all constants using `values()`.
2. Create an enum `Priority` with LOW, MEDIUM and HIGH. Print each constant and its `ordinal()`.
3. Create an enum `PaymentStatus` and use it inside an if-else statement and switch.
4. Create an enum `Rank` with `BRONZE(1)`, `SILVER(2)`, `GOLD(3)` and `PLATINUM(4)`. Print each rank and its assigned value.
5. Create an ArrayList of employees. Each employee has a name and an enum designation with assigned integer values. Sort employees based on designation using Comparator.
6. Sort the same employee ArrayList in descending designation order using `reversed()`.

**The most important underlying idea:** An enum is not merely a collection of strings. Every enum constant is an actual object of that enum type. You can give each object its own fields and constructor-initialized values, retrieve those values, and use them as sorting keys with Comparator.

### User

for this give 5 class + enum + list based question from basic to advanced last 2 only sorting implementaiton based

### ChatGPT

# Java Enum + Classes + ArrayList - 5 Practice Problems

These five problems progress from basic to advanced. Each problem involves **multiple classes, enums, and ArrayLists**. The last two specifically focus on Comparator-based sorting.

## Question 1 - Library Book Management (Basic)

Create an enum `BookCategory` with the following constants:

```java
FICTION, SCIENCE, HISTORY, TECHNOLOGY
```

Create a class `Book` with:

- `int bookId`
- `String title`
- `BookCategory category`

Create a class `Library` with:

- `ArrayList<Book> books`

Implement the following methods:

1. `addBook(Book book)` - Add a book.
2. `displayBooks()` - Display all books.
3. `displayByCategory(BookCategory category)` - Display books belonging to a particular category.
4. `countBooks()` - Return the total number of books.

**Main class:** Create at least five books belonging to different categories and test all methods.

---

## Question 2 - Employee Department Management (Basic to Intermediate)

Create an enum `Department`:

```java
HR, IT, FINANCE, MARKETING, SALES
```

Create an enum `EmploymentStatus`:

```java
ACTIVE, INACTIVE, ON_LEAVE
```

Create a class `Employee` with:

- `int employeeId`
- `String name`
- `Department department`
- `EmploymentStatus status`
- `double salary`

Create a class `Company` with:

```java
ArrayList<Employee> employees;
```

Implement:

1. `addEmployee(Employee employee)`
2. `displayAllEmployees()`
3. `displayEmployeesByDepartment(Department department)`
4. `displayEmployeesByStatus(EmploymentStatus status)`
5. `calculateDepartmentSalary(Department department)` - Calculate total salary of employees in a department.
6. `countActiveEmployees()` - Return the number of active employees.
7. `findEmployee(int employeeId)` - Return the employee if found.

**Main class:** Add at least eight employees with different departments and employment statuses.

---

## Question 3 - Online Shopping Order Management (Intermediate)

Create an enum `OrderStatus`:

```java
PLACED, CONFIRMED, SHIPPED, DELIVERED, CANCELLED
```

Create an enum `PaymentMode`:

```java
UPI, CREDIT_CARD, DEBIT_CARD, CASH_ON_DELIVERY
```

Create a class `Product`:

- `int productId`
- `String productName`
- `double price`

Create a class `Order`:

- `int orderId`
- `String customerName`
- `ArrayList<Product> products`
- `OrderStatus status`
- `PaymentMode paymentMode`

Create a class `OrderManagement`:

```java
ArrayList<Order> orders;
```

Implement:

1. `addOrder(Order order)`
2. `displayAllOrders()`
3. `displayOrdersByStatus(OrderStatus status)`
4. `displayOrdersByPaymentMode(PaymentMode mode)`
5. `calculateOrderAmount(int orderId)` - Calculate the total price of products in an order.
6. `updateOrderStatus(int orderId, OrderStatus status)`
7. `cancelOrders()` - Display all cancelled orders.
8. `findOrdersByCustomer(String customerName)`.

**Main class:** Create at least five orders, each containing multiple products.

---

## Question 4 - Student Examination Management (Advanced - Sorting 1)

(Comparator sorting)

Create an enum `Grade` with explicitly assigned numerical values:

```java
A(1), B(2), C(3), D(4), F(5)
```

Create an enum `Department`:

```java
CSE, ECE, EEE, MECH, CIVIL
```

Create a class `Student`:

- `int rollNo`
- `String name`
- `double percentage`
- `Grade grade`
- `Department department`

Create a class `StudentManagement`:

```java
ArrayList<Student> students;
```

Implement:

1. `addStudent(Student student)`
2. `displayStudents()`
3. `displayStudentsByDepartment(Department department)`
4. `displayStudentsByGrade(Grade grade)`

**Sorting implementation requirements:**

1. Sort students based on percentage in ascending order using Comparator.
2. Sort students based on percentage in descending order using `reversed()`.
3. Sort students based on Grade using the explicitly assigned enum value (`getValue()`), not `ordinal()`.
4. If two students have the same grade, sort them based on percentage in descending order.

**Hint for requirement 8:**

```java
students.sort(
    Comparator.comparingInt((Student s) -> s.getGrade().getValue())
    .thenComparing(Comparator.comparingDouble(Student::getPercentage).reversed())
);
```

Understand how `thenComparing()` applies a second sorting condition when the first condition produces equality.

---

## Question 5 - E-commerce Product Inventory (Advanced - Sorting 2)

(Multi-level Comparator sorting)

Create an enum `ProductSize`:

```java
SMALL(1), MEDIUM(2), LARGE(3), XL(4)
```

Create an enum `ProductCategory`:

```java
ELECTRONICS, CLOTHING, FOOTWEAR, ACCESSORIES
```

Create an enum `StockStatus`:

```java
AVAILABLE, LOW_STOCK, OUT_OF_STOCK
```

Create a class `Product`:

- `int productId`
- `String productName`
- `ProductSize size`
- `ProductCategory category`
- `StockStatus stockStatus`
- `double price`
- `int quantity`

Create a class `Inventory`:

```java
ArrayList<Product> products;
```

Implement:

1. `addProduct(Product product)`
2. `displayProducts()`
3. `displayByCategory(ProductCategory category)`
4. `displayByStockStatus(StockStatus status)`
5. `calculateTotalInventoryValue()` - Sum of price × quantity for all products.

**Sorting implementation requirements:**

1. Sort products based on size in ascending order using the enum's `getValue()`.
2. Sort products based on price in descending order.
3. Sort products first by category and then by price in ascending order.
4. Sort products by stock status using explicitly assigned enum values.
5. Sort products by size ascending, then price descending, then product name alphabetically.

**Hint for requirement 10:**

```java
products.sort(
    Comparator.comparingInt((Product p) -> p.getSize().getValue())
    .thenComparing(
        Comparator.comparingDouble(Product::getPrice).reversed()
    )
    .thenComparing(Product::getProductName)
);
```

---

## Recommended implementation order

| Question | Main concept | Difficulty |
| --- | --- | --- |
| 1 | Enum declaration, classes, ArrayList | Basic |
| 2 | Multiple enums, filtering, searching | Basic-Intermediate |
| 3 | Nested ArrayLists, enum updates, calculations | Intermediate |
| 4 | Comparator, comparingInt, thenComparing | Advanced |
| 5 | Multiple sorting conditions, reversed, enum values | Advanced |

**Important:** Implement all five yourself without looking at solutions. Focus on creating constructors, getters, setters where needed, methods in separate management classes, and testing everything from `main()`.

The last two questions are particularly useful for practising Java collections and comparator-based coding problems.

### User

give 2 more multiple sorting

### ChatGPT

# Question 6 - Hospital Patient Management (Advanced - Multiple Sorting)

(Multi-level Comparator)

### 1. Create enums

**PatientType**

```java
REGULAR(1), EMERGENCY(2), CRITICAL(3)
```

**Department**

```java
CARDIOLOGY, NEUROLOGY, ORTHOPEDICS, GENERAL
```

**Gender**

```java
MALE, FEMALE, OTHER
```

### 2. Create Patient class

Attributes:

- `int patientId`
- `String name`
- `PatientType patientType`
- `Department department`
- `int age`
- `double treatmentCost`

### 3. Create Hospital class

```java
ArrayList<Patient> patients;
```

Implement:

1. `addPatient(Patient patient)`
2. `displayPatients()`
3. `displayByDepartment(Department department)`
4. `displayByPatientType(PatientType type)`
5. `calculateTotalTreatmentCost()`
6. `findPatient(int patientId)`

### 4. Sorting requirements

Implement all the following:

1. Sort patients by patient type using `getValue()` in ascending order.
2. Sort patients by age in descending order.
3. Sort patients by department alphabetically, then age in ascending order.
4. Sort patients by patient type in descending order, then treatment cost in descending order.
5. Sort patients by department, then patient type, then age in descending order.
6. Sort patients by treatment cost in descending order, then name alphabetically.

**Example sorting logic for requirement 5:**

```java
patients.sort(
    Comparator.comparing(Patient::getDepartment)
    .thenComparingInt(p -> p.getPatientType().getValue())
    .thenComparing(
        Comparator.comparingInt(Patient::getAge).reversed()
    )
);
```

---

# Question 7 - E-commerce Employee Performance Management (Advanced - Multiple Sorting)

(Complex Comparator chaining)

### 1. Create enums

**JobRole**

```java
INTERN(1), JUNIOR(2), SENIOR(3), MANAGER(4), DIRECTOR(5)
```

**Performance**

```java
POOR(1), AVERAGE(2), GOOD(3), EXCELLENT(4)
```

**WorkLocation**

```java
CHENNAI, BANGALORE, HYDERABAD, PUNE
```

### 2. Create Employee class

Attributes:

- `int employeeId`
- `String name`
- `JobRole role`
- `Performance performance`
- `WorkLocation location`
- `double salary`
- `int experience`
- `int projectsCompleted`

### 3. Create EmployeeManagement class

```java
ArrayList<Employee> employees;
```

Implement:

1. `addEmployee(Employee employee)`
2. `displayEmployees()`
3. `displayByRole(JobRole role)`
4. `displayByPerformance(Performance performance)`
5. `displayByLocation(WorkLocation location)`
6. `calculateAverageSalary()`
7. `findEmployee(int employeeId)`

### 4. Sorting requirements

Implement these six sorting operations:

**1.** Sort employees by job role in ascending order using enum `getValue()`.

**2.** Sort employees by performance in descending order.

**3.** Sort employees by salary in descending order, then experience in descending order.

**4.** Sort employees by location alphabetically, then salary in ascending order.

**5.** Sort employees by performance descending, then projects completed descending, then salary descending.

**6.** Sort employees by job role descending, then performance descending, then experience ascending, then name alphabetically.

**Hint for requirement 6:**

```java
employees.sort(
    Comparator.comparingInt(
        (Employee e) -> e.getRole().getValue()
    ).reversed()
    .thenComparing(
        Comparator.comparingInt(
            (Employee e) -> e.getPerformance().getValue()
        ).reversed()
    )
    .thenComparingInt(Employee::getExperience)
    .thenComparing(Employee::getName)
);
```

---

## Concepts covered across Questions 6 and 7

| Concept | Application |
| --- | --- |
| `Comparator.comparing()` | Sorting enum/string fields |
| `Comparator.comparingInt()` | Sorting integer fields |
| `Comparator.comparingDouble()` | Sorting salary/cost |
| `thenComparing()` | Secondary sorting |
| `thenComparingInt()` | Secondary integer sorting |
| `reversed()` | Descending sorting |
| `getValue()` | Custom enum priority |
| Method references | `Employee::getName` |
| Lambda expressions | Custom sorting logic |

**Challenge:** Implement all 12 sorting operations without copying the hints. Pay particular attention to how `reversed()` applies to an individual comparator versus an entire chained comparator.

### User

intro to collection framework map set list how it is implemented extended and all 3 types of set map and array list, types of set generic array list issue with raw type list iteration generic list array list methods arraylist iterations collection methods sort reverse max min frequency swap shuffle sorting using comparable sorting using comparator new class, Comparator.comparing() hashset interface methods overrriding of hashcode and equals methods for storing class objects in sets example give adding user defined objects in set HashMap hashmap linkedhashmap treemap methods of hashmap overring hashcode equals in classes to store in map sorting list of objects 3 methods give only most generic dsa used methods give for all  just explain what i say from basic to advanced dont go more topics just these topics only dont go beyond what is required for these give

### ChatGPT

# Java Collection Framework - Complete Notes (Basic to Advanced)

This guide covers exactly the topics you listed, in learning order, with definitions, syntax, examples, internal concepts, and commonly used coding methods.

We will focus on:

1. Collection Framework introduction and hierarchy.
2. List, Set and Map interfaces.
3. ArrayList and generic types.
4. Raw types, generic issues and iteration.
5. Collection and ArrayList methods.
6. Sorting, reversing, shuffling, max, min and frequency.
7. Comparable and Comparator.
8. HashSet, equals() and hashCode().
9. HashMap, LinkedHashMap and TreeMap.
10. Storing user-defined objects in Sets and Maps.
11. Sorting a List of objects using three approaches.

---

# 1. Introduction to Collection Framework

**Definition:** Java Collection Framework is a set of interfaces and classes used to store, manage, retrieve and manipulate groups of objects.

Instead of creating multiple individual variables, we can store multiple objects in a single collection.

### Without Collection Framework

```java
int a = 10;
int b = 20;
int c = 30;
int d = 40;
```

Managing hundreds of values becomes difficult.

### With Collection Framework

```java
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
numbers.add(40);
```

Now all values are stored in one collection.

## 1.1 Collection Framework hierarchy

**Iterable**

**Collection Interface**

**List**

Ordered, duplicates allowed

---

Implementations

ArrayList

LinkedList

Vector

Stack

**Set**

Unique elements

---

Implementations

HashSet

LinkedHashSet

TreeSet

**Queue**

Processing order

---

Implementations

PriorityQueue

ArrayDeque

LinkedList

---

**Map Interface**

Separate from Collection

**HashMap**

**LinkedHashMap**

**TreeMap**

**Important:**

- List, Set and Queue extend the Collection interface.
- Map does not extend Collection.
- ArrayList implements List.
- HashSet implements Set.
- HashMap implements Map.

## 1.2 Difference between List, Set and Map

| Feature | List | Set | Map |
| --- | --- | --- | --- |
| Stores | Elements | Unique elements | Key-value pairs |
| Duplicates | Allowed | Not allowed | Keys cannot duplicate |
| Ordering | Maintains positional order | Depends on implementation | Depends on implementation |
| Index | Yes | No | No |
| Null | Usually allowed | Depends on implementation | Depends on implementation |

Examples:

**List:**

```text
[10, 20, 10, 30]
```

**Set:**

```text
[10, 20, 30]
```

**Map:**

```text
101 = "John"
102 = "David"
103 = "Sam"
```

---

# 2. List Interface

**Definition:** List is an interface that stores elements in an ordered sequence and allows duplicate elements.

Example:

```java
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(10);
numbers.add(30);

System.out.println(numbers);
```

Output:

```text
[10, 20, 10, 30]
```

### Types of List implementations

| Implementation | Description |
| --- | --- |
| ArrayList | Dynamic array |
| LinkedList | Doubly linked list |
| Vector | Synchronized dynamic array |
| Stack | Last In First Out (LIFO) |

For your DSA and coding practice, focus primarily on ArrayList.

---

# 3. ArrayList

**Definition:** ArrayList is a resizable array implementation of the List interface.

A normal array has a fixed size.

```java
int[] arr = new int[5];
```

You cannot directly increase its capacity after creation.

ArrayList automatically grows when more elements are added.

### Declaration and initialization

```java
import java.util.*;

ArrayList<Integer> numbers = new ArrayList<>();
```

Or use the interface reference:

```java
List<Integer> numbers = new ArrayList<>();
```

Both are valid.

**Recommended:** Prefer programming against the interface.

```java
List<Integer> numbers = new ArrayList<>();
```

### Internal working of ArrayList

ArrayList internally uses an array to store elements.

Suppose:

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);
```

Conceptually:

ARRAYLIST INTERNAL ARRAY

Conceptual representation; actual backing-array capacity may be larger.

Important operations:

| Operation | Time complexity |
| --- | --- |
| get(index) | O(1) |
| set(index, value) | O(1) |
| add(value) | O(1) amortized |
| add(index, value) | O(n) |
| remove(index) | O(n) |
| contains(value) | O(n) |
| indexOf(value) | O(n) |

Why is `get(index)` O(1)?

Because ArrayList can directly access an array element using its index.

Why is insertion in the middle O(n)?

Because existing elements may need to be shifted to make space.

---

# 4. Generic ArrayList

Generics allow us to specify the type of elements that a collection can store.

Syntax:

```java
ArrayList<DataType> list = new ArrayList<>();
```

Examples:

```java
ArrayList<Integer> numbers = new ArrayList<>();

ArrayList<String> names = new ArrayList<>();

ArrayList<Double> prices = new ArrayList<>();

ArrayList<Character> letters = new ArrayList<>();
```

### Why use generics?

Consider:

```java
ArrayList list = new ArrayList();

list.add(10);
list.add("Hello");
list.add(20.5);
```

This is allowed because it is a raw type.

But retrieving elements can cause problems.

```java
Integer n = (Integer) list.get(1);
```

This causes a `ClassCastException` because index 1 contains a String.

With generics:

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);

// list.add("Hello"); // Compile-time error
```

Now Java ensures type safety.

**Important:** Generics work with reference types, not primitive types.

| Primitive | Wrapper class |
| --- | --- |
| int | Integer |
| double | Double |
| float | Float |
| char | Character |
| boolean | Boolean |
| long | Long |

Example:

```java
ArrayList<int> numbers;      // Invalid

ArrayList<Integer> numbers;  // Valid
```

Java automatically converts between primitives and wrapper objects through autoboxing and unboxing.

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);       // Autoboxing

int n = list.get(0); // Unboxing
```

---

# 5. Raw Type vs Generic Type

### Raw type

A collection declared without specifying a generic type.

```java
ArrayList list = new ArrayList();

list.add(10);
list.add("Hello");
list.add(20.5);
```

Problems:

- Can store different types.
- Requires type casting in many situations.
- Runtime type errors are possible.
- Less type-safe.

### Generic type

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);
```

Advantages:

- Type safety.
- No explicit casting when retrieving.
- Errors caught during compilation.
- Easier to maintain.

| Raw type | Generic type |
| --- | --- |
| `ArrayList` | `ArrayList<Integer>` |
| No type restriction | Specific type restriction |
| Casting may be required | Usually no casting |
| Less safe | Type-safe |

---

# 6. Iterating Generic ArrayList

Iteration means visiting every element in a collection.

Consider:

```java
ArrayList<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
numbers.add(40);
```

There are four commonly used ways.

### Method 1: Normal for loop

```java
for (int i = 0; i < numbers.size(); i++) {

    System.out.println(numbers.get(i));

}
```

Use this when you need the index.

### Method 2: Enhanced for loop

```java
for (int n : numbers) {

    System.out.println(n);

}
```

Simple and commonly used.

### Method 3: Iterator

```java
Iterator<Integer> it = numbers.iterator();

while (it.hasNext()) {

    System.out.println(it.next());

}
```

Understand:

- `iterator()` creates an iterator.
- `hasNext()` checks whether another element exists.
- `next()` returns the next element.

You can safely remove elements through the iterator:

```java
Iterator<Integer> it = numbers.iterator();

while (it.hasNext()) {

    int n = it.next();

    if (n == 20) {
        it.remove();
    }
}
```

### Method 4: forEach with lambda

```java
numbers.forEach(n -> System.out.println(n));
```

Or:

```java
numbers.forEach(System.out::println);
```

The second version uses a method reference.

---

# 7. Important ArrayList Methods

These are the methods you should know for Java coding and DSA problems.

Assume:

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);
list.add(40);
```

## 7.1 Adding elements

**add(element)** - Adds an element at the end.

```java
list.add(50);
```

**add(index, element)** - Inserts an element at a particular index.

```java
list.add(1, 15);
```

Result:

```text
[10, 15, 20, 30, 40]
```

**addAll(collection)** - Adds all elements from another collection.

```java
ArrayList<Integer> another = new ArrayList<>();

another.add(60);
another.add(70);

list.addAll(another);
```

**addAll(index, collection)** - Inserts all elements starting at a particular index.

```java
list.addAll(1, another);
```

## 7.2 Accessing and updating

```java
list.get(0);        // Returns element at index 0

list.set(0, 100);   // Replaces element at index 0
```

Difference:

- `get()` retrieves an element.
- `set()` replaces an existing element.

## 7.3 Removing elements

```java
list.remove(0);                 // Removes index 0

list.remove(Integer.valueOf(20)); // Removes value 20

list.removeAll(another);        // Removes all matching elements

list.clear();                   // Removes everything
```

**Important Integer issue:**

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

list.remove(1);
```

This removes the element at index 1, which is 20.

To remove the value 10:

```java
list.remove(Integer.valueOf(10));
```

## 7.4 Searching methods

```java
list.contains(20);  // true or false

list.indexOf(20);   // First occurrence index

list.lastIndexOf(20); // Last occurrence index

list.isEmpty();     // Checks whether list is empty
```

## 7.5 Size and conversion

```java
list.size();        // Number of elements

list.toArray();     // Converts to Object array

list.toArray(new Integer[0]); // Converts to Integer array
```

## 7.6 Other important methods

```java
list.clone();       // Shallow copy of ArrayList

list.subList(1, 3); // Elements from index 1 to 2

list.ensureCapacity(100); // Ensures minimum backing capacity

list.trimToSize();  // Reduces capacity to current size
```

Note: `ensureCapacity()` and `trimToSize()` are ArrayList-specific methods, not general Collection interface methods.

---

# 8. Collection Interface Methods

Collection is the parent interface of List and Set.

These methods are commonly available to both List and Set implementations.

| Method | Purpose |
| --- | --- |
| `add(e)` | Add element |
| `addAll(c)` | Add another collection |
| `remove(o)` | Remove element |
| `removeAll(c)` | Remove matching elements |
| `retainAll(c)` | Retain only common elements |
| `contains(o)` | Check element existence |
| `containsAll(c)` | Check whether all elements exist |
| `size()` | Number of elements |
| `isEmpty()` | Check empty collection |
| `clear()` | Remove all elements |
| `iterator()` | Get iterator |
| `toArray()` | Convert to array |

### Understanding retainAll()

```java
ArrayList<Integer> a = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40)
);

ArrayList<Integer> b = new ArrayList<>(
    Arrays.asList(20, 30, 50)
);

a.retainAll(b);

System.out.println(a);
```

Output:

```text
[20, 30]
```

It retains only the common elements.

### Understanding removeAll()

```java
a.removeAll(b);
```

Removes all elements from `a` that are also present in `b`.

**Important distinction:**

- `Collection` is an interface.
- `Collections` is a utility class containing static methods for working with collections.

This distinction is important for the next section.

---

# 9. Collections Utility Class - Important Methods

Java provides a utility class called `Collections`.

Import:

```java
import java.util.Collections;
```

It provides methods for sorting, reversing, finding maximum and minimum, frequency, swapping and shuffling.

Consider:

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 40, 20, 30, 20)
);
```

## 9.1 sort()

Sorts elements in ascending order.

```java
Collections.sort(list);

System.out.println(list);
```

Output:

```text
[10, 20, 20, 30, 40]
```

## 9.2 reverse()

Reverses the existing order.

```java
Collections.reverse(list);
```

Output:

```text
[40, 30, 20, 20, 10]
```

Remember: `reverse()` does not independently sort the elements.

## 9.3 max()

Returns the maximum element.

```java
int maximum = Collections.max(list);
```

Output:

```text
40
```

## 9.4 min()

Returns the minimum element.

```java
int minimum = Collections.min(list);
```

Output:

```text
10
```

## 9.5 frequency()

Counts how many times an element appears.

```java
int count = Collections.frequency(list, 20);

System.out.println(count);
```

Output:

```text
2
```

## 9.6 swap()

Swaps two elements using their indexes.

```java
Collections.swap(list, 0, 2);
```

The elements at indexes 0 and 2 are exchanged.

## 9.7 shuffle()

Randomly rearranges elements.

```java
Collections.shuffle(list);

System.out.println(list);
```

Output can vary:

```text
[20, 40, 10, 20, 30]
```

## 9.8 Other useful methods

```java
Collections.binarySearch(list, 20);
```

Returns the index of a matching element in a sorted list. If the element is not found, returns a negative value.

```java
Collections.fill(list, 0);
```

Replaces every element with 0.

```java
Collections.copy(destination, source);
```

Copies elements from source into destination. The destination must already have sufficient size.

```java
Collections.replaceAll(list, 20, 99);
```

Replaces every occurrence of 20 with 99.

### Quick revision

| Method | Purpose |
| --- | --- |
| sort() | Ascending sorting |
| reverse() | Reverse order |
| max() | Maximum element |
| min() | Minimum element |
| frequency() | Count occurrences |
| swap() | Exchange two positions |
| shuffle() | Random rearrangement |
| binarySearch() | Search in sorted list |
| fill() | Replace all elements |
| copy() | Copy elements |
| replaceAll() | Replace matching values |

---

# 10. Sorting Using Comparable Interface

Now let's understand sorting user-defined objects.

Suppose you have an Employee class:

```java
class Employee {

    int id;
    String name;
    int salary;

    Employee(int id, String name, int salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }
}
```

Create an ArrayList:

```java
ArrayList<Employee> employees = new ArrayList<>();

employees.add(new Employee(1, "John", 50000));
employees.add(new Employee(2, "David", 30000));
employees.add(new Employee(3, "Sam", 40000));
```

Now suppose you want to sort employees based on salary.

But Java does not automatically know how to compare two Employee objects.

We need to define the sorting logic.

This is where Comparable comes in.

## 10.1 What is Comparable?

**Definition:** Comparable is an interface used to define the natural ordering of objects belonging to a class.

It belongs to:

```java
java.lang.Comparable
```

It contains one important method:

```java
int compareTo(T o);
```

### Syntax

```java
class Employee implements Comparable<Employee> {

    @Override
    public int compareTo(Employee other) {

        return Integer.compare(this.salary, other.salary);
    }
}
```

Understand:

```java
this.salary
```

Salary of the current object.

```java
other.salary
```

Salary of the object being compared.

The return value:

| Return value | Meaning |
| --- | --- |
| Negative | Current object comes first |
| Zero | Equal for sorting |
| Positive | Current object comes later |

### Complete implementation

```java
import java.util.*;

class Employee implements Comparable<Employee> {

    int id;
    String name;
    int salary;

    Employee(int id, String name, int salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.salary, other.salary);
    }

    @Override
    public String toString() {
        return id + " " + name + " " + salary;
    }
}

public class Main {

    public static void main(String[] args) {

        ArrayList<Employee> employees = new ArrayList<>();

        employees.add(new Employee(1, "John", 50000));
        employees.add(new Employee(2, "David", 30000));
        employees.add(new Employee(3, "Sam", 40000));

        Collections.sort(employees);

        employees.forEach(System.out::println);
    }
}
```

Output:

```text
2 David 30000
3 Sam 40000
1 John 50000
```

### Descending order using Comparable

Change the implementation:

```java
@Override
public int compareTo(Employee other) {

    return Integer.compare(other.salary, this.salary);
}
```

Now salary is sorted in descending order.

**Important:** Comparable defines the natural ordering inside the class itself. A class can have only one `compareTo()` implementation at a time.

---

# 11. Sorting Using Comparator Interface

**Definition:** Comparator is an interface used to define external or custom sorting logic for objects.

Unlike Comparable, Comparator does not require modifying the original class.

Its important method is:

```java
int compare(T o1, T o2);
```

Difference:

| Comparable | Comparator |
| --- | --- |
| `compareTo()` | `compare()` |
| Inside the class | Outside the class |
| Natural ordering | Custom ordering |
| One natural ordering | Multiple custom orderings possible |
| `Collections.sort(list)` | `Collections.sort(list, comparator)` |

## 11.1 Comparator using a separate class

Suppose we want to sort employees by salary.

Create a separate comparator class:

```java
class SalaryComparator implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {

        return Integer.compare(e1.salary, e2.salary);
    }
}
```

Use it:

```java
Collections.sort(employees, new SalaryComparator());
```

Or:

```java
employees.sort(new SalaryComparator());
```

This is useful when you want to maintain different sorting rules separately.

## 11.2 Comparator using anonymous class

You can also create a Comparator without defining a separate named class.

```java
Collections.sort(employees, new Comparator<Employee>() {

    @Override
    public int compare(Employee e1, Employee e2) {

        return Integer.compare(e1.salary, e2.salary);
    }
});
```

This is called an anonymous class because the implementation has no separate class name.

## 11.3 Comparator using lambda expression

Because Comparator is a functional interface, you can use lambda expressions.

```java
employees.sort(
    (e1, e2) -> Integer.compare(e1.salary, e2.salary)
);
```

This is shorter and commonly used.

---

# 12. Comparator.comparing()

This is a convenient way to create comparators based on object properties.

Consider:

```java
employees.sort(
    Comparator.comparing(e -> e.name)
);
```

It sorts employees alphabetically by name.

For salary:

```java
employees.sort(
    Comparator.comparingInt(e -> e.salary)
);
```

For double values:

```java
employees.sort(
    Comparator.comparingDouble(e -> e.salary)
);
```

### Method reference version

If your Employee class has getters:

```java
public String getName() {
    return name;
}

public int getSalary() {
    return salary;
}
```

You can write:

```java
employees.sort(
    Comparator.comparing(Employee::getName)
);
```

For salary:

```java
employees.sort(
    Comparator.comparingInt(Employee::getSalary)
);
```

### Descending order

```java
employees.sort(
    Comparator.comparingInt(Employee::getSalary).reversed()
);
```

### Multiple sorting conditions

Suppose you want:

1. Salary descending.
2. If salary is equal, name ascending.
3. If name is equal, ID ascending.

```java
employees.sort(
    Comparator.comparingInt(Employee::getSalary)
        .reversed()
        .thenComparing(Employee::getName)
        .thenComparingInt(Employee::getId)
);
```

Understand `thenComparing()`:

It is used when the first comparison produces zero.

Example:

| Name | Salary | ID |
| --- | --- | --- |
| John | 50000 | 3 |
| David | 50000 | 2 |
| Sam | 40000 | 1 |

Salary descending first. When salaries are equal, name decides the order.

**Important:** The above `reversed()` reverses the salary comparator before adding the secondary conditions. It does not reverse the entire final chain.

---

# 13. Set Interface

**Definition:** Set is an interface in Java that stores unique elements. It does not allow duplicate elements.

Example:

```java
Set<Integer> numbers = new HashSet<>();

numbers.add(10);
numbers.add(20);
numbers.add(10);
numbers.add(30);

System.out.println(numbers);
```

Output contains:

```text
10, 20, 30
```

The duplicate 10 is not stored twice.

## 13.1 Three important Set implementations

**1. HashSet**

(Most commonly used)

Uses hashing. Does not guarantee insertion or sorted order.

```java
Set<Integer> set = new HashSet<>();
```

---

**2. LinkedHashSet**

Maintains insertion order and prevents duplicates.

```java
Set<Integer> set = new LinkedHashSet<>();
```

---

**3. TreeSet**

Stores unique elements in sorted order.

```java
Set<Integer> set = new TreeSet<>();
```

Example:

```java
Set<Integer> a = new HashSet<>(
    Arrays.asList(30, 10, 20)
);

Set<Integer> b = new LinkedHashSet<>(
    Arrays.asList(30, 10, 20)
);

Set<Integer> c = new TreeSet<>(
    Arrays.asList(30, 10, 20)
);
```

Conceptual output:

| Implementation | Order |
| --- | --- |
| HashSet | No guaranteed order |
| LinkedHashSet | 30, 10, 20 |
| TreeSet | 10, 20, 30 |

## 13.2 Set interface methods

Set inherits the methods from Collection.

Important methods:

```java
set.add(10);

set.remove(10);

set.contains(20);

set.size();

set.isEmpty();

set.clear();

set.addAll(otherSet);

set.removeAll(otherSet);

set.retainAll(otherSet);

set.containsAll(otherSet);
```

One important difference from List:

```java
set.get(0); // Invalid
```

Set does not provide index-based access.

## 13.3 HashSet internal working

HashSet internally uses a HashMap to store elements.

Conceptually:

```text
HashSet
   |
   v
HashMap
   |
   v
Element → Dummy value
```

For example:

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
```

Internally, HashSet stores elements as keys in an underlying HashMap, with a shared dummy value.

When adding an element:

1. Java calculates its hash code.
2. Hashing determines a bucket.
3. Java checks whether an equivalent element already exists.
4. If it exists, the duplicate is not added.
5. Otherwise, the element is stored.

This brings us to two very important methods.

---

# 14. hashCode() and equals() in Java

These two methods are extremely important when storing user-defined objects in HashSet and HashMap.

Both methods are inherited from the Object class.

## 14.1 equals() method

**Definition:** The equals() method checks whether two objects should be considered logically equal.

Example:

```java
String a = new String("Hello");
String b = new String("Hello");

System.out.println(a.equals(b));
```

Output:

```text
true
```

Although `a` and `b` are different objects, their contents are equal.

For a user-defined class, you must override equals() to define logical equality.

## 14.2 hashCode() method

**Definition:** hashCode() returns an integer hash value representing an object, used by hash-based collections to determine where to store and search for it.

Example:

```java
System.out.println(a.hashCode());
```

Two objects that are equal according to `equals()` must have the same hash code.

However, two objects with the same hash code do not necessarily have to be equal.

### The important contract

1. If `a.equals(b)` is true, then `a.hashCode() == b.hashCode()` must also be true.
2. If hash codes are equal, objects may still be different.
3. If you override equals(), you should also override hashCode() consistently.

---

# 15. Adding User-Defined Objects to HashSet

Consider a Student class.

We want students with the same roll number to be treated as duplicates.

### Step 1: Create Student class

```java
import java.util.*;

class Student {

    int rollNo;
    String name;

    Student(int rollNo, String name) {
        this.rollNo = rollNo;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj)
            return true;

        if (!(obj instanceof Student))
            return false;

        Student s = (Student) obj;

        return this.rollNo == s.rollNo;
    }

    @Override
    public int hashCode() {

        return Objects.hash(rollNo);
    }

    @Override
    public String toString() {
        return rollNo + " " + name;
    }
}
```

### Step 2: Add objects to HashSet

```java
public class Main {

    public static void main(String[] args) {

        HashSet<Student> students = new HashSet<>();

        students.add(new Student(101, "John"));
        students.add(new Student(102, "David"));
        students.add(new Student(101, "Sam"));

        for (Student s : students) {
            System.out.println(s);
        }
    }
}
```

The two objects with roll number 101 are considered duplicates.

Only one of them is stored.

### Why do we override both methods?

Suppose:

```java
Student s1 = new Student(101, "John");
Student s2 = new Student(101, "Sam");
```

Our equals method checks:

```java
s1.equals(s2);
```

Returns:

```text
true
```

Our hashCode method calculates the hash based on roll number.

Therefore:

```text
s1.hashCode() == s2.hashCode()
```

When `s2` is added:

- HashSet calculates its hash code.
- It checks the corresponding bucket.
- It finds a matching hash.
- It uses equals() to check logical equality.
- Since equals() returns true, it rejects the duplicate.

**Important:** If you override equals() but not hashCode(), HashSet may store logically duplicate objects in different buckets.

---

# 16. Map Interface

**Definition:** Map is an interface that stores data in key-value pairs.

Each key must be unique, but values can be duplicated.

Example:

```java
Map<Integer, String> students = new HashMap<>();

students.put(101, "John");
students.put(102, "David");
students.put(103, "Sam");
```

Conceptually:

| Key | Value |
| --- | --- |
| 101 | John |
| 102 | David |
| 103 | Sam |

### Map declaration syntax

```java
Map<KeyType, ValueType> map = new HashMap<>();
```

Examples:

```java
Map<Integer, String> map = new HashMap<>();

Map<String, Integer> marks = new HashMap<>();

Map<Integer, ArrayList<String>> data = new HashMap<>();
```

### Important concepts

- Keys must be unique.
- Values can repeat.
- Adding an existing key replaces its previous value.
- Map does not provide index-based access.

---

# 17. Three Types of Map

## 17.1 HashMap

(Most commonly used)

HashMap stores key-value pairs using hashing.

- Does not guarantee insertion order.
- Keys must be unique.
- Allows one null key.
- Allows multiple null values.
- Average lookup and insertion are O(1).

Declaration:

```java
HashMap<Integer, String> map = new HashMap<>();
```

Example:

```java
map.put(101, "John");
map.put(102, "David");
map.put(103, "Sam");
```

## 17.2 LinkedHashMap

LinkedHashMap maintains insertion order.

```java
LinkedHashMap<Integer, String> map =
    new LinkedHashMap<>();

map.put(103, "Sam");
map.put(101, "John");
map.put(102, "David");
```

Iteration follows insertion order:

```text
103 = Sam
101 = John
102 = David
```

Useful when you want predictable iteration order.

## 17.3 TreeMap

TreeMap maintains keys in sorted order.

```java
TreeMap<Integer, String> map = new TreeMap<>();

map.put(103, "Sam");
map.put(101, "John");
map.put(102, "David");
```

Iteration:

```text
101 = John
102 = David
103 = Sam
```

Important:

- Keys are sorted by their natural ordering by default.
- You can provide a Comparator for custom key ordering.
- Null keys are not allowed in a normal TreeMap.
- Operations such as get, put and remove take O(log n).

### Comparison

| Feature | HashMap | LinkedHashMap | TreeMap |
| --- | --- | --- | --- |
| Ordering | No guarantee | Insertion order | Sorted keys |
| Duplicate keys | No | No | No |
| Null key | One | One | Not allowed |
| Null values | Yes | Yes | Yes |
| Average lookup | O(1) | O(1) | O(log n) |
| Internal structure | Hash table | Hash table + linked ordering | Red-black tree |

---

# 18. Important HashMap Methods

Consider:

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(101, "John");
map.put(102, "David");
map.put(103, "Sam");
```

## 18.1 put()

Adds a key-value pair.

```java
map.put(104, "Peter");
```

If the key already exists, its value gets replaced.

```java
map.put(101, "Alex");
```

Now key 101 stores Alex instead of John.

## 18.2 get()

Retrieves a value using a key.

```java
System.out.println(map.get(101));
```

Output:

```text
Alex
```

## 18.3 getOrDefault()

Returns a default value when a key is absent.

```java
System.out.println(map.getOrDefault(105, "Not Found"));
```

Output:

```text
Not Found
```

## 18.4 containsKey()

```java
map.containsKey(101);
```

Checks whether a key exists.

## 18.5 containsValue()

```java
map.containsValue("David");
```

Checks whether a value exists.

## 18.6 remove()

```java
map.remove(102);
```

Removes the entry having key 102.

You can also specify both key and value:

```java
map.remove(101, "Alex");
```

It removes the entry only if both match.

## 18.7 replace()

```java
map.replace(103, "Samuel");
```

Replaces the value of an existing key.

## 18.8 putIfAbsent()

```java
map.putIfAbsent(105, "Peter");
```

Adds the value only if the key does not already have a mapping.

## 18.9 size(), isEmpty(), clear()

```java
map.size();

map.isEmpty();

map.clear();
```

## 18.10 Important Map methods

| Method | Purpose |
| --- | --- |
| `put()` | Add or update entry |
| `putAll()` | Copy all entries from another map |
| `get()` | Get value by key |
| `getOrDefault()` | Get value or default |
| `putIfAbsent()` | Insert if absent |
| `containsKey()` | Check key |
| `containsValue()` | Check value |
| `remove()` | Remove entry |
| `replace()` | Replace value |
| `replaceAll()` | Update all values |
| `keySet()` | Get all keys |
| `values()` | Get all values |
| `entrySet()` | Get all key-value entries |
| `size()` | Number of entries |
| `isEmpty()` | Check empty |
| `clear()` | Remove everything |
| `forEach()` | Iterate over entries |

---

# 19. Iterating HashMap

Consider:

```java
Map<Integer, String> map = new HashMap<>();

map.put(101, "John");
map.put(102, "David");
map.put(103, "Sam");
```

### Method 1: Using keySet()

```java
for (Integer key : map.keySet()) {

    System.out.println(key + " " + map.get(key));

}
```

`keySet()` returns all keys.

### Method 2: Using values()

```java
for (String value : map.values()) {

    System.out.println(value);

}
```

`values()` returns all values.

### Method 3: Using entrySet()

This is generally the most useful way to iterate over both keys and values.

```java
for (Map.Entry<Integer, String> entry : map.entrySet()) {

    System.out.println(
        entry.getKey() + " " + entry.getValue()
    );
}
```

Understand:

```java
entry.getKey();
```

Returns the key.

```java
entry.getValue();
```

Returns the value.

### Method 4: Using forEach()

```java
map.forEach((key, value) -> {

    System.out.println(key + " " + value);

});
```

---

# 20. Overriding hashCode() and equals() for HashMap

This is another important concept for coding interviews.

HashMap uses `hashCode()` and `equals()` when objects are used as keys.

Suppose you want to store Employee objects as keys.

### Step 1: Create Employee class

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

        return this.id == e.id;
    }

    @Override
    public int hashCode() {

        return Objects.hash(id);
    }
}
```

### Step 2: Create HashMap

```java
public class Main {

    public static void main(String[] args) {

        HashMap<Employee, Integer> map = new HashMap<>();

        Employee e1 = new Employee(101, "John");
        Employee e2 = new Employee(102, "David");
        Employee e3 = new Employee(101, "Sam");

        map.put(e1, 50000);
        map.put(e2, 60000);
        map.put(e3, 70000);

        System.out.println(map.size());
        System.out.println(map.get(e1));
        System.out.println(map.get(e3));
    }
}
```

Output:

```text
2
70000
70000
```

### Why?

Consider:

```java
Employee e1 = new Employee(101, "John");
Employee e3 = new Employee(101, "Sam");
```

Both have the same ID.

Our equals() method compares only IDs.

Therefore:

```java
e1.equals(e3); // true
```

Their hash codes are also equal.

When we execute:

```java
map.put(e3, 70000);
```

HashMap finds an existing logically equivalent key and replaces its value.

It does not create another entry.

### How HashMap works internally

**When inserting a key-value pair**

1. **Calculate hashCode()**  
Java calculates the hash code of the key.
2. **Determine bucket**  
The hash is used to determine where the entry should be stored.
3. **Check existing keys**  
Java checks keys in the relevant bucket.
4. **Compare using equals()**  
If an equivalent key exists, the existing entry is updated.
5. **Store entry**  
If no equivalent key exists, a new entry is stored.

**Important:** Never modify fields used in equals() and hashCode() while an object is being used as a HashMap key. Doing so can make the entry difficult to retrieve.

---

# 21. Sorting List of Objects - Three Important Methods

This is especially important for Java coding assessments and DSA problems.

We will use one Employee class and understand three approaches.

### Employee class

```java
class Employee {

    int id;
    String name;
    int salary;

    Employee(int id, String name, int salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public int getSalary() {
        return salary;
    }

    @Override
    public String toString() {
        return id + " " + name + " " + salary;
    }
}
```

### Method 1: Comparable - Natural sorting

Implement Comparable inside Employee.

```java
class Employee implements Comparable<Employee> {

    int id;
    String name;
    int salary;

    Employee(int id, String name, int salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    @Override
    public int compareTo(Employee e) {

        return Integer.compare(this.salary, e.salary);
    }
}
```

Sort:

```java
Collections.sort(employees);
```

This sorts employees by salary ascending.

### Method 2: Comparator - Separate class

Create another class:

```java
class SalaryComparator implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {

        return Integer.compare(e1.salary, e2.salary);
    }
}
```

Sort:

```java
Collections.sort(employees, new SalaryComparator());
```

You can create another comparator for a different field.

```java
class NameComparator implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {

        return e1.name.compareTo(e2.name);
    }
}
```

Sort alphabetically:

```java
Collections.sort(employees, new NameComparator());
```

### Method 3: Comparator.comparing() - Lambda and method reference

This is a concise approach.

Sort by salary:

```java
employees.sort(
    Comparator.comparingInt(Employee::getSalary)
);
```

Sort by name:

```java
employees.sort(
    Comparator.comparing(Employee::getName)
);
```

Sort by salary descending:

```java
employees.sort(
    Comparator.comparingInt(Employee::getSalary).reversed()
);
```

Sort by salary descending and then name ascending:

```java
employees.sort(
    Comparator.comparingInt(Employee::getSalary)
        .reversed()
        .thenComparing(Employee::getName)
);
```

### Comparison of all three approaches

| Method | Implementation | When to use |
| --- | --- | --- |
| Comparable | `compareTo()` | Natural ordering |
| Comparator class | `compare()` | Separate reusable sorting logic |
| Comparator.comparing() | Lambda / method reference | Concise custom sorting |

---

# 22. Most Important Collection Methods for DSA

These are the methods worth remembering for coding assessments. You do not need to memorize every method in the Java API.

## ArrayList / List

```java
list.add(x);
list.add(index, x);
list.get(index);
list.set(index, x);
list.remove(index);
list.remove(Integer.valueOf(x));
list.contains(x);
list.indexOf(x);
list.lastIndexOf(x);
list.size();
list.isEmpty();
list.clear();
list.addAll(other);
list.removeAll(other);
list.retainAll(other);
list.subList(start, end);
```

## Collections utility

```java
Collections.sort(list);
Collections.reverse(list);
Collections.max(list);
Collections.min(list);
Collections.frequency(list, x);
Collections.swap(list, i, j);
Collections.shuffle(list);
Collections.binarySearch(list, x);
Collections.fill(list, x);
Collections.replaceAll(list, oldValue, newValue);
```

## HashSet / Set

```java
set.add(x);
set.remove(x);
set.contains(x);
set.size();
set.isEmpty();
set.clear();
set.addAll(other);
set.removeAll(other);
set.retainAll(other);
```

## HashMap / Map

```java
map.put(key, value);
map.get(key);
map.getOrDefault(key, defaultValue);
map.putIfAbsent(key, value);
map.containsKey(key);
map.containsValue(value);
map.remove(key);
map.replace(key, value);
map.size();
map.isEmpty();
map.clear();
map.keySet();
map.values();
map.entrySet();
```

## Comparable / Comparator

```java
Collections.sort(list);

Collections.sort(list, comparator);

list.sort(comparator);

Comparator.comparing(Function);

Comparator.comparingInt(ToIntFunction);

Comparator.comparingDouble(ToDoubleFunction);

Comparator.reverseOrder();

Comparator.naturalOrder();

comparator.reversed();

comparator.thenComparing(otherComparator);
```

---

# 23. Quick Revision - What to Remember

| Topic | Most important concept |
| --- | --- |
| Collection Framework | List, Set, Queue |
| List | Duplicates and index-based access |
| ArrayList | Dynamic array |
| Generics | Type safety |
| Raw type | No generic type restriction |
| Iterator | `hasNext()`, `next()`, `remove()` |
| Collections | sort, reverse, max, min, frequency |
| Comparable | `compareTo()` |
| Comparator | `compare()` |
| Comparator chaining | `thenComparing()` |
| HashSet | Unique elements using hashing |
| LinkedHashSet | Unique elements, insertion order |
| TreeSet | Unique elements, sorted order |
| hashCode() | Hash-based lookup |
| equals() | Logical equality |
| HashMap | Key-value storage |
| LinkedHashMap | Insertion order |
| TreeMap | Sorted keys |
| Map iteration | `entrySet()` |
| User-defined objects | Override equals and hashCode |
| Object sorting | Comparable and Comparator |

## 24. Practice Questions - Collection Framework

These are the problems I recommend implementing to check your understanding.



### User

give 5 questions basic to advanced only class +list set hashmap based unique number of things like that some variables seperately stroing in set to find number of unique authors like implementation based and sorting class using comparator 1 by comparator 1 by comparable 1 by collections.sort() and Comparator.comparting then comparing and listname.sort(lambda expression)

### ChatGPT

# Java Collection Framework - 5 Implementation-Based Questions

These five problems progress from basic to advanced. They focus only on **classes, ArrayList/List, Set, HashMap, and sorting**.

Each question has a different real-world scenario. The last three specifically cover different sorting implementations.

---

## Question 1 - Book Author Management (Basic)

**Concepts:** Class, ArrayList, HashSet, unique values, HashMap.

Create a class `Book` with:

- `int bookId`
- `String bookName`
- `String author`
- `String category`

Create a class `Library` with:

```java
ArrayList<Book> books = new ArrayList<>();
```

Implement the following:

1. Add 10 books to the ArrayList.
2. Display all books.
3. Store all author names separately in a `HashSet<String>`.
4. Find the total number of unique authors.
5. Display all unique authors.
6. Find the number of books written by each author using `HashMap<String, Integer>`.
7. Find the author who has written the maximum number of books.
8. Display books belonging to a particular author.

**Expected concept:**

```java
HashSet<String> authors = new HashSet<>();

for (Book b : books) {
    authors.add(b.author);
}

System.out.println(authors.size());
```

For author frequency:

```java
HashMap<String, Integer> authorCount = new HashMap<>();

for (Book b : books) {
    authorCount.put(
        b.author,
        authorCount.getOrDefault(b.author, 0) + 1
    );
}
```

---

## Question 2 - Student Marks Management (Intermediate)

**Concepts:** Multiple ArrayLists, HashSet, HashMap, unique values and frequency.

Create a class `Student` with:

- `int rollNo`
- `String name`
- `String department`
- `String subject`
- `int marks`

Create a class `StudentManagement` with:

```java
ArrayList<Student> students = new ArrayList<>();
```

Implement:

1. Add at least 10 students.
2. Display all students.
3. Store all unique department names in a separate `HashSet<String>`.
4. Find the number of unique departments.
5. Store all unique subject names in another `HashSet<String>`.
6. Find the number of students in each department using `HashMap<String, Integer>`.
7. Find the average marks for each subject using `HashMap<String, Integer>` for total marks and another map for counts.
8. Find the student with the highest marks.
9. Display students belonging to a particular department.
10. Find duplicate names using a HashSet.

**Important:** For average marks, use two maps:

```java
HashMap<String, Integer> totalMarks = new HashMap<>();
HashMap<String, Integer> subjectCount = new HashMap<>();
```

---

## Question 3 - Employee Management (Intermediate - Comparable)

(Sorting method 1)

**Concepts:** Multiple classes, ArrayList, Comparable, Collections.sort().

Create a class `Employee` with:

- `int employeeId`
- `String name`
- `String department`
- `int experience`
- `double salary`

Create a class `EmployeeManagement` with:

```java
ArrayList<Employee> employees = new ArrayList<>();
```

Implement:

1. Add at least 10 employees.
2. Display all employees.
3. Store unique department names using HashSet.
4. Count employees in each department using HashMap.
5. Find employees with more than five years of experience.
6. Find the employee with the highest salary.

**Sorting requirements:**

1. Implement `Comparable<Employee>` to sort employees based on salary in ascending order.
2. Use `Collections.sort(employees)` to perform sorting.
3. Modify `compareTo()` to sort by salary in descending order.
4. Change the natural sorting condition to experience in ascending order.

**Hint:**

```java
class Employee implements Comparable<Employee> {

    @Override
    public int compareTo(Employee e) {
        return Double.compare(this.salary, e.salary);
    }
}
```

Sorting:

```java
Collections.sort(employees);
```

---

## Question 4 - Product Inventory Management (Advanced - Comparator)

(Sorting method 2)

**Concepts:** Comparator interface, separate comparator class, Collections.sort(), Comparator.comparing(), thenComparing().

Create a class `Product` with:

- `int productId`
- `String productName`
- `String category`
- `String brand`
- `double price`
- `int quantity`

Create a class `Inventory` with:

```java
ArrayList<Product> products = new ArrayList<>();
```

Implement:

1. Add at least 10 products.
2. Display all products.
3. Store unique brands in a HashSet.
4. Store unique categories in another HashSet.
5. Count the number of products for each brand using HashMap.
6. Calculate the total inventory value (price × quantity).
7. Find the most expensive product.
8. Display products belonging to a particular category.

**Sorting requirements:**

1. Create a separate `PriceComparator` class implementing Comparator and sort products by price ascending.
2. Create a separate `NameComparator` class implementing Comparator and sort products alphabetically.
3. Sort products by price descending using `Comparator.comparing()` and `reversed()`.
4. Sort products by category ascending, then price ascending using `thenComparing()`.
5. Sort products by brand alphabetically, then price descending, then product name alphabetically.

**Hints:**

Separate comparator:

```java
class PriceComparator implements Comparator<Product> {

    @Override
    public int compare(Product p1, Product p2) {
        return Double.compare(p1.price, p2.price);
    }
}
```

Use:

```java
Collections.sort(products, new PriceComparator());
```

Multiple sorting:

```java
products.sort(
    Comparator.comparing((Product p) -> p.category)
    .thenComparingDouble(p -> p.price)
);
```

---

## Question 5 - Online Shopping Order Analytics (Advanced - Multiple Sorting)

(Sorting method 3)

**Concepts:** ArrayList, HashSet, HashMap, Comparator.comparing(), thenComparing(), lambda expressions, list.sort().

Create a class `Order` with:

- `int orderId`
- `String customerName`
- `String city`
- `String productName`
- `String category`
- `double amount`
- `int quantity`

Create a class `OrderManagement` with:

```java
ArrayList<Order> orders = new ArrayList<>();
```

Add at least 15 orders with repeated customers, cities, products and categories.

### Part A - Collection operations

1. Display all orders.
2. Find the number of unique customers using HashSet.
3. Find the number of unique cities using HashSet.
4. Find the number of unique product categories using HashSet.
5. Count orders placed by each customer using HashMap.
6. Calculate the total purchase amount for each customer using HashMap.
7. Find the customer who placed the maximum number of orders.
8. Find the customer who spent the highest total amount.
9. Calculate the total quantity sold for each product using HashMap.
10. Find the most frequently ordered product.

### Part B - Sorting implementation

Implement all these separately.

**11. Sort orders by amount ascending using Comparator as a separate class.**

**12. Sort orders by amount descending using `Comparator.comparingDouble()`.**

**13. Sort orders by city alphabetically and then amount descending using `thenComparing()`.**

**14. Sort orders by customer name, then category, then amount ascending.**

**15. Sort orders by quantity descending, then amount descending, then product name alphabetically using a lambda expression.**

**16. Sort orders by customer name alphabetically using `list.sort()` and lambda expression.**

### Hints for the last sorting questions

Using `Comparator.comparingDouble()`:

```java
orders.sort(
    Comparator.comparingDouble(Order::getAmount).reversed()
);
```

Using multiple conditions:

```java
orders.sort(
    Comparator.comparing(Order::getCity)
    .thenComparing(
        Comparator.comparingDouble(Order::getAmount).reversed()
    )
);
```

Using a lambda expression:

```java
orders.sort((o1, o2) -> {

    int result = Integer.compare(o2.getQuantity(), o1.getQuantity());

    if (result == 0) {
        result = Double.compare(o2.getAmount(), o1.getAmount());
    }

    if (result == 0) {
        result = o1.getProductName().compareTo(o2.getProductName());
    }

    return result;
});
```

---

## Sorting methods - Coverage checklist

| Question | Required sorting implementation |
| --- | --- |
| Q3 | Comparable + Collections.sort() |
| Q4 | Separate Comparator class + Comparator.comparing() + thenComparing() |
| Q5 | Comparator class + comparingDouble + thenComparing + list.sort(lambda) |

**Recommended order:** Complete Q1 and Q2 without looking at solutions. Then implement Q3, Q4 and Q5 independently. In particular, practise writing the sorting logic yourself rather than memorising the hints.

### User

1 by comparator 1 by comparable 1 by collections.sort() and Comparator.comparting then comparing and listname.sort(lambda expression) explain all these types with examples

### ChatGPT

In Java, you can sort an `ArrayList` of custom objects in **five important ways**:

1. Using a separate **Comparator class**.
2. Using **Comparable** inside the model class.
3. Using `Collections.sort()`.
4. Using `Comparator.comparing()` and `thenComparing()`.
5. Using `listName.sort()` with a **lambda expression**.

Let's understand each with a common `Employee` class so you can clearly see the differences.

# Common Employee class

We will use this class for all five examples.

```java
class Employee {
    int id;
    String name;
    String department;
    double salary;
    int age;

    Employee(int id, String name, String department,
             double salary, int age) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
        this.age = age;
    }

    public String toString() {
        return id + " " + name + " " + department
               + " " + salary + " " + age;
    }
}
```

Create an ArrayList:

```java
ArrayList<Employee> employees = new ArrayList<>();

employees.add(new Employee(1, "Arun", "IT", 50000, 25));
employees.add(new Employee(2, "Bala", "HR", 40000, 28));
employees.add(new Employee(3, "Charan", "IT", 60000, 23));
employees.add(new Employee(4, "David", "HR", 45000, 26));
```

---

# 1. Sorting using a separate Comparator class

**Concept:** We create another class that implements `Comparator<Employee>`.

This is useful when you want multiple sorting rules without modifying the Employee class.

### Step 1: Create a Comparator class

Sort employees by salary in ascending order.

```java
import java.util.Comparator;

class SalaryComparator implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {

        return Double.compare(e1.salary, e2.salary);
    }
}
```

### Step 2: Use the Comparator

```java
Collections.sort(employees, new SalaryComparator());
```

### How does compare() work?

```java
return Double.compare(e1.salary, e2.salary);
```

| Return value | Meaning |
| --- | --- |
| Negative | e1 comes before e2 |
| Zero | Both are equal for this sorting rule |
| Positive | e1 comes after e2 |

### Descending order

```java
class SalaryDescendingComparator
        implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {
        return Double.compare(e2.salary, e1.salary);
    }
}
```

```java
Collections.sort(employees,
                 new SalaryDescendingComparator());
```

### Sorting by name

```java
class NameComparator implements Comparator<Employee> {

    @Override
    public int compare(Employee e1, Employee e2) {
        return e1.name.compareTo(e2.name);
    }
}
```

```java
Collections.sort(employees, new NameComparator());
```

**Remember:** `Comparator` is an interface used to define an external sorting rule. You can create multiple Comparator classes for the same Employee class.

---

# 2. Sorting using Comparable

**Concept:** The class itself defines its natural/default sorting order.

Unlike Comparator, you implement `Comparable<Employee>` inside the Employee class.

### Step 1: Implement Comparable

```java
class Employee implements Comparable<Employee> {

    int id;
    String name;
    String department;
    double salary;
    int age;

    Employee(int id, String name, String department,
             double salary, int age) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
        this.age = age;
    }

    @Override
    public int compareTo(Employee e) {

        return Double.compare(this.salary, e.salary);
    }

    public String toString() {
        return id + " " + name + " " + salary;
    }
}
```

### Step 2: Sort the employees

```java
Collections.sort(employees);
```

Output order: salary ascending.

### Descending order using Comparable

```java
@Override
public int compareTo(Employee e) {

    return Double.compare(e.salary, this.salary);
}
```

### Sorting by name instead

```java
@Override
public int compareTo(Employee e) {

    return this.name.compareTo(e.name);
}
```

**Important:** A class can implement `Comparable` with one natural ordering at a time. If you need several sorting criteria, use Comparator.

---

# 3. Sorting using Collections.sort()

`Collections.sort()` is a utility method from the `java.util.Collections` class.

It has two commonly used forms.

### Type 1: Without Comparator

```java
Collections.sort(employees);
```

This requires the Employee class to implement `Comparable<Employee>`.

### Type 2: With Comparator

```java
Collections.sort(employees, new SalaryComparator());
```

This uses the external Comparator class from Example 1.

### Other useful Collections methods

```java
Collections.reverse(employees);

Collections.shuffle(employees);

Employee highestSalary =
        Collections.max(employees,
                        new SalaryComparator());

Employee lowestSalary =
        Collections.min(employees,
                        new SalaryComparator());
```

**Key distinction:** `Collections.sort()` is the method that performs sorting. `Comparable` and `Comparator` define how objects should be compared.

---

# 4. Sorting using Comparator.comparing() and thenComparing()

This is a modern and clean approach. You don't need to create a separate Comparator class.

Assume you want to sort employees by:

1. Department ascending.
2. Salary descending within each department.
3. Name ascending if department and salary are equal.

### Step 1: Comparator.comparing()

```java
employees.sort(
    Comparator.comparing(e -> e.department)
);
```

This sorts employees by department alphabetically.

### Step 2: Comparator.comparing() with reversed()

```java
employees.sort(
    Comparator.comparingDouble((Employee e) -> e.salary)
              .reversed()
);
```

This sorts salary in descending order.

### Step 3: Using thenComparing()

```java
employees.sort(
    Comparator.comparing((Employee e) -> e.department)
              .thenComparingDouble(e -> e.salary)
);
```

This sorts by:

- Department ascending.
- Salary ascending within each department.

### Step 4: Multiple sorting conditions

```java
employees.sort(
    Comparator.comparing((Employee e) -> e.department)
              .thenComparing(
                  Comparator.comparingDouble(
                      (Employee e) -> e.salary
                  ).reversed()
              )
              .thenComparing(e -> e.name)
);
```

This sorts by:

| Priority | Sorting condition | Order |
| --- | --- | --- |
| 1 | Department | Ascending |
| 2 | Salary | Descending |
| 3 | Name | Ascending |

### Understanding the methods

| Method | Purpose |
| --- | --- |
| `Comparator.comparing()` | Sort using an object/property |
| `Comparator.comparingInt()` | Sort using an integer property |
| `Comparator.comparingDouble()` | Sort using a double property |
| `thenComparing()` | Add another sorting condition |
| `reversed()` | Reverse the sorting order |
| `thenComparingInt()` | Add another integer-based condition |
| `thenComparingDouble()` | Add another double-based condition |

---

# 5. Sorting using listName.sort() with lambda expression

This is another modern approach.

The `sort()` method belongs directly to the List interface.

### Basic syntax

```java
listName.sort((object1, object2) -> {
    return comparison;
});
```

### Example 1: Salary ascending

```java
employees.sort((e1, e2) -> {

    return Double.compare(e1.salary, e2.salary);

});
```

### Example 2: Salary descending

```java
employees.sort((e1, e2) -> {

    return Double.compare(e2.salary, e1.salary);

});
```

### Example 3: Name alphabetical order

```java
employees.sort((e1, e2) -> {

    return e1.name.compareTo(e2.name);

});
```

### Example 4: Department ascending, salary descending

```java
employees.sort((e1, e2) -> {

    int result = e1.department.compareTo(e2.department);

    if (result == 0) {
        return Double.compare(e2.salary, e1.salary);
    }

    return result;
});
```

### Example 5: Three sorting conditions

Department ascending, salary descending, age ascending.

```java
employees.sort((e1, e2) -> {

    int result = e1.department.compareTo(e2.department);

    if (result == 0) {

        result = Double.compare(e2.salary, e1.salary);
    }

    if (result == 0) {

        result = Integer.compare(e1.age, e2.age);
    }

    return result;
});
```

---

# Comparison of all five approaches

| Approach | Where comparison logic is written | Sorting statement |
| --- | --- | --- |
| Comparator class | Separate class | `Collections.sort(list, comparator)` |
| Comparable | Inside model class | `Collections.sort(list)` |
| Collections.sort | Uses Comparable or Comparator | `Collections.sort(list)` |
| Comparator.comparing | Inside method call | `list.sort(Comparator.comparing(...))` |
| Lambda expression | Inside lambda | `list.sort((a,b) -> ...)` |

**One important thing to understand:** `Collections.sort(list, comparator)` and `list.sort(comparator)` both use Comparator logic. The difference is the method you call, not the comparison principle.

# Practice: Five implementation questions

Try these without looking at the solutions.

| Question | Requirement | Sorting technique |
| --- | --- | --- |
| 1. Employee Management | Create Employee class and sort by salary using a separate Comparator class | Comparator |
| 2. Student Management | Sort students by marks using their own `compareTo()` | Comparable |
| 3. Product Management | Sort products using `Collections.sort()` with natural ordering | Collections.sort |
| 4. Book Management | Sort by category, then price descending, then title | `Comparator.comparing()` + `thenComparing()` |
| 5. Order Management | Sort by customer name, amount descending, and quantity ascending | `list.sort()` + lambda |

## Quick memory trick

- **Comparable:** The class decides how it should be sorted.
- **Comparator:** An external class decides how objects should be sorted.
- **Collections.sort():** Utility method to sort a List.
- **Comparator.comparing():** Create sorting rules concisely using properties.
- **thenComparing():** Add secondary and further sorting conditions.
- **list.sort(lambda):** Write your comparison logic directly inside the List's sort method.

### User

lamda expression : functional interface lambda expressions predefined functional interfaces function interface, predicate functional interface consumer interface supplier interface all with example give single expression lambda multi expression from basic to advance elabore and give i know nothing about these topics
just these bare basics explain from basics dont go advanced basic explain with code examples

### ChatGPT

# Java Lambda Expressions and Functional Interfaces - Complete Beginner Notes

Let's start from absolute zero. You don't need prior knowledge of lambda expressions or functional interfaces.

We will cover only the basics:

1. What is a lambda expression?
2. What is a functional interface?
3. Relationship between lambda expressions and functional interfaces.
4. Single-expression and multi-statement lambda expressions.
5. Predefined functional interfaces:
  - Function
  - Predicate
  - Consumer
  - Supplier

---

# 1. What is a Lambda Expression?

A lambda expression is a short way of writing a method without creating a separate method with a name.

Consider a normal Java method:

```java
public void greet() {
    System.out.println("Hello");
}
```

To call this method:

```java
greet();
```

Now imagine you want to write a small piece of functionality without creating a separate method.

Java provides lambda expressions for this.

**Basic syntax:**

```java
(parameters) -> expression
```

The arrow `->` separates the parameters from the implementation.

Example:

```java
() -> System.out.println("Hello");
```

Explanation:

- `()` means no parameters.
- `->` separates input and implementation.
- `System.out.println("Hello")` is the operation.

Another example:

```java
(a, b) -> a + b
```

Explanation:

- `a` and `b` are input parameters.
- `a + b` is the operation.
- The result is returned automatically when used as a value-returning lambda.

**Important:** A lambda expression is not a normal method. It is an implementation of a functional interface.

---

# 2. What is a Functional Interface?

A functional interface is an interface that contains exactly **one abstract method**.

Example:

```java
interface MyInterface {

    void display();

}
```

This is a functional interface because it has only one abstract method.

We can use the `@FunctionalInterface` annotation.

```java
@FunctionalInterface
interface MyInterface {

    void display();

}
```

The annotation tells Java to check that the interface follows the functional interface rule.

## Without Lambda Expression

Normally, we implement an interface using a class or anonymous class.

```java
interface MyInterface {
    void display();
}

class Demo implements MyInterface {

    public void display() {
        System.out.println("Hello Java");
    }
}

public class Main {

    public static void main(String[] args) {

        Demo d = new Demo();

        d.display();
    }
}
```

Output:

```text
Hello Java
```

Here, we created a separate class just to implement one method.

## With Lambda Expression

We can simplify the same program.

```java
@FunctionalInterface
interface MyInterface {
    void display();
}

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

Look at this statement:

```java
MyInterface obj = () -> System.out.println("Hello Java");
```

Here:

- `MyInterface` is the functional interface.
- `obj` is the reference variable.
- `()` represents the method parameters.
- The lambda provides the implementation of `display()`.

**Remember:** A lambda expression needs a functional interface as its target type.

---

# 3. Single-expression and Multi-statement Lambda Expressions

There are two basic ways to write lambda expressions.

## A. Single-expression lambda

When the lambda contains only one expression, you can write it without curly braces.

Example:

```java
@FunctionalInterface
interface Addition {
    int add(int a, int b);
}

public class Main {

    public static void main(String[] args) {

        Addition obj = (a, b) -> a + b;

        System.out.println(obj.add(10, 20));
    }
}
```

Output:

```text
30
```

Explanation:

```java
(a, b) -> a + b
```

- `a` and `b` are parameters.
- `a + b` is the expression.
- The result is returned automatically.

You don't need to write `return` for this single-expression form.

### Another example: Square of a number

```java
@FunctionalInterface
interface Square {
    int calculate(int n);
}

public class Main {

    public static void main(String[] args) {

        Square s = n -> n * n;

        System.out.println(s.calculate(5));
    }
}
```

Output:

```text
25
```

Notice that when there is only one parameter, parentheses are optional.

Both are valid:

```java
n -> n * n
```

```java
(n) -> n * n
```

## B. Multi-statement lambda

When you have multiple statements, you must use curly braces `{}`.

If the functional interface method returns a value, use `return`.

Example:

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}

public class Main {

    public static void main(String[] args) {

        Calculator obj = (a, b) -> {

            int sum = a + b;

            System.out.println("Addition performed");

            return sum;
        };

        System.out.println(obj.calculate(10, 20));
    }
}
```

Output:

```text
Addition performed
30
```

Explanation:

```java
(a, b) -> {

    int sum = a + b;

    System.out.println("Addition performed");

    return sum;
}
```

Here we have:

1. Multiple statements.
2. Curly braces.
3. Explicit `return` because the method returns an integer.

### Another example: Check even or odd

```java
@FunctionalInterface
interface CheckNumber {
    void check(int n);
}

public class Main {

    public static void main(String[] args) {

        CheckNumber obj = (n) -> {

            if (n % 2 == 0) {
                System.out.println("Even");
            } else {
                System.out.println("Odd");
            }

        };

        obj.check(10);
    }
}
```

Output:

```text
Even
```

Notice that this interface method has `void` return type, so we don't need a return statement.

## Difference between the two

| Single-expression | Multi-statement |
| --- | --- |
| One expression | Multiple statements |
| Curly braces not required | Curly braces required |
| Return is automatic for a value expression | Use explicit `return` when a value is required |
| Example: `a -> a * a` | Example: `a -> { int x = a*a; return x; }` |

---

# 4. Predefined Functional Interfaces

Java already provides functional interfaces in the `java.util.function` package.

Instead of creating our own interfaces every time, we can use these predefined interfaces.

The four important ones are:

## Four important functional interfaces

# F

**Function**

Takes input and returns output.

Input → Output

---

# P

**Predicate**

Takes input and returns true or false.

Input → boolean

---

# C

**Consumer**

Takes input and performs an operation.

Input → No return value

---

# S

**Supplier**

Provides a value without taking input.

No input → Output

Let's understand each one with code.

# 5. Function Functional Interface

**Purpose:** Takes one input and returns one output.

Import:

```java
import java.util.function.Function;
```

Syntax:

```java
Function<InputType, ReturnType> variableName;
```

Example:

```java
Function<Integer, Integer> square = n -> n * n;

System.out.println(square.apply(5));
```

Output:

```text
25
```

Explanation:

```java
Function<Integer, Integer>
```

- First `Integer`: input type.
- Second `Integer`: return type.

```java
n -> n * n
```

Takes a number and returns its square.

### Another example: Convert string to length

```java
import java.util.function.Function;

public class Main {

    public static void main(String[] args) {

        Function<String, Integer> getLength =
                str -> str.length();

        System.out.println(getLength.apply("Java"));
    }
}
```

Output:

```text
4
```

### Function with different input and output types

```java
Function<String, Integer> convert =
        str -> Integer.parseInt(str);

System.out.println(convert.apply("100"));
```

Output:

```text
100
```

**Important method:** `apply()`

We use `apply()` to execute a Function.

---

# 6. Predicate Functional Interface

**Purpose:** Takes one input and returns a boolean value (`true` or `false`).

Import:

```java
import java.util.function.Predicate;
```

Syntax:

```java
Predicate<DataType> variableName;
```

Example: Check whether a number is even.

```java
import java.util.function.Predicate;

public class Main {

    public static void main(String[] args) {

        Predicate<Integer> isEven =
                n -> n % 2 == 0;

        System.out.println(isEven.test(10));

        System.out.println(isEven.test(7));
    }
}
```

Output:

```text
true
false
```

Explanation:

```java
Predicate<Integer>
```

It accepts an Integer and returns a boolean.

**Important method:** `test()`

We use `test()` to execute a Predicate.

### Example 2: Check whether a person is eligible to vote

```java
Predicate<Integer> eligible = age -> age >= 18;

System.out.println(eligible.test(20));
System.out.println(eligible.test(15));
```

Output:

```text
true
false
```

### Example 3: Check whether a string starts with A

```java
Predicate<String> startsWithA =
        name -> name.startsWith("A");

System.out.println(startsWithA.test("Arun"));
System.out.println(startsWithA.test("Bala"));
```

Output:

```text
true
false
```

---

# 7. Consumer Functional Interface

**Purpose:** Takes one input and performs an operation but does not return a value.

Import:

```java
import java.util.function.Consumer;
```

Syntax:

```java
Consumer<DataType> variableName;
```

Example:

```java
import java.util.function.Consumer;

public class Main {

    public static void main(String[] args) {

        Consumer<String> display =
                name -> System.out.println(name);

        display.accept("Hello Java");
    }
}
```

Output:

```text
Hello Java
```

Explanation:

```java
Consumer<String>
```

It accepts a String.

```java
name -> System.out.println(name)
```

It prints the string but does not return anything.

**Important method:** `accept()`

We use `accept()` to execute a Consumer.

### Example 2: Convert a name to uppercase and print

```java
Consumer<String> upperCase =
        name -> System.out.println(name.toUpperCase());

upperCase.accept("java");
```

Output:

```text
JAVA
```

### Example 3: Display employee details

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

```java
Consumer<Employee> display = e -> {

    System.out.println("ID: " + e.id);
    System.out.println("Name: " + e.name);

};

Employee e = new Employee(1, "Arun");

display.accept(e);
```

Output:

```text
ID: 1
Name: Arun
```

---

# 8. Supplier Functional Interface

**Purpose:** Does not take any input but returns a value.

Import:

```java
import java.util.function.Supplier;
```

Syntax:

```java
Supplier<ReturnType> variableName;
```

Example:

```java
import java.util.function.Supplier;

public class Main {

    public static void main(String[] args) {

        Supplier<String> message =
                () -> "Welcome to Java";

        System.out.println(message.get());
    }
}
```

Output:

```text
Welcome to Java
```

Explanation:

```java
Supplier<String>
```

It does not accept input. It returns a String.

```java
() -> "Welcome to Java"
```

No parameters, returns a string.

**Important method:** `get()`

We use `get()` to execute a Supplier.

### Example 2: Generate a random number

```java
Supplier<Integer> randomNumber =
        () -> (int)(Math.random() * 100);

System.out.println(randomNumber.get());
```

It generates a random integer between 0 and 99.

### Example 3: Generate a default employee

```java
Supplier<Employee> employeeSupplier =
        () -> new Employee(101, "Arun");

Employee e = employeeSupplier.get();

System.out.println(e.id);
System.out.println(e.name);
```

Output:

```text
101
Arun
```

---

# 9. Comparison of all four interfaces

This is particularly important to remember for programming examinations.

| Interface | Input | Return | Method |
| --- | --- | --- | --- |
| Function | One | One value | `apply()` |
| Predicate | One | Boolean | `test()` |
| Consumer | One | Nothing (`void`) | `accept()` |
| Supplier | Nothing | One value | `get()` |

## Easy way to remember

- Function: Input → Output.
- Predicate: Input → True/False.
- Consumer: Input → Action.
- Supplier: Output without input.

---

# 10. Complete program using all four interfaces

Let's use all four in a single program.

```java
import java.util.function.*;

public class Main {

    public static void main(String[] args) {

        // FUNCTION
        Function<Integer, Integer> square =
                n -> n * n;

        System.out.println("Square: " + square.apply(5));

        // PREDICATE
        Predicate<Integer> isEven =
                n -> n % 2 == 0;

        System.out.println("Even: " + isEven.test(10));

        // CONSUMER
        Consumer<String> display =
                name -> System.out.println("Hello " + name);

        display.accept("Arun");

        // SUPPLIER
        Supplier<String> message =
                () -> "Welcome to Java";

        System.out.println(message.get());
    }
}
```

Output:

```text
Square: 25
Even: true
Hello Arun
Welcome to Java
```

---

# 11. Basic practice questions

Try implementing these yourself.

| No. | Question | Functional interface |
| --- | --- | --- |
| 1 | Accept an integer and return its cube | Function |
| 2 | Accept a number and check whether it is positive | Predicate |
| 3 | Accept a string and print it in lowercase | Consumer |
| 4 | Return a fixed welcome message without input | Supplier |
| 5 | Accept a string and return its length | Function |
| 6 | Check whether a name starts with the letter S | Predicate |
| 7 | Accept an employee object and print its details | Consumer |
| 8 | Return a new Student object with default values | Supplier |

## Final revision cheat sheet

```java
// LAMBDA EXPRESSION

() -> System.out.println("Hello");

n -> n * n;

(a, b) -> a + b;

// FUNCTION
Function<Integer, Integer> f = n -> n * n;
f.apply(5);

// PREDICATE
Predicate<Integer> p = n -> n > 10;
p.test(20);

// CONSUMER
Consumer<String> c = s -> System.out.println(s);
c.accept("Java");

// SUPPLIER
Supplier<String> s = () -> "Hello";
s.get();
```

**Most important points for your exam:**

1. A functional interface has exactly one abstract method.
2. Lambda expressions provide an implementation of that method.
3. A single-expression lambda does not need curly braces.
4. A multi-statement lambda needs curly braces.
5. `Function` uses `apply()`.
6. `Predicate` uses `test()`.
7. `Consumer` uses `accept()`.
8. `Supplier` uses `get()`.
9. All four predefined interfaces are available in `java.util.function`.

These are the fundamentals you should understand before moving to more complicated lambda expressions.

### User

give simple class + lamda all 4 types and functional interface based implementation basic problem last 1 moderate

### ChatGPT

# Java Lambda Expression - 5 Class-Based Practice Problems

These problems use **classes + functional interfaces + lambda expressions**. Each problem has a simple implementation, progressing from basic to moderate.

We will cover:

1. Function
2. Predicate
3. Consumer
4. Supplier
5. A moderate problem combining all four.

---

## 1. Student Marks - Function

(Basic) (Function)

**Problem:** Create a Student class with name and marks. Use a Function to calculate and return the student's grade based on marks.

Grade rules:

- Marks 90 or above → A
- Marks 75 or above → B
- Marks 50 or above → C
- Otherwise → Fail

**Code:**

```java
import java.util.function.Function;

class Student {
    String name;
    int marks;

    Student(String name, int marks) {
        this.name = name;
        this.marks = marks;
    }
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student("Arun", 85);

        Function<Student, String> calculateGrade = student -> {

            if (student.marks >= 90) {
                return "A";
            }
            else if (student.marks >= 75) {
                return "B";
            }
            else if (student.marks >= 50) {
                return "C";
            }
            else {
                return "Fail";
            }
        };

        String grade = calculateGrade.apply(s);

        System.out.println(s.name);
        System.out.println("Grade: " + grade);
    }
}
```

Output:

```text
Arun
Grade: B
```

**Understand:**

- Input: Student object.
- Output: String (grade).
- Method: `apply()`.

---

## 2. Employee Eligibility - Predicate

(Basic) (Predicate)

**Problem:** Create an Employee class with name, age and salary. Use Predicate to check whether an employee is eligible for a salary bonus.

Condition:

- Age must be at least 21.
- Salary must be less than 50000.

Both conditions must be satisfied.

**Code:**

```java
import java.util.function.Predicate;

class Employee {
    String name;
    int age;
    double salary;

    Employee(String name, int age, double salary) {
        this.name = name;
        this.age = age;
        this.salary = salary;
    }
}

public class Main {

    public static void main(String[] args) {

        Employee e = new Employee("Bala", 25, 40000);

        Predicate<Employee> eligible = emp -> {

            return emp.age >= 21 && emp.salary < 50000;

        };

        if (eligible.test(e)) {
            System.out.println("Eligible for bonus");
        }
        else {
            System.out.println("Not eligible");
        }
    }
}
```

Output:

```text
Eligible for bonus
```

**Understand:**

- Input: Employee object.
- Output: `true` or `false`.
- Method: `test()`.

---

## 3. Product Details - Consumer

(Basic) (Consumer)

**Problem:** Create a Product class with product ID, name and price. Use Consumer to display product details.

**Code:**

```java
import java.util.function.Consumer;

class Product {
    int id;
    String name;
    double price;

    Product(int id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }
}

public class Main {

    public static void main(String[] args) {

        Product p = new Product(101, "Laptop", 55000);

        Consumer<Product> display = product -> {

            System.out.println("Product ID: " + product.id);
            System.out.println("Name: " + product.name);
            System.out.println("Price: " + product.price);

        };

        display.accept(p);
    }
}
```

Output:

```text
Product ID: 101
Name: Laptop
Price: 55000.0
```

**Understand:**

- Input: Product object.
- Output: Nothing (`void`).
- Method: `accept()`.

---

## 4. Account Creation - Supplier

(Basic) (Supplier)

**Problem:** Create a BankAccount class with account number, holder name and balance. Use Supplier to create and return a default bank account.

Default values:

- Account number: 1001
- Holder name: Arun
- Balance: 5000

**Code:**

```java
import java.util.function.Supplier;

class BankAccount {
    int accountNumber;
    String holderName;
    double balance;

    BankAccount(int accountNumber, String holderName,
                double balance) {

        this.accountNumber = accountNumber;
        this.holderName = holderName;
        this.balance = balance;
    }
}

public class Main {

    public static void main(String[] args) {

        Supplier<BankAccount> createAccount = () -> {

            return new BankAccount(1001, "Arun", 5000);

        };

        BankAccount account = createAccount.get();

        System.out.println("Account: " + account.accountNumber);
        System.out.println("Holder: " + account.holderName);
        System.out.println("Balance: " + account.balance);
    }
}
```

Output:

```text
Account: 1001
Holder: Arun
Balance: 5000.0
```

**Understand:**

- Input: Nothing.
- Output: BankAccount object.
- Method: `get()`.

---

## 5. Online Shopping Management - All Four Interfaces

(Moderate)

**Problem:** Create a Product class with ID, name, category, price and quantity.

Implement the following operations using all four functional interfaces:

1. Function: Calculate total product value (`price × quantity`).
2. Predicate: Check whether the product is available (quantity greater than zero).
3. Consumer: Display product details.
4. Supplier: Create a default product.

**Code:**

```java
import java.util.function.*;

class Product {

    int id;
    String name;
    String category;
    double price;
    int quantity;

    Product(int id, String name, String category,
            double price, int quantity) {

        this.id = id;
        this.name = name;
        this.category = category;
        this.price = price;
        this.quantity = quantity;
    }
}

public class Main {

    public static void main(String[] args) {

        // SUPPLIER: Create default product

        Supplier<Product> createProduct = () -> {

            return new Product(
                101, "Laptop", "Electronics", 50000, 5
            );

        };

        Product p = createProduct.get();

        // FUNCTION: Calculate total inventory value

        Function<Product, Double> calculateValue = product -> {

            return product.price * product.quantity;

        };

        double totalValue = calculateValue.apply(p);

        // PREDICATE: Check availability

        Predicate<Product> checkAvailability = product -> {

            return product.quantity > 0;

        };

        boolean available = checkAvailability.test(p);

        // CONSUMER: Display product details

        Consumer<Product> displayProduct = product -> {

            System.out.println("Product ID: " + product.id);
            System.out.println("Name: " + product.name);
            System.out.println("Category: " + product.category);
            System.out.println("Price: " + product.price);
            System.out.println("Quantity: " + product.quantity);

        };

        displayProduct.accept(p);

        // Display calculated results

        System.out.println("Total Value: " + totalValue);

        System.out.println("Available: " + available);
    }
}
```

Output:

```text
Product ID: 101
Name: Laptop
Category: Electronics
Price: 50000.0
Quantity: 5
Total Value: 250000.0
Available: true
```

---

## Quick revision

| Problem | Class | Functional interface | Method |
| --- | --- | --- | --- |
| 1 | Student | Function | `apply()` |
| 2 | Employee | Predicate | `test()` |
| 3 | Product | Consumer | `accept()` |
| 4 | BankAccount | Supplier | `get()` |
| 5 | Product | All four | All four methods |

## Your practice challenge

Try these without referring to the solutions:

1. **Student:** Function to calculate percentage from obtained marks and total marks.
2. **Employee:** Predicate to check whether salary is greater than 30000.
3. **Book:** Consumer to print book name, author and price.
4. **Car:** Supplier to create a default Car object.
5. **Moderate - Library:** Create a Book class with ID, title, author and price. Use Function to calculate discounted price, Predicate to check whether price is above 500, Consumer to display details, and Supplier to create a default Book.

**Exam tip:** Practise creating the class first, then declare the functional interface variable with a lambda, and finally execute it using `apply()`, `test()`, `accept()` or `get()`.

### User

springboot add get all update delete get simple crud operations @Entity dto also @Repository @Service command line runner simple give code for each dont miss single spring data jpa hsql db do using optional if optional empty non empty add in repository like that no rest api just crud operations only

### ChatGPT

# Spring Boot CRUD Operations Using Spring Data JPA + HSQLDB

We will build a simple **Employee Management application** using:

- Spring Boot
- Spring Data JPA
- HSQLDB (in-memory database)
- `@Entity`
- DTO (Data Transfer Object)
- `@Repository`
- `@Service`
- `CommandLineRunner`
- `Optional` $`isPresent()`, `isEmpty()`, `orElse()`, `orElseThrow()`$

**No REST API, no Controller, no Postman.** We will execute all CRUD operations directly through `CommandLineRunner`.

## 1. Project structure

Create a Spring Boot project with this structure:

```text
src/main/java
    com.example.demo
        DemoApplication.java

        entity
            Employee.java

        dto
            EmployeeDTO.java

        repository
            EmployeeRepository.java

        service
            EmployeeService.java

src/main/resources
    application.properties
```

## 2. Maven dependencies

Add these dependencies to `pom.xml`.

```xml
<dependencies>

    <!-- Spring Boot Starter -->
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

## 3. Configure HSQLDB

File: `application.properties`

```properties
spring.datasource.url=jdbc:hsqldb:mem:employeedb
spring.datasource.driver-class-name=org.hsqldb.jdbc.JDBCDriver
spring.datasource.username=SA
spring.datasource.password=

spring.jpa.database-platform=org.hibernate.dialect.HSQLDialect

spring.jpa.hibernate.ddl-auto=create-drop

spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

**Explanation:**

| Property | Purpose |
| --- | --- |
| `jdbc:hsqldb:mem:employeedb` | Creates an in-memory HSQL database |
| `SA` | Default HSQLDB username |
| `ddl-auto=create-drop` | Creates tables when the application starts and drops them when it stops |
| `show-sql=true` | Displays SQL queries in the console |

Since this is an in-memory database, data is not permanently stored after the application stops.

---

# 4. Create Entity class - @Entity

An Entity represents a database table.

File: `Employee.java`

```java
package com.example.demo.entity;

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

    // Default constructor
    public Employee() {
    }

    // Parameterized constructor
    public Employee(String name, String department, double salary) {
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    // Getters and Setters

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

### Understand the annotations

| Annotation | Meaning |
| --- | --- |
| `@Entity` | Marks the class as a database entity |
| `@Table` | Specifies the database table name |
| `@Id` | Specifies the primary key |
| `@GeneratedValue` | Automatically generates the ID |
| `GenerationType.IDENTITY` | Uses database identity generation |

**Important:** JPA requires a no-argument constructor for entity classes.

---

# 5. Create DTO class

DTO stands for **Data Transfer Object**.

It is used to transfer data between different layers without exposing the Entity directly.

File: `EmployeeDTO.java`

```java
package com.example.demo.dto;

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

    // Getters and Setters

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

### Why do we need DTO?

Suppose your database entity contains 10 fields, but you only want to transfer 4 fields.

You can create a DTO containing those 4 fields.

For this basic application, our Entity and DTO contain the same fields to make conversion easy.

---

# 6. Create Repository - @Repository

File: `EmployeeRepository.java`

```java
package com.example.demo.repository;

import com.example.demo.entity.Employee;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

}
```

That's it!

You do not need to implement the CRUD methods manually.

`JpaRepository<Employee, Long>` provides predefined methods.

| Method | Purpose |
| --- | --- |
| `save(employee)` | Insert or update |
| `findAll()` | Get all employees |
| `findById(id)` | Get employee by ID |
| `deleteById(id)` | Delete by ID |
| `delete(employee)` | Delete an entity |
| `existsById(id)` | Check whether ID exists |
| `count()` | Count all records |
| `saveAll(list)` | Save multiple employees |

### Important: findById() returns Optional

```java
Optional<Employee> employee = repository.findById(1L);
```

Why `Optional`?

Because an employee with ID 1 might exist or might not exist.

Instead of directly returning an Employee, Spring Data JPA returns:

- `Optional` containing an Employee if found.
- `Optional.empty()` if not found.

---

# 7. Create Service - @Service

The Service layer contains the actual business logic.

Our Service will implement:

1. Add employee.
2. Get all employees.
3. Get employee by ID.
4. Update employee.
5. Delete employee.

File: `EmployeeService.java`

```java
package com.example.demo.service;

import com.example.demo.dto.EmployeeDTO;
import com.example.demo.entity.Employee;
import com.example.demo.repository.EmployeeRepository;

import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;
import java.util.stream.Collectors;

@Service
public class EmployeeService {

    private final EmployeeRepository repository;

    // Constructor injection
    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    // Convert Entity to DTO
    private EmployeeDTO convertToDTO(Employee employee) {

        return new EmployeeDTO(
                employee.getId(),
                employee.getName(),
                employee.getDepartment(),
                employee.getSalary()
        );
    }

    // Convert DTO to Entity
    private Employee convertToEntity(EmployeeDTO dto) {

        Employee employee = new Employee();

        employee.setId(dto.getId());
        employee.setName(dto.getName());
        employee.setDepartment(dto.getDepartment());
        employee.setSalary(dto.getSalary());

        return employee;
    }

    // 1. ADD EMPLOYEE

    public EmployeeDTO addEmployee(EmployeeDTO dto) {

        Employee employee = convertToEntity(dto);

        // ID is generated by database
        employee.setId(null);

        Employee savedEmployee = repository.save(employee);

        return convertToDTO(savedEmployee);
    }

    // 2. GET ALL EMPLOYEES

    public List<EmployeeDTO> getAllEmployees() {

        List<Employee> employees = repository.findAll();

        return employees.stream()
                .map(employee -> convertToDTO(employee))
                .collect(Collectors.toList());
    }

    // 3. GET EMPLOYEE BY ID

    public Optional<EmployeeDTO> getEmployeeById(Long id) {

        Optional<Employee> employee = repository.findById(id);

        if (employee.isPresent()) {

            return Optional.of(
                    convertToDTO(employee.get())
            );

        } else {

            return Optional.empty();
        }
    }

    // 4. UPDATE EMPLOYEE

    public Optional<EmployeeDTO> updateEmployee(
            Long id, EmployeeDTO dto) {

        Optional<Employee> optionalEmployee =
                repository.findById(id);

        if (optionalEmployee.isPresent()) {

            Employee employee = optionalEmployee.get();

            employee.setName(dto.getName());
            employee.setDepartment(dto.getDepartment());
            employee.setSalary(dto.getSalary());

            Employee updatedEmployee =
                    repository.save(employee);

            return Optional.of(
                    convertToDTO(updatedEmployee)
            );

        } else {

            return Optional.empty();
        }
    }

    // 5. DELETE EMPLOYEE

    public boolean deleteEmployee(Long id) {

        Optional<Employee> optionalEmployee =
                repository.findById(id);

        if (optionalEmployee.isPresent()) {

            repository.delete(optionalEmployee.get());

            return true;

        } else {

            return false;
        }
    }
}
```

## Understand Optional properly

This is one of the important concepts in this CRUD application.

### A. isPresent()

Checks whether a value exists.

```java
Optional<Employee> employee = repository.findById(1L);

if (employee.isPresent()) {

    System.out.println(employee.get());

}
```

If employee exists, `isPresent()` returns `true`.

### B. isEmpty()

Checks whether a value does not exist.

```java
Optional<Employee> employee = repository.findById(100L);

if (employee.isEmpty()) {

    System.out.println("Employee not found");

}
```

### C. get()

Retrieves the value inside Optional.

```java
if (employee.isPresent()) {

    Employee e = employee.get();

    System.out.println(e.getName());
}
```

Do not call `get()` without checking whether the Optional contains a value.

### D. orElse()

Provides a default value when the Optional is empty.

```java
Employee e = repository.findById(100L)
        .orElse(new Employee("Default", "IT", 0));

System.out.println(e.getName());
```

If ID 100 exists, you get that employee. Otherwise, you get the default Employee object.

### E. orElseThrow()

Throws an exception if the value is not present.

```java
Employee e = repository.findById(100L)
        .orElseThrow(() ->
            new RuntimeException("Employee not found")
        );
```

### Optional methods summary

| Method | Purpose |
| --- | --- |
| `isPresent()` | Checks if value exists |
| `isEmpty()` | Checks if value is empty |
| `get()` | Retrieves value |
| `orElse()` | Returns default value if empty |
| `orElseThrow()` | Throws exception if empty |
| `ifPresent()` | Executes an operation if value exists |

---

# 8. CommandLineRunner - Execute CRUD operations

Now we will execute all CRUD operations without creating a Controller or REST API.

File: `DemoApplication.java`

```java
package com.example.demo;

import com.example.demo.dto.EmployeeDTO;
import com.example.demo.service.EmployeeService;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

import java.util.List;
import java.util.Optional;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {

        SpringApplication.run(DemoApplication.class, args);

    }

    @Bean
    CommandLineRunner run(EmployeeService service) {

        return args -> {

            // 1. ADD EMPLOYEES

            System.out.println("\n--- ADD EMPLOYEES ---");

            EmployeeDTO e1 = new EmployeeDTO(
                    null, "Arun", "IT", 50000
            );

            EmployeeDTO e2 = new EmployeeDTO(
                    null, "Bala", "HR", 40000
            );

            EmployeeDTO e3 = new EmployeeDTO(
                    null, "Charan", "Finance", 60000
            );

            System.out.println(service.addEmployee(e1));

            System.out.println(service.addEmployee(e2));

            System.out.println(service.addEmployee(e3));

            // 2. GET ALL EMPLOYEES

            System.out.println("\n--- GET ALL EMPLOYEES ---");

            List<EmployeeDTO> employees =
                    service.getAllEmployees();

            employees.forEach(System.out::println);

            // 3. GET EMPLOYEE BY ID

            System.out.println("\n--- GET EMPLOYEE BY ID ---");

            Optional<EmployeeDTO> employee =
                    service.getEmployeeById(1L);

            if (employee.isPresent()) {

                System.out.println(employee.get());

            } else {

                System.out.println("Employee not found");
            }

            // 4. UPDATE EMPLOYEE

            System.out.println("\n--- UPDATE EMPLOYEE ---");

            EmployeeDTO updatedDTO = new EmployeeDTO(
                    null, "Arun Kumar", "Development", 75000
            );

            Optional<EmployeeDTO> updated =
                    service.updateEmployee(1L, updatedDTO);

            if (updated.isPresent()) {

                System.out.println("Updated successfully");

                System.out.println(updated.get());

            } else {

                System.out.println("Employee not found");
            }

            // 5. DELETE EMPLOYEE

            System.out.println("\n--- DELETE EMPLOYEE ---");

            boolean deleted = service.deleteEmployee(2L);

            if (deleted) {

                System.out.println("Deleted successfully");

            } else {

                System.out.println("Employee not found");
            }

            // 6. GET ALL AFTER UPDATE AND DELETE

            System.out.println("\n--- FINAL EMPLOYEE LIST ---");

            service.getAllEmployees()
                    .forEach(System.out::println);

        };
    }
}
```

**What is CommandLineRunner?**

`CommandLineRunner` is an interface provided by Spring Boot.

It executes its `run()` method automatically after the Spring application context has started.

```java
@Bean
CommandLineRunner run(EmployeeService service) {

    return args -> {

        // Your code executes here

    };
}
```

You don't need to manually create an EmployeeService object. Spring automatically injects it.

---

# 9. Expected execution flow

When you run `DemoApplication.java`, the following operations happen automatically:

1. **Add employees**  
Insert Arun, Bala and Charan into HSQLDB.
2. **Get all employees**  
Retrieve all three employees.
3. **Get employee by ID**  
Find employee with ID 1.
4. **Update employee**  
Change Arun's name, department and salary.
5. **Delete employee**  
Delete employee with ID 2 (Bala).
6. **Get all employees again**  
Display the final records.

Expected final records (IDs are generated by the database):

```text
EmployeeDTO{
    id=1,
    name='Arun Kumar',
    department='Development',
    salary=75000.0
}

EmployeeDTO{
    id=3,
    name='Charan',
    department='Finance',
    salary=60000.0
}
```

# 10. Understand the complete architecture

**CommandLineRunner**

Executes CRUD operations

**EmployeeService (@Service)**

Business logic + DTO conversion + Optional handling

**EmployeeRepository (@Repository)**

JpaRepository predefined methods

**Spring Data JPA / Hibernate**

Converts Java operations into SQL

**HSQLDB**

Employee database table

# 11. Important CRUD revision

| Operation | Service method | Repository method |
| --- | --- | --- |
| Add | `addEmployee()` | `save()` |
| Get all | `getAllEmployees()` | `findAll()` |
| Get by ID | `getEmployeeById()` | `findById()` |
| Update | `updateEmployee()` | `findById()` + `save()` |
| Delete | `deleteEmployee()` | `findById()` + `delete()` |

**Important concepts to remember:**

- `@Entity` - Java class mapped to a database table.
- DTO - Transfers data between application layers.
- `@Repository` - Provides database access.
- `JpaRepository` - Provides predefined CRUD methods.
- `@Service` - Contains business logic.
- `Optional` - Handles values that may or may not exist.
- `@Bean` - Registers an object in the Spring container.
- `CommandLineRunner` - Executes code after application startup.
- `save()` - Used for both insert and update.

**One distinction:** `findById()` already returns `Optional<Employee>` because it is inherited from `JpaRepository`. You do not need to declare it again in `EmployeeRepository`.

This completes a basic Spring Boot CRUD application using Spring Data JPA and HSQLDB, without REST APIs or controllers.

### User

give 10 basic questions from these single table based all crud operations + regex and number based validation

### ChatGPT

# 10 Spring Boot Basic CRUD Practice Questions - Single Table

These questions are based on the concepts you just learned:

- Spring Boot
- Spring Data JPA
- HSQLDB
- `@Entity`
- DTO
- `@Repository`
- `@Service`
- `Optional`
- `CommandLineRunner`
- CRUD operations
- Regex validation
- Number-based validation

**Instructions:** For every question, create only one database table. Implement operations through `CommandLineRunner`. Do not create REST APIs or Controllers.

For validation, use Java's `Pattern` and `Matcher` or `String.matches()`.

---

## 1. Student Management System

(Basic)

Create a `Student` entity with:

| Field | Data type |
| --- | --- |
| id | Long |
| name | String |
| email | String |
| age | int |
| marks | double |

**Requirements:**

1. Add 5 students.
2. Get all students.
3. Get student by ID using Optional.
4. Update student marks.
5. Delete a student by ID.
6. Check whether a student exists using `existsById()`.

**Validation:**

- Name should contain only alphabets.
- Age must be between 18 and 30.
- Marks must be between 0 and 100.
- Email must follow a valid email pattern.

---

## 2. Employee Management System

(Basic)

Create an `Employee` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| name | String |
| email | String |
| department | String |
| salary | double |
| experience | int |

**Requirements:**

1. Add employees.
2. Display all employees.
3. Find an employee by ID.
4. Update employee salary.
5. Delete an employee.
6. Display employees belonging to a particular department.

**Validation:**

- Employee name should contain alphabets and spaces only.
- Email should have a valid email format.
- Salary must be greater than 0.
- Experience must be between 0 and 40.

---

## 3. Product Inventory Management

(Basic)

Create a `Product` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| productName | String |
| productCode | String |
| category | String |
| price | double |
| quantity | int |

**Requirements:**

1. Add 5 products.
2. Get all products.
3. Find product by ID.
4. Update product price.
5. Update product quantity.
6. Delete a product.
7. Calculate total inventory value.

**Validation:**

- Product name should contain alphabets and spaces.
- Product code must follow `PRD` followed by 4 digits. Example: `PRD1234`.
- Price must be greater than 0.
- Quantity must be between 0 and 10000.

---

## 4. Bank Account Management

(Basic)

Create a `BankAccount` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| accountHolder | String |
| accountNumber | String |
| accountType | String |
| balance | double |
| mobileNumber | String |

**Requirements:**

1. Create 5 bank accounts.
2. Display all accounts.
3. Find account by ID.
4. Update account balance.
5. Delete account.
6. Find account using account number.

**Validation:**

- Account holder should contain alphabets and spaces.
- Account number must contain exactly 12 digits.
- Mobile number must contain exactly 10 digits.
- Balance cannot be negative.

---

## 5. Library Book Management

(Basic)

Create a `Book` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| title | String |
| author | String |
| isbn | String |
| price | double |
| pages | int |

**Requirements:**

1. Add 5 books.
2. Get all books.
3. Find book by ID.
4. Update book price.
5. Delete book.
6. Find books by author.
7. Calculate total price of all books.

**Validation:**

- Title and author should contain alphabets and spaces.
- ISBN must contain exactly 13 digits.
- Price must be greater than 0.
- Pages must be between 1 and 3000.

---

## 6. Customer Management System

(Basic-Intermediate)

Create a `Customer` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| customerName | String |
| email | String |
| mobileNumber | String |
| age | int |
| pincode | String |

**Requirements:**

1. Add customers.
2. Display all customers.
3. Get customer by ID.
4. Update customer email.
5. Update mobile number.
6. Delete customer.
7. Find customers by pincode.

**Validation:**

- Customer name should contain alphabets and spaces.
- Email should be valid.
- Mobile number must contain exactly 10 digits.
- Age must be between 18 and 100.
- Pincode must contain exactly 6 digits.

---

## 7. Vehicle Management System

(Basic-Intermediate)

Create a `Vehicle` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| ownerName | String |
| vehicleNumber | String |
| vehicleType | String |
| price | double |
| manufacturingYear | int |

**Requirements:**

1. Add vehicles.
2. Get all vehicles.
3. Get vehicle by ID.
4. Update vehicle price.
5. Delete vehicle.
6. Find vehicle using registration number.

**Validation:**

- Owner name should contain alphabets and spaces.
- Vehicle number must follow Indian registration format, such as `TN01AB1234`.
- Price must be greater than 0.
- Manufacturing year must be between 1990 and 2026.

---

## 8. Hospital Patient Management

(Intermediate)

Create a `Patient` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| patientName | String |
| patientCode | String |
| age | int |
| mobileNumber | String |
| consultationFee | double |
| bloodGroup | String |

**Requirements:**

1. Register 5 patients.
2. Display all patients.
3. Get patient by ID.
4. Update consultation fee.
5. Delete patient.
6. Find patients by blood group.
7. Calculate total consultation fees.

**Validation:**

- Patient name should contain alphabets and spaces.
- Patient code must follow `PAT` followed by 5 digits. Example: `PAT12345`.
- Mobile number must contain exactly 10 digits.
- Age must be between 0 and 120.
- Consultation fee cannot be negative.
- Blood group must be one of `A+`, `A-`, `B+`, `B-`, `O+`, `O-`, `AB+`, `AB-`.

---

## 9. Online Order Management

(Intermediate)

Create an `Order` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| orderNumber | String |
| customerName | String |
| productName | String |
| quantity | int |
| totalAmount | double |
| mobileNumber | String |

**Requirements:**

1. Add 5 orders.
2. Display all orders.
3. Find order by ID.
4. Update order quantity and amount.
5. Delete an order.
6. Find orders by customer name.
7. Calculate total sales amount.
8. Find orders with total amount greater than ₹5000.

**Validation:**

- Order number must follow `ORD` followed by 6 digits. Example: `ORD123456`.
- Customer name should contain alphabets and spaces.
- Quantity must be between 1 and 1000.
- Total amount must be greater than 0.
- Mobile number must contain exactly 10 digits.

---

## 10. Employee Payroll Management

(Moderate - Final Question)

Create an `EmployeePayroll` entity.

| Field | Data type |
| --- | --- |
| id | Long |
| employeeCode | String |
| employeeName | String |
| email | String |
| mobileNumber | String |
| basicSalary | double |
| hra | double |
| deductions | double |
| experience | int |

**Requirements:**

1. Add 5 employees.
2. Display all employee payroll records.
3. Find an employee by ID using Optional.
4. Update basic salary.
5. Delete an employee.
6. Calculate gross salary:  
`grossSalary = basicSalary + hra`
7. Calculate net salary:  
`netSalary = basicSalary + hra - deductions`
8. Find employees whose net salary is greater than ₹50,000.
9. Find employees with experience greater than 5 years.
10. Calculate the total salary expenditure.
11. Find the employee with the highest net salary.
12. Validate all fields before saving an employee.

**Validation requirements:**

| Field | Validation |
| --- | --- |
| Employee code | `EMP` followed by 4 digits |
| Employee name | Alphabets and spaces only |
| Email | Valid email format |
| Mobile | Exactly 10 digits |
| Basic salary | Greater than 0 |
| HRA | Cannot be negative |
| Deductions | Cannot be negative and cannot exceed gross salary |
| Experience | Between 0 and 40 |

---

# Regex cheat sheet for all 10 questions

These patterns will help you implement the validations.

| Validation | Regex | Example |
| --- | --- | --- |
| Alphabets only | `^[A-Za-z]+$` | Arun |
| Alphabets and spaces | `^[A-Za-z ]+$` | Arun Kumar |
| Exactly 10 digits | `^[0-9]{10}$` | 9876543210 |
| Exactly 6 digits | `^[0-9]{6}$` | 600001 |
| Exactly 12 digits | `^[0-9]{12}$` | Account number |
| Exactly 13 digits | `^[0-9]{13}$` | ISBN |
| Product code | `^PRD[0-9]{4}$` | PRD1234 |
| Patient code | `^PAT[0-9]{5}$` | PAT12345 |
| Order number | `^ORD[0-9]{6}$` | ORD123456 |
| Employee code | `^EMP[0-9]{4}$` | EMP1234 |
| Indian vehicle number (simplified) | `^[A-Z]{2}[0-9]{2}[A-Z]{2}[0-9]{4}$` | TN01AB1234 |

**Email validation (basic):**

```java
^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$
```

## How to implement regex validation

```java
public static boolean validateName(String name) {

    return name.matches("^[A-Za-z ]+$");
}

public static boolean validateMobile(String mobile) {

    return mobile.matches("^[0-9]{10}$");
}

public static boolean validateEmployeeCode(String code) {

    return code.matches("^EMP[0-9]{4}$");
}
```

## Number-based validation examples

```java
public static boolean validateAge(int age) {

    return age >= 18 && age <= 100;
}

public static boolean validateSalary(double salary) {

    return salary > 0;
}

public static boolean validateQuantity(int quantity) {

    return quantity >= 0 && quantity <= 10000;
}
```

---

# Recommended implementation order



1. DTO
2. Repository
3. Service (Add, Get All, Get By ID, Update, Delete)
4. Validation methods
5. CommandLineRunner to test everything

Do not skip Optional handling or invalid input testing. Those are important parts of these exercises.

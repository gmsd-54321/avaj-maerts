> https://chatgpt.com/c/6b280349-7050-83ec-8b82-7693d36b2b36

# Java Enum Class Examples

### User

based on these topics give class based questions for this problem statement for this give 5 questions class based coding problem only enum defnition syntax declaration using in if switch for loop values ordinal and then enum 1 more variable like small(1) and how can u use that in sorting array list comparator for sorting based on enum

### ChatGPT

# Java Enum - Class-Based Coding Practice

Below are **5 class-based Java coding problems** focused exclusively on enums and their integration with OOP, `if`, `switch`, loops, `ordinal()`, `values()`, and `ArrayList` sorting using `Comparator`.

The questions progress from basic to advanced. Each problem requires multiple classes, constructors, methods and enum usage.

## First: Enum concepts you must know

### 1. Enum definition and declaration

```java
enum Size {
    SMALL, MEDIUM, LARGE, EXTRA_LARGE
}
```

Using enum inside a class:

```java
class Product {
    int id;
    String name;
    Size size;

    Product(int id, String name, Size size) {
        this.id = id;
        this.name = name;
        this.size = size;
    }
}
```

### 2. Enum with an additional variable

```java
enum Size {
    SMALL(1),
    MEDIUM(2),
    LARGE(3),
    EXTRA_LARGE(4);

    int value;

    Size(int value) {
        this.value = value;
    }
}
```

Here:

- `SMALL` has value 1.
- `MEDIUM` has value 2.
- `LARGE` has value 3.
- `EXTRA_LARGE` has value 4.

### 3. Important enum methods

**values() - Get all enum constants**

```java
for (Size s : Size.values()) {
    System.out.println(s);
}
```

**ordinal() - Get index position (starts from 0)**

```java
System.out.println(Size.SMALL.ordinal()); // 0
System.out.println(Size.LARGE.ordinal()); // 2
```

**Using enum in if condition**

```java
Size s = Size.MEDIUM;

if (s == Size.MEDIUM) {
    System.out.println("Medium selected");
}
```

**Using enum in switch**

```java
switch (s) {
    case SMALL:
        System.out.println("Small");
        break;

    case MEDIUM:
        System.out.println("Medium");
        break;

    case LARGE:
        System.out.println("Large");
        break;
}
```

**Accessing the additional variable**

```java
System.out.println(Size.SMALL.value); // 1
```

### 4. Sorting ArrayList using enum and Comparator

Suppose each product has an enum size.

```java
products.sort(
    Comparator.comparingInt(p -> p.size.value)
);
```

This sorts products according to the custom enum value.

Alternatively, sorting by enum declaration order:

```java
products.sort(
    Comparator.comparingInt(p -> p.size.ordinal())
);
```

To sort in descending order:

```java
products.sort(
    Comparator.comparingInt((Product p) -> p.size.value)
              .reversed()
);
```

**Important distinction:**

| Method | Sorting basis |
| --- | --- |
| `ordinal()` | Enum declaration position |
| `value` | Custom integer assigned to enum |
| `Comparator` | Defines the sorting logic |

Prefer custom values when the actual business priority matters. `ordinal()` changes if you reorder enum constants.

---

# 5 Class-Based Coding Questions

## Question 1 - Employee Management Using Enum (Basic)

**Concepts:** Enum declaration, constructors, `if`, `switch`, `values()`, `ordinal()`.

Create an employee management system.

### Requirements

1. Create an enum `Department`:
  - HR
  - IT
  - FINANCE
  - MARKETING
2. Create an `Employee` class:
  - `int id`
  - `String name`
  - `Department department`
  - Constructor and getter methods.
3. Create an `EmployeeService` class:
  - `displayEmployees()`
  - `displayByDepartment(Department department)`
  - `countEmployeesByDepartment()`
  - `displayDepartmentPositions()`
4. Use `if` to check whether an employee belongs to IT.
5. Use `switch` to display department-specific responsibilities.
6. Use `Department.values()` to display every available department.
7. Use `ordinal()` to display the index of each department.

### Sample input

```java
Employee e1 = new Employee(101, "Arun", Department.IT);
Employee e2 = new Employee(102, "Kumar", Department.HR);
Employee e3 = new Employee(103, "Ravi", Department.FINANCE);
Employee e4 = new Employee(104, "Priya", Department.IT);
```

### Expected output

```text
IT Employees:
101 Arun
104 Priya

Department Positions:
HR - 0
IT - 1
FINANCE - 2
MARKETING - 3

IT Department: Software Development
HR Department: Recruitment
```

---

## Question 2 - Product Inventory with Enum Values

(Beginner-Intermediate)

**Concepts:** Enum with custom integer variables, `if`, `switch`, loops.

Create a product inventory system.

### Requirements

1. Create enum `ProductCategory`:

```java
ELECTRONICS(1),
CLOTHING(2),
GROCERY(3),
FURNITURE(4);
```

1. Create a `Product` class:
  - Product ID
  - Product name
  - Price
  - ProductCategory category
2. Create an `Inventory` class with an `ArrayList<Product>`.
3. Implement:
  - `addProduct()`
  - `displayProducts()`
  - `displayByCategory()`
  - `displayCategoryValues()`
  - `displayCategoryOrdinal()`
4. Use `if` to check whether the product category is ELECTRONICS.
5. Use `switch` to calculate a discount:
  - ELECTRONICS: 10%
  - CLOTHING: 20%
  - GROCERY: 5%
  - FURNITURE: 15%
6. Use a for-each loop to iterate through all enum values.

### Sample data

```java
new Product(1, "Laptop", 50000, ProductCategory.ELECTRONICS);
new Product(2, "Shirt", 1500, ProductCategory.CLOTHING);
new Product(3, "Rice", 1000, ProductCategory.GROCERY);
new Product(4, "Chair", 5000, ProductCategory.FURNITURE);
```

### Expected output

```text
Laptop - ELECTRONICS - 50000
Shirt - CLOTHING - 1500
Rice - GROCERY - 1000
Chair - FURNITURE - 5000

Electronics Discount: 5000
Clothing Discount: 300
```

---

## Question 3 - Order Management System Using Enum

(Intermediate)

**Concepts:** Enum, custom values, switch, if-else, multiple classes.

Create an order management system.

### Requirements

1. Create enum `OrderStatus`:

```java
PLACED(1),
PROCESSING(2),
SHIPPED(3),
DELIVERED(4),
CANCELLED(5);
```

1. Create an `Order` class:
  - `int orderId`
  - `String customerName`
  - `double amount`
  - `OrderStatus status`
2. Create an `OrderService` class with an ArrayList.
3. Implement:
  - `addOrder()`
  - `displayOrders()`
  - `updateStatus()`
  - `filterByStatus()`
  - `displayStatusDetails()`
4. Use `switch` to display the appropriate message:

| Status | Message |
| --- | --- |
| PLACED | Order received |
| PROCESSING | Order being prepared |
| SHIPPED | Order dispatched |
| DELIVERED | Order completed |
| CANCELLED | Order cancelled |

1. Use `if-else` to check whether an order is completed or cancelled.
2. Display all enum constants using `values()`.
3. Display custom values and ordinal positions.

### Expected output

```text
Order ID: 101
Customer: Arun
Status: SHIPPED
Status Value: 3
Ordinal: 2
Message: Order dispatched
```

---

## Question 4 - Student Examination System with Enum-Based Sorting

(Intermediate-Advanced)

**Concepts:** Enum custom values, ArrayList, Comparator, sorting, multiple classes.

Create a student examination management system.

### Requirements

1. Create enum `Grade`:

```java
O(5),
A_PLUS(4),
A(3),
B(2),
C(1);
```

1. Create a `Student` class:
  - `int id`
  - `String name`
  - `double marks`
  - `Grade grade`
2. Create a `StudentService` class containing `ArrayList<Student>`.
3. Implement:
  - `addStudent()`
  - `displayStudents()`
  - `sortByGradeAscending()`
  - `sortByGradeDescending()`
  - `filterByGrade()`
  - `displayGradeDetails()`
4. Sort students using `Comparator` based on the custom enum value.
5. Sort students using `ordinal()` as a separate exercise.
6. Use `if` to identify students with grade A or O.
7. Use `switch` to display grade descriptions.

### Sample data

```java
new Student(1, "Arun", 95, Grade.O);
new Student(2, "Bala", 85, Grade.A_PLUS);
new Student(3, "Charan", 75, Grade.A);
new Student(4, "Deepak", 65, Grade.B);
new Student(5, "Ezhil", 55, Grade.C);
```

### Expected sorting

Ascending by custom value:

```text
Ezhil - C - 1
Deepak - B - 2
Charan - A - 3
Bala - A_PLUS - 4
Arun - O - 5
```

Descending by custom value:

```text
Arun - O - 5
Bala - A_PLUS - 4
Charan - A - 3
Deepak - B - 2
Ezhil - C - 1
```

### Important Comparator implementation to practise

```java
students.sort(
    Comparator.comparingInt(s -> s.grade.value)
);
```

Descending:

```java
students.sort(
    Comparator.comparingInt((Student s) -> s.grade.value)
              .reversed()
);
```

By ordinal:

```java
students.sort(
    Comparator.comparingInt(s -> s.grade.ordinal())
);
```

---

## Question 5 - Ticket Booking System with Priority-Based Enum Sorting

(Advanced)

**Concepts:** Enum with custom values, multiple classes, ArrayList, Comparator, switch, filtering and sorting.

Create a ticket booking system for a customer support company.

### Requirements

1. Create enum `Priority`:

```java
LOW(4),
MEDIUM(3),
HIGH(2),
CRITICAL(1);
```

Here, `1` represents the highest priority.

2. Create enum `TicketStatus`:

```java
OPEN,
IN_PROGRESS,
RESOLVED,
CLOSED;
```

1. Create a `Ticket` class:
  - `int ticketId`
  - `String customerName`
  - `String issue`
  - `Priority priority`
  - `TicketStatus status`
2. Create a `TicketManagement` class containing an ArrayList.
3. Implement these methods:

| Method | Functionality |
| --- | --- |
| `addTicket()` | Add new ticket |
| `displayTickets()` | Display all tickets |
| `filterByPriority()` | Filter by priority |
| `filterByStatus()` | Filter by status |
| `sortByPriority()` | Sort based on priority |
| `sortByPriorityDescending()` | Reverse sorting |
| `updateStatus()` | Update ticket status |
| `displayPriorityDetails()` | Display enum values and ordinal |

1. Use `if-else`:
  - If priority is CRITICAL, display "Immediate Attention Required".
  - If priority is HIGH, display "Handle Soon".
  - Otherwise display "Normal Queue".
2. Use `switch` on `TicketStatus` to display status messages.
3. Use `Priority.values()` to display all priorities.
4. Use `ordinal()` to display the declaration position.
5. Sort tickets using `Comparator` based on the custom integer value.

### Sample data

```java
new Ticket(101, "Arun", "Server Down",
           Priority.CRITICAL, TicketStatus.OPEN);

new Ticket(102, "Bala", "Login Issue",
           Priority.MEDIUM, TicketStatus.OPEN);

new Ticket(103, "Charan", "Payment Failure",
           Priority.HIGH, TicketStatus.IN_PROGRESS);

new Ticket(104, "Deepak", "UI Bug",
           Priority.LOW, TicketStatus.RESOLVED);
```

### Expected output - Priority ascending

```text
101 Arun CRITICAL 1
103 Charan HIGH 2
102 Bala MEDIUM 3
104 Deepak LOW 4
```

### Comparator implementation

```java
tickets.sort(
    Comparator.comparingInt(t -> t.priority.value)
);
```

For multiple sorting conditions:

```java
tickets.sort(
    Comparator.comparingInt((Ticket t) -> t.priority.value)
        .thenComparingInt(t -> t.ticketId)
);
```

This sorts by priority first and ticket ID second.

---

# Quick revision: Enum + Comparator

These are the most important patterns to practise.

| Requirement | Java syntax |
| --- | --- |
| Enum declaration | `enum Size { SMALL, LARGE }` |
| Enum variable | `Size s = Size.SMALL;` |
| Iterate enum | `Size.values()` |
| Get ordinal | `s.ordinal()` |
| Compare enum | `s == Size.SMALL` |
| Switch | `switch(s)` |
| Custom value | `SMALL(1)` |
| Constructor | `Size(int value)` |
| Access custom value | `s.value` |
| Sort ascending | `Comparator.comparingInt(x -> x.size.value)` |
| Sort descending | `Comparator.comparingInt((Product x) -> x.size.value).reversed()` |

**One important exam point:** Enum constants can be compared using `==`. They are singleton constants, so this is the preferred comparison.

## Recommended practice order

1. Question 1 - Understand enum declaration and usage.
2. Question 2 - Understand custom enum variables.
3. Question 3 - Practise enum state management.
4. Question 4 - Master enum-based ArrayList sorting.
5. Question 5 - Combine multiple enums and advanced Comparator sorting.

Try implementing each question using separate `Main`, model and service classes, without putting all logic inside `main()`.

### User

give 5 more advanced all single class example each question only 1 class dont complicate give proper class atrributes

### ChatGPT

# Java Enum - 5 Advanced Class-Based Coding Problems

These problems are slightly more advanced but use **only ONE class per question**. No service classes, no separate model classes, and no unnecessary architecture.

Each question includes:

- Proper class attributes
- Enum declaration (including custom integer values)
- Constructor
- ArrayList
- Methods
- `if-else`, `switch`, loops
- `values()`, `ordinal()`
- Comparator-based sorting wherever relevant

---

## 1. Hospital Patient Management System

**Class:** `Patient`

**Enum:** `Severity`

```java
enum Severity {
    LOW(4),
    MODERATE(3),
    HIGH(2),
    CRITICAL(1);

    int priority;

    Severity(int priority) {
        this.priority = priority;
    }
}
```

**Class attributes:**

```java
int patientId;
String patientName;
int age;
String disease;
Severity severity;
double treatmentCost;
```

**Requirements:**

1. Create an ArrayList of Patient objects.
2. Create a parameterized constructor.
3. Add at least 5 patients.
4. Display all patient details.
5. Display patients whose severity is CRITICAL.
6. Use switch to display treatment recommendations:
  - LOW → General consultation
  - MODERATE → Medical observation
  - HIGH → Immediate treatment
  - CRITICAL → Emergency treatment
7. Display all severity values using `values()`.
8. Display severity ordinal and priority.
9. Sort patients by severity priority (ascending).
10. Sort patients by treatment cost (descending).
11. Count the number of patients in each severity category.

**Expected sorting:**

```text
CRITICAL - 1
HIGH - 2
MODERATE - 3
LOW - 4
```

---

## 2. Online Shopping Delivery Management

**Class:** `Delivery`

**Enum:** `DeliveryType`

```java
enum DeliveryType {
    EXPRESS(1),
    PRIORITY(2),
    STANDARD(3),
    ECONOMY(4);

    int deliveryRank;

    DeliveryType(int deliveryRank) {
        this.deliveryRank = deliveryRank;
    }
}
```

**Class attributes:**

```java
int deliveryId;
String customerName;
String address;
String productName;
double deliveryCharge;
DeliveryType deliveryType;
int deliveryDays;
```

**Requirements:**

1. Create an ArrayList of Delivery objects.
2. Add at least 5 delivery records.
3. Display all deliveries.
4. Display only EXPRESS deliveries.
5. Use switch to calculate delivery charges:
  - EXPRESS → ₹150
  - PRIORITY → ₹100
  - STANDARD → ₹50
  - ECONOMY → ₹20
6. Use if-else to identify deliveries taking more than 3 days.
7. Display all enum values using `values()`.
8. Display ordinal and custom delivery rank.
9. Sort deliveries by delivery rank ascending.
10. Sort deliveries by delivery days ascending.
11. Find the delivery with the highest delivery charge.

**Expected sorting:**

```text
EXPRESS
PRIORITY
STANDARD
ECONOMY
```

---

## 3. Banking Transaction Management

**Class:** `Transaction`

**Enum:** `TransactionType`

```java
enum TransactionType {
    DEPOSIT(1),
    WITHDRAWAL(2),
    TRANSFER(3),
    PAYMENT(4);

    int transactionCode;

    TransactionType(int transactionCode) {
        this.transactionCode = transactionCode;
    }
}
```

**Class attributes:**

```java
int transactionId;
String accountHolder;
double amount;
TransactionType transactionType;
String transactionDate;
boolean successful;
```

**Requirements:**

1. Create an ArrayList of Transaction objects.
2. Add at least 5 transactions.
3. Display all transactions.
4. Display only successful transactions.
5. Use switch to display transaction descriptions.
6. Use if-else to identify transactions greater than ₹50,000.
7. Display all transaction types using `values()`.
8. Display ordinal and transaction code.
9. Sort transactions by transaction code ascending.
10. Sort transactions by amount descending.
11. Calculate total deposit amount.
12. Calculate total withdrawal amount.
13. Count failed transactions.

**Expected output:**

```text
Total Deposit: 75000
Total Withdrawal: 25000
Failed Transactions: 2

Sorted by Transaction Code:
DEPOSIT
WITHDRAWAL
TRANSFER
PAYMENT
```

---

## 4. Library Book Management System

**Class:** `Book`

**Enum:** `BookCategory`

```java
enum BookCategory {
    FICTION(4),
    SCIENCE(1),
    HISTORY(3),
    TECHNOLOGY(2),
    COMEDY(5);

    int categoryRank;

    BookCategory(int categoryRank) {
        this.categoryRank = categoryRank;
    }
}
```

**Class attributes:**

```java
int bookId;
String title;
String author;
double price;
int publicationYear;
BookCategory category;
boolean available;
```

**Requirements:**

1. Create an ArrayList of Book objects.
2. Add at least 6 books.
3. Display all books.
4. Display books belonging to SCIENCE category.
5. Use switch to display category descriptions.
6. Use if-else to identify books published before 2010.
7. Display all enum values using `values()`.
8. Display ordinal and category rank.
9. Sort books by category rank ascending.
10. Sort books by price descending.
11. Display only available books.
12. Find the most expensive book.
13. Count books belonging to each category.

**Expected sorting:**

```text
SCIENCE - 1
TECHNOLOGY - 2
HISTORY - 3
FICTION - 4
COMEDY - 5
```

---

## 5. Flight Booking and Fare Management

**Class:** `Flight`

**Enum:** `TravelClass`

```java
enum TravelClass {
    FIRST_CLASS(1),
    BUSINESS(2),
    PREMIUM_ECONOMY(3),
    ECONOMY(4);

    int classRank;

    TravelClass(int classRank) {
        this.classRank = classRank;
    }
}
```

**Class attributes:**

```java
int flightId;
String passengerName;
String source;
String destination;
double ticketPrice;
TravelClass travelClass;
int seatNumber;
boolean checkedIn;
```

**Requirements:**

1. Create an ArrayList of Flight objects.
2. Add at least 6 passenger booking records.
3. Display all flight bookings.
4. Display passengers travelling in BUSINESS class.
5. Use switch to apply discounts:
  - FIRST_CLASS → 5%
  - BUSINESS → 10%
  - PREMIUM_ECONOMY → 15%
  - ECONOMY → 20%
6. Use if-else to identify bookings above ₹30,000.
7. Display all travel classes using `values()`.
8. Display ordinal and custom class rank.
9. Sort bookings by class rank ascending.
10. Sort bookings by ticket price descending.
11. Display passengers who have checked in.
12. Calculate total revenue.
13. Find the passenger with the highest ticket price.
14. Count passengers in each travel class.

**Expected sorting:**

```text
FIRST_CLASS - 1
BUSINESS - 2
PREMIUM_ECONOMY - 3
ECONOMY - 4
```

---

## Important Comparator patterns for all 5 questions

These are the patterns you should be able to write independently.

**1. Sort by enum custom integer value**

```java
list.sort(Comparator.comparingInt(
    obj -> obj.severity.priority
));
```

**2. Sort by enum ordinal**

```java
list.sort(Comparator.comparingInt(
    obj -> obj.severity.ordinal()
));
```

**3. Sort descending by enum custom value**

```java
list.sort(
    Comparator.comparingInt((Patient p) -> p.severity.priority)
              .reversed()
);
```

**4. Sort by enum and then another attribute**

```java
list.sort(
    Comparator.comparingInt((Patient p) -> p.severity.priority)
        .thenComparingDouble(p -> p.treatmentCost)
);
```

**5. Sort by normal numeric attribute**

```java
list.sort(Comparator.comparingDouble(p -> p.treatmentCost));
```

**6. Filter using enum**

```java
for (Patient p : list) {
    if (p.severity == Severity.CRITICAL) {
        System.out.println(p.patientName);
    }
}
```

**Practice recommendation:** Implement all five with a single class containing `main()`, attributes, constructor and instance methods. Pay particular attention to Questions 1, 3 and 5 because they combine enum sorting, filtering, aggregation and conditional logic.

### User

class + collection combination give list map set storing and sorting all mixed give unique employees and all 5 question implementation based

### ChatGPT

# Java Class + Collections Framework - 5 Advanced Coding Problems

These are designed for Java hands-on examinations where you need to implement a problem using **one main class, multiple objects, and Java Collections**.

The five questions combine:

- `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`
- `HashMap`, `LinkedHashMap`, `TreeMap`
- `Comparator`, `Comparable`
- `Collections.sort()`
- `removeIf()`, `contains()`, `putIfAbsent()`
- Duplicate handling and unique employee records
- Sorting by multiple attributes
- Searching, filtering, grouping and aggregation
- Class attributes, constructors and methods

Each question has one main class. You can declare the collection directly inside that class and use multiple methods.

---

# Question 1: Employee Management - Unique Employees and Sorting

(Intermediate)

**Class name: `Employee`**

Create an employee management system that stores employee records and performs different collection operations.

### Class attributes

```java
int empId;
String empName;
String department;
double salary;
int experience;
```

### Collection requirements

```java
ArrayList<Employee> employees = new ArrayList<>();

HashSet<Integer> employeeIds = new HashSet<>();

HashMap<Integer, Employee> employeeMap = new HashMap<>();

TreeMap<Integer, Employee> sortedEmployeeMap = new TreeMap<>();
```

### Problem requirements

1. Create a parameterized constructor.
2. Add at least 8 employee objects.
3. Prevent duplicate employee IDs using `HashSet`.
4. Store employee records in `ArrayList`.
5. Store employee ID and employee object in `HashMap`.
6. Store employee records in `TreeMap` based on employee ID.
7. Display all employees.
8. Search an employee using employee ID.
9. Display employees belonging to the IT department.
10. Find employees earning more than ₹50,000.
11. Sort employees by salary ascending.
12. Sort employees by salary descending.
13. Sort employees by department and then salary.
14. Find the employee with the highest salary.
15. Calculate average salary department-wise.
16. Remove employees with less than one year of experience.
17. Display unique departments using `HashSet`.

### Sample data

```java
Employee(101, "Arun", "IT", 60000, 3);
Employee(102, "Bala", "HR", 40000, 2);
Employee(103, "Charan", "IT", 75000, 5);
Employee(104, "Deepak", "Finance", 50000, 4);
Employee(105, "Ezhil", "IT", 45000, 1);
Employee(106, "Hari", "HR", 55000, 3);
Employee(107, "Kiran", "Finance", 80000, 6);
Employee(101, "Arun", "IT", 60000, 3);
```

### Expected output

```text
Duplicate Employee ID: 101

IT Employees:
Arun 60000
Charan 75000
Ezhil 45000

Salary Descending:
Kiran 80000
Charan 75000
Arun 60000
Hari 55000
Deepak 50000
Ezhil 45000
Bala 40000

Highest Salary:
Kiran - 80000
```

**Important:** Use employee ID for uniqueness. `HashSet<Employee>` will not automatically identify employees with duplicate IDs unless you override `equals()` and `hashCode()`.

---

# Question 2: Student Management - List, Set and Map Combination

(Intermediate)

**Class name: `Student`**

Create a student management application that handles student registration, marks, duplicate records and ranking.

### Class attributes

```java
int studentId;
String studentName;
String course;
double marks;
int age;
```

### Collection requirements

```java
ArrayList<Student> students = new ArrayList<>();

HashSet<Integer> studentIds = new HashSet<>();

HashMap<Integer, Student> studentMap = new HashMap<>();

TreeMap<Double, ArrayList<Student>> rankingMap = new TreeMap<>();
```

### Problem requirements

1. Create a parameterized constructor.
2. Add at least 8 students.
3. Prevent duplicate student IDs using HashSet.
4. Store student objects in ArrayList.
5. Store student ID and student object in HashMap.
6. Search students using student ID.
7. Display students scoring above 80.
8. Display students belonging to a particular course.
9. Sort students by marks ascending.
10. Sort students by marks descending.
11. Sort students by name alphabetically.
12. Sort students by course and then marks descending.
13. Find the highest and lowest marks.
14. Calculate average marks.
15. Group students according to marks using TreeMap.
16. Remove students scoring below 35.
17. Display unique course names using HashSet.
18. Display all students scoring the same marks.

### Sample data

```java
Student(101, "Arun", "CSE", 95, 21);
Student(102, "Bala", "ECE", 85, 20);
Student(103, "Charan", "CSE", 75, 21);
Student(104, "Deepak", "IT", 95, 22);
Student(105, "Ezhil", "ECE", 65, 20);
Student(106, "Hari", "IT", 88, 21);
Student(107, "Kiran", "CSE", 35, 22);
Student(101, "Arun", "CSE", 95, 21);
```

### Expected output

```text
Unique Students: 7

Marks Descending:
Arun 95
Deepak 95
Hari 88
Bala 85
Charan 75
Ezhil 65
Kiran 35

Highest Marks: 95

Students scoring 95:
Arun
Deepak

Unique Courses:
CSE
ECE
IT
```

---

# Question 3: Product Inventory - List, Map and Set Sorting

(Intermediate-Advanced)

**Class name: `Product`**

Create a product inventory system that manages product details, stock quantities, prices and categories.

### Class attributes

```java
int productId;
String productName;
String category;
double price;
int quantity;
```

### Collection requirements

```java
ArrayList<Product> products = new ArrayList<>();

HashSet<Integer> productIds = new HashSet<>();

HashSet<String> categories = new HashSet<>();

HashMap<Integer, Product> productMap = new HashMap<>();

TreeMap<Double, ArrayList<Product>> priceMap = new TreeMap<>();
```

### Problem requirements

1. Add at least 8 products.
2. Prevent duplicate product IDs.
3. Store products in ArrayList.
4. Store product ID and product object in HashMap.
5. Store unique categories in HashSet.
6. Display products belonging to ELECTRONICS.
7. Search product using product ID.
8. Update product quantity using product ID.
9. Sort products by price ascending.
10. Sort products by price descending.
11. Sort products by quantity ascending.
12. Sort products by category and then price.
13. Find the most expensive product.
14. Find products with zero stock.
15. Display products with price greater than ₹10,000.
16. Group products by price using TreeMap.
17. Calculate total inventory value (`price * quantity`).
18. Remove products whose quantity is zero.
19. Display unique categories alphabetically using TreeSet.

### Sample data

```java
Product(101, "Laptop", "Electronics", 60000, 5);
Product(102, "Mouse", "Electronics", 500, 20);
Product(103, "Keyboard", "Electronics", 1500, 10);
Product(104, "Chair", "Furniture", 5000, 8);
Product(105, "Table", "Furniture", 8000, 4);
Product(106, "Shirt", "Clothing", 1200, 15);
Product(107, "Mobile", "Electronics", 25000, 0);
Product(101, "Laptop", "Electronics", 60000, 5);
```

### Expected output

```text
Duplicate Product ID: 101

Products Sorted by Price:
Mouse 500
Shirt 1200
Keyboard 1500
Chair 5000
Table 8000
Mobile 25000
Laptop 60000

Out of Stock:
Mobile

Total Inventory Value:
...
```

---

# Question 4: Bank Account Management - Map and Set Operations

(Advanced)

**Class name: `BankAccount`**

Create a banking application that maintains customer accounts, balances and transaction records.

### Class attributes

```java
int accountNumber;
String customerName;
String accountType;
double balance;
int age;
```

### Collection requirements

```java
ArrayList<BankAccount> accounts = new ArrayList<>();

HashSet<Integer> accountNumbers = new HashSet<>();

HashMap<Integer, BankAccount> accountMap = new HashMap<>();

TreeMap<Double, ArrayList<BankAccount>> balanceMap = new TreeMap<>();

TreeSet<String> accountTypes = new TreeSet<>();
```

### Problem requirements

1. Add at least 8 bank accounts.
2. Prevent duplicate account numbers.
3. Store account objects in ArrayList.
4. Store account number and account object in HashMap.
5. Store unique account types in TreeSet.
6. Search account using account number.
7. Deposit money into an account.
8. Withdraw money from an account.
9. Prevent withdrawal if the balance is insufficient.
10. Display accounts with balance greater than ₹1,00,000.
11. Sort accounts by balance ascending.
12. Sort accounts by balance descending.
13. Sort accounts by customer name.
14. Sort accounts by account type and then balance.
15. Find the account with the highest balance.
16. Calculate total bank balance.
17. Calculate average account balance.
18. Group accounts according to account balance using TreeMap.
19. Display accounts belonging to SAVINGS.
20. Remove accounts whose balance is zero.

### Sample data

```java
BankAccount(1001, "Arun", "SAVINGS", 50000, 25);
BankAccount(1002, "Bala", "CURRENT", 150000, 35);
BankAccount(1003, "Charan", "SAVINGS", 80000, 28);
BankAccount(1004, "Deepak", "SALARY", 200000, 30);
BankAccount(1005, "Ezhil", "CURRENT", 25000, 40);
BankAccount(1006, "Hari", "SAVINGS", 100000, 26);
BankAccount(1007, "Kiran", "SALARY", 75000, 29);
BankAccount(1001, "Arun", "SAVINGS", 50000, 25);
```

### Expected output

```text
Duplicate Account: 1001

Highest Balance:
Deepak - 200000

Accounts Sorted by Balance:
Ezhil - 25000
Arun - 50000
Kiran - 75000
Charan - 80000
Hari - 100000
Bala - 150000
Deepak - 200000

Unique Account Types:
CURRENT
SALARY
SAVINGS
```

---

# Question 5: E-Commerce Order Management - All Collections Combined

(Advanced)

**Class name: `Order`**

Create an e-commerce order management system that tracks customers, orders, payment status, order amounts and delivery status.

### Class attributes

```java
int orderId;
String customerName;
String productName;
String paymentStatus;
String deliveryStatus;
double orderAmount;
int quantity;
```

### Collection requirements

```java
ArrayList<Order> orders = new ArrayList<>();

LinkedList<Order> pendingOrders = new LinkedList<>();

HashSet<Integer> orderIds = new HashSet<>();

HashSet<String> customers = new HashSet<>();

HashMap<Integer, Order> orderMap = new HashMap<>();

TreeMap<Double, ArrayList<Order>> amountMap = new TreeMap<>();

LinkedHashMap<String, Integer> customerOrderCount = new LinkedHashMap<>();
```

### Problem requirements

1. Add at least 10 orders.
2. Prevent duplicate order IDs using HashSet.
3. Store all orders in ArrayList.
4. Store pending orders in LinkedList.
5. Store order ID and order object in HashMap.
6. Store unique customer names using HashSet.
7. Store orders grouped by amount using TreeMap.
8. Maintain customer-wise order count using LinkedHashMap.
9. Search an order using order ID.
10. Display all orders belonging to a particular customer.
11. Display orders whose payment status is SUCCESS.
12. Display orders whose delivery status is PENDING.
13. Sort orders by amount ascending.
14. Sort orders by amount descending.
15. Sort orders by customer name and then amount descending.
16. Find the highest-value order.
17. Calculate total revenue from successful payments only.
18. Calculate total quantity of products ordered.
19. Display the customer with the highest number of orders.
20. Remove delivered orders from pending orders.
21. Display unique customers alphabetically using TreeSet.
22. Update payment and delivery status using order ID.

### Sample data

```java
Order(101, "Arun", "Laptop", "SUCCESS", "DELIVERED", 60000, 1);

Order(102, "Bala", "Mouse", "SUCCESS", "PENDING", 500, 2);

Order(103, "Arun", "Keyboard", "SUCCESS", "PENDING", 1500, 1);

Order(104, "Charan", "Mobile", "FAILED", "PENDING", 25000, 1);

Order(105, "Deepak", "Monitor", "SUCCESS", "DELIVERED", 15000, 1);

Order(106, "Bala", "Laptop", "SUCCESS", "PENDING", 60000, 1);

Order(107, "Ezhil", "Headphones", "SUCCESS", "DELIVERED", 3000, 2);

Order(108, "Hari", "Tablet", "FAILED", "PENDING", 20000, 1);

Order(109, "Arun", "Mobile", "SUCCESS", "PENDING", 25000, 1);

Order(101, "Arun", "Laptop", "SUCCESS", "DELIVERED", 60000, 1);
```

### Expected output

```text
Unique Orders: 9

Unique Customers:
Arun
Bala
Charan
Deepak
Ezhil
Hari

Customer Order Count:
Arun - 3
Bala - 2
Charan - 1
Deepak - 1
Ezhil - 1
Hari - 1

Highest Value Order:
Laptop - 60000

Total Successful Revenue:
...

Pending Orders:
102
103
104
106
108
109
```

---

---

# Important Java Coding Patterns to Use in All 5 Questions

These are the implementation patterns you should practise independently.

### 1. Prevent duplicate objects using HashSet

```java
if (employeeIds.add(empId)) {
    employees.add(this);
    employeeMap.put(empId, this);
} else {
    System.out.println("Duplicate Employee");
}
```

`HashSet.add()` returns `false` when the element already exists.

### 2. Sort ArrayList using Comparator

**Salary ascending:**

```java
employees.sort(
    Comparator.comparingDouble(e -> e.salary)
);
```

**Salary descending:**

```java
employees.sort(
    Comparator.comparingDouble((Employee e) -> e.salary)
              .reversed()
);
```

**Department ascending, salary descending:**

```java
employees.sort(
    Comparator.comparing((Employee e) -> e.department)
        .thenComparing(
            Comparator.comparingDouble((Employee e) -> e.salary).reversed()
        )
);
```

### 3. Sort using Comparable

Implement inside the class:

```java
public int compareTo(Employee e) {
    return Double.compare(this.salary, e.salary);
}
```

Then:

```java
Collections.sort(employees);
```

### 4. Store and retrieve objects using HashMap

```java
employeeMap.put(empId, this);

Employee e = employeeMap.get(101);

if (e != null) {
    System.out.println(e.empName);
}
```

### 5. Store unique values using TreeSet

```java
TreeSet<String> departments = new TreeSet<>();

departments.add("IT");
departments.add("HR");
departments.add("IT");

System.out.println(departments);
```

Output:

```text
[HR, IT]
```

### 6. Group objects using TreeMap

```java
TreeMap<Double, ArrayList<Employee>> map = new TreeMap<>();

for (Employee e : employees) {
    map.computeIfAbsent(e.salary, k -> new ArrayList<>()).add(e);
}
```

This groups employees with the same salary. TreeMap automatically sorts salary keys in ascending order.

### 7. Count occurrences using HashMap

```java
HashMap<String, Integer> count = new HashMap<>();

for (Employee e : employees) {
    count.put(
        e.department,
        count.getOrDefault(e.department, 0) + 1
    );
}
```

### 8. Remove elements using removeIf

```java
employees.removeIf(e -> e.salary < 30000);
```

---

## Collection selection - Quick revision

| Collection | Stores | Duplicates | Ordering |
| --- | --- | --- | --- |
| ArrayList | Objects | Allowed | Insertion order |
| LinkedList | Objects | Allowed | Insertion order |
| HashSet | Unique elements | Not allowed | No guaranteed order |
| LinkedHashSet | Unique elements | Not allowed | Insertion order |
| TreeSet | Unique elements | Not allowed | Sorted |
| HashMap | Key-value pairs | Unique keys | No guaranteed order |
| LinkedHashMap | Key-value pairs | Unique keys | Insertion order |
| TreeMap | Key-value pairs | Unique keys | Sorted keys |

**Important exam trap:** A `HashSet<Integer>` prevents duplicate IDs, but it does not automatically prevent duplicate objects from being added to an `ArrayList`. Always check `set.add(id)` before adding the object to your list and map.

**My recommended practice order:** Q1 Employee → Q2 Student → Q3 Product → Q4 BankAccount → Q5 Order.

These five exercises cover most of the important combinations of Java classes and collections used in intermediate-to-advanced hands-on coding exams.

### User

give 5 more

### ChatGPT

# Java Class + Collections - 5 More Advanced Coding Problems

These five problems introduce different real-world scenarios and additional combinations of `List`, `Set`, `Map`, sorting, searching, filtering, grouping and aggregation.

**Rules for all questions:**

- Only ONE class per problem.
- Use class attributes and parameterized constructors.
- Use `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, `LinkedHashMap` and `TreeMap` wherever specified.
- Add at least 8-10 objects.
- Implement all operations using methods inside the same class.
- Use `Comparator` and `Comparable` wherever required.

---

## 1. University Course Registration System

(Intermediate-Advanced)

**Class name: `Course`**

Create a university course registration system to manage students enrolling in different courses.

### Class attributes

```java
int courseId;
String courseName;
String instructor;
String department;
int capacity;
int enrolledStudents;
double courseFee;
```

### Collection declarations

```java
ArrayList<Course> courses = new ArrayList<>();

HashSet<Integer> courseIds = new HashSet<>();

HashSet<String> departments = new HashSet<>();

HashMap<Integer, Course> courseMap = new HashMap<>();

TreeMap<Double, ArrayList<Course>> feeMap = new TreeMap<>();

LinkedHashMap<String, Integer> departmentCount = new LinkedHashMap<>();
```

### Requirements

1. Add 10 course objects.
2. Prevent duplicate course IDs.
3. Store courses in ArrayList.
4. Store course ID and course object in HashMap.
5. Display all unique departments.
6. Search a course using course ID.
7. Display courses belonging to CSE.
8. Display courses with available seats.
9. Register a student by increasing enrolled student count.
10. Prevent registration when course capacity is reached.
11. Sort courses by fee ascending.
12. Sort courses by fee descending.
13. Sort courses by department and then course fee.
14. Find the most expensive course.
15. Find the course with maximum available seats.
16. Group courses based on course fee using TreeMap.
17. Count courses department-wise.
18. Remove courses whose capacity is completely filled.
19. Calculate total expected revenue from enrolled students.
20. Display the top three expensive courses.

### Sample data

```java
Course(101, "Java", "Ravi", "CSE", 60, 45, 5000);
Course(102, "Python", "Arun", "CSE", 50, 50, 4500);
Course(103, "DBMS", "Kumar", "IT", 40, 25, 3500);
Course(104, "Networking", "Priya", "ECE", 45, 20, 4000);
Course(105, "AI", "Hari", "CSE", 30, 15, 8000);
Course(106, "Cloud", "Bala", "IT", 60, 40, 7000);
```

---

## 2. Hospital Appointment Management System

(Advanced)

**Class name: `Appointment`**

Create an appointment management system that handles doctor appointments, patient records and appointment priorities.

### Class attributes

```java
int appointmentId;
String patientName;
String doctorName;
String specialization;
String appointmentDate;
String appointmentTime;
double consultationFee;
boolean completed;
```

### Collection declarations

```java
ArrayList<Appointment> appointments = new ArrayList<>();

LinkedList<Appointment> waitingList = new LinkedList<>();

HashSet<Integer> appointmentIds = new HashSet<>();

HashSet<String> doctors = new HashSet<>();

HashMap<Integer, Appointment> appointmentMap = new HashMap<>();

TreeMap<String, ArrayList<Appointment>> dateMap = new TreeMap<>();

LinkedHashMap<String, Integer> doctorCount = new LinkedHashMap<>();
```

### Requirements

1. Add 10 appointments.
2. Prevent duplicate appointment IDs.
3. Store appointments in ArrayList.
4. Add incomplete appointments to LinkedList waiting list.
5. Store appointment ID and object in HashMap.
6. Display all unique doctors.
7. Search appointments using appointment ID.
8. Display appointments for a particular doctor.
9. Display appointments for a particular date.
10. Sort appointments by consultation fee ascending.
11. Sort appointments by consultation fee descending.
12. Sort appointments by date and then time.
13. Group appointments date-wise using TreeMap.
14. Count appointments doctor-wise.
15. Find the doctor having maximum appointments.
16. Find the highest consultation fee.
17. Calculate total consultation revenue from completed appointments.
18. Mark an appointment as completed.
19. Remove completed appointments from the waiting list.
20. Display appointments whose consultation fee exceeds ₹1,000.

---

## 3. Vehicle Rental Management System

(Advanced)

**Class name: `Vehicle`**

Create a vehicle rental application to manage vehicles, rental prices and availability.

### Class attributes

```java
int vehicleId;
String vehicleName;
String vehicleType;
String fuelType;
double rentPerDay;
int availableDays;
boolean available;
```

### Collection declarations

```java
ArrayList<Vehicle> vehicles = new ArrayList<>();

HashSet<Integer> vehicleIds = new HashSet<>();

TreeSet<String> vehicleTypes = new TreeSet<>();

HashMap<Integer, Vehicle> vehicleMap = new HashMap<>();

TreeMap<Double, ArrayList<Vehicle>> rentMap = new TreeMap<>();

LinkedHashMap<String, Integer> typeCount = new LinkedHashMap<>();
```

### Requirements

1. Add 10 vehicles.
2. Prevent duplicate vehicle IDs.
3. Store vehicle objects in ArrayList.
4. Store vehicle ID and object in HashMap.
5. Store unique vehicle types in TreeSet.
6. Display available vehicles.
7. Search vehicle by ID.
8. Display vehicles belonging to SUV category.
9. Filter vehicles with rent below ₹2,000.
10. Sort vehicles by rent ascending.
11. Sort vehicles by rent descending.
12. Sort vehicles by fuel type and then rent.
13. Find the most expensive rental vehicle.
14. Find the cheapest available vehicle.
15. Group vehicles based on rental price using TreeMap.
16. Count vehicles by type.
17. Count available and unavailable vehicles.
18. Rent a vehicle by changing availability to false.
19. Return a vehicle by changing availability to true.
20. Calculate rental amount for a given number of days.
21. Remove unavailable vehicles from a temporary availability list.

---

## 4. Online Food Ordering and Restaurant Management

(Advanced)

**Class name: `FoodOrder`**

Create an online food ordering application that manages restaurant orders, food categories, customers and payments.

### Class attributes

```java
int orderId;
String customerName;
String restaurantName;
String foodName;
String foodCategory;
double price;
int quantity;
String paymentStatus;
```

### Collection declarations

```java
ArrayList<FoodOrder> orders = new ArrayList<>();

LinkedList<FoodOrder> pendingOrders = new LinkedList<>();

HashSet<Integer> orderIds = new HashSet<>();

HashSet<String> customers = new HashSet<>();

TreeSet<String> restaurants = new TreeSet<>();

HashMap<Integer, FoodOrder> orderMap = new HashMap<>();

LinkedHashMap<String, Integer> customerOrders = new LinkedHashMap<>();

TreeMap<Double, ArrayList<FoodOrder>> priceMap = new TreeMap<>();
```

### Requirements

1. Add 10 food orders.
2. Prevent duplicate order IDs.
3. Store all orders in ArrayList.
4. Store pending orders in LinkedList.
5. Store unique customers in HashSet.
6. Store unique restaurants in TreeSet.
7. Store order ID and order object in HashMap.
8. Maintain customer-wise order count in LinkedHashMap.
9. Search order using order ID.
10. Display orders belonging to a particular restaurant.
11. Display orders belonging to VEG and NON-VEG categories.
12. Sort orders by total price (`price * quantity`) ascending.
13. Sort orders by total price descending.
14. Sort orders by restaurant name and then food price.
15. Find the highest-value order.
16. Find the restaurant with the maximum number of orders.
17. Calculate total revenue from successful payments.
18. Calculate total quantity of food items ordered.
19. Group orders based on price using TreeMap.
20. Display the top three customers based on order count.
21. Remove completed orders from pending orders.
22. Display all unique restaurants alphabetically.

---

## 5. Project Task and Employee Assignment Management

(Advanced)

**Class name: `Task`**

Create a project management system to track employee task assignments, deadlines, task priorities and completion status.

### Class attributes

```java
int taskId;
String taskName;
String employeeName;
String projectName;
String priority;
String status;
int estimatedHours;
int actualHours;
```

### Collection declarations

```java
ArrayList<Task> tasks = new ArrayList<>();

LinkedList<Task> pendingTasks = new LinkedList<>();

HashSet<Integer> taskIds = new HashSet<>();

HashSet<String> employees = new HashSet<>();

HashMap<Integer, Task> taskMap = new HashMap<>();

TreeMap<Integer, ArrayList<Task>> priorityMap = new TreeMap<>();

LinkedHashMap<String, Integer> employeeTaskCount = new LinkedHashMap<>();
```

### Requirements

1. Add at least 10 task records.
2. Prevent duplicate task IDs.
3. Store tasks in ArrayList.
4. Store pending tasks in LinkedList.
5. Store unique employee names using HashSet.
6. Store task ID and task object using HashMap.
7. Use priority values:
  - CRITICAL = 1
  - HIGH = 2
  - MEDIUM = 3
  - LOW = 4
8. Group tasks by priority using TreeMap.
9. Maintain employee-wise task counts using LinkedHashMap.
10. Search task using task ID.
11. Display tasks assigned to a particular employee.
12. Display all tasks belonging to a project.
13. Display only pending tasks.
14. Sort tasks by priority ascending.
15. Sort tasks by estimated hours descending.
16. Sort tasks by employee name and then priority.
17. Find the employee with the maximum number of tasks.
18. Find tasks where actual hours exceed estimated hours.
19. Calculate total estimated hours.
20. Calculate total actual hours.
21. Find the task requiring the maximum actual hours.
22. Mark a task as completed.
23. Remove completed tasks from pending tasks.
24. Display employees who have more than two tasks.

---

# Important additional coding patterns

Practise these patterns along with the five problems.

### 1. Find maximum occurrence using Map

```java
String maxEmployee = "";
int maxCount = 0;

for (Map.Entry<String, Integer> e : employeeTaskCount.entrySet()) {
    if (e.getValue() > maxCount) {
        maxCount = e.getValue();
        maxEmployee = e.getKey();
    }
}
```

### 2. Top 3 records using sorting

```java
employees.sort(
    Comparator.comparingDouble((Employee e) -> e.salary)
              .reversed()
);

for (int i = 0; i < Math.min(3, employees.size()); i++) {
    System.out.println(employees.get(i).empName);
}
```

### 3. Sort by multiple conditions

```java
employees.sort(
    Comparator.comparing((Employee e) -> e.department)
        .thenComparingDouble(e -> e.salary)
);
```

### 4. Group objects using Map

```java
HashMap<String, ArrayList<Employee>> grouped = new HashMap<>();

for (Employee e : employees) {
    grouped.computeIfAbsent(
        e.department, k -> new ArrayList<>()
    ).add(e);
}
```

### 5. Remove duplicates based on ID

```java
HashSet<Integer> ids = new HashSet<>();
ArrayList<Employee> unique = new ArrayList<>();

for (Employee e : employees) {
    if (ids.add(e.empId)) {
        unique.add(e);
    }
}
```

### 6. Filter and collect using Streams

```java
List<Employee> result = employees.stream()
    .filter(e -> e.salary > 50000)
    .sorted(Comparator.comparingDouble(e -> e.salary))
    .toList();
```

---

## Your collection practice coverage

| Topic | Questions |
| --- | --- |
| ArrayList + HashSet | All 5 |
| LinkedList | Q2, Q4, Q5 |
| HashMap | All 5 |
| TreeMap | All 5 |
| TreeSet | Q1, Q3, Q4 |
| LinkedHashMap | Q1, Q4, Q5 |
| Comparator | All 5 |
| Comparable | Can be added to all 5 |
| Duplicate prevention | All 5 |
| Grouping and counting | All 5 |
| Multiple attribute sorting | All 5 |

**Study suggestion:** Try implementing Questions 1, 3 and 5 without referring to solutions. They give particularly good practice in combining class objects with multiple collection types.

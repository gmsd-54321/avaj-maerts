# Java Enum MCQs

### ChatGPT

# Java Enum - 50 MCQs with Answers and Explanations

Each question includes all four options, the correct answer, and a one-line explanation.

## Section 1: Enum Creation and Basics (Q1-Q10)

**Q1. Which is the correct way to declare an enum in Java?**

A. `class Day enum { MON, TUE }`
B. `enum Day { MON, TUE, WED }`
C. `Enum Day = { MON, TUE }`
D. `enum class Day { MON, TUE }`

(Answer: B)

**Explanation:** Java enums are declared using the `enum` keyword followed by the enum name and constants.

---

**Q2. What is the output?**

```java
enum Color { RED, GREEN, BLUE }

Color c = Color.GREEN;
System.out.println(c);
```

A. `1`
B. `GREEN`
C. `Color.GREEN`
D. Compilation error

(Answer: B)

**Explanation:** Printing an enum constant directly calls its `toString()` method, which returns its name by default.

---

**Q3. Which statement about enum constants is correct?**

A. Enum constants are ordinary strings.
B. Enum constants are implicitly public, static and final.
C. Enum constants can be modified after declaration.
D. Enum constants must be declared inside a constructor.

(Answer: B)

**Explanation:** Enum constants are implicitly `public static final` instances of their enum type.

---

**Q4. What is the output?**

```java
enum Level { LOW, MEDIUM, HIGH }

Level l = Level.HIGH;
System.out.println(l == Level.HIGH);
```

A. `true`
B. `false`
C. `HIGH`
D. Compilation error

(Answer: A)

**Explanation:** Enum constants are unique instances, so `==` correctly compares their identity.

---

**Q5. Which statement correctly assigns an enum constant to a variable?**

A. `String day = Day.MONDAY;`
B. `Day day = MONDAY;`
C. `Day day = Day.MONDAY;`
D. `enum day = Day.MONDAY;`

(Answer: C)

**Explanation:** An enum variable must have the enum type, and its constant is accessed using the enum name.

---

**Q6. What happens when an enum is declared as follows?**

```java
enum Direction {
    NORTH, SOUTH, EAST, WEST
}
```

A. Four separate classes are created.
B. Four enum constants are created.
C. Four String variables are created.
D. Compilation error because enum requires a constructor.

(Answer: B)

**Explanation:** The declaration creates four predefined enum constants; an explicit constructor is not required.

---

**Q7. What is the output?**

```java
enum Status { ACTIVE, INACTIVE }

Status s = Status.ACTIVE;
s = Status.INACTIVE;
System.out.println(s);
```

A. `ACTIVE`
B. `INACTIVE`
C. `1`
D. Compilation error

(Answer: B)

**Explanation:** The variable is reassigned to `INACTIVE`, so that constant is printed.

---

**Q8. Which statement is invalid?**

```java
enum Browser { CHROME, FIREFOX, EDGE }
```

A. `Browser b = Browser.CHROME;`
B. `Browser b = Browser.EDGE;`
C. `Browser b = null;`
D. `Browser b = "CHROME";`

(Answer: D)

**Explanation:** A String cannot be directly assigned to an enum variable because they are different types.

---

**Q9. What is the output?**

```java
enum Size { SMALL, MEDIUM, LARGE }

Size s1 = Size.SMALL;
Size s2 = Size.SMALL;

System.out.println(s1 == s2);
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

(Answer: A)

**Explanation:** Every enum constant is a singleton instance, so both variables reference the same object.

---

**Q10. Which statement about enum declaration is correct?**

A. An enum can extend another class.
B. An enum can implement an interface.
C. An enum cannot contain methods.
D. An enum cannot have constructors.

(Answer: B)

**Explanation:** An enum cannot extend another class because it implicitly extends `java.lang.Enum`, but it can implement interfaces.

---

## Section 2: values() and ordinal() (Q11-Q20)

**Q11. What does `values()` return?**

```java
enum Day { MON, TUE, WED, THU }
```

A. `String[]`
B. `int[]`
C. An array of the enum type
D. An ArrayList

(Answer: C)

**Explanation:** `values()` returns an array containing all enum constants in their declaration order.

---

**Q12. What is the output?**

```java
enum Day { MON, TUE, WED, THU }

System.out.println(Day.values().length);
```

A. `3`
B. `4`
C. `0`
D. Compilation error

(Answer: B)

**Explanation:** There are four enum constants, so the array length is 4.

---

**Q13. What is the output?**

```java
enum Month { JAN, FEB, MAR, APR }

System.out.println(Month.MAR.ordinal());
```

A. `2`
B. `3`
C. `MAR`
D. `1`

(Answer: A)

**Explanation:** `ordinal()` returns the zero-based position; MAR is at index 2.

---

**Q14. What is the output?**

```java
enum Traffic { RED, YELLOW, GREEN }

System.out.println(Traffic.GREEN.ordinal());
```

A. `1`
B. `2`
C. `3`
D. `GREEN`

(Answer: B)

**Explanation:** GREEN is the third constant, and its zero-based ordinal is 2.

---

**Q15. What is the output?**

```java
enum Subject { JAVA, PYTHON, SQL, HTML }

Subject[] arr = Subject.values();
System.out.println(arr[1]);
```

A. `JAVA`
B. `PYTHON`
C. `1`
D. Compilation error

(Answer: B)

**Explanation:** Array indexing starts at zero, so `arr[1]` refers to PYTHON.

---

**Q16. What is the output?**

```java
enum Week { MON, TUE, WED, THU, FRI }

for (Week w : Week.values()) {
    System.out.print(w.ordinal() + " ");
}
```

A. `1 2 3 4 5`
B. `0 1 2 3 4`
C. `MON TUE WED THU FRI`
D. `0 1 2 3 5`

(Answer: B)

**Explanation:** `ordinal()` starts from zero and increases according to declaration order.

---

**Q17. What is the output?**

```java
enum Animal { DOG, CAT, LION }

System.out.println(Animal.values()[2]);
```

A. `DOG`
B. `CAT`
C. `LION`
D. `2`

(Answer: C)

**Explanation:** `values()[2]` accesses the third enum constant, LION.

---

**Q18. What is the output?**

```java
enum Level { LOW, MEDIUM, HIGH }

System.out.println(Level.HIGH.ordinal() + 1);
```

A. `2`
B. `3`
C. `4`
D. Compilation error

(Answer: B)

**Explanation:** HIGH has ordinal 2, and adding 1 produces 3.

---

**Q19. What is the output?**

```java
enum Status { NEW, PROCESSING, COMPLETED }

Status[] arr = Status.values();
arr[0] = Status.COMPLETED;

System.out.println(Status.values()[0]);
```

A. `COMPLETED`
B. `NEW`
C. `PROCESSING`
D. Runtime exception

(Answer: B)

**Explanation:** Each `values()` call returns a new array, so modifying `arr` does not modify the enum declaration.

---

**Q20. Which statement is correct about `ordinal()`?**

A. It returns the name of the enum constant.
B. It returns the zero-based position of the enum constant.
C. It returns the number of enum constants.
D. It returns the memory address of the constant.

(Answer: B)

**Explanation:** `ordinal()` returns the position of a constant starting from zero.

---

## Section 3: Enum with switch and if-else (Q21-Q30)

**Q21. What is the output?**

```java
enum Day { MON, TUE, WED }

Day d = Day.TUE;

switch (d) {
    case MON:
        System.out.println("Monday");
        break;
    case TUE:
        System.out.println("Tuesday");
        break;
    default:
        System.out.println("Other");
}
```

A. `Monday`
B. `Tuesday`
C. `Other`
D. Compilation error

(Answer: B)

**Explanation:** The variable contains `Day.TUE`, so the TUE case executes.

---

**Q22. What is the output?**

```java
enum Color { RED, GREEN, BLUE }

Color c = Color.RED;

switch (c) {
    case RED:
        System.out.print("A");
    case GREEN:
        System.out.print("B");
    case BLUE:
        System.out.print("C");
}
```

A. `A`
B. `AB`
C. `ABC`
D. Compilation error

(Answer: C)

**Explanation:** Without `break`, execution falls through all subsequent cases, printing ABC.

---

**Q23. Which is the correct syntax for an enum constant inside a traditional switch statement?**

A. `case Color.RED:`
B. `case RED:`
C. `case "RED":`
D. `case 0:`

(Answer: B)

**Explanation:** When switching on an enum variable, use the constant name without the enum type prefix.

---

**Q24. What is the output?**

```java
enum Role { ADMIN, USER, GUEST }

Role r = Role.USER;

if (r == Role.ADMIN) {
    System.out.println("Admin");
} else if (r == Role.USER) {
    System.out.println("User");
} else {
    System.out.println("Guest");
}
```

A. `Admin`
B. `User`
C. `Guest`
D. Compilation error

(Answer: B)

**Explanation:** The second condition is true because `r` contains `Role.USER`.

---

**Q25. What is the output?**

```java
enum Grade { A, B, C, D }

Grade g = Grade.C;

if (g.ordinal() > 1) {
    System.out.println("Pass");
} else {
    System.out.println("Fail");
}
```

A. `Pass`
B. `Fail`
C. `C`
D. Compilation error

(Answer: A)

**Explanation:** C has ordinal 2, which satisfies the condition `2 > 1`.

---

**Q26. What happens when this code executes?**

```java
enum Day { MON, TUE, WED }

Day d = Day.MON;

switch (d) {
    case MON:
        System.out.println("One");
        break;
    case TUE:
        System.out.println("Two");
        break;
    case WED:
        System.out.println("Three");
        break;
    default:
        System.out.println("Other");
}
```

A. `One`
B. `Two`
C. `Three`
D. `Other`

(Answer: A)

**Explanation:** The enum variable contains MON, so the first case prints One.

---

**Q27. What is the output?**

```java
enum Payment { CASH, CARD, UPI }

Payment p = Payment.UPI;

if (p != Payment.CASH) {
    System.out.println("Digital or card");
} else {
    System.out.println("Cash");
}
```

A. `Cash`
B. `Digital or card`
C. `UPI`
D. Compilation error

(Answer: B)

**Explanation:** UPI is not equal to CASH, so the first condition evaluates to true.

---

**Q28. What is the output?**

```java
enum Mode { ON, OFF }

Mode m = Mode.ON;

switch (m) {
    case ON:
        System.out.println(1);
        break;
    default:
        System.out.println(0);
}
```

A. `0`
B. `1`
C. `ON`
D. Compilation error

(Answer: B)

**Explanation:** The value is ON, so the ON case prints 1.

---

**Q29. Which statement about enum switch cases is correct?**

A. Enum cases must use quoted String values.
B. Enum cases use the constant name without the enum type prefix.
C. Enum cases must use ordinal numbers.
D. Enum types cannot be used in switch statements.

(Answer: B)

**Explanation:** Traditional enum switch cases use constant names directly, such as `case ON:`.

---

**Q30. What is the output?**

```java
enum Result { PASS, FAIL }

Result r = Result.FAIL;

if (r == Result.PASS || r == Result.FAIL) {
    System.out.println("Valid");
} else {
    System.out.println("Invalid");
}
```

A. `Valid`
B. `Invalid`
C. `FAIL`
D. Compilation error

(Answer: A)

**Explanation:** Since `r == Result.FAIL` is true, the OR condition evaluates to true.

---

## Section 4: Enum Traversal and Loops (Q31-Q40)

**Q31. What is the output?**

```java
enum Day { MON, TUE, WED }

for (Day d : Day.values()) {
    System.out.print(d + " ");
}
```

A. `0 1 2`
B. `MON TUE WED`
C. `MON TUE`
D. Compilation error

(Answer: B)

**Explanation:** The enhanced for loop traverses each enum constant and prints its name.

---

**Q32. What is the output?**

```java
enum Number { ONE, TWO, THREE, FOUR }

for (int i = 0; i < Number.values().length; i++) {
    System.out.print(Number.values()[i].ordinal() + " ");
}
```

A. `1 2 3 4`
B. `0 1 2 3`
C. `ONE TWO THREE FOUR`
D. `0 1 2 4`

(Answer: B)

**Explanation:** The loop accesses all four constants, and their ordinal positions are 0, 1, 2 and 3.

---

**Q33. What is the output?**

```java
enum Color { RED, GREEN, BLUE, YELLOW }

for (Color c : Color.values()) {
    if (c.ordinal() % 2 == 0) {
        System.out.print(c + " ");
    }
}
```

A. `RED GREEN`
B. `GREEN YELLOW`
C. `RED BLUE`
D. `BLUE YELLOW`

(Answer: C)

**Explanation:** Even ordinals are 0 and 2, corresponding to RED and BLUE.

---

**Q34. What is the output?**

```java
enum Size { SMALL, MEDIUM, LARGE }

for (Size s : Size.values()) {
    System.out.print(s.ordinal() + 1 + " ");
}
```

A. `0 1 2`
B. `1 2 3`
C. `SMALL MEDIUM LARGE`
D. Compilation error

(Answer: B)

**Explanation:** The ordinal values 0, 1, 2 are incremented by 1.

---

**Q35. What is the output?**

```java
enum Browser { CHROME, FIREFOX, EDGE, SAFARI }

for (int i = Browser.values().length - 1; i >= 0; i--) {
    System.out.print(Browser.values()[i] + " ");
}
```

A. `CHROME FIREFOX EDGE SAFARI`
B. `SAFARI EDGE FIREFOX CHROME`
C. `EDGE FIREFOX CHROME SAFARI`
D. Compilation error

(Answer: B)

**Explanation:** The loop starts at the last array index and traverses backwards.

---

**Q36. What is the output?**

```java
enum Level { LOW, MEDIUM, HIGH }

int count = 0;

for (Level l : Level.values()) {
    if (l.ordinal() >= 1) {
        count++;
    }
}

System.out.println(count);
```

A. `1`
B. `2`
C. `3`
D. `0`

(Answer: B)

**Explanation:** MEDIUM and HIGH have ordinals greater than or equal to 1, so count becomes 2.

---

**Q37. What is the output?**

```java
enum Day { MON, TUE, WED, THU, FRI }

for (Day d : Day.values()) {
    if (d == Day.WED) {
        break;
    }
    System.out.print(d + " ");
}
```

A. `MON TUE`
B. `MON TUE WED`
C. `WED THU FRI`
D. `MON TUE WED THU FRI`

(Answer: A)

**Explanation:** `break` terminates the loop when WED is encountered, before printing it.

---

**Q38. What is the output?**

```java
enum Color { RED, GREEN, BLUE }

for (Color c : Color.values()) {
    if (c == Color.GREEN) {
        continue;
    }
    System.out.print(c + " ");
}
```

A. `RED GREEN BLUE`
B. `GREEN`
C. `RED BLUE`
D. `BLUE`

(Answer: C)

**Explanation:** `continue` skips the current iteration when GREEN is encountered.

---

**Q39. Which is the correct way to traverse all enum constants?**

A.

```java
for (Day d : Day)
```

B.

```java
for (Day d : Day.values())
```

C.

```java
for (Day d : values())
```

D.

```java
for (int d : Day.values())
```

(Answer: B)

**Explanation:** `Day.values()` returns an array of Day constants that can be traversed using an enhanced for loop.

---

**Q40. What is the output?**

```java
enum Status { NEW, IN_PROGRESS, DONE }

int sum = 0;

for (Status s : Status.values()) {
    sum += s.ordinal();
}

System.out.println(sum);
```

A. `3`
B. `6`
C. `2`
D. `0`

(Answer: A)

**Explanation:** The ordinal values are 0 + 1 + 2 = 3.

---

## Section 5: Enum Constructors, Variables and Methods (Q41-Q50)

**Q41. What is the output?**

```java
enum Traffic {
    RED(10), GREEN(20), YELLOW(30);

    int time;

    Traffic(int time) {
        this.time = time;
    }
}

System.out.println(Traffic.GREEN.time);
```

A. `10`
B. `20`
C. `30`
D. Compilation error

(Answer: B)

**Explanation:** GREEN is initialized with the constructor argument 20, which is stored in its instance variable.

---

**Q42. What is the output?**

```java
enum Season {
    SUMMER(40), WINTER(20), RAINY(30);

    int temperature;

    Season(int temperature) {
        this.temperature = temperature;
    }
}

Season s = Season.WINTER;
System.out.println(s.temperature + 5);
```

A. `20`
B. `25`
C. `30`
D. Compilation error

(Answer: B)

**Explanation:** WINTER has temperature 20, and adding 5 produces 25.

---

**Q43. What is the output?**

```java
enum Employee {
    DEV(1000), TESTER(2000), MANAGER(3000);

    int salary;

    Employee(int salary) {
        this.salary = salary;
    }
}

for (Employee e : Employee.values()) {
    System.out.print(e.salary / 1000 + " ");
}
```

A. `1 2 3`
B. `1000 2000 3000`
C. `0 1 2`
D. Compilation error

(Answer: A)

**Explanation:** Each salary is divided by 1000, producing 1, 2 and 3.

---

**Q44. What is the output?**

```java
enum Operation {
    ADD, SUBTRACT;

    int calculate(int a, int b) {
        if (this == ADD) {
            return a + b;
        }
        return a - b;
    }
}

System.out.println(Operation.SUBTRACT.calculate(10, 4));
```

A. `14`
B. `6`
C. `10`
D. Compilation error

(Answer: B)

**Explanation:** SUBTRACT executes the subtraction operation, so 10 - 4 = 6.

---

**Q45. What happens here?**

```java
enum Status {
    ACTIVE, INACTIVE;

    Status() {
        System.out.println("Constructor");
    }
}

Status s = Status.ACTIVE;
```

A. Prints `Constructor` once.
B. Prints `Constructor` twice.
C. Prints nothing.
D. Compilation error.

(Answer: B)

**Explanation:** The enum constructor executes once for each constant during enum initialization, so it prints twice.

---

**Q46. What is the output?**

```java
enum Product {
    MOBILE(100), LAPTOP(200), TABLET(300);

    int price;

    Product(int price) {
        this.price = price;
    }
}

Product p = Product.LAPTOP;

if (p.price > 150) {
    System.out.println("Expensive");
} else {
    System.out.println("Cheap");
}
```

A. `Cheap`
B. `Expensive`
C. `200`
D. Compilation error

(Answer: B)

**Explanation:** LAPTOP has a price of 200, which is greater than 150.

---

**Q47. What is the output?**

```java
enum Account {
    SAVINGS(1), CURRENT(2);

    int code;

    Account(int code) {
        this.code = code;
    }
}

Account a = Account.SAVINGS;

switch (a) {
    case SAVINGS:
        System.out.println(a.code);
        break;
    case CURRENT:
        System.out.println(a.code);
        break;
}
```

A. `0`
B. `1`
C. `2`
D. Compilation error

(Answer: B)

**Explanation:** SAVINGS is initialized with code 1, which is printed in the matching switch case.

---

**Q48. What is the output?**

```java
enum Vehicle {
    CAR(4), BIKE(2), BUS(6);

    int wheels;

    Vehicle(int wheels) {
        this.wheels = wheels;
    }
}

int total = 0;

for (Vehicle v : Vehicle.values()) {
    total += v.wheels;
}

System.out.println(total);
```

A. `10`
B. `12`
C. `14`
D. `6`

(Answer: B)

**Explanation:** Total wheels = 4 + 2 + 6 = 12.

---

**Q49. What is the output?**

```java
enum Course {
    JAVA(5), PYTHON(3), SQL(4);

    int duration;

    Course(int duration) {
        this.duration = duration;
    }
}

Course c = Course.PYTHON;

System.out.println(c.ordinal() + c.duration);
```

A. `3`
B. `4`
C. `5`
D. `6`

(Answer: B)

**Explanation:** PYTHON has ordinal 1 and duration 3, so 1 + 3 = 4.

---

**Q50. What is the output?**

```java
enum Payment {
    CASH(100), CARD(200), UPI(300);

    int amount;

    Payment(int amount) {
        this.amount = amount;
    }
}

int total = 0;

for (Payment p : Payment.values()) {
    if (p.ordinal() % 2 == 0) {
        total += p.amount;
    }
}

System.out.println(total);
```

A. `100`
B. `200`
C. `400`
D. `600`

(Answer: C)

**Explanation:** CASH (ordinal 0) and UPI (ordinal 2) satisfy the condition, so total = 100 + 300 = 400.

---

## Important last-minute exam revision

| Concept | Remember |
| --- | --- |
| `values()` | Returns an array of enum constants |
| `ordinal()` | Returns zero-based position |
| `name()` | Returns exact enum constant name |
| `==` | Compares enum constant identity |
| `switch` | Use `case CONSTANT:` |
| `break` | Terminates switch or loop |
| `continue` | Skips current loop iteration |
| Constructor | Cannot be public or protected |
| Instance variable | Stores data associated with each constant |
| Enum methods | Enums can contain methods |
| Interface | Enums can implement interfaces |
| `null` | Can be assigned to an enum variable |

**Important exam traps:**

1. `values()` returns a new array each time.
2. `ordinal()` starts from 0, not 1.
3. Enum constants are implicitly `public static final`.
4. Enum constructors execute once per constant during initialization.
5. Enum variables can be reassigned, but enum constants themselves cannot be reassigned or modified.
6. Enum switch cases do not require the enum type prefix.

### ChatGPT

# Java I/O - 50 MCQs for Infosys Exam Preparation

Topics covered: **Byte Streams, Character Streams, Buffered Streams, FileInputStream, FileOutputStream, FileReader, FileWriter, BufferedReader, BufferedWriter, InputStreamReader, OutputStreamWriter, flush(), close(), read(), write() and code-based output questions.**

Each question has four options, the correct answer and a one-line explanation.

## Section 1: Byte Streams (Q1-Q10)

**Q1. Which package contains Java I/O classes?**

A. `java.util`
B. `java.io`
C. `java.lang`
D. `java.net`

(Answer: B - java.io)

**Explanation:** Java provides byte streams, character streams and file handling classes primarily in the `java.io` package.

---

**Q2. Which of the following is the base class for byte input streams?**

A. Reader
B. Writer
C. InputStream
D. OutputStream

(Answer: C - InputStream)

**Explanation:** `InputStream` is the abstract superclass of classes that read raw bytes.

---

**Q3. Which of the following is the base class for byte output streams?**

A. InputStream
B. OutputStream
C. Reader
D. BufferedReader

(Answer: B - OutputStream)

**Explanation:** `OutputStream` is the abstract superclass of classes that write raw bytes.

---

**Q4. Which class is used to read data from a file as bytes?**

A. FileReader
B. FileWriter
C. FileInputStream
D. BufferedReader

(Answer: C - FileInputStream)

**Explanation:** `FileInputStream` reads raw byte data from files, making it suitable for binary files.

---

**Q5. Which class is used to write byte data into a file?**

A. FileInputStream
B. FileOutputStream
C. FileReader
D. BufferedWriter

(Answer: B - FileOutputStream)

**Explanation:** `FileOutputStream` writes raw bytes to a file.

---

**Q6. What is the return type of the `read()` method in InputStream?**

A. byte
B. char
C. int
D. String

(Answer: C - int)

**Explanation:** `read()` returns a byte value as an integer from 0-255 or -1 when the end of the stream is reached.

---

**Q7. What does `read()` return when the end of a file is reached?**

A. 0
B. -1
C. null
D. IOException

(Answer: B - -1)

**Explanation:** The `read()` method returns -1 to indicate that no more data is available.

---

**Q8. What happens when this code executes?**

```java
FileOutputStream fos =
    new FileOutputStream("test.txt");

fos.write(65);
fos.close();
```

A. Writes A into the file
B. Writes 65 as text
C. Writes a character '6'
D. Compilation error

(Answer: A - Writes A)

**Explanation:** `write(65)` writes the byte value 65, which represents ASCII character A.

---

**Q9. What happens when an existing file is opened using this constructor?**

```java
FileOutputStream fos =
    new FileOutputStream("test.txt");
```

A. Existing content is appended.
B. Existing content is deleted and overwritten.
C. File is opened only for reading.
D. Compilation error.

(Answer: B - Existing content is overwritten)

**Explanation:** By default, FileOutputStream truncates an existing file; use `new FileOutputStream("test.txt", true)` to append.

---

**Q10. Which constructor enables append mode in FileOutputStream?**

A. `FileOutputStream(String name)`
B. `FileOutputStream(String name, boolean append)`
C. `FileOutputStream(boolean append)`
D. `FileOutputStream(String name, int append)`

(Answer: B)

**Explanation:** Passing `true` as the second argument enables appending without removing existing content.

---

## Section 2: Character Streams (Q11-Q20)

**Q11. Which is the base class for character input streams?**

A. InputStream
B. OutputStream
C. Reader
D. Writer

(Answer: C - Reader)

**Explanation:** `Reader` is the abstract superclass for classes that read character data.

---

**Q12. Which is the base class for character output streams?**

A. Reader
B. Writer
C. InputStream
D. FileInputStream

(Answer: B - Writer)

**Explanation:** `Writer` is the abstract superclass for classes that write character data.

---

**Q13. Which class is used to read characters from a text file?**

A. FileInputStream
B. FileOutputStream
C. FileReader
D. BufferedOutputStream

(Answer: C - FileReader)

**Explanation:** `FileReader` reads character data from text files using a character encoding.

---

**Q14. Which class is used to write characters into a text file?**

A. FileReader
B. FileWriter
C. FileInputStream
D. BufferedInputStream

(Answer: B - FileWriter)

**Explanation:** `FileWriter` writes character data to a text file.

---

**Q15. What is the return type of `read()` in Reader?**

A. byte
B. char
C. int
D. String

(Answer: C - int)

**Explanation:** Reader returns the character value as an integer or -1 when the end of the stream is reached.

---

**Q16. What is the output?**

```java
FileWriter fw = new FileWriter("test.txt");
fw.write("JAVA");
fw.close();
```

A. Writes 4
B. Writes JAVA
C. Writes J only
D. Compilation error

(Answer: B - JAVA)

**Explanation:** FileWriter's String-based `write()` method writes all four characters into the file.

---

**Q17. Which method reads a complete line of text?**

A. `read()`
B. `readLine()`
C. `nextLine()`
D. `readAll()`

(Answer: B - readLine())

**Explanation:** `BufferedReader.readLine()` reads characters until a line terminator or end of stream.

---

**Q18. Which statement is correct about FileReader and FileInputStream?**

A. Both read only bytes.
B. Both read only characters.
C. FileReader reads characters, FileInputStream reads bytes.
D. FileInputStream reads characters, FileReader reads bytes.

(Answer: C)

**Explanation:** FileReader is designed for text, whereas FileInputStream reads raw binary data.

---

**Q19. What happens when this code executes?**

```java
FileReader fr = new FileReader("test.txt");
int ch = fr.read();
System.out.println((char) ch);
```

Assume the file contains `HELLO`.

A. H
B. 72
C. HELLO
D. Compilation error

(Answer: A - H)

**Explanation:** The first character H is read as an integer and converted to char before printing.

---

**Q20. Which statement about FileWriter is correct?**

A. It writes only integers.
B. It writes character data.
C. It reads bytes.
D. It cannot write Strings.

(Answer: B)

**Explanation:** FileWriter supports writing characters, character arrays and Strings.

---

## Section 3: Buffered Streams (Q21-Q30)

**Q21. What is the main purpose of BufferedInputStream?**

A. Convert bytes into characters.
B. Improve reading performance by buffering bytes.
C. Write characters into files.
D. Compress files.

(Answer: B - Improve reading performance)

**Explanation:** BufferedInputStream stores bytes in an internal buffer, reducing frequent direct I/O operations.

---

**Q22. Which class is used for buffered byte output?**

A. BufferedReader
B. BufferedWriter
C. BufferedOutputStream
D. FileReader

(Answer: C - BufferedOutputStream)

**Explanation:** BufferedOutputStream buffers bytes before writing them to the underlying output stream.

---

**Q23. Which class is used for buffered character input?**

A. BufferedInputStream
B. BufferedReader
C. BufferedOutputStream
D. FileOutputStream

(Answer: B - BufferedReader)

**Explanation:** BufferedReader efficiently reads character data and provides the `readLine()` method.

---

**Q24. Which class is used for buffered character output?**

A. BufferedWriter
B. BufferedReader
C. BufferedInputStream
D. FileInputStream

(Answer: A - BufferedWriter)

**Explanation:** BufferedWriter buffers characters before writing them to the underlying Writer.

---

**Q25. Which method forces buffered output data to be written to the destination?**

A. `read()`
B. `close()`
C. `flush()`
D. `reset()`

(Answer: C - flush())

**Explanation:** `flush()` forces buffered output data to be passed to the underlying stream or writer.

---

**Q26. What happens when BufferedReader reaches the end of a file while using readLine()?**

A. Returns 0
B. Returns -1
C. Returns null
D. Throws IOException

(Answer: C - null)

**Explanation:** `readLine()` returns null when there are no more lines to read.

---

**Q27. What is the output?**

```java
FileWriter fw = new FileWriter("test.txt");
BufferedWriter bw = new BufferedWriter(fw);

bw.write("Hello");
bw.newLine();
bw.write("Java");

bw.close();
```

A. HelloJava
B. Hello followed by Java on the next line
C. Hello only
D. Compilation error

(Answer: B)

**Explanation:** `newLine()` inserts a platform-specific line separator between Hello and Java.

---

**Q28. Which statement is correct about BufferedReader?**

A. It reads only bytes.
B. It reads characters efficiently using a buffer.
C. It writes characters into files.
D. It converts Strings into bytes.

(Answer: B)

**Explanation:** BufferedReader uses an internal character buffer to reduce direct read operations.

---

**Q29. What happens when this code executes?**

```java
FileOutputStream fos =
    new FileOutputStream("test.txt");

BufferedOutputStream bos =
    new BufferedOutputStream(fos);

bos.write(65);
bos.flush();
bos.close();
```

A. Writes A into the file.
B. Writes 65 as text.
C. Writes nothing.
D. Compilation error.

(Answer: A)

**Explanation:** The byte value 65 represents A, and `flush()` sends the buffered byte to the underlying stream.

---

**Q30. Which statement about closing a buffered stream is correct?**

A. Only the buffer is closed.
B. Only the underlying stream is closed.
C. Closing the buffered stream also closes its underlying stream.
D. Closing a buffered stream is not allowed.

(Answer: C)

**Explanation:** Closing a buffered wrapper closes the underlying stream and releases associated resources.

---

## Section 4: Stream Combinations and Conversion (Q31-Q40)

**Q31. Which class converts a byte input stream into a character input stream?**

A. OutputStreamWriter
B. InputStreamReader
C. BufferedWriter
D. FileOutputStream

(Answer: B - InputStreamReader)

**Explanation:** InputStreamReader acts as a bridge between byte streams and character streams by decoding bytes into characters.

---

**Q32. Which class converts a character output stream into a byte output stream?**

A. InputStreamReader
B. BufferedReader
C. OutputStreamWriter
D. FileReader

(Answer: C - OutputStreamWriter)

**Explanation:** OutputStreamWriter encodes characters into bytes and writes them to an underlying OutputStream.

---

**Q33. Which is the correct combination for reading a text file efficiently using byte-to-character conversion?**

A.

```java
BufferedReader br =
    new BufferedReader(new FileInputStream("a.txt"));
```

B.

```java
BufferedReader br =
    new BufferedReader(
        new InputStreamReader(
            new FileInputStream("a.txt")));
```

C.

```java
BufferedReader br =
    new BufferedReader(new FileOutputStream("a.txt"));
```

D.

```java
BufferedReader br =
    new BufferedReader(new FileWriter("a.txt"));
```

(Answer: B)

**Explanation:** FileInputStream reads bytes, InputStreamReader decodes them into characters, and BufferedReader provides efficient buffered reading.

---

**Q34. Which combination is correct for writing character data using byte output streams?**

A.

```java
OutputStreamWriter writer =
    new OutputStreamWriter(
        new FileOutputStream("a.txt"));
```

B.

```java
InputStreamReader reader =
    new InputStreamReader(
        new FileOutputStream("a.txt"));
```

C.

```java
BufferedReader reader =
    new BufferedReader(
        new FileOutputStream("a.txt"));
```

D.

```java
FileReader reader =
    new FileOutputStream("a.txt");
```

(Answer: A)

**Explanation:** OutputStreamWriter converts characters into bytes and FileOutputStream writes those bytes into the file.

---

**Q35. Which statement about InputStreamReader is correct?**

A. Converts characters into bytes.
B. Converts bytes into characters.
C. Reads only integers.
D. Writes characters into files.

(Answer: B)

**Explanation:** InputStreamReader decodes bytes from an InputStream using a character encoding.

---

**Q36. Which statement about OutputStreamWriter is correct?**

A. Converts bytes into characters.
B. Converts characters into bytes.
C. Reads lines from a file.
D. Buffers only integers.

(Answer: B)

**Explanation:** OutputStreamWriter encodes character data into bytes for an underlying OutputStream.

---

**Q37. Which of the following is a byte stream?**

A. FileReader
B. BufferedReader
C. FileInputStream
D. BufferedWriter

(Answer: C - FileInputStream)

**Explanation:** FileInputStream extends InputStream and reads raw byte data.

---

**Q38. Which of the following is a character stream?**

A. FileOutputStream
B. BufferedInputStream
C. FileInputStream
D. FileWriter

(Answer: D - FileWriter)

**Explanation:** FileWriter extends Writer and writes character data.

---

**Q39. Which statement correctly describes BufferedInputStream and BufferedReader?**

A. Both are byte streams.
B. Both are character streams.
C. BufferedInputStream is a byte stream; BufferedReader is a character stream.
D. Both are output streams.

(Answer: C)

**Explanation:** BufferedInputStream extends InputStream, whereas BufferedReader extends Reader.

---

**Q40. Which stream should generally be preferred for copying an image file?**

A. FileReader and FileWriter
B. BufferedReader and BufferedWriter
C. FileInputStream and FileOutputStream
D. InputStreamReader and OutputStreamWriter

(Answer: C)

**Explanation:** Images contain binary data, so byte streams preserve their original bytes without character encoding or decoding.

---

## Section 5: Code-Based and Tricky MCQs (Q41-Q50)

**Q41. What is the output?**

Assume `test.txt` contains `JAVA`.

```java
FileInputStream fis =
    new FileInputStream("test.txt");

int ch;
while ((ch = fis.read()) != -1) {
    System.out.print((char) ch);
}
fis.close();
```

A. `JAVA`
B. `74 65 86 65`
C. `J`
D. Compilation error

(Answer: A - JAVA)

**Explanation:** Each byte is read as an integer, converted to a character and printed until EOF (-1).

---

**Q42. What is the output?**

```java
FileWriter fw = new FileWriter("test.txt");

fw.write(65);
fw.write(66);
fw.close();
```

A. `6566`
B. `AB`
C. `65 66`
D. Compilation error

(Answer: B - AB)

**Explanation:** FileWriter's `write(int)` writes the character corresponding to the given Unicode value (65 = A, 66 = B).

---

**Q43. What is the output?**

Assume `test.txt` contains `HELLO`.

```java
FileReader fr = new FileReader("test.txt");

int ch = fr.read();
int ch2 = fr.read();

System.out.println((char) ch2);

fr.close();
```

A. H
B. E
C. HE
D. HELLO

(Answer: B - E)

**Explanation:** The first read consumes H and the second read consumes E.

---

**Q44. What is the output?**

Assume `test.txt` contains:

```text
Java
Python
SQL
```

```java
BufferedReader br =
    new BufferedReader(new FileReader("test.txt"));

System.out.println(br.readLine());
System.out.println(br.readLine());

br.close();
```

A.

```text
Java
Python
```

B.

```text
Java
SQL
```

C.

```text
Python
SQL
```

D.

```text
Java
Python
SQL
```

(Answer: A)

**Explanation:** Each `readLine()` call reads one complete line, so the first two lines are printed.

---

**Q45. What is the output?**

Assume `test.txt` contains `ABC`.

```java
FileInputStream fis =
    new FileInputStream("test.txt");

int a = fis.read();
int b = fis.read();

System.out.println(a + b);

fis.close();
```

A. `131`
B. `AB`
C. `65`
D. `66`

(Answer: A - 131)

**Explanation:** A has byte value 65 and B has byte value 66, so their sum is 131.

---

**Q46. What is the output?**

```java
enum Dummy { A }

ByteArrayInputStream bis =
    new ByteArrayInputStream(
        new byte[]{65, 66, 67});

System.out.println(bis.read());
System.out.println(bis.read());
System.out.println(bis.read());
System.out.println(bis.read());
```

A.

```text
A
B
C
0
```

B.

```text
65
66
67
-1
```

C.

```text
65
66
67
0
```

D. Compilation error

(Answer: B)

**Explanation:** ByteArrayInputStream returns byte values as integers and returns -1 after all bytes are consumed.

---

**Q47. Which statement is correct about the `flush()` and `close()` methods?**

A. Both methods perform exactly the same operation.
B. `flush()` closes the stream, while `close()` writes data.
C. `flush()` pushes buffered output, while `close()` releases resources and closes the stream.
D. Neither method affects buffered output.

(Answer: C)

**Explanation:** `flush()` forces pending output to the underlying destination, whereas `close()` also closes the stream and releases resources.

---

**Q48. What happens when this code executes?**

```java
try (
    FileWriter fw = new FileWriter("test.txt");
    BufferedWriter bw = new BufferedWriter(fw)
) {
    bw.write("Hello Java");
}
```

A. Compilation error
B. File is automatically closed after execution.
C. File is not written.
D. BufferedWriter cannot be used with FileWriter.

(Answer: B)

**Explanation:** Try-with-resources automatically closes declared resources when execution exits the try block, including during exceptions.

---

**Q49. What is the output?**

Assume `test.txt` contains `HELLO`.

```java
BufferedReader br =
    new BufferedReader(new FileReader("test.txt"));

System.out.println(br.readLine());
System.out.println(br.readLine());

br.close();
```

A.

```text
HELLO
null
```

B.

```text
HELLO
-1
```

C.

```text
HELLO
0
```

D. Runtime exception

(Answer: A)

**Explanation:** The first call reads HELLO, and the second returns null because there are no more lines.

---

**Q50. Which statement is correct about the following code?**

```java
FileOutputStream fos =
    new FileOutputStream("test.txt");

BufferedOutputStream bos =
    new BufferedOutputStream(fos);

bos.write(65);
bos.write(66);
bos.flush();

bos.close();
```

A. Writes `65 66` as text.
B. Writes `AB` into the file.
C. Writes only A.
D. Compilation error.

(Answer: B - AB)

**Explanation:** The two byte values represent A and B, and flushing sends the buffered bytes to the file.

---

## Last-minute Java I/O revision sheet

| Stream | Purpose | Important class |
| --- | --- | --- |
| Byte input | Read bytes | FileInputStream |
| Byte output | Write bytes | FileOutputStream |
| Buffered byte input | Efficient byte reading | BufferedInputStream |
| Buffered byte output | Efficient byte writing | BufferedOutputStream |
| Character input | Read characters | FileReader |
| Character output | Write characters | FileWriter |
| Buffered character input | Read characters/lines | BufferedReader |
| Buffered character output | Write characters | BufferedWriter |
| Byte to character | Decode bytes | InputStreamReader |
| Character to byte | Encode characters | OutputStreamWriter |

### Important methods to remember

| Method | Function |
| --- | --- |
| `read()` | Reads one byte/character; returns int |
| `read(byte[])` | Reads bytes into an array |
| `read(char[])` | Reads characters into an array |
| `readLine()` | Reads one complete line; returns String or null |
| `write()` | Writes bytes or characters |
| `newLine()` | Inserts a line separator |
| `flush()` | Pushes buffered output |
| `close()` | Closes stream and releases resources |
| `skip(n)` | Skips bytes or characters |
| `available()` | Estimates bytes readable without blocking |

### Most important exam differences

| Byte Stream | Character Stream |
| --- | --- |
| Handles raw bytes | Handles character data |
| InputStream | Reader |
| OutputStream | Writer |
| FileInputStream | FileReader |
| FileOutputStream | FileWriter |
| Suitable for images, audio, PDFs | Suitable for text files |

(Exam tip) Focus especially on `read()` return values, EOF (`-1` vs `null`), buffering, `flush()` vs `close()`, append mode, and stream conversion. These are common sources of tricky code-output questions.

### ChatGPT

# Java Collections with Custom Classes - 30 Advanced MCQs

Each question is formatted as **Question → Options → Answer → One-line Explanation**, based on your uploaded material.

## Section 1: List with Custom Classes (Q1-Q8)

### Q1. Object reference sharing in `List<Employee>`

What is the output?

```java
class Employee {
    int id;
    Employee(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        Employee e = new Employee(10);

        List<Employee> list = new ArrayList<>();
        list.add(e);
        list.add(e);

        e.id = 50;

        System.out.println(list.get(0).id);
        System.out.println(list.get(1).id);
        System.out.println(list.get(0) == list.get(1));
    }
}
```

**Options:**

A)

```text
10
10
false
```

B)

```text
50
50
true
```

C)

```text
50
10
false
```

D)

```text
50
50
false
```

(Answer: B)

**Explanation:** Both list positions refer to the same object, so changing `e.id` changes both references.

---

### Q2. `contains()` without overriding `equals()`

What is the output?

```java
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Student> list = new ArrayList<>();

        list.add(new Student(101));

        System.out.println(list.contains(new Student(101)));
    }
}
```

**Options:**

A) `true`

B) `false`

C) Compilation error

D) Runtime exception

(Answer: B)

**Explanation:** Without overriding `equals()`, Java uses reference comparison, and the two Student objects are different references.

---

### Q3. `contains()` with overridden `equals()`

What is the output?

```java
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Student))
            return false;

        Student s = (Student) obj;
        return this.id == s.id;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Student> list = new ArrayList<>();

        list.add(new Student(10));

        System.out.println(list.contains(new Student(10)));
    }
}
```

**Options:**

A) `true`

B) `false`

C) Compilation error

D) Depends on `hashCode()`

(Answer: A)

**Explanation:** `ArrayList.contains()` uses `equals()`, which returns true because both Student objects have the same ID.

---

### Q4. `remove()` with custom objects

What is the output?

```java
class Product {
    int id;

    Product(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Product))
            return false;

        return id == ((Product) obj).id;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Product> list = new ArrayList<>();

        list.add(new Product(1));
        list.add(new Product(2));
        list.add(new Product(3));

        list.remove(new Product(2));

        System.out.println(list.size());
        System.out.println(list.get(1).id);
    }
}
```

**Options:**

A)

```text
3
2
```

B)

```text
2
3
```

C)

```text
2
2
```

D) Compilation error

(Answer: B)

**Explanation:** `ArrayList.remove(Object)` uses `equals()` to remove the Product with ID 2.

---

### Q5. Removing objects while iterating

What happens?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        list.add(new Employee(1));
        list.add(new Employee(2));
        list.add(new Employee(3));

        for (Employee e : list) {
            if (e.id == 2) {
                list.remove(e);
            }
        }

        System.out.println(list.size());
    }
}
```

**Options:**

A) Prints `2`

B) Prints `3`

C) Throws `ConcurrentModificationException`

D) Compilation error

(Answer: A)

**Explanation:** The list becomes size 2, and the iterator's next `hasNext()` returns false, so no subsequent `next()` detects the modification.

---

### Q6. `List.remove()` overload confusion

What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(
            Arrays.asList(10, 20, 30)
        );

        list.remove(1);

        System.out.println(list);
    }
}
```

**Options:**

A) `[10, 30]`

B) `[10, 20]`

C) `[20, 30]`

D) `[10, 20, 30]`

(Answer: A)

**Explanation:** `remove(1)` calls `remove(int index)`, removing the element at index 1 (20).

---

### Q7. Sorting `List<Employee>` using Comparator

What is the output?

```java
class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        list.add(new Employee(3, "Ram"));
        list.add(new Employee(1, "Sam"));
        list.add(new Employee(2, "Tom"));

        list.sort((a, b) -> b.id - a.id);

        for (Employee e : list) {
            System.out.print(e.id + " ");
        }
    }
}
```

**Options:**

A) `1 2 3`

B) `3 2 1`

C) `2 1 3`

D) Compilation error

(Answer: B)

**Explanation:** `b.id - a.id` sorts employee IDs in descending order.

---

### Q8. Sorting by multiple fields

What is the output?

```java
class Employee {
    int age;
    int salary;

    Employee(int age, int salary) {
        this.age = age;
        this.salary = salary;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        list.add(new Employee(25, 30000));
        list.add(new Employee(25, 20000));
        list.add(new Employee(30, 10000));

        list.sort(
            Comparator.comparingInt((Employee e) -> e.age)
                      .thenComparingInt(e -> e.salary)
        );

        for (Employee e : list) {
            System.out.print(e.age + ":" + e.salary + " ");
        }
    }
}
```

**Options:**

A) `25:30000 25:20000 30:10000`

B) `30:10000 25:20000 25:30000`

C) `25:20000 25:30000 30:10000`

D) `25:20000 30:10000 25:30000`

(Answer: C)

**Explanation:** First sorts by age ascending, then by salary ascending when ages are equal.

---

## Section 2: Set with Custom Classes (Q9-Q15)

### Q9. `HashSet` without `equals()` and `hashCode()`

What is the output?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Employee> set = new HashSet<>();

        set.add(new Employee(10));
        set.add(new Employee(10));

        System.out.println(set.size());
    }
}
```

**Options:**

A) `1`

B) `2`

C) `0`

D) Compilation error

(Answer: B)

**Explanation:** Without overriding `equals()` and `hashCode()`, the two different Employee objects are treated as separate objects.

---

### Q10. `HashSet` with both methods overridden

What is the output?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Employee))
            return false;

        return id == ((Employee) obj).id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Employee> set = new HashSet<>();

        set.add(new Employee(10));
        set.add(new Employee(10));
        set.add(new Employee(20));

        System.out.println(set.size());
    }
}
```

**Options:**

A) `1`

B) `2`

C) `3`

D) `0`

(Answer: B)

**Explanation:** Both methods use ID for comparison, so the duplicate Employee with ID 10 is rejected.

---

### Q11. Only `hashCode()` overridden

What is the output?

```java
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return id;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Student> set = new HashSet<>();

        set.add(new Student(10));
        set.add(new Student(10));

        System.out.println(set.size());
    }
}
```

**Options:**

A) `1`

B) `2`

C) `0`

D) Compilation error

(Answer: B)

**Explanation:** Equal hash codes do not mean objects are equal; inherited `equals()` still compares references.

---

### Q12. Only `equals()` overridden

What is the output?

```java
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Student))
            return false;

        return id == ((Student) obj).id;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Student> set = new HashSet<>();

        set.add(new Student(10));
        set.add(new Student(10));

        System.out.println(set.size());
    }
}
```

**Options:**

A) Always `1`

B) Always `2`

C) `1` or `2` depending on hash collisions

D) Compilation error

(Answer: B)

**Explanation:** The objects have different inherited identity-based hash codes, so they normally occupy separate hash buckets despite `equals()` returning true.

---

### Q13. `TreeSet` with Comparable

What is the output?

```java
class Employee implements Comparable<Employee> {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public int compareTo(Employee e) {
        return this.id - e.id;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Employee> set = new TreeSet<>();

        set.add(new Employee(30));
        set.add(new Employee(10));
        set.add(new Employee(20));

        for (Employee e : set) {
            System.out.print(e.id + " ");
        }
    }
}
```

**Options:**

A) `30 10 20`

B) `10 20 30`

C) `20 10 30`

D) Compilation error

(Answer: B)

**Explanation:** `TreeSet` uses `compareTo()` to maintain elements in ascending ID order.

---

### Q14. `TreeSet` comparison and duplicate detection

What is the output?

```java
class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Employee> set = new TreeSet<>(
            (a, b) -> a.id - b.id
        );

        set.add(new Employee(10, "Ram"));
        set.add(new Employee(10, "Sam"));
        set.add(new Employee(20, "Tom"));

        System.out.println(set.size());

        for (Employee e : set) {
            System.out.print(e.name + " ");
        }
    }
}
```

**Options:**

A)

```text
3
Ram Sam Tom
```

B)

```text
2
Ram Tom
```

C)

```text
2
Sam Tom
```

D) Runtime exception

(Answer: B)

**Explanation:** The comparator returns zero for both ID 10 objects, so the second object is treated as a duplicate.

---

### Q15. `LinkedHashSet` and insertion order

What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Set<Integer> set = new LinkedHashSet<>();

        set.add(30);
        set.add(10);
        set.add(20);
        set.add(10);

        System.out.println(set);
    }
}
```

**Options:**

A) `[10, 20, 30]`

B) `[30, 10, 20]`

C) `[30, 10, 20, 10]`

D) Order is always random

(Answer: B)

**Explanation:** `LinkedHashSet` preserves insertion order and does not allow duplicates.

---

## Section 3: Map with Custom Classes (Q16-Q23)

### Q16. Duplicate keys in `HashMap`

What is the output?

```java
class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Integer, Employee> map = new HashMap<>();

        map.put(1, new Employee(101, "Ram"));
        map.put(1, new Employee(102, "Sam"));

        System.out.println(map.size());
        System.out.println(map.get(1).name);
    }
}
```

**Options:**

A)

```text
2
Ram
```

B)

```text
1
Sam
```

C)

```text
1
Ram
```

D)

```text
2
Sam
```

(Answer: B)

**Explanation:** A duplicate key replaces its previous value in a `HashMap`.

---

### Q17. Custom object as a HashMap key

What is the output?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Employee))
            return false;

        return id == ((Employee) obj).id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Employee, String> map = new HashMap<>();

        map.put(new Employee(1), "Java");

        System.out.println(map.get(new Employee(1)));
    }
}
```

**Options:**

A) `null`

B) `Java`

C) Compilation error

D) Runtime exception

(Answer: B)

**Explanation:** `HashMap` finds the key because both `equals()` and `hashCode()` use the same ID.

---

### Q18. Mutable object used as a map key

What is the most likely output?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Employee))
            return false;

        return id == ((Employee) obj).id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}

public class Main {
    public static void main(String[] args) {
        Employee e = new Employee(10);

        Map<Employee, String> map = new HashMap<>();

        map.put(e, "Developer");

        e.id = 20;

        System.out.println(map.get(e));
        System.out.println(map.size());
    }
}
```

**Options:**

A)

```text
Developer
1
```

B)

```text
null
1
```

C)

```text
null
0
```

D) Compilation error

(Answer: B)

**Explanation:** Changing a key's hash-related field can make its existing entry unreachable through normal lookup.

---

### Q19. `getOrDefault()` with custom object values

What is the output?

```java
class Employee {
    String name;

    Employee(String name) {
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Integer, Employee> map = new HashMap<>();

        Employee defaultEmployee = new Employee("Unknown");

        Employee e = map.getOrDefault(1, defaultEmployee);

        System.out.println(e.name);
        System.out.println(map.size());
    }
}
```

**Options:**

A)

```text
Unknown
0
```

B)

```text
Unknown
1
```

C)

```text
null
0
```

D) Runtime exception

(Answer: A)

**Explanation:** `getOrDefault()` returns the default object without inserting it into the map.

---

### Q20. `computeIfAbsent()` with `Map<Integer, List<Employee>>`

What is the output?

```java
class Employee {
    String name;

    Employee(String name) {
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Integer, List<Employee>> map = new HashMap<>();

        map.computeIfAbsent(1, k -> new ArrayList<>())
           .add(new Employee("Ram"));

        map.computeIfAbsent(1, k -> new ArrayList<>())
           .add(new Employee("Sam"));

        System.out.println(map.get(1).size());
        System.out.println(map.get(1).get(1).name);
    }
}
```

**Options:**

A)

```text
1
Ram
```

B)

```text
2
Sam
```

C)

```text
2
Ram
```

D) Runtime exception

(Answer: B)

**Explanation:** `computeIfAbsent()` creates the list only once for key 1, and both employees are added to it.

---

### Q21. `Map.replace()`

What is the output?

```java
class Employee {
    String name;

    Employee(String name) {
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Integer, Employee> map = new HashMap<>();

        map.put(1, new Employee("Ram"));

        map.replace(2, new Employee("Sam"));
        map.replace(1, new Employee("Tom"));

        System.out.println(map.size());
        System.out.println(map.get(1).name);
        System.out.println(map.containsKey(2));
    }
}
```

**Options:**

A)

```text
2
Tom
true
```

B)

```text
1
Ram
false
```

C)

```text
1
Tom
false
```

D)

```text
2
Sam
true
```

(Answer: C)

**Explanation:** `replace()` does nothing for a missing key; key 1 gets the new value Tom.

---

### Q22. `Map.merge()` with a custom object

What is the output?

```java
class Employee {
    int salary;

    Employee(int salary) {
        this.salary = salary;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Integer, Employee> map = new HashMap<>();

        map.put(1, new Employee(10000));

        map.merge(
            1,
            new Employee(5000),
            (oldValue, newValue) ->
                new Employee(oldValue.salary + newValue.salary)
        );

        System.out.println(map.get(1).salary);
    }
}
```

**Options:**

A) `10000`

B) `5000`

C) `15000`

D) `null`

(Answer: C)

**Explanation:** `merge()` combines the existing and incoming salaries: 10,000 + 5,000 = 15,000.

---

### Q23. `Map<Employee, List<String>>`

What is the output?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Employee))
            return false;

        return id == ((Employee) obj).id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Employee, List<String>> map = new HashMap<>();

        Employee e1 = new Employee(1);
        Employee e2 = new Employee(1);

        map.put(e1, new ArrayList<>(Arrays.asList("Java")));

        map.get(e2).add("SQL");

        System.out.println(map.get(e1));
        System.out.println(map.size());
    }
}
```

**Options:**

A)

```text
[Java]
2
```

B)

```text
[Java, SQL]
1
```

C)

```text
[SQL]
1
```

D) NullPointerException

(Answer: B)

**Explanation:** `e1` and `e2` are equal map keys, so `map.get(e2)` returns the same stored list.

---

## Section 4: Nested Collections, Streams and Edge Cases (Q24-Q30)

### Q24. `List<Map<String, Integer>>` - nested collection modification

What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<Map<String, Integer>> list = new ArrayList<>();

        Map<String, Integer> map = new HashMap<>();
        map.put("Java", 10);

        list.add(map);

        list.get(0).put("SQL", 20);

        System.out.println(list.get(0).size());
        System.out.println(list.get(0).get("SQL"));
    }
}
```

**Options:**

A)

```text
1
null
```

B)

```text
2
20
```

C)

```text
2
null
```

D) Compilation error

(Answer: B)

**Explanation:** The map stored inside the list is modified directly by adding the SQL entry.

---

### Q25. Same List object stored under multiple Map keys

What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Map<Integer, List<String>> map = new HashMap<>();

        List<String> skills = new ArrayList<>();
        skills.add("Java");

        map.put(1, skills);
        map.put(2, skills);

        map.get(1).add("Python");

        System.out.println(map.get(2));
        System.out.println(map.get(1) == map.get(2));
    }
}
```

**Options:**

A)

```text
[Java]
false
```

B)

```text
[Java, Python]
true
```

C)

```text
[Java, Python]
false
```

D)

```text
[Python]
true
```

(Answer: B)

**Explanation:** Both map entries refer to the same `skills` list, so modifying one also affects the other.

---

### Q26. Shallow copy of a collection

What is the output?

```java
class Employee {
    String name;

    Employee(String name) {
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> original = new ArrayList<>();

        original.add(new Employee("Ram"));

        List<Employee> copy = new ArrayList<>(original);

        copy.get(0).name = "Sam";

        System.out.println(original.get(0).name);
        System.out.println(original == copy);
    }
}
```

**Options:**

A)

```text
Ram
false
```

B)

```text
Sam
true
```

C)

```text
Sam
false
```

D)

```text
Ram
true
```

(Answer: C)

**Explanation:** The copied list is a separate list, but both lists refer to the same Employee object.

---

### Q27. `Arrays.asList()` with custom objects

What happens?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = Arrays.asList(
            new Employee(1),
            new Employee(2)
        );

        list.set(0, new Employee(3));

        System.out.println(list.get(0).id);

        list.add(new Employee(4));
    }
}
```

**Options:**

A) Prints `3`, then completes successfully.

B) Prints `3`, then throws `UnsupportedOperationException`.

C) Throws `UnsupportedOperationException` at `set()`.

D) Compilation error.

(Answer: B)

**Explanation:** `Arrays.asList()` supports `set()` but does not support structural modifications such as `add()`.

---

### Q28. `List.of()` immutability

What happens?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = List.of(
            new Employee(1),
            new Employee(2)
        );

        list.get(0).id = 100;

        System.out.println(list.get(0).id);

        list.remove(1);
    }
}
```

**Options:**

A) Prints `1`, then throws exception.

B) Prints `100`, then throws `UnsupportedOperationException`.

C) Prints `100`, then removes the employee.

D) Compilation error.

(Answer: B)

**Explanation:** `List.of()` prevents structural modifications, but its contained objects can still be mutable.

---

### Q29. `distinct()` with custom objects

What is the output?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Employee))
            return false;

        return id == ((Employee) obj).id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = Arrays.asList(
            new Employee(1),
            new Employee(1),
            new Employee(2)
        );

        long count = list.stream()
                         .distinct()
                         .count();

        System.out.println(count);
    }
}
```

**Options:**

A) `1`

B) `2`

C) `3`

D) Compilation error

(Answer: B)

**Explanation:** Stream `distinct()` uses `equals()` and `hashCode()` to eliminate duplicate Employee objects.

---

### Q30. `TreeMap` with a custom comparator

What is the output?

```java
class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Employee, String> map = new TreeMap<>(
            (a, b) -> a.id - b.id
        );

        map.put(new Employee(1, "Ram"), "Developer");
        map.put(new Employee(1, "Sam"), "Tester");
        map.put(new Employee(2, "Tom"), "Manager");

        System.out.println(map.size());
        System.out.println(map.get(new Employee(1, "Unknown")));
    }
}
```

**Options:**

A)

```text
3
null
```

B)

```text
2
Tester
```

C)

```text
2
Developer
```

D) Runtime exception

(Answer: B)

**Explanation:** `TreeMap` treats keys with comparator result zero as the same key, so Tester replaces Developer.

---

## Important concepts for Infosys exams

### 1. Which method does each collection use?

| Collection operation | Uses |
| --- | --- |
| `ArrayList.contains(object)` | `equals()` |
| `ArrayList.remove(object)` | `equals()` |
| `HashSet.add(object)` | `hashCode()` and `equals()` |
| `HashMap.put(key, value)` | `hashCode()` and `equals()` for keys |
| `HashMap.get(key)` | `hashCode()` and `equals()` for keys |
| `TreeSet.add(object)` | `compareTo()` or `Comparator` |
| `TreeMap.put(key, value)` | `compareTo()` or `Comparator` |
| `Stream.distinct()` | `equals()` and `hashCode()` |
| `List.sort(comparator)` | `Comparator` |

### 2. HashSet behaviour for custom objects

| Implementation | Behaviour for two different objects with same ID |
| --- | --- |
| Neither method overridden | Usually stores both |
| Only `equals()` overridden | Usually stores both; violates the equals/hashCode contract |
| Only `hashCode()` overridden | Stores both because identity-based `equals()` returns false |
| Both overridden correctly | Stores one |

**Important:** Always override `equals()` and `hashCode()` together when using custom objects as `HashSet` elements or `HashMap` keys.

### 3. Five tricky rules

1. **List:** Allows duplicates and preserves insertion order.
2. **HashSet:** Does not guarantee iteration order.
3. **TreeSet:** Comparator result `0` means duplicate elements for that set.
4. **HashMap:** Duplicate keys replace previous values.
5. **Nested collections:** A shallow copy copies references, not the contained objects.

**Exam focus:** Pay special attention to Q5, Q11-Q14, Q18, Q20, Q23 and Q26-Q30. These test the interaction between Java object behaviour and collection internals.

### ChatGPT

# Spring ORM vs Spring Data JPA - 30 Code-Based MCQs (Q31-Q60)

**Infosys exam preparation | Moderate to Advanced**

Each question includes options, the correct answer, and a one-line explanation.

## Section A - Hibernate ORM and DAO (Q31-Q38)

### Q31. What is the output?

```java
@Repository
class StudentDao {

    @Autowired
    private SessionFactory factory;

    public void display() {
        System.out.println(factory != null);
    }
}
```

Assume valid Hibernate configuration.

**Options:**

A) `true`

B) `false`

C) `null`

D) Compilation error

(Answer: A) true)

**Explanation:** Spring injects the configured `SessionFactory` bean through `@Autowired`.

---

### Q32. Which methods can obtain a Hibernate Session?

```java
Session session = factory.________();
```

**Options:**

A) `openSession()`

B) `getCurrentSession()`

C) `getSession()`

D) Both A and B

(Answer: D) Both A and B)

**Explanation:** `openSession()` creates a new session, whereas `getCurrentSession()` obtains the context-bound session.

---

### Q33. What is the output?

```java
@Repository
class StudentDao {

    @Autowired
    private SessionFactory factory;

    public Student find(int id) {
        Session session = factory.openSession();
        Student s = session.get(Student.class, id);
        session.close();
        return s;
    }
}
```

Assume the requested student exists.

**Options:**

A) Student object

B) `null`

C) Compilation error

D) Always throws an exception

(Answer: A) Student object)

**Explanation:** `session.get()` retrieves the entity immediately and returns the Student object when the record exists.

---

### Q34. Which Hibernate operation retrieves an entity without necessarily loading it immediately from the database?

**Options:**

A) `get()`

B) `load()`

C) `save()`

D) `delete()`

(Answer: B) load())

**Explanation:** `load()` can return a proxy and defer database loading until the entity is accessed.

---

### Q35. What happens?

```java
Session session = factory.openSession();

Student student =
    session.get(Student.class, 100);

System.out.println(student == null);

session.close();
```

Assume ID 100 does not exist.

**Options:**

A) `true`

B) `false`

C) Compilation error

D) ObjectNotFoundException

(Answer: A) true)

**Explanation:** `session.get()` returns `null` when the requested database record does not exist.

---

### Q36. Which operation is used to insert an entity using Hibernate `Session`?

**Options:**

A) `session.save(student)`

B) `session.find(student)`

C) `session.select(student)`

D) `session.retrieve(student)`

(Answer: A) session.save(student))

**Explanation:** `save()` is the traditional Hibernate Session method used to persist a new entity.

---

### Q37. What is the output?

```java
Session session = factory.openSession();

Transaction tx = session.beginTransaction();

Student s = new Student(1, "Ram");

session.save(s);

tx.commit();
session.close();

System.out.println("Completed");
```

Assume the transaction succeeds.

**Options:**

A) `Completed`

B) `null`

C) Compilation error

D) No output

(Answer: A) Completed)

**Explanation:** After successfully saving and committing the transaction, the program prints `Completed`.

---

### Q38. Which method is commonly used to update a detached entity using Hibernate `Session`?

**Options:**

A) `session.update(student)`

B) `session.insert(student)`

C) `session.select(student)`

D) `session.add(student)`

(Answer: A) session.update(student))

**Explanation:** Hibernate's traditional `update()` method associates a detached entity with the session for updating.

---

## Section B - EntityManager and JPA CRUD (Q39-Q45)

### Q39. What is the output?

```java
@Repository
class StudentDao {

    @PersistenceContext
    private EntityManager entityManager;

    public void display() {
        System.out.println(entityManager != null);
    }
}
```

Assume valid JPA configuration.

**Options:**

A) `true`

B) `false`

C) `null`

D) Compilation error

(Answer: A) true)

**Explanation:** `@PersistenceContext` injects the JPA `EntityManager` into the repository.

---

### Q40. Which method is used to persist a new entity using JPA `EntityManager`?

**Options:**

A) `save()`

B) `persist()`

C) `insert()`

D) `create()`

(Answer: B) persist())

**Explanation:** `EntityManager.persist()` makes a new entity managed by the persistence context.

---

### Q41. What is the output?

```java
Student student =
    entityManager.find(Student.class, 10);

System.out.println(student == null);
```

Assume ID 10 exists.

**Options:**

A) `true`

B) `false`

C) Compilation error

D) Exception

(Answer: B) false)

**Explanation:** `find()` returns the existing Student entity, so the reference is not null.

---

### Q42. What happens?

```java
Student student = new Student(1, "Ram");

entityManager.persist(student);

System.out.println(entityManager.contains(student));
```

Assume execution occurs inside an active transaction and the entity is managed.

**Options:**

A) `true`

B) `false`

C) `null`

D) Compilation error

(Answer: A) true)

**Explanation:** `persist()` makes the entity managed, so `contains()` returns true.

---

### Q43. Which method synchronizes the persistence context with the database?

**Options:**

A) `commit()`

B) `flush()`

C) `save()`

D) `refresh()`

(Answer: B) flush())

**Explanation:** `flush()` synchronizes pending persistence-context changes with the database.

---

### Q44. What is the output?

```java
Student student =
    entityManager.find(Student.class, 1);

student.setName("Kumar");

entityManager.flush();

System.out.println(student.getName());
```

Assume the entity exists and the transaction is active.

**Options:**

A) `Ram`

B) `Kumar`

C) `null`

D) Compilation error

(Answer: B) Kumar)

**Explanation:** The managed entity's name changes to Kumar, and `flush()` synchronizes the change with the database.

---

### Q45. Which JPA method removes a managed entity?

**Options:**

A) `entityManager.delete(student)`

B) `entityManager.remove(student)`

C) `entityManager.drop(student)`

D) `entityManager.destroy(student)`

(Answer: B) entityManager.remove(student))

**Explanation:** `remove()` marks a managed entity for deletion during synchronization with the database.

---

## Section C - Spring Data JPA Repository Methods (Q46-Q52)

### Q46. What is the output?

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {
}
```

```java
System.out.println(
    repository.getClass().isInterface()
);
```

Assume `repository` is the injected Spring Data JPA repository proxy.

**Options:**

A) `true`

B) `false`

C) Compilation error

D) `null`

(Answer: B) false)

**Explanation:** Spring injects a repository proxy implementation, not the repository interface itself.

---

### Q47. Which method retrieves a record and throws an exception if the ID is absent?

**Options:**

A) `findById(id)`

B) `getReferenceById(id)`

C) `findAll()`

D) `existsById(id)`

(Answer: B) getReferenceById(id))

**Explanation:** `getReferenceById()` returns a reference and can throw `EntityNotFoundException` when the missing entity is accessed.

---

### Q48. What is the output?

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {

    List<Student> findByNameContaining(String name);
}
```

Assume the database contains:

| ID | Name |
| --- | --- |
| 1 | Ram Kumar |
| 2 | Sam |
| 3 | Ramesh |
| 4 | Ram |

```java
System.out.println(
    repository.findByNameContaining("Ram").size()
);
```

**Options:**

A) `1`

B) `2`

C) `3`

D) `4`

(Answer: B) 2)

**Explanation:** `Containing("Ram")` matches Ram Kumar and Ram.

---

### Q49. What is the output?

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {

    List<Student> findByNameStartingWith(String prefix);
}
```

Database:

| ID | Name |
| --- | --- |
| 1 | Ram |
| 2 | Sam |
| 3 | Ravi |
| 4 | Kumar |

```java
System.out.println(
    repository.findByNameStartingWith("R").size()
);
```

**Options:**

A) `1`

B) `2`

C) `3`

D) `4`

(Answer: B) 2)

**Explanation:** `StartingWith("R")` matches Ram and Ravi.

---

### Q50. Which method name represents a derived query for students whose age is greater than 20?

**Options:**

A) `findByAgeGreaterThan(int age)`

B) `findByAgeMore(int age)`

C) `selectByAge(int age)`

D) `getGreaterAge(int age)`

(Answer: A) findByAgeGreaterThan(int age))

**Explanation:** Spring Data JPA recognizes `GreaterThan` as a derived query keyword for comparison.

---

### Q51. What is the output?

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {

    List<Student> findByAgeBetween(int start, int end);
}
```

Database ages: `18, 20, 22, 25, 30`.

```java
System.out.println(
    repository.findByAgeBetween(20, 25).size()
);
```

**Options:**

A) `1`

B) `2`

C) `3`

D) `4`

(Answer: C) 3)

**Explanation:** `Between(20, 25)` includes both boundary values, matching 20, 22 and 25.

---

### Q52. Which method retrieves students ordered by name in ascending order?

**Options:**

A) `findAllOrderByName()`

B) `findAll(Sort.by("name"))`

C) `findBySort("name")`

D) `sortAll("name")`

(Answer: B) findAll(Sort.by("name")))

**Explanation:** `Sort.by("name")` creates ascending sorting by default.

---

## Section D - JPQL, Native SQL and Custom Update Queries (Q53-Q56)

### Q53. Which query is valid JPQL?

Assume `Student` is an entity with a `name` property.

**Options:**

A)

```java
@Query("SELECT * FROM student")
```

B)

```java
@Query("SELECT s FROM Student s")
```

C)

```java
@Query("SELECT * FROM Student s")
```

D)

```java
@Query("SELECT s FROM student_table s")
```

(Answer: B) SELECT s FROM Student s)

**Explanation:** JPQL uses entity class names and entity properties instead of database table and column names.

---

### Q54. What is the output?

```java
@Query("SELECT s FROM Student s WHERE s.age > ?1")
List<Student> findStudents(int age);
```

Assume student ages are `18, 21, 25, 30`.

```java
System.out.println(
    repository.findStudents(20).size()
);
```

**Options:**

A) `1`

B) `2`

C) `3`

D) `4`

(Answer: C) 3)

**Explanation:** Three students have ages greater than 20: 21, 25 and 30.

---

### Q55. Which annotations are required for a modifying JPQL query?

```java
@________
@________
@Query("UPDATE Student s SET s.name = ?1 WHERE s.id = ?2")
int updateName(String name, int id);
```

**Options:**

A) `@Select`, `@Query`

B) `@Modifying`, `@Query`

C) `@Transactional`, `@Select`

D) `@Update`, `@Query`

(Answer: B) @Modifying, @Query)

**Explanation:** `@Modifying` tells Spring Data JPA that the `@Query` performs an update or delete operation.

---

### Q56. What is the output?

```java
@Modifying
@Transactional
@Query("DELETE FROM Student s WHERE s.age < ?1")
int deleteByAge(int age);
```

Assume the database has 5 students, and 2 students have age below 18.

```java
System.out.println(repository.deleteByAge(18));
```

**Options:**

A) `2`

B) `3`

C) `5`

D) `0`

(Answer: A) 2)

**Explanation:** The modifying query returns the number of affected rows, which is 2.

---

## Section E - Transactions, Entity States and Advanced CRUD (Q57-Q60)

### Q57. What is the output?

```java
@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    @Transactional
    public void add() {
        repository.save(new Student(1, "Ram"));
        throw new RuntimeException();
    }
}
```

Assume the exception propagates out of the transactional method and the database transaction rolls back.

**Options:**

A) Student is committed.

B) Student is rolled back.

C) Student is deleted manually.

D) Compilation error.

(Answer: B) Student is rolled back)

**Explanation:** An unchecked `RuntimeException` causes Spring's transaction management to roll back the transaction by default.

---

### Q58. What is the output?

```java
@Transactional
public void addStudent() {
    Student student = new Student(1, "Ram");

    entityManager.persist(student);

    student.setName("Sam");
}
```

Assume the transaction commits successfully.

**Options:**

A) `Ram`

B) `Sam`

C) `null`

D) Compilation error

(Answer: B) Sam)

**Explanation:** The entity is managed, so its modified name is synchronized with the database when the transaction commits.

---

### Q59. What happens?

```java
Student student =
    entityManager.find(Student.class, 1);

entityManager.detach(student);

student.setName("Sam");

entityManager.flush();
```

Assume the student exists and no other managed changes occur.

**Options:**

A) Database name is updated to Sam.

B) Detached entity's name changes in memory, but that change is not automatically synchronized to the database.

C) Student is deleted.

D) Compilation error.

(Answer: B)

**Explanation:** `detach()` removes the entity from the persistence context, so subsequent changes are not automatically tracked.

---

### Q60. What is the output?

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {
}
```

Assume the database contains 3 records.

```java
Page<Student> page =
    repository.findAll(
        PageRequest.of(0, 2)
    );

System.out.println(page.getContent().size());

System.out.println(page.getTotalElements());

System.out.println(page.getTotalPages());
```

**Options:**

A)

```text
2
3
2
```

B)

```text
3
3
1
```

C)

```text
2
2
1
```

D)

```text
3
2
2
```

(Answer: A)

**Explanation:** Page size is 2, total database records are 3, and therefore total pages are 2.

---

## Quick Answer Key

| Questions | Answers |
| --- | --- |
| Q31-Q35 | A, D, A, B, A |
| Q36-Q40 | A, A, A, B, B |
| Q41-Q45 | B, A, B, B, B |
| Q46-Q50 | B, B, B, B, A |
| Q51-Q55 | C, B, B, C, B |
| Q56-Q60 | A, B, B, B, A |

### ChatGPT

# Spring Boot - `@SpringBootApplication` MCQs (Q1-Q50)

## Q1-Q30

**Q1. Which annotation is generally used on the main class of a Spring Boot application?**

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

A) `@SpringApplication`
B) `@SpringBootApplication`
C) `@EnableSpring`
D) `@BootConfiguration`

**Answer: B) `@SpringBootApplication`**

**Explanation:** It is the primary annotation used to configure and bootstrap a Spring Boot application.

---

**Q2. `@SpringBootApplication` is a combination of how many major annotations?**

A) 2
B) 3
C) 4
D) 5

**Answer: B) 3**

**Explanation:** It combines `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`.

---

**Q3. Which three annotations are included in `@SpringBootApplication`?**

A) `@Configuration`, `@Bean`, `@Autowired`
B) `@SpringBootConfiguration`, `@EnableAutoConfiguration`, `@ComponentScan`
C) `@Component`, `@Service`, `@Repository`
D) `@EnableWebMvc`, `@Configuration`, `@Bean`

**Answer: B)**

**Explanation:** These three annotations provide configuration, auto-configuration, and component scanning.

---

**Q4. What is the primary purpose of `@EnableAutoConfiguration`?**

A) Automatically creates database tables
B) Automatically configures beans based on classpath dependencies and application settings
C) Automatically creates Java classes
D) Automatically generates REST APIs

**Answer: B)**

**Explanation:** Spring Boot automatically configures suitable beans based on dependencies and application settings.

---

**Q5. What is the purpose of `@ComponentScan`?**

A) Scans database tables
B) Scans Java packages for Spring-managed components
C) Scans external websites
D) Scans Maven dependencies only

**Answer: B)**

**Explanation:** It searches specified packages for classes annotated with `@Component`, `@Service`, `@Repository`, and other component stereotypes.

---

**Q6. What is the purpose of `@SpringBootConfiguration`?**

A) Marks a class as a source of Spring bean definitions and configuration
B) Enables database connectivity
C) Enables component scanning only
D) Starts the embedded Tomcat server

**Answer: A)**

**Explanation:** It identifies the class as a Spring configuration class and is a specialized form of `@Configuration`.

---

**Q7. Consider the following code:**

```java
@SpringBootApplication
public class Application {
}
```

In which packages does the default component scan occur?

A) Only the `java.lang` package
B) Only the current class
C) The package containing `Application` and its subpackages
D) All packages available in the system

**Answer: C)**

**Explanation:** By default, component scanning starts from the package containing the main application class and includes its subpackages.

---

**Q8. Consider this structure:**

```text
com.example
    Application.java
    controller
        UserController.java
    service
        UserService.java
    repository
        UserRepository.java
```

If `Application.java` is annotated with `@SpringBootApplication`, which classes can be discovered by component scanning?

A) Only `Application.java`
B) Only classes in the controller package
C) Classes in controller, service and repository packages if they have suitable component annotations
D) No other classes

**Answer: C)**

**Explanation:** All three packages are subpackages of `com.example` and are within the default component scan scope.

---

**Q9. What happens if the main application class is placed in `com.example.app`, while the controller is in `com.example.controller`?**

A) Controller is always scanned
B) Controller is outside the default scan scope
C) Application will not compile
D) Spring automatically moves the controller

**Answer: B)**

**Explanation:** `com.example.controller` is not a subpackage of `com.example.app`, so it is outside the default scan scope.

---

**Q10. Which annotation can explicitly specify packages for component scanning?**

A) `@ComponentScan`
B) `@Autowired`
C) `@Bean`
D) `@Primary`

**Answer: A) `@ComponentScan`**

**Explanation:** `@ComponentScan` allows developers to specify the packages Spring should scan.

---

**Q11. What is the output of the following code?**

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(Application.class, args);

        System.out.println(context != null);
    }
}
```

A) `false`
B) `true`
C) Compilation error
D) NullPointerException

**Answer: B) `true`**

**Explanation:** `SpringApplication.run()` returns a configurable application context when the application starts successfully.

---

**Q12. Which method is commonly used to start a Spring Boot application?**

A) `SpringApplication.start()`
B) `SpringApplication.run()`
C) `SpringBoot.initialize()`
D) `ApplicationContext.start()`

**Answer: B) `SpringApplication.run()`**

**Explanation:** The `run()` method bootstraps the Spring Boot application and initializes its application context.

---

**Q13. What does `SpringApplication.run()` return?**

A) `String`
B) `ApplicationContext` / a configurable application context
C) `void`
D) `Class`

**Answer: B)**

**Explanation:** It returns a `ConfigurableApplicationContext`, which provides access to the Spring container.

---

**Q14. Which annotation enables Spring Boot's auto-configuration when used independently of `@SpringBootApplication`?**

A) `@EnableAutoConfiguration`
B) `@EnableComponent`
C) `@EnableBeans`
D) `@EnableSpringBoot`

**Answer: A) `@EnableAutoConfiguration`**

**Explanation:** This annotation enables Spring Boot's automatic configuration independently.

---

**Q15. What happens when `@EnableAutoConfiguration` is used?**

A) Spring Boot configures beans based on conditions, dependencies and application configuration
B) All possible beans are created unconditionally
C) All database tables are deleted
D) All classes become components

**Answer: A)**

**Explanation:** Auto-configuration creates suitable beans conditionally rather than creating every possible bean.

---

**Q16. Consider the following code:**

```java
@Configuration
public class AppConfig {

    @Bean
    public String message() {
        return "Hello Spring";
    }
}
```

What does `@Bean` indicate?

A) The method creates a Spring-managed bean
B) The method creates a database
C) The method starts Tomcat
D) The method enables component scanning

**Answer: A)**

**Explanation:** `@Bean` registers the object returned by the method in the Spring application context.

---

**Q17. Which annotation is a specialized form of `@Configuration` used by Spring Boot?**

A) `@SpringBootConfiguration`
B) `@SpringBootComponent`
C) `@SpringBootBean`
D) `@SpringBootService`

**Answer: A) `@SpringBootConfiguration`**

**Explanation:** `@SpringBootConfiguration` is a Spring Boot-specific specialization of `@Configuration`.

---

**Q18. What happens if `@SpringBootApplication` is removed from the main class without replacing its functionality?**

A) Spring Boot automatically performs all three functions anyway
B) The application may lose component scanning and auto-configuration
C) Java compilation always fails
D) Maven stops working

**Answer: B)**

**Explanation:** Removing it without replacement can prevent automatic configuration and component scanning from being enabled.

---

**Q19. Which annotation can be used to exclude specific auto-configurations?**

A) `@ComponentScan`
B) `@SpringBootApplication(exclude = ...)`
C) `@Autowired(exclude = ...)`
D) `@Bean(exclude = ...)`

**Answer: B)**

**Explanation:** The `exclude` attribute of `@SpringBootApplication` excludes specified auto-configuration classes.

---

**Q20. Consider the following code:**

```java
@SpringBootApplication(
    exclude = DataSourceAutoConfiguration.class
)
public class Application {
}
```

What is the purpose of this code?

A) Disables all Spring beans
B) Excludes DataSource auto-configuration
C) Deletes the database
D) Disables component scanning

**Answer: B)**

**Explanation:** It prevents Spring Boot from applying `DataSourceAutoConfiguration`.

---

**Q21. Which annotation can be used to specify the base package for scanning?**

A) `@ComponentScan(basePackages = "com.example.service")`
B) `@Autowired(basePackages = "com.example.service")`
C) `@Bean(basePackages = "com.example.service")`
D) `@Primary(basePackages = "com.example.service")`

**Answer: A)**

**Explanation:** The `basePackages` attribute specifies which package should be scanned for Spring components.

---

**Q22. Consider the following code:**

```java
@Component
public class UserService {
}

@SpringBootApplication
public class Application {
}
```

Assume both classes are in the same package. What happens?

A) `UserService` can be registered as a Spring bean
B) `UserService` cannot be registered
C) Compilation error occurs
D) `@Component` is ignored

**Answer: A)**

**Explanation:** `@Component` marks `UserService` for component scanning and registration as a Spring bean.

---

**Q23. Which annotation is used to indicate that a class provides Spring MVC REST endpoints?**

A) `@RestController`
B) `@SpringBootApplication`
C) `@EnableAutoConfiguration`
D) `@Bean`

**Answer: A) `@RestController`**

**Explanation:** `@RestController` combines `@Controller` and `@ResponseBody` to return response data directly.

---

**Q24. What is the default embedded web server used by Spring Boot's typical Spring MVC starter?**

A) Jetty
B) Undertow
C) Tomcat
D) GlassFish

**Answer: C) Tomcat**

**Explanation:** `spring-boot-starter-web` uses embedded Tomcat by default.

---

**Q25. Which starter commonly provides the dependencies required for Spring MVC and REST applications?**

A) `spring-boot-starter-data-jpa`
B) `spring-boot-starter-web`
C) `spring-boot-starter-test`
D) `spring-boot-starter-security`

**Answer: B) `spring-boot-starter-web`**

**Explanation:** It provides Spring MVC and the dependencies commonly needed to build REST APIs.

---

**Q26. Consider the following code:**

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

@Service
class PaymentService {
}
```

Assuming both classes are in the same package, what happens?

A) `PaymentService` is detected as a Spring bean
B) `PaymentService` is ignored
C) Compilation error occurs
D) `SpringApplication.run()` returns null

**Answer: A)**

**Explanation:** `@Service` is a component stereotype, so component scanning detects and registers `PaymentService`.

---

**Q27. Which property can be used to change the default embedded server port?**

A) `server.port`
B) `spring.port`
C) `tomcat.server`
D) `application.port`

**Answer: A) `server.port`**

**Explanation:** Setting `server.port=8081` in `application.properties` changes the default server port.

---

**Q28. What does `@SpringBootApplication(scanBasePackages = "com.example")` do?**

A) Configures the database package
B) Sets the base package for component scanning
C) Disables auto-configuration
D) Registers only repository interfaces

**Answer: B)**

**Explanation:** The `scanBasePackages` attribute specifies the base package for component scanning.

---

**Q29. Consider the following code:**

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

@Component
class Demo {
    public Demo() {
        System.out.println("Demo Created");
    }
}
```

Assume the application starts successfully and `Demo` is in the component scan scope. What happens?

A) `Demo Created` is printed when the bean is instantiated
B) Nothing is printed because `@Component` is ignored
C) Compilation error occurs
D) The constructor is never called

**Answer: A)**

**Explanation:** Spring instantiates the discovered `Demo` bean and invokes its constructor.

---

**Q30. Which statement about `@SpringBootApplication` is correct?**

A) It replaces every annotation in Spring Framework
B) It combines configuration, auto-configuration and component scanning
C) It is used only for database configuration
D) It is used only for REST controllers

**Answer: B)**

**Explanation:** It combines `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`.

---

## Q31-Q50

**Q31. What is the output?**

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(App.class, args);

        System.out.println(context.containsBean("demo"));
    }
}

@Component
class Demo {
}
```

Assume `Demo` is in the component scan scope.

A) `false`
B) `true`
C) Compilation error
D) NullPointerException

**Answer: B) `true`**

**Explanation:** Spring detects `Demo` through component scanning and registers it with the default bean name `demo`.

---

**Q32. Which attribute of `@SpringBootApplication` allows excluding multiple auto-configuration classes?**

A) `exclude`
B) `excludeName`
C) Both A and B
D) `disable`

**Answer: C) Both A and B**

**Explanation:** `exclude` accepts class references, while `excludeName` accepts fully qualified class names.

---

**Q33. What is the output?**

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}

@Configuration
class MyConfig {
    @Bean
    public String greeting() {
        return "Hello";
    }
}
```

Assuming `MyConfig` is scanned, what happens?

A) A String bean named `greeting` is registered
B) Compilation error
C) String bean is not registered
D) Application fails because `@Bean` cannot return String

**Answer: A)**

**Explanation:** The `@Bean` method registers its returned String object under the method name `greeting`.

---

**Q34. Which annotation should be used when a class needs to be registered as a Spring bean through component scanning?**

A) `@Autowired`
B) `@Component`
C) `@Bean`
D) `@Value`

**Answer: B) `@Component`**

**Explanation:** `@Component` marks a class so Spring can discover and register it during component scanning.

---

**Q35. Consider the following code:**

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}

@Service
class ServiceA {
}

@Repository
class RepositoryA {
}
```

Assume all classes are in the same package. How many beans are registered from these three classes?

A) 1
B) 2
C) 3
D) 0

**Answer: C) 3**

**Explanation:** The application class, `ServiceA`, and `RepositoryA` are all registered as Spring beans.

---

**Q36. Which annotation is used to enable configuration properties binding in Spring Boot?**

A) `@EnableConfigurationProperties`
B) `@EnableProperties`
C) `@ConfigurationBinding`
D) `@AutowiredProperties`

**Answer: A) `@EnableConfigurationProperties`**

**Explanation:** It enables registration and binding of classes annotated with `@ConfigurationProperties`.

---

**Q37. What is the purpose of `@ConfigurationProperties`?**

A) Maps external configuration properties to Java objects
B) Creates database tables
C) Enables component scanning
D) Creates REST endpoints

**Answer: A)**

**Explanation:** It binds properties from sources such as `application.properties` to fields in a Java class.

---

**Q38. What happens when the following code executes?**

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}
```

A) Only the main method executes
B) Spring application context is created and refreshed
C) Only component scanning occurs
D) Only embedded Tomcat starts without a Spring context

**Answer: B)**

**Explanation:** `SpringApplication.run()` creates and refreshes the Spring application context and performs application startup.

---

**Q39. Which of the following is a valid way to specify multiple component scan packages?**

A)

```java
@ComponentScan(basePackages = {"com.app.service", "com.app.controller"})
```

B)

```java
@ComponentScan(packages = {"com.app.service", "com.app.controller"})
```

C)

```java
@ComponentScan(value = "com.app.service,com.app.controller")
```

D)

```java
@ComponentScan(scan = {"com.app.service", "com.app.controller"})
```

**Answer: A)**

**Explanation:** The `basePackages` attribute accepts an array of package names.

---

**Q40. What is the default behavior of Spring Boot auto-configuration?**

A) Configures beans based on conditions and backs off when certain user-defined beans already exist
B) Always creates every available bean
C) Ignores dependencies
D) Configures only database beans

**Answer: A)**

**Explanation:** Auto-configuration uses conditional annotations and often backs off when an application provides its own matching bean.

---

**Q41. Which annotation is used to mark a class as a Spring MVC controller that returns response data directly, typically as JSON?**

A) `@Controller`
B) `@RestController`
C) `@Service`
D) `@Repository`

**Answer: B) `@RestController`**

**Explanation:** `@RestController` makes handler methods return response data directly instead of resolving view names.

---

**Q42. What is the output?**

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(App.class, args);

        System.out.println(context.getBean(Demo.class).getValue());
    }
}

@Component
class Demo {
    public String getValue() {
        return "SpringBoot";
    }
}
```

A) `null`
B) `Demo`
C) `SpringBoot`
D) Compilation error

**Answer: C) `SpringBoot`**

**Explanation:** Spring retrieves the `Demo` bean from the context and invokes its `getValue()` method.

---

**Q43. Which file is commonly used to configure Spring Boot application properties?**

A) `web.xml`
B) `application.properties`
C) `pom.xml`
D) `beans.xml`

**Answer: B) `application.properties`**

**Explanation:** Spring Boot reads application configuration from `application.properties` or `application.yml` by default.

---

**Q44. What is the correct property to configure the application name?**

A) `spring.application.name`
B) `application.name`
C) `server.application`
D) `spring.server.name`

**Answer: A) `spring.application.name`**

**Explanation:** The `spring.application.name` property specifies the application's logical name.

---

**Q45. What is the purpose of `@ConditionalOnClass` in Spring Boot auto-configuration?**

A) Creates a class dynamically
B) Applies configuration when a specified class is present on the classpath
C) Scans all Java classes
D) Checks whether a database table exists

**Answer: B)**

**Explanation:** It activates a configuration class or bean definition only when the specified class is available on the classpath.

---

**Q46. Which annotation is used to execute a method after the Spring application context has been initialized and the application is ready to service requests?**

A) `@PostConstruct`
B) `@PreDestroy`
C) `@EventListener(ApplicationReadyEvent.class)`
D) `@Bean`

**Answer: C)**

**Explanation:** `@EventListener(ApplicationReadyEvent.class)` runs a method after the application has completed startup and is ready.

---

**Q47. Consider the following code:**

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}

@Component
class A {
}

@Component
class B {
    @Autowired
    A a;
}
```

Assume both classes are scanned. What happens?

A) `A` is injected into `B`
B) `B` is injected into `A`
C) Both beans are ignored
D) Compilation error occurs

**Answer: A)**

**Explanation:** `@Autowired` injects the Spring-managed `A` bean into the `B` bean.

---

**Q48. Which of the following is true about `@SpringBootApplication`?**

A) It can be used only with interfaces
B) It is typically placed on the main configuration class
C) It must be placed on every controller
D) It replaces `@Entity`

**Answer: B)**

**Explanation:** It is typically placed on the main application class, which serves as the primary configuration source.

---

**Q49. What happens if two beans of the same type are available for injection and neither is marked with `@Primary` or selected using `@Qualifier`?**

```java
@Component
class EmailService implements MessageService {
}

@Component
class SmsService implements MessageService {
}

@Component
class Notification {
    @Autowired
    MessageService service;
}
```

A) Spring randomly selects one
B) Spring injects both automatically
C) A `NoUniqueBeanDefinitionException` occurs during dependency resolution
D) Both beans are ignored

**Answer: C)**

**Explanation:** Spring cannot choose between two matching beans, so dependency resolution fails due to ambiguity.

---

**Q50. Which statement about `SpringApplication.run()` is correct?**

A) It creates only a Java object
B) It bootstraps the Spring application, creates the application context and starts the application
C) It only performs component scanning
D) It only starts the database connection

**Answer: B)**

**Explanation:** `SpringApplication.run()` performs the Spring Boot startup process, including context creation, bean initialization, and application startup.

---

**Important exam points to remember**

| Annotation / Method | Main purpose |
| --- | --- |
| `@SpringBootApplication` | Combines three major annotations |
| `@SpringBootConfiguration` | Spring configuration class |
| `@EnableAutoConfiguration` | Conditional automatic configuration |
| `@ComponentScan` | Finds Spring components |
| `@Component` | Registers a class as a bean |
| `@Bean` | Registers the object returned by a method |
| `@ConfigurationProperties` | Binds external properties to Java objects |
| `@EnableConfigurationProperties` | Enables configuration properties binding |
| `@ConditionalOnClass` | Checks classpath presence |
| `SpringApplication.run()` | Starts the Spring Boot application |

**One important correction:** Q35's answer is 3 only if the `App` class itself is included in the count; the two scanned component classes alone contribute 2 beans.

### ChatGPT

# Spring Boot - 30 More MCQs (Q51-Q80)

**Infosys preparation | Code-based and concept-based | Answer followed by one-line explanation**

### Q51. What is the default bean name of the following component?

```java
@Component
class PaymentService {
}
```

A) `PaymentService`
B) `paymentService`
C) `paymentserviceBean`
D) `servicePayment`

**Answer: B) `paymentService`**

**Explanation:** Spring uses the class name with its first character converted to lowercase as the default bean name.

---

### Q52. What happens if `@ComponentScan` is configured with the following code?

```java
@ComponentScan(basePackages = "com.example.service")
@Configuration
class AppConfig {
}
```

A) Only `com.example` is scanned
B) Only `com.example.service` and its subpackages are scanned
C) All Java packages are scanned
D) Component scanning is disabled

**Answer: B)**

**Explanation:** The specified package and its subpackages are scanned for Spring components.

---

### Q53. Which attribute of `@SpringBootApplication` allows specifying the main source class's package for component scanning?

A) `basePackage`
B) `scanBasePackages`
C) `componentPackages`
D) `packageScan`

**Answer: B) `scanBasePackages`**

**Explanation:** `scanBasePackages` specifies the packages that should be scanned for components.

---

### Q54. What is the output?

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(App.class, args);

        System.out.println(context.containsBean("paymentService"));
    }
}

@Component
class PaymentService {
}
```

Assume both classes are in the same package.

A) `false`
B) `true`
C) Compilation error
D) NullPointerException

**Answer: B) `true`**

**Explanation:** Component scanning registers `PaymentService` with the default bean name `paymentService`.

---

### Q55. Which annotation is used to define a class containing bean definitions?

A) `@Component`
B) `@Configuration`
C) `@Autowired`
D) `@Value`

**Answer: B) `@Configuration`**

**Explanation:** `@Configuration` identifies a class that declares Spring bean definitions using `@Bean` methods.

---

### Q56. What is the output?

```java
@Configuration
class AppConfig {

    @Bean
    public String first() {
        return "Java";
    }

    @Bean
    public String second() {
        return "Spring";
    }
}

@SpringBootApplication
public class App {
    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(App.class, args);

        System.out.println(context.containsBean("first"));
        System.out.println(context.containsBean("second"));
    }
}
```

Assume `AppConfig` is scanned.

A)

```text
false
false
```

B)

```text
true
true
```

C)

```text
true
false
```

D)

```text
false
true
```

**Answer: B)**

**Explanation:** Both `@Bean` methods register their returned objects using their respective method names.

---

### Q57. Which annotation is used to provide a default bean when no matching bean already exists?

A) `@ConditionalOnMissingBean`
B) `@ConditionalOnClass`
C) `@Primary`
D) `@Qualifier`

**Answer: A) `@ConditionalOnMissingBean`**

**Explanation:** It allows a bean definition to be created only when a matching bean is not already present.

---

### Q58. What is the purpose of `@ConditionalOnProperty`?

A) Checks whether a Java class exists
B) Activates configuration based on a property value
C) Checks whether a database table exists
D) Enables component scanning

**Answer: B)**

**Explanation:** It conditionally enables configuration or beans depending on whether a specified application property has a particular value.

---

### Q59. What happens when the following code executes?

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(App.class, args);

        context.close();

        System.out.println(context.isActive());
    }
}
```

A) `true`
B) `false`
C) Compilation error
D) NullPointerException

**Answer: B) `false`**

**Explanation:** Calling `close()` closes the application context, making it inactive.

---

### Q60. Which method retrieves a bean by its name from the Spring application context?

A) `context.findBean()`
B) `context.getBean()`
C) `context.createBean()`
D) `context.loadBean()`

**Answer: B) `context.getBean()`**

**Explanation:** `getBean()` retrieves an existing Spring-managed bean by name or type.

---

### Q61. What is the output?

```java
@Component
class Demo {
    public Demo() {
        System.out.println("Constructor");
    }
}

@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}
```

Assume `Demo` is in the component scan scope.

A) Nothing is printed
B) `Constructor`
C) Compilation error
D) `null`

**Answer: B) `Constructor`**

**Explanation:** Spring creates the singleton `Demo` bean during application context initialization and invokes its constructor.

---

### Q62. Which annotation can be used to inject a value from `application.properties`?

A) `@Autowired`
B) `@Value`
C) `@Bean`
D) `@Primary`

**Answer: B) `@Value`**

**Explanation:** `@Value` injects property values into Spring-managed beans.

---

### Q63. What is the output?

Assume `application.properties` contains:

```properties
app.name=Infosys
```

Java code:

```java
@Component
class AppInfo {

    @Value("${app.name}")
    private String name;

    public String getName() {
        return name;
    }
}
```

A) `null`
B) `app.name`
C) `Infosys`
D) Compilation error

**Answer: C) `Infosys`**

**Explanation:** Spring resolves `${app.name}` from the application configuration and injects its value.

---

### Q64. Which annotation is used to identify a service-layer component?

A) `@Controller`
B) `@Service`
C) `@Entity`
D) `@Configuration`

**Answer: B) `@Service`**

**Explanation:** `@Service` marks a class as a service-layer Spring component.

---

### Q65. Which annotation is commonly used to identify a persistence-layer component?

A) `@Repository`
B) `@RestController`
C) `@Configuration`
D) `@Bean`

**Answer: A) `@Repository`**

**Explanation:** `@Repository` marks a data-access component and supports persistence exception translation.

---

### Q66. What is the output?

```java
@Component
class A {
    public String message() {
        return "Hello";
    }
}

@Component
class B {
    @Autowired
    A a;

    public void display() {
        System.out.println(a.message());
    }
}
```

Assume both classes are scanned and `B.display()` is invoked after startup.

A) `null`
B) `Hello`
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: B) `Hello`**

**Explanation:** Spring injects the `A` bean into `B`, allowing it to call `message()`.

---

### Q67. Which annotation is used to select a specific bean when multiple beans of the same type exist?

A) `@Primary`
B) `@Qualifier`
C) Both A and B
D) `@ComponentScan`

**Answer: C) Both A and B**

**Explanation:** `@Qualifier` explicitly selects a bean, while `@Primary` marks the preferred bean during ambiguous injection.

---

### Q68. What is the output?

```java
@Component
@Primary
class EmailService implements MessageService {
}

@Component
class SmsService implements MessageService {
}

@Component
class Notification {

    @Autowired
    MessageService service;

    public void display() {
        System.out.println(service.getClass().getSimpleName());
    }
}
```

Assume both implementations are scanned and `getClass().getSimpleName()` is invoked on the injected bean.

A) `SmsService`
B) `EmailService`
C) `MessageService`
D) NoUniqueBeanDefinitionException

**Answer: B) `EmailService`**

**Explanation:** `@Primary` makes `EmailService` the preferred bean when multiple candidates are available.

---

### Q69. Which annotation is used to prevent a class from being instantiated as a Spring component through component scanning?

A) `@Component`
B) `@Service`
C) `@SpringBootApplication`
D) No component stereotype annotation

**Answer: D) No component stereotype annotation**

**Explanation:** A class without a component stereotype or another bean registration mechanism is not registered through component scanning.

---

### Q70. Which annotation is used to define a bean that should be created only when a particular property is enabled?

A) `@ConditionalOnProperty`
B) `@ConditionalOnClass`
C) `@Autowired`
D) `@Component`

**Answer: A) `@ConditionalOnProperty`**

**Explanation:** It controls bean registration based on configured property values.

---

### Q71. What is the default scope of a Spring bean?

A) Prototype
B) Request
C) Singleton
D) Session

**Answer: C) Singleton**

**Explanation:** Spring creates one bean instance per bean definition per application context by default.

---

### Q72. Which annotation changes a Spring bean's scope to prototype?

A) `@Scope("singleton")`
B) `@Scope("prototype")`
C) `@Prototype`
D) `@Bean("prototype")`

**Answer: B) `@Scope("prototype")`**

**Explanation:** Prototype scope creates a new bean instance whenever the bean is requested from the container.

---

### Q73. What is the output?

```java
@Component
@Scope("prototype")
class Demo {
}

@SpringBootApplication
public class App {
    public static void main(String[] args) {
        ConfigurableApplicationContext context =
            SpringApplication.run(App.class, args);

        Demo d1 = context.getBean(Demo.class);
        Demo d2 = context.getBean(Demo.class);

        System.out.println(d1 == d2);
    }
}
```

A) `true`
B) `false`
C) Compilation error
D) NullPointerException

**Answer: B) `false`**

**Explanation:** Prototype scope creates a new `Demo` object for each `getBean()` request.

---

### Q74. Which annotation is used to execute initialization logic after dependency injection is completed?

A) `@PreDestroy`
B) `@PostConstruct`
C) `@Autowired`
D) `@Bean`

**Answer: B) `@PostConstruct`**

**Explanation:** `@PostConstruct` marks a method that runs after bean construction and dependency injection.

---

### Q75. Which annotation is used to execute cleanup logic before a Spring-managed bean is destroyed?

A) `@PostConstruct`
B) `@PreDestroy`
C) `@Component`
D) `@Primary`

**Answer: B) `@PreDestroy`**

**Explanation:** `@PreDestroy` marks a cleanup method invoked before the bean is destroyed during context shutdown.

---

### Q76. What is the purpose of `@SpringBootTest`?

A) Starts only a Java main method
B) Loads the Spring application context for integration testing
C) Creates database tables automatically in every test
D) Enables component scanning only

**Answer: B)**

**Explanation:** `@SpringBootTest` loads the Spring Boot application context for integration testing.

---

### Q77. Which annotation is used to run a Spring Boot application as a non-web application?

A) `@SpringBootApplication(type = NONE)`
B) `SpringApplication.setWebApplicationType(WebApplicationType.NONE)`
C) `@EnableNonWeb`
D) `@DisableWeb`

**Answer: B)**

**Explanation:** `setWebApplicationType(WebApplicationType.NONE)` configures the application to run without a web environment.

---

### Q78. What happens if the `server.port` property is set to `9090`?

```properties
server.port=9090
```

A) Application runs on port 8080
B) Application runs on port 9090
C) Database runs on port 9090
D) Component scanning uses port 9090

**Answer: B) Application runs on port 9090**

**Explanation:** `server.port` configures the port on which the embedded web server listens.

---

### Q79. Which of the following statements about `@SpringBootApplication` is correct?

A) It automatically creates all database tables
B) It automatically configures every possible Spring bean
C) It enables component scanning, configuration and auto-configuration
D) It replaces all dependency injection annotations

**Answer: C)**

**Explanation:** It combines three major annotations to simplify Spring Boot application configuration.

---

### Q80. What happens if a required bean dependency cannot be found during application startup?

```java
@Component
class Notification {

    @Autowired
    PaymentService paymentService;
}
```

Assume no `PaymentService` bean exists.

A) Spring injects `null` automatically
B) Spring creates the class automatically
C) Application context initialization fails with a dependency-resolution exception
D) Application starts normally

**Answer: C)**

**Explanation:** Required `@Autowired` dependencies must be satisfied, otherwise Spring generally throws `NoSuchBeanDefinitionException` during context initialization.

---

**Important:** For exam preparation, remember these distinctions:

| Concept | Key point |
| --- | --- |
| `@Component` | Generic Spring bean |
| `@Service` | Service-layer bean |
| `@Repository` | Data-access bean |
| `@Controller` | MVC controller |
| `@RestController` | REST controller |
| `@Bean` | Registers method's returned object |
| `@Primary` | Preferred bean |
| `@Qualifier` | Selects a specific bean |
| Singleton | One instance per bean definition per context |
| Prototype | New instance for each container request |
| `@PostConstruct` | Initialization callback |
| `@PreDestroy` | Destruction callback |

### ChatGPT

# Spring Boot REST API - 50 Code-Based MCQs (Q1-Q50)

**Infosys preparation | REST API | Controller + Service Layer + CRUD Operations**

Topics covered:

- `@RestController`
- `@RequestMapping`
- `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`
- `@RequestParam`
- `@PathVariable`
- `@RequestBody`
- `ResponseEntity`
- HTTP status codes
- Service-layer methods
- CRUD operations
- Dependency injection
- Code output and exception-based questions

---

## Section 1: REST API annotations and mappings

### Q1. What is the output of the following REST API when `/hello` is accessed?

```java
@RestController
class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello Spring Boot";
    }
}
```

A) Returns a JSP page
B) Returns `Hello Spring Boot` as the response body
C) Compilation error
D) Returns JSON null

**Answer: B) Returns `Hello Spring Boot` as the response body**

**Explanation:** `@RestController` combines `@Controller` and `@ResponseBody`, so the returned String becomes the HTTP response body.

---

### Q2. Which annotation is used to define a REST controller in Spring Boot?

A) `@Controller`
B) `@RestController`
C) `@Service`
D) `@Repository`

**Answer: B) `@RestController`**

**Explanation:** It identifies a controller whose handler methods return response data directly.

---

### Q3. What is the output when the client accesses `/users`?

```java
@RestController
@RequestMapping("/users")
class UserController {

    @GetMapping
    public String getUsers() {
        return "All Users";
    }
}
```

A) 404 Not Found
B) `All Users`
C) `users`
D) Compilation error

**Answer: B) `All Users`**

**Explanation:** Class-level `@RequestMapping("/users")` combines with method-level `@GetMapping` to form `/users`.

---

### Q4. Which HTTP method is commonly used to retrieve resources?

A) POST
B) PUT
C) GET
D) DELETE

**Answer: C) GET**

**Explanation:** GET is used to retrieve resources without modifying server-side data.

---

### Q5. What is the output?

```java
@RestController
class DemoController {

    @GetMapping("/message")
    public String show() {
        return "Spring";
    }

    @PostMapping("/message")
    public String create() {
        return "Created";
    }
}
```

A) Both methods execute for every request
B) GET `/message` returns `Spring`; POST `/message` returns `Created`
C) Both return `Created`
D) Compilation error

**Answer: B)**

**Explanation:** Spring selects the handler method based on both the URL and HTTP request method.

---

### Q6. Which annotation is used to map an HTTP PUT request?

A) `@GetMapping`
B) `@PostMapping`
C) `@PutMapping`
D) `@DeleteMapping`

**Answer: C) `@PutMapping`**

**Explanation:** `@PutMapping` maps HTTP PUT requests, commonly used for updating resources.

---

### Q7. What is the output?

```java
@RestController
@RequestMapping("/products")
class ProductController {

    @GetMapping("/{id}")
    public String getProduct() {
        return "Product";
    }
}
```

What happens when `/products/10` is accessed?

A) Returns `Product`
B) 404 Not Found
C) Compilation error
D) NullPointerException

**Answer: A) Returns `Product`**

**Explanation:** The URL matches the `{id}` path pattern even though the method does not need to read the path variable.

---

### Q8. Which annotation is used to map HTTP DELETE requests?

A) `@RemoveMapping`
B) `@DeleteMapping`
C) `@DropMapping`
D) `@PostMapping`

**Answer: B) `@DeleteMapping`**

**Explanation:** `@DeleteMapping` maps HTTP DELETE requests, commonly used to delete resources.

---

### Q9. What is the output?

```java
@RestController
class TestController {

    @RequestMapping(value = "/test", method = RequestMethod.GET)
    public String test() {
        return "Success";
    }
}
```

A) Compilation error
B) `Success`
C) 405 Method Not Allowed
D) 404 Not Found

**Answer: B) `Success`**

**Explanation:** `@RequestMapping` with `RequestMethod.GET` maps GET requests to `/test`.

---

### Q10. Which annotation can be used to define a common URL prefix for all methods in a controller?

A) `@RequestBody`
B) `@RequestParam`
C) `@RequestMapping`
D) `@Autowired`

**Answer: C) `@RequestMapping`**

**Explanation:** Class-level `@RequestMapping` defines a common base URL for controller methods.

---

## Section 2: @PathVariable

### Q11. What is the output when `/users/101` is accessed?

```java
@RestController
class UserController {

    @GetMapping("/users/{id}")
    public String getUser(@PathVariable int id) {
        return "User ID: " + id;
    }
}
```

A) `User ID: id`
B) `User ID: 101`
C) `User ID: null`
D) Compilation error

**Answer: B) `User ID: 101`**

**Explanation:** `@PathVariable` extracts the value of `{id}` from the URL and assigns it to the method parameter.

---

### Q12. Which annotation is used to extract values from the URL path?

A) `@RequestParam`
B) `@RequestBody`
C) `@PathVariable`
D) `@ResponseBody`

**Answer: C) `@PathVariable`**

**Explanation:** It binds a method parameter to a variable in the URI template.

---

### Q13. What is the output?

```java
@RestController
class EmployeeController {

    @GetMapping("/employees/{id}/department/{dept}")
    public String getDetails(
        @PathVariable int id,
        @PathVariable String dept) {

        return id + " " + dept;
    }
}
```

URL:

```text
/employees/10/department/IT
```

A) `10 IT`
B) `id dept`
C) `10 department`
D) Compilation error

**Answer: A) `10 IT`**

**Explanation:** Both path variables are extracted from their corresponding URL segments.

---

### Q14. What happens when the following endpoint is accessed using `/student/20`?

```java
@GetMapping("/student/{id}")
public String getStudent(@PathVariable("id") int studentId) {
    return "ID: " + studentId;
}
```

A) `ID: 20`
B) `ID: null`
C) 404 Not Found
D) Compilation error

**Answer: A) `ID: 20`**

**Explanation:** `@PathVariable("id")` explicitly maps the URL variable `id` to the Java parameter `studentId`.

---

### Q15. What happens if the required path variable is missing?

```java
@GetMapping("/users/{id}")
public String getUser(@PathVariable int id) {
    return "User " + id;
}
```

Request URL:

```text
/users
```

A) Returns `User 0`
B) Returns `User null`
C) The endpoint does not match and typically returns 404
D) Returns an empty String

**Answer: C)**

**Explanation:** The URL does not match the required `/users/{id}` mapping.

---

### Q16. What is the output?

```java
@GetMapping("/orders/{id}")
public String getOrder(@PathVariable String id) {
    return id.toUpperCase();
}
```

URL:

```text
/orders/ord101
```

A) `ord101`
B) `ORD101`
C) `Order101`
D) Compilation error

**Answer: B) `ORD101`**

**Explanation:** The path variable is received as a String and converted to uppercase.

---

### Q17. What happens when `/products/abc` is accessed?

```java
@GetMapping("/products/{id}")
public String getProduct(@PathVariable int id) {
    return "Product " + id;
}
```

A) Returns `Product abc`
B) Returns `Product 0`
C) Type conversion fails and typically results in HTTP 400
D) Returns null

**Answer: C)**

**Explanation:** Spring cannot convert the String path segment `abc` into an integer.

---

### Q18. Which of the following correctly maps a URL path variable?

A)

```java
@GetMapping("/users/{id}")
public String get(@RequestParam int id) {
    return "User";
}
```

B)

```java
@GetMapping("/users/{id}")
public String get(@PathVariable int id) {
    return "User";
}
```

C)

```java
@GetMapping("/users")
public String get(@RequestBody int id) {
    return "User";
}
```

D)

```java
@GetMapping("/users")
public String get(@Autowired int id) {
    return "User";
}
```

**Answer: B)**

**Explanation:** `@PathVariable` binds the `{id}` placeholder in the URL to the method parameter.

---

## Section 3: @RequestParam

### Q19. What is the output when `/search?name=Ram` is accessed?

```java
@GetMapping("/search")
public String search(@RequestParam String name) {
    return "Searching " + name;
}
```

A) `Searching name`
B) `Searching Ram`
C) `Searching null`
D) Compilation error

**Answer: B) `Searching Ram`**

**Explanation:** `@RequestParam` extracts query parameter values from the request URL.

---

### Q20. Which annotation is used to read query parameters from a URL?

A) `@PathVariable`
B) `@RequestBody`
C) `@RequestParam`
D) `@ResponseBody`

**Answer: C) `@RequestParam`**

**Explanation:** It binds query parameters or form parameters to controller method arguments.

---

### Q21. What is the output?

```java
@GetMapping("/filter")
public String filter(
    @RequestParam String category,
    @RequestParam int price) {

    return category + " " + price;
}
```

URL:

```text
/filter?category=Mobile&price=20000
```

A) `Mobile 20000`
B) `category price`
C) `Mobile null`
D) Compilation error

**Answer: A) `Mobile 20000`**

**Explanation:** Spring extracts both query parameters and converts the price String into an integer.

---

### Q22. What happens when the required request parameter is missing?

```java
@GetMapping("/users")
public String getUser(@RequestParam String name) {
    return name;
}
```

Request:

```text
/users
```

A) Returns null
B) Returns empty String
C) Typically returns HTTP 400 Bad Request
D) Returns HTTP 200

**Answer: C)**

**Explanation:** `@RequestParam` has `required=true` by default, so a missing parameter causes a binding error.

---

### Q23. What is the output?

```java
@GetMapping("/users")
public String getUser(
    @RequestParam(required = false) String name) {

    return String.valueOf(name);
}
```

Request:

```text
/users
```

A) `null`
B) Empty String
C) Compilation error
D) HTTP 400

**Answer: A) `null`**

**Explanation:** When `required=false`, the missing parameter is optional and its reference-type value defaults to null.

---

### Q24. What is the output?

```java
@GetMapping("/products")
public String getProducts(
    @RequestParam(defaultValue = "10") int limit) {

    return "Limit: " + limit;
}
```

Request:

```text
/products
```

A) `Limit: 0`
B) `Limit: null`
C) `Limit: 10`
D) HTTP 400

**Answer: C) `Limit: 10`**

**Explanation:** `defaultValue` supplies 10 when the request parameter is missing or empty.

---

### Q25. What is the output?

```java
@GetMapping("/calculate")
public int calculate(
    @RequestParam int a,
    @RequestParam int b) {

    return a + b;
}
```

URL:

```text
/calculate?a=10&b=20
```

A) 10
B) 20
C) 30
D) 1020

**Answer: C) 30**

**Explanation:** Spring converts both query parameter values to integers and the method returns their sum.

---

### Q26. Which code correctly maps a query parameter named `username` to a Java variable named `name`?

A)

```java
@RequestParam("username") String name
```

B)

```java
@PathVariable("username") String name
```

C)

```java
@RequestBody("username") String name
```

D)

```java
@Autowired("username") String name
```

**Answer: A)**

**Explanation:** The annotation's `value` attribute explicitly maps the query parameter name to the Java variable.

---

### Q27. What is the output?

```java
@GetMapping("/greet")
public String greet(
    @RequestParam(name = "user", defaultValue = "Guest") String name) {

    return "Hello " + name;
}
```

URL:

```text
/greet?user=Kumar
```

A) `Hello Guest`
B) `Hello Kumar`
C) `Hello user`
D) HTTP 400

**Answer: B) `Hello Kumar`**

**Explanation:** The supplied `user` query parameter overrides the default value `Guest`.

---

## Section 4: @RequestBody and JSON handling

### Q28. What is the purpose of `@RequestBody`?

A) Reads URL path variables
B) Reads query parameters
C) Converts the HTTP request body into a Java object
D) Sends HTTP status codes

**Answer: C)**

**Explanation:** `@RequestBody` uses an HTTP message converter, commonly Jackson, to deserialize JSON into a Java object.

---

### Q29. What is the output when this JSON is sent in a POST request?

```json
{
  "id": 101,
  "name": "Arun"
}
```

Java code:

```java
class User {
    private int id;
    private String name;

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}

@PostMapping("/users")
public String create(@RequestBody User user) {
    return user.getName();
}
```

A) `101`
B) `Arun`
C) `null`
D) Compilation error

**Answer: B) `Arun`**

**Explanation:** Spring converts the JSON request body into a `User` object and populates its properties.

---

### Q30. Which HTTP header is commonly used when sending JSON data to a REST API?

A) `Content-Type: text/html`
B) `Content-Type: application/json`
C) `Content-Type: image/png`
D) `Content-Type: application/xml`

**Answer: B) `Content-Type: application/json`**

**Explanation:** It tells the server that the request body contains JSON data.

---

### Q31. What happens if `@RequestBody` is omitted in the following code?

```java
@PostMapping("/users")
public String create(User user) {
    return user.getName();
}
```

Assume the client sends a JSON request body.

A) JSON is automatically guaranteed to be mapped to `User`
B) `User` is not automatically populated from the JSON body by this signature
C) Compilation error
D) Application always returns 404

**Answer: B)**

**Explanation:** Without `@RequestBody`, Spring MVC does not use the request-body JSON message converter to bind the body to `User`.

---

### Q32. What is the output?

```java
class Product {
    private String name;
    private int price;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getPrice() {
        return price;
    }

    public void setPrice(int price) {
        this.price = price;
    }
}

@PostMapping("/products")
public String create(@RequestBody Product product) {
    return product.getName() + " " + product.getPrice();
}
```

JSON request:

```json
{
  "name": "Laptop",
  "price": 50000
}
```

A) `Laptop 50000`
B) `Product 50000`
C) `null 0`
D) Compilation error

**Answer: A) `Laptop 50000`**

**Explanation:** Jackson maps the JSON properties to the corresponding Java bean properties.

---

### Q33. What happens if an invalid JSON body is sent to an endpoint expecting a Java object using `@RequestBody`?

A) Spring silently ignores invalid JSON
B) The request typically results in HTTP 400 Bad Request
C) The request always results in HTTP 200
D) Spring creates an empty object automatically

**Answer: B)**

**Explanation:** Invalid JSON generally causes an HTTP message conversion error, which Spring MVC reports as HTTP 400.

---

## Section 5: ResponseEntity and HTTP status codes

### Q34. What is the purpose of `ResponseEntity`?

A) Only stores database records
B) Represents the complete HTTP response, including body, headers and status code
C) Only receives JSON requests
D) Replaces the service layer

**Answer: B)**

**Explanation:** `ResponseEntity` gives control over the HTTP response body, headers, and status code.

---

### Q35. What is the output?

```java
@GetMapping("/hello")
public ResponseEntity<String> hello() {
    return ResponseEntity.ok("Hello");
}
```

A) HTTP 201 with `Hello`
B) HTTP 200 with `Hello`
C) HTTP 404 with `Hello`
D) HTTP 500 with `Hello`

**Answer: B)**

**Explanation:** `ResponseEntity.ok()` creates an HTTP 200 OK response with the supplied body.

---

### Q36. Which HTTP status code indicates successful resource creation?

A) 200
B) 201
C) 400
D) 404

**Answer: B) 201 Created**

**Explanation:** HTTP 201 indicates that the server successfully created a resource.

---

### Q37. What is the output?

```java
@PostMapping("/users")
public ResponseEntity<String> createUser() {
    return ResponseEntity.status(HttpStatus.CREATED)
                         .body("User Created");
}
```

A) HTTP 200
B) HTTP 201
C) HTTP 404
D) HTTP 500

**Answer: B) HTTP 201**

**Explanation:** `HttpStatus.CREATED` sets the response status to 201.

---

### Q38. What is the output?

```java
@GetMapping("/users/{id}")
public ResponseEntity<String> getUser(
    @PathVariable int id) {

    if (id == 1) {
        return ResponseEntity.ok("User Found");
    }

    return ResponseEntity.notFound().build();
}
```

What happens when `/users/2` is accessed?

A) HTTP 200 with `User Found`
B) HTTP 201
C) HTTP 404 with an empty response body
D) HTTP 400

**Answer: C)**

**Explanation:** Since the ID is not 1, `notFound().build()` returns HTTP 404 without a body.

---

### Q39. Which method creates a `ResponseEntity` with HTTP 400 status?

A) `ResponseEntity.ok()`
B) `ResponseEntity.created()`
C) `ResponseEntity.badRequest()`
D) `ResponseEntity.notFound()`

**Answer: C) `ResponseEntity.badRequest()`**

**Explanation:** `badRequest()` creates a response builder with HTTP 400 Bad Request status.

---

### Q40. What is the output?

```java
@GetMapping("/test")
public ResponseEntity<String> test() {
    return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body("Error");
}
```

A) HTTP 200 with `Error`
B) HTTP 400 with `Error`
C) HTTP 500 with `Error`
D) HTTP 404 with `Error`

**Answer: C)**

**Explanation:** `HttpStatus.INTERNAL_SERVER_ERROR` represents HTTP status code 500.

---

## Section 6: CRUD operations with controller and service layers

Consider the following model for Q41-Q50:

```java
public class Employee {

    private int id;
    private String name;
    private double salary;

    public Employee() {
    }

    public Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public double getSalary() {
        return salary;
    }

    public void setSalary(double salary) {
        this.salary = salary;
    }
}
```

### Q41. Which method correctly implements a service-layer operation to retrieve all employees?

A)

```java
public List<Employee> getAllEmployees() {
    return employeeRepository.findAll();
}
```

B)

```java
public void getAllEmployees() {
    return employeeRepository.findAll();
}
```

C)

```java
public Employee getAllEmployees() {
    return employeeRepository.findAll();
}
```

D)

```java
public String getAllEmployees() {
    return employeeRepository.deleteAll();
}
```

**Answer: A)**

**Explanation:** `findAll()` returns a list of employees, so the service method should return `List<Employee>`.

---

### Q42. What is the output?

```java
@RestController
@RequestMapping("/employees")
class EmployeeController {

    @GetMapping("/{id}")
    public String getEmployee(@PathVariable int id) {
        return "Employee ID: " + id;
    }
}
```

URL:

```text
/employees/105
```

A) `Employee ID: 105`
B) `Employee ID: id`
C) `null`
D) HTTP 404

**Answer: A) `Employee ID: 105`**

**Explanation:** The controller extracts 105 from the URL and passes it to the method.

---

### Q43. Which code correctly implements the POST operation in a REST controller?

A)

```java
@GetMapping("/employees")
public Employee add(@RequestBody Employee employee) {
    return employeeService.save(employee);
}
```

B)

```java
@PostMapping("/employees")
public Employee add(@RequestBody Employee employee) {
    return employeeService.save(employee);
}
```

C)

```java
@DeleteMapping("/employees")
public Employee add(@PathVariable Employee employee) {
    return employeeService.save(employee);
}
```

D)

```java
@PutMapping("/employees")
public void add() {
    employeeService.findAll();
}
```

**Answer: B)**

**Explanation:** POST is commonly used to create resources, and `@RequestBody` receives the employee JSON.

---

### Q44. What is the output?

```java
@Service
class EmployeeService {

    public Employee getEmployee() {
        return new Employee(1, "Arun", 30000);
    }
}

@RestController
class EmployeeController {

    @Autowired
    EmployeeService service;

    @GetMapping("/employee")
    public Employee get() {
        return service.getEmployee();
    }
}
```

What response body is returned?

A) `null`
B) JSON representation of the Employee with ID 1, name Arun and salary 30000
C) `EmployeeService`
D) Compilation error

**Answer: B)**

**Explanation:** Spring serializes the returned Employee object into JSON through its HTTP message converter.

---

### Q45. Which method is appropriate for updating an existing employee using a PUT request?

A)

```java
@PutMapping("/employees/{id}")
public Employee update(
    @PathVariable int id,
    @RequestBody Employee employee) {

    return employeeService.updateEmployee(id, employee);
}
```

B)

```java
@GetMapping("/employees/{id}")
public Employee update(@PathVariable int id) {
    return employeeService.updateEmployee(id, null);
}
```

C)

```java
@DeleteMapping("/employees/{id}")
public Employee update(@PathVariable int id) {
    return employeeService.updateEmployee(id, null);
}
```

D)

```java
@PostMapping("/employees/{id}")
public Employee update(@PathVariable int id) {
    return employeeService.findById(id);
}
```

**Answer: A)**

**Explanation:** PUT uses the employee ID from the URL and updated employee data from the JSON request body.

---

### Q46. What is the output?

```java
@Service
class EmployeeService {

    public String deleteEmployee(int id) {
        return "Employee " + id + " Deleted";
    }
}

@RestController
class EmployeeController {

    @Autowired
    EmployeeService service;

    @DeleteMapping("/employees/{id}")
    public String delete(@PathVariable int id) {
        return service.deleteEmployee(id);
    }
}
```

URL:

```text
DELETE /employees/10
```

A) `Employee 10 Deleted`
B) `Employee Deleted`
C) `null`
D) HTTP 404

**Answer: A)**

**Explanation:** The controller passes ID 10 to the service method, which constructs and returns the message.

---

### Q47. What is the output?

```java
@Service
class EmployeeService {

    public Employee update(Employee employee) {
        employee.setName("Updated");
        return employee;
    }
}

@RestController
class EmployeeController {

    @Autowired
    EmployeeService service;

    @PutMapping("/employees")
    public Employee update(@RequestBody Employee employee) {
        return service.update(employee);
    }
}
```

JSON request:

```json
{
  "id": 1,
  "name": "Arun",
  "salary": 30000
}
```

What is the employee name in the response?

A) `Arun`
B) `Updated`
C) `null`
D) Compilation error

**Answer: B) `Updated`**

**Explanation:** The service modifies the employee object's name before returning it.

---

### Q48. What is the purpose of the service layer in a Spring Boot REST application?

A) Handles only HTTP requests
B) Contains business logic and communicates with the repository layer
C) Replaces the controller
D) Only creates HTML pages

**Answer: B)**

**Explanation:** The service layer separates business logic from the controller and coordinates repository operations.

---

### Q49. What happens if `@Autowired` is missing from the following field?

```java
@RestController
class EmployeeController {

    EmployeeService service;

    @GetMapping("/employees")
    public List<Employee> getAll() {
        return service.getAllEmployees();
    }
}
```

Assume no constructor or setter injection is configured.

A) Spring automatically injects the service
B) `service` remains null and calling the method causes NullPointerException
C) Compilation error
D) Spring creates a new service object automatically

**Answer: B)**

**Explanation:** Without dependency injection, the service field is not initialized and remains null.

---

### Q50. Which is the correct flow for a typical layered Spring Boot REST API?

A) Repository → Controller → Service → Client
B) Client → Repository → Controller → Service
C) Client → Controller → Service → Repository → Database
D) Client → Database → Controller → Repository

**Answer: C)**

**Explanation:** The controller receives HTTP requests, the service executes business logic, and the repository communicates with the database.

---

## Quick revision - REST API annotations and HTTP methods

| Annotation | Purpose |
| --- | --- |
| `@RestController` | Defines REST controller |
| `@RequestMapping` | Defines common URL mapping |
| `@GetMapping` | Retrieves data |
| `@PostMapping` | Creates data |
| `@PutMapping` | Updates data |
| `@DeleteMapping` | Deletes data |
| `@PathVariable` | Reads URL path values |
| `@RequestParam` | Reads query parameters |
| `@RequestBody` | Reads JSON request body |
| `ResponseEntity` | Controls HTTP response body, headers and status |
| `@Service` | Defines service-layer bean |
| `@Autowired` | Injects dependencies |

### Important HTTP status codes

| Status | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 500 | Internal Server Error |

### Remember these URL differences

| Request | Example | Annotation |
| --- | --- | --- |
| Path variable | `/employees/10` | `@PathVariable` |
| Query parameter | `/employees?id=10` | `@RequestParam` |
| JSON body | `{"id":10,"name":"Arun"}` | `@RequestBody` |

**Exam tip:** In code-based questions, carefully identify whether the input comes from the URL path, query string, or JSON body. This is one of the most important distinctions in REST API MCQs.

### ChatGPT

# Spring Boot REST API - 20 More MCQs (Q51-Q70)

**Infosys preparation | Advanced code-based questions | Controller + Service + CRUD + ResponseEntity**

### Q51. What is the output?

```java
@RestController
@RequestMapping("/students")
class StudentController {

    @GetMapping
    public String get(
        @RequestParam(defaultValue = "1") int page,
        @RequestParam(defaultValue = "5") int size) {

        return page + " " + size;
    }
}
```

URL: `/students?page=3`

A) `1 5`
B) `3 5`
C) `3 0`
D) HTTP 400

**Answer: B) `3 5`**

**Explanation:** The supplied `page` overrides its default, while the missing `size` uses the default value 5.

---

### Q52. What is the output?

```java
@GetMapping("/employees/{id}")
public String getEmployee(
    @PathVariable("id") int employeeId,
    @RequestParam String department) {

    return employeeId + " " + department;
}
```

URL: `/employees/101?department=IT`

A) `101 IT`
B) `id department`
C) `101 null`
D) Compilation error

**Answer: A) `101 IT`**

**Explanation:** `@PathVariable` extracts 101 from the URL path, and `@RequestParam` extracts IT from the query string.

---

### Q53. What happens when this endpoint receives a POST request?

```java
@PostMapping("/users")
public ResponseEntity<String> createUser(
    @RequestBody String name) {

    return ResponseEntity.status(201).body(name);
}
```

Request body:

```json
"Arun"
```

A) HTTP 200 with `Arun`
B) HTTP 201 with `Arun`
C) HTTP 400
D) HTTP 500

**Answer: B) HTTP 201 with `Arun`**

**Explanation:** `status(201)` sets the HTTP response status to Created and `body(name)` supplies the response body.

---

### Q54. Which code correctly returns HTTP 204 after successfully deleting an employee?

A)

```java
return ResponseEntity.ok().build();
```

B)

```java
return ResponseEntity.noContent().build();
```

C)

```java
return ResponseEntity.notFound().build();
```

D)

```java
return ResponseEntity.created(null).build();
```

**Answer: B)**

**Explanation:** `noContent().build()` creates an HTTP 204 response without a response body.

---

### Q55. What is the output?

```java
@RestController
class EmployeeController {

    @GetMapping("/employees")
    public ResponseEntity<List<String>> getEmployees() {

        List<String> employees =
            Arrays.asList("Arun", "Kumar");

        return ResponseEntity.ok(employees);
    }
}
```

A) HTTP 200 with a JSON array containing Arun and Kumar
B) HTTP 201 with an empty body
C) HTTP 404
D) Compilation error

**Answer: A)**

**Explanation:** `ResponseEntity.ok()` returns HTTP 200 and Spring serializes the list into a JSON array.

---

### Q56. What happens when `/employees?id=abc` is accessed?

```java
@GetMapping("/employees")
public String getEmployee(@RequestParam int id) {
    return "ID: " + id;
}
```

A) `ID: abc`
B) `ID: 0`
C) HTTP 400 Bad Request
D) HTTP 404 Not Found

**Answer: C) HTTP 400 Bad Request**

**Explanation:** Spring cannot convert the query parameter value `abc` into an integer.

---

### Q57. What is the output?

```java
@RestController
class EmployeeController {

    @GetMapping("/employees/{id}")
    public ResponseEntity<String> get(@PathVariable int id) {

        if (id > 0) {
            return ResponseEntity.ok("Valid");
        }

        return ResponseEntity.badRequest().body("Invalid");
    }
}
```

What happens when `/employees/0` is accessed?

A) HTTP 200 with `Valid`
B) HTTP 400 with `Invalid`
C) HTTP 404
D) HTTP 500

**Answer: B)**

**Explanation:** Since ID is not greater than zero, the method returns `badRequest()` with the body `Invalid`.

---

### Q58. What is the purpose of `@RequestMapping` with `produces`?

```java
@GetMapping(value = "/users", produces = "application/json")
public List<String> getUsers() {
    return Arrays.asList("Arun", "Ram");
}
```

A) Defines the request body format
B) Defines the response media type
C) Defines the URL path variable
D) Defines the HTTP status code

**Answer: B) Defines the response media type**

**Explanation:** `produces` specifies the media type that the endpoint can return, here JSON.

---

### Q59. What is the purpose of `consumes` in a request mapping?

```java
@PostMapping(value = "/users", consumes = "application/json")
public String create(@RequestBody User user) {
    return "Created";
}
```

A) Specifies the accepted request content type
B) Specifies the response status code
C) Specifies the URL path
D) Specifies the database table

**Answer: A)**

**Explanation:** `consumes` specifies the media type that the endpoint accepts in the request body.

---

### Q60. What happens when the following endpoint receives a request?

```java
@PostMapping("/users")
public String create(@RequestBody User user) {
    return user.getName();
}
```

The client sends:

```http
Content-Type: text/plain
```

with a plain-text body.

A) Always returns the user's name
B) Request body is automatically converted from any format
C) Typically results in HTTP 415 Unsupported Media Type
D) Returns HTTP 201 automatically

**Answer: C)**

**Explanation:** Spring may reject the request because no suitable message converter is available for the supplied content type and target type.

---

### Q61. What is the output?

```java
@Service
class UserService {

    public String getName(int id) {
        return id == 1 ? "Arun" : "Not Found";
    }
}

@RestController
class UserController {

    @Autowired
    UserService service;

    @GetMapping("/users/{id}")
    public String get(@PathVariable int id) {
        return service.getName(id);
    }
}
```

URL: `/users/2`

A) `Arun`
B) `Not Found`
C) `null`
D) HTTP 404 automatically

**Answer: B) `Not Found`**

**Explanation:** The service returns the String `Not Found` for ID 2, but this alone does not produce an HTTP 404 status.

---

### Q62. Which code correctly returns HTTP 404 when an employee does not exist?

A)

```java
return ResponseEntity.ok(null);
```

B)

```java
return ResponseEntity.notFound().build();
```

C)

```java
return ResponseEntity.created(null).build();
```

D)

```java
return ResponseEntity.noContent().build();
```

**Answer: B)**

**Explanation:** `notFound().build()` returns HTTP 404 Not Found.

---

### Q63. What is the output?

```java
@Service
class EmployeeService {

    public Employee getEmployee(int id) {
        if (id == 10) {
            return new Employee(10, "Ram", 30000);
        }
        return null;
    }
}

@RestController
class EmployeeController {

    @Autowired
    EmployeeService service;

    @GetMapping("/employees/{id}")
    public ResponseEntity<Employee> get(
        @PathVariable int id) {

        Employee employee = service.getEmployee(id);

        if (employee == null) {
            return ResponseEntity.notFound().build();
        }

        return ResponseEntity.ok(employee);
    }
}
```

What happens when `/employees/20` is accessed?

A) HTTP 200 with null
B) HTTP 404
C) HTTP 201
D) HTTP 500

**Answer: B) HTTP 404**

**Explanation:** The service returns null for ID 20, so the controller explicitly returns a 404 response.

---

### Q64. What is the output?

```java
@Service
class StudentService {

    public String update(String name) {
        return name.toUpperCase();
    }
}

@RestController
class StudentController {

    @Autowired
    StudentService service;

    @PutMapping("/students")
    public String update(@RequestBody String name) {
        return service.update(name);
    }
}
```

Request body:

```json
"arun"
```

A) `arun`
B) `ARUN`
C) `null`
D) HTTP 400

**Answer: B) `ARUN`**

**Explanation:** The controller passes the request body to the service, which converts it to uppercase.

---

### Q65. Which code correctly implements a DELETE operation using a service layer and `ResponseEntity`?

A)

```java
@DeleteMapping("/employees/{id}")
public ResponseEntity<Void> delete(@PathVariable int id) {
    employeeService.deleteEmployee(id);
    return ResponseEntity.noContent().build();
}
```

B)

```java
@GetMapping("/employees/{id}")
public ResponseEntity<Void> delete(@PathVariable int id) {
    employeeService.deleteEmployee(id);
    return ResponseEntity.noContent().build();
}
```

C)

```java
@PostMapping("/employees/{id}")
public ResponseEntity<Void> delete(@PathVariable int id) {
    employeeService.deleteEmployee(id);
    return ResponseEntity.ok().build();
}
```

D)

```java
@PutMapping("/employees/{id}")
public ResponseEntity<Void> delete(@PathVariable int id) {
    employeeService.deleteEmployee(id);
    return ResponseEntity.ok().build();
}
```

**Answer: A)**

**Explanation:** DELETE maps the deletion request, the service performs the operation, and the controller returns HTTP 204.

---

### Q66. What happens when the following code executes?

```java
@RestController
class DemoController {

    @GetMapping("/demo")
    public ResponseEntity<String> demo() {
        return ResponseEntity
                .status(HttpStatus.ACCEPTED)
                .body("Processing");
    }
}
```

A) HTTP 200
B) HTTP 201
C) HTTP 202
D) HTTP 204

**Answer: C) HTTP 202**

**Explanation:** `HttpStatus.ACCEPTED` represents HTTP 202 Accepted, indicating that the request has been accepted for processing.

---

### Q67. What is the output?

```java
@RestController
@RequestMapping("/products")
class ProductController {

    @GetMapping
    public String get(
        @RequestParam(required = false) String category) {

        if (category == null) {
            return "All Products";
        }

        return category;
    }
}
```

URL: `/products?category=Electronics`

A) `All Products`
B) `Electronics`
C) `null`
D) HTTP 400

**Answer: B) `Electronics`**

**Explanation:** The optional query parameter is present, so its value is returned.

---

### Q68. What is the output?

```java
@RestController
class DemoController {

    @GetMapping("/sum/{a}/{b}")
    public int sum(
        @PathVariable int a,
        @PathVariable int b,
        @RequestParam int bonus) {

        return a + b + bonus;
    }
}
```

URL: `/sum/10/20?bonus=5`

A) 25
B) 30
C) 35
D) HTTP 400

**Answer: C) 35**

**Explanation:** The two path variables and the query parameter are added: 10 + 20 + 5 = 35.

---

### Q69. What is the output?

```java
@RestController
class DemoController {

    @PostMapping("/calculate")
    public ResponseEntity<Integer> calculate(
        @RequestBody Integer number) {

        return ResponseEntity.ok(number * 2);
    }
}
```

Request body:

```json
10
```

A) HTTP 201 with 10
B) HTTP 200 with 20
C) HTTP 400
D) HTTP 500

**Answer: B) HTTP 200 with 20**

**Explanation:** The request body is converted into an Integer, multiplied by two, and returned with HTTP 200.

---

### Q70. What is the output?

```java
@Service
class ProductService {

    public String createProduct(String name) {
        return "Product " + name + " created";
    }
}

@RestController
class ProductController {

    @Autowired
    ProductService service;

    @PostMapping("/products")
    public ResponseEntity<String> create(
        @RequestParam String name) {

        String result = service.createProduct(name);

        return ResponseEntity.status(HttpStatus.CREATED)
                             .body(result);
    }
}
```

URL: `/products?name=Laptop`

A) HTTP 200 with `Product Laptop created`
B) HTTP 201 with `Product Laptop created`
C) HTTP 404
D) HTTP 400

**Answer: B)**

**Explanation:** The query parameter is passed to the service, and the controller returns the result with HTTP 201 Created.

---

## Important exam revision

| Concept | Remember |
| --- | --- |
| `@PathVariable` | `/users/10` |
| `@RequestParam` | `/users?id=10` |
| `@RequestBody` | JSON request body |
| `produces` | Response content type |
| `consumes` | Accepted request content type |
| `ResponseEntity.ok()` | HTTP 200 |
| `ResponseEntity.created()` | HTTP 201 |
| `ResponseEntity.accepted()` | HTTP 202 |
| `ResponseEntity.noContent()` | HTTP 204 |
| `ResponseEntity.badRequest()` | HTTP 400 |
| `ResponseEntity.notFound()` | HTTP 404 |
| `HttpStatus.INTERNAL_SERVER_ERROR` | HTTP 500 |

**Important distinction for Infosys MCQs:** Returning `"Not Found"` as a String does not automatically return HTTP 404. You must explicitly set the status using `ResponseEntity.notFound()` or an appropriate exception handler.

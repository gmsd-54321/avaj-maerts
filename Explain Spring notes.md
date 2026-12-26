# Explain Spring IoC Configuration

### ChatGPT

# Spring IoC Container - Complete Explanation with Java Configuration, Annotations and ApplicationContext

- 

Let's understand Spring IoC from the fundamentals and then implement it using **three different approaches**, followed by a complete CRUD example.

The main confusion usually comes from mixing up three different things:

1. **Creating and configuring beans** - `@Configuration` and `@Bean`.
2. **Automatically registering beans** - `@Component`, `@Service`, `@Repository`, `@Controller`.
3. **Accessing and using beans** - `ApplicationContext` and `getBean()`.

These concepts are related, but they perform different responsibilities.

---

# 1. First understand Spring IoC and Dependency Injection

## What is IoC?

IoC stands for **Inversion of Control**.

Normally, in Java, we create objects ourselves using the `new` keyword.

For example:

```java
class Engine {
    public void start() {
        System.out.println("Engine Started");
    }
}

class Car {
    Engine engine = new Engine();

    public void drive() {
        engine.start();
        System.out.println("Car is running");
    }
}
```

Here:

- Car creates its own Engine object.
- Car controls the creation of its dependency.
- Car is tightly coupled to the Engine implementation.

What if we want to replace Engine with ElectricEngine?

We would have to modify the Car class.

### How Spring IoC solves this

Instead of creating objects ourselves, we allow the Spring container to create, configure and manage objects.

```java
class Engine {
    public void start() {
        System.out.println("Engine Started");
    }
}

class Car {

    private Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }

    public void drive() {
        engine.start();
        System.out.println("Car is running");
    }
}
```

Notice the difference:

```java
// Earlier
Engine engine = new Engine();

// Now
public Car(Engine engine) {
    this.engine = engine;
}
```

Car no longer creates the Engine object.

Spring creates the Engine object and supplies it to Car.

This is called **Inversion of Control**.

## What is Dependency Injection (DI)?

Dependency Injection is the mechanism through which Spring supplies the required objects to another object.

For example:

**Spring IoC Container**

**Engine Bean**

Created and managed by Spring

Dependency Injection

**Car Bean**

Receives Engine through constructor

**Remember:**

- IoC = Spring takes control of object creation and management.
- DI = Spring injects the required dependencies into objects.
- Bean = An object managed by the Spring IoC container.
- IoC Container = The component responsible for creating, configuring and managing beans.

---

# 2. What is the Spring IoC Container?

The Spring IoC Container is responsible for:

1. Creating Java objects (beans).
2. Managing their lifecycle.
3. Injecting dependencies.
4. Configuring objects.
5. Providing objects whenever required.

Spring provides two major IoC container interfaces:

| Interface | Explanation |
| --- | --- |
| BeanFactory | Basic IoC container functionality. |
| ApplicationContext | Advanced container with additional enterprise features. |

`ApplicationContext` is the commonly used container in Spring applications.

## How does the container work?

The basic process:

1. We configure which objects Spring should manage.
2. Spring reads the configuration.
3. Spring creates the required beans.
4. Spring injects dependencies between beans.
5. Our application retrieves and uses those beans.

Now let's see how we configure these beans.

---

# 3. Method 1 - Java-based configuration using @Configuration and @Bean

This is the first approach.

Here, instead of using XML configuration, we create a separate Java class to configure our Spring beans.

Two important annotations are used:

## A. @Configuration

`@Configuration` indicates that a Java class contains bean configuration definitions.

In simple words:

**It tells Spring that this class is responsible for configuring beans.**

Example:

```java
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

}
```

However, this class alone does not register any application objects. We need `@Bean`.

## B. @Bean

`@Bean` is applied to a method inside a configuration class.

The method returns an object, and Spring registers that returned object as a bean inside the IoC container.

Example:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }
}
```

Understand this carefully:

```java
@Bean
public Engine engine() {
    return new Engine();
}
```

- `@Bean` tells Spring to register the returned object.
- `Engine` is the return type.
- `engine()` is the bean definition method.
- `new Engine()` creates the actual object.
- Spring manages the returned object.

By default, the bean name is the method name: `engine`.

## C. Multiple beans in a single configuration class

You can declare multiple beans inside the same configuration class.

Let's take a Car example.

**Engine.java**

```java
public class Engine {

    public void start() {
        System.out.println("Engine Started");
    }
}
```

**MusicSystem.java**

```java
public class MusicSystem {

    public void playMusic() {
        System.out.println("Playing Music");
    }
}
```

**Car.java**

```java
public class Car {

    private Engine engine;
    private MusicSystem musicSystem;

    public Car(Engine engine, MusicSystem musicSystem) {
        this.engine = engine;
        this.musicSystem = musicSystem;
    }

    public void drive() {

        engine.start();
        musicSystem.playMusic();

        System.out.println("Car is running");
    }
}
```

**AppConfig.java**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }

    @Bean
    public MusicSystem musicSystem() {
        return new MusicSystem();
    }

    @Bean
    public Car car(Engine engine, MusicSystem musicSystem) {

        return new Car(engine, musicSystem);
    }
}
```

(Important concept)

Look at this method:

```java
@Bean
public Car car(Engine engine, MusicSystem musicSystem) {

    return new Car(engine, musicSystem);
}
```

Spring automatically injects the Engine and MusicSystem beans into this method.

You don't have to write:

```java
new Engine();
new MusicSystem();
```

inside the Car bean method.

Spring identifies the required beans by their types and supplies them.

This is called **Dependency Injection through @Bean method parameters**.

## D. How to use these beans?

We need to initialize the Spring IoC container.

For Java-based configuration, we can use:

```java
AnnotationConfigApplicationContext
```

**Main.java**

```java
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {

    public static void main(String[] args) {

        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Car car = context.getBean(Car.class);

        car.drive();

        context.close();
    }
}
```

Output:

```text
Engine Started
Playing Music
Car is running
```

### What happens internally?

**AnnotationConfigApplicationContext(AppConfig.class)**

Spring reads the AppConfig configuration class.

---

1. Creates Engine bean.
2. Creates MusicSystem bean.
3. Creates Car bean by injecting Engine and MusicSystem.
4. Stores the beans in the IoC container.
5. `getBean(Car.class)` returns the managed Car object.

## E. Custom bean names using @Bean

By default, the method name becomes the bean name.

You can change it using the `name` attribute.

```java
@Configuration
public class AppConfig {

    @Bean(name = "petrolEngine")
    public Engine engine() {
        return new Engine();
    }

    @Bean(name = {"myCar", "vehicle"})
    public Car car(Engine petrolEngine, MusicSystem musicSystem) {
        return new Car(petrolEngine, musicSystem);
    }
}
```

A bean can have multiple names (aliases).

You can also write:

```java
@Bean("petrolEngine")
```

Both are valid.

**When is @Configuration and @Bean useful?**

- When configuring third-party library objects.
- When you cannot modify the original Java class to add annotations.
- When you want explicit control over object creation.
- When you want multiple beans of different configurations or implementations.

For example, configuring a database connection, external API client or custom utility object.

---

# 4. Method 2 - Annotation-based configuration using @Component, @Service, @Repository and @Controller

In the previous approach, we explicitly created beans using `@Bean`.

But imagine an application containing 50 Java classes.

Would you write 50 `@Bean` methods?

That would be tedious.

Spring provides another approach called **component scanning**.

Instead of manually defining each bean, we annotate the classes, and Spring automatically detects and registers them.

There are four important annotations.

## A. @Component

`@Component` is a generic annotation used to indicate that a Java class should be managed by Spring.

Example:

```java
import org.springframework.stereotype.Component;

@Component
public class Engine {

    public void start() {
        System.out.println("Engine Started");
    }
}
```

Spring detects this class during component scanning and creates an Engine bean.

You don't need to write:

```java
@Bean
public Engine engine() {
    return new Engine();
}
```

Spring does that bean registration automatically.

## B. @Service

`@Service` is used to indicate that a class contains business logic.

For example, in a banking application:

- Calculate interest.
- Transfer money.
- Validate transactions.
- Calculate account balance.

These operations belong in the service layer.

```java
import org.springframework.stereotype.Service;

@Service
public class BankService {

    public void transferMoney() {
        System.out.println("Money transferred successfully");
    }
}
```

Spring automatically registers BankService as a bean.

**Remember:** `@Service` is a specialized form of `@Component`.

## C. @Repository

`@Repository` is used for classes responsible for data access operations.

For example:

- Insert records into a database.
- Retrieve records.
- Update records.
- Delete records.

```java
import org.springframework.stereotype.Repository;

@Repository
public class BankRepository {

    public void save() {
        System.out.println("Data saved into database");
    }
}
```

Spring registers BankRepository as a bean.

An additional advantage is that Spring can translate certain persistence-related exceptions into Spring's `DataAccessException` hierarchy.

## D. @Controller

`@Controller` is used in Spring MVC applications to handle incoming HTTP requests and return views.

For example:

```java
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class BankController {

    @GetMapping("/bank")
    public String home() {

        return "bank";
    }
}
```

When a user visits `/bank`, Spring MVC invokes the corresponding controller method.

The returned string represents a view name, such as a JSP or Thymeleaf page.

For REST APIs, we commonly use:

```java
@RestController
```

It combines `@Controller` and `@ResponseBody`, so the returned data is written directly to the HTTP response body.

---

## E. Difference between these four annotations

One important thing:

`@Service`, `@Repository` and `@Controller` are specialized stereotypes built on top of the component model. They communicate the responsibility of the class and allow Spring to detect it.

## F. What is the value attribute?

All these annotations support a `value` attribute that can specify the bean name.

For example:

```java
@Component("myEngine")
public class Engine {

}
```

Here:

- `@Component` tells Spring to register the class.
- `"myEngine"` specifies its bean name.

Without specifying a name, Spring normally generates the bean name from the class name, starting with a lowercase letter.

For example:

| Class | Default bean name |
| --- | --- |
| Engine | engine |
| BankService | bankService |
| BankRepository | bankRepository |
| BankController | bankController |

You can also write:

```java
@Service("paymentService")
public class BankService {

}
```

Now the bean name is `paymentService`, not `bankService`.

The same principle applies to `@Repository` and `@Controller`.

---

## G. What is @ComponentScan?

This is extremely important.

If we annotate our classes with `@Component`, how does Spring know where those classes are located?

We use `@ComponentScan`.

It tells Spring which package to scan to identify annotated classes.

Example:

**AppConfig.java**

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ComponentScan;

@Configuration
@ComponentScan(basePackages = "com.example")
public class AppConfig {

}
```

Suppose your project structure is:

```text
src/main/java
    com.example
        AppConfig.java

        controller
            BankController.java

        service
            BankService.java

        repository
            BankRepository.java

        model
            Account.java
```

Spring scans `com.example` and its subpackages.

It finds the annotated classes and registers them as beans.

**Important:** `@ComponentScan` does not automatically make every Java class a bean. It detects eligible component classes, such as those annotated with `@Component` or its specialized stereotypes.

## H. Complete example using component scanning

Let's connect all the components.

**BankRepository.java**

```java
package com.example.repository;

import org.springframework.stereotype.Repository;

@Repository
public class BankRepository {

    public void save() {
        System.out.println("Saving account data");
    }
}
```

**BankService.java**

```java
package com.example.service;

import org.springframework.stereotype.Service;
import com.example.repository.BankRepository;

@Service
public class BankService {

    private final BankRepository repository;

    public BankService(BankRepository repository) {
        this.repository = repository;
    }

    public void createAccount() {

        System.out.println("Executing business logic");

        repository.save();
    }
}
```

**BankController.java**

```java
package com.example.controller;

import org.springframework.stereotype.Controller;
import com.example.service.BankService;

@Controller
public class BankController {

    private final BankService service;

    public BankController(BankService service) {
        this.service = service;
    }

    public void createAccount() {

        System.out.println("Request received");

        service.createAccount();
    }
}
```

**AppConfig.java**

```java
package com.example;

import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ComponentScan;

@Configuration
@ComponentScan(basePackages = "com.example")
public class AppConfig {

}
```

**Main.java**

```java
package com.example;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import com.example.controller.BankController;

public class Main {

    public static void main(String[] args) {

        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        BankController controller =
            context.getBean(BankController.class);

        controller.createAccount();

        context.close();
    }
}
```

Output:

```text
Request received
Executing business logic
Saving account data
```

### Understand the dependency flow

**BankController**

(@Controller)

Receives the request

**BankService**

(@Service)

Executes business logic

**BankRepository**

(@Repository)

Accesses the database

Spring injects the dependencies through constructors.

Notice that we never manually created these objects using `new`.

Spring creates and connects all three objects.

---

# 5. Method 3 - ApplicationContext and getBean()

Now let's understand the third concept.

This is slightly different from the first two.

`@Configuration` / `@Bean` and `@Component` / `@Service` / `@Repository` tell Spring **how to register beans**.

`ApplicationContext` allows us to **access and retrieve the registered beans**.

## A. What is ApplicationContext?

`ApplicationContext` is an interface provided by Spring that represents the IoC container.

It provides methods to:

- Retrieve beans.
- Access bean definitions.
- Manage application events.
- Access messages through internationalization.
- Manage application resources.

Example:

```java
ApplicationContext context;
```

We usually create an implementation of this interface.

For Java-based configuration, we use:

```java
AnnotationConfigApplicationContext
```

## B. What is getBean()?

`getBean()` is a method used to retrieve an object that is already registered inside the Spring IoC container.

There are different ways to retrieve a bean.

**1. Retrieve using class type**

```java
Car car = context.getBean(Car.class);
```

Spring searches for a bean matching the Car type and returns it.

**2. Retrieve using bean name**

```java
Car car = (Car) context.getBean("car");
```

Here, `car` is the bean name.

**3. Retrieve using bean name and class type**

```java
Car car = context.getBean("car", Car.class);
```

This is generally a convenient and type-safe way to retrieve a named bean.

## C. Complete example

**Engine.java**

```java
public class Engine {

    public void start() {
        System.out.println("Engine Started");
    }
}
```

**AppConfig.java**

```java
@Configuration
public class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }
}
```

**Main.java**

```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {

    public static void main(String[] args) {

        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Engine engine = context.getBean(Engine.class);

        engine.start();
    }
}
```

Output:

```text
Engine Started
```

### What is happening?

1. `AnnotationConfigApplicationContext` initializes the Spring container.
2. It reads `AppConfig`.
3. Spring executes the `engine()` bean method and registers the Engine object.
4. `getBean(Engine.class)` retrieves the managed Engine object.
5. We call `start()`.

**Important distinction:** `getBean()` is not a separate bean-registration mechanism. It is a way of retrieving beans from the container.

In real applications, constructor injection is generally preferred over repeatedly calling `getBean()` inside business classes. `getBean()` is especially useful in learning, application bootstrap code and situations involving dynamic bean lookup.

---

# 6. Complete End-to-End CRUD Application using Spring IoC

Now let's combine all the concepts into one practical application.

We'll implement a **Student Management System** with:

- Create student
- Read all students
- Read student by ID
- Update student
- Delete student

We'll use a layered architecture:

1. Model - stores student information.
2. Repository - performs data operations.
3. Service - contains business logic.
4. Controller - handles application requests.
5. Main - initializes Spring and executes the application.

For this example, we'll use an in-memory `HashMap` instead of a database so that you can focus on Spring IoC and dependency injection. The same repository interface can later be implemented using MySQL and Spring Data JPA.

## A. Project structure

```text
SpringStudentManagement
│
└── src/main/java
    │
    └── com.example.student
        │
        ├── AppConfig.java
        ├── Main.java
        │
        ├── model
        │    └── Student.java
        │
        ├── repository
        │    ├── StudentRepository.java
        │    └── StudentRepositoryImpl.java
        │
        ├── service
        │    └── StudentService.java
        │
        └── controller
             └── StudentController.java
```

## B. Maven dependency

For a plain Spring Core application, add the following dependency to `pom.xml`.

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>6.2.14</version>
</dependency>
```

Use Java 17 or later for Spring Framework 6.

## C. Step 1 - Create Student Model

**Student.java**

```java
package com.example.student.model;

public class Student {

    private int id;
    private String name;
    private String department;
    private double marks;

    public Student(int id, String name,
                   String department, double marks) {

        this.id = id;
        this.name = name;
        this.department = department;
        this.marks = marks;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    public double getMarks() {
        return marks;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public void setMarks(double marks) {
        this.marks = marks;
    }

    @Override
    public String toString() {

        return "Student{" +
                "id=" + id +
                ", name='" + name + '\'' +
                ", department='" + department + '\'' +
                ", marks=" + marks +
                '}';
    }
}
```

This is a normal Java class. It doesn't need to be a Spring bean because it represents individual student records, not an application-level service.

## D. Step 2 - Create Repository Layer

The repository is responsible for storing and retrieving student data.

First, create an interface.

**StudentRepository.java**

```java
package com.example.student.repository;

import java.util.List;
import com.example.student.model.Student;

public interface StudentRepository {

    void save(Student student);

    List<Student> findAll();

    Student findById(int id);

    void update(Student student);

    void delete(int id);
}
```

Now implement the interface.

**StudentRepositoryImpl.java**

```java
package com.example.student.repository;

import java.util.*;

import org.springframework.stereotype.Repository;

import com.example.student.model.Student;

@Repository
public class StudentRepositoryImpl implements StudentRepository {

    private Map<Integer, Student> students = new HashMap<>();

    @Override
    public void save(Student student) {

        students.put(student.getId(), student);

        System.out.println("Student saved successfully");
    }

    @Override
    public List<Student> findAll() {

        return new ArrayList<>(students.values());
    }

    @Override
    public Student findById(int id) {

        return students.get(id);
    }

    @Override
    public void update(Student student) {

        if (students.containsKey(student.getId())) {

            students.put(student.getId(), student);

            System.out.println("Student updated successfully");
        }
        else {
            System.out.println("Student not found");
        }
    }

    @Override
    public void delete(int id) {

        if (students.containsKey(id)) {

            students.remove(id);

            System.out.println("Student deleted successfully");
        }
        else {
            System.out.println("Student not found");
        }
    }
}
```

**Understand the important parts:**

- `@Repository` registers this implementation as a Spring bean.
- `implements StudentRepository` provides the implementation of the CRUD methods.
- `HashMap` acts as our temporary database.
- `students.put()` inserts or replaces a student.
- `students.get()` retrieves a student.
- `students.remove()` deletes a student.

We use an interface because the service layer should depend on an abstraction, not on a particular storage implementation.

## E. Step 3 - Create Service Layer

The service layer contains the business logic.

It receives the repository through constructor injection.

**StudentService.java**

```java
package com.example.student.service;

import java.util.List;

import org.springframework.stereotype.Service;

import com.example.student.model.Student;
import com.example.student.repository.StudentRepository;

@Service
public class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {

        this.repository = repository;
    }

    // CREATE
    public void addStudent(Student student) {

        if (student.getMarks() < 0 || student.getMarks() > 100) {
            throw new IllegalArgumentException("Invalid marks");
        }

        repository.save(student);
    }

    // READ ALL
    public List<Student> getAllStudents() {

        return repository.findAll();
    }

    // READ BY ID
    public Student getStudentById(int id) {

        return repository.findById(id);
    }

    // UPDATE
    public void updateStudent(Student student) {

        if (repository.findById(student.getId()) == null) {
            throw new IllegalArgumentException("Student not found");
        }

        repository.update(student);
    }

    // DELETE
    public void deleteStudent(int id) {

        if (repository.findById(id) == null) {
            throw new IllegalArgumentException("Student not found");
        }

        repository.delete(id);
    }
}
```

### What is happening in constructor injection?

```java
private final StudentRepository repository;

public StudentService(StudentRepository repository) {

    this.repository = repository;
}
```

We haven't written:

```java
StudentRepository repository = new StudentRepositoryImpl();
```

Instead, Spring detects that StudentService requires StudentRepository.

It searches for a compatible bean and injects StudentRepositoryImpl.

This works because `StudentRepositoryImpl` is annotated with `@Repository`.

**Important:** Since there is only one constructor, Spring automatically uses it for dependency injection. We don't need `@Autowired`.

## F. Step 4 - Create Controller Layer

For this standalone demonstration, we'll create a controller-like class that exposes the application operations.

**StudentController.java**

```java
package com.example.student.controller;

import java.util.List;

import org.springframework.stereotype.Controller;

import com.example.student.model.Student;
import com.example.student.service.StudentService;

@Controller
public class StudentController {

    private final StudentService service;

    public StudentController(StudentService service) {

        this.service = service;
    }

    public void create(Student student) {

        service.addStudent(student);
    }

    public void displayAll() {

        List<Student> students = service.getAllStudents();

        for (Student student : students) {
            System.out.println(student);
        }
    }

    public void displayById(int id) {

        Student student = service.getStudentById(id);

        System.out.println(student);
    }

    public void update(Student student) {

        service.updateStudent(student);
    }

    public void delete(int id) {

        service.deleteStudent(id);
    }
}
```

Here:

- `@Controller` registers StudentController as a bean.
- It receives StudentService through constructor injection.
- It delegates all operations to the service layer.

This is a console demonstration of the controller layer, not yet an HTTP controller. We'll see how to expose actual REST endpoints later.

## G. Step 5 - Configure Spring IoC Container

**AppConfig.java**

```java
package com.example.student;

import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ComponentScan;

@Configuration
@ComponentScan(basePackages = "com.example.student")
public class AppConfig {

}
```

What does this do?

- `@Configuration` tells Spring that this is a configuration class.
- `@ComponentScan` tells Spring to scan the specified package.
- Spring discovers StudentRepositoryImpl, StudentService and StudentController.
- Spring creates their beans and injects their dependencies.

Notice that we haven't written any `@Bean` methods here.

That's because component scanning handles registration automatically.

## H. Step 6 - Main.java (ApplicationContext and getBean)

Now we initialize the container and retrieve StudentController.

**Main.java**

```java
package com.example.student;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

import com.example.student.controller.StudentController;
import com.example.student.model.Student;

public class Main {

    public static void main(String[] args) {

        // Initialize Spring IoC Container

        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        // Retrieve controller bean

        StudentController controller =
            context.getBean(StudentController.class);

        // CREATE

        System.out.println("\n--- CREATE STUDENTS ---");

        controller.create(
            new Student(1, "Arun", "CSE", 85)
        );

        controller.create(
            new Student(2, "Priya", "ECE", 90)
        );

        controller.create(
            new Student(3, "Karthik", "IT", 78)
        );

        // READ ALL

        System.out.println("\n--- READ ALL STUDENTS ---");

        controller.displayAll();

        // READ BY ID

        System.out.println("\n--- READ STUDENT BY ID ---");

        controller.displayById(2);

        // UPDATE

        System.out.println("\n--- UPDATE STUDENT ---");

        controller.update(
            new Student(2, "Priya", "CSE", 95)
        );

        controller.displayById(2);

        // DELETE

        System.out.println("\n--- DELETE STUDENT ---");

        controller.delete(3);

        // READ AFTER DELETE

        System.out.println("\n--- FINAL STUDENT LIST ---");

        controller.displayAll();

        // Close container

        context.close();
    }
}
```

## I. Expected output

```text
--- CREATE STUDENTS ---

Student saved successfully
Student saved successfully
Student saved successfully

--- READ ALL STUDENTS ---

Student{id=1, name='Arun', department='CSE', marks=85.0}

Student{id=2, name='Priya', department='ECE', marks=90.0}

Student{id=3, name='Karthik', department='IT', marks=78.0}

--- READ STUDENT BY ID ---

Student{id=2, name='Priya', department='ECE', marks=90.0}

--- UPDATE STUDENT ---

Student updated successfully

Student{id=2, name='Priya', department='CSE', marks=95.0}

--- DELETE STUDENT ---

Student deleted successfully

--- FINAL STUDENT LIST ---

Student{id=1, name='Arun', department='CSE', marks=85.0}

Student{id=2, name='Priya', department='CSE', marks=95.0}
```

## J. Understand the complete execution flow

This is the most important part of the entire example.

**1. Application startup**

`new AnnotationConfigApplicationContext(AppConfig.class)`

Initializes the IoC container

**2. Component scanning**

**Controller**

@Controller

**Service**

@Service

**Repository**

@Repository

**3. Dependency Injection**

StudentController receives StudentService

StudentService receives StudentRepository

**4. Bean retrieval**

`context.getBean(StudentController.class)`

**5. CRUD execution**

Create → Read → Update → Delete

The most important thing to understand is that Spring creates and connects the application-level objects before you start using the controller.

---

# 7. How can we implement the same CRUD application using @Configuration and @Bean?

Now let's connect Method 1 with our Student Management application.

Previously, we used:

```java
@Repository
public class StudentRepositoryImpl { }
```

```java
@Service
public class StudentService { }
```

```java
@Controller
public class StudentController { }
```

Spring discovered them through `@ComponentScan`.

But suppose we don't want to use these annotations.

We can explicitly register all three beans using `@Bean`.

**AppConfig.java**

```java
package com.example.student;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import com.example.student.repository.*;
import com.example.student.service.*;
import com.example.student.controller.*;

@Configuration
public class AppConfig {

    @Bean
    public StudentRepository studentRepository() {

        return new StudentRepositoryImpl();
    }

    @Bean
    public StudentService studentService(
            StudentRepository studentRepository) {

        return new StudentService(studentRepository);
    }

    @Bean
    public StudentController studentController(
            StudentService studentService) {

        return new StudentController(studentService);
    }
}
```

That's it!

You don't need `@ComponentScan` for these three classes because we have explicitly registered them.

The remaining classes (`StudentRepositoryImpl`, `StudentService` and `StudentController`) should not also be registered through component scanning in this configuration, otherwise you may create duplicate beans.

**Main.java remains the same:**

```java
AnnotationConfigApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

StudentController controller =
    context.getBean(StudentController.class);

controller.create(
    new Student(1, "Arun", "CSE", 85)
);

controller.displayAll();

context.close();
```

The CRUD implementation doesn't change at all!

Only the way Spring registers the application objects changes.

This is a very important concept.

---

# 8. How are these concepts used in real-world Spring Boot applications?

So far, we have implemented CRUD using a HashMap and Spring Core.

In actual projects, we commonly use:

- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL / PostgreSQL

Let's understand how the same Student CRUD application evolves into a REST API.

## Real-world architecture

**Client / Postman / Frontend**

HTTP requests

**StudentController**

(@RestController)

GET, POST, PUT, DELETE

**StudentService**

(@Service)

Business logic and validation

**StudentRepository**

(@Repository)

Database access using Spring Data JPA

**MySQL Database**

Stores student records permanently

## Example: Actual REST Controller

Instead of calling controller methods manually from Main.java, we expose HTTP endpoints.

```java
@RestController
@RequestMapping("/students")
public class StudentController {

    private final StudentService service;

    public StudentController(StudentService service) {
        this.service = service;
    }

    // CREATE
    @PostMapping
    public void create(@RequestBody Student student) {
        service.addStudent(student);
    }

    // READ ALL
    @GetMapping
    public List<Student> getAll() {
        return service.getAllStudents();
    }

    // READ BY ID
    @GetMapping("/{id}")
    public Student getById(@PathVariable int id) {
        return service.getStudentById(id);
    }

    // UPDATE
    @PutMapping("/{id}")
    public void update(
            @PathVariable int id,
            @RequestBody Student student) {

        // Ensure the URL ID is used for the update.
        if (id != student.getId()) {
            throw new IllegalArgumentException("ID mismatch");
        }

        service.updateStudent(student);
    }

    // DELETE
    @DeleteMapping("/{id}")
    public void delete(@PathVariable int id) {
        service.deleteStudent(id);
    }
}
```

In a real Spring Boot application:

- `@SpringBootApplication` includes component scanning and configuration capabilities.
- Spring Boot automatically initializes the ApplicationContext.
- Spring creates the controller, service and repository beans.
- Spring MVC maps HTTP requests to controller methods.
- Spring Data JPA communicates with the database.

You normally don't manually write:

```java
new AnnotationConfigApplicationContext(...)
```

or:

```java
context.getBean(StudentController.class);
```

Spring Boot handles application startup and dependency injection automatically.

## CRUD HTTP endpoints

| Operation | HTTP method | Endpoint |
| --- | --- | --- |
| Create | POST | `/students` |
| Read all | GET | `/students` |
| Read by ID | GET | `/students/1` |
| Update | PUT | `/students/1` |
| Delete | DELETE | `/students/1` |

For the database layer, a typical Spring Data JPA repository would look like:

```java
@Repository
public interface StudentRepository
        extends JpaRepository<Student, Integer> {

}
```

Spring Data JPA automatically provides standard CRUD operations. You don't need to implement `save()`, `findAll()`, `findById()`, `deleteById()` yourself.

---

# 9. Important additional concepts you should know

## A. What happens if two beans have the same type?

Suppose:

```java
@Component
public class PetrolEngine implements Engine {
}
```

```java
@Component
public class DieselEngine implements Engine {
}
```

Now consider:

```java
@Service
public class CarService {

    private Engine engine;

    public CarService(Engine engine) {
        this.engine = engine;
    }
}
```

Spring finds two Engine implementations.

It doesn't know which one to inject.

This can result in `NoUniqueBeanDefinitionException`.

### Solution 1: @Qualifier

```java
@Service
public class CarService {

    private Engine engine;

    public CarService(
        @Qualifier("petrolEngine") Engine engine) {

        this.engine = engine;
    }
}
```

`@Qualifier` tells Spring exactly which bean to inject.

### Solution 2: @Primary

```java
@Component
@Primary
public class PetrolEngine implements Engine {
}
```

`@Primary` makes PetrolEngine the preferred candidate when multiple beans of the same type exist.

## B. Bean scope

Bean scope determines how many instances Spring creates and how long they are shared.

| Scope | Meaning |
| --- | --- |
| singleton | One shared bean instance per Spring IoC container (default). |
| prototype | A new instance for each bean lookup. |
| request | One instance per HTTP request. |
| session | One instance per HTTP session. |
| application | One instance per ServletContext. |

Example:

```java
@Component
@Scope("prototype")
public class Engine {
}
```

By default, Spring beans are singleton scoped.

## C. Bean lifecycle

Spring manages the lifecycle of beans.

The simplified lifecycle is:

1. Instantiation - Spring creates the object.
2. Dependency injection - Spring injects dependencies.
3. Initialization - initialization callbacks execute.
4. Bean is ready for use.
5. Destruction - cleanup callbacks execute when the container shuts down, for applicable scopes.

Example:

```java
@Component
public class DatabaseConnection {

    @PostConstruct
    public void initialize() {
        System.out.println("Bean Initialized");
    }

    @PreDestroy
    public void destroy() {
        System.out.println("Bean Destroyed");
    }
}
```

For Spring Framework 6, import these annotations from `jakarta.annotation`.

---

# 10. Final comparison - All three approaches

This is the comparison I want you to remember.

| Feature | Java configuration | Component scanning | ApplicationContext |
| --- | --- | --- | --- |
| Main annotations/classes | `@Configuration`, `@Bean` | `@Component`, `@Service`, etc. | `ApplicationContext` |
| Purpose | Explicitly register beans | Automatically discover beans | Access and manage beans |
| Object creation | Inside `@Bean` methods | Spring instantiates annotated classes | Not a registration method |
| Dependency injection | Method parameters or constructor | Usually constructor injection | Can retrieve beans manually |
| Common use | Third-party classes, custom configurations | Application components | Application startup and bean lookup |

## Visual summary

(Method 1)

**@Configuration + @Bean**

You explicitly tell Spring which objects to create and register.

```java
@Configuration
class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }
}
```

---

(Method 2)

**@Component + @Service + @Repository + @Controller**

You annotate classes, and Spring discovers and registers them using component scanning.

```java
@Service
public class StudentService {
}
```

---

(Method 3)

**ApplicationContext + getBean()**

You retrieve already registered beans from the container.

```java
StudentService service =
    context.getBean(StudentService.class);
```

# 11. Practice questions to check your understanding

Try answering these without looking at the explanations above.

**Spring IoC knowledge test** (/ answered)

**My recommendation for learning this properly:** First execute the Car example using `@Configuration` and `@Bean`. Next execute the same application using component scanning. Finally, execute the Student CRUD application.

Once you understand these three, you'll have the foundation needed to understand how Spring Boot automatically creates controllers, services, repositories and injects dependencies in real projects.

### ChatGPT

# Spring @Autowired - Complete Explanation with CRUD Operations

- 

Let's connect `@Autowired` with the Student Management CRUD application we just developed.

The main question is:

**If Spring already creates beans using `@Component`, `@Service`, `@Repository` and `@Configuration`, why do we need `@Autowired`?**

The answer is:

- `@Component`, `@Service`, `@Repository` tell Spring **which objects to manage**.
- `@Autowired` tells Spring **where to inject a required dependency**.

Let's understand this with a practical example.

# 1. Why do we need @Autowired?

Consider a Student Management application.

We have three classes:

1. StudentController
2. StudentService
3. StudentRepository

The controller depends on the service.

The service depends on the repository.

**StudentController**

Depends on StudentService

**StudentService**

Depends on StudentRepository

**StudentRepository**

Performs database operations

Without Spring, we might write:

```java
public class StudentService {

    StudentRepository repository =
        new StudentRepositoryImpl();

}
```

Here, StudentService manually creates its dependency.

Problems:

- Tight coupling.
- Difficult to replace implementations.
- Difficult to maintain and test.
- Object creation becomes the responsibility of the dependent class.

Instead, we want Spring to provide the dependency.

```java
@Service
public class StudentService {

    @Autowired
    StudentRepository repository;

}
```

Now Spring injects the StudentRepository bean into StudentService.

This is called **Dependency Injection (DI)**.

`@Autowired` is one mechanism Spring provides to perform dependency injection.

---

# 2. How does @Autowired work internally?

Suppose we have:

```java
@Repository
public class StudentRepository {

    public void save() {
        System.out.println("Student saved");
    }
}
```

```java
@Service
public class StudentService {

    @Autowired
    StudentRepository repository;

}
```

```java
@Configuration
@ComponentScan("com.example")
public class AppConfig {

}
```

When the Spring container starts:

1. Spring scans the package.
2. It detects `StudentRepository` and registers its bean.
3. It detects `StudentService` and registers its bean.
4. Spring identifies the `@Autowired` field.
5. Spring searches for a matching StudentRepository bean.
6. Spring injects that object into StudentService.

Conceptually, Spring performs something similar to:

```java
StudentRepository repository =
    new StudentRepository();

StudentService service = new StudentService();

service.repository = repository;
```

This is only a simplified illustration. Spring manages the actual bean creation, lifecycle and injection process.

**Important:** `@Autowired` does not create a bean by itself. The dependency must already be available as a Spring-managed bean or otherwise resolvable dependency.

---

# 3. Three ways to use @Autowired

Spring supports dependency injection in three commonly discussed ways:

1. Field injection (property injection).
2. Setter injection.
3. Constructor injection.

Let's understand all three using Student CRUD operations.

## Method 1 - @Autowired on properties (Field Injection)

In this approach, we directly place `@Autowired` on a class variable (field).

### Example

**StudentRepository.java**

```java
@Repository
public class StudentRepository {

    public void save(Student student) {

        System.out.println("Student saved");
    }

    public void display() {

        System.out.println("Displaying students");
    }
}
```

**StudentService.java**

```java
@Service
public class StudentService {

    @Autowired
    private StudentRepository repository;

    public void addStudent(Student student) {

        repository.save(student);
    }

    public void getStudents() {

        repository.display();
    }
}
```

### Understand this code

```java
@Autowired
private StudentRepository repository;
```

- `@Autowired` tells Spring to inject a dependency into this field.
- `StudentRepository` is the required dependency type.
- Spring finds the matching bean.
- The repository object is assigned to this field.

We don't need a constructor or setter method for this injection.

### Main.java

```java
public class Main {

    public static void main(String[] args) {

        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        StudentService service =
            context.getBean(StudentService.class);

        service.addStudent(
            new Student(1, "Arun", "CSE", 85)
        );

        service.getStudents();

        context.close();
    }
}
```

Output:

```text
Student saved
Displaying students
```

### When is field injection used?

It is easy to write and understand, but generally not recommended for production applications.

Disadvantages:

- Difficult to unit test without Spring or reflection.
- Dependencies are hidden inside the class.
- Fields cannot be declared `final`.
- The object can be instantiated without its required dependencies.

---

## Method 2 - @Autowired on Setter Methods (Setter Injection)

In this approach, instead of injecting the dependency directly into a field, we inject it through a setter method.

A setter method is a public method used to assign a value to a class variable.

### Example

**StudentService.java**

```java
@Service
public class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {

        this.repository = repository;
    }

    public void addStudent(Student student) {

        repository.save(student);
    }

    public void getStudents() {

        repository.display();
    }
}
```

### Understand this code

```java
@Autowired
public void setRepository(StudentRepository repository) {

    this.repository = repository;
}
```

What happens here?

1. Spring creates the StudentService bean.
2. Spring detects `@Autowired` on the setter method.
3. Spring searches for a matching StudentRepository bean.
4. Spring calls `setRepository()` and passes the repository object.
5. The setter assigns that object to the instance variable.

Conceptually:

```java
StudentService service = new StudentService();

StudentRepository repository = new StudentRepository();

service.setRepository(repository);
```

Again, this is a simplified representation of what Spring manages.

### Main.java

No changes are required.

```java
AnnotationConfigApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

StudentService service =
    context.getBean(StudentService.class);

service.addStudent(
    new Student(1, "Arun", "CSE", 85)
);

context.close();
```

### Why use setter injection?

Setter injection is useful when:

- A dependency is optional.
- You want to change a dependency after object creation.
- You want to configure a dependency separately from object construction.

For example:

```java
@Service
public class StudentService {

    private StudentRepository repository;

    @Autowired(required = false)
    public void setRepository(StudentRepository repository) {

        this.repository = repository;
    }
}
```

`required = false` means Spring does not fail merely because this dependency is unavailable.

However, you must handle the possibility that `repository` remains `null`.

**Important:** Setter injection is suitable for optional dependencies, but required dependencies are generally better handled using constructor injection.

---

## Method 3 - @Autowired on Constructors (Constructor Injection)

This is the most important approach and the one you should prefer in real-world Spring applications.

In this approach, we inject the required dependency through the constructor.

### Example

**StudentService.java**

```java
@Service
public class StudentService {

    private final StudentRepository repository;

    @Autowired
    public StudentService(StudentRepository repository) {

        this.repository = repository;
    }

    public void addStudent(Student student) {

        repository.save(student);
    }

    public void getStudents() {

        repository.display();
    }
}
```

### Understand the constructor

```java
@Autowired
public StudentService(StudentRepository repository) {

    this.repository = repository;
}
```

What happens?

1. Spring detects the StudentService bean.
2. Spring identifies the constructor dependency.
3. Spring searches for a matching StudentRepository bean.
4. Spring creates or obtains the repository bean.
5. Spring passes the repository object as a constructor argument.
6. StudentService is created with its required dependency.

Conceptually:

```java
StudentRepository repository =
    new StudentRepository();

StudentService service =
    new StudentService(repository);
```

The difference is that Spring performs this dependency resolution and object creation.

### Main.java

```java
AnnotationConfigApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

StudentService service =
    context.getBean(StudentService.class);

service.addStudent(
    new Student(1, "Arun", "CSE", 85)
);

context.close();
```

### Why is constructor injection preferred?

**1. Dependencies are mandatory**

The object cannot be constructed without the required dependencies.

**2. Supports final variables**

```java
private final StudentRepository repository;
```

Once assigned in the constructor, the reference cannot be reassigned.

**3. Easier unit testing**

You can create the service using a mock repository without starting the Spring container.

```java
StudentRepository mockRepository = mock(StudentRepository.class);

StudentService service =
    new StudentService(mockRepository);
```

**4. Avoids partially initialized objects**

The service receives its required dependencies during object creation.

### Important interview point

If your class has only one constructor, Spring automatically uses that constructor for dependency injection.

Therefore, in modern Spring applications, you can omit `@Autowired`.

```java
@Service
public class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {

        this.repository = repository;
    }
}
```

This is perfectly valid and is the recommended style.

---

# 4. Compare all three injection methods

| Feature | Field injection | Setter injection | Constructor injection |
| --- | --- | --- | --- |
| Injection location | Class field | Setter method | Constructor |
| `@Autowired` | On field | On setter | On constructor (optional for single constructor) |
| Object creation | Before field injection completes | Before setter injection | With dependencies |
| Supports `final` dependency | No | No | Yes |
| Optional dependencies | Less suitable | Suitable | Suitable with explicit optional handling |
| Unit testing | More difficult | Easier | Easiest |
| Recommendation | Generally avoid | Optional dependencies | Preferred |

(Recommended)

**Constructor injection**

```java
@Service
public class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}
```

Spring automatically injects the repository bean through the single constructor.

---

# 5. Complete Student CRUD using Constructor Injection

Now let's implement the actual CRUD application using constructor injection in all layers.

We'll use the same architecture:

```text
StudentController
       |
       v
StudentService
       |
       v
StudentRepository
       |
       v
HashMap (In-memory database)
```

The important point is that Spring injects each dependency through constructors.

## Step 1 - Student.java

```java
package com.example.model;

public class Student {

    private int id;
    private String name;
    private String department;
    private double marks;

    public Student(int id, String name,
                   String department, double marks) {

        this.id = id;
        this.name = name;
        this.department = department;
        this.marks = marks;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    public double getMarks() {
        return marks;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public void setMarks(double marks) {
        this.marks = marks;
    }

    @Override
    public String toString() {

        return id + " " + name + " " +
               department + " " + marks;
    }
}
```

## Step 2 - StudentRepository.java

```java
package com.example.repository;

import java.util.List;
import com.example.model.Student;

public interface StudentRepository {

    void save(Student student);

    List<Student> findAll();

    Student findById(int id);

    void update(Student student);

    void delete(int id);
}
```

## Step 3 - StudentRepositoryImpl.java

```java
package com.example.repository;

import java.util.*;

import org.springframework.stereotype.Repository;
import com.example.model.Student;

@Repository
public class StudentRepositoryImpl implements StudentRepository {

    private Map<Integer, Student> students = new HashMap<>();

    @Override
    public void save(Student student) {

        students.put(student.getId(), student);
        System.out.println("Student inserted");
    }

    @Override
    public List<Student> findAll() {

        return new ArrayList<>(students.values());
    }

    @Override
    public Student findById(int id) {

        return students.get(id);
    }

    @Override
    public void update(Student student) {

        students.put(student.getId(), student);
        System.out.println("Student updated");
    }

    @Override
    public void delete(int id) {

        students.remove(id);
        System.out.println("Student deleted");
    }
}
```

## Step 4 - StudentService.java

```java
package com.example.service;

import java.util.List;

import org.springframework.stereotype.Service;

import com.example.model.Student;
import com.example.repository.StudentRepository;

@Service
public class StudentService {

    private final StudentRepository repository;

    // Constructor Injection

    public StudentService(StudentRepository repository) {

        this.repository = repository;
    }

    // CREATE
    public void addStudent(Student student) {

        if (student.getMarks() < 0 || student.getMarks() > 100) {
            throw new IllegalArgumentException("Invalid marks");
        }

        repository.save(student);
    }

    // READ ALL
    public List<Student> getAllStudents() {

        return repository.findAll();
    }

    // READ BY ID
    public Student getStudentById(int id) {

        return repository.findById(id);
    }

    // UPDATE
    public void updateStudent(Student student) {

        if (repository.findById(student.getId()) == null) {
            throw new IllegalArgumentException("Student not found");
        }

        repository.update(student);
    }

    // DELETE
    public void deleteStudent(int id) {

        if (repository.findById(id) == null) {
            throw new IllegalArgumentException("Student not found");
        }

        repository.delete(id);
    }
}
```

Here Spring injects StudentRepositoryImpl into StudentService because the implementation is annotated with `@Repository`.

## Step 5 - StudentController.java

```java
package com.example.controller;

import java.util.List;

import org.springframework.stereotype.Controller;

import com.example.model.Student;
import com.example.service.StudentService;

@Controller
public class StudentController {

    private final StudentService service;

    // Constructor Injection

    public StudentController(StudentService service) {

        this.service = service;
    }

    public void create(Student student) {

        service.addStudent(student);
    }

    public void displayAll() {

        List<Student> students = service.getAllStudents();

        for (Student student : students) {

            System.out.println(student);
        }
    }

    public void displayById(int id) {

        System.out.println(service.getStudentById(id));
    }

    public void update(Student student) {

        service.updateStudent(student);
    }

    public void delete(int id) {

        service.deleteStudent(id);
    }
}
```

Here Spring injects StudentService into StudentController.

## Step 6 - AppConfig.java

```java
package com.example;

import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ComponentScan;

@Configuration
@ComponentScan(basePackages = "com.example")
public class AppConfig {

}
```

This configuration tells Spring to discover all the annotated classes.

## Step 7 - Main.java

```java
package com.example;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

import com.example.controller.StudentController;
import com.example.model.Student;

public class Main {

    public static void main(String[] args) {

        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        StudentController controller =
            context.getBean(StudentController.class);

        // CREATE

        controller.create(
            new Student(1, "Arun", "CSE", 85)
        );

        controller.create(
            new Student(2, "Priya", "ECE", 90)
        );

        // READ ALL

        System.out.println("\nAll Students:");

        controller.displayAll();

        // READ BY ID

        System.out.println("\nStudent with ID 1:");

        controller.displayById(1);

        // UPDATE

        System.out.println("\nUpdating Student:");

        controller.update(
            new Student(1, "Arun", "IT", 95)
        );

        // DELETE

        System.out.println("\nDeleting Student:");

        controller.delete(2);

        // FINAL RECORDS

        System.out.println("\nFinal Student List:");

        controller.displayAll();

        context.close();
    }
}
```

# 6. How Spring injects dependencies in this CRUD application

This is the most important execution flow.

When you execute:

```java
AnnotationConfigApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);
```

Spring performs the following operations.

**Spring IoC container initialization**

1. **Component scanning**  
Spring discovers:
  - StudentRepositoryImpl (`@Repository`)
  - StudentService (`@Service`)
  - StudentController (`@Controller`)
2. **Repository bean creation**  
Spring creates StudentRepositoryImpl.
3. **Service bean creation**  
Spring finds the StudentService constructor and injects StudentRepositoryImpl.
4. **Controller bean creation**  
Spring finds the StudentController constructor and injects StudentService.
5. **Bean retrieval**  
`getBean(StudentController.class)` retrieves the fully initialized controller.

The dependency graph becomes:

**StudentController Bean**

StudentService injected through constructor

**StudentService Bean**

StudentRepository injected through constructor

**StudentRepositoryImpl Bean**

Manages student data

Notice that we never used `new StudentService()` or `new StudentRepositoryImpl()` ourselves.

Spring takes responsibility for creating and connecting these application objects.

# 7. Important: What if multiple beans of the same type exist?

Consider:

```java
@Repository("mysqlRepository")
public class MySQLStudentRepository implements StudentRepository {
}
```

```java
@Repository("oracleRepository")
public class OracleStudentRepository implements StudentRepository {
}
```

Now:

```java
@Service
public class StudentService {

    @Autowired
    private StudentRepository repository;

}
```

Spring finds two implementations of StudentRepository.

It cannot determine which implementation you want.

This causes:

`NoUniqueBeanDefinitionException`

### Solution: @Qualifier

```java
@Service
public class StudentService {

    private final StudentRepository repository;

    public StudentService(
        @Qualifier("mysqlRepository") StudentRepository repository) {

        this.repository = repository;
    }
}
```

Now Spring injects MySQLStudentRepository.

Alternatively, you can mark one implementation with `@Primary` to make it the default candidate.

# 8. Important interview questions

| Question | Answer |
| --- | --- |
| Why do we use @Autowired? | To inject dependencies into Spring-managed objects. |
| Does @Autowired create beans? | No. It resolves and injects dependencies. |
| Can we use @Autowired on fields? | Yes. |
| Can we use @Autowired on setters? | Yes. |
| Can we use @Autowired on constructors? | Yes. |
| Which injection is recommended? | Constructor injection. |
| Is @Autowired mandatory on a single constructor? | No, Spring automatically uses it. |
| What if no matching bean exists? | Normally, Spring throws `NoSuchBeanDefinitionException` for a required dependency. |
| What if multiple matching beans exist? | Spring may throw `NoUniqueBeanDefinitionException`. |
| How do we resolve multiple beans? | `@Qualifier` or `@Primary`. |

# 9. Test your understanding

**Autowired practice** (/6 answered)

**My final advice:** For your Spring training and real-world development, concentrate on constructor injection first. Understand that `@Autowired` is not responsible for creating the bean; it is responsible for supplying the dependency. Once this distinction is clear, the entire Spring IoC and DI mechanism becomes much easier to understand.

### ChatGPT

# Spring ORM vs Spring Data - Complete Explanation with CRUD Operations

- 

This is an important topic because both Spring ORM and Spring Data are used to perform database operations, but **the way we write repository classes and execute CRUD operations is different.**

Let's use one common example: **Student Management System with MySQL**.

We'll implement the same CRUD operations using two approaches:

1. Spring ORM - using JPA `EntityManager` to manually implement database operations.
2. Spring Data JPA - using `JpaRepository`, where Spring automatically provides CRUD implementations.

First, understand the difference.

# 1. What is ORM?

ORM stands for **Object Relational Mapping**.

It is a technique that maps Java objects to relational database tables.

For example, consider this Java class:

```java
public class Student {

    private int id;
    private String name;
    private String department;
    private double marks;
}
```

In MySQL, we have:

| id | name | department | marks |
| --- | --- | --- | --- |
| 1 | Arun | CSE | 85 |
| 2 | Priya | ECE | 90 |

ORM maps:

- Java class → Database table.
- Java object → Database row.
- Java fields → Database columns.
- Java object operations → SQL operations.

Without ORM, we generally write SQL manually using JDBC.

For example:

```java
String sql = "INSERT INTO student VALUES (?, ?, ?, ?)";

PreparedStatement ps = connection.prepareStatement(sql);

ps.setInt(1, 1);
ps.setString(2, "Arun");
ps.setString(3, "CSE");
ps.setDouble(4, 85);

ps.executeUpdate();
```

With ORM, we can work with Java objects instead of manually writing SQL for every operation.

---

# 2. What is Spring ORM?

Spring ORM is a Spring Framework module that provides integration with ORM technologies such as:

- Hibernate
- JPA
- MyBatis (through integration support)

It helps integrate ORM technologies with Spring's application infrastructure, including transaction management and exception translation.

**Important:** Spring ORM is not itself an ORM engine. Hibernate and JPA providers perform the actual object-relational persistence.

### How does Spring ORM perform CRUD?

We generally use:

- `@Entity` - maps Java class to database table.
- `@Id` - identifies primary key.
- `EntityManager` - performs database operations.
- `@PersistenceContext` - injects EntityManager.
- `@Transactional` - manages database transactions.
- `@Repository` - identifies the repository layer.

In this approach, **we write the CRUD implementation ourselves** using EntityManager.

For example:

| CRUD | EntityManager method |
| --- | --- |
| Create | `persist()` |
| Read | `find()` |
| Update | Modify a managed entity inside a transaction or use `merge()` |
| Delete | `remove()` |

# 3. What is Spring Data?

Spring Data is a Spring project that provides a consistent programming model for working with different data stores.

It includes projects such as:

- Spring Data JPA
- Spring Data MongoDB
- Spring Data Redis
- Spring Data JDBC
- Spring Data Elasticsearch

For relational databases, the most commonly used one is **Spring Data JPA**.

### What is Spring Data JPA?

Spring Data JPA simplifies database operations by providing repository interfaces.

Instead of implementing every CRUD method ourselves, we extend:

```java
JpaRepository<Student, Integer>
```

Spring Data automatically provides the implementation.

For example:

```java
@Repository
public interface StudentRepository
        extends JpaRepository<Student, Integer> {

}
```

We don't write the implementation of `save()`, `findAll()`, `findById()` or `deleteById()`.

Spring Data JPA generates the repository implementation at runtime.

| CRUD | Spring Data JPA method |
| --- | --- |
| Create | `save()` |
| Read all | `findAll()` |
| Read by ID | `findById()` |
| Update | `save()` |
| Delete | `deleteById()` |

---

# 4. Spring ORM vs Spring Data JPA - Main differences

**Spring ORM**

(Manual repository implementation)

StudentService

StudentRepository

You implement CRUD using EntityManager

JPA Provider / Hibernate

MySQL

---

**Spring Data JPA**

(Automatic repository implementation)

StudentService

StudentRepository extends JpaRepository

Spring generates CRUD implementation

JPA Provider / Hibernate

MySQL

| Feature | Spring ORM with JPA | Spring Data JPA |
| --- | --- | --- |
| Main purpose | Integrates ORM with Spring | Simplifies data access |
| Repository | Implemented by developer | Interface extended from JpaRepository |
| CRUD implementation | Manual | Automatically provided |
| Database operations | EntityManager | Repository methods |
| SQL queries | JPQL/native SQL when required | Derived queries, JPQL, native SQL |
| Boilerplate code | More | Less |
| Flexibility | Fine-grained control | Convenient abstractions |
| Underlying ORM | Hibernate or another JPA provider | Hibernate or another JPA provider |

**Important relationship:** Spring Data JPA is built on top of JPA infrastructure. It commonly uses Hibernate as its JPA provider, and Spring's ORM integration supports that infrastructure. They are not competing ORM engines.

---

# 5. Example 1 - Complete CRUD using Spring ORM (EntityManager)

Let's build a Student Management application using:

- Java 17
- Spring Boot 3
- Spring ORM / JPA
- Hibernate
- MySQL
- REST API

We'll perform Create, Read, Update and Delete operations.

## Step 1 - Project dependencies

Add these dependencies to `pom.xml`.

```xml
<dependencies>

    <!-- Spring Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring ORM and JPA infrastructure -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- MySQL Driver -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

</dependencies>
```

We use `spring-boot-starter-data-jpa` because it provides the JPA and Hibernate infrastructure needed for this example. Although its name includes Data JPA, we will manually implement the repository using `EntityManager`, not extend `JpaRepository`.

## Step 2 - Database configuration

Create a database in MySQL.

```sql
CREATE DATABASE studentdb;
```

Now configure `application.properties`.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb

spring.datasource.username=root

spring.datasource.password=your_password

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update

spring.jpa.show-sql=true

spring.jpa.properties.hibernate.format_sql=true
```

Explanation:

| Property | Purpose |
| --- | --- |
| datasource.url | Database connection URL |
| datasource.username | Database username |
| datasource.password | Database password |
| ddl-auto=update | Updates the schema based on entity mappings |
| show-sql=true | Displays generated SQL queries |
| format_sql=true | Formats SQL output |

For production databases, use managed schema migrations rather than relying on `ddl-auto=update`.

## Step 3 - Create Student Entity

**Student.java**

```java
package com.example.model;

import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String name;

    private String department;

    private double marks;

    public Student() {
    }

    public Student(String name, String department, double marks) {

        this.name = name;
        this.department = department;
        this.marks = marks;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    public double getMarks() {
        return marks;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public void setMarks(double marks) {
        this.marks = marks;
    }
}
```

### Understand the annotations

| Annotation | Purpose |
| --- | --- |
| `@Entity` | Marks the class as a JPA entity |
| `@Table` | Specifies the database table name |
| `@Id` | Specifies the primary key |
| `@GeneratedValue` | Generates primary key values |
| `@Column` | Configures an individual column |

Spring Boot uses Hibernate as the JPA provider in our example.

Hibernate maps the Student class to the `students` table.

## Step 4 - Create Repository using EntityManager

This is the most important part of Spring ORM.

Unlike Spring Data JPA, here we write our own CRUD methods.

**StudentRepository.java**

```java
package com.example.repository;

import java.util.List;
import java.util.Optional;

import org.springframework.stereotype.Repository;

import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;

import com.example.model.Student;

@Repository
public class StudentRepository {

    @PersistenceContext
    private EntityManager entityManager;

    // CREATE
    public void save(Student student) {

        entityManager.persist(student);
    }

    // READ ALL
    public List<Student> findAll() {

        return entityManager
                .createQuery("SELECT s FROM Student s", Student.class)
                .getResultList();
    }

    // READ BY ID
    public Optional<Student> findById(int id) {

        return Optional.ofNullable(
            entityManager.find(Student.class, id)
        );
    }

    // UPDATE
    public void update(Student student) {

        entityManager.merge(student);
    }

    // DELETE
    public void delete(int id) {

        Student student = entityManager.find(Student.class, id);

        if (student != null) {

            entityManager.remove(student);
        }
    }
}
```

### Understand each EntityManager operation

**1. CREATE - persist()**

```java
entityManager.persist(student);
```

Suppose we pass:

```java
Student student =
    new Student("Arun", "CSE", 85);
```

Hibernate generates an INSERT query when the persistence context is flushed.

Conceptually:

```sql
INSERT INTO students(name, department, marks)
VALUES ('Arun', 'CSE', 85);
```

**2. READ - find()**

```java
entityManager.find(Student.class, 1);
```

This retrieves the student whose primary key is 1.

Conceptually:

```sql
SELECT * FROM students WHERE id = 1;
```

**3. READ ALL - JPQL**

```java
entityManager
    .createQuery("SELECT s FROM Student s", Student.class)
    .getResultList();
```

Notice:

```java
SELECT s FROM Student s
```

This is JPQL, not SQL.

JPQL operates on entity names and Java entity attributes, rather than directly on table and column names.

**4. UPDATE - merge()**

```java
entityManager.merge(student);
```

This merges the state of a detached entity into the current persistence context.

Hibernate generates an UPDATE query as necessary when changes are flushed.

For managed entities, another approach is to retrieve the object and modify its fields. JPA automatically detects those changes (dirty checking).

**5. DELETE - remove()**

```java
Student student = entityManager.find(Student.class, id);

entityManager.remove(student);
```

First, we retrieve the entity.

Then, we mark it for deletion.

Hibernate executes the DELETE operation when the persistence context is flushed.

## Step 5 - Create Service Layer

**StudentService.java**

```java
package com.example.service;

import java.util.List;
import java.util.Optional;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.example.model.Student;
import com.example.repository.StudentRepository;

@Service
@Transactional
public class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {

        this.repository = repository;
    }

    // CREATE
    public void addStudent(Student student) {

        repository.save(student);
    }

    // READ ALL
    @Transactional(readOnly = true)
    public List<Student> getAllStudents() {

        return repository.findAll();
    }

    // READ BY ID
    @Transactional(readOnly = true)
    public Student getStudentById(int id) {

        return repository.findById(id)
                .orElseThrow(() ->
                    new RuntimeException("Student not found"));
    }

    // UPDATE
    public void updateStudent(int id, Student updatedStudent) {

        Student existingStudent = repository.findById(id)
                .orElseThrow(() ->
                    new RuntimeException("Student not found"));

        existingStudent.setName(updatedStudent.getName());

        existingStudent.setDepartment(updatedStudent.getDepartment());

        existingStudent.setMarks(updatedStudent.getMarks());

        // Existing entity is managed.
        // Hibernate detects changes and updates the database.
    }

    // DELETE
    public void deleteStudent(int id) {

        repository.delete(id);
    }
}
```

### Why do we use @Transactional?

This is extremely important when working with JPA.

```java
@Transactional
```

It tells Spring to manage database transactions around the method.

For example, consider:

```java
public void updateStudent(int id, Student updatedStudent) {

    Student existingStudent = repository.findById(id)
            .orElseThrow();

    existingStudent.setName(updatedStudent.getName());

    existingStudent.setMarks(updatedStudent.getMarks());
}
```

The entity is managed by the current JPA persistence context.

When the transaction commits, Hibernate detects the changed values and generates an UPDATE query.

We don't need to explicitly call:

```java
entityManager.update();
```

There is no standard JPA `update()` method.

`@Transactional` also ensures that database changes can be rolled back if an unchecked exception occurs.

## Step 6 - Create REST Controller

**StudentController.java**

```java
package com.example.controller;

import java.util.List;

import org.springframework.web.bind.annotation.*;

import com.example.model.Student;
import com.example.service.StudentService;

@RestController
@RequestMapping("/students")
public class StudentController {

    private final StudentService service;

    public StudentController(StudentService service) {

        this.service = service;
    }

    // CREATE
    @PostMapping
    public String create(@RequestBody Student student) {

        service.addStudent(student);

        return "Student inserted successfully";
    }

    // READ ALL
    @GetMapping
    public List<Student> getAll() {

        return service.getAllStudents();
    }

    // READ BY ID
    @GetMapping("/{id}")
    public Student getById(@PathVariable int id) {

        return service.getStudentById(id);
    }

    // UPDATE
    @PutMapping("/{id}")
    public String update(
            @PathVariable int id,
            @RequestBody Student student) {

        service.updateStudent(id, student);

        return "Student updated successfully";
    }

    // DELETE
    @DeleteMapping("/{id}")
    public String delete(@PathVariable int id) {

        service.deleteStudent(id);

        return "Student deleted successfully";
    }
}
```

## Step 7 - Main Application

**StudentApplication.java**

```java
package com.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StudentApplication {

    public static void main(String[] args) {

        SpringApplication.run(StudentApplication.class, args);
    }
}
```

Spring Boot initializes the IoC container, scans the components, configures JPA and injects dependencies.

Our Spring ORM CRUD application is complete!

## Step 8 - Test using Postman

Run the application and test these endpoints.

**1. Create student**
(POST) `/students`

```json
{
  "name": "Arun",
  "department": "CSE",
  "marks": 85
}
```

---

**2. Read all students**
(GET) `/students`

```json
[
  {
    "id": 1,
    "name": "Arun",
    "department": "CSE",
    "marks": 85.0
  }
]
```

---

**3. Read student by ID**
(GET) `/students/1`

---

**4. Update student**
(PUT) `/students/1`

```json
{
  "name": "Arun Kumar",
  "department": "IT",
  "marks": 95
}
```

---

**5. Delete student**
(DELETE) `/students/1`

---

# 6. Example 2 - Complete CRUD using Spring Data JPA

Now let's implement exactly the same Student Management application using Spring Data JPA.

The major difference is in the repository layer.

In Spring ORM, we manually implemented:

```java
entityManager.persist(student);

entityManager.find(Student.class, id);

entityManager.merge(student);

entityManager.remove(student);
```

In Spring Data JPA, we don't implement these operations ourselves.

We simply extend `JpaRepository`.

## Step 1 - Dependencies

Use the same Maven dependencies from the previous example:

- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `mysql-connector-j`

The MySQL configuration in `application.properties` also remains the same.

## Step 2 - Student Entity

Use exactly the same `Student.java` entity from the previous example.

```java
@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String name;
    private String department;
    private double marks;

    public Student() {
    }

    public Student(String name, String department, double marks) {
        this.name = name;
        this.department = department;
        this.marks = marks;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }

    public double getMarks() {
        return marks;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public void setMarks(double marks) {
        this.marks = marks;
    }
}
```

## Step 3 - Create StudentRepository

This is where Spring Data JPA makes things easier.

**StudentRepository.java**

```java
package com.example.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import com.example.model.Student;

@Repository
public interface StudentRepository
        extends JpaRepository<Student, Integer> {

}
```

Look carefully:

```java
JpaRepository<Student, Integer>
```

It accepts two generic parameters:

- `Student` - the entity type.
- `Integer` - the primary key type.

Because our Student entity has an integer ID, we use `Integer`.

### What happens internally?

We haven't implemented any methods.

However, Spring Data JPA provides an implementation of this repository interface when the application starts.

It creates a proxy implementation that delegates database operations to the underlying JPA infrastructure.

For example:

```java
StudentRepository repository;
```

You can call:

```java
repository.save(student);

repository.findAll();

repository.findById(1);

repository.deleteById(1);
```

All these methods are already available.

## Step 4 - Understand the inherited CRUD methods

`JpaRepository` inherits methods from `CrudRepository` and `PagingAndSortingRepository` through its interface hierarchy.

Some commonly used methods:

| Method | Purpose |
| --- | --- |
| `save(entity)` | Insert or update an entity |
| `saveAll(entities)` | Save multiple entities |
| `findAll()` | Retrieve all records |
| `findById(id)` | Retrieve a record by primary key |
| `existsById(id)` | Check whether a record exists |
| `count()` | Count records |
| `deleteById(id)` | Delete by primary key |
| `delete(entity)` | Delete a particular entity |
| `deleteAll()` | Delete all records |

You don't write their implementations.

## Step 5 - Create StudentService

Now we use the repository methods directly.

**StudentService.java**

```java
package com.example.service;

import java.util.List;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.example.model.Student;
import com.example.repository.StudentRepository;

@Service
@Transactional
public class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {

        this.repository = repository;
    }

    // CREATE
    public Student addStudent(Student student) {

        return repository.save(student);
    }

    // READ ALL
    @Transactional(readOnly = true)
    public List<Student> getAllStudents() {

        return repository.findAll();
    }

    // READ BY ID
    @Transactional(readOnly = true)
    public Student getStudentById(int id) {

        return repository.findById(id)
                .orElseThrow(() ->
                    new RuntimeException("Student not found"));
    }

    // UPDATE
    public Student updateStudent(int id, Student updatedStudent) {

        Student existingStudent = repository.findById(id)
                .orElseThrow(() ->
                    new RuntimeException("Student not found"));

        existingStudent.setName(updatedStudent.getName());

        existingStudent.setDepartment(updatedStudent.getDepartment());

        existingStudent.setMarks(updatedStudent.getMarks());

        return repository.save(existingStudent);
    }

    // DELETE
    public void deleteStudent(int id) {

        if (!repository.existsById(id)) {
            throw new RuntimeException("Student not found");
        }

        repository.deleteById(id);
    }
}
```

### Understand how CRUD works here

**1. CREATE - save()**

```java
repository.save(student);
```

Spring Data JPA checks whether the entity is new and performs the appropriate persistence operation.

For a new student, it generally performs an INSERT.

**2. READ ALL - findAll()**

```java
repository.findAll();
```

Returns all Student records.

**3. READ BY ID - findById()**

```java
repository.findById(1);
```

Returns an `Optional<Student>`.

We use:

```java
.orElseThrow(() ->
    new RuntimeException("Student not found"));
```

If the student doesn't exist, an exception is thrown.

**4. UPDATE - save()**

```java
Student existingStudent = repository.findById(id)
        .orElseThrow();

existingStudent.setName(updatedStudent.getName());

existingStudent.setMarks(updatedStudent.getMarks());

repository.save(existingStudent);
```

Notice something important:

We use `save()` for both INSERT and UPDATE.

Why?

- New entity → INSERT.
- Existing entity → UPDATE (subject to JPA entity-state detection and the entity's identifier mapping).

**5. DELETE - deleteById()**

```java
repository.deleteById(id);
```

Spring Data JPA handles the database deletion through the JPA provider.

## Step 6 - Create StudentController

The controller remains almost identical.

```java
package com.example.controller;

import java.util.List;

import org.springframework.web.bind.annotation.*;

import com.example.model.Student;
import com.example.service.StudentService;

@RestController
@RequestMapping("/students")
public class StudentController {

    private final StudentService service;

    public StudentController(StudentService service) {

        this.service = service;
    }

    // CREATE
    @PostMapping
    public Student create(@RequestBody Student student) {

        return service.addStudent(student);
    }

    // READ ALL
    @GetMapping
    public List<Student> getAll() {

        return service.getAllStudents();
    }

    // READ BY ID
    @GetMapping("/{id}")
    public Student getById(@PathVariable int id) {

        return service.getStudentById(id);
    }

    // UPDATE
    @PutMapping("/{id}")
    public Student update(
            @PathVariable int id,
            @RequestBody Student student) {

        return service.updateStudent(id, student);
    }

    // DELETE
    @DeleteMapping("/{id}")
    public String delete(@PathVariable int id) {

        service.deleteStudent(id);

        return "Student deleted successfully";
    }
}
```

## Step 7 - Main Application

**StudentApplication.java**

```java
@SpringBootApplication
public class StudentApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            StudentApplication.class, args
        );
    }
}
```

That's it!

Our Spring Data JPA CRUD application is complete.

## Step 8 - Test using Postman

**CREATE**
(POST) `/students`

```json
{
  "name": "Priya",
  "department": "CSE",
  "marks": 90
}
```

**READ ALL**
(GET) `/students`

**READ BY ID**
(GET) `/students/1`

**UPDATE**
(PUT) `/students/1`

```json
{
  "name": "Priya Sharma",
  "department": "IT",
  "marks": 95
}
```

**DELETE**
(DELETE) `/students/1`

You can use exactly the same database, entity, controller and application configuration for both approaches. Only the repository implementation and the corresponding service calls need to change.

---

# 7. Important additional feature of Spring Data JPA - Custom finder methods

This is another major advantage of Spring Data JPA.

Suppose we want to find students by department.

In Spring ORM, we could write JPQL ourselves:

```java
public List<Student> findByDepartment(String department) {

    return entityManager.createQuery(
        "SELECT s FROM Student s WHERE s.department = :dept",
        Student.class
    )
    .setParameter("dept", department)
    .getResultList();
}
```

In Spring Data JPA, we can simply declare a method in the interface.

**StudentRepository.java**

```java
@Repository
public interface StudentRepository
        extends JpaRepository<Student, Integer> {

    List<Student> findByDepartment(String department);

    List<Student> findByName(String name);

    List<Student> findByMarksGreaterThan(double marks);

    List<Student> findByDepartmentAndMarksGreaterThan(
        String department, double marks
    );

    List<Student> findByNameContaining(String name);
}
```

You don't implement these methods!

Spring Data JPA derives queries from method names.

For example:

```java
findByDepartment("CSE");
```

Conceptually generates:

```sql
SELECT * FROM students
WHERE department = 'CSE';
```

Another example:

```java
findByMarksGreaterThan(80);
```

Conceptually:

```sql
SELECT * FROM students
WHERE marks > 80;
```

### Common derived query keywords

| Keyword | Meaning |
| --- | --- |
| `findBy` | Find records |
| `And` | AND condition |
| `Or` | OR condition |
| `GreaterThan` | Greater than |
| `LessThan` | Less than |
| `Between` | Between two values |
| `Containing` | Contains text |
| `StartingWith` | Starts with |
| `EndingWith` | Ends with |
| `OrderBy` | Sort records |
| `IsNull` | Check NULL |
| `Distinct` | Unique records |
| `IgnoreCase` | Case-insensitive comparison |
| `CountBy` | Count matching records |
| `ExistsBy` | Check matching records |

Example:

```java
List<Student> findByDepartmentOrderByMarksDesc(String department);
```

Finds students in a particular department and sorts them by marks in descending order.

This is one of the biggest advantages of Spring Data JPA.

# 8. What is the actual difference in repository implementation?

Let's compare the most important part side by side.

**Spring ORM - Manual CRUD**

```java
@Repository
public class StudentRepository {

    @PersistenceContext
    private EntityManager em;

    public void save(Student s) {
        em.persist(s);
    }

    public Student find(int id) {
        return em.find(Student.class, id);
    }

    public void delete(int id) {
        Student s = em.find(Student.class, id);
        if (s != null) {
            em.remove(s);
        }
    }
}
```

You write the implementation using EntityManager.

---

**Spring Data JPA - Automatic CRUD**

```java
@Repository
public interface StudentRepository
        extends JpaRepository<Student, Integer> {

    List<Student> findByDepartment(String department);

}
```

Spring generates the implementation and provides standard CRUD methods.

# 9. How should you choose between them?

| Situation | Recommended approach |
| --- | --- |
| Normal CRUD application | Spring Data JPA |
| Standard database operations | Spring Data JPA |
| Complex custom persistence logic | JPA EntityManager or custom repository implementation |
| Need fine-grained persistence control | Spring ORM with EntityManager |
| Want less boilerplate | Spring Data JPA |
| Need custom JPQL queries | Either approach |

**In most modern Spring Boot projects, Spring Data JPA is the common choice.**

You can also combine both approaches: use `JpaRepository` for normal CRUD operations and inject `EntityManager` into a custom repository implementation for specialized queries.

# 10. Final concepts to remember

**Spring ORM**

(You implement CRUD)

- `@Entity` maps Java classes to tables.
- `@PersistenceContext` injects EntityManager.
- `EntityManager.persist()` inserts.
- `EntityManager.find()` retrieves.
- Modify managed entity or use `merge()` to update.
- `EntityManager.remove()` deletes.
- `@Transactional` manages transactions.

---

**Spring Data JPA**

(Spring provides CRUD implementations)

- `@Entity` maps Java classes to tables.
- `JpaRepository` provides standard CRUD methods.
- `save()` inserts or updates.
- `findAll()` retrieves all.
- `findById()` retrieves by ID.
- `deleteById()` deletes by ID.
- Derived query methods generate queries automatically.

## 11. Check your understanding

**ORM vs Spring Data quiz** (/7 answered)

**My suggested learning order:** Spring IoC → Dependency Injection → Spring ORM with EntityManager → Spring Data JPA → Custom repository queries → Spring Boot REST CRUD.

If you understand the two Student CRUD implementations above, you'll be able to recognize exactly what happens in the repository layer of most Spring Boot applications.

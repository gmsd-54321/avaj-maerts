# selenium mcqs

### ChatGPT

# Selenium TestNG - Annotations, Execution Flow, Assertions & 30 MCQs

## 1. TestNG annotations - Complete order

TestNG annotations control the execution sequence of test cases, setup methods and teardown methods.

### A. All TestNG annotations

| Annotation | Execution purpose |
| --- | --- |
| `@BeforeSuite` | Executes once before all tests in the entire suite. |
| `@BeforeTest` | Executes before all test methods inside a `<test>` tag in XML. |
| `@BeforeClass` | Executes once before the first test method of a class. |
| `@BeforeMethod` | Executes before every `@Test` method. |
| `@Test` | Marks a method as a test case. |
| `@AfterMethod` | Executes after every `@Test` method. |
| `@AfterClass` | Executes once after all test methods in a class. |
| `@AfterTest` | Executes after all test methods belonging to a `<test>` tag. |
| `@AfterSuite` | Executes once after the entire test suite finishes. |

### B. TestNG execution order

## Execution flow

**@BeforeSuite**

**@BeforeTest**

**@BeforeClass**

**@BeforeMethod**

**@Test - Test Case 1**

**@AfterMethod**

**@BeforeMethod → @Test 2 → @AfterMethod**

**@AfterClass**

**@AfterTest**

**@AfterSuite**

**Important:** This is the standard flow when the suite contains one XML `<test>` and one test class. With multiple classes or XML `<test>` blocks, TestNG follows the suite and class hierarchy.

### C. Practical example

```java
import org.testng.annotations.*;

public class LoginTest {

    @BeforeSuite
    public void beforeSuite() {
        System.out.println("Before Suite");
    }

    @BeforeTest
    public void beforeTest() {
        System.out.println("Before Test");
    }

    @BeforeClass
    public void beforeClass() {
        System.out.println("Before Class");
    }

    @BeforeMethod
    public void beforeMethod() {
        System.out.println("Before Method");
    }

    @Test
    public void loginTest() {
        System.out.println("Login Test");
    }

    @Test
    public void logoutTest() {
        System.out.println("Logout Test");
    }

    @AfterMethod
    public void afterMethod() {
        System.out.println("After Method");
    }

    @AfterClass
    public void afterClass() {
        System.out.println("After Class");
    }

    @AfterTest
    public void afterTest() {
        System.out.println("After Test");
    }

    @AfterSuite
    public void afterSuite() {
        System.out.println("After Suite");
    }
}
```

**Expected execution sequence:**

```text
Before Suite
Before Test
Before Class

Before Method
Login Test
After Method

Before Method
Logout Test
After Method

After Class
After Test
After Suite
```

---

## 2. Additional important TestNG annotations

| Annotation | Purpose |
| --- | --- |
| `@Test(priority=1)` | Defines execution priority. Lower priority executes first. |
| `@Test(enabled=false)` | Disables the test case. |
| `@Test(invocationCount=3)` | Executes the same test 3 times. |
| `@Test(timeOut=2000)` | Maximum execution time of 2 seconds. |
| `@Test(dependsOnMethods="login")` | Executes only after the dependent method succeeds. |
| `@Test(groups="smoke")` | Assigns a test to a group. |
| `@BeforeGroups` | Executes before the first method belonging to specified groups. |
| `@AfterGroups` | Executes after the last method belonging to specified groups. |
| `@DataProvider` | Supplies multiple sets of test data. |
| `@Parameters` | Receives parameters from testng.xml. |
| `@Factory` | Creates test class instances dynamically. |
| `@Listeners` | Registers TestNG listeners. |

### Example: Priority, dependency and invocation count

```java
@Test(priority = 1)
public void login() {
    System.out.println("Login");
}

@Test(priority = 2, dependsOnMethods = "login")
public void dashboard() {
    System.out.println("Dashboard");
}

@Test(invocationCount = 3)
public void search() {
    System.out.println("Search");
}

@Test(enabled = false)
public void payment() {
    System.out.println("Payment");
}
```

**Remember:**

- Priority: Controls execution order.
- Dependency: Controls execution based on another method.
- Invocation count: Repeats execution.
- Enabled false: Skips execution.

---

## 3. Hard Assertions in TestNG

Hard assertions are provided by the `org.testng.Assert` class.

**Definition:** When a hard assertion fails, the execution of the current test method stops immediately. Remaining statements in that test method will not execute.

### Important hard assertion methods

| Method | Purpose |
| --- | --- |
| `Assert.assertEquals(actual, expected)` | Checks whether two values are equal. |
| `Assert.assertNotEquals(a, b)` | Checks whether values are different. |
| `Assert.assertTrue(condition)` | Checks whether condition is true. |
| `Assert.assertFalse(condition)` | Checks whether condition is false. |
| `Assert.assertNull(object)` | Checks whether object is null. |
| `Assert.assertNotNull(object)` | Checks whether object is not null. |
| `Assert.fail()` | Forces assertion failure. |

### Example

```java
import org.testng.Assert;
import org.testng.annotations.Test;

public class HardAssertionTest {

    @Test
    public void testLogin() {

        System.out.println("Step 1");

        Assert.assertEquals("Admin", "Admin");

        System.out.println("Step 2");

        Assert.assertEquals("Google", "Amazon");

        System.out.println("Step 3");
    }
}
```

**Output:**

```text
Step 1
Step 2
Test Failed
```

`Step 3` will not execute because the second assertion fails.

---

## 4. Soft Assertions in TestNG

Soft assertions are provided by the `org.testng.asserts.SoftAssert` class.

**Definition:** Soft assertions allow the test method to continue execution even when an assertion fails. All assertion failures are collected and reported when `assertAll()` is called.

### Example

```java
import org.testng.asserts.SoftAssert;
import org.testng.annotations.Test;

public class SoftAssertionTest {

    @Test
    public void testLogin() {

        SoftAssert sa = new SoftAssert();

        System.out.println("Step 1");

        sa.assertEquals("Admin", "User");

        System.out.println("Step 2");

        sa.assertEquals("Google", "Amazon");

        System.out.println("Step 3");

        sa.assertTrue(false);

        System.out.println("Step 4");

        sa.assertAll();
    }
}
```

**Execution:**

```text
Step 1
Step 2
Step 3
Step 4
Test Failed
```

All three failed assertions are reported at `assertAll()`.

(Important exam point)

If `assertAll()` is not called, collected soft assertion failures are not reported to TestNG, and the test may be marked as passed.

### Hard vs Soft Assertions

| Hard Assertion | Soft Assertion |
| --- | --- |
| Uses `Assert` class. | Uses `SoftAssert` class. |
| Stops execution immediately on failure. | Continues execution after failure. |
| Does not require `assertAll()`. | Requires `assertAll()`. |
| Suitable for critical validations. | Suitable for multiple independent validations. |
| Failure is reported immediately. | Failures are reported at `assertAll()`. |

---

# 5. TestNG - 30 MCQ Practice Questions

Choose your answer for each question. Questions include code output, annotation order, assertions and tricky scenarios.

**TestNG MCQ Assessment** (/30 answered)

## 6. Last-minute revision - Important exam points

1. `@BeforeSuite` → `@BeforeTest` → `@BeforeClass` → `@BeforeMethod` → `@Test`.
2. Teardown order is the reverse: `@AfterMethod` → `@AfterClass` → `@AfterTest` → `@AfterSuite`.
3. `@BeforeMethod` and `@AfterMethod` execute for every test invocation.
4. `@BeforeClass` and `@AfterClass` execute once per class.
5. Lower priority number executes first.
6. Default priority is `0`.
7. `enabled=false` skips a test.
8. `invocationCount` specifies the number of executions.
9. `dependsOnMethods` establishes dependency.
10. Hard assertion stops the current test method.
11. Soft assertion continues execution.
12. `assertAll()` is mandatory to report soft assertion failures.
13. `@DataProvider` supplies multiple data sets.
14. `@Parameters` reads values from XML.
15. `@Factory` creates test class instances dynamically.

### ChatGPT

# Selenium TestNG - 30 Code-Based MCQs

(Advanced Practice) (Code Output + Tricky Questions)

These questions focus on actual Java code, TestNG annotation execution order, hard assertions, soft assertions, priorities, dependencies, invocation counts and groups.

**Instructions:** Predict the output or identify the correct execution behaviour. Assume TestNG is configured correctly and test methods run sequentially unless stated otherwise.

### ChatGPT

# Selenium WebDriver + TestNG - Infosys Assessment Preparation

## 1. Selenium Features

- Open-source automation testing tool.
- Supports multiple programming languages: Java, Python, C#, JavaScript, Ruby.
- Supports multiple browsers: Chrome, Firefox, Edge, Safari.
- Supports cross-browser testing.
- Supports parallel test execution.
- Supports integration with TestNG, JUnit, Maven, Jenkins.
- Supports web application testing.
- Supports locating web elements using different locators.

## 2. TestNG Overview

- Generates HTML reports after test execution.
- Supports grouping and prioritization of test cases.
- Supports data-driven testing using `@DataProvider`.
- Supports parallel execution of test methods, classes and tests.
- Supports test dependencies.
- Supports annotations for test setup and teardown.

### TestNG annotation execution order

| Annotation | Purpose |
| --- | --- |
| `@BeforeSuite` | Before entire suite execution |
| `@BeforeTest` | Before XML `<test>` execution |
| `@BeforeClass` | Before first test method in class |
| `@BeforeMethod` | Before every test method |
| `@Test` | Executes test case |
| `@AfterMethod` | After every test method |
| `@AfterClass` | After all methods in class |
| `@AfterTest` | After XML `<test>` execution |
| `@AfterSuite` | After entire suite execution |

## 3. Selenium Locators

| Locator | Syntax |
| --- | --- |
| ID | `By.id("username")` |
| Name | `By.name("username")` |
| Class name | `By.className("login")` |
| Link text | `By.linkText("Login")` |
| Partial link text | `By.partialLinkText("Log")` |
| Tag name | `By.tagName("input")` |

### CSS Selectors

| Type | Syntax | Example |
| --- | --- | --- |
| Tag + ID | `tag#id` | `input#username` |
| Tag + Class | `tag.class` | `input.login` |
| Tag + Attribute | `tag[attribute='value']` | `input[type='text']` |
| Tag + Class + Attribute | `tag.class[attribute='value']` | `input.login[type='text']` |

### XPath

- Absolute XPath: `/html/body/div/input`
- Relative XPath: `//input[@id='username']`
- Text XPath: `//button[text()='Login']`
- Contains: `//input[contains(@id,'user')]`
- Starts-with: `//input[starts-with(@id,'user')]`

## 4. WebDriver Methods

| Method | Purpose | Example |
| --- | --- | --- |
| `get()` | Opens a URL | `driver.get("https://google.com");` |
| `navigate()` | Browser navigation | `driver.navigate().back();` |
| `getTitle()` | Returns page title | `driver.getTitle();` |
| `getCurrentUrl()` | Returns current URL | `driver.getCurrentUrl();` |
| `getPageSource()` | Returns page HTML source | `driver.getPageSource();` |
| `findElement()` | Finds first matching element | `driver.findElement(By.id("user"));` |
| `findElements()` | Returns all matching elements as a List | `driver.findElements(By.tagName("input"));` |
| `getWindowHandles()` | Returns handles of all open windows | `driver.getWindowHandles();` |
| `close()` | Closes current browser window | `driver.close();` |
| `quit()` | Closes all browser windows and ends session | `driver.quit();` |

### Navigation snippets

```java
driver.navigate().to("https://google.com");
driver.navigate().back();
driver.navigate().forward();
driver.navigate().refresh();
```

### findElement vs findElements

```java
WebElement element =
    driver.findElement(By.id("username"));
```

Returns one matching element. Throws `NoSuchElementException` if no match exists.

```java
List<WebElement> elements =
    driver.findElements(By.tagName("input"));
```

Returns a list of matching elements. Returns an empty list if no match exists.

## 5. Interacting with Textboxes

```java
WebElement username =
    driver.findElement(By.id("username"));

username.sendKeys("admin");

username.clear();

username.sendKeys("user123");

String value = username.getAttribute("value");

username.getText();
```

- `sendKeys()` - Enters text.
- `clear()` - Clears existing text.
- `getAttribute()` - Retrieves an HTML attribute value.
- `getText()` - Retrieves visible text.

## 6. Interacting with Buttons

```java
WebElement button =
    driver.findElement(By.id("login"));

button.click();

boolean status = button.isDisplayed();

boolean enabled = button.isEnabled();

boolean selected = button.isSelected();
```

- `click()` - Clicks the element.
- `isDisplayed()` - Checks visibility.
- `isEnabled()` - Checks whether element is enabled.
- `isSelected()` - Checks selection state, commonly for checkboxes and radio buttons.

## 7. Hard Assertions - TestNG

Import:

```java
import org.testng.Assert;
```

| Assertion | Purpose |
| --- | --- |
| `assertTrue(condition)` | Passes if condition is true |
| `assertFalse(condition)` | Passes if condition is false |
| `assertNull(object)` | Passes if object is null |
| `assertNotNull(object)` | Passes if object is not null |
| `assertEquals(actual, expected)` | Passes if values are equal |

Example:

```java
Assert.assertTrue(driver.getTitle().contains("Google"));
Assert.assertFalse(driver.getTitle().isEmpty());
Assert.assertNull(null);
Assert.assertNotNull(driver.getCurrentUrl());
Assert.assertEquals(10, 10);
```

**Execution:** If a hard assertion fails, the remaining statements in the current test method are not executed.

**When to use:** Critical validations, such as verifying successful login or confirming that a required page has loaded.

## 8. Soft Assertions - TestNG

Import:

```java
import org.testng.asserts.SoftAssert;
```

Example:

```java
SoftAssert sa = new SoftAssert();

sa.assertTrue(true);
sa.assertFalse(false);
sa.assertNull(null);
sa.assertNotNull("Selenium");
sa.assertEquals("Java", "Java");

sa.assertAll();
```

**Execution:** Even if an assertion fails, the remaining statements execute. All collected failures are reported when `assertAll()` is called.

**When to use:** When multiple independent validations need to be checked in one test case, such as validating several fields on a page.

**Important:** If `assertAll()` is omitted, the collected soft assertion failures are not reported to TestNG.

---

# 9. Infosys TestNG + Selenium - 30 Code-Based MCQs

Assume necessary imports, WebDriver initialization and valid web elements wherever not explicitly shown. Each question contains its answer immediately after the options.

### Q1. Identify the output.

```java
@Test
public void test() {
    System.out.println("Start");

    Assert.assertEquals(10, 20);

    System.out.println("End");
}
```

A. Start End

B. End

C. Start

D. Compilation error

**Answer: C. Start**

Reason: Hard assertion fails, so the next statement is not executed.

---

### Q2. Identify the output.

```java
@Test
public void test() {

    SoftAssert sa = new SoftAssert();

    System.out.println("A");

    sa.assertEquals(10, 20);

    System.out.println("B");

    sa.assertAll();

    System.out.println("C");
}
```

A. A B C

B. A B

C. A only

D. B C

**Answer: B. A B**

Reason: `assertAll()` reports the collected failure and stops execution of the current method.

---

### Q3. What is the output?

```java
@BeforeMethod
public void setup() {
    System.out.println("Before");
}

@Test
public void test1() {
    System.out.println("Test1");
}

@Test
public void test2() {
    System.out.println("Test2");
}

@AfterMethod
public void teardown() {
    System.out.println("After");
}
```

A.

```text
Before
Test1
After
Before
Test2
After
```

B.

```text
Before
Test1
Test2
After
```

C.

```text
Test1
Test2
Before
After
```

D.

```text
Before
After
Test1
Test2
```

**Answer: A**

Reason: BeforeMethod and AfterMethod execute around each test method.

---

### Q4. What is the output order?

```java
@BeforeSuite
public void a() {
    System.out.println("1");
}

@BeforeTest
public void b() {
    System.out.println("2");
}

@BeforeClass
public void c() {
    System.out.println("3");
}

@BeforeMethod
public void d() {
    System.out.println("4");
}

@Test
public void e() {
    System.out.println("5");
}

@AfterMethod
public void f() {
    System.out.println("6");
}

@AfterClass
public void g() {
    System.out.println("7");
}

@AfterTest
public void h() {
    System.out.println("8");
}

@AfterSuite
public void i() {
    System.out.println("9");
}
```

A. 1 2 3 4 5 6 7 8 9

B. 9 8 7 6 5 4 3 2 1

C. 1 3 2 4 5 6 7 9 8

D. 2 1 3 5 4 6 7 8 9

**Answer: A**

---

### Q5. What happens?

```java
@Test(priority = 3)
public void testA() {
    System.out.println("A");
}

@Test(priority = 1)
public void testB() {
    System.out.println("B");
}

@Test(priority = 2)
public void testC() {
    System.out.println("C");
}
```

A. A B C

B. C B A

C. B C A

D. Random order

**Answer: C. B C A**

---

### Q6. What happens when this code executes?

```java
@Test(enabled = false)
public void test1() {
    System.out.println("One");
}

@Test
public void test2() {
    System.out.println("Two");
}
```

A. One Two

B. One

C. Two

D. No output

**Answer: C. Two**

---

### Q7. What is the output?

```java
@Test(invocationCount = 3)
public void test() {
    System.out.println("Hello");
}
```

A. Hello

B. Hello Hello

C. Hello Hello Hello

D. Compilation error

**Answer: C. Hello Hello Hello**

---

### Q8. Identify the correct output.

```java
@Test
public void login() {
    System.out.println("Login");
}

@Test(dependsOnMethods = "login")
public void dashboard() {
    System.out.println("Dashboard");
}
```

A. Dashboard Login

B. Login Dashboard

C. Dashboard only

D. Compilation error

**Answer: B. Login Dashboard**

---

### Q9. What happens?

```java
@Test
public void login() {
    Assert.fail();
}

@Test(dependsOnMethods = "login")
public void dashboard() {
    System.out.println("Dashboard");
}
```

A. Dashboard executes

B. Login passes

C. Dashboard is skipped

D. Both pass

**Answer: C. Dashboard is skipped**

---

### Q10. What is the result?

```java
WebElement element =
    driver.findElement(By.id("username"));

element.sendKeys("Admin");

element.clear();

element.sendKeys("Test");

System.out.println(element.getAttribute("value"));
```

A. Admin

B. Test

C. AdminTest

D. Empty string

**Answer: B. Test**

---

### Q11. What happens if the locator does not match any element?

```java
WebElement element =
    driver.findElement(By.id("invalid"));
```

A. Returns null

B. Returns an empty list

C. Throws NoSuchElementException

D. Returns false

**Answer: C. Throws NoSuchElementException**

---

### Q12. What is the output?

```java
List<WebElement> elements =
    driver.findElements(By.tagName("input"));

System.out.println(elements.size());
```

Assume there are 5 input elements.

A. 0

B. 1

C. 5

D. Compilation error

**Answer: C. 5**

---

### Q13. What happens if no matching elements exist?

```java
List<WebElement> elements =
    driver.findElements(By.id("invalid"));

System.out.println(elements.size());
```

A. Exception

B. null

C. 0

D. -1

**Answer: C. 0**

---

### Q14. What does this statement do?

```java
driver.navigate().back();
driver.navigate().forward();
driver.navigate().refresh();
```

A. Opens three different browsers

B. Goes backward, forward and refreshes the current page

C. Closes the browser

D. Changes the browser URL to null

**Answer: B**

---

### Q15. What happens?

```java
driver.close();

driver.get("https://google.com");
```

Assume the browser has only one window.

A. Google opens successfully

B. Current window closes, and the next command generally fails because the session has no active window

C. Browser refreshes

D. New session automatically starts

**Answer: B**

---

### Q16. What happens?

```java
driver.quit();

System.out.println(driver.getTitle());
```

A. Prints page title

B. Closes current window only

C. WebDriver session is terminated; subsequent driver command throws an exception

D. Refreshes the page

**Answer: C**

---

### Q17. Identify the correct CSS selector for an input element having ID `email`.

A. `#input.email`

B. `input#email`

C. `input[email]`

D. `.input#email`

**Answer: B. `input#email`**

---

### Q18. Identify the correct CSS selector.

HTML:

```html
<input class="login" type="text">
```

A. `input.login[type='text']`

B. `input#login[type='text']`

C. `input[type='login']`

D. `#input.login`

**Answer: A**

---

### Q19. Which XPath locates the button containing the exact visible text Login?

HTML:

```html
<button>Login</button>
```

A. `//button[@id='Login']`

B. `//button[text()='Login']`

C. `//input[text()='Login']`

D. `//button[contains(@id,'Login')]`

**Answer: B**

---

### Q20. Which Selenium statement retrieves the page title?

A. `driver.getCurrentUrl()`

B. `driver.getPageSource()`

C. `driver.getTitle()`

D. `driver.findElement()`

**Answer: C. `driver.getTitle()`**

---

### Q21. What does this code print?

```java
String url = driver.getCurrentUrl();

System.out.println(url);
```

A. HTML source code

B. Current browser URL

C. Page title

D. Browser window handle

**Answer: B**

---

### Q22. What does this code return?

```java
Set<String> handles = driver.getWindowHandles();

System.out.println(handles.size());
```

Assume two browser windows are open in the same session.

A. 0

B. 1

C. 2

D. 3

**Answer: C. 2**

---

### Q23. Identify the result.

```java
WebElement button =
    driver.findElement(By.id("submit"));

System.out.println(button.isEnabled());
```

Assume the button has the HTML attribute `disabled`.

A. true

B. false

C. null

D. Exception

**Answer: B. false**

---

### Q24. Identify the result.

```java
WebElement checkbox =
    driver.findElement(By.id("agree"));

System.out.println(checkbox.isSelected());
```

Assume the checkbox is checked.

A. true

B. false

C. null

D. Compilation error

**Answer: A. true**

---

### Q25. What happens?

```java
@Test
public void test() {

    Assert.assertTrue(10 > 5);

    Assert.assertFalse(10 > 5);

    System.out.println("Done");
}
```

A. Done and pass

B. Done and fail

C. Test fails, Done is not printed

D. Both assertions pass

**Answer: C**

---

### Q26. Identify the output.

```java
@Test
public void test() {

    Assert.assertNull(null);

    Assert.assertNotNull("Selenium");

    Assert.assertEquals("Java", "Java");

    System.out.println("Success");
}
```

A. Success

B. Test fails

C. NullPointerException

D. Compilation error

**Answer: A. Success**

---

### Q27. What happens?

```java
@Test
public void test() {

    SoftAssert sa = new SoftAssert();

    sa.assertEquals("Chrome", "Firefox");

    sa.assertTrue(false);

    System.out.println("Testing");

    sa.assertAll();
}
```

A. Testing is not printed

B. Testing is printed and test fails with two collected assertion failures

C. Testing is printed and test passes

D. Compilation error

**Answer: B**

---

### Q28. What happens?

```java
@Test
public void test() {

    WebElement element =
        driver.findElement(By.id("username"));

    element.sendKeys("Admin");

    Assert.assertEquals(
        element.getAttribute("value"), "Admin"
    );

    element.clear();

    System.out.println(
        element.getAttribute("value")
    );
}
```

A. Admin

B. null

C. Empty string

D. Test fails

**Answer: C. Empty string**

---

### Q29. Identify the output.

```java
@Test
public void test() {

    SoftAssert sa = new SoftAssert();

    sa.assertTrue(true);

    sa.assertFalse(false);

    sa.assertEquals(100, 100);

    sa.assertAll();

    System.out.println("Passed");
}
```

A. Test fails

B. Passed

C. No output

D. NullPointerException

**Answer: B. Passed**

---

### Q30. What is the execution result?

```java
@BeforeMethod
public void setup() {
    System.out.println("Setup");
}

@Test
public void test1() {
    System.out.println("Test1");
    Assert.fail();
}

@Test
public void test2() {
    System.out.println("Test2");
}

@AfterMethod
public void teardown() {
    System.out.println("Teardown");
}
```

Assume both tests are independent and TestNG continues after test failures.

A.

```text
Setup
Test1
```

B.

```text
Setup
Test1
Teardown
Setup
Test2
Teardown
```

C.

```text
Setup
Test1
Test2
Teardown
```

D.

```text
Test1
Test2
```

**Answer: B**

Reason: `@AfterMethod` executes even when a test fails, and TestNG proceeds to the next independent test.

---

## Important final revision points

| Concept | Remember |
| --- | --- |
| `findElement()` | Returns one WebElement or throws exception |
| `findElements()` | Returns List; empty list if no match |
| `close()` | Closes current window |
| `quit()` | Closes all windows and ends WebDriver session |
| `getTitle()` | Returns title |
| `getPageSource()` | Returns HTML source |
| `getWindowHandles()` | Returns Set of window handles |
| `clear()` | Clears textbox |
| `sendKeys()` | Enters text |
| `click()` | Clicks element |
| Hard assertion | Stops current test method on failure |
| Soft assertion | Continues and collects failures |
| `assertAll()` | Reports collected soft assertion failures |
| `@BeforeMethod` | Before each test invocation |
| `@BeforeClass` | Once per class |
| `@BeforeSuite` | Once per suite |
| `priority` | Lower number executes first |
| `invocationCount` | Repeats test execution |
| `dependsOnMethods` | Establishes dependency |

**Exam focus:** Practise identifying the exact output, especially when assertions fail, methods are repeated, locators return no elements, and browser windows are closed.

### ChatGPT

# Selenium WebDriver + TestNG - 30 More Code-Based MCQs (31-60)

(Infosys Assessment Practice) (Moderate to Advanced)

Assume necessary imports, driver initialization and valid browser setup wherever required. Each question includes the correct answer immediately after the options.

## Section 1 - TestNG Annotations and Execution Flow

### Q31. Identify the output.

```java
public class Demo {

    @BeforeClass
    public void setup() {
        System.out.println("BC");
    }

    @BeforeMethod
    public void before() {
        System.out.println("BM");
    }

    @Test
    public void test1() {
        System.out.println("T1");
    }

    @Test
    public void test2() {
        System.out.println("T2");
    }

    @AfterMethod
    public void after() {
        System.out.println("AM");
    }

    @AfterClass
    public void end() {
        System.out.println("AC");
    }
}
```

A.

```text
BC BM T1 AM BM T2 AM AC
```

B.

```text
BC BM T1 T2 AM AC
```

C.

```text
BM BC T1 AM T2 AC
```

D.

```text
BC T1 T2 AM AC
```

**Answer: A**

### Q32. What is the output?

```java
@Test(priority = -1)
public void test1() {
    System.out.println("A");
}

@Test(priority = 0)
public void test2() {
    System.out.println("B");
}

@Test(priority = 2)
public void test3() {
    System.out.println("C");
}
```

A. B A C

B. A B C

C. C B A

D. Random

**Answer: B**

### Q33. Identify the output.

```java
@Test(invocationCount = 2)
public void test1() {
    System.out.println("A");
}

@Test(invocationCount = 3)
public void test2() {
    System.out.println("B");
}
```

How many total test invocations occur?

A. 2

B. 3

C. 5

D. 6

**Answer: C. 5**

### Q34. What happens?

```java
@Test
public void register() {
    System.out.println("Register");
}

@Test(dependsOnMethods = "register")
public void login() {
    System.out.println("Login");
}

@Test(dependsOnMethods = "login")
public void dashboard() {
    System.out.println("Dashboard");
}
```

A. Login Register Dashboard

B. Register Login Dashboard

C. Dashboard Login Register

D. Random execution

**Answer: B**

### Q35. What happens when `alwaysRun=true` is used?

```java
@Test
public void login() {
    Assert.fail();
}

@Test(dependsOnMethods = "login", alwaysRun = true)
public void dashboard() {
    System.out.println("Dashboard");
}
```

A. Dashboard is always skipped

B. Dashboard executes despite the failed dependency

C. Login passes automatically

D. Compilation error

**Answer: B**

### Q36. What is the output?

```java
@BeforeMethod
public void setup() {
    System.out.println("Setup");
}

@Test(enabled = false)
public void test1() {
    System.out.println("Test1");
}

@Test
public void test2() {
    System.out.println("Test2");
}

@AfterMethod
public void teardown() {
    System.out.println("End");
}
```

A.

```text
Setup
Test1
End
Setup
Test2
End
```

B.

```text
Setup
Test2
End
```

C.

```text
Test2
End
```

D.

```text
Setup
End
```

**Answer: B**

### Q37. Identify the output.

```java
@Test
public void test1() {
    System.out.println("A");
}

@Test
public void test2() {
    System.out.println("B");
}

@Test
public void test3() {
    System.out.println("C");
}
```

Which statement is correct?

A. Methods always execute A, B, C.

B. Methods always execute C, B, A.

C. The order of independent test methods should not be assumed from source declaration order.

D. Only the first method executes.

**Answer: C**

### Q38. What happens?

```java
@Test(timeOut = 2000)
public void test() throws InterruptedException {
    Thread.sleep(1000);
    System.out.println("Success");
}
```

A. Test fails due to timeout.

B. Success is printed and test passes.

C. Compilation error.

D. Test is skipped.

**Answer: B**

### Q39. What is the output?

```java
@Test
public void test() {
    System.out.println("A");

    Assert.fail();

    System.out.println("B");
}

@AfterMethod
public void after() {
    System.out.println("C");
}
```

A. A B C

B. A only

C. A C

D. C only

**Answer: C**

### Q40. What is the result?

```java
@Test(priority = 1)
public void test1() {
    System.out.println("A");
    Assert.fail();
}

@Test(priority = 2)
public void test2() {
    System.out.println("B");
}
```

A. Only A executes.

B. A and B execute, with test1 failing.

C. Only B executes.

D. Both are skipped.

**Answer: B**

---

## Section 2 - Hard and Soft Assertions

### Q41. What is the output?

```java
@Test
public void test() {
    Assert.assertFalse(5 > 10);
    Assert.assertTrue(10 > 5);
    System.out.println("Done");
}
```

A. Done

B. Test fails

C. Compilation error

D. No output

**Answer: A**

### Q42. Identify the result.

```java
@Test
public void test() {
    Assert.assertEquals("Selenium", "selenium");
    System.out.println("Pass");
}
```

A. Pass

B. Test passes

C. Test fails and Pass is not printed

D. Compilation error

**Answer: C**

### Q43. What is the output?

```java
@Test
public void test() {
    SoftAssert sa = new SoftAssert();

    sa.assertTrue(false);

    System.out.println("One");

    sa.assertTrue(true);

    System.out.println("Two");

    sa.assertAll();

    System.out.println("Three");
}
```

A. One Two Three

B. One Two

C. One only

D. Two only

**Answer: B**

### Q44. How many assertions fail?

```java
@Test
public void test() {
    SoftAssert sa = new SoftAssert();

    sa.assertEquals(10, 10);
    sa.assertEquals(20, 30);
    sa.assertTrue(false);
    sa.assertNotNull("Java");

    sa.assertAll();
}
```

A. 1

B. 2

C. 3

D. 4

**Answer: B**

### Q45. What happens?

```java
@Test
public void test() {
    SoftAssert sa = new SoftAssert();

    sa.assertEquals(10, 20);

    Assert.assertTrue(false);

    sa.assertAll();
}
```

A. Test passes

B. `assertAll()` executes and reports both failures

C. Hard assertion fails before `assertAll()` is reached

D. Soft assertion overrides the hard assertion

**Answer: C**

### Q46. What is the output?

```java
@Test
public void test() {
    Assert.assertNotNull("Java");
    Assert.assertNull(null);
    Assert.assertEquals(100, 100);

    System.out.println("Valid");
}
```

A. Valid

B. Test fails

C. NullPointerException

D. Compilation error

**Answer: A**

### Q47. What happens?

```java
@Test
public void test() {
    SoftAssert sa = new SoftAssert();

    sa.assertEquals(1, 2);

    System.out.println("Testing");

    // assertAll() is not called
}
```

A. Test automatically fails

B. Testing is printed and the collected soft assertion failure is not reported

C. Testing is not printed

D. Compilation error

**Answer: B**

---

## Section 3 - Selenium Locators and WebElement Operations

### Q48. Which statement correctly locates this element?

```html
<input id="email" name="userEmail" class="field">
```

A. `By.className("email")`

B. `By.name("email")`

C. `By.id("email")`

D. `By.linkText("email")`

**Answer: C**

### Q49. Identify the correct locator.

```html
<a href="/login">Login Here</a>
```

A. `By.linkText("Login")`

B. `By.partialLinkText("Login")`

C. `By.id("Login Here")`

D. `By.className("Login")`

**Answer: B**

### Q50. Which CSS selector is correct?

```html
<input class="user" type="password" id="pass">
```

A. `input.user[type='password']`

B. `input#user[type='password']`

C. `input.user[type='text']`

D. `#input.password`

**Answer: A**

### Q51. Which XPath locates elements whose ID contains the word user?

```html
<input id="user123">
<input id="admin">
```

A. `//input[@id='user']`

B. `//input[contains(@id,'user')]`

C. `//input[text()='user']`

D. `//input[starts-with(@id,'admin')]`

**Answer: B**

### Q52. What is the output?

```java
WebElement element =
    driver.findElement(By.id("username"));

element.sendKeys("Admin");

element.clear();

System.out.println(element.getAttribute("value"));
```

A. Admin

B. null

C. Empty string

D. NoSuchElementException

**Answer: C**

### Q53. What happens?

```java
WebElement element =
    driver.findElement(By.id("submit"));

System.out.println(element.isDisplayed());
System.out.println(element.isEnabled());
```

Assume the element exists, is visible and disabled.

A.

```text
true
true
```

B.

```text
false
false
```

C.

```text
true
false
```

D.

```text
false
true
```

**Answer: C**

### Q54. What does this code return?

```java
List<WebElement> elements =
    driver.findElements(By.tagName("a"));

for(WebElement e : elements) {
    System.out.println(e.getText());
}
```

A. All anchor element visible text values

B. Only the first anchor element

C. All page HTML

D. All browser URLs

**Answer: A**

### Q55. Identify the output.

```java
WebElement element =
    driver.findElement(By.id("message"));

System.out.println(element.getText());
```

HTML:

```html
<div id="message">Welcome Admin</div>
```

A. message

B. Welcome Admin

C. div

D. null

**Answer: B**

---

## Section 4 - WebDriver Methods and Browser Operations

### Q56. What happens?

```java
driver.get("https://google.com");

String title = driver.getTitle();

System.out.println(title);
```

A. Prints current URL

B. Prints Google page title

C. Prints HTML source

D. Returns window handle

**Answer: B**

### Q57. What does this code do?

```java
String source = driver.getPageSource();

System.out.println(source.contains("html"));
```

A. Checks whether the page source contains the text `html`

B. Checks the page title

C. Checks whether the browser is closed

D. Returns the URL

**Answer: A**

### Q58. What is the difference?

```java
driver.close();
```

and

```java
driver.quit();
```

A. Both close only the current window.

B. close() closes current window; quit() closes all windows and terminates the session.

C. close() terminates all sessions; quit() refreshes the page.

D. Both refresh the page.

**Answer: B**

### Q59. What happens?

```java
driver.navigate().to("https://google.com");

driver.navigate().refresh();

System.out.println(driver.getCurrentUrl());
```

A. Prints Google URL

B. Prints null

C. Prints page title

D. Throws an exception because refresh cannot be used after navigate

**Answer: A**

### Q60. What is the output?

```java
Set<String> windows = driver.getWindowHandles();

System.out.println(windows.size());

driver.close();

System.out.println(driver.getWindowHandles().size());
```

Assume initially two windows are open, the current window is one of them, and closing it succeeds.

A.

```text
2
2
```

B.

```text
2
1
```

C.

```text
1
0
```

D.

```text
2
0
```

**Answer: B**

---

## Final answer key - Quick revision

| Question | Answer | Question | Answer |
| --- | --- | --- | --- |
| 31 | A | 46 | A |
| 32 | B | 47 | B |
| 33 | C | 48 | C |
| 34 | B | 49 | B |
| 35 | B | 50 | A |
| 36 | B | 51 | B |
| 37 | C | 52 | C |
| 38 | B | 53 | C |
| 39 | C | 54 | A |
| 40 | B | 55 | B |
| 41 | A | 56 | B |
| 42 | C | 57 | A |
| 43 | B | 58 | B |
| 44 | B | 59 | A |
| 45 | C | 60 | B |

**Important:** For Infosys assessments, understand why an output occurs rather than memorising answers. Pay particular attention to TestNG lifecycle methods, assertion failures, `findElement()` versus `findElements()`, browser window handling and CSS/XPath syntax.

### ChatGPT

# Selenium WebDriver + TestNG - 30 Advanced Code-Based MCQs (61-90)

(Infosys Assessment Level) (Advanced Java + Selenium + TestNG)

These questions use longer code snippets, multiple annotations, nested assertions, locator combinations, browser interactions, test dependencies and execution-flow scenarios.

**Instructions:** Read the complete code, predict the output or identify the correct behaviour. Assume required imports, valid WebDriver initialization, and valid HTML elements unless mentioned otherwise. Independent TestNG methods have no guaranteed source-code execution order unless ordering is specified.

---

## Section 1 - TestNG Annotations and Execution Flow

### Q61. Identify the exact execution sequence.

```java
public class LoginTest {

    @BeforeSuite
    public void beforeSuite() {
        System.out.println("Before Suite");
    }

    @BeforeTest
    public void beforeTest() {
        System.out.println("Before Test");
    }

    @BeforeClass
    public void beforeClass() {
        System.out.println("Before Class");
    }

    @BeforeMethod
    public void beforeMethod() {
        System.out.println("Before Method");
    }

    @Test
    public void login() {
        System.out.println("Login");
    }

    @Test
    public void verifyDashboard() {
        System.out.println("Dashboard");
    }

    @AfterMethod
    public void afterMethod() {
        System.out.println("After Method");
    }

    @AfterClass
    public void afterClass() {
        System.out.println("After Class");
    }

    @AfterTest
    public void afterTest() {
        System.out.println("After Test");
    }

    @AfterSuite
    public void afterSuite() {
        System.out.println("After Suite");
    }
}
```

Assume the two test methods execute in the order shown.

A.

```text
Before Suite
Before Test
Before Class
Before Method
Login
After Method
Before Method
Dashboard
After Method
After Class
After Test
After Suite
```

B.

```text
Before Suite
Before Test
Before Class
Before Method
Login
Dashboard
After Method
After Class
After Test
After Suite
```

C.

```text
Before Class
Before Suite
Before Test
Login
Dashboard
After Class
After Suite
```

D.

```text
Before Suite
Before Class
Before Test
Before Method
Login
Dashboard
After Method
After Test
After Class
After Suite
```

**Answer: A**

### Q62. Identify the output.

```java
public class PriorityTest {

    @Test(priority = 2)
    public void testA() {
        System.out.println("A");
    }

    @Test(priority = 1)
    public void testB() {
        System.out.println("B");
    }

    @Test(priority = 0)
    public void testC() {
        System.out.println("C");
    }

    @Test(priority = -1)
    public void testD() {
        System.out.println("D");
    }
}
```

A. A B C D

B. D C B A

C. C D B A

D. B C D A

**Answer: B**

### Q63. What is the execution behaviour?

```java
public class DependencyTest {

    @Test(priority = 1)
    public void createAccount() {
        System.out.println("Account Created");
        Assert.assertTrue(true);
    }

    @Test(priority = 2, dependsOnMethods = "createAccount")
    public void login() {
        System.out.println("Login Successful");
    }

    @Test(priority = 3, dependsOnMethods = "login")
    public void transferMoney() {
        System.out.println("Money Transferred");
    }

    @Test(priority = 4)
    public void logout() {
        System.out.println("Logout");
    }
}
```

A. All four methods execute in priority order.

B. Only createAccount and login execute.

C. All methods execute, but dependency order is random.

D. transferMoney executes before login.

**Answer: A**

### Q64. What happens when a dependency fails?

```java
public class DependencyTest {

    @Test(priority = 1)
    public void login() {
        System.out.println("Login");
        Assert.assertEquals("Admin", "User");
    }

    @Test(priority = 2, dependsOnMethods = "login")
    public void dashboard() {
        System.out.println("Dashboard");
    }

    @Test(priority = 3)
    public void contactUs() {
        System.out.println("Contact Us");
    }
}
```

A.

```text
Login
Dashboard
Contact Us
```

B.

```text
Login
Contact Us
```

C.

```text
Login
Contact Us
```

Dashboard is skipped and login fails.

D. Entire suite stops immediately.

**Answer: C**

### Q65. Predict the output.

```java
public class InvocationTest {

    @BeforeMethod
    public void setup() {
        System.out.println("Setup");
    }

    @Test(invocationCount = 3)
    public void search() {
        System.out.println("Search");
    }

    @AfterMethod
    public void teardown() {
        System.out.println("Teardown");
    }
}
```

A.

```text
Setup
Search
Teardown
Setup
Search
Teardown
Setup
Search
Teardown
```

B.

```text
Setup
Setup
Setup
Search
Search
Search
Teardown
Teardown
Teardown
```

C.

```text
Setup
Search
Search
Search
Teardown
```

D. Search executes only once.

**Answer: A**

### Q66. Identify the execution result.

```java
public class AssertionTest {

    @BeforeMethod
    public void setup() {
        System.out.println("Browser Started");
    }

    @Test
    public void testLogin() {
        System.out.println("Enter Username");
        Assert.assertTrue(false);
        System.out.println("Click Login");
    }

    @AfterMethod
    public void teardown() {
        System.out.println("Browser Closed");
    }
}
```

A.

```text
Browser Started
Enter Username
Click Login
Browser Closed
```

B.

```text
Browser Started
Enter Username
Browser Closed
```

C.

```text
Enter Username
Browser Closed
```

D. Nothing executes.

**Answer: B**

### Q67. Identify the result of the following code.

```java
public class TestDemo {

    @BeforeClass
    public void setup() {
        System.out.println("Class Setup");
    }

    @Test(enabled = false)
    public void test1() {
        System.out.println("Test 1");
    }

    @Test
    public void test2() {
        System.out.println("Test 2");
    }

    @Test
    public void test3() {
        System.out.println("Test 3");
    }

    @AfterClass
    public void teardown() {
        System.out.println("Class Teardown");
    }
}
```

A. Only Test 2 and Test 3 execute; no configuration methods execute.

B. Class Setup, Test 2, Test 3 and Class Teardown execute.

C. All three test methods execute.

D. Class Setup and Class Teardown are skipped.

**Answer: B**

### Q68. What is the result?

```java
public class TimeoutTest {

    @Test(timeOut = 1000)
    public void test() throws InterruptedException {

        System.out.println("Start");

        Thread.sleep(3000);

        System.out.println("Completed");
    }

    @AfterMethod
    public void after() {
        System.out.println("Cleanup");
    }
}
```

A. Test passes after three seconds.

B. Start and Completed print, and test passes.

C. Start prints, test fails due to timeout, and cleanup is executed.

D. Compilation error.

**Answer: C**

---

## Section 2 - Hard and Soft Assertions

### Q69. Predict the output and test result.

```java
public class AssertionDemo {

    @Test
    public void validate() {

        System.out.println("Step 1");

        Assert.assertTrue(10 > 5);

        System.out.println("Step 2");

        Assert.assertFalse(10 < 5);

        System.out.println("Step 3");

        Assert.assertEquals("Selenium", "selenium");

        System.out.println("Step 4");
    }
}
```

A. Step 1, Step 2, Step 3, Step 4 - Pass

B. Step 1, Step 2, Step 3 - Fail

C. Step 1, Step 2 - Fail

D. Step 1 only - Fail

**Answer: B**

### Q70. What is the result?

```java
public class SoftAssertionDemo {

    @Test
    public void validate() {

        SoftAssert sa = new SoftAssert();

        System.out.println("Username Validation");

        sa.assertEquals("Admin", "Admin");

        System.out.println("Password Validation");

        sa.assertEquals("12345", "54321");

        System.out.println("Dashboard Validation");

        sa.assertTrue(false);

        System.out.println("Profile Validation");

        sa.assertNotNull("User");

        sa.assertAll();

        System.out.println("Test Completed");
    }
}
```

A. All statements execute and test passes.

B. Username Validation and Password Validation execute; test fails.

C. Username Validation, Password Validation, Dashboard Validation and Profile Validation execute; test fails with two collected failures.

D. Only Username Validation executes.

**Answer: C**

### Q71. Identify the output.

```java
public class MixedAssertionTest {

    @Test
    public void test() {

        SoftAssert sa = new SoftAssert();

        sa.assertEquals(100, 200);

        System.out.println("A");

        Assert.assertTrue(false);

        System.out.println("B");

        sa.assertAll();
    }
}
```

A. A B and test fails at assertAll()

B. A only and test fails at hard assertion

C. A B and test passes

D. B only

**Answer: B**

### Q72. Which statements execute?

```java
public class AssertionTest {

    @Test
    public void test() {

        SoftAssert sa = new SoftAssert();

        sa.assertTrue(true);

        System.out.println("A");

        sa.assertTrue(false);

        System.out.println("B");

        sa.assertTrue(true);

        System.out.println("C");

        sa.assertAll();
    }
}
```

A. A B C and test passes

B. A B C and test fails

C. A only

D. B C only

**Answer: B**

### Q73. What happens?

```java
public class ValidationTest {

    @Test
    public void test() {

        String actualTitle = "Google";

        Assert.assertEquals(actualTitle, "Google");

        Assert.assertNotNull(actualTitle);

        Assert.assertTrue(actualTitle.contains("Go"));

        Assert.assertFalse(actualTitle.isEmpty());

        System.out.println("All Validations Passed");
    }
}
```

A. Test fails at assertNotNull()

B. All validations pass and the message prints

C. Test fails at assertTrue()

D. Compilation error

**Answer: B**

---

## Section 3 - Selenium Locators and WebElement Interactions

For Q74-Q80, use the following HTML:

```html
<html>
<body>

    <form id="loginForm">

        <input id="username"
               name="user"
               class="form-control"
               type="text"
               value="">

        <input id="password"
               name="pass"
               class="form-control"
               type="password">

        <button id="loginBtn"
                class="btn primary"
                type="submit">
            Login
        </button>

        <a href="/register"
           id="registerLink">

![](chatgpt-widget:4398f34d-d039-4d1b-a738-62c3b6e91e53/0)

        </div>

        <input type="checkbox"
               id="remember"
               checked>

    </form>

</body>
</html>
```

### Q74. Identify the output.

```java
public class LocatorTest {

    @Test
    public void test() {

        WebElement username =
            driver.findElement(By.id("username"));

        username.sendKeys("Admin");

        System.out.println(
            username.getAttribute("value")
        );

        username.clear();

        username.sendKeys("User");

        System.out.println(
            username.getAttribute("value")
        );
    }
}
```

A.

```text
Admin
Admin
```

B.

```text
Admin
User
```

C.

```text
User
Admin
```

D.

```text
Empty
User
```

**Answer: B**

### Q75. Which locator correctly identifies the Login button?

A. `By.className("btn primary")`

B. `By.cssSelector("button.btn.primary")`

C. `By.id("primary")`

D. `By.name("Login")`

**Answer: B**

### Q76. What happens?

```java
public class LocatorTest {

    @Test
    public void test() {

        WebElement link =
            driver.findElement(
                By.partialLinkText("Create")
            );

        System.out.println(link.getText());
    }
}
```

A. Create

B. Create Account

C. register

D. NoSuchElementException

**Answer: B**

### Q77. Identify the correct output.

```java
public class CheckboxTest {

    @Test
    public void test() {

        WebElement checkbox =
            driver.findElement(By.id("remember"));

        System.out.println(
            checkbox.isSelected()
        );

        checkbox.click();

        System.out.println(
            checkbox.isSelected()
        );
    }
}
```

A.

```text
false
true
```

B.

```text
true
false
```

C.

```text
true
true
```

D.

```text
false
false
```

**Answer: B**

### Q78. What does this code print?

```java
public class TextTest {

    @Test
    public void test() {

        WebElement element =
            driver.findElement(By.id("message"));

        System.out.println(element.getText());

        System.out.println(
            element.getAttribute("id")
        );
    }
}
```

A.

```text
message
Welcome Admin
```

B.

```text
Welcome Admin
message
```

C.

```text
Welcome Admin
null
```

D.

```text
message
message
```

**Answer: B**

### Q79. Which CSS selector correctly locates the password textbox?

A. `input#password.form-control[type='password']`

B. `input.password[type='text']`

C. `#input.password`

D. `input[name='username']`

**Answer: A**

### Q80. Identify the output.

```java
public class ElementTest {

    @Test
    public void test() {

        List<WebElement> elements =
            driver.findElements(
                By.className("form-control")
            );

        System.out.println(elements.size());

        for (WebElement e : elements) {
            System.out.println(
                e.getAttribute("type")
            );
        }
    }
}
```

A.

```text
2
text
password
```

B.

```text
2
username
password
```

C.

```text
1
text
```

D.

```text
3
text
password
submit
```

**Answer: A**

---

## Section 4 - WebDriver Methods and Browser Operations

### Q81. Identify the output.

```java
public class BrowserTest {

    @Test
    public void test() {

        driver.get("https://example.com");

        String firstURL =
            driver.getCurrentUrl();

        driver.navigate().refresh();

        String secondURL =
            driver.getCurrentUrl();

        System.out.println(
            firstURL.equals(secondURL)
        );
    }
}
```

A. true

B. false

C. null

D. Compilation error

**Answer: A**

### Q82. What happens?

```java
public class BrowserTest {

    @Test
    public void test() {

        driver.get("https://example.com");

        System.out.println(
            driver.getPageSource().contains("html")
        );

        System.out.println(
            driver.getTitle().isEmpty()
        );
    }
}
```

Assume the page source contains the HTML tag and the page title is non-empty.

A.

```text
true
true
```

B.

```text
false
false
```

C.

```text
true
false
```

D.

```text
false
true
```

**Answer: C**

### Q83. What happens when the following code executes?

```java
public class WindowTest {

    @Test
    public void test() {

        driver.get("https://example.com");

        String parent =
            driver.getWindowHandle();

        driver.switchTo().newWindow(
            WindowType.TAB
        );

        driver.get("https://google.com");

        Set<String> handles =
            driver.getWindowHandles();

        System.out.println(handles.size());

        driver.close();

        System.out.println(
            driver.getWindowHandles().size()
        );
    }
}
```

Assume both tabs open successfully.

A.

```text
1
1
```

B.

```text
2
1
```

C.

```text
2
2
```

D.

```text
1
0
```

**Answer: B**

### Q84. Identify the correct behaviour.

```java
public class WindowTest {

    @Test
    public void test() {

        driver.get("https://example.com");

        String parent =
            driver.getWindowHandle();

        driver.switchTo().newWindow(
            WindowType.TAB
        );

        driver.get("https://google.com");

        driver.close();

        driver.switchTo().window(parent);

        System.out.println(driver.getTitle());
    }
}
```

A. Prints Google title

B. Prints example.com page title

C. Throws NoSuchWindowException

D. Closes both tabs

**Answer: B**

### Q85. What happens?

```java
public class BrowserTest {

    @Test
    public void test() {

        driver.get("https://example.com");

        driver.navigate().to(
            "https://google.com"
        );

        driver.navigate().back();

        System.out.println(
            driver.getCurrentUrl()
        );
    }
}
```

A. Google URL

B. example.com URL

C. null

D. Browser closes

**Answer: B**

---

## Section 5 - Integrated Selenium + TestNG Scenarios

### Q86. Identify the execution result.

```java
public class LoginTest {

    @BeforeMethod
    public void setup() {
        System.out.println("Opening Browser");
    }

    @Test
    public void validLogin() {

        System.out.println("Entering Credentials");

        SoftAssert sa = new SoftAssert();

        sa.assertEquals("Admin", "Admin");

        System.out.println("Checking Dashboard");

        sa.assertTrue(false);

        System.out.println("Checking Profile");

        sa.assertAll();
    }

    @AfterMethod
    public void teardown() {
        System.out.println("Closing Browser");
    }
}
```

A.

```text
Opening Browser
Entering Credentials
Checking Dashboard
Checking Profile
```

Test passes.

B.

```text
Opening Browser
Entering Credentials
Checking Dashboard
Checking Profile
Closing Browser
```

Test fails.

C.

```text
Opening Browser
Entering Credentials
Checking Dashboard
```

Test fails.

D.

```text
Opening Browser
Closing Browser
```

Test passes.

**Answer: B**

### Q87. Identify the output.

```java
public class LoginTest {

    @BeforeMethod
    public void setup() {
        System.out.println("Setup");
    }

    @Test
    public void test1() {

        System.out.println("Login");

        Assert.assertEquals("Admin", "User");

        System.out.println("Dashboard");
    }

    @Test
    public void test2() {
        System.out.println("Profile");
    }

    @AfterMethod
    public void teardown() {
        System.out.println("Teardown");
    }
}
```

Assume test1 executes before test2.

A.

```text
Setup
Login
Dashboard
Teardown
Setup
Profile
Teardown
```

B.

```text
Setup
Login
Teardown
Setup
Profile
Teardown
```

C.

```text
Setup
Login
Teardown
```

D.

```text
Login
Profile
```

**Answer: B**

### Q88. What is the result?

```java
public class SearchTest {

    @Test(priority = 1)
    public void openApplication() {
        System.out.println("Application Opened");
    }

    @Test(priority = 2)
    public void searchProduct() {
        System.out.println("Product Searched");
        Assert.fail();
    }

    @Test(priority = 3)
    public void verifyProduct() {
        System.out.println("Product Verified");
    }

    @Test(priority = 4, dependsOnMethods = "searchProduct")
    public void addToCart() {
        System.out.println("Added To Cart");
    }
}
```

A. All four tests execute.

B. Application Opened, Product Searched, Product Verified. AddToCart is skipped.

C. Only Application Opened and Product Searched execute.

D. All tests are skipped.

**Answer: B**

### Q89. Identify the output.

```java
public class FormTest {

    @Test
    public void validateForm() {

        SoftAssert sa = new SoftAssert();

        WebElement username =
            driver.findElement(By.id("username"));

        username.sendKeys("Admin");

        sa.assertEquals(
            username.getAttribute("value"),
            "Admin"
        );

        WebElement password =
            driver.findElement(By.id("password"));

        password.sendKeys("12345");

        sa.assertEquals(
            password.getAttribute("value"),
            "12345"
        );

        WebElement login =
            driver.findElement(By.id("login"));

        sa.assertTrue(login.isDisplayed());

        System.out.println("Form Validation Completed");

        sa.assertAll();
    }
}
```

Assume both textboxes accept the entered values and the login button is visible.

A. Test fails with three assertion failures.

B. Form Validation Completed and test passes.

C. Form Validation Completed and test fails.

D. No output.

**Answer: B**

### Q90. Identify the execution result.

```java
public class EndToEndTest {

    @BeforeSuite
    public void startSuite() {
        System.out.println("Suite Started");
    }

    @BeforeMethod
    public void openBrowser() {
        System.out.println("Browser Opened");
    }

    @Test(priority = 1)
    public void login() {

        System.out.println("Login");

        Assert.assertTrue(true);
    }

    @Test(priority = 2, dependsOnMethods = "login")
    public void verifyHomePage() {

        System.out.println("Home Page");

        SoftAssert sa = new SoftAssert();

        sa.assertEquals("Home", "Home");

        sa.assertTrue(false);

        System.out.println("Page Validated");

        sa.assertAll();
    }

    @AfterMethod
    public void closeBrowser() {
        System.out.println("Browser Closed");
    }

    @AfterSuite
    public void endSuite() {
        System.out.println("Suite Ended");
    }
}
```

A.

```text
Suite Started
Browser Opened
Login
Browser Closed
Browser Opened
Home Page
Page Validated
Browser Closed
Suite Ended
```

Both tests pass.

B.

```text
Suite Started
Browser Opened
Login
Browser Closed
Browser Opened
Home Page
Page Validated
Browser Closed
Suite Ended
```

Login passes; verifyHomePage fails because of its soft assertion.

C.

```text
Suite Started
Browser Opened
Login
Home Page
Page Validated
Suite Ended
```

D. The second test is skipped because its first test has an assertion.

**Answer: B**

---

## Final answer key (61-90)

| Question | Answer | Question | Answer | Question | Answer |
| --- | --- | --- | --- | --- | --- |
| 61 | A | 71 | B | 81 | A |
| 62 | B | 72 | B | 82 | C |
| 63 | A | 73 | B | 83 | B |
| 64 | C | 74 | B | 84 | B |
| 65 | A | 75 | B | 85 | B |
| 66 | B | 76 | B | 86 | B |
| 67 | B | 77 | B | 87 | B |
| 68 | C | 78 | B | 88 | B |
| 69 | B | 79 | A | 89 | B |
| 70 | C | 80 | A | 90 | B |

**Exam preparation note:** Questions 61-73 test TestNG execution and assertion behaviour; 74-85 test practical Selenium code; 86-90 combine Selenium and TestNG in scenarios similar to programming-based assessments.

### ChatGPT

# TestNG - 30 Code-Based MCQs (Infosys Level)

**Topics covered:** `@Optional`, `@Parameters`, `testng.xml`, multiple classes, multiple parameters, `@DataProvider`, `Object[][]`, TestNG annotation attributes, `dependsOnMethods`, `priority`, `enabled`, and `dataProvider`.

---

### Q1. What will be the output?

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="username" value="Sai"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("username")
    public void login(String name) {
        System.out.println("Welcome " + name);
    }
}
```

A. Welcome username
B. Welcome Sai
C. Null
D. Compilation error

**Answer: B. Welcome Sai**

---

### Q2. What happens when the XML parameter is not supplied?

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void launch(String browser) {
        System.out.println(browser);
    }
}
```

A. Prints null
B. Prints empty string
C. TestNGException due to missing parameter
D. Compilation error

**Answer: C. TestNGException due to missing parameter**

---

### Q3. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void launch(
        @Optional("Chrome") String browser) {

        System.out.println(browser);
    }
}
```

No `browser` parameter is defined in `testng.xml`.

A. null
B. Chrome
C. Empty string
D. Test skipped

**Answer: B. Chrome**

---

### Q4. What will be the output?

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="browser" value="Firefox"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void test(
        @Optional("Chrome") String browser) {

        System.out.println(browser);
    }
}
```

A. Chrome
B. Firefox
C. null
D. TestNGException

**Answer: B. Firefox**

---

### Q5. What will happen?

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="username" value="admin"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters({"username", "password"})
    public void login(
        String username,
        @Optional("12345") String password) {

        System.out.println(username + " " + password);
    }
}
```

A. admin null
B. admin 12345
C. admin empty
D. TestNGException

**Answer: B. admin 12345**

---

### Q6. What will be the output?

**testng.xml**

```xml
<suite name="Suite">
    <test name="LoginTest">
        <parameter name="username" value="admin"/>
        <parameter name="password" value="root"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters({"username", "password"})
    public void login(String u, String p) {
        System.out.println("Username: " + u);
        System.out.println("Password: " + p);
    }
}
```

A.

```text
Username: admin
Password: root
```

B.

```text
Username: root
Password: admin
```

C. Compilation error
D. Parameters are not passed

**Answer: A**

---

### Q7. What will be the output?

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="browser" value="Edge"/>
        <classes>
            <class name="Demo1"/>
            <class name="Demo2"/>
        </classes>
    </test>
</suite>
```

**Demo1.java**

```java
import org.testng.annotations.*;

public class Demo1 {

    @Test
    @Parameters("browser")
    public void test1(String browser) {
        System.out.println("Class1: " + browser);
    }
}
```

**Demo2.java**

```java
import org.testng.annotations.*;

public class Demo2 {

    @Test
    @Parameters("browser")
    public void test2(String browser) {
        System.out.println("Class2: " + browser);
    }
}
```

A.

```text
Class1: Edge
Class2: Edge
```

B.

```text
Class1: Edge
Class2: null
```

C. Only Demo1 executes
D. TestNGException

**Answer: A**

---

### Q8. What happens when different parameter values are defined at suite and test levels?

**testng.xml**

```xml
<suite name="Suite">
    <parameter name="browser" value="Chrome"/>

    <test name="Test1">
        <parameter name="browser" value="Firefox"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>

    <test name="Test2">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void launch(String browser) {
        System.out.println(browser);
    }
}
```

What is the output?

A.

```text
Chrome
Chrome
```

B.

```text
Firefox
Chrome
```

C.

```text
Firefox
Firefox
```

D. TestNGException

**Answer: B**

---

### Q9. What is the output?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "loginData")
    public Object[][] getData() {

        return new Object[][] {
            {"admin", "123"},
            {"user", "456"},
            {"guest", "789"}
        };
    }

    @Test(dataProvider = "loginData")
    public void login(String username, String password) {

        System.out.println(username + " " + password);
    }
}
```

A. Test executes once
B. Test executes twice
C. Test executes three times
D. Compilation error

**Answer: C. Test executes three times**

---

### Q10. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "numbers")
    public Object[][] getNumbers() {

        return new Object[][] {
            {10, 20},
            {30, 40}
        };
    }

    @Test(dataProvider = "numbers")
    public void add(int a, int b) {

        System.out.println(a + b);
    }
}
```

A.

```text
10
30
```

B.

```text
30
70
```

C.

```text
10 20
30 40
```

D. Compilation error

**Answer: B**

---

### Q11. What happens in this program?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {"Java"},
            {"Python"},
            {"SQL"}
        };
    }

    @Test(dataProvider = "data")
    public void display(String value) {

        System.out.println(value);
    }
}
```

A. Only Java is printed
B. Java, Python and SQL are printed
C. Test executes once with an array
D. TestNGException

**Answer: B. Java, Python and SQL are printed**

---

### Q12. Identify the error.

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {"Java", 100},
            {"Python", 200}
        };
    }

    @Test(dataProvider = "data")
    public void display(String language) {

        System.out.println(language);
    }
}
```

A. No error; second column is ignored
B. Compilation error
C. TestNG argument count mismatch
D. DataProvider cannot return Object$$$$

**Answer: C. TestNG argument count mismatch**

---

### Q13. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {"Java", 100},
            {"Python", 200}
        };
    }

    @Test(dataProvider = "data")
    public void display(String language, int marks) {

        System.out.println(language + " " + marks);
    }
}
```

A.

```text
Java 100
Python 200
```

B.

```text
Java
Python
```

C.

```text
100
200
```

D. TestNGException

**Answer: A**

---

### Q14. What will happen?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {"Java"},
            {"Python"}
        };
    }

    @Test(dataProvider = "wrongName")
    public void display(String language) {

        System.out.println(language);
    }
}
```

A. Both values are printed
B. TestNG cannot locate the requested DataProvider
C. Compilation error
D. Test is automatically skipped without error

**Answer: B. TestNG cannot locate the requested DataProvider**

---

### Q15. What is the output?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {5},
            {10},
            {15}
        };
    }

    @Test(dataProvider = "data")
    public void check(int number) {

        if (number > 5) {
            System.out.println("Greater");
        } else {
            System.out.println("Small");
        }
    }
}
```

A.

```text
Small
Greater
Greater
```

B.

```text
Greater
Greater
Greater
```

C.

```text
Small
Small
Greater
```

D. Test executes once

**Answer: A**

---

### Q16. What is the output?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {"Chrome"},
            {"Firefox"},
            {"Edge"}
        };
    }

    @Test(dataProvider = "data", invocationCount = 2)
    public void browserTest(String browser) {

        System.out.println(browser);
    }
}
```

A. 3 executions
B. 2 executions
C. 6 executions
D. 5 executions

**Answer: C. 6 executions**

---

### Q17. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 2)
    public void login() {
        System.out.println("Login");
    }

    @Test(priority = 1)
    public void launch() {
        System.out.println("Launch");
    }

    @Test(priority = 3)
    public void logout() {
        System.out.println("Logout");
    }
}
```

A.

```text
Login
Launch
Logout
```

B.

```text
Launch
Login
Logout
```

C.

```text
Logout
Login
Launch
```

D. Random order

**Answer: B**

---

### Q18. What will happen?

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 1)
    public void testA() {
        System.out.println("A");
    }

    @Test(priority = 2, enabled = false)
    public void testB() {
        System.out.println("B");
    }

    @Test(priority = 3)
    public void testC() {
        System.out.println("C");
    }
}
```

A.

```text
A
B
C
```

B.

```text
A
C
```

C.

```text
B
C
```

D. All tests are skipped

**Answer: B**

---

### Q19. What is the output?

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    public void login() {
        System.out.println("Login");
    }

    @Test(dependsOnMethods = {"login"})
    public void dashboard() {
        System.out.println("Dashboard");
    }

    @Test(dependsOnMethods = {"dashboard"})
    public void logout() {
        System.out.println("Logout");
    }
}
```

A.

```text
Login
Dashboard
Logout
```

B.

```text
Logout
Dashboard
Login
```

C. Random order
D. Compilation error

**Answer: A**

---

### Q20. What happens when a dependency fails?

```java
import org.testng.Assert;
import org.testng.annotations.*;

public class Demo {

    @Test
    public void login() {

        System.out.println("Login");
        Assert.fail("Login failed");
    }

    @Test(dependsOnMethods = {"login"})
    public void dashboard() {

        System.out.println("Dashboard");
    }

    @Test
    public void home() {

        System.out.println("Home");
    }
}
```

A. All three tests execute normally
B. Login fails, dashboard is skipped, home executes
C. Login fails and entire suite stops
D. Dashboard executes before login

**Answer: B**

---

### Q21. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 3)
    public void testA() {
        System.out.println("A");
    }

    @Test(priority = 1)
    public void testB() {
        System.out.println("B");
    }

    @Test(priority = 2, dependsOnMethods = {"testA"})
    public void testC() {
        System.out.println("C");
    }
}
```

A.

```text
B
A
C
```

B.

```text
B
C
A
```

C.

```text
A
C
B
```

D. Compilation error

**Answer: A**

---

### Q22. What happens in this program?

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    public void first() {
        System.out.println("First");
    }

    @Test(dependsOnMethods = {"first"}, alwaysRun = true)
    public void second() {
        System.out.println("Second");
    }
}
```

Assume `first()` fails.

A. Second is always skipped
B. Second can execute despite the failed dependency because of `alwaysRun = true`
C. Compilation error
D. Entire suite is terminated

**Answer: B**

---

### Q23. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = -1)
    public void testA() {
        System.out.println("A");
    }

    @Test(priority = 0)
    public void testB() {
        System.out.println("B");
    }

    @Test(priority = 1)
    public void testC() {
        System.out.println("C");
    }
}
```

A.

```text
A
B
C
```

B.

```text
B
A
C
```

C.

```text
C
B
A
```

D. Priority cannot be negative

**Answer: A**

---

### Q24. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 1)
    public void testA() {
        System.out.println("A");
    }

    @Test(priority = 1)
    public void testB() {
        System.out.println("B");
    }

    @Test(priority = 0)
    public void testC() {
        System.out.println("C");
    }
}
```

Which statement is correct?

A. C executes first; A and B have equal priority, so their relative order is not guaranteed
B. A always executes first
C. B always executes first
D. Compilation error

**Answer: A**

---

### Q25. What will be the output?

**testng.xml**

```xml
<suite name="Suite">
    <test name="MultipleClasses">

        <parameter name="environment" value="QA"/>

        <classes>
            <class name="LoginTest"/>
            <class name="PaymentTest"/>
        </classes>

    </test>
</suite>
```

**LoginTest.java**

```java
import org.testng.annotations.*;

public class LoginTest {

    @Test
    @Parameters("environment")
    public void login(String env) {
        System.out.println("Login: " + env);
    }
}
```

**PaymentTest.java**

```java
import org.testng.annotations.*;

public class PaymentTest {

    @Test
    @Parameters("environment")
    public void payment(String env) {
        System.out.println("Payment: " + env);
    }
}
```

A.

```text
Login: QA
Payment: QA
```

B.

```text
Login: QA
Payment: null
```

C. Only LoginTest executes
D. Parameter cannot be shared across classes

**Answer: A**

---

### Q26. What will happen?

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">

        <classes>
            <class name="Demo">
                <methods>
                    <include name="testA"/>
                </methods>
            </class>
        </classes>

    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    public void testA() {
        System.out.println("A");
    }

    @Test
    public void testB() {
        System.out.println("B");
    }
}
```

A.

```text
A
B
```

B.

```text
A
```

C.

```text
B
```

D. Neither test executes

**Answer: B**

---

### Q27. What is the output?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "users")
    public Object[][] getUsers() {

        return new Object[][] {
            {"admin", true},
            {"guest", false}
        };
    }

    @Test(dataProvider = "users")
    public void validateUser(String username, boolean active) {

        if (active) {
            System.out.println(username + " is active");
        } else {
            System.out.println(username + " is inactive");
        }
    }
}
```

A.

```text
admin is active
guest is inactive
```

B.

```text
admin is inactive
guest is active
```

C.

```text
admin
guest
```

D. Argument type mismatch

**Answer: A**

---

### Q28. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {10},
            {20},
            {30}
        };
    }

    @Test(dataProvider = "data", enabled = false)
    public void test(int number) {

        System.out.println(number);
    }
}
```

A. 10, 20, 30
B. Only 10
C. Test is skipped and the DataProvider is not used for this test
D. Compilation error

**Answer: C**

---

### Q29. What will be the output?

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {"Java"},
            {"SQL"}
        };
    }

    @Test(dataProvider = "data", priority = 2)
    public void testA(String value) {
        System.out.println("Data: " + value);
    }

    @Test(priority = 1)
    public void testB() {
        System.out.println("Test B");
    }
}
```

A.

```text
Data: Java
Data: SQL
Test B
```

B.

```text
Test B
Data: Java
Data: SQL
```

C. Only Test B executes
D. Compilation error

**Answer: B**

---

### Q30. What will be the output?

**testng.xml**

```xml
<suite name="Suite">
    <test name="Login">

        <parameter name="browser" value="Chrome"/>
        <parameter name="environment" value="QA"/>

        <classes>
            <class name="Demo"/>
        </classes>

    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "loginData")
    public Object[][] getData() {

        return new Object[][] {
            {"admin", "123"},
            {"user", "456"}
        };
    }

    @Test
    @Parameters({"browser", "environment"})
    public void setup(String browser, String environment) {

        System.out.println(browser + " " + environment);
    }

    @Test(dataProvider = "loginData")
    public void login(String username, String password) {

        System.out.println(username + " " + password);
    }
}
```

Which output is correct? (The relative order of independent test methods is not guaranteed.)

A.

```text
Chrome QA
admin 123
user 456
```

B.

```text
Chrome QA
admin 123
```

C.

```text
Chrome QA
user 456
```

D. TestNGException because `@Parameters` and `@DataProvider` cannot be used in the same class

**Answer: A**

---

## Quick revision: Important TestNG attributes

| Attribute | Purpose |
| --- | --- |
| `priority` | Controls execution priority; lower value executes first |
| `enabled` | Enables or disables a test method |
| `dependsOnMethods` | Executes a test after specified methods |
| `dependsOnGroups` | Executes a test after specified groups |
| `dataProvider` | Supplies test data from a DataProvider |
| `dataProviderClass` | Specifies an external class containing the DataProvider |
| `invocationCount` | Executes a test multiple times |
| `timeOut` | Sets maximum execution time in milliseconds |
| `expectedExceptions` | Specifies expected exception types |
| `alwaysRun` | Allows execution in applicable dependency/configuration scenarios despite failures |
| `groups` | Assigns a test to one or more groups |
| `description` | Adds a description to a test |
| `threadPoolSize` | Controls threads used with `invocationCount` |
| `@Optional` | Provides a default value when an XML parameter is not supplied |

**Remember:** `@Parameters` gets values from `testng.xml`, whereas `@DataProvider` supplies multiple sets of test data programmatically. `Object[][]` represents rows of test invocations and columns of method arguments.

### ChatGPT

# TestNG - 30 Advanced Tricky Code-Based MCQs (31-60)

**Infosys assessment preparation | `testng.xml` + Java class code for every question**

These questions focus on parameter precedence, multiple classes, multiple XML test blocks, `@Optional`, DataProvider execution, external DataProviders, priorities, dependencies, disabled methods, and tricky execution outputs.

---

### Q31. Suite-level vs test-level parameter precedence

**testng.xml**

```xml
<suite name="Suite">
    <parameter name="browser" value="Chrome"/>

    <test name="Test1">
        <parameter name="browser" value="Firefox"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void launch(String browser) {
        System.out.println(browser);
    }
}
```

What is printed?

A. Chrome
B. Firefox
C. null
D. TestNGException

**Answer: B. Firefox**

---

### Q32. Multiple classes and different XML test parameters

**testng.xml**

```xml
<suite name="Suite">

    <test name="ChromeTest">
        <parameter name="browser" value="Chrome"/>
        <classes>
            <class name="LoginTest"/>
            <class name="SearchTest"/>
        </classes>
    </test>

    <test name="FirefoxTest">
        <parameter name="browser" value="Firefox"/>
        <classes>
            <class name="LoginTest"/>
            <class name="SearchTest"/>
        </classes>
    </test>

</suite>
```

**LoginTest.java**

```java
import org.testng.annotations.*;

public class LoginTest {

    @Test
    @Parameters("browser")
    public void login(String browser) {
        System.out.println("Login: " + browser);
    }
}
```

**SearchTest.java**

```java
import org.testng.annotations.*;

public class SearchTest {

    @Test
    @Parameters("browser")
    public void search(String browser) {
        System.out.println("Search: " + browser);
    }
}
```

How many test invocations occur?

A. 2
B. 3
C. 4
D. 8

**Answer: C. 4**

---

### Q33. `@Optional` with an empty XML parameter

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="browser" value=""/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void launch(
        @Optional("Chrome") String browser) {

        System.out.println("[" + browser + "]");
    }
}
```

What is printed?

A. `[Chrome]`
B. `[]`
C. `[null]`
D. TestNGException

**Answer: B. `[]`**

---

### Q34. Multiple XML parameters with only one optional argument

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="username" value="Sai"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters({"username", "password"})
    public void login(
        String username,
        @Optional("admin123") String password) {

        System.out.println(username + " " + password);
    }
}
```

What is the output?

A. Sai null
B. Sai admin123
C. null admin123
D. TestNGException

**Answer: B. Sai admin123**

---

### Q35. Parameter name mismatch

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="browserName" value="Chrome"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void launch(
        @Optional("Firefox") String browser) {

        System.out.println(browser);
    }
}
```

What happens?

A. Chrome is printed
B. Firefox is printed
C. TestNGException because the requested parameter is absent
D. Compilation error

**Answer: B. Firefox**

---

### Q36. DataProvider row and method argument mismatch

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "users")
    public Object[][] getUsers() {

        return new Object[][] {
            {"Sai", 22},
            {"Arun", 23}
        };
    }

    @Test(dataProvider = "users")
    public void test(String name, int age, String city) {
        System.out.println(name + " " + age + " " + city);
    }
}
```

What happens?

A. Prints two rows with city as null
B. Prints only the first two arguments
C. Test fails because the supplied argument count does not match the method
D. Compilation error

**Answer: C**

---

### Q37. DataProvider with different data types

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {10, "Java", true},
            {20, "SQL", false}
        };
    }

    @Test(dataProvider = "data")
    public void execute(int id, String subject, boolean status) {

        System.out.println(id + " " + subject + " " + status);
    }
}
```

What is the number of test invocations?

A. 1
B. 2
C. 3
D. 6

**Answer: B. 2**

---

### Q38. DataProvider with an empty array

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[0][0];
    }

    @Test(dataProvider = "data")
    public void test() {
        System.out.println("Executed");
    }
}
```

What happens?

A. Executed is printed once
B. Executed is printed twice
C. No data rows are supplied, so the test has no invocations
D. Compilation error

**Answer: C**

---

### Q39. DataProvider with a single row containing multiple values

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"Sai", "Java", 90}
        };
    }

    @Test(dataProvider = "data")
    public void test(String name, String subject, int marks) {
        System.out.println(name + " " + subject + " " + marks);
    }
}
```

How many times does `test()` execute?

A. Once
B. Twice
C. Three times
D. Zero times

**Answer: A. Once**

---

### Q40. DataProvider declared in another class

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**DataClass.java**

```java
import org.testng.annotations.*;

public class DataClass {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {"Java"},
            {"Python"}
        };
    }
}
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(
        dataProvider = "data",
        dataProviderClass = DataClass.class
    )
    public void test(String language) {
        System.out.println(language);
    }
}
```

What is the output?

A. Java only
B. Python only
C. Java and Python
D. TestNGException because DataProvider must be in the same class

**Answer: C**

---

### Q41. External DataProvider with non-static method

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**DataClass.java**

```java
import org.testng.annotations.*;

public class DataClass {

    @DataProvider(name = "data")
    public Object[][] getData() {

        return new Object[][] {
            {"Java"}
        };
    }
}
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(
        dataProvider = "data",
        dataProviderClass = DataClass.class
    )
    public void test(String value) {
        System.out.println(value);
    }
}
```

Which statement is correct?

A. Always works because the method is public
B. An external DataProvider method must be static when using `dataProviderClass`
C. DataProvider must return String$$
D. Compilation error because `dataProviderClass` is invalid

**Answer: B**

---

### Q42. DataProvider returning `Object[]` instead of `Object[][]`

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[] getData() {

        return new Object[] {
            "Java", "Python", "SQL"
        };
    }

    @Test(dataProvider = "data")
    public void test(String language) {
        System.out.println(language);
    }
}
```

What is the result?

A. All three values are necessarily treated as three rows
B. The method signature is valid Java, but this is not the standard `Object[][]` tabular DataProvider form; TestNG supports one-dimensional `Object[]` as individual test arguments
C. Compilation error
D. DataProvider cannot return arrays

**Answer: B**

---

### Q43. `priority` and `dependsOnMethods`

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 1)
    public void login() {
        System.out.println("Login");
    }

    @Test(priority = 0)
    public void dashboard() {
        System.out.println("Dashboard");
    }

    @Test(priority = 2, dependsOnMethods = "login")
    public void logout() {
        System.out.println("Logout");
    }
}
```

What is the output?

A.

```text
Dashboard
Login
Logout
```

B.

```text
Login
Logout
Dashboard
```

C.

```text
Logout
Dashboard
Login
```

D. TestNGException

**Answer: A**

---

### Q44. Dependency failure and independent test

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.Assert;
import org.testng.annotations.*;

public class Demo {

    @Test
    public void login() {
        System.out.println("Login");
        Assert.fail();
    }

    @Test(dependsOnMethods = "login")
    public void dashboard() {
        System.out.println("Dashboard");
    }

    @Test
    public void search() {
        System.out.println("Search");
    }
}
```

Which statement is correct?

A. All methods are stopped after login fails
B. Dashboard is skipped, but Search can execute
C. Dashboard executes successfully
D. Search is automatically skipped

**Answer: B**

---

### Q45. `enabled = false` and dependency

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(enabled = false)
    public void login() {
        System.out.println("Login");
    }

    @Test(dependsOnMethods = "login")
    public void dashboard() {
        System.out.println("Dashboard");
    }

    @Test
    public void search() {
        System.out.println("Search");
    }
}
```

What happens?

A. Login and Dashboard execute
B. Login is skipped; Dashboard is skipped due to its dependency; Search can execute
C. Only Dashboard executes
D. Entire suite fails to compile

**Answer: B**

---

### Q46. `alwaysRun` on a dependent method

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.Assert;
import org.testng.annotations.*;

public class Demo {

    @Test
    public void login() {
        System.out.println("Login");
        Assert.fail();
    }

    @Test(dependsOnMethods = "login", alwaysRun = true)
    public void dashboard() {
        System.out.println("Dashboard");
    }
}
```

Which is correct?

A. Dashboard is always skipped
B. Dashboard can execute even though login fails
C. Compilation error
D. Login is automatically retried

**Answer: B**

---

### Q47. Multiple DataProviders in one class

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "first")
    public Object[][] firstData() {
        return new Object[][] {
            {"A"}, {"B"}
        };
    }

    @DataProvider(name = "second")
    public Object[][] secondData() {
        return new Object[][] {
            {"X"}, {"Y"}, {"Z"}
        };
    }

    @Test(dataProvider = "first")
    public void test1(String value) {
        System.out.println("First: " + value);
    }

    @Test(dataProvider = "second")
    public void test2(String value) {
        System.out.println("Second: " + value);
    }
}
```

How many total test invocations occur?

A. 2
B. 3
C. 5
D. 6

**Answer: C. 5**

---

### Q48. DataProvider with `parallel = true`

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data", parallel = true)
    public Object[][] getData() {

        return new Object[][] {
            {"A"}, {"B"}, {"C"}, {"D"}
        };
    }

    @Test(dataProvider = "data")
    public void test(String value) {
        System.out.println(value);
    }
}
```

Which statement is correct?

A. Four invocations execute concurrently where TestNG's DataProvider thread pool permits
B. Only one invocation executes
C. Four invocations always execute in alphabetical order
D. Parallel execution requires `invocationCount`

**Answer: A**

---

### Q49. XML parameter and DataProvider in the same test method

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="environment" value="QA"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"admin"},
            {"guest"}
        };
    }

    @Test(dataProvider = "data")
    @Parameters("environment")
    public void login(String username, String environment) {
        System.out.println(username + " " + environment);
    }
}
```

What happens?

A. Both usernames are printed with QA
B. The method receives only DataProvider arguments, so the XML parameter does not automatically add a second method argument; argument mismatch occurs
C. Only admin QA is printed
D. Compilation error

**Answer: B**

---

### Q50. `@Parameters` with two XML values in reversed method order

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="first" value="Java"/>
        <parameter name="second" value="Python"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters({"second", "first"})
    public void test(String a, String b) {
        System.out.println(a + " " + b);
    }
}
```

What is printed?

A. Java Python
B. Python Java
C. null null
D. TestNGException

**Answer: B. Python Java**

---

### Q51. Multiple `<test>` blocks and the same class

**testng.xml**

```xml
<suite name="Suite">

    <test name="Test1">
        <parameter name="city" value="Chennai"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>

    <test name="Test2">
        <parameter name="city" value="Bengaluru"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>

</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("city")
    public void test(String city) {
        System.out.println(city);
    }
}
```

How many times does `test()` execute?

A. Once
B. Twice
C. Three times
D. Four times

**Answer: B. Twice**

---

### Q52. Multiple methods and XML parameter injection

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="browser" value="Chrome"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void testA(String browser) {
        System.out.println("A: " + browser);
    }

    @Test
    @Parameters("browser")
    public void testB(String browser) {
        System.out.println("B: " + browser);
    }

    @Test
    public void testC() {
        System.out.println("C");
    }
}
```

Which statement is correct?

A. All three methods receive Chrome
B. A and B receive Chrome; C executes without a parameter
C. Only A executes
D. C fails because XML parameters are mandatory for every test

**Answer: B**

---

### Q53. DataProvider with `Object[][]` and null value

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"Java"},
            {null},
            {"SQL"}
        };
    }

    @Test(dataProvider = "data")
    public void test(String value) {
        System.out.println(value == null ? "NULL" : value);
    }
}
```

What is printed?

A.

```text
Java
SQL
```

B.

```text
Java
NULL
SQL
```

C. TestNGException on the second row
D. Compilation error

**Answer: B**

---

### Q54. DataProvider and primitive type conversion

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"10"},
            {"20"}
        };
    }

    @Test(dataProvider = "data")
    public void test(int number) {
        System.out.println(number * 2);
    }
}
```

What is the likely result?

A. 20 and 40
B. 10 and 20
C. Compilation error
D. DataProvider cannot supply String to an int parameter

**Answer: A. 20 and 40**

---

### Q55. `priority` default value

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 1)
    public void testA() {
        System.out.println("A");
    }

    @Test
    public void testB() {
        System.out.println("B");
    }

    @Test(priority = -1)
    public void testC() {
        System.out.println("C");
    }
}
```

What is the correct execution order?

A. A, B, C
B. C, B, A
C. B, C, A
D. A, C, B

**Answer: B. C, B, A**

---

### Q56. Dependency on multiple methods

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    public void login() {
        System.out.println("Login");
    }

    @Test
    public void connectDB() {
        System.out.println("Database");
    }

    @Test(dependsOnMethods = {"login", "connectDB"})
    public void execute() {
        System.out.println("Execute");
    }
}
```

When does `execute()` run?

A. After login only
B. After connectDB only
C. Only after both login and connectDB pass
D. Before both methods

**Answer: C**

---

### Q57. `dependsOnMethods` with a method that does not exist

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(dependsOnMethods = "login")
    public void dashboard() {
        System.out.println("Dashboard");
    }

    @Test
    public void logout() {
        System.out.println("Logout");
    }
}
```

What happens?

A. Dashboard executes first
B. Logout executes normally and Dashboard is ignored
C. TestNG reports an unresolved dependency during test configuration
D. Compilation error

**Answer: C**

---

### Q58. `enabled = false` on a DataProvider test

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        System.out.println("DataProvider called");

        return new Object[][] {
            {"A"}, {"B"}
        };
    }

    @Test(dataProvider = "data", enabled = false)
    public void test(String value) {
        System.out.println(value);
    }

    @Test
    public void another() {
        System.out.println("Another");
    }
}
```

Which output is expected?

A.

```text
DataProvider called
A
B
Another
```

B.

```text
Another
```

C.

```text
A
B
Another
```

D. Compilation error

**Answer: B**

---

### Q59. `invocationCount` and `successPercentage`

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    int count = 0;

    @Test(invocationCount = 4, successPercentage = 50)
    public void test() {

        count++;

        System.out.println("Run: " + count);

        if (count <= 2) {
            throw new RuntimeException();
        }
    }
}
```

Which statement is correct?

A. The method is invoked four times; the success percentage setting affects how TestNG evaluates the method's success
B. The method is invoked twice only
C. The method is invoked once
D. The method is skipped

**Answer: A**

---

### Q60. Integrated question: XML parameters + DataProvider + priority + dependency

**testng.xml**

```xml
<suite name="Suite">

    <test name="LoginTest">

        <parameter name="browser" value="Chrome"/>

        <classes>
            <class name="Demo"/>
        </classes>

    </test>

</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("browser")
    public void setup(String browser) {
        System.out.println("Setup: " + browser);
    }

    @DataProvider(name = "users")
    public Object[][] getUsers() {
        return new Object[][] {
            {"admin"},
            {"guest"}
        };
    }

    @Test(
        dataProvider = "users",
        dependsOnMethods = "setup",
        priority = 2
    )
    public void login(String username) {
        System.out.println("Login: " + username);
    }

    @Test(priority = 1)
    public void initialize() {
        System.out.println("Initialize");
    }
}
```

Which output is correct? The two DataProvider invocations retain their row order under the default non-parallel execution.

A.

```text
Initialize
Setup: Chrome
Login: admin
Login: guest
```

B.

```text
Setup: Chrome
Login: admin
Login: guest
Initialize
```

C.

```text
Login: admin
Login: guest
Setup: Chrome
Initialize
```

D. TestNGException because a DataProvider method cannot depend on another test method

**Answer: A**

---

## Important tricky points to remember

| Concept | Exam trap |
| --- | --- |
| `@Optional` | Used only when the XML parameter is absent; an explicitly empty value remains empty |
| `@Parameters` | Values are matched by parameter name, not Java variable name |
| Test-level parameter | Overrides the same parameter declared at suite level |
| Multiple XML `<test>` blocks | Each block can execute the same class with different parameter values |
| `Object[][]` | Each row represents one invocation; each column represents one argument |
| `dataProviderClass` | External DataProvider methods must be static |
| `parallel = true` | Allows DataProvider invocations to run concurrently |
| `enabled = false` | Disables the annotated test method |
| `dependsOnMethods` | Dependent method requires all listed dependencies to pass by default |
| `alwaysRun = true` | Can permit execution despite failed dependencies |
| `priority` | Lower numeric values execute first; default is 0 |
| `invocationCount` | Repeats a test method the specified number of times |

### ChatGPT

# TestNG - 30 Integrated Advanced Code-Based MCQs (61-90)

(Infosys assessment preparation) (Advanced level)

These questions combine multiple concepts in the same program:

- `testng.xml` with multiple suites, tests and classes
- `@Parameters` and `@Optional`
- `@DataProvider`, `Object[][]` and external DataProviders
- `priority`, `enabled`, `dependsOnMethods`
- `invocationCount`, `groups`, `alwaysRun`
- DataProvider arguments, XML parameter injection and execution dependencies

**Each question includes XML configuration and Java code. Answers are immediately after each question.**

---

## Q61. Multiple XML tests + parameters + priority

**testng.xml**

```xml
<suite name="ApplicationSuite">

    <test name="ChromeTest">
        <parameter name="browser" value="Chrome"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>

    <test name="FirefoxTest">
        <parameter name="browser" value="Firefox"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>

</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 2)
    @Parameters("browser")
    public void login(String browser) {
        System.out.println("Login: " + browser);
    }

    @Test(priority = 1)
    public void initialize() {
        System.out.println("Initialize");
    }
}
```

What is the output?

A.

```text
Initialize
Login: Chrome
Initialize
Login: Firefox
```

B.

```text
Login: Chrome
Initialize
Login: Firefox
Initialize
```

C.

```text
Initialize
Login: Chrome
Login: Firefox
```

D. TestNGException

**Answer: A**

---

## Q62. XML parameter + Optional + DataProvider

**testng.xml**

```xml
<suite name="Suite">
    <test name="LoginTest">
        <parameter name="environment" value="QA"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "users")
    public Object[][] getUsers() {
        return new Object[][] {
            {"admin"},
            {"guest"}
        };
    }

    @Test
    @Parameters("environment")
    public void setup(
            @Optional("DEV") String environment) {

        System.out.println("Environment: " + environment);
    }

    @Test(dataProvider = "users")
    public void login(String username) {
        System.out.println("User: " + username);
    }
}
```

Which statement is correct?

A. Optional value DEV is used even though QA exists
B. QA is used; DataProvider supplies two login invocations
C. DataProvider receives QA automatically
D. Only setup executes

**Answer: B**

---

## Q63. DataProvider + dependency + multiple rows

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    public void connect() {
        System.out.println("Connected");
    }

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"Java"},
            {"SQL"},
            {"Python"}
        };
    }

    @Test(dataProvider = "data", dependsOnMethods = "connect")
    public void execute(String subject) {
        System.out.println(subject);
    }
}
```

What is the output?

A.

```text
Connected
Java
SQL
Python
```

B.

```text
Java
SQL
Python
Connected
```

C.

```text
Connected
Java
```

D. TestNGException

**Answer: A**

---

## Q64. Failed dependency + independent DataProvider test

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.Assert;
import org.testng.annotations.*;

public class Demo {

    @Test
    public void login() {
        System.out.println("Login");
        Assert.fail("Invalid login");
    }

    @DataProvider(name = "users")
    public Object[][] getUsers() {
        return new Object[][] {
            {"admin"},
            {"guest"}
        };
    }

    @Test(dataProvider = "users", dependsOnMethods = "login")
    public void dashboard(String user) {
        System.out.println("Dashboard: " + user);
    }

    @Test
    public void search() {
        System.out.println("Search");
    }
}
```

Which statement is correct?

A. Login fails; both dashboard invocations are skipped; Search can execute
B. Login fails; only the first dashboard invocation is skipped
C. All methods stop after login fails
D. Dashboard executes before login

**Answer: A**

---

## Q65. Multiple parameters + Optional + multiple classes

**testng.xml**

```xml
<suite name="Suite">

    <test name="QA">
        <parameter name="browser" value="Chrome"/>
        <parameter name="environment" value="QA"/>

        <classes>
            <class name="LoginTest"/>
            <class name="PaymentTest"/>
        </classes>
    </test>

</suite>
```

**LoginTest.java**

```java
import org.testng.annotations.*;

public class LoginTest {

    @Test
    @Parameters({"browser", "environment"})
    public void login(
            String browser,
            String environment) {

        System.out.println(browser + " " + environment);
    }
}
```

**PaymentTest.java**

```java
import org.testng.annotations.*;

public class PaymentTest {

    @Test
    @Parameters({"browser", "currency"})
    public void payment(
            String browser,
            @Optional("INR") String currency) {

        System.out.println(browser + " " + currency);
    }
}
```

What is printed?

A.

```text
Chrome QA
Chrome INR
```

B.

```text
Chrome QA
Chrome null
```

C.

```text
Chrome QA
null INR
```

D. TestNGException

**Answer: A**

---

## Q66. DataProvider with `invocationCount`

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"A"},
            {"B"},
            {"C"}
        };
    }

    @Test(dataProvider = "data", invocationCount = 2)
    public void execute(String value) {
        System.out.println(value);
    }
}
```

How many total executions occur?

A. 2
B. 3
C. 5
D. 6

**Answer: D. 6**

---

## Q67. External DataProvider + XML parameters

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="environment" value="Production"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**DataClass.java**

```java
import org.testng.annotations.*;

public class DataClass {

    @DataProvider(name = "users")
    public static Object[][] getUsers() {
        return new Object[][] {
            {"admin"},
            {"manager"}
        };
    }
}
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("environment")
    public void setup(String environment) {
        System.out.println(environment);
    }

    @Test(
        dataProvider = "users",
        dataProviderClass = DataClass.class
    )
    public void login(String username) {
        System.out.println(username);
    }
}
```

Which statement is correct?

A. Setup executes once; login executes twice
B. Setup executes twice; login executes once
C. Both execute once
D. Compilation error because XML parameters and external DataProvider cannot coexist

**Answer: A**

---

## Q68. Priority + dependency + disabled method

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 1)
    public void initialize() {
        System.out.println("Initialize");
    }

    @Test(priority = 0, enabled = false)
    public void login() {
        System.out.println("Login");
    }

    @Test(priority = 2, dependsOnMethods = "initialize")
    public void dashboard() {
        System.out.println("Dashboard");
    }
}
```

Which is correct?

A.

```text
Initialize
Dashboard
```

B.

```text
Login
Initialize
Dashboard
```

C.

```text
Dashboard
Initialize
```

D. Dashboard executes only if login passes

**Answer: A**

---

## Q69. XML parameter + DataProvider argument mismatch

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="browser" value="Chrome"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "users")
    public Object[][] getUsers() {
        return new Object[][] {
            {"admin"},
            {"guest"}
        };
    }

    @Test(dataProvider = "users")
    @Parameters("browser")
    public void login(String username, String browser) {
        System.out.println(username + " " + browser);
    }
}
```

What happens?

A. Prints admin Chrome and guest Chrome
B. Prints admin null and guest null
C. Argument count mismatch because DataProvider supplies one argument, not two
D. XML parameter automatically becomes the second DataProvider argument

**Answer: C**

---

## Q70. Multiple DataProviders + dependency

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    public void database() {
        System.out.println("Database");
    }

    @DataProvider(name = "users")
    public Object[][] users() {
        return new Object[][] {
            {"Admin"},
            {"Guest"}
        };
    }

    @DataProvider(name = "roles")
    public Object[][] roles() {
        return new Object[][] {
            {"Manager"},
            {"Tester"}
        };
    }

    @Test(dataProvider = "users", dependsOnMethods = "database")
    public void userTest(String user) {
        System.out.println("User: " + user);
    }

    @Test(dataProvider = "roles", dependsOnMethods = "database")
    public void roleTest(String role) {
        System.out.println("Role: " + role);
    }
}
```

How many total test invocations occur, including `database()`?

A. 2
B. 4
C. 5
D. 6

**Answer: C. 5**

---

## Q71. Suite parameter vs test parameter vs Optional

**testng.xml**

```xml
<suite name="Suite">
    <parameter name="browser" value="Edge"/>
    <parameter name="environment" value="DEV"/>

    <test name="Test1">
        <parameter name="browser" value="Chrome"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters({"browser", "environment"})
    public void launch(
            String browser,
            @Optional("QA") String environment) {

        System.out.println(browser + " " + environment);
    }
}
```

What is printed?

A. Edge DEV
B. Chrome DEV
C. Chrome QA
D. Edge QA

**Answer: B. Chrome DEV**

---

## Q72. DataProvider rows + `enabled` + independent test

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {10}, {20}, {30}
        };
    }

    @Test(dataProvider = "data", enabled = false)
    public void calculate(int value) {
        System.out.println(value);
    }

    @Test
    public void finish() {
        System.out.println("Finish");
    }
}
```

What is the output?

A.

```text
10
20
30
Finish
```

B.

```text
Finish
```

C.

```text
10
Finish
```

D. No output

**Answer: B**

---

## Q73. Dependency + multiple DataProvider invocations + priority

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 1)
    public void setup() {
        System.out.println("Setup");
    }

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"A"}, {"B"}
        };
    }

    @Test(
        priority = 0,
        dataProvider = "data",
        dependsOnMethods = "setup"
    )
    public void execute(String value) {
        System.out.println(value);
    }
}
```

What is the output?

A.

```text
A
B
Setup
```

B.

```text
Setup
A
B
```

C.

```text
Setup
A
```

D. TestNGException because priority is lower than setup

**Answer: B**

---

## Q74. `@Optional` with two missing XML parameters

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters({"browser", "environment"})
    public void test(
            @Optional("Chrome") String browser,
            @Optional("QA") String environment) {

        System.out.println(browser + " " + environment);
    }
}
```

What is printed?

A. null null
B. Chrome QA
C. Empty string Empty string
D. TestNGException

**Answer: B**

---

## Q75. Multiple classes + different DataProviders

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="LoginTest"/>
            <class name="SearchTest"/>
        </classes>
    </test>
</suite>
```

**LoginTest.java**

```java
import org.testng.annotations.*;

public class LoginTest {

    @DataProvider(name = "users")
    public Object[][] users() {
        return new Object[][] {
            {"Admin"}, {"Guest"}
        };
    }

    @Test(dataProvider = "users")
    public void login(String user) {
        System.out.println("Login: " + user);
    }
}
```

**SearchTest.java**

```java
import org.testng.annotations.*;

public class SearchTest {

    @DataProvider(name = "keywords")
    public Object[][] keywords() {
        return new Object[][] {
            {"Java"}, {"SQL"}, {"Python"}
        };
    }

    @Test(dataProvider = "keywords")
    public void search(String keyword) {
        System.out.println("Search: " + keyword);
    }
}
```

How many total test invocations occur?

A. 2
B. 3
C. 5
D. 6

**Answer: C. 5**

---

## Q76. `dependsOnMethods` + `alwaysRun` + priority

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.Assert;
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 1)
    public void login() {
        System.out.println("Login");
        Assert.fail();
    }

    @Test(
        priority = 2,
        dependsOnMethods = "login",
        alwaysRun = true
    )
    public void dashboard() {
        System.out.println("Dashboard");
    }

    @Test(priority = 3)
    public void logout() {
        System.out.println("Logout");
    }
}
```

Which is correct?

A. Only Login executes
B. Login fails; Dashboard can execute; Logout can execute
C. Dashboard is always skipped
D. The entire suite terminates immediately

**Answer: B**

---

## Q77. DataProvider with multiple columns and wrong Java types

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"Sai", "100"},
            {"Arun", "200"}
        };
    }

    @Test(dataProvider = "data")
    public void test(String name, int marks) {
        System.out.println(name + " " + marks);
    }
}
```

What is the likely output?

A.

```text
Sai 100
Arun 200
```

B. Compilation error
C. Argument count mismatch
D. Both marks values become zero

**Answer: A**

---

## Q78. XML parameters + two methods with different priorities

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="browser" value="Firefox"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(priority = 2)
    @Parameters("browser")
    public void launch(String browser) {
        System.out.println("Launch " + browser);
    }

    @Test(priority = 1)
    public void close() {
        System.out.println("Close");
    }

    @Test(priority = 3)
    @Parameters("browser")
    public void restart(String browser) {
        System.out.println("Restart " + browser);
    }
}
```

What is the output?

A.

```text
Close
Launch Firefox
Restart Firefox
```

B.

```text
Launch Firefox
Close
Restart Firefox
```

C.

```text
Restart Firefox
Launch Firefox
Close
```

D. TestNGException

**Answer: A**

---

## Q79. DataProvider with duplicate values

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"Java"},
            {"Java"},
            {"SQL"}
        };
    }

    @Test(dataProvider = "data")
    public void test(String subject) {
        System.out.println(subject);
    }
}
```

How many times does the method execute?

A. 2
B. 3
C. 1
D. Duplicate rows are automatically removed

**Answer: B. 3**

---

## Q80. XML test parameter + DataProvider in an external class

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="region" value="India"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**DataClass.java**

```java
import org.testng.annotations.*;

public class DataClass {

    @DataProvider(name = "cities")
    public static Object[][] getCities() {
        return new Object[][] {
            {"Chennai"},
            {"Bengaluru"}
        };
    }
}
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test
    @Parameters("region")
    public void setup(String region) {
        System.out.println(region);
    }

    @Test(
        dataProvider = "cities",
        dataProviderClass = DataClass.class
    )
    public void test(String city) {
        System.out.println(city);
    }
}
```

What is the number of invocations?

A. 1
B. 2
C. 3
D. 4

**Answer: C. 3**

---

## Q81. Dependency on a DataProvider-driven method

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"A"}, {"B"}
        };
    }

    @Test(dataProvider = "data")
    public void login(String user) {
        System.out.println("Login: " + user);
    }

    @Test(dependsOnMethods = "login")
    public void dashboard() {
        System.out.println("Dashboard");
    }
}
```

Which is correct?

A. Dashboard is dependent on the login test method and runs after its invocations succeed
B. Dashboard executes before both login invocations
C. Dashboard executes only after the first login invocation
D. TestNG does not permit dependencies on DataProvider-driven methods

**Answer: A**

---

## Q82. `@Parameters` on a configuration method

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="browser" value="Edge"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @BeforeMethod
    @Parameters("browser")
    public void before(String browser) {
        System.out.println("Before: " + browser);
    }

    @Test
    public void testA() {
        System.out.println("A");
    }

    @Test
    public void testB() {
        System.out.println("B");
    }
}
```

What happens?

A.

```text
Before: Edge
A
Before: Edge
B
```

B.

```text
Before: Edge
A
B
```

C. Before executes only once
D. TestNGException because `@Parameters` cannot be used on `@BeforeMethod`

**Answer: A**

---

## Q83. Configuration method + Optional + multiple tests

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @BeforeMethod
    @Parameters("browser")
    public void setup(
            @Optional("Chrome") String browser) {
        System.out.println(browser);
    }

    @Test
    public void testA() {
        System.out.println("A");
    }

    @Test
    public void testB() {
        System.out.println("B");
    }
}
```

What is printed?

A.

```text
Chrome
A
Chrome
B
```

B.

```text
Chrome
A
B
```

C.

```text
A
B
```

D. TestNGException

**Answer: A**

---

## Q84. Multiple classes + configuration inheritance

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="ChildTest"/>
        </classes>
    </test>
</suite>
```

**BaseTest.java**

```java
import org.testng.annotations.*;

public class BaseTest {

    @BeforeMethod
    public void before() {
        System.out.println("Base Before");
    }

    @AfterMethod
    public void after() {
        System.out.println("Base After");
    }
}
```

**ChildTest.java**

```java
import org.testng.annotations.*;

public class ChildTest extends BaseTest {

    @Test
    public void test() {
        System.out.println("Test");
    }
}
```

What is the output?

A.

```text
Base Before
Test
Base After
```

B.

```text
Test
Base Before
Base After
```

C.

```text
Base Before
Base After
Test
```

D. Base class annotations are not inherited

**Answer: A**

---

## Q85. Multiple XML parameters + configuration + DataProvider

**testng.xml**

```xml
<suite name="Suite">
    <test name="QA">
        <parameter name="environment" value="QA"/>
        <parameter name="browser" value="Chrome"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @BeforeMethod
    @Parameters("environment")
    public void setup(String environment) {
        System.out.println("Environment: " + environment);
    }

    @DataProvider(name = "users")
    public Object[][] users() {
        return new Object[][] {
            {"Admin"}, {"Guest"}
        };
    }

    @Test(dataProvider = "users")
    public void login(String user) {
        System.out.println("User: " + user);
    }

    @Test
    @Parameters("browser")
    public void browserTest(String browser) {
        System.out.println("Browser: " + browser);
    }
}
```

How many times does `setup()` execute?

A. Once
B. Twice
C. Three times
D. Four times

**Answer: B. Twice**

---

## Q86. `dependsOnMethods` + DataProvider + failure in one invocation

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.Assert;
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data")
    public Object[][] getData() {
        return new Object[][] {
            {"A"},
            {"B"}
        };
    }

    @Test(dataProvider = "data")
    public void login(String user) {
        System.out.println(user);

        if (user.equals("B")) {
            Assert.fail("Login failed");
        }
    }

    @Test(dependsOnMethods = "login")
    public void dashboard() {
        System.out.println("Dashboard");
    }

    @Test
    public void search() {
        System.out.println("Search");
    }
}
```

Which is correct?

A. Dashboard executes because one login invocation passed
B. Dashboard is skipped because the dependent test method did not complete successfully across its invocations; Search can execute
C. Search is skipped because B fails
D. Both login invocations are skipped

**Answer: B**

---

## Q87. DataProvider parallel execution + XML parameter

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="environment" value="QA"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "data", parallel = true)
    public Object[][] getData() {
        return new Object[][] {
            {"A"}, {"B"}, {"C"}
        };
    }

    @Test(dataProvider = "data")
    @Parameters("environment")
    public void test(String value, String environment) {
        System.out.println(value + " " + environment);
    }
}
```

What is the correct result?

A. Three executions, each receiving two arguments from the combined sources
B. Three executions, each receiving only one argument
C. Argument mismatch because the DataProvider supplies one argument, while the method requires two
D. XML parameter is automatically appended to DataProvider rows

**Answer: C**

---

## Q88. Groups + XML configuration + dependency

**testng.xml**

```xml
<suite name="Suite">
    <test name="Regression">
        <groups>
            <run>
                <include name="smoke"/>
            </run>
        </groups>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @Test(groups = "smoke")
    public void login() {
        System.out.println("Login");
    }

    @Test(groups = "regression")
    public void payment() {
        System.out.println("Payment");
    }

    @Test(groups = "smoke", dependsOnMethods = "login")
    public void dashboard() {
        System.out.println("Dashboard");
    }
}
```

Which tests are selected?

A. Login and Dashboard
B. Login and Payment
C. All three tests
D. Only Login

**Answer: A**

---

## Q89. XML parameter + multiple DataProvider rows + `enabled`

**testng.xml**

```xml
<suite name="Suite">
    <test name="Test">
        <parameter name="region" value="South"/>
        <classes>
            <class name="Demo"/>
        </classes>
    </test>
</suite>
```

**Demo.java**

```java
import org.testng.annotations.*;

public class Demo {

    @DataProvider(name = "cities")
    public Object[][] cities() {
        return new Object[][] {
            {"Chennai"},
            {"Bengaluru"},
            {"Hyderabad"}
        };
    }

    @Test(dataProvider = "cities")
    public void cityTest(String city) {
        System.out.println(city);
    }

    @Test(enabled = false)
    @Parameters("region")
    public void regionTest(String region) {
        System.out.println(region);
    }

    @Test
    public void finish() {
        System.out.println("Finish");
    }
}
```

How many test invocations are executed?

A. 3
B. 4
C. 5
D. 2

**Answer: B. 4**

---

## Q90. Final integrated challenge - XML + Optional + external DataProvider + dependency + priority

**testng.xml**

```xml
<suite name="ECommerceSuite">

    <test name="ChromeQA">

        <parameter name="browser" value="Chrome"/>
        <parameter name="environment" value="QA"/>

        <classes>
            <class name="ECommerceTest"/>
        </classes>

    </test>

    <test name="FirefoxProduction">

        <parameter name="browser" value="Firefox"/>
        <parameter name="environment" value="Production"/>

        <classes>
            <class name="ECommerceTest"/>
        </classes>

    </test>

</suite>
```

**TestData.java**

```java
import org.testng.annotations.*;

public class TestData {

    @DataProvider(name = "products")
    public static Object[][] getProducts() {

        return new Object[][] {
            {"Laptop", 50000},
            {"Mobile", 25000}
        };
    }
}
```

**ECommerceTest.java**

```java
import org.testng.annotations.*;

public class ECommerceTest {

    @BeforeMethod
    @Parameters({"browser", "environment"})
    public void setup(
            String browser,
            @Optional("DEV") String environment) {

        System.out.println(
            "Setup: " + browser + " " + environment
        );
    }

    @Test(priority = 1)
    public void initialize() {
        System.out.println("Initialize");
    }

    @Test(
        priority = 2,
        dataProvider = "products",
        dataProviderClass = TestData.class,
        dependsOnMethods = "initialize"
    )
    public void purchase(String product, int price) {
        System.out.println(product + " " + price);
    }

    @AfterMethod
    public void cleanup() {
        System.out.println("Cleanup");
    }
}
```

Which statement is correct?

A. Total 4 purchase invocations, 2 initialize invocations, 4 setup executions and 4 cleanup executions.

B. Total 2 purchase invocations, 2 initialize invocations, 2 setup executions and 2 cleanup executions.

C. Total 4 purchase invocations, 4 initialize invocations, 2 setup executions and 2 cleanup executions.

D. TestNGException because an external DataProvider cannot be used with `dependsOnMethods`.

**Answer: A**

---

## Final revision - Most important integrated traps

| Situation | Correct understanding |
| --- | --- |
| Two XML `<test>` blocks use the same class | Class tests execute separately for each XML test block |
| XML test parameter overrides suite parameter | Test-level value takes precedence |
| XML parameter missing + `@Optional` | Default value is used |
| XML parameter exists but is empty | Empty value is passed, not the Optional default |
| DataProvider returns 3 rows | Normally 3 test invocations |
| DataProvider has 2 columns | Test method must accept 2 corresponding arguments |
| XML parameter + DataProvider on same test method | XML parameters are not automatically appended to DataProvider arguments |
| External DataProvider | Use `dataProviderClass`; provider method must be static |
| `invocationCount = 2` with 3 DataProvider rows | 6 invocations |
| `@BeforeMethod` | Runs before each test invocation |
| `@AfterMethod` | Runs after each test invocation |
| Failed dependency | Dependent test is skipped by default |
| `alwaysRun = true` | Can allow applicable dependent methods to run despite dependency failure |
| `enabled = false` | Test method is disabled |
| Groups in XML | Only included groups are selected |
| `priority = -1` | Executes before priority 0, subject to dependencies |
| `dependsOnMethods` | Dependency must complete successfully before dependent execution |

**Exam tip:** For integrated TestNG questions, calculate the number of DataProvider rows first, identify the XML parameter scope, check method dependencies, and only then determine execution order. This avoids most tricky output-based mistakes.

### ChatGPT

# Selenium Synchronization - 30 Code-Based MCQs (Infosys Level)

**Topics:** Element loading, synchronization, `NoSuchElementException`, `ElementNotVisibleException`, implicit wait, explicit wait, `WebDriverWait`, `ExpectedConditions`, visibility, presence, clickability, invisibility, polling, timeout and combined waits.

### Q1. What happens when an element is not immediately available?

```java
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;

public class Demo {
    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.get("https://example.com");

        WebElement button =
            driver.findElement(By.id("submit"));

        button.click();

        driver.quit();
    }
}
```

Assume the element with ID `submit` does not exist in the DOM when `findElement()` executes.

A. ElementNotVisibleException
B. NoSuchElementException
C. TimeoutException
D. StaleElementReferenceException

**Answer: B. NoSuchElementException**

---

### Q2. What is the output?

```java
import java.time.Duration;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;

public class Demo {
    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.manage().timeouts()
              .implicitlyWait(Duration.ofSeconds(10));

        driver.get("https://example.com");

        WebElement element =
            driver.findElement(By.id("username"));

        System.out.println("Element Found");

        driver.quit();
    }
}
```

Assume the element appears after 5 seconds.

A. NoSuchElementException immediately
B. Element Found
C. TimeoutException after 10 seconds
D. Compilation error

**Answer: B. Element Found**

---

### Q3. What happens in this program?

```java
import java.time.Duration;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;

public class Demo {
    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.manage().timeouts()
              .implicitlyWait(Duration.ofSeconds(3));

        driver.get("https://example.com");

        driver.findElement(By.id("missing"));

        System.out.println("Completed");

        driver.quit();
    }
}
```

Assume the element never appears.

A. Completed is printed immediately
B. Completed is printed after 3 seconds
C. NoSuchElementException is thrown after the implicit wait expires
D. ElementNotVisibleException is thrown

**Answer: C**

---

### Q4. Identify the incorrect statement.

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));
```

A. Implicit wait applies to element location operations
B. It waits for elements to be found
C. It guarantees that every element becomes visible
D. It can reduce immediate NoSuchElementException failures

**Answer: C**

---

### Q5. What happens?

```java
import java.time.Duration;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;

public class Demo {
    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.manage().timeouts()
              .implicitlyWait(Duration.ofSeconds(10));

        driver.get("https://example.com");

        WebElement element =
            driver.findElement(By.id("hidden"));

        element.click();

        driver.quit();
    }
}
```

Assume the element exists in the DOM but is hidden.

A. Implicit wait makes it visible
B. `findElement()` finds it, but clicking can fail because it is not interactable
C. NoSuchElementException is guaranteed
D. Implicit wait automatically clicks after visibility

**Answer: B**

---

### Q6. What is the purpose of explicit wait?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement element = wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

A. Waits until the browser closes
B. Waits until the specified element is located and visible
C. Waits for every element on the webpage
D. Waits only for the page title

**Answer: B**

---

### Q7. What happens if the element never becomes visible?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

WebElement element = wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("login")
    )
);

System.out.println("Visible");
```

A. Visible is printed
B. NoSuchElementException is always thrown immediately
C. TimeoutException is thrown after the wait times out
D. ElementNotVisibleException is always thrown

**Answer: C**

---

### Q8. What is the difference between these two conditions?

```java
ExpectedConditions.presenceOfElementLocated(
    By.id("submit")
);

ExpectedConditions.visibilityOfElementLocated(
    By.id("submit")
);
```

A. Both check only visibility
B. Presence checks DOM existence; visibility checks DOM existence and visibility
C. Presence checks clickability; visibility checks DOM existence
D. Both check only clickability

**Answer: B**

---

### Q9. What happens?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement element = wait.until(
    ExpectedConditions.presenceOfElementLocated(
        By.id("hidden")
    )
);

System.out.println(element.isDisplayed());
```

Assume the element exists in the DOM but is hidden.

A. true
B. false
C. TimeoutException
D. NoSuchElementException

**Answer: B. false**

---

### Q10. What does this condition wait for?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("submit")
    )
);
```

A. Element is present only
B. Element is visible and enabled
C. Element is invisible
D. Element is removed from DOM

**Answer: B**

---

### Q11. What happens?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement element = wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("submit")
    )
);

element.click();
```

Assume the element is visible but disabled throughout the wait.

A. Click executes successfully
B. TimeoutException
C. NoSuchElementException
D. Element is automatically enabled

**Answer: B**

---

### Q12. What is the output?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Boolean result = wait.until(
    ExpectedConditions.invisibilityOfElementLocated(
        By.id("loader")
    )
);

System.out.println(result);
```

Assume the loader disappears within 4 seconds.

A. true
B. false
C. null
D. TimeoutException

**Answer: A. true**

---

### Q13. What happens if the loader never disappears?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(
    ExpectedConditions.invisibilityOfElementLocated(
        By.id("loader")
    )
);

System.out.println("Page Loaded");
```

A. Page Loaded immediately
B. Page Loaded after 5 seconds
C. TimeoutException
D. NoSuchElementException

**Answer: C**

---

### Q14. What happens if the element does not exist?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

Boolean result = wait.until(
    ExpectedConditions.invisibilityOfElementLocated(
        By.id("loader")
    )
);

System.out.println(result);
```

A. true
B. false
C. NoSuchElementException
D. TimeoutException

**Answer: A. true**

---

### Q15. Identify the incorrect syntax.

A.

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));
```

B.

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));
```

C.

```java
wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

D.

```java
WebDriverWait wait =
    new WebDriverWait(Duration.ofSeconds(10), driver);
```

**Answer: D**

---

### Q16. What happens in this program?

```java
import java.time.Duration;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.*;

public class Demo {
    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.manage().timeouts()
              .implicitlyWait(Duration.ofSeconds(5));

        WebDriverWait wait =
            new WebDriverWait(driver, Duration.ofSeconds(10));

        driver.get("https://example.com");

        WebElement element = wait.until(
            ExpectedConditions.visibilityOfElementLocated(
                By.id("username")
            )
        );

        element.sendKeys("Sai");

        driver.quit();
    }
}
```

Which statement is correct?

A. Implicit and explicit waits can never be used in the same program
B. Mixing implicit and explicit waits can produce unpredictable combined waiting times
C. Explicit wait disables implicit wait automatically
D. Implicit wait overrides explicit wait completely

**Answer: B**

---

### Q17. What is the purpose of `pollingEvery()`?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.pollingEvery(Duration.ofSeconds(2));

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

A. Sets the total timeout to 2 seconds
B. Checks the condition approximately every 2 seconds
C. Checks the condition only twice
D. Waits exactly 2 seconds before starting the wait

**Answer: B**

---

### Q18. What is the output?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.pollingEvery(Duration.ofSeconds(1));

WebElement element = wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);

System.out.println("Found");
```

Assume the element becomes visible after 3 seconds.

A. Found immediately
B. Found after the condition succeeds, approximately after 3 seconds
C. TimeoutException
D. Found after exactly 10 seconds

**Answer: B**

---

### Q19. What happens when `findElement()` is used without a wait?

```java
driver.get("https://example.com");

driver.findElement(By.id("dynamic")).click();

System.out.println("Clicked");
```

Assume the element appears after 4 seconds.

A. Selenium automatically waits 4 seconds
B. NoSuchElementException can occur before the element appears
C. TimeoutException occurs after 10 seconds by default
D. Selenium retries automatically forever

**Answer: B**

---

### Q20. Which condition is appropriate before clicking a dynamically loaded button?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));
```

A.

```java
wait.until(
    ExpectedConditions.presenceOfElementLocated(
        By.id("submit")
    )
);
```

B.

```java
wait.until(
    ExpectedConditions.invisibilityOfElementLocated(
        By.id("submit")
    )
);
```

C.

```java
wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("submit")
    )
);
```

D.

```java
wait.until(
    ExpectedConditions.titleContains("submit")
);
```

**Answer: C**

---

### Q21. What happens?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("message")
    )
);

System.out.println("Visible");
```

Assume the element is present but hidden for 3 seconds and then becomes visible.

A. NoSuchElementException
B. Visible is printed after the element becomes visible
C. TimeoutException immediately
D. ElementNotVisibleException immediately

**Answer: B**

---

### Q22. What happens when an element is removed from the DOM after it is located?

```java
WebElement element =
    driver.findElement(By.id("submit"));

// Page dynamically refreshes and removes the element

element.click();
```

A. NoSuchElementException
B. StaleElementReferenceException
C. TimeoutException
D. InvalidSelectorException

**Answer: B**

---

### Q23. Which wait is suitable for waiting until an alert appears?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));
```

A.

```java
wait.until(ExpectedConditions.alertIsPresent());
```

B.

```java
wait.until(ExpectedConditions.visibilityOfElementLocated(
    By.id("alert")
));
```

C.

```java
wait.until(ExpectedConditions.titleContains("alert"));
```

D.

```java
wait.until(ExpectedConditions.numberOfWindowsToBe(1));
```

**Answer: A**

---

### Q24. What happens?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.numberOfWindowsToBe(2)
);

System.out.println("Two windows available");
```

Assume a second browser window opens after 4 seconds.

A. Prints immediately
B. Prints after the condition becomes true
C. NoSuchElementException
D. ElementNotVisibleException

**Answer: B**

---

### Q25. What is the output?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Boolean result = wait.until(
    ExpectedConditions.textToBePresentInElementLocated(
        By.id("status"),
        "Success"
    )
);

System.out.println(result);
```

Assume the element initially displays `Loading` and later displays `Success`.

A. true
B. false
C. null
D. NoSuchElementException immediately

**Answer: A**

---

### Q26. What happens?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.titleContains("Dashboard")
);

System.out.println(driver.getTitle());
```

Assume the page title changes to `Dashboard - Admin` after 5 seconds.

A. Prints the title after the condition succeeds
B. Prints the title immediately
C. NoSuchElementException
D. ElementNotVisibleException

**Answer: A**

---

### Q27. What is the output?

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Boolean result = wait.until(
    ExpectedConditions.invisibilityOfElementLocated(
        By.id("spinner")
    )
);

System.out.println(result);
```

Assume the spinner is present and visible initially, then disappears after 3 seconds.

A. true
B. false
C. null
D. TimeoutException

**Answer: A**

---

### Q28. What is the result of using `findElements()` with implicit wait?

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(5));

List<WebElement> elements =
    driver.findElements(By.className("product"));

System.out.println(elements.size());
```

Assume no matching elements appear during the wait.

A. NoSuchElementException
B. TimeoutException
C. Prints 0 after the implicit wait expires
D. Prints 1

**Answer: C**

---

### Q29. What happens in this integrated scenario?

```java
import java.time.Duration;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.*;

public class Demo {
    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.get("https://example.com");

        WebDriverWait wait =
            new WebDriverWait(driver, Duration.ofSeconds(10));

        wait.until(
            ExpectedConditions.invisibilityOfElementLocated(
                By.id("loader")
            )
        );

        WebElement button = wait.until(
            ExpectedConditions.elementToBeClickable(
                By.id("submit")
            )
        );

        button.click();

        System.out.println("Submitted");

        driver.quit();
    }
}
```

Assume the loader disappears and the button becomes clickable within 5 seconds.

A. Submitted
B. NoSuchElementException
C. TimeoutException
D. ElementNotVisibleException

**Answer: A. Submitted**

---

### Q30. Final integrated tricky question - implicit wait + explicit wait + visibility

```java
import java.time.Duration;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.*;

public class Demo {
    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.manage().timeouts()
              .implicitlyWait(Duration.ofSeconds(5));

        driver.get("https://example.com");

        WebDriverWait wait =
            new WebDriverWait(driver, Duration.ofSeconds(10));

        WebElement element = wait.until(
            ExpectedConditions.visibilityOfElementLocated(
                By.id("username")
            )
        );

        element.sendKeys("Sai");

        System.out.println("Entered");

        driver.quit();
    }
}
```

Assume the element is absent initially and appears after 7 seconds.

Which statement is correct?

A. The explicit wait always fails after 5 seconds
B. The explicit wait can succeed when the element appears, but mixing implicit and explicit waits can make the actual elapsed time difficult to predict
C. The implicit wait makes the element visible immediately
D. NoSuchElementException is guaranteed after 5 seconds

**Answer: B**

---

## Quick revision for the assessment

| Concept | Key point |
| --- | --- |
| Synchronization | Synchronizes test execution with webpage loading and dynamic elements |
| NoSuchElementException | Element cannot be located |
| ElementNotVisibleException | Legacy Selenium exception; in modern Selenium, visibility/interactability failures commonly surface as `ElementNotInteractableException` |
| Implicit wait | Global wait applied to element location |
| Explicit wait | Waits for a specified condition |
| `presenceOfElementLocated()` | Element exists in DOM |
| `visibilityOfElementLocated()` | Element exists and is visible |
| `elementToBeClickable()` | Element is visible and enabled |
| `invisibilityOfElementLocated()` | Element is hidden, absent or stale |
| `alertIsPresent()` | Waits for alert |
| `titleContains()` | Waits for title text |
| `textToBePresentInElementLocated()` | Waits for expected text |
| `numberOfWindowsToBe()` | Waits for expected number of windows |
| `pollingEvery()` | Controls condition-checking frequency |
| `TimeoutException` | Explicit wait condition did not succeed within its timeout |

**Important:** For modern Selenium 4, use `Duration.ofSeconds()` with both implicit and explicit waits. Prefer explicit waits for dynamic UI conditions and avoid mixing implicit and explicit waits because their combined timing can be unpredictable.

### ChatGPT

# Selenium Synchronization - 30 Advanced Code-Based MCQs (31-60)

(Infosys advanced preparation)

**Coverage:** Implicit wait, explicit wait, FluentWait, polling interval, ignored exceptions, `ExpectedConditions`, stale elements, dynamic DOM, AJAX loading, alerts, frames, windows, dropdowns, JavaScript execution and custom wait conditions.

Each question includes a complete Java code example. Assume Selenium 4, valid imports where omitted, and a working browser session.

---

### Q31. FluentWait with ignored exception

```java
WebDriver driver = new ChromeDriver();

FluentWait<WebDriver> wait =
    new FluentWait<>(driver)
        .withTimeout(Duration.ofSeconds(10))
        .pollingEvery(Duration.ofSeconds(2))
        .ignoring(NoSuchElementException.class);

WebElement element = wait.until(
    d -> d.findElement(By.id("username"))
);

System.out.println("Found");
```

Assume the element appears after 6 seconds. What happens?

A. NoSuchElementException immediately
B. Found is printed after the element is located
C. TimeoutException after 2 seconds
D. Found is printed after exactly 10 seconds

**Answer: B**

---

### Q32. FluentWait without ignoring exception

```java
WebDriver driver = new ChromeDriver();

FluentWait<WebDriver> wait =
    new FluentWait<>(driver)
        .withTimeout(Duration.ofSeconds(10))
        .pollingEvery(Duration.ofSeconds(2));

WebElement element = wait.until(
    d -> d.findElement(By.id("dynamic"))
);

System.out.println("Completed");
```

Assume the element is absent initially and appears after 5 seconds.

A. Completed is printed
B. NoSuchElementException is thrown on the first unsuccessful lookup
C. TimeoutException after 10 seconds
D. Selenium automatically ignores all exceptions

**Answer: B**

---

### Q33. FluentWait with multiple ignored exceptions

```java
FluentWait<WebDriver> wait =
    new FluentWait<>(driver)
        .withTimeout(Duration.ofSeconds(10))
        .pollingEvery(Duration.ofSeconds(1))
        .ignoring(NoSuchElementException.class)
        .ignoring(StaleElementReferenceException.class);

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("submit")
    )
);

System.out.println("Ready");
```

Which statement is correct?

A. Both exceptions are ignored during polling
B. Only NoSuchElementException is ignored
C. Only StaleElementReferenceException is ignored
D. All WebDriver exceptions are ignored

**Answer: A**

---

### Q34. Implicit wait with `findElements()`

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(8));

List<WebElement> elements =
    driver.findElements(By.className("product"));

System.out.println(elements.size());
```

Assume no matching elements appear.

A. NoSuchElementException
B. Prints 0 after the implicit wait period
C. TimeoutException
D. Prints -1

**Answer: B**

---

### Q35. Stale element with explicit wait

```java
WebElement button =
    driver.findElement(By.id("submit"));

// Page refresh replaces the button in the DOM

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.elementToBeClickable(button)
);

button.click();
```

What is the likely result?

A. Button is automatically refreshed by Selenium
B. StaleElementReferenceException may occur
C. NoSuchElementException is guaranteed
D. Button is clicked successfully

**Answer: B**

---

### Q36. Correct way to handle stale element by locator

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement button = wait.until(
    ExpectedConditions.refreshed(
        ExpectedConditions.elementToBeClickable(
            By.id("submit")
        )
    )
);

button.click();

System.out.println("Clicked");
```

What is the purpose of `refreshed()`?

A. Refreshes the browser
B. Re-evaluates the condition to handle DOM changes and stale references
C. Refreshes the WebDriver session
D. Refreshes the page source

**Answer: B**

---

### Q37. `stalenessOf()` condition

```java
WebElement oldElement =
    driver.findElement(By.id("result"));

driver.findElement(By.id("refresh")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.stalenessOf(oldElement)
);

System.out.println("Old element removed");
```

What does this wait check?

A. Old element becomes visible
B. Old element becomes clickable
C. Old element is no longer attached to the DOM
D. Old element receives text

**Answer: C**

---

### Q38. `visibilityOf()` versus `visibilityOfElementLocated()`

```java
WebElement element =
    driver.findElement(By.id("message"));

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.visibilityOf(element)
);
```

Which statement is correct?

A. It repeatedly locates the element using its locator
B. It waits for the supplied WebElement reference to become visible
C. It waits for the element to disappear
D. It creates a new WebElement reference every poll

**Answer: B**

---

### Q39. `elementToBeSelected()`

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement checkbox =
    driver.findElement(By.id("terms"));

wait.until(
    ExpectedConditions.elementToBeSelected(checkbox)
);

System.out.println("Selected");
```

Assume the checkbox becomes selected after 4 seconds.

A. Selected is printed
B. TimeoutException immediately
C. NoSuchElementException
D. Checkbox is automatically selected

**Answer: A**

---

### Q40. `elementSelectionStateToBe()`

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.elementSelectionStateToBe(
        By.id("terms"), false
    )
);

System.out.println("Unchecked");
```

What is being checked?

A. Checkbox is selected
B. Checkbox is not selected
C. Checkbox is visible
D. Checkbox is enabled

**Answer: B**

---

### Q41. `frameToBeAvailableAndSwitchToIt()`

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.frameToBeAvailableAndSwitchToIt(
        By.id("paymentFrame")
    )
);

driver.findElement(By.id("cardNumber"))
      .sendKeys("123456");

System.out.println("Entered");
```

What does the expected condition do?

A. Waits for the frame and switches into it
B. Waits for the frame but does not switch
C. Switches to the parent frame
D. Closes the frame

**Answer: A**

---

### Q42. Alert wait and accept

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Alert alert = wait.until(
    ExpectedConditions.alertIsPresent()
);

alert.accept();

System.out.println("Accepted");
```

Assume an alert appears after 3 seconds.

A. Accepted is printed
B. NoSuchElementException
C. TimeoutException immediately
D. Alert is dismissed automatically before the wait

**Answer: A**

---

### Q43. `textToBePresentInElementValue()`

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Boolean result = wait.until(
    ExpectedConditions.textToBePresentInElementValue(
        By.id("username"), "Sai"
    )
);

System.out.println(result);
```

Assume the textbox initially contains `S` and later contains `Sai`.

A. false
B. true
C. null
D. NoSuchElementException immediately

**Answer: B**

---

### Q44. `attributeToBe()`

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.attributeToBe(
        By.id("submit"),
        "disabled",
        "false"
    )
);

System.out.println("Enabled");
```

Assume the `disabled` attribute changes to the expected value.

A. Enabled is printed
B. TimeoutException immediately
C. NoSuchElementException even if the element exists
D. Selenium changes the attribute automatically

**Answer: A**

---

### Q45. `numberOfElementsToBe()`

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

List<WebElement> products = wait.until(
    ExpectedConditions.numberOfElementsToBe(
        By.className("product"), 5
    )
);

System.out.println(products.size());
```

Assume the product count changes from 2 to 5.

A. 2
B. 5
C. 10
D. TimeoutException

**Answer: B**

---

### Q46. `visibilityOfAllElementsLocatedBy()`

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

List<WebElement> elements = wait.until(
    ExpectedConditions.visibilityOfAllElementsLocatedBy(
        By.className("product")
    )
);

System.out.println(elements.size());
```

Assume 3 matching elements exist, but one remains hidden throughout the wait.

A. Prints 3
B. Prints 2
C. TimeoutException
D. NoSuchElementException

**Answer: C**

---

### Q47. `visibilityOfAllElements()` with an empty list

```java
List<WebElement> elements =
    driver.findElements(By.className("product"));

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

List<WebElement> result = wait.until(
    ExpectedConditions.visibilityOfAllElements(elements)
);

System.out.println(result.size());
```

Assume `findElements()` returns an empty list.

A. TimeoutException
B. Prints 0
C. NoSuchElementException
D. Prints 1

**Answer: B**

---

### Q48. `or()` condition

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.or(
        ExpectedConditions.titleContains("Dashboard"),
        ExpectedConditions.visibilityOfElementLocated(
            By.id("login")
        )
    )
);

System.out.println("Condition satisfied");
```

When does the wait complete?

A. Both conditions must be true
B. Either one of the conditions becomes true
C. Neither condition must be true
D. It always waits for 10 seconds

**Answer: B**

---

### Q49. `and()` condition

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.and(
        ExpectedConditions.titleContains("Dashboard"),
        ExpectedConditions.visibilityOfElementLocated(
            By.id("welcome")
        )
    )
);

System.out.println("Ready");
```

When does the wait complete?

A. Either condition becomes true
B. Both conditions become true
C. Only title is checked
D. Only element visibility is checked

**Answer: B**

---

### Q50. `not()` condition

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.not(
        ExpectedConditions.titleContains("Loading")
    )
);

System.out.println("Loading Finished");
```

Assume the title changes from `Loading` to `Dashboard`.

A. Loading Finished is printed after the title no longer contains Loading
B. TimeoutException immediately
C. It waits until the title contains Loading
D. It closes the browser

**Answer: A**

---

### Q51. Custom wait condition

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Boolean result = wait.until(d -> {
    WebElement element =
        d.findElement(By.id("status"));

    return element.getText().equals("Completed");
});

System.out.println(result);
```

What happens if the status changes to `Completed` within the timeout?

A. Prints true
B. Prints false
C. NoSuchElementException immediately
D. TimeoutException immediately

**Answer: A**

---

### Q52. Custom wait with `findElements()`

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Boolean result = wait.until(d ->
    d.findElements(By.className("product")).size() >= 3
);

System.out.println(result);
```

Assume the product count increases from 1 to 3.

A. true
B. false
C. NoSuchElementException
D. TimeoutException

**Answer: A**

---

### Q53. FluentWait polling interval

```java
FluentWait<WebDriver> wait =
    new FluentWait<>(driver)
        .withTimeout(Duration.ofSeconds(12))
        .pollingEvery(Duration.ofSeconds(3))
        .ignoring(NoSuchElementException.class);

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

What does the 3-second polling interval mean?

A. The entire wait lasts 3 seconds
B. Selenium checks the condition approximately every 3 seconds
C. Selenium checks exactly 3 times
D. The wait starts after 3 seconds

**Answer: B**

---

### Q54. `withMessage()` in FluentWait

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.withMessage("Username did not become visible");

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

Assume the element never becomes visible.

What is the purpose of `withMessage()`?

A. Changes the wait duration
B. Provides a custom timeout message
C. Ignores NoSuchElementException
D. Makes the element visible

**Answer: B**

---

### Q55. `Thread.sleep()` versus explicit wait

```java
driver.findElement(By.id("search")).click();

Thread.sleep(5000);

driver.findElement(By.id("result")).click();

System.out.println("Done");
```

Assume the result appears after 2 seconds.

Which statement is correct?

A. The program waits only until the result appears
B. The program waits the full 5 seconds before continuing
C. Selenium skips the remaining 3 seconds
D. Thread.sleep() automatically checks element visibility

**Answer: B**

---

### Q56. Explicit wait with a custom timeout

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(3));

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("result")
    )
);

System.out.println("Found");
```

Assume the element appears after 5 seconds.

A. Found
B. TimeoutException
C. NoSuchElementException immediately
D. StaleElementReferenceException

**Answer: B**

---

### Q57. Wait for URL change

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

driver.findElement(By.id("login")).click();

wait.until(
    ExpectedConditions.urlContains("dashboard")
);

System.out.println(driver.getCurrentUrl());
```

Assume the URL changes to `https://example.com/dashboard` after login.

A. Prints the dashboard URL
B. Prints the old URL immediately
C. NoSuchElementException
D. ElementNotVisibleException

**Answer: A**

---

### Q58. Wait for dropdown option selection

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement option =
    driver.findElement(By.id("india"));

wait.until(
    ExpectedConditions.elementToBeSelected(option)
);

System.out.println("India selected");
```

Assume the option becomes selected after 3 seconds.

A. India selected
B. TimeoutException
C. NoSuchElementException immediately
D. Selenium selects the option automatically

**Answer: A**

---

### Q59. Combined loader + stale element handling

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(15));

wait.until(
    ExpectedConditions.invisibilityOfElementLocated(
        By.id("loader")
    )
);

WebElement button = wait.until(
    ExpectedConditions.refreshed(
        ExpectedConditions.elementToBeClickable(
            By.id("submit")
        )
    )
);

button.click();

System.out.println("Submitted");
```

Assume the loader disappears, the button is replaced once in the DOM, and the new button becomes clickable within 10 seconds.

A. Submitted
B. StaleElementReferenceException is guaranteed
C. TimeoutException immediately
D. NoSuchElementException immediately

**Answer: A**

---

### Q60. Final integrated challenge - FluentWait + dynamic element + stale reference

```java
import java.time.Duration;
import org.openqa.selenium.*;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.*;

public class Demo {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.get("https://example.com");

        FluentWait<WebDriver> wait =
            new FluentWait<>(driver)
                .withTimeout(Duration.ofSeconds(15))
                .pollingEvery(Duration.ofSeconds(2))
                .ignoring(NoSuchElementException.class)
                .ignoring(StaleElementReferenceException.class);

        WebElement button = wait.until(d -> {

            WebElement element =
                d.findElement(By.id("submit"));

            if (element.isDisplayed() && element.isEnabled()) {
                return element;
            }

            return null;
        });

        button.click();

        System.out.println("Success");

        driver.quit();
    }
}
```

Assume:

- The button is initially absent.
- It appears after 4 seconds.
- It is initially disabled.
- It becomes enabled after 6 seconds.
- It remains in the DOM after becoming enabled.

What happens?

A. NoSuchElementException immediately
B. TimeoutException after 4 seconds
C. Success is printed after the button becomes available and enabled
D. The button is clicked while disabled

**Answer: C**

---

## Advanced revision table

| Method / condition | What it checks |
| --- | --- |
| `presenceOfElementLocated()` | Element exists in DOM |
| `visibilityOfElementLocated()` | Element exists and is visible |
| `elementToBeClickable()` | Visible and enabled |
| `stalenessOf()` | Element is detached from DOM |
| `invisibilityOfElementLocated()` | Element is hidden, absent or stale |
| `alertIsPresent()` | Alert exists |
| `frameToBeAvailableAndSwitchToIt()` | Frame exists and switches to it |
| `numberOfWindowsToBe()` | Expected number of windows |
| `numberOfElementsToBe()` | Expected number of matching elements |
| `textToBePresentInElementValue()` | Expected text in element value |
| `attributeToBe()` | Attribute has expected value |
| `elementToBeSelected()` | Element is selected |
| `visibilityOfAllElementsLocatedBy()` | All matching elements are visible |
| `refreshed()` | Re-evaluates a condition after DOM changes |
| `and()` | All conditions must be true |
| `or()` | At least one condition must be true |
| `not()` | Negates a condition |
| `FluentWait` | Custom timeout, polling and ignored exceptions |

**Important exam traps:**

1. `findElement()` throws `NoSuchElementException`; `findElements()` returns an empty list.
2. `presenceOfElementLocated()` does not guarantee visibility.
3. `elementToBeClickable()` does not guarantee that an overlay will not intercept the click.
4. `Thread.sleep()` always waits for its specified duration unless interrupted.
5. `FluentWait` supports configurable polling and ignored exceptions.
6. `stalenessOf()` waits for the old element reference to become stale; it does not locate the replacement element.

### ChatGPT

# Selenium WebDriver - 30 Advanced Interaction MCQs (61-90)

**Infosys preparation | Code-based | Selenium 4**

Topics: Radio buttons, checkboxes, dropdowns, HTML tables, nested frames, frame switching by name/index/WebElement, `parentFrame()` and `defaultContent()`.

Assume the browser is already launched and `driver` is initialized. Each question includes HTML and Java interaction code. Choose the correct output or behaviour.

## Section 1: Radio button interactions

### Q61. Selecting a radio button using `click()`

**HTML**

```html
<form>

![](chatgpt-widget:3d5a1114-4c10-4a65-b9a8-e1516788c1c7/0)

    <label for="female">Female</label>
</form>
```



```java
WebElement male = driver.findElement(By.id("male"));
WebElement female = driver.findElement(By.id("female"));

female.click();

System.out.println(male.isSelected());
System.out.println(female.isSelected());
```

A.

```text
true
false
```

B.

```text
false
true
```

C.

```text
true
true
```

D.

```text
false
false
```

**Answer: B**

### Q62. Checking radio button selection before clicking

**HTML**

```html
<input type="radio" id="yes" name="answer" value="Yes">
<input type="radio" id="no" name="answer" value="No">
```

**Java**

```java
WebElement yes = driver.findElement(By.id("yes"));

if (!yes.isSelected()) {
    yes.click();
}

System.out.println(yes.isSelected());
```

A. false
B. true
C. NoSuchElementException
D. ElementNotInteractableException

**Answer: B**

### Q63. Selecting radio buttons using a common name

**HTML**

```html
<input type="radio" name="course" value="Java">Java
<input type="radio" name="course" value="Python">Python
<input type="radio" name="course" value="SQL">SQL
```

**Java**

```java
List<WebElement> radios =
    driver.findElements(By.name("course"));

for (WebElement radio : radios) {
    if (radio.getAttribute("value").equals("Python")) {
        radio.click();
        break;
    }
}

System.out.println(
    driver.findElement(
        By.cssSelector("input[value='Python']")
    ).isSelected()
);
```

A. true
B. false
C. 3
D. NoSuchElementException

**Answer: A**

### Q64. Clicking an already selected radio button

**HTML**

```html
<input type="radio" id="java" name="course" checked>
```

**Java**

```java
WebElement radio = driver.findElement(By.id("java"));

radio.click();

System.out.println(radio.isSelected());
```

A. false
B. true
C. ElementNotInteractableException
D. NoSuchElementException

**Answer: B**

### Q65. Radio button selection using XPath

**HTML**

```html
<input type="radio" name="payment" value="Cash">Cash
<input type="radio" name="payment" value="Card">Card
<input type="radio" name="payment" value="UPI">UPI
```

**Java**

```java
driver.findElement(
    By.xpath("//input[@name='payment' and @value='UPI']")
).click();

System.out.println(
    driver.findElement(
        By.xpath("//input[@name='payment' and @value='UPI']")
    ).isSelected()
);
```

A. true
B. false
C. 3
D. InvalidSelectorException

**Answer: A**

## Section 2: Checkbox interactions

### Q66. Selecting multiple checkboxes

**HTML**

```html
<input type="checkbox" id="java" value="Java">Java
<input type="checkbox" id="python" value="Python">Python
<input type="checkbox" id="sql" value="SQL">SQL
```

**Java**

```java
driver.findElement(By.id("java")).click();
driver.findElement(By.id("sql")).click();

System.out.println(
    driver.findElement(By.id("java")).isSelected()
);

System.out.println(
    driver.findElement(By.id("sql")).isSelected()
);
```

A.

```text
true
true
```

B.

```text
true
false
```

C.

```text
false
true
```

D.

```text
false
false
```

**Answer: A**

### Q67. Toggle behaviour of checkbox

**HTML**

```html
<input type="checkbox" id="terms">
```

**Java**

```java
WebElement checkbox = driver.findElement(By.id("terms"));

checkbox.click();
checkbox.click();

System.out.println(checkbox.isSelected());
```

A. true
B. false
C. Exception
D. null

**Answer: B**

### Q68. Select checkbox only if unchecked

**HTML**

```html
<input type="checkbox" id="subscribe">
```

**Java**

```java
WebElement checkbox =
    driver.findElement(By.id("subscribe"));

if (!checkbox.isSelected()) {
    checkbox.click();
}

System.out.println(checkbox.isSelected());
```

Assume the checkbox is initially selected.

A. true
B. false
C. It gets selected twice
D. Exception

**Answer: A**

### Q69. Selecting all checkboxes using `findElements()`

**HTML**

```html
<input type="checkbox" name="skills" value="Java">
<input type="checkbox" name="skills" value="Python">
<input type="checkbox" name="skills" value="SQL">
```

**Java**

```java
List<WebElement> checkboxes =
    driver.findElements(By.name("skills"));

for (WebElement checkbox : checkboxes) {
    if (!checkbox.isSelected()) {
        checkbox.click();
    }
}

for (WebElement checkbox : checkboxes) {
    System.out.println(checkbox.isSelected());
}
```

A.

```text
false
false
false
```

B.

```text
true
true
true
```

C.

```text
true
false
true
```

D. NoSuchElementException

**Answer: B**

### Q70. Selecting checkbox by attribute value

**HTML**

```html
<input type="checkbox" name="skills" value="Java">
<input type="checkbox" name="skills" value="Python">
<input type="checkbox" name="skills" value="Selenium">
```

**Java**

```java
List<WebElement> checkboxes =
    driver.findElements(By.name("skills"));

for (WebElement checkbox : checkboxes) {
    if (checkbox.getAttribute("value").equals("Selenium")) {
        checkbox.click();
    }
}

System.out.println(
    driver.findElement(
        By.cssSelector("input[value='Selenium']")
    ).isSelected()
);
```

A. true
B. false
C. 3
D. InvalidSelectorException

**Answer: A**

## Section 3: Dropdown interactions

### Q71. Selecting dropdown by visible text

**HTML**

```html
<select id="course">
    <option value="1">Java</option>
    <option value="2">Python</option>
    <option value="3">SQL</option>
</select>
```

**Java**

```java
WebElement dropdown =
    driver.findElement(By.id("course"));

Select select = new Select(dropdown);

select.selectByVisibleText("Python");

System.out.println(select.getFirstSelectedOption().getText());
```

A. Java
B. Python
C. SQL
D. 2

**Answer: B**

### Q72. Selecting dropdown by value

**HTML**

```html
<select id="city">

![](chatgpt-widget:3d5a1114-4c10-4a65-b9a8-e1516788c1c7/2)

</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("city"))
);

select.selectByValue("hy");

System.out.println(
    select.getFirstSelectedOption().getText()
);
```

A. Chennai
B. Bangalore
C. Hyderabad
D. hy

**Answer: C**

### Q73. Selecting dropdown by index

**HTML**

```html
<select id="department">

![](chatgpt-widget:3d5a1114-4c10-4a65-b9a8-e1516788c1c7/3)

</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("department"))
);

select.selectByIndex(2);

System.out.println(
    select.getFirstSelectedOption().getText()
);
```

A. HR
B. Development
C. Testing
D. Support

**Answer: C**

### Q74. Getting all dropdown options

**HTML**

```html
<select id="browser">

![](chatgpt-widget:3d5a1114-4c10-4a65-b9a8-e1516788c1c7/4)

</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("browser"))
);

List<WebElement> options = select.getOptions();

for (WebElement option : options) {
    System.out.println(option.getText());
}
```

What is the output?

A.

```text
c
f
e
```

B.

```text
Chrome
Firefox
Edge
```

C.

```text
3
```

D.

```text
Chrome
```

**Answer: B**

### Q75. Getting the first selected option

**HTML**

```html
<select id="country">

![](chatgpt-widget:3d5a1114-4c10-4a65-b9a8-e1516788c1c7/5)

</select>
```



```java
Select select = new Select(
    driver.findElement(By.id("country"))
);

WebElement selected = select.getFirstSelectedOption();

System.out.println(selected.getAttribute("value"));
System.out.println(selected.getText());
```

A.

```text
in
India
```

B.

```text
us
USA
```

C.

```text
uk
UK
```

D.

```text
USA
us
```

**Answer: B**

### Q76. Checking whether dropdown is multi-select

**HTML**

```html
<select id="skills" multiple>

![](chatgpt-widget:3d5a1114-4c10-4a65-b9a8-e1516788c1c7/7)

</select>
```



```java
Select select = new Select(
    driver.findElement(By.id("skills"))
);

System.out.println(select.isMultiple());
```

A. true
B. false
C. 3
D. Exception

**Answer: A**

### Q77. Selecting multiple options and retrieving them

**HTML**

```html
<select id="skills" multiple>

![](chatgpt-widget:3d5a1114-4c10-4a65-b9a8-e1516788c1c7/9)

    <option value="sql">SQL</option>
    <option value="selenium">Selenium</option>
</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("skills"))
);

select.selectByVisibleText("Java");
select.selectByVisibleText("SQL");

List<WebElement> selected =
    select.getAllSelectedOptions();

for (WebElement option : selected) {
    System.out.println(option.getText());
}
```

A.

```text
Java
SQL
```

B.

```text
Selenium
```

C.

```text
Java
SQL
Selenium
```

D. Exception

**Answer: A**

### Q78. Deselecting all options

**HTML**

```html
<select id="skills" multiple>
    <option value="java" selected>Java</option>
    <option value="sql" selected>SQL</option>
    <option value="python">Python</option>
</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("skills"))
);

select.deselectAll();

System.out.println(
    select.getAllSelectedOptions().size()
);
```

A. 3
B. 2
C. 1
D. 0

**Answer: D**

### Q79. Selecting an option from a non-select dropdown

**HTML**

```html
<div id="courseDropdown">
    <button id="dropdownButton">Select Course</button>

    <ul id="options" style="display:none">
        <li>Java</li>
        <li>Python</li>
        <li>SQL</li>
    </ul>
</div>
```

**Java**

```java
driver.findElement(By.id("dropdownButton")).click();

List<WebElement> options =
    driver.findElements(By.cssSelector("#options li"));

for (WebElement option : options) {
    if (option.getText().equals("Python")) {
        option.click();
        break;
    }
}
```

Which statement is correct?

A. `Select` class is mandatory for every dropdown
B. `Select` class works only with HTML `<select>` elements
C. `Select` class works with every `<div>`
D. `selectByVisibleText()` works on any WebElement

**Answer: B**

### Q80. Invalid dropdown selection

**HTML**

```html
<select id="course">
    <option value="1">Java</option>
    <option value="2">Python</option>
</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("course"))
);

select.selectByVisibleText("Selenium");
```

What happens?

A. Java gets selected
B. Python gets selected
C. NoSuchElementException
D. InvalidSelectorException

**Answer: C**

## Section 4: HTML table interactions

### Q81. Retrieving all table rows

**HTML**

```html
<table id="employeeTable" border="1">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Salary</th>
    </tr>
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>30000</td>
    </tr>
    <tr>
        <td>102</td>
        <td>Priya</td>
        <td>40000</td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("employeeTable"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

System.out.println(rows.size());
```

A. 2
B. 3
C. 6
D. 9

**Answer: B**

### Q82. Retrieving columns using `th`, otherwise `td`

**HTML**

```html
<table id="employeeTable" border="1">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Salary</th>
    </tr>
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>30000</td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("employeeTable"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

for (WebElement row : rows) {

    List<WebElement> cols =
        row.findElements(By.tagName("th"));

    if (cols.isEmpty()) {
        cols = row.findElements(By.tagName("td"));
    }

    for (WebElement col : cols) {
        System.out.print(col.getText() + " ");
    }

    System.out.println();
}
```

What is the output?

A.

```text
ID Name Salary
101 Arun 30000
```

B.

```text
101 Arun 30000
```

C.

```text
ID Name Salary
```

D. NoSuchElementException

**Answer: A**

### Q83. Retrieving a specific cell using row and column index

**HTML**

```html
<table id="employeeTable" border="1">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Salary</th>
    </tr>
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>30000</td>
    </tr>
    <tr>
        <td>102</td>
        <td>Priya</td>
        <td>40000</td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("employeeTable"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

List<WebElement> cols =
    rows.get(2).findElements(By.tagName("td"));

System.out.println(cols.get(1).getText());
```

A. ID
B. Arun
C. Priya
D. 40000

**Answer: C**

### Q84. Printing only employee names

**HTML**

```html
<table id="employeeTable">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Salary</th>
    </tr>
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>30000</td>
    </tr>
    <tr>
        <td>102</td>
        <td>Priya</td>
        <td>40000</td>
    </tr>
    <tr>
        <td>103</td>
        <td>Kumar</td>
        <td>50000</td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("employeeTable"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

for (int i = 1; i < rows.size(); i++) {

    List<WebElement> cols =
        rows.get(i).findElements(By.tagName("td"));

    System.out.println(cols.get(1).getText());
}
```

A.

```text
Name
Arun
Priya
Kumar
```

B.

```text
Arun
Priya
Kumar
```

C.

```text
101
102
103
```

D. Exception

**Answer: B**

### Q85. Finding employee by name and printing salary

**HTML**

```html
<table id="employeeTable">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Salary</th>
    </tr>
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>30000</td>
    </tr>
    <tr>
        <td>102</td>
        <td>Priya</td>
        <td>40000</td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("employeeTable"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

for (int i = 1; i < rows.size(); i++) {

    List<WebElement> cols =
        rows.get(i).findElements(By.tagName("td"));

    if (cols.get(1).getText().equals("Priya")) {
        System.out.println(cols.get(2).getText());
        break;
    }
}
```

A. 101
B. 30000
C. 40000
D. Priya

**Answer: C**

## Section 5: Frame interactions

Use these HTML files for Q86-Q90.

**master.html**

```html
<!DOCTYPE html>
<html>
<body>
    <iframe name="left" src="left.html"></iframe>
    <iframe name="center" src="center.html"></iframe>
    <iframe name="right" src="right.html"></iframe>
</body>
</html>
```

**left.html**

```html
<h1>LEFT FRAME</h1>
```

**center.html**

```html
<!DOCTYPE html>
<html>
<body>
    <h1>CENTER FRAME</h1>

    <iframe name="inner" src="inner.html"></iframe>
</body>
</html>
```

**inner.html**

```html
<h1>INNER FRAME</h1>
```

**right.html**

```html
<h1>RIGHT FRAME</h1>
```

### Q86. Switching to frame using name

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame("right");

WebElement heading =
    driver.findElement(By.tagName("h1"));

System.out.println(heading.getText());
```

A. LEFT FRAME
B. CENTER FRAME
C. RIGHT FRAME
D. INNER FRAME

**Answer: C**

### Q87. Switching to frame using index

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame(1);

String text = driver.findElement(
    By.tagName("h1")
).getText();

System.out.println(text);
```

Assume the frame order is left, center, right.

A. LEFT FRAME
B. CENTER FRAME
C. RIGHT FRAME
D. INNER FRAME

**Answer: B**

### Q88. Switching to nested frame and returning to parent

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame("center");

driver.switchTo().frame("inner");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

driver.switchTo().parentFrame();

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

What is the output?

A.

```text
CENTER FRAME
INNER FRAME
```

B.

```text
INNER FRAME
CENTER FRAME
```

C.

```text
LEFT FRAME
RIGHT FRAME
```

D. NoSuchElementException

**Answer: B**

### Q89. Returning to the main page using `defaultContent()`

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame("center");
driver.switchTo().frame("inner");

driver.switchTo().defaultContent();

System.out.println(
    driver.findElement(By.tagName("body")).getText()
);
```

What does `defaultContent()` do?

A. Switches to the immediate parent frame
B. Switches to the main document from any nested frame
C. Switches to the right frame
D. Closes all frames

**Answer: B**

### Q90. Complete frame navigation - advanced

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

// Left frame
driver.switchTo().frame("left");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

// Return to master
driver.switchTo().defaultContent();

// Center frame
driver.switchTo().frame("center");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

// Inner frame
driver.switchTo().frame("inner");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

// Return to center
driver.switchTo().parentFrame();

// Right frame cannot be accessed directly from center.
// Return to master first.
driver.switchTo().defaultContent();

driver.switchTo().frame("right");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

What is the output?

A.

```text
LEFT FRAME
CENTER FRAME
INNER FRAME
RIGHT FRAME
```

B.

```text
LEFT FRAME
INNER FRAME
CENTER FRAME
RIGHT FRAME
```

C.

```text
CENTER FRAME
LEFT FRAME
INNER FRAME
RIGHT FRAME
```

D. NoSuchElementException after INNER FRAME

**Answer: A**

---

## Quick revision: important Selenium interaction methods

| Interaction | Method |
| --- | --- |
| Radio button click | `radio.click()` |
| Check selected | `isSelected()` |
| Check visibility | `isDisplayed()` |
| Check enabled | `isEnabled()` |
| Select dropdown by text | `selectByVisibleText()` |
| Select dropdown by value | `selectByValue()` |
| Select dropdown by index | `selectByIndex()` |
| Get all dropdown options | `getOptions()` |
| Get selected option | `getFirstSelectedOption()` |
| Get all selected options | `getAllSelectedOptions()` |
| Check multi-select | `isMultiple()` |
| Deselect all | `deselectAll()` |
| Find table rows | `findElements(By.tagName("tr"))` |
| Find table headers | `findElements(By.tagName("th"))` |
| Find table columns | `findElements(By.tagName("td"))` |
| Switch frame by index | `switchTo().frame(1)` |
| Switch frame by name | `switchTo().frame("right")` |
| Switch frame by WebElement | `switchTo().frame(frameElement)` |
| Return to parent frame | `switchTo().parentFrame()` |
| Return to main document | `switchTo().defaultContent()` |

### ChatGPT

# Selenium WebDriver - 30 More Advanced MCQs (91-120)

(Infosys assessment preparation)

**Topics:** Radio buttons, checkboxes, dropdowns, dynamic HTML tables, nested frames, frame switching, table row/column traversal, and integrated interactions.

Assume Selenium 4 and an initialized `WebDriver driver`. Each question includes HTML and Java code. Answers are immediately after each question.

## Section 1: Advanced radio button interactions

### Q91. Radio buttons with same name and different values

**HTML**

```html
<input type="radio" name="plan" value="Basic" checked>
<input type="radio" name="plan" value="Premium">
<input type="radio" name="plan" value="Enterprise">
```

**Java**

```java
List<WebElement> radios =
    driver.findElements(By.name("plan"));

for (WebElement radio : radios) {
    if (radio.getAttribute("value").equals("Enterprise")) {
        radio.click();
    }
}

for (WebElement radio : radios) {
    System.out.println(
        radio.getAttribute("value") + " : " +

![](chatgpt-widget:094056d3-8dad-4de8-9b2d-90a00fb2b38a/0)

    );
}
```

A.

```text
Basic : true
Premium : false
Enterprise : true
```

B.

```text
Basic : false
Premium : false
Enterprise : true
```

C.

```text
Basic : true
Premium : true
Enterprise : true
```

D.

```text
Basic : false
Premium : true
Enterprise : false
```

**Answer: B**

### Q92. Radio button selection using `getAttribute()`

**HTML**

```html
<input type="radio" name="gender" value="Male">
<input type="radio" name="gender" value="Female" checked>
```



```java
WebElement radio =
    driver.findElement(By.cssSelector(
        "input[name='gender']:checked"
    ));

System.out.println(radio.getAttribute("value"));
```

A. Male
B. Female
C. gender
D. null

**Answer: B**

### Q93. Selecting radio button using a label

**HTML**

```html
<input type="radio" id="java" name="course" value="Java">
<label for="java">Java Course</label>
```

**Java**

```java
driver.findElement(
    By.xpath("//label[text()='Java Course']")
).click();

System.out.println(
    driver.findElement(By.id("java")).isSelected()
);
```

A. true
B. false
C. NoSuchElementException
D. InvalidSelectorException

**Answer: A**

### Q94. Selecting only enabled radio buttons

**HTML**

```html
<input type="radio" name="mode" value="Online">
<input type="radio" name="mode" value="Offline" disabled>
<input type="radio" name="mode" value="Hybrid">
```

**Java**

```java
List<WebElement> radios =
    driver.findElements(By.name("mode"));

for (WebElement radio : radios) {
    if (radio.isEnabled()) {
        radio.click();
        break;
    }
}

System.out.println(
    driver.findElement(
        By.cssSelector("input[value='Online']")
    ).isSelected()
);
```

A. true
B. false
C. ElementNotInteractableException
D. NoSuchElementException

**Answer: A**

### Q95. Counting selected radio buttons

**HTML**

```html
<input type="radio" name="answer" value="A" checked>
<input type="radio" name="answer" value="B">
<input type="radio" name="answer" value="C">
```

**Java**

```java
List<WebElement> radios =
    driver.findElements(By.name("answer"));

int count = 0;

for (WebElement radio : radios) {
    if (radio.isSelected()) {
        count++;
    }
}

System.out.println(count);
```

A. 0
B. 1
C. 2
D. 3

**Answer: B**

## Section 2: Advanced checkbox interactions

### Q96. Select all except one checkbox

**HTML**

```html
<input type="checkbox" name="skill" value="Java">
<input type="checkbox" name="skill" value="Python">
<input type="checkbox" name="skill" value="SQL">
<input type="checkbox" name="skill" value="C++">
```

**Java**

```java
List<WebElement> boxes =
    driver.findElements(By.name("skill"));

for (WebElement box : boxes) {
    if (!box.getAttribute("value").equals("SQL")) {
        box.click();
    }
}

for (WebElement box : boxes) {
    System.out.println(
        box.getAttribute("value") + " " +
        box.isSelected()
    );
}
```

A.

```text
Java true
Python true
SQL false
C++ true
```

B.

```text
Java true
Python true
SQL true
C++ true
```

C.

```text
Java false
Python false
SQL true
C++ false
```

D.

```text
Java true
Python false
SQL false
C++ true
```

**Answer: A**

### Q97. Deselect only selected checkboxes

**HTML**

```html
<input type="checkbox" name="hobby" value="Reading" checked>
<input type="checkbox" name="hobby" value="Music">
<input type="checkbox" name="hobby" value="Sports" checked>
```

**Java**

```java
List<WebElement> boxes =
    driver.findElements(By.name("hobby"));

for (WebElement box : boxes) {
    if (box.isSelected()) {
        box.click();
    }
}

for (WebElement box : boxes) {
    System.out.println(box.isSelected());
}
```

A.

```text
true
false
true
```

B.

```text
false
false
false
```

C.

```text
true
true
true
```

D.

```text
false
true
false
```

**Answer: B**

### Q98. Checkbox using CSS selector

**HTML**

```html
<input type="checkbox" id="terms" checked>
<input type="checkbox" id="newsletter">
```

**Java**

```java
WebElement checkbox =
    driver.findElement(
        By.cssSelector("input[type='checkbox']:checked")
    );

System.out.println(checkbox.getAttribute("id"));
```

A. terms
B. newsletter
C. checkbox
D. null

**Answer: A**

### Q99. Difference between `checked` attribute and `isSelected()`

**HTML**

```html
<input type="checkbox" id="agree" checked>
```

**Java**

```java
WebElement box = driver.findElement(By.id("agree"));

System.out.println(box.getAttribute("checked"));
System.out.println(box.isSelected());

box.click();

System.out.println(box.getAttribute("checked"));
System.out.println(box.isSelected());
```

Which output is expected in a typical browser with this markup?

A.

```text
true
true
false
false
```

B.

```text
true
true
true
false
```

C.

```text
false
false
false
false
```

D.

```text
true
false
false
true
```

**Answer: B**

### Q100. Count selected checkboxes

**HTML**

```html
<input type="checkbox" name="item" checked>
<input type="checkbox" name="item">
<input type="checkbox" name="item" checked>
<input type="checkbox" name="item">
```

**Java**

```java
List<WebElement> boxes =
    driver.findElements(By.name("item"));

long count = boxes.stream()
    .filter(WebElement::isSelected)
    .count();

System.out.println(count);
```

A. 1
B. 2
C. 3
D. 4

**Answer: B**

## Section 3: Advanced dropdown interactions

### Q101. Dropdown with a disabled option

**HTML**

```html
<select id="course">
    <option value="">Select</option>
    <option value="java">Java</option>
    <option value="python" disabled>Python</option>
    <option value="sql">SQL</option>
</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("course"))
);

select.selectByVisibleText("Python");
```

What happens?

A. Python is selected successfully
B. NoSuchElementException
C. ElementNotInteractableException
D. SQL is selected automatically

**Answer: C**

### Q102. Retrieving only selected options

**HTML**

```html
<select id="skills" multiple>
    <option selected>Java</option>
    <option>Python</option>
    <option selected>SQL</option>
    <option>Selenium</option>
</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("skills"))
);

for (WebElement option : select.getAllSelectedOptions()) {
    System.out.println(option.getText());
}
```

A.

```text
Java
Python
SQL
Selenium
```

B.

```text
Java
SQL
```

C.

```text
Python
Selenium
```

D. Exception

**Answer: B**

### Q103. Selecting by index when placeholder exists

**HTML**

```html
<select id="city">

![](chatgpt-widget:094056d3-8dad-4de8-9b2d-90a00fb2b38a/2)

</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("city"))
);

select.selectByIndex(0);

System.out.println(
    select.getFirstSelectedOption().getText()
);
```

A. Chennai
B. Bangalore
C. Hyderabad
D. Choose City

**Answer: D**

### Q104. Selecting options dynamically by partial text

**HTML**

```html
<select id="country">

![](chatgpt-widget:094056d3-8dad-4de8-9b2d-90a00fb2b38a/3)

</select>
```



```java
Select select = new Select(
    driver.findElement(By.id("country"))
);

for (WebElement option : select.getOptions()) {
    if (option.getText().contains("United")) {
        System.out.println(option.getText());
    }
}
```

A.

```text
India
```

B.

```text
United States
United Kingdom
United Arab Emirates
```

C.

```text
United Kingdom
```

D. Exception

**Answer: B**

### Q105. Selecting and deselecting multiple options

**HTML**

```html
<select id="languages" multiple>

![](chatgpt-widget:094056d3-8dad-4de8-9b2d-90a00fb2b38a/5)

    <option>SQL</option>
</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("languages"))
);

select.selectByIndex(0);
select.selectByIndex(1);
select.selectByIndex(2);

select.deselectByIndex(1);

for (WebElement option : select.getAllSelectedOptions()) {
    System.out.println(option.getText());
}
```

A.

```text
Java
Python
SQL
```

B.

```text
Java
SQL
```

C.

```text
Python
```

D. Exception

**Answer: B**

### Q106. Using `deselectAll()` on a single-select dropdown

**HTML**

```html
<select id="course">
    <option selected>Java</option>
    <option>Python</option>
</select>
```

**Java**

```java
Select select = new Select(
    driver.findElement(By.id("course"))
);

select.deselectAll();
```

What happens?

A. Java gets deselected
B. Python gets selected
C. UnsupportedOperationException
D. NoSuchElementException

**Answer: C**

## Section 4: Advanced HTML table interactions

### Q107. Nested row and column traversal

**HTML**

```html
<table id="studentTable" border="1">
    <tr>
        <th>Roll</th>
        <th>Name</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Arun</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Priya</td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("studentTable"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

for (WebElement row : rows) {

    List<WebElement> cols =
        row.findElements(By.tagName("th"));

    if (cols.isEmpty()) {
        cols = row.findElements(By.tagName("td"));
    }

    for (WebElement col : cols) {
        System.out.print(col.getText() + " ");
    }

    System.out.println();
}
```

A.

```text
Roll Name
1 Arun
2 Priya
```

B.

```text
1 Arun
2 Priya
```

C.

```text
Roll Name
```

D. Exception

**Answer: A**

### Q108. Find a row using a unique cell value

**HTML**

```html
<table id="orders">
    <tr>
        <th>Order ID</th>
        <th>Product</th>
        <th>Amount</th>
    </tr>
    <tr>
        <td>501</td>
        <td>Laptop</td>
        <td>60000</td>
    </tr>
    <tr>
        <td>502</td>
        <td>Mobile</td>
        <td>25000</td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("orders"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

for (int i = 1; i < rows.size(); i++) {

    List<WebElement> cols =
        rows.get(i).findElements(By.tagName("td"));

    if (cols.get(0).getText().equals("502")) {
        System.out.println(cols.get(1).getText());
        System.out.println(cols.get(2).getText());
    }
}
```

A.

```text
Laptop
60000
```

B.

```text
Mobile
25000
```

C.

```text
502
Mobile
```

D. Exception

**Answer: B**

### Q109. Count table data cells without headers

**HTML**

```html
<table id="data">
    <tr>
        <th>ID</th>
        <th>Name</th>
    </tr>
    <tr>
        <td>1</td>
        <td>A</td>
    </tr>
    <tr>
        <td>2</td>
        <td>B</td>
    </tr>
    <tr>
        <td>3</td>
        <td>C</td>
    </tr>
</table>
```

**Java**

```java
WebElement table = driver.findElement(By.id("data"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

int count = 0;

for (WebElement row : rows) {
    List<WebElement> cols =
        row.findElements(By.tagName("td"));

    count += cols.size();
}

System.out.println(count);
```

A. 6
B. 8
C. 3
D. 9

**Answer: A**

### Q110. Find the highest salary in a table

**HTML**

```html
<table id="employees">
    <tr>
        <th>Name</th>
        <th>Salary</th>
    </tr>
    <tr>
        <td>Arun</td>
        <td>30000</td>
    </tr>
    <tr>
        <td>Priya</td>
        <td>50000</td>
    </tr>
    <tr>
        <td>Kumar</td>
        <td>40000</td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("employees"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

int maxSalary = 0;
String employee = "";

for (int i = 1; i < rows.size(); i++) {

    List<WebElement> cols =
        rows.get(i).findElements(By.tagName("td"));

    int salary = Integer.parseInt(cols.get(1).getText());

    if (salary > maxSalary) {
        maxSalary = salary;
        employee = cols.get(0).getText();
    }
}

System.out.println(employee);
System.out.println(maxSalary);
```

A.

```text
Arun
30000
```

B.

```text
Priya
50000
```

C.

```text
Kumar
40000
```

D.

```text
Priya
40000
```

**Answer: B**

### Q111. Click a button inside a particular table row

**HTML**

```html
<table id="employees">
    <tr>
        <th>Name</th>
        <th>Action</th>
    </tr>
    <tr>
        <td>Arun</td>
        <td><button id="edit1">Edit</button></td>
    </tr>
    <tr>
        <td>Priya</td>
        <td><button id="edit2">Edit</button></td>
    </tr>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("employees"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

for (int i = 1; i < rows.size(); i++) {

    List<WebElement> cols =
        rows.get(i).findElements(By.tagName("td"));

    if (cols.get(0).getText().equals("Priya")) {

        WebElement button =
            cols.get(1).findElement(By.tagName("button"));

        button.click();
        System.out.println("Clicked");
    }
}
```

A. Arun's Edit button is clicked
B. Priya's Edit button is clicked
C. Both buttons are clicked
D. NoSuchElementException

**Answer: B**

### Q112. Table with `thead` and `tbody`

**HTML**

```html
<table id="employees">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>Arun</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Priya</td>
        </tr>
    </tbody>
</table>
```

**Java**

```java
WebElement table =
    driver.findElement(By.id("employees"));

List<WebElement> rows =
    table.findElements(By.cssSelector("tbody tr"));

System.out.println(rows.size());
```

A. 1
B. 2
C. 3
D. 4

**Answer: B**

### Q113. Retrieving a table cell using XPath

**HTML**

```html
<table id="marks">
    <tr>
        <th>Name</th>
        <th>Marks</th>
    </tr>
    <tr>
        <td>Arun</td>
        <td>85</td>
    </tr>
    <tr>
        <td>Priya</td>
        <td>95</td>
    </tr>
</table>
```

**Java**

```java
String marks = driver.findElement(
    By.xpath("//*[@id='marks']/tr[3]/td[2]")
).getText();

System.out.println(marks);
```

A. Arun
B. 85
C. Priya
D. 95

**Answer: D**

## Section 5: Advanced frame interactions

Use the following HTML structure.

**master.html**

```html
<!DOCTYPE html>
<html>
<body>

<h1>MASTER PAGE</h1>

<iframe name="left" src="left.html"></iframe>
<iframe name="center" src="center.html"></iframe>
<iframe name="right" src="right.html"></iframe>

</body>
</html>
```

**left.html**

```html
<h1>LEFT</h1>
```

**center.html**

```html
<h1>CENTER</h1>
<iframe name="inner" src="inner.html"></iframe>
```

**inner.html**

```html
<h1>INNER</h1>
```

**right.html**

```html
<h1>RIGHT</h1>
```

### Q114. Accessing a frame using WebElement

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

WebElement frame =
    driver.findElement(By.name("center"));

driver.switchTo().frame(frame);

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

A. MASTER PAGE
B. LEFT
C. CENTER
D. INNER

**Answer: C**

### Q115. Accessing sibling frame without returning to master

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame("left");

driver.switchTo().frame("right");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

What happens?

A. RIGHT is printed
B. LEFT is printed
C. NoSuchFrameException
D. NoSuchElementException

**Answer: C**

### Q116. `parentFrame()` in a nested frame

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame("center");
driver.switchTo().frame("inner");

driver.switchTo().parentFrame();

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

A. MASTER PAGE
B. LEFT
C. CENTER
D. INNER

**Answer: C**

### Q117. `defaultContent()` versus `parentFrame()`

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame("center");
driver.switchTo().frame("inner");

driver.switchTo().defaultContent();

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

A. INNER
B. CENTER
C. MASTER PAGE
D. RIGHT

**Answer: C**

### Q118. Frame switching using index

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame(2);

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

Assume frame indexes start at 0 and the order is left, center, right.

A. LEFT
B. CENTER
C. RIGHT
D. INNER

**Answer: C**

### Q119. Accessing a frame after switching to parent

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

driver.switchTo().frame("center");
driver.switchTo().frame("inner");

driver.switchTo().parentFrame();

driver.switchTo().frame("inner");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

A. MASTER PAGE
B. CENTER
C. INNER
D. NoSuchFrameException

**Answer: C**

### Q120. Complete integrated frame navigation

**Java**

```java
driver.get("file:///C:/Selenium/master.html");

// 1
driver.switchTo().frame("center");
System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

// 2
driver.switchTo().frame("inner");
System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

// 3
driver.switchTo().parentFrame();
System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

// 4
driver.switchTo().defaultContent();
System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

// 5
driver.switchTo().frame("right");
System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

What is the correct output?

A.

```text
CENTER
INNER
CENTER
MASTER PAGE
RIGHT
```

B.

```text
CENTER
INNER
INNER
MASTER PAGE
RIGHT
```

C.

```text
CENTER
INNER
CENTER
RIGHT
MASTER PAGE
```

D.

```text
INNER
CENTER
MASTER PAGE
RIGHT
```

**Answer: A**

---

## Final revision - important tricky points

| Topic | Exam trap |
| --- | --- |
| Radio buttons | Same `name` creates a mutually exclusive group |
| Checkbox | Multiple checkboxes can be selected |
| `isSelected()` | Checks current selection state |
| `getAttribute("value")` | Retrieves the value attribute |
| `Select` | Works with HTML `<select>` elements |
| `selectByIndex(0)` | Index starts from zero |
| `getOptions()` | Returns all options |
| `getAllSelectedOptions()` | Returns selected options |
| `deselectAll()` | Only works for multi-select dropdowns |
| Table rows | `findElements(By.tagName("tr"))` |
| Table headers | `findElements(By.tagName("th"))` |
| Table data | `findElements(By.tagName("td"))` |
| Nested frames | Switch into parent before child |
| `parentFrame()` | Moves up exactly one frame level |
| `defaultContent()` | Returns directly to the main document |
| Frame index | Starts from zero |
| Sibling frames | Return to parent document before switching |

### ChatGPT

# Selenium - Multiple Browser Tabs and Window Handling: 30 MCQs (121-150)

### Q121. Getting all browser window handles

**HTML - home.html**

```html
<a href="about.html" target="_blank">About Us</a>
<a href="contact.html" target="_blank">Contact Us</a>
<a href="faq.html" target="_blank">FAQ</a>
```

**HTML - about.html**

```html
<h1>About Page</h1>
```

**HTML - contact.html**

```html
<h1>Contact Page</h1>
```

**HTML - faq.html**

```html
<h1>FAQ Page</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About Us")).click();
driver.findElement(By.linkText("Contact Us")).click();

Set<String> handles = driver.getWindowHandles();

System.out.println(handles.size());
```

A. 1
B. 2
C. 3
D. 4

**Answer: B**

---

### Q122. Switching to a new tab

**HTML**

```html
<a href="contact.html" target="_blank">Contact Us</a>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact Us")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

System.out.println(driver.getTitle());
```

Assume the contact page title is `Contact Page`.

A. Home Page
B. Contact Page
C. null
D. NoSuchWindowException

**Answer: B**

---

### Q123. `getWindowHandle()` versus `getWindowHandles()`

**Java**

```java
String handle = driver.getWindowHandle();

Set<String> handles = driver.getWindowHandles();

System.out.println(handle.equals(handles.iterator().next()));
```

Assume the current window is the original home window.

A. true
B. false
C. Exception
D. null

**Answer: A**

---

### Q124. Identifying a tab using page title

**HTML**

```html
<a href="about.html" target="_blank">About Us</a>
<a href="contact.html" target="_blank">Contact Us</a>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About Us")).click();
driver.findElement(By.linkText("Contact Us")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact Page")) {
        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );
        break;
    }
}

driver.switchTo().window(home);
```

**Contact HTML**

```html
<title>Contact Page</title>
<h1>Contact Us</h1>
```

A. About Us
B. Contact Us
C. Home Page
D. FAQ

**Answer: B**

---

### Q125. Switching back to the home page

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact Us")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());
```

A. Contact Page
B. Home Page
C. About Page
D. NoSuchWindowException

**Answer: B**

---

### Q126. Counting all tabs

**HTML**

```html
<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
<a href="faq.html" target="_blank">FAQ</a>
```

**Java**

```java
driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();
driver.findElement(By.linkText("FAQ")).click();

Set<String> handles = driver.getWindowHandles();

System.out.println(handles.size());
```

A. 3
B. 4
C. 2
D. 1

**Answer: B**

---

### Q127. Finding the window other than home

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        System.out.println(driver.getTitle());
    }
}
```

Assume only one new tab opens.

A. Prints home title
B. Prints about page title
C. Prints both titles
D. Exception

**Answer: B**

---

### Q128. Why use `break` after finding a matching title?

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact Page")) {
        System.out.println("Found");
        break;
    }
}
```

A. Closes the browser
B. Stops iteration after finding the matching window
C. Switches back to home
D. Closes the current tab

**Answer: B**

---

### Q129. Accessing a heading in a new tab

**HTML - contact.html**

```html
<title>Contact Page</title>
<h1>Contact Details</h1>
<h2>Email Support</h2>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact Page")) {
        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );
    }
}

driver.switchTo().window(home);
```

A. Contact Page
B. Contact Details
C. Email Support
D. Home Page

**Answer: B**

---

### Q130. Using `getWindowHandles()` after opening a new tab

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("FAQ")).click();

Set<String> handles = driver.getWindowHandles();

System.out.println(handles.contains(home));
```

A. true
B. false
C. null
D. Exception

**Answer: A**

---

### Q131. Identifying a window using `titleContains()`

**HTML - about.html**

```html
<title>Company About Us Page</title>
<h1>About Our Company</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().contains("About Us")) {
        System.out.println("About Found");
        break;
    }
}
```

A. About Found
B. Contact Found
C. false
D. NoSuchWindowException

**Answer: A**

---

### Q132. Switching to the last handle using iteration

**Java**

```java
driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

String last = "";

for (String handle : driver.getWindowHandles()) {
    last = handle;
}

driver.switchTo().window(last);

System.out.println(driver.getTitle());
```

Which statement is correct?

A. It always switches to Contact Page
B. It always switches to About Page
C. It switches to the last iterated handle, but iteration order is not guaranteed
D. It switches to home

**Answer: C**

---

### Q133. Opening a link in the same tab

**HTML**

```html
<a href="about.html">About Us</a>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About Us")).click();

System.out.println(
    driver.getWindowHandles().size()
);

System.out.println(
    driver.getWindowHandle().equals(home)
);
```

A.

```text
2
false
```

B.

```text
1
true
```

C.

```text
2
true
```

D.

```text
1
false
```

**Answer: B**

---

### Q134. Closing a child window and returning to home

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        driver.close();
        break;
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());
```

A. Contact Page
B. Home Page
C. NoSuchWindowException
D. Browser closes completely

**Answer: B**

---

### Q135. Difference between `close()` and `quit()`

**Java**

```java
driver.findElement(By.linkText("Contact")).click();

driver.close();

System.out.println(driver.getWindowHandles().size());
```

Assume the original home tab remains open.

A. 0
B. 1
C. 2
D. Browser session terminates

**Answer: B**

---

### Q136. Switching to a window using a stored handle

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

Set<String> handles = driver.getWindowHandles();

String child = "";

for (String handle : handles) {
    if (!handle.equals(home)) {
        child = handle;
        break;
    }
}

driver.switchTo().window(child);

System.out.println(driver.getTitle());
```

A. Home Page
B. About Page
C. Contact Page
D. null

**Answer: B**

---

### Q137. Getting the current window title after clicking

**Java**

```java
driver.findElement(By.linkText("Contact")).click();

System.out.println(driver.getTitle());
```

Assume the link uses `target="_blank"`.

A. Contact Page
B. Home Page
C. It depends on which window WebDriver currently controls; it normally remains on the original window
D. NoSuchWindowException

**Answer: C**

---

### Q138. Using `window()` to switch

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("FAQ")).click();

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        System.out.println(driver.getTitle());
    }
}
```

Which method performs the actual window switch?

A. `driver.getWindowHandles()`
B. `driver.switchTo().window(handle)`
C. `driver.getTitle()`
D. `driver.getWindowHandle()`

**Answer: B**

---

### Q139. Switching to a closed window

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

String child = "";

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        child = handle;
    }
}

driver.switchTo().window(child);
driver.close();

driver.switchTo().window(child);
```

What happens at the final statement?

A. Switches successfully
B. NoSuchWindowException
C. NoSuchElementException
D. TimeoutException

**Answer: B**

---

### Q140. Identifying a window using page heading

**HTML - faq.html**

```html
<title>FAQ</title>
<h1>Frequently Asked Questions</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("FAQ")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.findElement(By.tagName("h1"))
              .getText()
              .equals("Frequently Asked Questions")) {

        System.out.println(driver.getTitle());
        break;
    }
}

driver.switchTo().window(home);
```

A. Home Page
B. FAQ
C. About Page
D. Contact Page

**Answer: B**

---

### Q141. Multiple windows and matching title

**HTML**

```html
<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
<a href="faq.html" target="_blank">FAQ</a>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();
driver.findElement(By.linkText("FAQ")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("FAQ")) {
        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );
        break;
    }
}

driver.switchTo().window(home);
```

**FAQ HTML**

```html
<title>FAQ</title>
<h1>Frequently Asked Questions</h1>
```

A. About Us
B. Contact Us
C. Frequently Asked Questions
D. Home Page

**Answer: C**

---

### Q142. Using a Set to store handles

**Java**

```java
Set<String> handles = driver.getWindowHandles();

System.out.println(handles instanceof Set);
```

A. true
B. false
C. Compilation error
D. ClassCastException

**Answer: A**

---

### Q143. Window handle count after closing one child

**Java**

```java
driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {
    if (!handle.equals(driver.getWindowHandle())) {
        driver.switchTo().window(handle);
        driver.close();
        break;
    }
}

System.out.println(driver.getWindowHandles().size());
```

Assume home and two child windows were initially open.

A. 1
B. 2
C. 3
D. 0

**Answer: B**

---

### Q144. Using `getWindowHandle()` after switching

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

System.out.println(driver.getWindowHandle().equals(home));
```

A. true
B. false
C. null
D. Exception

**Answer: B**

---

### Q145. Using `getWindowHandles()` and `iterator()`

**Java**

```java
driver.findElement(By.linkText("About")).click();

Set<String> handles = driver.getWindowHandles();

String first = handles.iterator().next();

driver.switchTo().window(first);

System.out.println(driver.getTitle());
```

Which statement is correct?

A. It always prints About Page
B. It always prints Home Page
C. It prints the title of the first iterated handle; its order is not guaranteed
D. Compilation error

**Answer: C**

---

### Q146. Window handling with `contains()`

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

System.out.println(
    driver.getWindowHandles().contains(home)
);
```

A. true
B. false
C. NoSuchWindowException
D. null

**Answer: A**

---

### Q147. Identifying child window and returning home

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact Page")) {
        System.out.println("Contact Found");
        break;
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());
```

A.

```text
Contact Found
Contact Page
```

B.

```text
Contact Found
Home Page
```

C.

```text
Home Page
Contact Found
```

D. Exception

**Answer: B**

---

### Q148. Using `window.open()` to open a new tab

**Java**

```java
String home = driver.getWindowHandle();

((JavascriptExecutor) driver).executeScript(
    "window.open('about.html','_blank');"
);

Set<String> handles = driver.getWindowHandles();

System.out.println(handles.size());
```

Assume the JavaScript successfully opens a new tab.

A. 1
B. 2
C. 0
D. 3

**Answer: B**

---

### Q149. Complete interaction with multiple tabs

**HTML - home.html**

```html
<title>Home Page</title>

<a href="about.html" target="_blank">About Us</a>
<a href="contact.html" target="_blank">Contact Us</a>
<a href="faq.html" target="_blank">FAQ</a>
```

**HTML - contact.html**

```html
<title>Contact Page</title>
<h1>Contact Details</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About Us")).click();
driver.findElement(By.linkText("Contact Us")).click();
driver.findElement(By.linkText("FAQ")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact Page")) {

        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );

        break;
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());
```

A.

```text
Contact Details
Home Page
```

B.

```text
About Us
Contact Page
```

C.

```text
Contact Page
Contact Details
```

D. NoSuchWindowException

**Answer: A**

---

### Q150. Final integrated challenge - window handles

**HTML - home.html**

```html
<title>Home</title>

<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
<a href="faq.html" target="_blank">FAQ</a>
```

**HTML - about.html**

```html
<title>About</title>
<h1>About Company</h1>
```

**HTML - contact.html**

```html
<title>Contact</title>
<h1>Contact Department</h1>
```

**HTML - faq.html**

```html
<title>FAQ</title>
<h1>Frequently Asked Questions</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();
driver.findElement(By.linkText("FAQ")).click();

Set<String> handles = driver.getWindowHandles();

int count = 0;

for (String handle : handles) {

    driver.switchTo().window(handle);

    String title = driver.getTitle();

    if (title.equals("Contact")) {

        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );

        count++;
    }

    if (title.equals("FAQ")) {

        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );

        count++;
    }
}

driver.switchTo().window(home);

System.out.println(count);
System.out.println(driver.getTitle());
```

A.

```text
Contact Department
Frequently Asked Questions
2
Home
```

B.

```text
About Company
Contact Department
Frequently Asked Questions
3
Home
```

C.

```text
Contact Department
2
Contact
```

D. NoSuchWindowException

**Answer: A**

### ChatGPT

# Selenium - Advanced Browser Window Handling MCQs (151-180)

**Infosys preparation | 30 tricky code-based questions**

### Q151. Difference between `getWindowHandle()` and `getWindowHandles()`

**HTML**

```html
<title>Home</title>
<a href="about.html" target="_blank">About</a>
```

**Java**

```java
String handle1 = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

Set<String> handles = driver.getWindowHandles();

System.out.println(handles.size());
System.out.println(handles.contains(handle1));
```

A.

```text
2
true
```

B.

```text
1
false
```

C.

```text
2
false
```

D.

```text
1
true
```

**Answer: A**

---

### Q152. Switching to the home window using stored handle

**HTML**

```html
<a href="contact.html" target="_blank">Contact</a>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());
```

A. Contact Page
B. Home Page
C. null
D. NoSuchWindowException

**Answer: B**

---

### Q153. Identifying a tab using `getTitle()`

**HTML - contact.html**

```html
<title>Contact Us</title>
<h1>Contact Information</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact Us")) {
        System.out.println("Matched");
        break;
    }
}

System.out.println(driver.getTitle());
```

A.

```text
Matched
Contact Us
```

B.

```text
Contact Us
Matched
```

C.

```text
Matched
Home
```

D. Exception

**Answer: A**

---

### Q154. Multiple tabs with the same title

**HTML**

```html
<a href="page1.html" target="_blank">Page 1</a>
<a href="page2.html" target="_blank">Page 2</a>
```

**Both pages**

```html
<title>Dashboard</title>
<h1>Dashboard</h1>
```

**Java**

```java
driver.findElement(By.linkText("Page 1")).click();
driver.findElement(By.linkText("Page 2")).click();

int count = 0;

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Dashboard")) {
        count++;
    }
}

System.out.println(count);
```

A. 1
B. 2
C. 3
D. 0

**Answer: B**

---

### Q155. Opening a child tab and closing it

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        driver.close();
    }
}

driver.switchTo().window(home);

System.out.println(driver.getWindowHandles().size());
```

Assume exactly one child tab opens.

A. 0
B. 1
C. 2
D. Exception

**Answer: B**

---

### Q156. Using `window()` with an invalid handle

**Java**

```java
driver.switchTo().window("invalid-handle");

System.out.println(driver.getTitle());
```

A. Home Page
B. NoSuchWindowException
C. NoSuchElementException
D. null

**Answer: B**

---

### Q157. Accessing the current tab after opening a new tab

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

System.out.println(
    driver.getWindowHandle().equals(home)
);
```

Assume the link opens a new tab using `target="_blank"`.

A. true
B. false
C. null
D. Exception

**Answer: A**

---

### Q158. Iterating over all windows and printing titles

**HTML**

```html
<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
```

**Java**

```java
driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    System.out.println(driver.getTitle());
}
```

Assume titles are `Home`, `About`, and `Contact`.

A. Always prints Home, About, Contact in that order
B. Always prints Contact, About, Home in that order
C. Prints all three titles, but iteration order is not guaranteed
D. Prints only Home

**Answer: C**

---

### Q159. Using `close()` without switching

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

driver.close();

System.out.println(driver.getWindowHandles().size());
```

Assume the current WebDriver window remains the original home tab after the child opens.

A. 0
B. 1
C. 2
D. NoSuchWindowException

**Answer: B**

---

### Q160. Using `quit()` after opening multiple tabs

**Java**

```java
driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

driver.quit();
```

What happens?

A. Only current tab closes
B. Only child tab closes
C. All browser windows and the WebDriver session close
D. Nothing happens

**Answer: C**

---

### Q161. Finding a window using heading text

**HTML - faq.html**

```html
<title>FAQ</title>
<h1>Frequently Asked Questions</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("FAQ")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.findElement(By.tagName("h1"))
              .getText()
              .contains("Questions")) {

        System.out.println(driver.getTitle());
        break;
    }
}

driver.switchTo().window(home);
```

A. Home
B. FAQ
C. About
D. Contact

**Answer: B**

---

### Q162. Counting child windows only

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();
driver.findElement(By.linkText("FAQ")).click();

int count = 0;

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        count++;
    }
}

System.out.println(count);
```

A. 2
B. 3
C. 4
D. 1

**Answer: B**

---

### Q163. Switching to home after child window closes

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        driver.close();
        break;
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());
```

A. Contact
B. Home
C. NoSuchWindowException
D. null

**Answer: B**

---

### Q164. Opening a tab using JavaScript

**Java**

```java
String home = driver.getWindowHandle();

((JavascriptExecutor) driver).executeScript(
    "window.open('about.html','_blank');"
);

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        System.out.println(driver.getTitle());
    }
}
```

Assume `about.html` has the title `About`.

A. Home
B. About
C. null
D. NoSuchWindowException

**Answer: B**

---

### Q165. Difference between window handle and window title

**Java**

```java
String handle = driver.getWindowHandle();
String title = driver.getTitle();

System.out.println(handle.equals(title));
```

A. Always true
B. Always false for ordinary browser pages
C. Compilation error
D. null

**Answer: B**

---

### Q166. Finding child window by URL

**HTML - contact.html**

```html
<title>Contact</title>
<h1>Contact Page</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getCurrentUrl().contains("contact.html")) {
        System.out.println(driver.getTitle());
        break;
    }
}

driver.switchTo().window(home);
```

A. Home
B. Contact
C. About
D. FAQ

**Answer: B**

---

### Q167. Using `continue` instead of `break`

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact")) {
        System.out.println("Found");
        continue;
    }
}

System.out.println(driver.getTitle());
```

Assume the contact window is found during iteration.

A. Stops iteration immediately
B. Continues with the next iteration
C. Closes the current window
D. Switches automatically to home

**Answer: B**

---

### Q168. Using `Set.remove()` on a window handle

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

Set<String> handles = driver.getWindowHandles();

handles.remove(home);

System.out.println(handles.size());
```

Assume one child window opens.

A. 0
B. 1
C. 2
D. 3

**Answer: B**

---

### Q169. Accessing a window after closing it

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

String child = "";

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        child = handle;
        break;
    }
}

driver.switchTo().window(child);
driver.close();

System.out.println(driver.getTitle());
```

A. Home
B. About
C. NoSuchWindowException
D. null

**Answer: C**

---

### Q170. Window switching with title and heading

**HTML - about.html**

```html
<title>About Company</title>
<h1>Our Organization</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().contains("About")) {

        String heading =
            driver.findElement(By.tagName("h1")).getText();

        System.out.println(heading);
        break;
    }
}

driver.switchTo().window(home);
```

A. About Company
B. Our Organization
C. Home
D. Contact

**Answer: B**

---

### Q171. Handling a new tab using `numberOfWindowsToBe()`

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

driver.findElement(By.linkText("Contact")).click();

wait.until(
    ExpectedConditions.numberOfWindowsToBe(2)
);

System.out.println(driver.getWindowHandles().size());
```

Assume a new tab opens successfully.

A. 1
B. 2
C. 0
D. TimeoutException

**Answer: B**

---

### Q172. Explicit wait for a specific window

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(d -> d.getWindowHandles().size() == 2);

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

System.out.println(driver.getTitle());
```

Assume the child page title is `About`.

A. Home
B. About
C. Contact
D. TimeoutException

**Answer: B**

---

### Q173. Multiple tabs with a matching title and heading

**HTML - contact.html**

```html
<title>Contact</title>
<h1>Contact Team</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact")) {
        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );
    }
}

driver.switchTo().window(home);
```

A. Contact
B. Contact Team
C. About
D. Home

**Answer: B**

---

### Q174. Opening a new window using `newWindow()`

**Java**

```java
String home = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

driver.get("https://example.com");

System.out.println(
    driver.getWindowHandles().size()
);
```

Assume the original window was the only open window.

A. 1
B. 2
C. 0
D. 3

**Answer: B**

---

### Q175. Opening a new browser window using `WindowType.WINDOW`

**Java**

```java
String home = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.WINDOW);

driver.get("https://example.com");

System.out.println(
    driver.getWindowHandles().size()
);
```

A. 1
B. 2
C. 3
D. 0

**Answer: B**

---

### Q176. Switching between two child windows

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

String first = "";
String second = "";

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        if (first.isEmpty()) {
            first = handle;
        } else {
            second = handle;
        }
    }
}

driver.switchTo().window(first);
System.out.println(driver.getTitle());

driver.switchTo().window(second);
System.out.println(driver.getTitle());
```

Which statement is correct?

A. Always About followed by Contact
B. Always Contact followed by About
C. Both child windows are accessed, but their order is not guaranteed
D. Only the first child window is accessed

**Answer: C**

---

### Q177. Using `ExpectedConditions.titleIs()`

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact")) {
        break;
    }
}

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(ExpectedConditions.titleIs("Contact"));

System.out.println("Ready");
```

Assume the contact page title is `Contact`.

A. Ready
B. TimeoutException
C. NoSuchWindowException
D. false

**Answer: A**

---

### Q178. Handling a child tab that redirects

**HTML - contact.html**

```html
<title>Contact</title>
<a href="support.html">Support</a>
```

**HTML - support.html**

```html
<title>Support</title>
<h1>Support Page</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

driver.findElement(By.linkText("Support")).click();

System.out.println(driver.getTitle());
```

A. Home
B. Contact
C. Support
D. NoSuchWindowException

**Answer: C**

---

### Q179. Integrated multiple-tab interaction

**HTML - home.html**

```html
<title>Home</title>
<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
```

**HTML - about.html**

```html
<title>About</title>
<h1>About Us</h1>
```

**HTML - contact.html**

```html
<title>Contact</title>
<h1>Contact Us</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {

    driver.switchTo().window(handle);

    String title = driver.getTitle();

    if (title.equals("About")) {
        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );
    }

    if (title.equals("Contact")) {
        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());
```

A.

```text
About Us
Contact Us
Home
```

B.

```text
Contact Us
About Us
Home
```

C.

```text
Home
About Us
Contact Us
```

D. NoSuchWindowException

**Answer: A or B depending on Set iteration order**

---

### Q180. Final challenge - window handling with child close

**HTML - home.html**

```html
<title>Home</title>
<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
```

**HTML - about.html**

```html
<title>About</title>
<h1>About Us</h1>
```

**HTML - contact.html**

```html
<title>Contact</title>
<h1>Contact Us</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

Set<String> handles = driver.getWindowHandles();

for (String handle : handles) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact")) {

        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );

        driver.close();
        break;
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());

System.out.println(driver.getWindowHandles().size());
```

A.

```text
Contact Us
Home
2
```

B.

```text
Contact Us
Home
3
```

C.

```text
About Us
Home
2
```

D. NoSuchWindowException

**Answer: A**

### ChatGPT

# Selenium - Advanced Browser Window Handling MCQs (181-210)

**30 tricky code-based MCQs | HTML + Java | Answer after each question**

### Q181. Difference between `window.open()` and `switchTo().window()`

**Java**

```java
String home = driver.getWindowHandle();

((JavascriptExecutor) driver).executeScript(
    "window.open('about.html','_blank');"
);

System.out.println(driver.getWindowHandle().equals(home));
```

A. true
B. false
C. Compilation error
D. NoSuchWindowException

**Answer: A**

### Q182. Using `newWindow()` and switching back

**Java**

```java
String home = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);
driver.get("https://example.com");

driver.switchTo().window(home);

System.out.println(driver.getTitle());
```

A. Example Domain
B. Home page title
C. null
D. NoSuchWindowException

**Answer: B**

### Q183. Closing the current child window

**HTML**

```html
<a href="about.html" target="_blank">About</a>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

driver.close();

System.out.println(driver.getWindowHandles().size());
```

A. 0
B. 1
C. 2
D. 3

**Answer: B**

### Q184. Identifying a tab by partial title

**HTML - about.html**

```html
<title>About Our Company - India</title>
<h1>About Us</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

for (String handle : driver.getWindowHandles()) {
    driver.switchTo().window(handle);

    if (driver.getTitle().contains("Company")) {
        System.out.println("Matched");
        break;
    }
}
```

A. Matched
B. Not Matched
C. Compilation error
D. NoSuchWindowException

**Answer: A**

### Q185. Using `getCurrentUrl()` after switching

**HTML - contact.html**

```html
<title>Contact</title>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

System.out.println(driver.getCurrentUrl().contains("contact.html"));
```

A. true
B. false
C. null
D. NoSuchWindowException

**Answer: A**

### Q186. Using `numberOfWindowsToBe(3)`

**HTML**

```html
<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

wait.until(ExpectedConditions.numberOfWindowsToBe(3));

System.out.println("Completed");
```

Assume both tabs open successfully.

A. Completed
B. TimeoutException
C. NoSuchWindowException
D. Compilation error

**Answer: A**

### Q187. Finding the window with a particular heading

**HTML - faq.html**

```html
<title>FAQ</title>
<h1>Frequently Asked Questions</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("FAQ")).click();

for (String handle : driver.getWindowHandles()) {
    driver.switchTo().window(handle);

    List<WebElement> headings =
        driver.findElements(By.tagName("h1"));

    if (!headings.isEmpty() &&
        headings.get(0).getText().contains("Frequently")) {

        System.out.println(headings.get(0).getText());
        break;
    }
}
```

A. FAQ
B. Frequently Asked Questions
C. Home
D. NoSuchElementException

**Answer: B**

### Q188. Difference between `close()` and `quit()`

**Java**

```java
driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

driver.close();

System.out.println(driver.getWindowHandles().size());
```

Assume WebDriver remains associated with the home window, which has not been closed.

A. All windows close
B. Only the home window closes
C. Only the current home window closes; two child windows remain
D. WebDriver session terminates

**Answer: C**

### Q189. Accessing elements without switching windows

**HTML - contact.html**

```html
<h1 id="heading">Contact Us</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

System.out.println(
    driver.findElement(By.id("heading")).getText()
);
```

Assume WebDriver remains on the home tab and the heading exists only in the child tab.

A. Contact Us
B. NoSuchElementException
C. StaleElementReferenceException
D. null

**Answer: B**

### Q190. Using `getWindowHandles()` after closing a child

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        driver.close();
        break;
    }
}

System.out.println(driver.getWindowHandles().contains(home));
```

A. true
B. false
C. null
D. NoSuchWindowException

**Answer: A**

### Q191. Identifying a window using both title and URL

**HTML - contact.html**

```html
<title>Contact</title>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {
    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact") &&
        driver.getCurrentUrl().contains("contact.html")) {

        System.out.println("Correct Window");
        break;
    }
}
```

A. Correct Window
B. NoSuchWindowException
C. Compilation error
D. Nothing is printed

**Answer: A**

### Q192. Using `isEmpty()` on a window handle

**Java**

```java
String child = "";

System.out.println(child.isEmpty());

child = driver.getWindowHandle();

System.out.println(child.isEmpty());
```

A.

```text
true
false
```

B.

```text
false
true
```

C.

```text
true
true
```

D.

```text
false
false
```

**Answer: A**

### Q193. Switching to a window using an iterator

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

Set<String> handles = driver.getWindowHandles();

Iterator<String> iterator = handles.iterator();

while (iterator.hasNext()) {
    String handle = iterator.next();

    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        System.out.println(driver.getTitle());
    }
}
```

Assume exactly one child tab opens.

A. Home
B. About
C. Both titles
D. NoSuchWindowException

**Answer: B**

### Q194. Switching back to the previous window

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

String child = "";

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        child = handle;
        break;
    }
}

driver.switchTo().window(child);
System.out.println(driver.getTitle());

driver.switchTo().window(home);
System.out.println(driver.getTitle());
```

A. About, Home
B. Home, About
C. About, About
D. Home, Home

**Answer: A**

### Q195. New tab opened using Selenium 4

**Java**

```java
driver.switchTo().newWindow(WindowType.TAB);

System.out.println(driver.getWindowHandles().size());
```

Assume one browser window was already open.

A. 0
B. 1
C. 2
D. 3

**Answer: C**

### Q196. Using `WindowType.WINDOW`

**Java**

```java
driver.switchTo().newWindow(WindowType.WINDOW);

System.out.println(driver.getWindowHandles().size());
```

Assume one browser window was already open.

A. 1
B. 2
C. 3
D. 0

**Answer: B**

### Q197. Waiting for a child window and switching to it

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(ExpectedConditions.numberOfWindowsToBe(2));

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

System.out.println(driver.getTitle());
```

Assume the child page title is `Contact`.

A. Home
B. Contact
C. TimeoutException
D. NoSuchWindowException

**Answer: B**

### Q198. Finding a child window using `findElements()`

**HTML - about.html**

```html
<h1>About Us</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

for (String handle : driver.getWindowHandles()) {
    driver.switchTo().window(handle);

    List<WebElement> elements =
        driver.findElements(By.tagName("h1"));

    if (!elements.isEmpty()) {
        System.out.println(elements.get(0).getText());
    }
}
```

Assume only the child page has an `h1` element.

A. About Us
B. NoSuchElementException
C. null
D. Home

**Answer: A**

### Q199. Closing all child windows but keeping home

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        driver.close();
    }
}

driver.switchTo().window(home);

System.out.println(driver.getWindowHandles().size());
```

Assume exactly two child windows open.

A. 0
B. 1
C. 2
D. 3

**Answer: B**

### Q200. Clicking a same-tab link

**HTML**

```html
<a href="contact.html">Contact</a>
```

**Java**

```java
int before = driver.getWindowHandles().size();

driver.findElement(By.linkText("Contact")).click();

int after = driver.getWindowHandles().size();

System.out.println(before == after);
```

A. true
B. false
C. null
D. NoSuchWindowException

**Answer: A**

### Q201. Finding a specific tab when multiple tabs exist

**HTML**

```html
<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
<a href="faq.html" target="_blank">FAQ</a>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();
driver.findElement(By.linkText("FAQ")).click();

for (String handle : driver.getWindowHandles()) {
    driver.switchTo().window(handle);

    if (driver.getTitle().equals("FAQ")) {
        System.out.println("FAQ Found");
        break;
    }
}
```

A. FAQ Found
B. About Found
C. Contact Found
D. NoSuchWindowException

**Answer: A**

### Q202. Switching to a child window after a timeout

**Java**

```java
String home = driver.getWindowHandle();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(2));

wait.until(ExpectedConditions.numberOfWindowsToBe(2));

System.out.println("Ready");
```

No child window is opened.

A. Ready
B. TimeoutException
C. NoSuchWindowException
D. false

**Answer: B**

### Q203. Finding the first child window

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

String child = null;

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        child = handle;
        break;
    }
}

System.out.println(child != null);
```

A. true
B. false
C. null
D. Compilation error

**Answer: A**

### Q204. Switching to a child window using `stream()`

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

String child = driver.getWindowHandles()
    .stream()
    .filter(handle -> !handle.equals(home))
    .findFirst()
    .get();

driver.switchTo().window(child);

System.out.println(driver.getTitle());
```

Assume one child opens and its title is `About`.

A. Home
B. About
C. NoSuchElementException
D. null

**Answer: B**

### Q205. Using `findFirst().orElse(null)`

**Java**

```java
String home = driver.getWindowHandle();

String child = driver.getWindowHandles()
    .stream()
    .filter(handle -> !handle.equals(home))
    .findFirst()
    .orElse(null);

System.out.println(child == null);
```

No child window is opened.

A. true
B. false
C. NoSuchElementException
D. Compilation error

**Answer: A**

### Q206. Multiple windows with duplicate titles

**HTML - about.html**

```html
<title>Dashboard</title>
<h1>About</h1>
```

**HTML - contact.html**

```html
<title>Dashboard</title>
<h1>Contact</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();

for (String handle : driver.getWindowHandles()) {
    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Dashboard")) {
        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );
    }
}
```

Assume the home page has no `h1`.

A. Only About
B. Only Contact
C. About and Contact, in unspecified order
D. Dashboard

**Answer: C**

### Q207. Difference between `getWindowHandle()` after switching

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

System.out.println(driver.getWindowHandle().equals(home));
```

A. true
B. false
C. null
D. Compilation error

**Answer: B**

### Q208. Handling a child tab with an alert

**HTML - alert.html**

```html
<title>Alert Page</title>
<button onclick="alert('Welcome')">Show Alert</button>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Alert")).click();

for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(home)) {
        driver.switchTo().window(handle);
        break;
    }
}

driver.findElement(By.tagName("button")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Alert alert = wait.until(
    ExpectedConditions.alertIsPresent()
);

System.out.println(alert.getText());
```

A. Alert Page
B. Welcome
C. NoAlertPresentException
D. null

**Answer: B**

### Q209. Integrated window handling with title matching and close

**HTML - contact.html**

```html
<title>Contact</title>
<h1>Contact Us</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("Contact")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(ExpectedConditions.numberOfWindowsToBe(2));

for (String handle : driver.getWindowHandles()) {
    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact")) {
        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );

        driver.close();
        break;
    }
}

driver.switchTo().window(home);

System.out.println(driver.getWindowHandles().size());
```

A.

```text
Contact Us
1
```

B.

```text
Contact
2
```

C.

```text
Home
1
```

D. NoSuchWindowException

**Answer: A**

### Q210. Final challenge - identify, print and close a specific tab

**HTML - home.html**

```html
<title>Home</title>

<a href="about.html" target="_blank">About</a>
<a href="contact.html" target="_blank">Contact</a>
<a href="faq.html" target="_blank">FAQ</a>
```

**HTML - about.html**

```html
<title>About</title>
<h1>About Us</h1>
```

**HTML - contact.html**

```html
<title>Contact</title>
<h1>Contact Team</h1>
```

**HTML - faq.html**

```html
<title>FAQ</title>
<h1>Frequently Asked Questions</h1>
```

**Java**

```java
String home = driver.getWindowHandle();

driver.findElement(By.linkText("About")).click();
driver.findElement(By.linkText("Contact")).click();
driver.findElement(By.linkText("FAQ")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(ExpectedConditions.numberOfWindowsToBe(4));

for (String handle : driver.getWindowHandles()) {

    driver.switchTo().window(handle);

    if (driver.getTitle().equals("Contact")) {

        System.out.println(
            driver.findElement(By.tagName("h1")).getText()
        );

        driver.close();
        break;
    }
}

driver.switchTo().window(home);

System.out.println(driver.getTitle());
System.out.println(driver.getWindowHandles().size());
```

A.

```text
Contact Team
Home
3
```

B.

```text
Contact Team
Contact
4
```

C.

```text
Home
Contact Team
3
```

D. NoSuchWindowException

**Answer: A**

### ChatGPT

# Selenium Advanced MCQs - 40 Questions (211-250)

**Topics:** Mouse Hover, Drag and Drop, Actions Class, Dynamic Element Loading, Explicit Waits, FluentWait, AJAX, Stale Elements.

### Q211. Mouse hover using `moveToElement()`

**HTML**

```html
<div id="menu" onmouseover="this.style.background='yellow'">
    Products
</div>
```

**Java**

```java
WebElement menu = driver.findElement(By.id("menu"));

Actions actions = new Actions(driver);
actions.moveToElement(menu).perform();

System.out.println(menu.getCssValue("background-color"));
```

A. Mouse moves to the element and triggers hover
B. Element is clicked
C. Element is dragged
D. Compilation error

**Answer: A**

---

### Q212. Hovering over a menu to display a submenu

**HTML**

```html
<div id="menu">
    Electronics
    <div id="submenu" style="display:none">
        <a href="#">Mobiles</a>
    </div>
</div>

<script>
document.getElementById("menu").onmouseover = function() {
    document.getElementById("submenu").style.display = "block";
};
</script>
```

**Java**

```java
WebElement menu = driver.findElement(By.id("menu"));

new Actions(driver)
    .moveToElement(menu)
    .perform();

WebElement mobile = driver.findElement(By.linkText("Mobiles"));

System.out.println(mobile.isDisplayed());
```

A. false
B. true
C. NoSuchElementException
D. ElementNotInteractableException

**Answer: B**

---

### Q213. Hovering without calling `perform()`

**HTML**

```html
<button id="hover">Hover Me</button>
```

**Java**

```java
WebElement element = driver.findElement(By.id("hover"));

Actions actions = new Actions(driver);

actions.moveToElement(element);

System.out.println(element.isDisplayed());
```

A. Element becomes hidden
B. Hover action executes automatically
C. Action is not executed because `perform()` is missing
D. Compilation error

**Answer: C**

---

### Q214. Hover and click submenu

**HTML**

```html
<div id="menu">
    Services
    <div id="submenu" style="display:none">
        <a href="#" id="consulting">Consulting</a>
    </div>
</div>

<script>
menu.onmouseover = () => submenu.style.display = "block";
</script>
```

**Java**

```java
WebElement menu = driver.findElement(By.id("menu"));

Actions actions = new Actions(driver);

actions.moveToElement(menu).perform();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement sub = wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("consulting")
    )
);

sub.click();
```

What does the wait ensure?

A. Element exists in DOM only
B. Element is visible and enabled
C. Element is selected
D. Element is removed from DOM

**Answer: B**

---

### Q215. Using `moveToElement()` with coordinates

**HTML**

```html
<button id="target">Target</button>
```

**Java**

```java
WebElement target = driver.findElement(By.id("target"));

new Actions(driver)
    .moveToElement(target, 10, 5)
    .perform();
```

What do `10` and `5` represent?

A. Screen coordinates
B. Offsets from the element's in-view center
C. Browser coordinates
D. Width and height

**Answer: B**

---

### Q216. Double-click using Actions

**HTML**

```html
<button id="btn" ondblclick="this.innerText='Done'">
    Double Click
</button>
```

**Java**

```java
WebElement button = driver.findElement(By.id("btn"));

new Actions(driver)
    .doubleClick(button)
    .perform();

System.out.println(button.getText());
```

A. Double Click
B. Done
C. null
D. ElementNotInteractableException

**Answer: B**

---

### Q217. Right-click using Actions

**HTML**

```html
<button id="context"
        oncontextmenu="this.innerText='Right Clicked'; return false;">
    Context Menu
</button>
```

**Java**

```java
WebElement element = driver.findElement(By.id("context"));

new Actions(driver)
    .contextClick(element)
    .perform();

System.out.println(element.getText());
```

A. Context Menu
B. Right Clicked
C. null
D. NoSuchElementException

**Answer: B**

---

### Q218. Clicking an element using Actions

**HTML**

```html
<button id="submit"
        onclick="this.innerText='Submitted'">
    Submit
</button>
```

**Java**

```java
WebElement button = driver.findElement(By.id("submit"));

new Actions(driver)
    .moveToElement(button)
    .click()
    .perform();

System.out.println(button.getText());
```

A. Submit
B. Submitted
C. false
D. Compilation error

**Answer: B**

---

### Q219. Drag and drop using `dragAndDrop()`

**HTML**

```html
<div id="source">Source</div>
<div id="target">Target</div>
```

**Java**

```java
WebElement source = driver.findElement(By.id("source"));
WebElement target = driver.findElement(By.id("target"));

new Actions(driver)
    .dragAndDrop(source, target)
    .perform();
```

Which operation is performed?

A. Source is clicked twice
B. Source is dragged and released over target
C. Target is dragged to source
D. Both elements are selected

**Answer: B**

---

### Q220. Drag and drop using click-and-hold

**HTML**

```html
<div id="source">Item</div>
<div id="target">Drop Here</div>
```

**Java**

```java
WebElement source = driver.findElement(By.id("source"));
WebElement target = driver.findElement(By.id("target"));

new Actions(driver)
    .clickAndHold(source)
    .moveToElement(target)
    .release()
    .perform();
```

Which is the correct sequence?

A. Click → Release → Move
B. Hold → Move → Release
C. Move → Click → Release
D. Double-click → Move

**Answer: B**

---

### Q221. Dragging an element using offsets

**HTML**

```html
<div id="box" style="width:100px;height:100px">
    Drag
</div>
```

**Java**

```java
WebElement box = driver.findElement(By.id("box"));

new Actions(driver)
    .dragAndDropBy(box, 100, 50)
    .perform();
```

What do `100` and `50` indicate?

A. Destination element's width and height
B. Horizontal and vertical movement offsets
C. Browser window dimensions
D. Element's absolute screen position

**Answer: B**

---

### Q222. Drag and drop with incorrect locator

**HTML**

```html
<div id="source">Source</div>
<div id="target">Target</div>
```

**Java**

```java
WebElement source = driver.findElement(By.id("source"));
WebElement target = driver.findElement(By.id("destination"));

new Actions(driver)
    .dragAndDrop(source, target)
    .perform();
```

What happens?

A. Drag and drop succeeds
B. NoSuchElementException occurs while locating target
C. InvalidSelectorException occurs
D. Source is dropped automatically

**Answer: B**

---

### Q223. Using `clickAndHold()` without `release()`

**HTML**

```html
<div id="source">Source</div>
<div id="target">Target</div>
```

**Java**

```java
WebElement source = driver.findElement(By.id("source"));
WebElement target = driver.findElement(By.id("target"));

Actions actions = new Actions(driver);

actions.clickAndHold(source)
       .moveToElement(target)
       .perform();
```

Which statement is correct?

A. Explicit release is included in the sequence
B. The sequence does not explicitly release the held mouse button
C. Target is clicked twice
D. Compilation error

**Answer: B**

---

### Q224. Drag and drop using JavaScript versus Actions

**HTML**

```html
<div id="source">Source</div>
<div id="target">Target</div>
```

**Java**

```java
WebElement source = driver.findElement(By.id("source"));
WebElement target = driver.findElement(By.id("target"));

new Actions(driver)
    .dragAndDrop(source, target)
    .perform();
```

Which Selenium class is responsible for building the user interaction sequence?

A. Select
B. Actions
C. WebDriverWait
D. JavascriptExecutor

**Answer: B**

---

### Q225. Dynamic element loaded after a delay

**HTML**

```html
<button id="load" onclick="
setTimeout(() => {
    document.getElementById('result').innerHTML =
    '<h1>Loaded</h1>';
}, 3000)">
Load
</button>

<div id="result"></div>
```

**Java**

```java
driver.findElement(By.id("load")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement result = wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.tagName("h1")
    )
);

System.out.println(result.getText());
```

A. Load
B. Loaded
C. null
D. TimeoutException

**Answer: B**

---

### Q226. Presence versus visibility

**HTML**

```html
<div id="message" style="display:none">
    Hello
</div>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(
    ExpectedConditions.presenceOfElementLocated(
        By.id("message")
    )
);

System.out.println(
    driver.findElement(By.id("message")).isDisplayed()
);
```

A. true
B. false
C. NoSuchElementException
D. TimeoutException

**Answer: B**

---

### Q227. Waiting for an element to become visible

**HTML**

```html
<div id="message" style="display:none">
    Welcome
</div>

<script>
setTimeout(() => {
    document.getElementById("message").style.display = "block";
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

WebElement message = wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("message")
    )
);

System.out.println(message.getText());
```

A. Welcome
B. null
C. false
D. TimeoutException

**Answer: A**

---

### Q228. Waiting for clickability

**HTML**

```html
<button id="submit" disabled>Submit</button>

<script>
setTimeout(() => {
    document.getElementById("submit").disabled = false;
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

WebElement button = wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("submit")
    )
);

button.click();

System.out.println("Clicked");
```

A. Clicked
B. TimeoutException
C. ElementNotSelectableException
D. NoSuchElementException

**Answer: A**

---

### Q229. Waiting for text to appear

**HTML**

```html
<div id="status">Processing</div>

<script>
setTimeout(() => {
    document.getElementById("status").innerText = "Completed";
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

boolean result = wait.until(
    ExpectedConditions.textToBePresentInElementLocated(
        By.id("status"), "Completed"
    )
);

System.out.println(result);
```

A. true
B. false
C. null
D. TimeoutException

**Answer: A**

---

### Q230. Waiting for an element to disappear

**HTML**

```html
<div id="loader">Loading...</div>

<script>
setTimeout(() => {
    document.getElementById("loader").remove();
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

boolean result = wait.until(
    ExpectedConditions.invisibilityOfElementLocated(
        By.id("loader")
    )
);

System.out.println(result);
```

A. false
B. true
C. NoSuchElementException
D. TimeoutException

**Answer: B**

---

### Q231. Waiting for a specific number of elements

**HTML**

```html
<ul id="items">
    <li>One</li>
    <li>Two</li>
</ul>

<script>
setTimeout(() => {
    document.getElementById("items").innerHTML +=
    "<li>Three</li>";
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

List<WebElement> items = wait.until(
    ExpectedConditions.numberOfElementsToBe(
        By.cssSelector("#items li"), 3
    )
);

System.out.println(items.size());
```

A. 2
B. 3
C. 1
D. TimeoutException

**Answer: B**

---

### Q232. Waiting for an element attribute

**HTML**

```html
<input id="username" value="">

<script>
setTimeout(() => {
    document.getElementById("username")
            .setAttribute("value", "admin");
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

boolean result = wait.until(
    ExpectedConditions.attributeToBe(
        By.id("username"), "value", "admin"
    )
);

System.out.println(result);
```

A. true
B. false
C. TimeoutException
D. NoSuchElementException

**Answer: A**

---

### Q233. Using FluentWait with polling interval

**HTML**

```html
<div id="status">Loading</div>
```

**Java**

```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(10))
    .pollingEvery(Duration.ofSeconds(2))
    .ignoring(NoSuchElementException.class);

WebElement element = wait.until(
    d -> d.findElement(By.id("status"))
);
```

Approximately how frequently is the condition checked?

A. Every 1 millisecond
B. Every 2 seconds
C. Every 10 seconds
D. Only once

**Answer: B**

---

### Q234. FluentWait ignoring exceptions

**HTML**

```html
<div id="result">Loaded</div>
```

**Java**

```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(5))
    .pollingEvery(Duration.ofMillis(500));

WebElement element = wait.until(
    d -> d.findElement(By.id("missing"))
);

System.out.println(element.getText());
```

What happens if the element never appears?

A. Returns null
B. NoSuchElementException immediately
C. TimeoutException after the wait expires
D. Compilation error

**Answer: C**

---

### Q235. Implicit wait and `findElements()`

**HTML**

```html
<div id="existing">Hello</div>
```

**Java**

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(3));

List<WebElement> elements =
    driver.findElements(By.id("missing"));

System.out.println(elements.size());
```

A. 1
B. 0 after waiting up to the implicit timeout
C. NoSuchElementException immediately
D. TimeoutException

**Answer: B**

---

### Q236. `findElement()` with implicit wait

**HTML**

```html
<div id="existing">Hello</div>
```

**Java**

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(3));

WebElement element =
    driver.findElement(By.id("missing"));

System.out.println(element.getText());
```

A. Prints Hello
B. Prints null
C. NoSuchElementException after the implicit wait expires
D. TimeoutException

**Answer: C**

---

### Q237. Combining implicit and explicit waits

**Java**

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("missing")
    )
);
```

Which statement is correct?

A. Mixing implicit and explicit waits is recommended
B. The total wait is always exactly 5 seconds
C. Mixing them can cause unpredictable and longer wait times
D. Implicit wait is automatically disabled by WebDriverWait

**Answer: C**

---

### Q238. Using `stalenessOf()`

**HTML**

```html

![](chatgpt-widget:0c25533f-7db2-42e4-a89d-806cfec57710/0)

A. Old
B. New
C. StaleElementReferenceException
D. null

**Answer: B**

---

### Q240. Using `refreshed()` expected condition

**HTML**

```html
<div id="result">Loading</div>

<script>
setTimeout(() => {
    document.getElementById("result").innerText = "Done";
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

WebElement result = wait.until(
    ExpectedConditions.refreshed(
        ExpectedConditions.visibilityOfElementLocated(
            By.id("result")
        )
    )
);

System.out.println(result.getText());
```

A. Loading
B. Done
C. null
D. TimeoutException

**Answer: A**

---

### Q241. Waiting for an AJAX loader to disappear

**HTML**

```html
<div id="loader">Loading...</div>
<div id="result"></div>

<script>
setTimeout(() => {
    document.getElementById("loader").remove();
    document.getElementById("result").innerText = "Success";
}, 3000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.invisibilityOfElementLocated(
        By.id("loader")
    )
);

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. Loading
B. Success
C. null
D. NoSuchElementException

**Answer: B**

---

### Q242. Waiting for all elements to become visible

**HTML**

```html
<div class="item" style="display:none">One</div>
<div class="item" style="display:none">Two</div>

<script>
setTimeout(() => {
    document.querySelectorAll(".item").forEach(
        e => e.style.display = "block"
    );
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

List<WebElement> items = wait.until(
    ExpectedConditions.visibilityOfAllElementsLocatedBy(
        By.className("item")
    )
);

System.out.println(items.size());
```

A. 0
B. 1
C. 2
D. TimeoutException

**Answer: C**

---

### Q243. Waiting for a dynamically loaded dropdown

**HTML**

```html
<select id="country">
    <option>Select</option>
</select>

<script>
setTimeout(() => {
    document.getElementById("country").innerHTML +=
    "<option value='IN'>India</option>";
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(d ->
    d.findElements(
        By.cssSelector("#country option")
    ).size() == 2
);

Select select =
    new Select(driver.findElement(By.id("country")));

select.selectByValue("IN");

System.out.println(
    select.getFirstSelectedOption().getText()
);
```

A. Select
B. India
C. null
D. NoSuchElementException

**Answer: B**

---

### Q244. Waiting for an element to be selected

**HTML**

```html
<input type="checkbox" id="agree">

<script>
setTimeout(() => {
    document.getElementById("agree").click();
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

boolean result = wait.until(
    ExpectedConditions.elementToBeSelected(
        By.id("agree")
    )
);

System.out.println(result);
```

A. true
B. false
C. TimeoutException
D. NoSuchElementException

**Answer: A**

---

### Q245. Waiting for URL to contain a value

**HTML**

```html
<button onclick="
setTimeout(() => {
    window.location.href = 'success.html';
}, 2000);
">
Submit
</button>
```

**Java**

```java
driver.findElement(By.tagName("button")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

boolean result = wait.until(
    ExpectedConditions.urlContains("success")
);

System.out.println(result);
```

A. true
B. false
C. TimeoutException
D. NoSuchElementException

**Answer: A**

---

### Q246. Waiting for a frame and switching into it

**HTML**

```html
<iframe id="paymentFrame"
        src="payment.html"
        style="display:none">
</iframe>

<script>
setTimeout(() => {
    document.getElementById("paymentFrame")
            .style.display = "block";
}, 2000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(
    ExpectedConditions.frameToBeAvailableAndSwitchToIt(
        By.id("paymentFrame")
    )
);

System.out.println(driver.getTitle());
```

What does this expected condition do?

A. Only checks that frame exists
B. Waits for frame availability and switches into it
C. Closes the frame
D. Switches to the parent frame

**Answer: B**

---

### Q247. Waiting for a dynamically appearing alert

**HTML**

```html
<button onclick="
setTimeout(() => alert('Payment Successful'), 2000);
">
Pay
</button>
```

**Java**

```java
driver.findElement(By.tagName("button")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

Alert alert = wait.until(
    ExpectedConditions.alertIsPresent()
);

System.out.println(alert.getText());
```

A. Pay
B. Payment Successful
C. null
D. TimeoutException

**Answer: B**

---

### Q248. Using `until()` with a custom condition

**HTML**

```html
<div id="count">0</div>

<script>
let count = 0;

let timer = setInterval(() => {
    count++;
    document.getElementById("count").innerText = count;

    if (count === 3) {
        clearInterval(timer);
    }
}, 1000);
</script>
```

**Java**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

String result = wait.until(d -> {
    String value =
        d.findElement(By.id("count")).getText();

    return value.equals("3") ? value : null;
});

System.out.println(result);
```

A. 0
B. 1
C. 2
D. 3

**Answer: D**

---

### Q249. Hovering over a dynamically loaded menu

**HTML**

```html
<div id="menu">
    Categories
</div>

<div id="submenu"></div>

<script>
document.getElementById("menu").onmouseover = function() {
    setTimeout(() => {
        document.getElementById("submenu").innerHTML =
        "<a id='laptops'>Laptops</a>";
    }, 2000);
};
</script>
```

**Java**

```java
WebElement menu = driver.findElement(By.id("menu"));

new Actions(driver)
    .moveToElement(menu)
    .perform();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

WebElement laptop = wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("laptops")
    )
);

laptop.click();

System.out.println("Selected");
```

A. Selected
B. NoSuchElementException immediately
C. TimeoutException
D. ElementNotInteractableException

**Answer: A**

---

### Q250. Final integrated challenge - Hover, dynamic loading and click

**HTML**

```html
<div id="menu">
    Services
</div>

<div id="submenu"></div>

<div id="status"></div>

<script>
document.getElementById("menu").onmouseover = function() {

    setTimeout(() => {
        document.getElementById("submenu").innerHTML =
        "<button id='download'>Download</button>";
    }, 2000);
};

document.addEventListener("click", function(e) {
    if (e.target.id === "download") {
        document.getElementById("status").innerText =
        "Download Started";
    }
});
</script>
```

**Java**

```java
WebElement menu = driver.findElement(By.id("menu"));

new Actions(driver)
    .moveToElement(menu)
    .perform();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement download = wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("download")
    )
);

new Actions(driver)
    .moveToElement(download)
    .click()
    .perform();

WebElement status = wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("status")
    )
);

wait.until(
    ExpectedConditions.textToBePresentInElement(
        status, "Download Started"
    )
);

System.out.println(status.getText());
```

A. Services
B. Download
C. Download Started
D. TimeoutException

**Answer: C**

### ChatGPT

# Selenium MCQs - Excel Data-Driven Testing, Apache POI & Screenshots (251-280)

**Infosys assessment preparation | 30 code-based MCQs**

### Reference code: Excel parameterization

**Excel sheet: LoginData**

| Username (A) | Password (B) | Expected (C) | Actual Status (D) |
| --- | --- | --- | --- |
| admin | admin123 | Pass |  |
| user1 | wrong123 | Fail |  |
| testuser | test123 | Pass |  |

**HTML - login.html**

```html
<form>
    <input type="text" id="username" placeholder="Username">
    <input type="password" id="password" placeholder="Password">
    <button type="button" id="login" onclick="loginUser()">Login</button>
    <p id="status"></p>
</form>

<script>
function loginUser() {
    let user = document.getElementById("username").value;
    let pass = document.getElementById("password").value;

    if (user === "admin" && pass === "admin123") {
        document.getElementById("status").innerText = "Pass";
    } else if (user === "testuser" && pass === "test123") {
        document.getElementById("status").innerText = "Pass";
    } else {
        document.getElementById("status").innerText = "Fail";
    }
}
</script>
```

**Java - Excel read and write**

```java
FileInputStream fis =
    new FileInputStream("LoginData.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

XSSFSheet sheet = wb.getSheet("LoginData");

int rowCount =
    sheet.getLastRowNum() - sheet.getFirstRowNum();

for (int i = 1; i <= rowCount; i++) {

    XSSFRow row = sheet.getRow(i);

    String username = row.getCell(0).getStringCellValue();
    String password = row.getCell(1).getStringCellValue();

    driver.findElement(By.id("username")).sendKeys(username);
    driver.findElement(By.id("password")).sendKeys(password);
    driver.findElement(By.id("login")).click();

    String status =
        driver.findElement(By.id("status")).getText();

    row.createCell(3).setCellValue(status);

    driver.navigate().refresh();
}

fis.close();

FileOutputStream fos =
    new FileOutputStream("LoginData.xlsx");

wb.write(fos);

fos.close();
wb.close();
```

### Q251. Creating an XSSFWorkbook

**Java**

```java
FileInputStream fis =
    new FileInputStream("LoginData.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

System.out.println(wb.getNumberOfSheets());
```

Which class represents an `.xlsx` workbook?

A. HSSFWorkbook
B. XSSFWorkbook
C. XSSFSheet
D. XSSFRow

**Answer: B**

---

### Q252. HSSF versus XSSF

**Java**

```java
HSSFWorkbook hwb = new HSSFWorkbook();
XSSFWorkbook xwb = new XSSFWorkbook();
```

Which statement is correct?

A. HSSFWorkbook is used for `.xlsx`, XSSFWorkbook for `.xls`
B. Both are used only for `.csv`
C. HSSFWorkbook is used for `.xls`, XSSFWorkbook for `.xlsx`
D. Both support only `.xlsx`

**Answer: C**

---

### Q253. Accessing a particular sheet

**Excel**

```text
Sheet1
LoginData
EmployeeData
```

**Java**

```java
XSSFWorkbook wb = new XSSFWorkbook(
    new FileInputStream("LoginData.xlsx")
);

XSSFSheet sheet = wb.getSheet("LoginData");

System.out.println(sheet.getSheetName());
```

A. Sheet1
B. LoginData
C. EmployeeData
D. null

**Answer: B**

---

### Q254. Using `getLastRowNum()`

**Excel**

| Row Index | Username |
| --- | --- |
| 0 | Username |
| 1 | admin |
| 2 | user1 |
| 3 | testuser |

**Java**

```java
int last = sheet.getLastRowNum();

System.out.println(last);
```

A. 4
B. 3
C. 2
D. 1

**Answer: B**

---

### Q255. Calculating row count

**Excel**

| Row Index | Data |
| --- | --- |
| 0 | Header |
| 1 | Admin |
| 2 | User1 |
| 3 | User2 |

**Java**

```java
int count =
    sheet.getLastRowNum() - sheet.getFirstRowNum();

System.out.println(count);
```

A. 4
B. 3
C. 2
D. 1

**Answer: B**

---

### Q256. Iterating Excel rows

**Excel**

| Row | Username |
| --- | --- |
| 0 | Username |
| 1 | admin |
| 2 | user1 |
| 3 | testuser |

**Java**

```java
for (int i = 1; i <= sheet.getLastRowNum(); i++) {
    XSSFRow row = sheet.getRow(i);
    System.out.println(
        row.getCell(0).getStringCellValue()
    );
}
```

What is printed?

A. Username only
B. admin, user1, testuser
C. admin, user1
D. Nothing

**Answer: B**

---

### Q257. Accessing a cell using index

**Excel**

| Column A | Column B | Column C | Column D |
| --- | --- | --- | --- |
| admin | admin123 | Pass |  |

**Java**

```java
XSSFRow row = sheet.getRow(1);

System.out.println(
    row.getCell(1).getStringCellValue()
);
```

A. admin
B. admin123
C. Pass
D. null

**Answer: B**

---

### Q258. Excel cell indexes

**Java**

```java
XSSFRow row = sheet.getRow(1);

String username =
    row.getCell(0).getStringCellValue();

String password =
    row.getCell(1).getStringCellValue();
```

Which Excel columns are accessed?

A. B and C
B. A and B
C. A and C
D. C and D

**Answer: B**

---

### Q259. Reading a numeric cell as String

**Excel**

| Age |
| --- |
| 25 |

**Java**

```java
String age =
    sheet.getRow(1).getCell(0).getStringCellValue();

System.out.println(age);
```

What is the likely result if the cell is numeric?

A. 25
B. "25"
C. IllegalStateException
D. null

**Answer: C**

---

### Q260. Reading numeric cells correctly

**Excel**

| Age |
| --- |
| 25 |

**Java**

```java
double age =
    sheet.getRow(1).getCell(0).getNumericCellValue();

System.out.println(age);
```

A. 25
B. 25.0
C. "25"
D. IllegalStateException

**Answer: B**

---

### Q261. Writing login status into Excel

**Excel**

| Username | Password | Expected | Actual |
| --- | --- | --- | --- |
| admin | admin123 | Pass |  |

**Java**

```java
XSSFRow row = sheet.getRow(1);

row.createCell(3).setCellValue("Pass");

System.out.println(
    row.getCell(3).getStringCellValue()
);
```

A. admin
B. admin123
C. Pass
D. null

**Answer: C**

---

### Q262. Writing workbook data into a file

**Java**

```java
FileOutputStream fos =
    new FileOutputStream("LoginData.xlsx");

wb.write(fos);

fos.close();
```

What does `wb.write(fos)` do?

A. Reads the workbook
B. Writes workbook contents to the output stream
C. Deletes the workbook
D. Creates a worksheet

**Answer: B**

---

### Q263. Using `createCell()`

**Java**

```java
XSSFRow row = sheet.getRow(1);

row.createCell(3).setCellValue("Pass");
row.createCell(4).setCellValue("Fail");

System.out.println(row.getLastCellNum());
```

A. 3
B. 4
C. 5
D. 2

**Answer: C**

---

### Q264. Using `getLastCellNum()`

**Excel**

| A | B | C | D |
| --- | --- | --- | --- |
| admin | admin123 | Pass | Fail |

**Java**

```java
System.out.println(
    sheet.getRow(1).getLastCellNum()
);
```

A. 3
B. 4
C. 2
D. 5

**Answer: B**

---

### Q265. Writing output to the same Excel file

**Java**

```java
FileInputStream fis =
    new FileInputStream("LoginData.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

XSSFSheet sheet = wb.getSheet("LoginData");

sheet.getRow(1).createCell(3).setCellValue("Pass");

fis.close();

FileOutputStream fos =
    new FileOutputStream("LoginData.xlsx");

wb.write(fos);

fos.close();
wb.close();
```

What is the purpose of closing `fis` before opening `fos`?

A. To remove the sheet
B. To release the input file stream before writing to the same file
C. To delete workbook data
D. To convert XLSX into XLS

**Answer: B**

---

### Q266. Missing row handling

**Java**

```java
XSSFRow row = sheet.getRow(5);

String username =
    row.getCell(0).getStringCellValue();
```

If row 5 does not exist, what happens?

A. Returns empty string
B. Returns null from `getRow(5)`, followed by NullPointerException
C. Returns 0
D. Creates the row automatically

**Answer: B**

---

### Q267. Missing cell handling

**Java**

```java
XSSFRow row = sheet.getRow(1);

String status =
    row.getCell(3).getStringCellValue();
```

If cell index 3 does not exist, what happens?

A. Returns " "
B. Returns null from `getCell(3)`, followed by NullPointerException
C. Automatically creates the cell
D. Returns 0

**Answer: B**

---

### Q268. Using `CREATE_NULL_AS_BLANK`

**Java**

```java
XSSFRow row = sheet.getRow(1);

XSSFCell cell = row.getCell(
    3, Row.MissingCellPolicy.CREATE_NULL_AS_BLANK
);

cell.setCellValue("Pass");

System.out.println(cell.getStringCellValue());
```

A. null
B. Pass
C. IllegalStateException
D. 0

**Answer: B**

---

### Q269. Using `DataFormatter`

**Excel**

| ID |
| --- |
| 101 |

**Java**

```java
DataFormatter formatter = new DataFormatter();

String value = formatter.formatCellValue(
    sheet.getRow(1).getCell(0)
);

System.out.println(value);
```

A. 101
B. 101.0
C. IllegalStateException
D. null

**Answer: A**

---

### Q270. Parameterizing login using Excel

**HTML**

```html
<input id="username">
<input id="password">
<button id="login">Login</button>
```

**Java**

```java
String username =
    row.getCell(0).getStringCellValue();

String password =
    row.getCell(1).getStringCellValue();

driver.findElement(By.id("username"))
      .sendKeys(username);

driver.findElement(By.id("password"))
      .sendKeys(password);

driver.findElement(By.id("login")).click();
```

What is the purpose of this code?

A. Reads login credentials from Excel and enters them into the application
B. Writes credentials to Excel
C. Takes a screenshot
D. Creates a new worksheet

**Answer: A**

---

### Q271. Getting login status from the webpage

**HTML**

```html
<p id="status">Pass</p>
```

**Java**

```java
String status =
    driver.findElement(By.id("status")).getText();

row.createCell(3).setCellValue(status);
```

What gets written into Excel cell D2?

A. Username
B. Password
C. Pass
D. null

**Answer: C**

---

### Q272. Screenshot using TakesScreenshot

**Java**

```java
TakesScreenshot ts =
    (TakesScreenshot) driver;

File scrFile =
    ts.getScreenshotAs(OutputType.FILE);
```

What does `getScreenshotAs(OutputType.FILE)` return?

A. String
B. File
C. WebElement
D. byte$$

**Answer: B**

---

### Q273. Copying screenshot using FileUtils

**Java**

```java
File scrFile =
    ((TakesScreenshot) driver)
    .getScreenshotAs(OutputType.FILE);

FileUtils.copyFile(
    scrFile,
    new File("login.png")
);
```

What is the purpose of `FileUtils.copyFile()`?

A. Deletes screenshot
B. Copies screenshot to the specified destination
C. Opens screenshot in browser
D. Converts screenshot to HTML

**Answer: B**

---

### Q274. Taking a screenshot of the current browser

**HTML**

```html
<h1>Login Page</h1>
```

**Java**

```java
TakesScreenshot ts = (TakesScreenshot) driver;

File src = ts.getScreenshotAs(OutputType.FILE);

FileUtils.copyFile(
    src,
    new File("screenshot.png")
);
```

What is captured?

A. Only the HTML source code
B. Current browser viewport screenshot
C. Only the heading element
D. Excel worksheet

**Answer: B**

---

### Q275. Screenshot output as bytes

**Java**

```java
TakesScreenshot ts = (TakesScreenshot) driver;

byte[] screenshot =
    ts.getScreenshotAs(OutputType.BYTES);

System.out.println(screenshot.length > 0);
```

A. true
B. false
C. null
D. Compilation error

**Answer: A**

---

### Q276. Screenshot of a specific element

**HTML**

```html
<div id="profile">
    <h2>User Profile</h2>
</div>
```

**Java**

```java
WebElement profile =
    driver.findElement(By.id("profile"));

File src =
    profile.getScreenshotAs(OutputType.FILE);

FileUtils.copyFile(
    src,
    new File("profile.png")
);
```

What is captured?

A. Entire desktop
B. Entire browser window
C. Screenshot of the specified element
D. Only HTML text

**Answer: C**

---

### Q277. Screenshot after login failure

**HTML**

```html
<p id="error">Invalid credentials</p>
```

**Java**

```java
String status =
    driver.findElement(By.id("error")).getText();

if (status.equals("Invalid credentials")) {

    File src =
        ((TakesScreenshot) driver)
        .getScreenshotAs(OutputType.FILE);

    FileUtils.copyFile(
        src,
        new File("failure.png")
    );
}
```

When is the screenshot taken?

A. Every time the page loads
B. Only when the error text matches
C. Only when login succeeds
D. Before locating the error

**Answer: B**

---

### Q278. HSSF workbook and sheet

**Java**

```java
FileInputStream fis =
    new FileInputStream("LoginData.xls");

HSSFWorkbook wb = new HSSFWorkbook(fis);

HSSFSheet sheet = wb.getSheet("LoginData");

HSSFRow row = sheet.getRow(1);

HSSFCell cell = row.getCell(0);

System.out.println(cell.getStringCellValue());
```

Which format does this code work with?

A. `.xlsx`
B. `.xls`
C. `.csv`
D. `.txt`

**Answer: B**

---

### Q279. Integrated Excel reading, login and screenshot

**HTML**

```html
<input id="username">
<input id="password">
<button id="login">Login</button>
<p id="status">Pass</p>
```

**Java**

```java
FileInputStream fis =
    new FileInputStream("LoginData.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

XSSFSheet sheet = wb.getSheet("LoginData");

int count =
    sheet.getLastRowNum() - sheet.getFirstRowNum();

for (int i = 1; i <= count; i++) {

    XSSFRow row = sheet.getRow(i);

    String user = row.getCell(0).getStringCellValue();
    String pass = row.getCell(1).getStringCellValue();

    driver.findElement(By.id("username")).sendKeys(user);
    driver.findElement(By.id("password")).sendKeys(pass);

    driver.findElement(By.id("login")).click();

    String status =
        driver.findElement(By.id("status")).getText();

    row.createCell(3).setCellValue(status);

    File src =
        ((TakesScreenshot) driver)
        .getScreenshotAs(OutputType.FILE);

    FileUtils.copyFile(
        src,
        new File("login" + i + ".png")
    );

    driver.navigate().refresh();
}

fis.close();

FileOutputStream fos =
    new FileOutputStream("LoginData.xlsx");

wb.write(fos);

fos.close();
wb.close();
```

If there are three data rows, how many screenshots are generated?

A. 1
B. 2
C. 3
D. 4

**Answer: C**

---

### Q280. Final challenge - Excel read, login status write and screenshot

**Excel - LoginData**

| Username | Password | Expected | Actual |
| --- | --- | --- | --- |
| admin | admin123 | Pass |  |
| user1 | wrong123 | Fail |  |

**HTML**

```html
<input id="username">
<input id="password">

<button id="login" onclick="checkLogin()">Login</button>

<p id="status"></p>

<script>
function checkLogin() {

    let user = document.getElementById("username").value;
    let pass = document.getElementById("password").value;

    if (user === "admin" && pass === "admin123") {
        document.getElementById("status").innerText = "Pass";
    } else {
        document.getElementById("status").innerText = "Fail";
    }
}
</script>
```

**Java**

```java
FileInputStream fis =
    new FileInputStream("LoginData.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

XSSFSheet sheet = wb.getSheet("LoginData");

int count =
    sheet.getLastRowNum() - sheet.getFirstRowNum();

for (int i = 1; i <= count; i++) {

    XSSFRow row = sheet.getRow(i);

    String user = row.getCell(0).getStringCellValue();
    String pass = row.getCell(1).getStringCellValue();

    driver.findElement(By.id("username")).sendKeys(user);
    driver.findElement(By.id("password")).sendKeys(pass);

    driver.findElement(By.id("login")).click();

    String actual =
        driver.findElement(By.id("status")).getText();

    row.createCell(3).setCellValue(actual);

    if (actual.equals("Fail")) {

        File src =
            ((TakesScreenshot) driver)
            .getScreenshotAs(OutputType.FILE);

        FileUtils.copyFile(
            src,
            new File("failure" + i + ".png")
        );
    }

    driver.navigate().refresh();
}

fis.close();

FileOutputStream fos =
    new FileOutputStream("LoginData.xlsx");

wb.write(fos);

fos.close();
wb.close();
```

How many screenshots are generated?

A. 0
B. 1
C. 2
D. 3

**Answer: B**

### ChatGPT

# Selenium MCQs - Advanced Excel Parameterization, Apache POI & Screenshots (281-310)

**Infosys assessment preparation | 30 tricky code-based MCQs**

### Q281. Difference between `getSheet()` and `getSheetAt()`

**Excel**

```text
Index 0: LoginData
Index 1: EmployeeData
Index 2: ProductData
```

**Java**

```java
XSSFWorkbook wb = new XSSFWorkbook(
    new FileInputStream("Data.xlsx")
);

XSSFSheet sheet = wb.getSheetAt(1);

System.out.println(sheet.getSheetName());
```

A. LoginData
B. EmployeeData
C. ProductData
D. null

**Answer: B**

---

### Q282. Using `getNumberOfSheets()`

**Java**

```java
XSSFWorkbook wb = new XSSFWorkbook(
    new FileInputStream("Data.xlsx")
);

System.out.println(wb.getNumberOfSheets());
```

Assume the workbook contains four sheets.

A. 3
B. 4
C. 5
D. 0

**Answer: B**

---

### Q283. Creating a new sheet

**Java**

```java
XSSFWorkbook wb = new XSSFWorkbook();

XSSFSheet sheet = wb.createSheet("LoginData");

System.out.println(wb.getSheetIndex("LoginData"));
```

A. 0
B. 1
C. -1
D. null

**Answer: A**

---

### Q284. Creating a row and cell

**Java**

```java
XSSFWorkbook wb = new XSSFWorkbook();

XSSFSheet sheet = wb.createSheet("Data");

XSSFRow row = sheet.createRow(0);

XSSFCell cell = row.createCell(0);

cell.setCellValue("admin");

System.out.println(cell.getStringCellValue());
```

A. null
B. admin
C. 0
D. IllegalStateException

**Answer: B**

---

### Q285. Difference between `createRow()` and `getRow()`

**Java**

```java
XSSFRow row1 = sheet.createRow(2);
XSSFRow row2 = sheet.getRow(2);

System.out.println(row1 == row2);
```

A. true
B. false
C. null
D. Compilation error

**Answer: A**

---

### Q286. Using `getPhysicalNumberOfRows()`

**Excel**

| Row Index | Data |
| --- | --- |
| 0 | Header |
| 1 | Admin |
| 2 | User1 |
| 5 | User2 |

**Java**

```java
System.out.println(sheet.getPhysicalNumberOfRows());
```

A. 3
B. 4
C. 6
D. 5

**Answer: B**

---

### Q287. Difference between `getLastRowNum()` and `getPhysicalNumberOfRows()`

**Excel**

Rows exist at indexes 0, 1, 2 and 5.

**Java**

```java
System.out.println(sheet.getLastRowNum());
System.out.println(sheet.getPhysicalNumberOfRows());
```

A.

```text
5
4
```

B.

```text
4
5
```

C.

```text
3
3
```

D.

```text
5
5
```

**Answer: A**

---

### Q288. Using `getCellType()`

**Excel**

| Username | Age |
| --- | --- |
| admin | 25 |

**Java**

```java
XSSFRow row = sheet.getRow(1);

System.out.println(row.getCell(0).getCellType());
System.out.println(row.getCell(1).getCellType());
```

A.

```text
STRING
NUMERIC
```

B.

```text
NUMERIC
STRING
```

C.

```text
STRING
STRING
```

D.

```text
BOOLEAN
NUMERIC
```

**Answer: A**

---

### Q289. Using `CellType` to identify numeric cells

**Java**

```java
XSSFCell cell = sheet.getRow(1).getCell(1);

if (cell.getCellType() == CellType.NUMERIC) {
    System.out.println("Number");
} else {
    System.out.println("String");
}
```

Assume the cell contains numeric value `100`.

A. String
B. Number
C. null
D. IllegalStateException

**Answer: B**

---

### Q290. Using `DataFormatter` for mixed cell types

**Excel**

| Username | Age |
| --- | --- |
| admin | 25 |

**Java**

```java
DataFormatter formatter = new DataFormatter();

XSSFRow row = sheet.getRow(1);

String user = formatter.formatCellValue(row.getCell(0));
String age = formatter.formatCellValue(row.getCell(1));

System.out.println(user + " " + age);
```

A. admin 25
B. admin 25.0
C. 25 admin
D. IllegalStateException

**Answer: A**

---

### Q291. Using `setCellValue()` to overwrite an existing cell

**Excel**

| Username |
| --- |
| admin |

**Java**

```java
XSSFCell cell = sheet.getRow(1).getCell(0);

cell.setCellValue("user1");

System.out.println(cell.getStringCellValue());
```

A. admin
B. user1
C. adminuser1
D. null

**Answer: B**

---

### Q292. Using `removeRow()`

**Java**

```java
XSSFRow row = sheet.getRow(1);

sheet.removeRow(row);

System.out.println(sheet.getRow(1));
```

A. admin
B. null
C. 0
D. Compilation error

**Answer: B**

---

### Q293. Using `removeCell()`

**Java**

```java
XSSFRow row = sheet.getRow(1);

XSSFCell cell = row.getCell(0);

row.removeCell(cell);

System.out.println(row.getCell(0));
```

A. admin
B. null
C. Empty string
D. 0

**Answer: B**

---

### Q294. Using `getSheetAt()` with an invalid index

**Java**

```java
XSSFWorkbook wb = new XSSFWorkbook();

wb.createSheet("LoginData");

XSSFSheet sheet = wb.getSheetAt(2);
```

A. Returns null
B. IndexOutOfBoundsException
C. NoSuchElementException
D. Creates the sheet automatically

**Answer: B**

---

### Q295. Writing to an existing workbook

**Java**

```java
FileInputStream fis =
    new FileInputStream("Data.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

XSSFSheet sheet = wb.getSheet("LoginData");

sheet.getRow(1).getCell(3).setCellValue("Pass");

fis.close();

FileOutputStream fos =
    new FileOutputStream("Data.xlsx");

wb.write(fos);

fos.close();
wb.close();
```

What is the result?

A. Workbook is updated with Pass in cell D2
B. Workbook is deleted
C. A new sheet is created
D. Data is only printed to console

**Answer: A**

---

### Q296. Using `FileInputStream`

**Java**

```java
FileInputStream fis =
    new FileInputStream("LoginData.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);
```

What is the primary purpose of `FileInputStream`?

A. Write workbook data
B. Read file bytes
C. Create a worksheet
D. Capture screenshot

**Answer: B**

---

### Q297. Using `FileOutputStream`

**Java**

```java
FileOutputStream fos =
    new FileOutputStream("LoginData.xlsx");

wb.write(fos);
```

What does `FileOutputStream` do?

A. Reads the Excel workbook
B. Writes data to a file
C. Locates an Excel sheet
D. Reads cell values

**Answer: B**

---

### Q298. Excel-driven test execution with multiple rows

**Excel**

| Username | Password |
| --- | --- |
| admin | admin123 |
| user1 | user123 |
| testuser | test123 |
| guest | guest123 |

**Java**

```java
int rowCount =
    sheet.getLastRowNum() - sheet.getFirstRowNum();

for (int i = 1; i <= rowCount; i++) {
    XSSFRow row = sheet.getRow(i);

    System.out.println(
        row.getCell(0).getStringCellValue()
    );
}
```

How many usernames are printed?

A. 2
B. 3
C. 4
D. 5

**Answer: B**

---

### Q299. Incorrect loop boundary

**Excel**

| Row Index | Username |
| --- | --- |
| 0 | Header |
| 1 | admin |
| 2 | user1 |
| 3 | testuser |

**Java**

```java
int rowCount =
    sheet.getLastRowNum() - sheet.getFirstRowNum();

for (int i = 1; i < rowCount; i++) {
    System.out.println(
        sheet.getRow(i).getCell(0).getStringCellValue()
    );
}
```

Which usernames are printed?

A. admin, user1, testuser
B. admin, user1
C. user1, testuser
D. admin only

**Answer: B**

---

### Q300. Using `getFirstRowNum()`

**Excel**

Rows exist at indexes 2, 3, 4 and 5.

**Java**

```java
System.out.println(sheet.getFirstRowNum());
```

A. 0
B. 1
C. 2
D. 5

**Answer: C**

---

### Q301. Using `getSheet()` for a nonexistent sheet

**Java**

```java
XSSFSheet sheet = wb.getSheet("InvalidSheet");

System.out.println(sheet);
```

A. Creates the sheet
B. Returns null
C. Throws IndexOutOfBoundsException
D. Returns an empty sheet

**Answer: B**

---

### Q302. Creating a sheet if it does not exist

**Java**

```java
XSSFSheet sheet = wb.getSheet("LoginData");

if (sheet == null) {
    sheet = wb.createSheet("LoginData");
}

System.out.println(sheet.getSheetName());
```

A. null
B. LoginData
C. IndexOutOfBoundsException
D. Compilation error

**Answer: B**

---

### Q303. Taking a screenshot after each test case

**HTML**

```html
<input id="username">
<input id="password">
<button id="login">Login</button>
<p id="status">Success</p>
```

**Java**

```java
for (int i = 1; i <= 3; i++) {

    driver.findElement(By.id("username")).sendKeys("admin");
    driver.findElement(By.id("password")).sendKeys("admin123");

    driver.findElement(By.id("login")).click();

    File src = ((TakesScreenshot) driver)
        .getScreenshotAs(OutputType.FILE);

    FileUtils.copyFile(
        src,
        new File("test" + i + ".png")
    );

    driver.navigate().refresh();
}
```

How many screenshot files are generated?

A. 1
B. 2
C. 3
D. 4

**Answer: C**

---

### Q304. Screenshot output type

**Java**

```java
TakesScreenshot ts = (TakesScreenshot) driver;

File file = ts.getScreenshotAs(OutputType.FILE);

System.out.println(file.getName());
```

Which output type is used?

A. OutputType.BASE64
B. OutputType.BYTES
C. OutputType.FILE
D. OutputType.STRING

**Answer: C**

---

### Q305. Screenshot as Base64

**Java**

```java
String screenshot =
    ((TakesScreenshot) driver)
    .getScreenshotAs(OutputType.BASE64);

System.out.println(screenshot.length() > 0);
```

A. true
B. false
C. null
D. Compilation error

**Answer: A**

---

### Q306. Screenshot destination path

**Java**

```java
File src =
    ((TakesScreenshot) driver)
    .getScreenshotAs(OutputType.FILE);

FileUtils.copyFile(
    src,
    new File("screenshots/login.png")
);
```

What can cause this operation to fail?

A. Destination directory does not exist
B. Screenshot is captured using WebDriver
C. Output type is FILE
D. FileUtils is used

**Answer: A**

---

### Q307. Taking screenshot of an element

**HTML**

```html
<div id="payment">
    <h2>Payment Successful</h2>
</div>
```

**Java**

```java
WebElement payment = driver.findElement(By.id("payment"));

File src = payment.getScreenshotAs(OutputType.FILE);

FileUtils.copyFile(src, new File("payment.png"));
```

Which screenshot is generated?

A. Entire screen
B. Entire browser window
C. Payment element only
D. Only the heading text

**Answer: C**

---

### Q308. Using `try-with-resources` for Excel

**Java**

```java
try (
    FileInputStream fis =
        new FileInputStream("Data.xlsx");

    XSSFWorkbook wb = new XSSFWorkbook(fis)
) {
    XSSFSheet sheet = wb.getSheet("LoginData");

    System.out.println(sheet.getSheetName());
}
```

What is the advantage?

A. Automatically closes the resources
B. Automatically creates all sheets
C. Automatically writes changes to Excel
D. Automatically captures screenshots

**Answer: A**

---

### Q309. Integrated Excel login and result comparison

**Excel**

| Username | Password | Expected | Actual |
| --- | --- | --- | --- |
| admin | admin123 | Pass |  |
| user1 | wrong123 | Fail |  |

**HTML**

```html
<input id="username">
<input id="password">
<button id="login" onclick="check()">Login</button>
<p id="status"></p>

<script>
function check() {
    let u = document.getElementById("username").value;
    let p = document.getElementById("password").value;

    document.getElementById("status").innerText =
        (u === "admin" && p === "admin123") ? "Pass" : "Fail";
}
</script>
```

**Java**

```java
for (int i = 1; i <= sheet.getLastRowNum(); i++) {

    XSSFRow row = sheet.getRow(i);

    String user = row.getCell(0).getStringCellValue();
    String pass = row.getCell(1).getStringCellValue();
    String expected = row.getCell(2).getStringCellValue();

    driver.findElement(By.id("username")).sendKeys(user);
    driver.findElement(By.id("password")).sendKeys(pass);

    driver.findElement(By.id("login")).click();

    String actual =
        driver.findElement(By.id("status")).getText();

    row.createCell(3).setCellValue(actual);

    System.out.println(expected.equals(actual));

    driver.navigate().refresh();
}
```

What is printed?

A.

```text
true
true
```

B.

```text
true
false
```

C.

```text
false
true
```

D.

```text
false
false
```

**Answer: A**

---

### Q310. Final challenge - Excel, screenshot and result writing

**Excel - LoginData**

| Username | Password | Expected | Actual |
| --- | --- | --- | --- |
| admin | admin123 | Pass |  |
| user1 | wrong123 | Fail |  |
| testuser | test123 | Pass |  |

**HTML**

```html
<input id="username">
<input id="password">

<button id="login" onclick="check()">Login</button>

<p id="status"></p>

<script>
function check() {
    let u = document.getElementById("username").value;
    let p = document.getElementById("password").value;

    if (u === "admin" && p === "admin123") {
        document.getElementById("status").innerText = "Pass";
    } else if (u === "testuser" && p === "test123") {
        document.getElementById("status").innerText = "Pass";
    } else {
        document.getElementById("status").innerText = "Fail";
    }
}
</script>
```

**Java**

```java
FileInputStream fis =
    new FileInputStream("LoginData.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

XSSFSheet sheet = wb.getSheet("LoginData");

for (int i = 1; i <= sheet.getLastRowNum(); i++) {

    XSSFRow row = sheet.getRow(i);

    String user = row.getCell(0).getStringCellValue();
    String pass = row.getCell(1).getStringCellValue();

    driver.findElement(By.id("username")).sendKeys(user);
    driver.findElement(By.id("password")).sendKeys(pass);

    driver.findElement(By.id("login")).click();

    String actual =
        driver.findElement(By.id("status")).getText();

    row.createCell(3).setCellValue(actual);

    if (actual.equals("Fail")) {

        File src =
            ((TakesScreenshot) driver)
            .getScreenshotAs(OutputType.FILE);

        FileUtils.copyFile(
            src,
            new File("failure_" + i + ".png")
        );
    }

    driver.navigate().refresh();
}

fis.close();

FileOutputStream fos =
    new FileOutputStream("LoginData.xlsx");

wb.write(fos);

fos.close();
wb.close();
```

How many screenshots are generated, and how many actual-status cells are populated?

A. 3 screenshots, 3 cells
B. 1 screenshot, 3 cells
C. 2 screenshots, 2 cells
D. 0 screenshots, 3 cells

**Answer: B**

### ChatGPT

# SSL Certificate - 15 Theory MCQs

### Q1. What is SSL?

A. A programming language
B. A security protocol used to establish encrypted communication
C. A database management system
D. A web browser

**Answer: B**

### Q2. What is the primary purpose of an SSL certificate?

A. To increase website loading speed
B. To authenticate a website's identity and enable secure communication
C. To store browser history
D. To manage cookies

**Answer: B**

### Q3. What does HTTPS indicate?

A. Website uses HTTP without encryption
B. Website uses a secure HTTP connection with TLS
C. Website does not require authentication
D. Website is hosted locally

**Answer: B**

### Q4. What information does an SSL/TLS certificate generally contain?

A. Website's public key and identity information
B. Website's private key
C. Browser's password
D. User's session history

**Answer: A**

### Q5. During the TLS handshake, what is the primary role of the server certificate?

A. To encrypt every browser request directly
B. To authenticate the server and provide its public key
C. To store the browser's session key
D. To decrypt the browser's cookies

**Answer: B**

### Q6. How does the browser verify an SSL/TLS certificate?

A. By checking whether the website has cookies
B. By checking certificate validity, hostname, trust chain and other requirements
C. By checking the website's HTML
D. By checking the browser's download history

**Answer: B**

### Q7. What happens when the browser trusts the server certificate?

A. It can proceed with establishing a secure TLS connection
B. It disables encryption
C. It shares its password with the server
D. It automatically downloads the certificate

**Answer: A**

### Q8. What is the purpose of a session key in SSL/TLS communication?

A. To identify the browser
B. To encrypt and decrypt application data efficiently using symmetric encryption
C. To validate the website's domain name
D. To replace the server certificate

**Answer: B**

### Q9. How is the session key established in modern TLS?

A. It is always sent directly using the server's public key
B. It is established through a key exchange, commonly using ephemeral Diffie-Hellman
C. It is stored permanently in the browser
D. It is generated from the website's HTML

**Answer: B**

### Q10. What happens if an SSL/TLS certificate expires?

A. Browser automatically renews it
B. Browser may display a certificate warning and reject the connection
C. Website automatically becomes HTTP
D. Session key becomes permanent

**Answer: B**

### Q11. What happens when a website uses a self-signed certificate that the browser does not trust?

A. Browser always accepts it
B. Browser may display a certificate trust warning
C. Browser disables JavaScript
D. Browser automatically creates a trusted certificate authority

**Answer: B**

### Q12. What does `acceptInsecureCerts(true)` do in Selenium ChromeOptions?

A. Creates an SSL certificate
B. Allows browser sessions to accept insecure or untrusted certificates
C. Encrypts browser passwords
D. Disables HTTPS completely

**Answer: B**

### Q13. Which Selenium code enables acceptance of insecure certificates in Chrome?

A.

```java
ChromeOptions co = new ChromeOptions();
co.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver(co);
```

B.

```java
ChromeOptions co = new ChromeOptions();
co.setAcceptInsecureCerts(false);

WebDriver driver = new ChromeDriver(co);
```

C.

```java
ChromeOptions co = new ChromeOptions();
co.setSSL(true);

WebDriver driver = new ChromeDriver(co);
```

D.

```java
ChromeOptions co = new ChromeOptions();
co.setCertificate(false);

WebDriver driver = new ChromeDriver(co);
```

**Answer: A**

### Q14. What is the purpose of `setAcceptUntrustedCertificates(true)` in Firefox profile configuration?

A. To accept certificates that Firefox does not otherwise trust
B. To generate a public key
C. To renew expired certificates
D. To disable browser cookies

**Answer: A**

### Q15. What is the purpose of `setAssumeUntrustedCertificateIssuer(false)` in Firefox profile configuration?

A. To assume every certificate issuer is untrusted
B. To configure Firefox's handling of certificate issuers it does not recognize
C. To generate a new SSL certificate
D. To enable HTTP instead of HTTPS

**Answer: B**

**Important:** `acceptInsecureCerts(true)` bypasses certain browser certificate checks for the test session. It does not renew, repair, or make an invalid certificate trustworthy, and it does not guarantee that communication is private or safe. SSL is the older protocol; modern browsers use TLS.

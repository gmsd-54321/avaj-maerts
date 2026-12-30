
# Selenium TestNG Notes

### ChatGPT

# Selenium + TestNG - Crisp Notes

## 1. Features of Selenium

1. **Open Source:** Free to use; no licensing cost.
2. **Language Support:** Supports Java, Python, C#, JavaScript, Ruby, etc.
3. **Browser Compatibility:** Supports Chrome, Firefox, Edge, Safari.
4. **Platform Independent:** Works on Windows, Linux and macOS.
5. **Framework Compatible:** Integrates with TestNG, JUnit, Maven, etc.
6. **Parallel Execution:** Supports running multiple tests simultaneously.
7. **Web Automation:** Automates web browser interactions.

## 2. Overview of TestNG

**TestNG (Test Next Generation)** is a testing framework used with Selenium to organize, execute and manage test cases.

### Features of TestNG

1. **HTML Reports:** Generates HTML reports after test execution.
2. **Grouping:** Groups test cases using groups such as Smoke and Regression.
3. **Prioritization:** Executes test methods based on priority.
4. **Data Parameterization:** Executes the same test with multiple input values.
5. **Parallel Execution:** Executes multiple test methods simultaneously.
6. **Annotations:** Controls the order of test execution.

### TestNG Annotations

| Annotation | Execution |
| --- | --- |
| `@BeforeSuite` | Before the entire test suite |
| `@BeforeTest` | Before execution of a test defined in XML |
| `@BeforeClass` | Before the first method in a class |
| `@BeforeMethod` | Before every `@Test` method |
| `@Test` | Executes the test method |
| `@AfterMethod` | After every `@Test` method |
| `@AfterClass` | After all test methods in a class |
| `@AfterTest` | After the test defined in XML |
| `@AfterSuite` | After the entire test suite |

**Execution order:**

```java
@BeforeSuite
@BeforeTest
@BeforeClass
@BeforeMethod
@Test
@AfterMethod
@AfterClass
@AfterTest
@AfterSuite
```

Note: `@BeforeMethod` and `@AfterMethod` execute for every test method. Class and suite annotations execute at their respective scopes.

---

## 3. Locators in Selenium

Locators are used to identify web elements on a webpage.

Assume this HTML:

```html
<input id="username"
       name="user"
       class="login-box"
       type="text">

<a href="https://example.com">Login Page</a>
```

### 1. ID

Locates an element using its ID.

```java
driver.findElement(By.id("username"));
```

### 2. Name

Locates an element using its name attribute.

```java
driver.findElement(By.name("user"));
```

### 3. Class Name

Locates an element using its class attribute.

```java
driver.findElement(By.className("login-box"));
```

### 4. Link Text

Locates a hyperlink using its complete visible text.

```java
driver.findElement(By.linkText("Login Page"));
```

### 5. Partial Link Text

Locates a hyperlink using a portion of its visible text.

```java
driver.findElement(By.partialLinkText("Login"));
```

### 6. CSS Selector

**Tag + ID**

```java
driver.findElement(By.cssSelector("input#username"));
```

**Tag + Class**

```java
driver.findElement(By.cssSelector("input.login-box"));
```

**Tag + Attribute**

```java
driver.findElement(By.cssSelector("input[name='user']"));
```

**Tag + Class + Attribute**

```java
driver.findElement(
    By.cssSelector("input.login-box[type='text']")
);
```

### 7. XPath

Used to locate elements using XML/HTML structure and attributes.

**Using attribute:**

```java
driver.findElement(By.xpath("//input[@id='username']"));
```

**Using text:**

```java
driver.findElement(By.xpath("//a[text()='Login Page']"));
```

**Using contains:**

```java
driver.findElement(
    By.xpath("//input[contains(@class,'login')]")
);
```

### 8. Tag Name

Locates elements using their HTML tag.

```java
driver.findElement(By.tagName("input"));
```

---

## 4. WebDriver Methods

| Method | Purpose | Example |
| --- | --- | --- |
| `get()` | Opens a webpage | `driver.get("https://google.com");` |
| `navigate()` | Navigates forward, backward or refreshes | `driver.navigate().back();` |
| `getTitle()` | Returns webpage title | `driver.getTitle();` |
| `getCurrentUrl()` | Returns current URL | `driver.getCurrentUrl();` |
| `getPageSource()` | Returns HTML source of webpage | `driver.getPageSource();` |
| `findElement()` | Locates a single element | `driver.findElement(By.id("name"));` |
| `findElements()` | Locates multiple elements and returns a List | `driver.findElements(By.tagName("a"));` |
| `getWindowHandles()` | Returns IDs of all open browser windows | `driver.getWindowHandles();` |
| `close()` | Closes the current browser window | `driver.close();` |
| `quit()` | Closes all browser windows and ends WebDriver session | `driver.quit();` |

### Navigate methods

```java
driver.navigate().to("https://google.com");

driver.navigate().back();

driver.navigate().forward();

driver.navigate().refresh();
```

**Difference between close() and quit():**

- `close()` - Closes only the current browser window.
- `quit()` - Closes all browser windows and terminates the WebDriver session.

---

## 5. Interacting with Textbox

Assume a textbox:

```html
<input id="username" type="text">
```

**1. Enter text - sendKeys()**

```java
driver.findElement(By.id("username"))
      .sendKeys("Sai");
```

**2. Clear textbox - clear()**

```java
driver.findElement(By.id("username"))
      .clear();
```

**3. Retrieve entered text - getAttribute()**

```java
String value = driver.findElement(By.id("username"))
                     .getAttribute("value");
```

**4. Check whether enabled - isEnabled()**

```java
boolean status = driver.findElement(By.id("username"))
                       .isEnabled();
```

**5. Check visibility - isDisplayed()**

```java
boolean status = driver.findElement(By.id("username"))
                       .isDisplayed();
```

---

## 6. Interacting with Buttons

Assume:

```html
<button id="submit">Submit</button>
```

**1. Click button**

```java
driver.findElement(By.id("submit")).click();
```

**2. Get button text**

```java
String text = driver.findElement(By.id("submit"))
                    .getText();
```

**3. Check whether button is enabled**

```java
boolean status = driver.findElement(By.id("submit"))
                       .isEnabled();
```

**4. Check whether button is displayed**

```java
boolean status = driver.findElement(By.id("submit"))
                       .isDisplayed();
```

---

## 7. Assertions in TestNG

Assertions are used to verify whether the actual result matches the expected result.

There are two types:

1. Hard Assertion
2. Soft Assertion

### A. Hard Assertion

- Uses `Assert` class.
- When an assertion fails, execution of the current test method stops immediately.
- Remaining statements in that test method are not executed.
- TestNG marks the test as failed.

**Syntax:**

```java
import org.testng.Assert;
```

| Assertion | Purpose | Example |
| --- | --- | --- |
| `assertTrue()` | Checks whether condition is true | `Assert.assertTrue(status);` |
| `assertFalse()` | Checks whether condition is false | `Assert.assertFalse(status);` |
| `assertNull()` | Checks whether value is null | `Assert.assertNull(value);` |
| `assertNotNull()` | Checks whether value is not null | `Assert.assertNotNull(value);` |
| `assertEquals()` | Checks whether actual equals expected | `Assert.assertEquals(actual, expected);` |

**Example:**

```java
@Test
public void testLogin() {

    String actual = "Dashboard";

    Assert.assertEquals(actual, "Dashboard");

    System.out.println("Test Passed");

}
```

If the assertion fails, `Test Passed` will not be printed.

### B. Soft Assertion

- Uses `SoftAssert` class.
- When an assertion fails, execution continues.
- All assertion failures are collected.
- `assertAll()` must be called at the end to report failures.
- If `assertAll()` is not called, collected failures will not cause the test to fail.

**Syntax:**

```java
import org.testng.asserts.SoftAssert;
```

**Example:**

```java
@Test
public void testLogin() {

    SoftAssert sa = new SoftAssert();

    sa.assertEquals("Home", "Dashboard");

    System.out.println("First assertion completed");

    sa.assertTrue(true);

    System.out.println("Second assertion completed");

    sa.assertAll();

}
```

**Execution:**

1. First assertion fails.
2. Execution continues.
3. Prints `First assertion completed`.
4. Second assertion passes.
5. Prints `Second assertion completed`.
6. At `assertAll()`, TestNG reports the collected failure and marks the test as failed.

### Hard vs Soft Assertion

| Hard Assertion | Soft Assertion |
| --- | --- |
| Uses `Assert` | Uses `SoftAssert` |
| Stops execution on failure | Continues execution on failure |
| Reports failure immediately | Reports collected failures at `assertAll()` |
| Suitable for critical validations | Suitable for multiple independent validations |
| No `assertAll()` required | `assertAll()` is mandatory |

**When to use:**

- **Hard Assertion:** When the next steps depend on the current validation. Example: Verify successful login before proceeding.
- **Soft Assertion:** When you want to validate multiple independent UI elements, such as page title, logo, heading and footer, even if one fails.

---

## Quick Revision

| Topic | Remember |
| --- | --- |
| Selenium | Open-source browser automation tool |
| TestNG | Testing framework |
| `@BeforeMethod` | Before every test |
| `@AfterMethod` | After every test |
| `By.id()` | Locate using ID |
| `By.name()` | Locate using name |
| `By.xpath()` | Locate using XPath |
| `By.cssSelector()` | Locate using CSS |
| `findElement()` | Single element |
| `findElements()` | Multiple elements |
| `sendKeys()` | Enter text |
| `clear()` | Clear textbox |
| `click()` | Click element |
| `getText()` | Get visible text |
| `getAttribute()` | Get attribute value |
| `close()` | Close current window |
| `quit()` | Close all windows |
| Hard Assert | Stops on failure |
| Soft Assert | Continues until `assertAll()` |

### ChatGPT

# TestNG Annotations - Internal Working and Execution Flow

TestNG annotations control **when a particular method executes during the test lifecycle**. TestNG internally identifies these annotations, creates an execution sequence and invokes the methods according to their scope.

Let's understand what happens at each stage.

## 1. Internal execution flow

Imagine you have a TestNG test class containing two test methods.

```java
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
public void test1() {
    System.out.println("Test 1");
}

@Test
public void test2() {
    System.out.println("Test 2");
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
```

## 2. What happens internally at each step?

1. **@BeforeSuite**  
Example: Establish database connection or initialize a common reporting resource.
  - TestNG starts executing the entire test suite.
  - It identifies the suite-level configuration method.
  - Executes it before any tests in that suite.
  - Typically used for initializing common resources.
2. **@BeforeTest**  
Example: Configure browser settings for a particular test group.
  - TestNG moves to the `<test>` section defined in `testng.xml`.
  - Executes the method before test classes belonging to that XML `<test>` section.
  - Used for test-level setup.
3. **@BeforeClass**  
Example: Launch the browser and initialize WebDriver.
  - TestNG identifies the class that contains test methods.
  - Executes this method once before the first test method in that class.
  - The class-level setup is completed.
4. **@BeforeMethod**  
Example: Navigate to the login page before each test.
  - TestNG identifies the next `@Test` method to execute.
  - Executes this method immediately before that test method.
  - Runs again before every test method.
5. **@Test**  
Example: Enter username, password and click Login.
  - TestNG invokes the actual test method.
  - Selenium commands execute inside the method.
  - Assertions verify expected and actual results.
  - TestNG records whether the test passed, failed or was skipped.
6. **@AfterMethod**  
Example: Clear test data or capture a failure screenshot.
  - Executes immediately after each test method.
  - Runs even if the test fails, provided execution reaches the configuration cleanup phase.
  - Used to clean up resources associated with that test.
7. **@AfterClass**  
Example: Close the browser session.
  - Executes once after all test methods in that class finish.
  - Used for class-level cleanup.
8. **@AfterTest**  
Example: Release test-level resources.
  - Executes after all classes belonging to that XML `<test>` section finish.
  - Used for test-level cleanup.
9. **@AfterSuite**  
Example: Close database connections and finalize reports.
  - Executes after all tests in the entire suite finish.
  - Used for final cleanup.

## 3. Actual execution output

For two `@Test` methods, the output will be:

```text
Before Suite
Before Test
Before Class

Before Method
Test 1
After Method

Before Method
Test 2
After Method

After Class
After Test
After Suite
```

Notice:

- Suite executes once.
- XML Test executes once.
- Class executes once.
- BeforeMethod and AfterMethod execute twice because there are two test methods.

## 4. Visualize the execution lifecycle

**TestNG starts**

Reads testng.xml and discovers test configuration

**@BeforeSuite**

**@BeforeTest**

**@BeforeClass**

**Test Method 1**

BeforeMethod

`@Test test1()`

AfterMethod

---

**Test Method 2**

BeforeMethod

`@Test test2()`

AfterMethod

**@AfterClass**

**@AfterTest**

**@AfterSuite**

**TestNG execution completed**

Results and reports are finalized

## 5. Important internal concepts

| Concept | What happens |
| --- | --- |
| Annotation discovery | TestNG identifies methods marked with annotations using reflection. |
| Configuration execution | TestNG invokes setup and teardown methods at the appropriate lifecycle stage. |
| Test execution | TestNG invokes `@Test` methods. |
| Result tracking | TestNG records pass, fail and skip statuses. |
| Reporting | TestNG generates execution reports after the run. |

**Important interview points:**

1. `@BeforeMethod` runs before every test method, not once per class.
2. `@BeforeClass` runs only once per class.
3. `@BeforeTest` refers to the XML `<test>` section, not an individual `@Test` method.
4. If a `@BeforeMethod` fails, the corresponding test is generally skipped.
5. Teardown methods are used to release resources.
6. TestNG controls the lifecycle; Selenium WebDriver performs the actual browser operations.

**Remember this simple logic:**

- `Suite` → Entire test suite.
- `Test` → XML test section.
- `Class` → Test class.
- `Method` → Every individual test method.

This hierarchy is the key to understanding TestNG annotations.

### ChatGPT

# TestNG - Parameters, DataProvider, @Test Attributes and Groups

- 

The main confusion in TestNG usually comes from understanding **who supplies the values, when TestNG supplies them, and how TestNG decides which test methods to execute.**

We will use only two Selenium configuration values throughout:

- `browser` → Chrome / Firefox
- `url` → Google / Amazon

No driver initialization code is needed here.

---

# 1. @Parameters - Passing values from testng.xml

`@Parameters` is used to pass values from `testng.xml` into Java methods.

Think of it this way:

- `testng.xml` stores the values.
- `@Parameters` tells TestNG which XML parameter names are required.
- Java method arguments receive those values.

### Example 1: Passing browser and URL

**testng.xml**

```xml
<suite name="Suite">

    <test name="ChromeTest">

        <parameter name="browser" value="chrome"/>
        <parameter name="url" value="https://google.com"/>

        <classes>
            <class name="tests.LoginTest"/>
        </classes>

    </test>

</suite>
```

**Java class**

```java
@Parameters({"browser", "url"})
@BeforeClass
public void setup(String browser, String url) {

    System.out.println(browser);
    System.out.println(url);

}
```

### What happens internally?

**testng.xml**

`browser = chrome`

`url = https://google.com`

TestNG reads XML parameters

**@Parameters()**

TestNG matches parameter names.

Injects values in declared order

**Java method**

`browser = "chrome"`

`url = "https://google.com"`

**Important:** TestNG matches XML parameter names with names in `@Parameters`, then maps their values to Java method arguments by position.

For example:

```java
@Parameters({"url", "browser"})
public void setup(String site, String browserName) {
}
```

Even though the XML lists `browser` first, TestNG uses the order in `@Parameters`.

Result:

- `site` receives the URL.
- `browserName` receives the browser.

The Java argument names do not need to match the XML parameter names.

---

# 2. Multiple classes and multiple parameters in testng.xml

This is an important scenario for practical exams.

Suppose you have two classes:

- `LoginTest`
- `SearchTest`

You want both classes to use Chrome and Google.

**testng.xml**

```xml
<suite name="Suite">

    <test name="RegressionTest">

        <parameter name="browser" value="chrome"/>
        <parameter name="url" value="https://google.com"/>

        <classes>

            <class name="tests.LoginTest"/>

            <class name="tests.SearchTest"/>

        </classes>

    </test>

</suite>
```

**LoginTest.java**

```java
@Parameters({"browser", "url"})
@BeforeClass
public void setup(String browser, String url) {
    System.out.println("Login: " + browser);
    System.out.println("URL: " + url);
}
```

**SearchTest.java**

```java
@Parameters({"browser", "url"})
@BeforeClass
public void setup(String browser, String url) {
    System.out.println("Search: " + browser);
    System.out.println("URL: " + url);
}
```

### What happens in the backend?

1. TestNG reads the suite.
2. It finds the XML `<test>` section.
3. It identifies two classes.
4. It creates the required test class instances.
5. It resolves the XML parameters for each class.
6. It invokes each class's `@BeforeClass` with the resolved values.
7. Both classes receive Chrome and Google.

Expected output:

```text
Login: chrome
URL: https://google.com

Search: chrome
URL: https://google.com
```

**Important:** XML `<test>` does not mean one Java `@Test` method. It is a container that can contain multiple Java classes.

## 3. Multiple XML test sections - Different browsers

What if you want the same classes to run in different browsers?

```xml
<suite name="Suite">

    <test name="ChromeExecution">

        <parameter name="browser" value="chrome"/>
        <parameter name="url" value="https://google.com"/>

        <classes>
            <class name="tests.LoginTest"/>
        </classes>

    </test>

    <test name="FirefoxExecution">

        <parameter name="browser" value="firefox"/>
        <parameter name="url" value="https://amazon.com"/>

        <classes>
            <class name="tests.LoginTest"/>
        </classes>

    </test>

</suite>
```

**What happens?**

TestNG sees two XML `<test>` sections.

| XML test | Browser | URL |
| --- | --- | --- |
| ChromeExecution | chrome | Google |
| FirefoxExecution | firefox | Amazon |

The same Java class is included twice.

Its configuration receives the values belonging to the respective XML `<test>` section.

Conceptually:

```text
ChromeExecution
    LoginTest
        browser = chrome
        url = Google

FirefoxExecution
    LoginTest
        browser = firefox
        url = Amazon
```

This is useful for cross-browser testing.

---

# 4. @Optional - Default parameter values

What happens if a parameter is missing in `testng.xml`?

Normally, TestNG reports a missing parameter error.

To avoid this, use `@Optional`.

```java
@Parameters({"browser", "url"})
@BeforeClass
public void setup(
    @Optional("chrome") String browser,
    @Optional("https://google.com") String url) {

    System.out.println(browser);
    System.out.println(url);
}
```

### Case 1: Both values are present

XML:

```xml
<parameter name="browser" value="firefox"/>
<parameter name="url" value="https://amazon.com"/>
```

Output:

```text
firefox
https://amazon.com
```

### Case 2: Only browser is present

XML:

```xml
<parameter name="browser" value="firefox"/>
```

Output:

```text
firefox
https://google.com
```

### Case 3: Both are missing

Output:

```text
chrome
https://google.com
```

### Internal working

TestNG performs parameter resolution:

1. Looks for the requested XML parameter.
2. If found, uses its value.
3. If not found, checks whether `@Optional` supplies a default.
4. If no default exists, reports a missing parameter error.

**Remember:** `@Optional` is a fallback value, not a way to override an XML value.

---

# 5. Parameter precedence - Important edge case

TestNG supports parameters at multiple XML levels.

From lowest to highest priority:

**Suite level**

`browser = chrome`

**Test level**

`browser = firefox`

**Class level**

`browser = edge`

**Methods level**

`browser = chrome`

**Final value: chrome**

If the same parameter name is defined at multiple levels, the more specific scope wins.

The precedence is:

`Suite → Test → Class → Methods`

The method-level parameter wins if all four define the same name.

---

---

# 6. @DataProvider - Supplying multiple test data

This is different from `@Parameters`.

**@Parameters:** Values come from `testng.xml`.

**@DataProvider:** Values come from a Java method.

Suppose you want to test your website with multiple browser and URL combinations.

### Example

```java
@DataProvider(name = "browserData")
public Object[][] getData() {

    return new Object[][] {

        {"chrome", "https://google.com"},

        {"firefox", "https://amazon.com"},

        {"edge", "https://google.com"}

    };
}
```

Test method:

```java
@Test(dataProvider = "browserData")
public void testBrowser(String browser, String url) {

    System.out.println(browser);
    System.out.println(url);

}
```

### What does Object$$$$ actually mean?

This is the most important part.

```java
return new Object[][] {

    {"chrome", "https://google.com"},

    {"firefox", "https://amazon.com"},

    {"edge", "https://google.com"}

};
```

Think of it as a table:

| Row | Column 1: browser | Column 2: url |
| --- | --- | --- |
| 0 | chrome | google.com |
| 1 | firefox | amazon.com |
| 2 | edge | google.com |

- Each inner `Object[]` represents one test execution.
- Each element inside the inner array represents one method argument.

### Internal execution

TestNG does the following:

1. Finds `@Test(dataProvider = "browserData")`.
2. Searches for a DataProvider with the name `browserData`.
3. Executes the DataProvider method.
4. Receives the `Object[][]` result.
5. Reads the first row.
6. Passes its first value to `browser` and second value to `url`.
7. Executes the test method.
8. Reads the second row and executes again.
9. Repeats until all rows are consumed.

**How TestNG maps DataProvider values**

**DataProvider returns Object$$$$**

3 rows × 2 values

Expected output:

```text
chrome
https://google.com

firefox
https://amazon.com

edge
https://google.com
```

**Important:** Three rows mean three test invocations, not three different test methods.

Official documentation: TestNG DataProvider documentation.

## 7. Difference between @Parameters and @DataProvider

| @Parameters | @DataProvider |
| --- | --- |
| Values come from XML | Values come from Java method |
| Uses `@Parameters` | Uses `@DataProvider` |
| Generally supplies configuration values | Supplies multiple test-data combinations |
| One resolved parameter set per invocation | Multiple rows produce multiple invocations |
| Can use `@Optional` | Does not use `@Optional` for row values |

### Can we use both together?

Yes, but remember that they serve different purposes.

For example:

```java
@Parameters("url")
@Test(dataProvider = "browserData")
public void testBrowser(String url, String browser) {
}
```

Here you are mixing two parameter mechanisms. Avoid this arrangement for basic practice because DataProvider supplies the test method's data arguments, while XML parameters are resolved separately. For a clean example, keep XML configuration in `@BeforeClass` and DataProvider inputs in `@Test`.

---

# 8. DataProvider - Important edge cases

### Case 1: Different number of values and arguments

DataProvider:

```java
@DataProvider(name = "dp")
public Object[][] getData() {
    return new Object[][] {
        {"chrome", "https://google.com"}
    };
}
```

Test:

```java
@Test(dataProvider = "dp")
public void test(String browser, String url) {
}
```

(Correct) Two values for two arguments.

But:

```java
@Test(dataProvider = "dp")
public void test(String browser, String url, int count) {
}
```

(Error) The row has only two values, but the method expects three.

### Case 2: Wrong data type

```java
@DataProvider(name = "dp")
public Object[][] getData() {
    return new Object[][] {
        {"chrome", 100}
    };
}
```

```java
@Test(dataProvider = "dp")
public void test(String browser, String url) {
}
```

The second argument is an integer, but the method expects a String. This causes a parameter conversion/type error.

### Case 3: Empty DataProvider

```java
@DataProvider(name = "dp")
public Object[][] getData() {
    return new Object[][] {};
}
```

There are no rows, so no test invocation is generated from this provider. Do not assume the test passed; check the report and execution results.

### Case 4: Parallel DataProvider

```java
@DataProvider(name = "dp", parallel = true)
public Object[][] getData() {
    return new Object[][] {
        {"chrome", "https://google.com"},
        {"firefox", "https://amazon.com"},
        {"edge", "https://google.com"}
    };
}
```

- `parallel = true` allows the generated invocations to execute concurrently.
- The order of execution and output is not guaranteed.
- Each parallel invocation should have its own independent WebDriver instance.

### Case 5: DataProvider in another class

```java
public class TestData {

    @DataProvider(name = "browserData")
    public static Object[][] getData() {

        return new Object[][] {
            {"chrome", "https://google.com"},
            {"firefox", "https://amazon.com"}
        };
    }
}
```

Use it in another class:

```java
@Test(
    dataProvider = "browserData",
    dataProviderClass = TestData.class
)
public void testBrowser(String browser, String url) {
}
```

**Why static?**

When using `dataProviderClass`, TestNG expects the external DataProvider method to be static.

---

# 9. @Test annotation attributes

The `@Test` annotation has several attributes that control test execution.

## A. priority

Controls the execution order of test methods.

```java
@Test(priority = 1)
public void login() {}

@Test(priority = 2)
public void search() {}

@Test(priority = 3)
public void logout() {}
```

Execution:

```text
login
search
logout
```

**Rules:**

- Lower priority executes first.
- Default priority is `0`.
- Negative priority is allowed.
- Same priority: TestNG uses its method ordering rules; do not rely on a particular order.
- Priority does not guarantee execution before a dependent method if dependency rules require a different order.

Example:

```java
@Test(priority = -1)
public void testA() {}

@Test(priority = 0)
public void testB() {}
```

`testA` executes before `testB`.

## B. enabled

Controls whether a test method should execute.

```java
@Test(enabled = true)
public void login() {}
```

Executes normally.

```java
@Test(enabled = false)
public void logout() {}
```

TestNG does not execute this test method.

**Default:** `true`.

Use it when you temporarily want to disable a test without deleting its code.

## C. dependsOnMethods

Specifies that one test method depends on another test method.

Example:

```java
@Test
public void login() {
    System.out.println("Login");
}

@Test(dependsOnMethods = {"login"})
public void search() {
    System.out.println("Search");
}

@Test(dependsOnMethods = {"search"})
public void logout() {
    System.out.println("Logout");
}
```

Execution:

```text
Login
Search
Logout
```

### Internal working

TestNG identifies the dependency relationships and constructs an execution order.

Even if `logout` has a higher priority than `login`, its dependency requirements must be satisfied first.

### Important edge cases

**1. Dependency test passes**

```text
login  → PASS
search → EXECUTED
```

**2. Dependency test fails**

```text
login  → FAIL
search → SKIPPED
```

By default, a dependent method is skipped if its prerequisite fails.

**3. Multiple dependencies**

```java
@Test
public void login() {}

@Test
public void openHome() {}

@Test(dependsOnMethods = {"login", "openHome"})
public void search() {}
```

Both prerequisite methods must succeed.

**4. alwaysRun = true**

```java
@Test(dependsOnMethods = "login", alwaysRun = true)
public void search() {}
```

Allows the dependent test to run even if its dependency failed or was skipped.

Use this carefully: the method may still fail if it needs a successful login.

**5. Missing dependency**

```java
@Test(dependsOnMethods = "invalidMethod")
public void search() {}
```

TestNG reports a configuration/dependency error because the required method cannot be resolved.

**Remember:** `dependsOnMethods` creates a dependency, not merely a preference for execution order.

## D. dataProvider

Connects a test method with a DataProvider.

```java
@Test(dataProvider = "browserData")
public void test(String browser, String url) {}
```

TestNG searches for the DataProvider named `browserData`.

## E. groups

Assigns a test method to one or more groups.

```java
@Test(groups = {"smoke"})
public void login() {}

@Test(groups = {"regression"})
public void search() {}

@Test(groups = {"smoke", "regression"})
public void checkout() {}
```

A method can belong to multiple groups.

## F. description

Provides a description for a test.

```java
@Test(description = "Verify login functionality")
public void login() {}
```

Useful in reports and test documentation.

## G. invocationCount

Specifies how many times a test method should execute.

```java
@Test(invocationCount = 3)
public void login() {}
```

Executes three times.

## H. timeOut

Specifies the maximum execution time in milliseconds.

```java
@Test(timeOut = 5000)
public void login() {}
```

If the test exceeds the allowed execution time, TestNG marks it as failed.

## I. expectedExceptions

Specifies which exception is expected from a test.

```java
@Test(expectedExceptions = ArithmeticException.class)
public void test() {

    int result = 10 / 0;

}
```

The test passes because the expected exception occurs.

If no exception occurs, or a different exception occurs, the test fails.

## J. dependsOnGroups

Makes a test method depend on one or more groups.

```java
@Test(groups = "login")
public void login() {}

@Test(dependsOnGroups = "login")
public void search() {}
```

The dependent test waits for the required group methods to complete successfully.

---

---

# 10. Groups in TestNG - Complete explanation

This is particularly important because groups can be defined in Java classes and selected through `testng.xml`.

## What are groups?

Groups allow you to categorize test methods based on their purpose.

Suppose you have 10 test methods:

- 3 login-related tests
- 4 checkout-related tests
- 3 search-related tests

You can classify them into:

- Smoke testing
- Regression testing
- Sanity testing

Instead of running all 10 tests, you can execute only the Smoke group.

## A. Creating groups in Java

```java
public class LoginTest {

    @Test(groups = {"smoke"})
    public void login() {}

    @Test(groups = {"regression"})
    public void invalidLogin() {}

    @Test(groups = {"smoke", "regression"})
    public void logout() {}

}
```

Another class:

```java
public class SearchTest {

    @Test(groups = {"smoke"})
    public void search() {}

    @Test(groups = {"regression"})
    public void searchFilters() {}

}
```

Notice:

- `login()` belongs to Smoke.
- `invalidLogin()` belongs to Regression.
- `logout()` belongs to both.
- `search()` belongs to Smoke.
- `searchFilters()` belongs to Regression.

## B. Selecting groups using testng.xml

Suppose you want to execute only Smoke tests.

```xml
<suite name="Suite">

    <test name="SmokeTests">

        <groups>
            <run>
                <include name="smoke"/>
            </run>
        </groups>

        <classes>
            <class name="tests.LoginTest"/>
            <class name="tests.SearchTest"/>
        </classes>

    </test>

</suite>
```

### What happens internally?

1. TestNG reads the XML file.
2. It identifies both Java classes.
3. It discovers the `@Test` methods.
4. It identifies the groups assigned to each method.
5. It reads the XML group selection.
6. It filters the methods.
7. Only methods belonging to the included Smoke group are scheduled for execution.

**Group filtering example**

**All discovered methods**

- LoginTest.login() - Smoke
- LoginTest.invalidLogin() - Regression
- LoginTest.logout() - Smoke, Regression
- SearchTest.search() - Smoke
- SearchTest.searchFilters() - Regression

XML includes only smoke

**Selected methods**

- LoginTest.login()
- LoginTest.logout()
- SearchTest.search()

**Not executed**

- LoginTest.invalidLogin()
- SearchTest.searchFilters()

**Important:** TestNG does not execute the entire class just because one method belongs to the selected group. It filters test methods.

## C. Including and excluding groups

Suppose you want Smoke tests but don't want Regression tests.

```xml
<groups>
    <run>
        <include name="smoke"/>
        <exclude name="regression"/>
    </run>
</groups>
```

Result:

| Method | Smoke? | Regression? | Executes? |
| --- | --- | --- | --- |
| login | Yes | No | Yes |
| invalidLogin | No | Yes | No |
| logout | Yes | Yes | No |
| search | Yes | No | Yes |
| searchFilters | No | Yes | No |

Why is `logout()` excluded?

Because it belongs to both groups, and Regression is excluded.

## D. Same group across multiple classes

Imagine you have:

```text
LoginTest.java
    login()
    logout()

SearchTest.java
    search()
    searchFilters()

PaymentTest.java
    payment()
    refund()
```

You can assign the same group to methods in all three classes.

```java
@Test(groups = "smoke")
public void login() {}

@Test(groups = "smoke")
public void search() {}

@Test(groups = "smoke")
public void payment() {}
```

XML:

```xml
<suite name="Suite">

    <test name="Smoke">

        <groups>
            <run>
                <include name="smoke"/>
            </run>
        </groups>

        <classes>
            <class name="tests.LoginTest"/>
            <class name="tests.SearchTest"/>
            <class name="tests.PaymentTest"/>
        </classes>

    </test>

</suite>
```

TestNG selects Smoke methods across all three classes.

**The group name is not restricted to one Java class.**

## E. Defining groups at class level

You can also put `@Test` on the class.

```java
@Test(groups = {"smoke"})
public class LoginTest {

    public void login() {}

    public void logout() {}

    public void invalidLogin() {}

}
```

Here, the class-level `@Test` applies to the public methods as test methods and assigns them to the Smoke group.

You can override the group assignment for a particular method:

```java
@Test(groups = {"regression"})
public void invalidLogin() {}
```

This method has the explicitly specified Regression group rather than inheriting the class-level Smoke group by default.

For explicit inheritance of class-level groups, TestNG also provides:

```java
@Test(groups = "smoke")
public class LoginTest {

    @Test(inheritGroups = true)
    public void login() {}

}
```

## F. Groups at suite level vs test level

Groups can be configured under either `<suite>` or `<test>`.

**Suite-level group configuration:**

```xml
<suite name="Suite">

    <groups>
        <run>
            <include name="smoke"/>
        </run>
    </groups>

    <test name="Login">
        <classes>
            <class name="tests.LoginTest"/>
        </classes>
    </test>

    <test name="Search">
        <classes>
            <class name="tests.SearchTest"/>
        </classes>
    </test>

</suite>
```

The Smoke group selection applies across the suite's test sections.

**Test-level group configuration:**

```xml
<suite name="Suite">

    <test name="LoginSmoke">

        <groups>
            <run>
                <include name="smoke"/>
            </run>
        </groups>

        <classes>
            <class name="tests.LoginTest"/>
        </classes>

    </test>

    <test name="SearchRegression">

        <groups>
            <run>
                <include name="regression"/>
            </run>
        </groups>

        <classes>
            <class name="tests.SearchTest"/>
        </classes>

    </test>

</suite>
```

Here, each XML `<test>` section has its own group selection.

## G. dependsOnGroups

You can make one group depend on another group.

```java
@Test(groups = "login")
public void login() {}

@Test(groups = "login")
public void validateLogin() {}

@Test(groups = "search", dependsOnGroups = "login")
public void search() {}
```

What happens?

1. TestNG identifies the Login group.
2. It executes its required methods.
3. It checks whether they succeeded.
4. If the dependencies succeed, it executes Search.
5. If a hard dependency fails, the dependent test is skipped.

## H. @BeforeMethod and groups

You can execute setup methods only for particular groups using `onlyForGroups`.

```java
@BeforeMethod(onlyForGroups = "smoke")
public void smokeSetup() {
    System.out.println("Smoke setup");
}
```

```java
@Test(groups = "smoke")
public void login() {}

@Test(groups = "regression")
public void search() {}
```

Output:

```text
Smoke setup
login
```

The setup method runs for Smoke tests, not Regression tests.

---

# 11. Important difference: Priority vs Dependencies vs Groups

These three are often confused in practical examinations.

| Feature | Purpose | Example |
| --- | --- | --- |
| Priority | Controls scheduling order | Login before Search |
| dependsOnMethods | Enforces prerequisite success | Search requires successful Login |
| Groups | Categorizes and selects tests | Execute only Smoke tests |

Consider:

```java
@Test(priority = 1)
public void login() {}

@Test(priority = 2)
public void search() {}

@Test(priority = 3)
public void checkout() {}
```

This controls the order.

Now:

```java
@Test
public void login() {}

@Test(dependsOnMethods = "login")
public void search() {}
```

This establishes a dependency.

Finally:

```java
@Test(groups = "smoke")
public void login() {}

@Test(groups = "regression")
public void search() {}
```

This classifies the methods.

---

# 12. Common practical and interview edge cases

These are the situations you should be able to predict without executing the code.

| Scenario | Expected behaviour |
| --- | --- |
| `priority = -1` and `priority = 1` | Negative priority runs first |
| Two methods have same priority | Don't rely on a specific order |
| `enabled = false` | Test is not executed |
| Dependency method fails | Dependent test is skipped by default |
| Dependency method fails with `alwaysRun = true` | Dependent test can still execute |
| DataProvider has 3 rows | 3 test invocations |
| DataProvider has 2 values but test expects 3 | Parameter mismatch error |
| DataProvider has wrong argument type | Type/conversion error |
| XML parameter missing without Optional | Missing parameter error |
| XML parameter missing with Optional | Default value is used |
| Two XML `<test>` sections | Each has its own parameter scope |
| Same class included in two XML tests | Class can be executed in both contexts |
| Method belongs to two groups | Included if either matching group is selected, unless an exclusion applies |
| Smoke included and Regression excluded | A method belonging to both is excluded |
| `@Test(groups = "smoke")` at class level | Public methods are treated as Smoke tests |
| `@DataProvider(parallel = true)` | Data rows can execute concurrently |
| `@Test(invocationCount = 3)` | Test executes three times |
| `@Test(timeOut = 1000)` | Test has a 1-second timeout |

## 13. Test yourself - Predict the output

**TestNG knowledge check** (/5 answered)

## 14. Final revision - Remember these four mechanisms

| Mechanism | Where values/instructions come from | What TestNG does |
| --- | --- | --- |
| `@Parameters` | testng.xml | Injects configured values |
| `@Optional` | Java annotation | Supplies fallback values |
| `@DataProvider` | Java method returning Object$$$$ | Creates multiple test invocations |
| `@Groups` | Java annotations + XML selection | Filters and organizes test methods |

**Official reference:** TestNG documentation - annotations, parameters, groups and dependencies.

The most important distinction to remember:

- **Parameters = Where should I get my browser and URL configuration?**
- **DataProvider = Which combinations of browser and URL should I test?**
- **Groups = Which category of test should I execute?**
- **Priority = In which order should I schedule tests?**
- **Dependencies = Which test must succeed before another test can execute?**

### ChatGPT

### Selenium WebElement Methods

These methods are called on the `WebElement` returned by `driver.findElement()`.

| Method | Return Type | Explanation |
| --- | --- | --- |
| `clear()` | `void` | Clears the existing text in a textbox. |
| `sendKeys("text")` | `void` | Enters text into a textbox. |
| `click()` | `void` | Clicks an element such as a button, link or checkbox. |
| `isDisplayed()` | `boolean` | Checks whether an element is visible on the webpage. |
| `isEnabled()` | `boolean` | Checks whether an element is enabled for interaction. |
| `getText()` | `String` | Returns the visible text of an element. |
| `getTagName()` | `String` | Returns the HTML tag name of an element, such as `input`, `button` or `a`. |

**Small examples:**

```java
WebElement element = driver.findElement(By.id("username"));

element.clear();

element.sendKeys("Sai");

element.click();

boolean visible = element.isDisplayed();

boolean enabled = element.isEnabled();

String text = element.getText();

String tag = element.getTagName();
```

**Remember:**

- `void` → Does not return a value.
- `boolean` → Returns `true` or `false`.
- `String` → Returns text.

### ChatGPT

# Selenium Synchronization - Crisp Notes

## 1. What is Synchronization?

Synchronization is the process of making Selenium wait until a webpage or web element is ready before performing an operation.

### Why is synchronization required?

When Selenium opens a webpage:

1. Browser starts loading the webpage.
2. HTML elements are loaded into the DOM.
3. JavaScript executes and dynamically loads additional elements.
4. Selenium tries to locate and interact with an element.

**Problem:** Selenium may try to access an element before it is available or visible.

This can cause exceptions:

| Exception | Reason |
| --- | --- |
| `NoSuchElementException` | Element is not found in the DOM when Selenium searches for it. |
| `ElementNotVisibleException` | Element exists but is not visible for interaction. |

Synchronization ensures Selenium waits for the required condition instead of accessing elements too early.

## 2. Implicit Wait

Implicit wait tells Selenium to wait for a specified maximum time while locating an element.

**Syntax:**

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));
```

### Internal working

1. Selenium receives a request to locate an element.
2. It searches for the element in the DOM.
3. If the element is found immediately, it returns the element.
4. If not found, Selenium keeps polling the DOM.
5. It continues until the element is found or 10 seconds expire.
6. If the element is still not found, `NoSuchElementException` occurs.

**Important:** It does not always wait for 10 seconds. It stops as soon as the element is found.

Example:

- Element loads in 2 seconds → Selenium proceeds after 2 seconds.
- Element loads in 7 seconds → Selenium proceeds after 7 seconds.
- Element never loads → Waits up to 10 seconds, then throws exception.

## 3. Explicit Wait

Explicit wait tells Selenium to wait until a particular condition is satisfied for a particular element.

**Syntax:**

```java
WebDriverWait wait = new WebDriverWait(
    driver, Duration.ofSeconds(10)
);

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

### Internal working

1. Selenium starts checking the specified condition.
2. It searches for the element using the given locator.
3. It checks whether the element is visible.
4. If the condition is false, Selenium waits and checks again.
5. Once the element becomes visible, execution proceeds.
6. If the condition is not satisfied within 10 seconds, `TimeoutException` occurs.

**Important:** `visibilityOfElementLocated()` checks two things:

- Element exists in the DOM.
- Element is visible on the webpage.

Example:

- Element becomes visible in 3 seconds → Proceeds after 3 seconds.
- Element becomes visible in 8 seconds → Proceeds after 8 seconds.
- Element never becomes visible → `TimeoutException` after 10 seconds.

## 4. Thread.sleep()

`Thread.sleep()` pauses Java program execution for a fixed amount of time.

**Syntax:**

```java
Thread.sleep(5000);
```

### Internal working

1. Java thread executing the test is paused.
2. It does not check whether the element is loaded.
3. It simply waits for 5 seconds.
4. After 5 seconds, execution resumes.
5. Selenium attempts to locate or interact with the element.

Example:

- Element loads in 2 seconds → Selenium still waits 5 seconds.
- Element loads in 4 seconds → Selenium still waits 5 seconds.
- Element loads in 7 seconds → Selenium proceeds after 5 seconds and may throw an exception.

`Thread.sleep()` throws `InterruptedException`, so it must be handled or declared.

## 5. Difference Between Implicit, Explicit and Thread.sleep()

| Feature | Implicit Wait | Explicit Wait | Thread.sleep() |
| --- | --- | --- | --- |
| Type | Dynamic wait | Condition-based wait | Fixed wait |
| Waiting condition | Element presence in DOM | Specified condition | No condition |
| Maximum time | Specified duration | Specified duration | Fixed duration |
| Checks repeatedly? | Yes | Yes | No |
| Proceeds when | Element is found | Condition is satisfied | Time expires |
| Exception | `NoSuchElementException` | `TimeoutException` | `InterruptedException` |
| Scope | All element location calls | Specific element/condition | Current Java thread |
| Recommended | For general element lookup | For specific conditions | Avoid where possible |

## 6. Important exam points

| Question | Answer |
| --- | --- |
| Which wait checks whether an element exists? | Implicit wait |
| Which wait checks visibility? | Explicit wait |
| Which wait waits for a fixed time? | Thread.sleep() |
| Which wait checks conditions repeatedly? | Implicit and explicit |
| Does implicit wait always wait the full duration? | No |
| Does explicit wait always wait the full duration? | No |
| What happens when implicit wait expires? | NoSuchElementException |
| What happens when explicit wait expires? | TimeoutException |
| Does Thread.sleep() check element availability? | No |
| Which is preferred for dynamic elements? | Explicit wait |

**Remember these three statements:**

- Implicit Wait → Wait until the element is found.
- Explicit Wait → Wait until the specified condition is satisfied.
- Thread.sleep() → Wait for the specified time, irrespective of element status.

**One caution:** Avoid mixing implicit and explicit waits because their combined timeout behaviour can become unpredictable.

### ChatGPT

# Selenium - WebElement Interactions

## 1. Radio Button Interaction

**HTML:**

```html
<form>

![](chatgpt-widget:738e8440-225e-48a6-9cea-3322a0e7dae0/0)

    <label for="female">Female</label>
</form>
```

**Selenium - Select radio button:**

```java
WebElement male = driver.findElement(By.id("male"));
male.click();
```

Select Female:

```java
driver.findElement(By.id("female")).click();
```

---

## 2. Checkbox Interaction

**HTML:**

```html
<form>
    <input type="checkbox" id="java" name="skill">

![](chatgpt-widget:738e8440-225e-48a6-9cea-3322a0e7dae0/1)

</form>
```

**Selenium - Select checkboxes:**

```java
driver.findElement(By.id("java")).click();

driver.findElement(By.id("python")).click();

driver.findElement(By.id("selenium")).click();
```

---

## 3. Dropdown List Interaction

**HTML:**

```html
<select id="city">

![](chatgpt-widget:738e8440-225e-48a6-9cea-3322a0e7dae0/2)

</select>
```

**Selenium - Select dropdown:**

```java
WebElement dropdown = driver.findElement(By.id("city"));

Select select = new Select(dropdown);
```

Select by visible text:

```java
select.selectByVisibleText("Chennai");
```

Select by value:

```java
select.selectByValue("bangalore");
```

Select by index (starts from 0):

```java
select.selectByIndex(2);
```

Import:

```java
import org.openqa.selenium.support.ui.Select;
```

---

# 4. Web Table Interaction

### HTML Table

```html
<table id="employeeTable" border="1">

    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Department</th>
    </tr>

    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>IT</td>
    </tr>

    <tr>
        <td>102</td>
        <td>Priya</td>
        <td>HR</td>
    </tr>

    <tr>
        <td>103</td>
        <td>Rahul</td>
        <td>Finance</td>
    </tr>

</table>
```

### Selenium - Table Iteration

**Step 1: Locate table**

```java
WebElement table = driver.findElement(By.id("employeeTable"));
```

**Step 2: Find all rows**

```java
List<WebElement> rows = table.findElements(By.tagName("tr"));
```

**Step 3: Iterate through rows**

```java
for(WebElement row : rows) {
```

**Step 4: Find header columns**

```java
    List<WebElement> cols = row.findElements(By.tagName("th"));
```

**Step 5: If no headers, find data columns**

```java
    if(cols.isEmpty()) {
        cols = row.findElements(By.tagName("td"));
    }
```

**Step 6: Iterate through columns and print**

```java
    for(WebElement col : cols) {
        System.out.print(col.getText() + "\t");
    }

    System.out.println();
}
```

### Complete table iteration snippet

```java
WebElement table = driver.findElement(By.id("employeeTable"));

List<WebElement> rows = table.findElements(By.tagName("tr"));

for(WebElement row : rows) {

    List<WebElement> cols = row.findElements(By.tagName("th"));

    if(cols.isEmpty()) {
        cols = row.findElements(By.tagName("td"));
    }

    for(WebElement col : cols) {
        System.out.print(col.getText() + "\t");
    }

    System.out.println();
}
```

**Output:**

```text
ID      Name      Department
101     Arun      IT
102     Priya     HR
103     Rahul     Finance
```

Remember:

- `tr` → Table row.
- `th` → Table heading.
- `td` → Table data.
- `getText()` → Retrieves cell content.
- `findElements()` → Returns a list of matching elements.

---

# 5. Frames Interaction

Frames allow a webpage to display multiple HTML documents inside one browser window.

Selenium cannot directly access elements inside a frame from the main webpage. First, you must switch to that frame.

## A. Master HTML page

**master.html**

```html
<html>
<head>
    <title>Master Page</title>
</head>

<body>

    <h1>Master Page</h1>

    <iframe src="left.html" name="left"></iframe>

    <iframe src="center.html" name="center"></iframe>

    <iframe src="right.html" name="right"></iframe>

</body>
</html>
```

### Individual frame HTML pages

**left.html**

```html
<html>
<body>
    <h1>Left Frame</h1>
</body>
</html>
```

**center.html**

```html
<html>
<body>
    <h1>Center Frame</h1>
</body>
</html>
```

**right.html**

```html
<html>
<body>
    <h1>Right Frame</h1>
</body>
</html>
```

## B. Access frames using name

```java
driver.get("file:///path/master.html");
```

**Access Left Frame:**

```java
driver.switchTo().frame("left");

String text = driver.findElement(By.tagName("h1")).getText();

System.out.println(text);
```

**Access Center Frame:**

```java
driver.switchTo().defaultContent();

driver.switchTo().frame("center");

String text = driver.findElement(By.tagName("h1")).getText();

System.out.println(text);
```

**Access Right Frame:**

```java
driver.switchTo().defaultContent();

driver.switchTo().frame("right");

String text = driver.findElement(By.tagName("h1")).getText();

System.out.println(text);
```

## C. Access frames using index

Frame index starts from `0`.

| Frame | Index |
| --- | --- |
| Left | 0 |
| Center | 1 |
| Right | 2 |

**Left Frame:**

```java
driver.switchTo().frame(0);

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

**Center Frame:**

```java
driver.switchTo().defaultContent();

driver.switchTo().frame(1);

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

**Right Frame:**

```java
driver.switchTo().defaultContent();

driver.switchTo().frame(2);

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

## D. parentFrame() vs defaultContent()

This is important when switching between frames.

**parentFrame():** Moves from the current frame to its immediate parent frame.

**defaultContent():** Moves directly to the main webpage, outside all frames.

For the above master page, all three frames are siblings. Therefore, `parentFrame()` from Right returns to the master page.

Example:

```java
// Enter Right Frame
driver.switchTo().frame("right");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);

// Return to Master Page
driver.switchTo().parentFrame();

// Enter Center Frame
driver.switchTo().frame("center");

System.out.println(
    driver.findElement(By.tagName("h1")).getText()
);
```

**Output:**

```text
Right Frame
Center Frame
```

### Quick revision

| Method | Purpose |
| --- | --- |
| `switchTo().frame(0)` | Switch using frame index |
| `switchTo().frame("right")` | Switch using frame name |
| `switchTo().frame(element)` | Switch using frame WebElement |
| `switchTo().parentFrame()` | Move to immediate parent frame |
| `switchTo().defaultContent()` | Return to main webpage |

**Important:** `parentFrame()` does not switch directly from one sibling frame to another. First return to their common parent, then enter the required frame.

### ChatGPT

## JavaScriptExecutor - Scrolling in Selenium

`JavascriptExecutor` is used to execute JavaScript code directly in the browser.

**Syntax:**

```java
JavascriptExecutor js = (JavascriptExecutor) driver;
```

### 1. Scroll down by 500 pixels

```java
js.executeScript("window.scrollBy(0, 500)");
```

### 2. Scroll up by 500 pixels

```java
js.executeScript("window.scrollBy(0, -500)");
```

### 3. Scroll to the bottom of the page

```java
js.executeScript("window.scrollTo(0, document.body.scrollHeight)");
```

### 4. Scroll to the top of the page

```java
js.executeScript("window.scrollTo(0, 0)");
```

### 5. Scroll to a specific element using `scrollIntoView()`

```java
WebElement element = driver.findElement(By.id("submit"));

js.executeScript("arguments[0].scrollIntoView()", element);
```

### 6. Scroll to a specific element and align it to the top

```java
js.executeScript(
    "arguments[0].scrollIntoView(true)", element
);
```

### 7. Scroll to a specific element and align it to the centre

```java
js.executeScript(
    "arguments[0].scrollIntoView({block: 'center'})", element
);
```

### Quick revision

| JavaScript | Purpose |
| --- | --- |
| `window.scrollBy(0, 500)` | Scroll down 500 px |
| `window.scrollBy(0, -500)` | Scroll up 500 px |
| `window.scrollTo(0, 0)` | Scroll to top |
| `window.scrollTo(0, document.body.scrollHeight)` | Scroll to bottom |
| `arguments[0].scrollIntoView()` | Scroll to target element |
| `arguments[0].scrollIntoView(true)` | Target element aligned to top |
| `arguments[0].scrollIntoView({block:'center'})` | Target element aligned to centre |

**Important:** `scrollBy()` moves relative to the current scroll position, whereas `scrollTo()` moves to an absolute page position.

### ChatGPT

## Automate interactions with multiple browser tabs

**Concept:** When clicking links that open new tabs, Selenium can switch between tabs using `getWindowHandles()` and `switchTo().window()`.

### 1. Sample HTML - Home page

**home.html**

```html
<!DOCTYPE html>
<html>
<body>
    <h1>Home Page</h1>

    <a href="about.html" target="_blank">About Us</a><br>
    <a href="contact.html" target="_blank">Contact Us</a><br>
    <a href="faq.html" target="_blank">FAQ</a>
</body>
</html>
```

**about.html**

```html
<h1>About Us Page</h1>
```

**contact.html**

```html
<h1>Contact Us Page</h1>
```

**faq.html**

```html
<h1>FAQ Page</h1>
```

### 2. Selenium TestNG code snippet

```java
// Store home page window handle upfront
String homeHandle = driver.getWindowHandle();

// Click all three links
driver.findElement(By.linkText("About Us")).click();
driver.findElement(By.linkText("Contact Us")).click();
driver.findElement(By.linkText("FAQ")).click();

// Get all window handles
Set<String> handles = driver.getWindowHandles();

// Iterate through all windows
for (String handle : handles) {

    driver.switchTo().window(handle);

    String title = driver.getTitle();

    if (title.equals("Contact Us")) {

        String heading = driver.findElement(By.tagName("h1")).getText();

        System.out.println(heading);

        break;
    }
}

// Switch back to home page
driver.switchTo().window(homeHandle);
```

*Note:* The sample HTML pages need matching `<title>` tags for the title comparison to work. For example, in `contact.html`:

```html
<head>
    <title>Contact Us</title>
</head>
```

### 3. Important methods

| Method | Purpose |
| --- | --- |
| `driver.getWindowHandle()` | Returns current window handle |
| `driver.getWindowHandles()` | Returns handles of all open windows/tabs as a `Set<String>` |
| `driver.switchTo().window(handle)` | Switches to the specified tab/window |
| `driver.getTitle()` | Gets the current page title |

### ChatGPT

## Automate popup messages, confirmations and prompts in Selenium

Selenium handles JavaScript alerts using `driver.switchTo().alert()`.

### 1. Sample HTML - All three popup types

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Alerts</title>
</head>
<body>

    <h2>JavaScript Popup Examples</h2>

    <!-- Simple Alert -->
    <button onclick="alert('Welcome to Selenium!')">
        Simple Alert
    </button>

    <br><br>

    <!-- Confirmation Alert -->
    <button onclick="confirm('Are you sure you want to continue?')">
        Confirmation
    </button>

    <br><br>

    <!-- Prompt Alert -->
    <button onclick="prompt('Please enter your name:')">
        Prompt
    </button>

</body>
</html>
```

### 2. Selenium code - All three popup interactions

```java
// 1. SIMPLE ALERT - Get text and click OK
driver.findElement(By.xpath("//button[text()='Simple Alert']")).click();

Alert alert = driver.switchTo().alert();

String message = alert.getText();
System.out.println("Alert message: " + message);

alert.accept();

// 2. CONFIRMATION ALERT - Get text and click Cancel
driver.findElement(By.xpath("//button[text()='Confirmation']")).click();

Alert confirmAlert = driver.switchTo().alert();

String confirmMessage = confirmAlert.getText();
System.out.println("Confirmation message: " + confirmMessage);

confirmAlert.dismiss();

// 3. PROMPT ALERT - Enter name and click OK
driver.findElement(By.xpath("//button[text()='Prompt']")).click();

Alert promptAlert = driver.switchTo().alert();

String promptMessage = promptAlert.getText();
System.out.println("Prompt message: " + promptMessage);

promptAlert.sendKeys("Sai");

promptAlert.accept();
```

### 3. Important Alert methods

| Method | Purpose |
| --- | --- |
| `driver.switchTo().alert()` | Switch to JavaScript alert |
| `getText()` | Get popup message |
| `accept()` | Click OK |
| `dismiss()` | Click Cancel |
| `sendKeys("Sai")` | Enter text into prompt |

**Remember:**

- Simple alert → `getText()` + `accept()`
- Confirmation → `getText()` + `accept()` or `dismiss()`
- Prompt → `getText()` + `sendKeys()` + `accept()`

### ChatGPT

## Drag and Drop using Actions Class in Selenium

The `Actions` class is used to perform complex mouse interactions such as drag and drop.

### 1. Sample HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Drag and Drop</title>
</head>
<body>

    <div id="source" style="width:150px;height:100px;background:lightblue;">
        Drag Me
    </div>

    <br>

    <div id="target" style="width:150px;height:100px;background:lightgreen;">
        Drop Here
    </div>

</body>
</html>
```

### 2. Selenium Test Method

```java
@Test
public void dragAndDropTest() {

    // Locate source and target elements
    WebElement from = driver.findElement(By.id("source"));
    WebElement to = driver.findElement(By.id("target"));

    // Create Actions object
    Actions action = new Actions(driver);

    // Perform drag and drop
    action.dragAndDrop(from, to).perform();
}
```

### 3. Important methods

| Method | Purpose |
| --- | --- |
| `new Actions(driver)` | Create Actions object |
| `dragAndDrop(from, to)` | Drag source element and drop onto target |
| `perform()` | Execute the action |

**Remember:** `from` and `to` are `WebElement` objects. `dragAndDrop()` performs the action, and `perform()` executes it.

### ChatGPT

## Mouse actions using Selenium Actions Class

### 1. Mouse Hover - `moveToElement()`

When hovering over a navbar item, a dropdown menu appears. Click Logout from that menu.

**Sample HTML**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Mouse Hover</title>
    <style>
        .dropdown {
            display: none;
        }

        .menu:hover .dropdown {
            display: block;
        }
    </style>
</head>
<body>

    <div class="menu">
        <button>Account</button>

        <div class="dropdown">
            <a href="#" id="logout">Logout</a>
        </div>
    </div>

</body>
</html>
```

**TestNG test method**

```java
@Test
public void hoverTest() {

    WebElement account = driver.findElement(By.className("menu"));

    Actions action = new Actions(driver);

    // Hover over Account
    action.moveToElement(account).perform();

    // Click Logout
    driver.findElement(By.id("logout")).click();
}
```

### 2. Double Click - `doubleClick()`

**HTML**

```html
<button id="double">Double Click Me</button>
```

**Test method**

```java
@Test
public void doubleClickTest() {

    WebElement element = driver.findElement(By.id("double"));

    Actions action = new Actions(driver);

    action.doubleClick(element).perform();
}
```

### 3. Right Click - `contextClick()`

**HTML**

```html
<button id="right">Right Click Me</button>
```

**Test method**

```java
@Test
public void rightClickTest() {

    WebElement element = driver.findElement(By.id("right"));

    Actions action = new Actions(driver);

    action.contextClick(element).perform();
}
```

### Quick revision

| Actions method | Purpose |
| --- | --- |
| `moveToElement(element).perform()` | Mouse hover |
| `doubleClick(element).perform()` | Double click |
| `contextClick(element).perform()` | Right click |
| `dragAndDrop(from, to).perform()` | Drag and drop |

**Remember:** All these methods belong to Selenium's `org.openqa.selenium.interactions.Actions` class.

### ChatGPT

## Dynamic Web Element - Explicit Wait

When an element's properties or visibility change dynamically, use **WebDriverWait** with `visibilityOfElementLocated()`.

### 1. Sample HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Dynamic Element</title>
</head>
<body>

    <button onclick="showLabel()">Load Label</button>

    <p id="message" style="display:none;"
       data-status="loaded">
        Welcome to Selenium!
    </p>

    <script>
        function showLabel() {
            setTimeout(function() {
                document.getElementById("message").style.display = "block";
            }, 3000);
        }
    </script>

</body>
</html>
```

### 2. Selenium TestNG method

```java
@Test
public void dynamicElementTest() {

    // Create explicit wait of 20 seconds
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));

    driver.findElement(By.tagName("button")).click();

    // Wait until label becomes visible
    WebElement label = wait.until(
        ExpectedConditions.visibilityOfElementLocated(By.id("message"))
    );

    // Fetch label properties
    System.out.println("Text: " + label.getText());
    System.out.println("ID: " + label.getAttribute("id"));
    System.out.println("Status: " + label.getAttribute("data-status"));
    System.out.println("Tag: " + label.getTagName());
}
```

**Important:** The explicit wait polls until the element becomes visible or 20 seconds elapse. If it does not become visible, Selenium throws a `TimeoutException`.

### ChatGPT

## Data-driven testing using Excel - Apache POI

Apache POI is used to read test data from Excel, execute Selenium test cases and write the execution status back into Excel.

### 1. Sample HTML - Login page

```html
<!DOCTYPE html>
<html>
<head>

![](chatgpt-widget:8a7b9114-2b85-44e0-819a-1558235b5c97/0)

</head>
<body>

    <h2>Login</h2>

    <input type="text" id="username" placeholder="Username">
    <input type="password" id="password" placeholder="Password">

    <button onclick="login()">Login</button>

    <p id="status"></p>

    <script>
        function login() {
            let user = document.getElementById("username").value;
            let pass = document.getElementById("password").value;

            if (user === "admin" && pass === "1234") {
                document.getElementById("status").innerText = "Login Successful";
            } else {
                document.getElementById("status").innerText = "Login Failed";
            }
        }
    </script>

</body>
</html>
```

### 2. Excel structure

File: `LoginData.xlsx`

| Username | Password |  | Login Status |
| --- | --- | --- | --- |
| admin | 1234 |  |  |
| user1 | test123 |  |  |
| admin | wrong |  |  |

### 3. Selenium + Apache POI - Complete test method

```java
@Test
public void excelLoginTest() throws Exception {

    // Read Excel file
    FileInputStream fis = new FileInputStream("LoginData.xlsx");

    XSSFWorkbook wb = new XSSFWorkbook(fis);

    XSSFSheet sheet = wb.getSheet("Sheet1");

    fis.close();

    // Get row count
    int rowCount = sheet.getLastRowNum() - sheet.getFirstRowNum();

    // Iterate through Excel rows (skip header)
    for (int i = 1; i <= rowCount; i++) {

        XSSFRow row = sheet.getRow(i);

        // Read username and password
        String username = row.getCell(0).getStringCellValue();
        String password = row.getCell(1).getStringCellValue();

        // Enter username and password
        driver.findElement(By.id("username")).clear();
        driver.findElement(By.id("username")).sendKeys(username);

        driver.findElement(By.id("password")).clear();
        driver.findElement(By.id("password")).sendKeys(password);

        // Click login
        driver.findElement(By.tagName("button")).click();

        // Get login status from webpage
        String status = driver.findElement(By.id("status")).getText();

        // Write status into Excel column 3
        XSSFCell cell = row.getCell(3);

        if (cell == null) {
            cell = row.createCell(3);
        }

        cell.setCellValue(status);
    }

    // Write updated Excel file
    FileOutputStream fos = new FileOutputStream("LoginData.xlsx");

    wb.write(fos);

    fos.close();
    wb.close();
}
```

### 4. Important Apache POI methods

| Method | Purpose |
| --- | --- |
| `new FileInputStream(path)` | Opens Excel file for reading |
| `new XSSFWorkbook(fis)` | Loads `.xlsx` workbook |
| `wb.getSheet("Sheet1")` | Gets sheet by name |
| `sheet.getLastRowNum()` | Returns last row index |
| `sheet.getFirstRowNum()` | Returns first row index |
| `sheet.getRow(i)` | Gets a particular row |
| `row.getCell(0)` | Gets username cell |
| `row.getCell(1)` | Gets password cell |
| `getStringCellValue()` | Reads cell value as String |
| `row.createCell(3)` | Creates login status cell |
| `cell.setCellValue(status)` | Writes status into cell |
| `new FileOutputStream(path)` | Opens file for writing |
| `wb.write(fos)` | Saves workbook changes |

### 5. HSSF vs XSSF

| HSSF | XSSF |
| --- | --- |
| `HSSFWorkbook` | `XSSFWorkbook` |
| `HSSFSheet` | `XSSFSheet` |
| `HSSFRow` | `XSSFRow` |
| `HSSFCell` | `XSSFCell` |
| `.xls` format | `.xlsx` format |

**Remember:**

- HSSF → Older Excel format (`.xls`).
- XSSF → Newer Excel format (`.xlsx`).
- `getCell(0)` → Username.
- `getCell(1)` → Password.
- `getCell(3)` → Login status.
- `setCellValue()` writes data; `wb.write()` saves it to the file.

**Required Apache POI imports:**

```java
import java.io.*;
import org.apache.poi.xssf.usermodel.*;
import org.openqa.selenium.*;
import org.testng.annotations.Test;
```

### ChatGPT

## Taking Screenshot in Selenium - `TakesScreenshot`

Selenium provides the `TakesScreenshot` interface to capture screenshots of web pages.

### 1. TestNG test method

```java
@Test
public void screenshotTest() throws Exception {

    // Typecast driver to TakesScreenshot
    TakesScreenshot ts = (TakesScreenshot) driver;

    // Capture screenshot
    File scrFile = ts.getScreenshotAs(OutputType.FILE);

    // Copy screenshot to destination
    FileUtils.copyFile(scrFile, new File("screenshot.png"));
}
```

### 2. Important methods

| Method | Purpose |
| --- | --- |
| `(TakesScreenshot) driver` | Typecast WebDriver |
| `getScreenshotAs(OutputType.FILE)` | Captures screenshot as a file |
| `FileUtils.copyFile(src, dest)` | Copies screenshot to destination |

### 3. Required imports

```java
import java.io.File;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.apache.commons.io.FileUtils;
```

**Remember:** `getScreenshotAs()` captures the screenshot, while `FileUtils.copyFile()` saves it at the specified location. Ensure the destination directory exists.

### ChatGPT

## TestNG XML - Execute Multiple Classes in a Single Suite

TestNG XML allows you to execute multiple test classes together in a single test suite. You can also configure parallel execution using `thread-count`.

### 1. Sample Java test classes

**LoginTest.java**

```java
public class LoginTest {

    @Test
    public void loginTest() {
        System.out.println("Login Test Executed");
    }

    @Test
    public void logoutTest() {
        System.out.println("Logout Test Executed");
    }
}
```

**HomeTest.java**

```java
public class HomeTest {

    @Test
    public void homePageTest() {
        System.out.println("Home Page Test Executed");
    }

    @Test
    public void profileTest() {
        System.out.println("Profile Test Executed");
    }
}
```

### 2. TestNG XML file - testng.xml

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="MyTestSuite">

    <test name="RegressionTests" parallel="classes" thread-count="2">

        <classes>
            <class name="tests.LoginTest"/>
            <class name="tests.HomeTest"/>
        </classes>

    </test>

</suite>
```

### 3. Important XML attributes

| Attribute | Purpose |
| --- | --- |
| `suite name` | Name of the entire test suite |
| `test name` | Name of the test section |
| `classes` | Contains multiple test classes |
| `class name` | Fully qualified Java class name |
| `parallel="classes"` | Executes classes in parallel |
| `thread-count="2"` | Uses up to 2 threads |

### 4. Parallel execution types

| Parallel value | Execution |
| --- | --- |
| `parallel="methods"` | Test methods execute in parallel |
| `parallel="classes"` | Classes execute in parallel |
| `parallel="tests"` | XML `<test>` sections execute in parallel |
| `parallel="instances"` | Test class instances execute in parallel |

**Remember:**

- One `<suite>` can contain multiple `<test>` sections.
- One `<test>` can contain multiple `<class>` elements.
- `thread-count="2"` allows up to two concurrent threads.
- Without the `parallel` attribute, tests execute sequentially by default.

### ChatGPT

# TestNG Listeners - `ITestListener`

## 1. What is ITestListener?

`ITestListener` is an interface in TestNG used to listen to events that occur during test execution.

It allows us to perform actions automatically when a test starts, succeeds, fails, or gets skipped.

**Uses of ITestListener:**

1. Logging the start and finish of test execution.
2. Generating reports for passed and failed tests.
3. Taking screenshots when test cases fail.
4. Sending notifications when test cases fail.
5. Customizing TestNG execution behaviour.

## 2. Methods provided by ITestListener

| Method | When it executes |
| --- | --- |
| `onTestStart(ITestResult result)` | When a test method starts |
| `onTestSuccess(ITestResult result)` | When a test method passes |
| `onTestFailure(ITestResult result)` | When a test method fails |
| `onTestSkipped(ITestResult result)` | When a test method is skipped |
| `onStart(ITestContext context)` | When a TestNG `<test>` section starts |
| `onFinish(ITestContext context)` | When a TestNG `<test>` section finishes |

**Important:** `onStart()` and `onFinish()` refer to a TestNG `<test>` context, not the entire suite. For suite-level events, TestNG provides `ISuiteListener` with `onStart(ISuite)` and `onFinish(ISuite)`.

## 3. How to implement ITestListener

- Create a listener class.
- Implement the `ITestListener` interface.
- Extend your base test class if you need access to its WebDriver.
- Override the required listener methods.
- Use `ITestResult` to get information about the executed test method.

## 4. BaseTest.java

This class contains the common WebDriver initialization and closing logic.

```java
package tests;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.AfterMethod;

public class BaseTest {

    public static WebDriver driver;

    @BeforeMethod
    public void setup() {
        driver = new ChromeDriver();
        driver.get("https://example.com");
    }

    @AfterMethod
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

## 5. MyListener.java

Implement `ITestListener` and override its methods.

```java
package tests;

import org.testng.ITestListener;
import org.testng.ITestResult;
import org.testng.ITestContext;

import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;

import org.apache.commons.io.FileUtils;

import java.io.File;
import java.io.IOException;

public class MyListener extends BaseTest implements ITestListener {

    @Override
    public void onTestStart(ITestResult result) {
        System.out.println("Test Started: " + result.getName());
    }

    @Override
    public void onTestSuccess(ITestResult result) {
        System.out.println("Test Passed: " + result.getName());
    }

    @Override
    public void onTestFailure(ITestResult result) {
        System.out.println("Test Failed: " + result.getName());

        // Take screenshot on failure
        if (driver != null) {
            File src = ((TakesScreenshot) driver)
                    .getScreenshotAs(OutputType.FILE);

            try {
                FileUtils.copyFile(src,
                    new File("screenshots/" + result.getName() + ".png"));
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }

    @Override
    public void onTestSkipped(ITestResult result) {
        System.out.println("Test Skipped: " + result.getName());
    }

    @Override
    public void onStart(ITestContext context) {
        System.out.println("Test Context Started: " + context.getName());
    }

    @Override
    public void onFinish(ITestContext context) {
        System.out.println("Test Context Finished: " + context.getName());
    }
}
```

Note: Create the `screenshots` folder before execution. The listener also needs Apache Commons IO for `FileUtils`.

## 6. LoginTest.java

Use `@Listeners` at the class level to register the listener.

```java
package tests;

import org.testng.annotations.Test;
import org.testng.annotations.Listeners;

@Listeners(tests.MyListener.class)
public class LoginTest extends BaseTest {

    @Test
    public void testLoginSuccess() {
        System.out.println("Login test executing");
    }

    @Test
    public void testLoginFailure() {
        System.out.println("Failure test executing");

        int a = 10 / 0;
    }

    @Test(dependsOnMethods = "testLoginFailure")
    public void testSkipped() {
        System.out.println("This test will be skipped");
    }
}
```

## 7. Register listener using testng.xml

Instead of `@Listeners`, you can register the listener in the XML file.

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="MySuite">

    <listeners>
        <listener class-name="tests.MyListener"/>
    </listeners>

    <test name="LoginTests">
        <classes>
            <class name="tests.LoginTest"/>
        </classes>
    </test>

</suite>
```

**Important:** Use either `@Listeners` or XML registration for this example; you don't need both.

## 8. Execution flow

For the example above, the general listener output will be:

```text
Test Context Started: LoginTests

Test Started: testLoginSuccess
Login test executing
Test Passed: testLoginSuccess

Test Started: testLoginFailure
Failure test executing
Test Failed: testLoginFailure
Screenshot captured

Test Skipped: testSkipped

Test Context Finished: LoginTests
```

## 9. Quick revision

| Concept | Explanation |
| --- | --- |
| `ITestListener` | Interface for listening to test execution events |
| `ITestResult` | Provides information about an individual test result |
| `ITestContext` | Provides information about the XML `<test>` execution context |
| `@Listeners` | Registers listener at class level |
| XML `<listeners>` | Registers listener at suite level |
| `onTestFailure()` | Can capture screenshots on failure |
| `onTestSuccess()` | Logs successful tests |
| `onTestSkipped()` | Logs skipped tests |

**Remember:** `ITestListener` monitors test execution events; it does not itself execute test cases.

### ChatGPT

# SSL Certificate in Selenium

## 1. What is SSL?

**SSL (Secure Sockets Layer)** is a security protocol used to establish an encrypted connection between a web browser and a web server.

It protects information such as:

- Usernames and passwords.
- Credit/debit card details.
- Personal information.
- Data exchanged between browser and server.

Modern websites use **TLS (Transport Layer Security)**, which replaced SSL, but people still commonly refer to it as SSL.

## 2. What is an SSL Certificate?

An SSL certificate is a digital certificate installed on a web server to establish its identity and enable secure HTTPS communication.

It contains:

- Website domain name.
- Server's public key.
- Certificate issuer (Certificate Authority).
- Validity period.
- Digital signature of the Certificate Authority.

## 3. How SSL/TLS works - Browser and Server interaction

**Web Browser**  **Web Server**

---

1. **Browser sends HTTPS request**  
Browser connects to the server and requests a secure connection.
2. **Server sends SSL/TLS certificate**  
Server provides its certificate containing its public key and identity information.
3. **Browser verifies certificate**  
Browser checks the domain name, validity period, issuer and certificate trust chain.
4. **Secure session key is established**  
Browser and server perform a TLS handshake and establish shared session keys. Modern TLS commonly uses key exchange rather than directly encrypting the session key with the certificate's public key.
5. **Encrypted communication begins**  
Both sides use the shared session keys to encrypt and authenticate exchanged data.

(Secure HTTPS connection established)

## 4. What happens when an SSL certificate has problems?

| Certificate issue | What happens? |
| --- | --- |
| Expired certificate | Browser displays a security warning |
| Certificate not present | Secure connection cannot be properly authenticated |
| Not trusted | Browser displays a certificate trust warning |
| Domain mismatch | Browser warns that the certificate does not match the website |
| Invalid certificate | Browser may block the connection |

The browser may display errors such as **Your connection is not private**.

## 5. Handling SSL certificate errors in Selenium

Sometimes test environments use self-signed or untrusted certificates. ChromeOptions can be configured to accept insecure certificates.

**Java Selenium snippet:**

```java
ChromeOptions co = new ChromeOptions();

co.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver(co);
```

### Important methods

| Method | Purpose |
| --- | --- |
| `ChromeOptions` | Configures Chrome browser settings |
| `setAcceptInsecureCerts(true)` | Allows browser sessions to accept insecure certificates |
| `new ChromeDriver(co)` | Launches Chrome using the configured options |

**Note:** This setting is useful for testing environments. It does not fix an expired or invalid certificate; it relaxes browser certificate validation for that WebDriver session. Avoid using it for normal production browsing.

**Remember:** SSL/TLS provides encrypted communication, the certificate helps verify server identity, and `setAcceptInsecureCerts(true)` allows Selenium to proceed despite certificate trust errors.

### ChatGPT

## Data Parameterization using CSV Files - OpenCSV

### 1. Sample CSV file - `cred.csv`

```csv
username,password
admin,1234
user1,test123
admin,wrong
```

### 2. Read CSV file and enter credentials

```java
CSVReader csvReader = new CSVReader(new FileReader("cred.csv"));

String[] cols;

while ((cols = csvReader.readNext()) != null) {

    String username = cols[0];
    String password = cols[1];

    driver.findElement(By.id("username")).clear();
    driver.findElement(By.id("username")).sendKeys(username);

    driver.findElement(By.id("password")).clear();
    driver.findElement(By.id("password")).sendKeys(password);

    driver.findElement(By.id("login")).click();
}

csvReader.close();
```

### 3. Write execution status into CSV file

```java
CSVWriter csvWriter = new CSVWriter(
    new FileWriter("results.csv")
);

// Write header
csvWriter.writeNext(new String[]{"Username", "Status"});

// Write test result
String username = "admin";
String status = "Login Successful";

csvWriter.writeNext(new String[]{username, status});

csvWriter.close();
```

### 4. Important methods

| Method | Purpose |
| --- | --- |
| `new CSVReader(new FileReader())` | Opens CSV for reading |
| `readNext()` | Reads one CSV row as a String array |
| `cols[0]` | Reads username |
| `cols[1]` | Reads password |
| `new CSVWriter(new FileWriter())` | Opens CSV for writing |
| `writeNext(String[])` | Writes one row |
| `close()` | Closes reader/writer |

**Required imports:**

```java
import com.opencsv.CSVReader;
import com.opencsv.CSVWriter;
import java.io.*;
```

**Remember:** `readNext()` reads one row at a time, while `writeNext()` writes one row at a time. OpenCSV is an external library that must be added to your project.

### ChatGPT

## JDBC (Java Database Connectivity) - Theory

**JDBC** is a Java API used to connect Java applications to databases and perform database operations.

**In Selenium testing:** JDBC can connect to a database and retrieve test data (username, password, etc.) directly from database tables instead of storing data in Excel or CSV files.

### Important JDBC components

| Component | Explanation |
| --- | --- |
| **DriverManager (Class)** | Manages database drivers and establishes connections between Java applications and databases. |
| **Driver (Interface)** | Enables communication between Java and a specific database by translating JDBC requests into database-specific operations. |
| **Connection (Interface)** | Represents an active connection between the Java application and database. |
| **Statement (Interface)** | Executes SQL queries and commands against the database. |
| **ResultSet (Interface)** | Stores and provides access to the data returned by a SELECT query. |
| **SQLException (Class)** | Handles database-related errors and exceptions. |

**Remember:** JDBC allows Selenium test scripts to fetch test data directly from databases, making data-driven testing easier.

### ChatGPT

## POM - Page Object Model Design Pattern

**Page Object Model (POM)** is a design pattern in Selenium used to create a separate object repository for web UI elements.

It improves code reusability, maintainability and readability by separating page elements from test logic.

### 1. POM structure

| Package / Class | Purpose |
| --- | --- |
| `Base` | Initializes WebDriver and handles browser setup/teardown. |
| `Pages` | Contains separate Java classes for each application page (LoginPage, HomePage, etc.) and stores WebElements and page actions. |
| `TestCases` | Contains TestNG test methods and business logic. |
| `testng.xml` | Executes test classes and passes parameters such as browser name and application URL. |

### 2. Example project structure

```text
SeleniumProject
│
├── Base
│   └── BaseTest.java
│
├── Pages
│   ├── LoginPage.java
│   ├── HomePage.java
│   └── ContactPage.java
│
├── TestCases
│   ├── LoginTest.java
│   └── HomeTest.java
│
└── testng.xml
```

### 3. How POM works

1. **Base class:** Initializes the browser and opens the application.
2. **Page classes:** Store locators and methods for interacting with page elements.
3. **Test classes:** Call page class methods to execute business scenarios.
4. **TestNG XML:** Passes configuration parameters like browser name and application URL and executes tests.

**Example:** `LoginPage.java` stores username, password and login button locators, along with a login method. `LoginTest.java` calls that login method to perform the test.

**Remember:** POM separates UI elements and page operations from test cases, making Selenium automation easier to maintain and reuse.

### ChatGPT

## Log4j - Logging Framework

**Log4j** is a Java logging framework used in Selenium automation to record test execution information, errors and debugging details.

### 1. Components of Log4j

**1. Loggers**

Responsible for generating log messages in the test scripts.

Five logging levels (from highest severity to lowest):

| Level | Purpose |
| --- | --- |
| `FATAL` | Very serious error that may cause application termination. |
| `ERROR` | Error that prevents an operation from completing successfully. |
| `WARN` | Potential issue that may cause problems later. |
| `INFO` | General information about test execution. |
| `DEBUG` | Detailed information used for debugging. |

**2. Appenders**

Responsible for deciding where log messages are written.

- **ConsoleAppender:** Displays logs in the console.
- **FileAppender:** Writes logs into a file.
- **RollingFileAppender:** Writes logs into a file and creates new log files when size or other configured limits are reached.

**3. Layout**

Responsible for formatting log messages in different styles, such as timestamp, log level, class name and message.

### 2. Log4j execution

1. Test script generates log messages using loggers.
2. Loggers determine which messages should be recorded based on log level.
3. Appenders decide where the messages should be stored.
4. Layout formats the log messages.
5. After execution, a configured `logs` folder can contain the generated log files.

**Remember:**

- Logger → What information to log.
- Appender → Where to log.
- Layout → How to format logs.

### ChatGPT

## Reporting in Selenium WebDriver - TestNG

Reporting is used to generate execution reports containing test case results such as **Passed, Failed and Skipped**.

### 1. TestNG Reports

TestNG automatically generates reports after test execution.

| Report | Purpose |
| --- | --- |
| `emailable-report.html` | HTML report that can be shared through email. |
| `index.html` | Main TestNG report showing test execution summary, passed, failed and skipped tests. |

### 2. TestNG Reporter Class

`Reporter` is a built-in TestNG class used to log messages during test execution.

**Method:**

```java
Reporter.log("Login test executed successfully");
```

These messages can be included in TestNG reports.

### 3. Extent Reports

**Extent Reports** is an external reporting library used with Selenium and TestNG to generate detailed, visually attractive HTML reports.

**Features:**

- Displays passed, failed and skipped test cases.
- Provides detailed execution logs.
- Supports screenshots for failed test cases.
- Shows execution time and test status.
- Generates customizable HTML reports.

### 4. Important Extent Report classes

| Class | Purpose |
| --- | --- |
| `ExtentReports` | Creates and manages the overall report. |
| `ExtentSparkReporter` | Generates the HTML report. |
| `ExtentTest` | Creates individual test entries and records their results. |

**Remember:**

- TestNG → Automatically generates basic reports.
- Reporter → Adds custom log messages.
- Extent Reports → Generates detailed and customizable HTML reports.

### ChatGPT

## Selenium Grid

**Selenium Grid** is used to execute Selenium test cases across multiple machines, browsers and operating systems simultaneously.

It reduces the execution time of regression test suites by distributing test execution across multiple machines.

### Components of Selenium Grid

**1. Hub**

- Central point that manages test execution.
- Receives test requests from test scripts.
- Identifies available nodes and distributes tests to them.
- Manages communication between tests and nodes.

**2. Nodes**

- Machines connected to the Hub.
- Execute the test cases assigned by the Hub.
- Can have different browsers, browser versions and operating systems.
- Multiple nodes can execute tests simultaneously.

### Architecture

**Test Suite**

Selenium TestNG scripts

**HUB**

Receives and distributes tests

**Node 1**

Chrome

**Node 2**

Firefox

**Node 3**

Edge

Tests execute simultaneously across nodes.

### Example

Suppose you have 100 regression test cases:

- Hub distributes tests across 3 nodes.
- Node 1 executes tests in Chrome.
- Node 2 executes tests in Firefox.
- Node 3 executes tests in Edge.
- All three nodes execute tests simultaneously.

**Remember:**

- Hub → Distributes and manages tests.
- Nodes → Execute tests.
- Selenium Grid → Enables parallel, cross-browser and cross-platform execution.

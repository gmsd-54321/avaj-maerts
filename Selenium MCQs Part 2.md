# Selenium MCQs

### ChatGPT

# Selenium WebDriver + TestNG: 50 Advanced & Tricky MCQs

(Infosys assessment preparation) (Advanced level)

**Topics covered:**

1. WebElement interactions and state verification
2. Radio button selection
3. Checkbox selection and deselection
4. Dropdown handling using Select class
5. Dynamic HTML elements and XPath
6. StaleElementReferenceException and NoSuchElementException
7. TestNG assertions, annotations and execution
8. Code-output-based tricky questions

**Instructions:** Each question has four options, and the correct answer with a short explanation is provided immediately after the question.

---

## Section 1: WebElement interactions (Q1-Q10)

### Q1. Understanding `isSelected()`

Consider the HTML:

```html
<input type="checkbox" id="terms" checked>
```

Selenium code:

```java
WebElement checkbox = driver.findElement(By.id("terms"));

System.out.println(checkbox.isSelected());
System.out.println(checkbox.isDisplayed());
System.out.println(checkbox.isEnabled());
```

What is the output?

A. true, true, true

B. true, false, true

C. false, true, true

D. true, true, false

**Answer: A**

Explanation:

- `isSelected()` → true because checkbox is checked.
- `isDisplayed()` → true because it is visible.
- `isEnabled()` → true because it is not disabled.

### Q2. Difference between click and submit

HTML:

```html
<form id="login">
    <input type="text" name="username">
    <button type="submit">Login</button>
</form>
```

Code:

```java
WebElement button = driver.findElement(By.tagName("button"));
button.submit();
```

Which statement is correct?

A. submit() works only on button elements.

B. submit() submits the enclosing form.

C. submit() only clicks the button visually.

D. submit() is deprecated and cannot be used.

**Answer: B**

Explanation: `submit()` submits the associated form. It can also be invoked on a form-associated element such as an input or button.

### Q3. Understanding `clear()`

HTML:

```html
<input type="text" id="name" value="Dhakshan">
```

Code:

```java
WebElement name = driver.findElement(By.id("name"));

name.clear();

System.out.println(name.getAttribute("value"));
```

What is printed?

A. Dhakshan

B. null

C. Empty string

D. Compilation error

**Answer: C**

Explanation: `clear()` removes the current text from an editable input field. Its value attribute is an empty string.

### Q4. `getText()` versus `getAttribute()`

HTML:

```html
<input type="text" id="username" value="Admin">
```

Code:

```java
WebElement element = driver.findElement(By.id("username"));

System.out.println(element.getText());
System.out.println(element.getAttribute("value"));
```

Output?

A. Admin, Admin

B. Empty, Admin

C. Admin, Empty

D. null, null

**Answer: B**

Explanation: Input elements do not expose their entered value through `getText()`. Use `getAttribute("value")` or `getDomProperty("value")`.

### Q5. Disabled element interaction

HTML:

```html
<button id="submit" disabled>Submit</button>
```

Code:

```java
WebElement btn = driver.findElement(By.id("submit"));

System.out.println(btn.isEnabled());

btn.click();
```

What happens?

A. isEnabled() returns true and click succeeds.

B. isEnabled() returns false and click throws ElementNotInteractableException.

C. isEnabled() returns false and click succeeds.

D. Compilation error.

**Answer: B**

Explanation: A disabled button cannot normally be interacted with using WebDriver's click operation.

### Q6. Element visibility

HTML:

```html
<div id="box" style="display:none">
    Hello
</div>
```

Code:

```java
WebElement element = driver.findElement(By.id("box"));

System.out.println(element.isDisplayed());
```

Answer?

A. true

B. false

C. null

D. NoSuchElementException

**Answer: B**

Explanation: The element exists in the DOM, but `display:none` makes it invisible.

### Q7. Understanding `getAttribute()`

HTML:

```html
<input id="age" type="number" value="25">
```

Code:

```java
WebElement age = driver.findElement(By.id("age"));

age.sendKeys("30");

System.out.println(age.getAttribute("value"));
```

Assuming the initial value is 25 and the field is not cleared, what is printed?

A. 25

B. 30

C. 2530

D. null

**Answer: C**

Explanation: `sendKeys()` appends text to the existing input value unless the field is cleared first.

### Q8. Difference between `click()` and JavaScript click

HTML:

```html
<button id="btn" style="display:none">Click</button>
```

Code:

```java
WebElement btn = driver.findElement(By.id("btn"));

btn.click();
```

What happens?

A. Button is clicked successfully.

B. ElementNotInteractableException is likely thrown.

C. NoSuchElementException is thrown.

D. Browser automatically displays the button.

**Answer: B**

Explanation: Selenium's normal click requires an interactable element. JavaScript `click()` can invoke an element's click handler even when hidden, but it does not reproduce normal user interaction.

### Q9. `getCssValue()`

HTML:

```html
<p id="text" style="color: red;">
    Hello
</p>
```

Code:

```java
String color = driver.findElement(By.id("text"))
                     .getCssValue("color");

System.out.println(color);
```

Which is the most likely output?

A. red

B. #FF0000

C. rgb(255, 0, 0)

D. COLOR_RED

**Answer: C**

Explanation: WebDriver generally returns computed CSS colors in RGB or RGBA notation.

### Q10. WebElement equality

Code:

```java
WebElement e1 = driver.findElement(By.id("username"));
WebElement e2 = driver.findElement(By.id("username"));

System.out.println(e1.equals(e2));
```

Assuming the DOM has not changed, what is the result?

A. Always false because two objects are created.

B. True because both represent the same DOM element.

C. Compilation error.

D. Null.

**Answer: B**

Explanation: WebElement equality compares the underlying element identity, not merely Java object reference identity.

---

## Section 2: Radio button interactions (Q11-Q18)

### Q11. Selecting a radio button

HTML:

```html
<input type="radio" name="gender" value="male">
<input type="radio" name="gender" value="female">
```

Code:

```java
WebElement male = driver.findElement(
    By.xpath("//input[@value='male']")
);

male.click();

System.out.println(male.isSelected());
```

Output?

A. true

B. false

C. null

D. ElementNotSelectableException

**Answer: A**

Explanation: Clicking an enabled, interactable radio button selects it.

### Q12. Radio button grouping

HTML:

```html
<input type="radio" name="payment" value="upi">
<input type="radio" name="payment" value="card">
<input type="radio" name="gender" value="male">
```

Code:

```java
driver.findElement(By.cssSelector(
    "input[value='upi']"
)).click();

driver.findElement(By.cssSelector(
    "input[value='card']"
)).click();
```

Which radio buttons are selected?

A. UPI only

B. Card only

C. UPI and card

D. Card and male

**Answer: B**

Explanation: Radio buttons with the same `name` belong to the same group. Selecting card deselects UPI. Gender is a different group.

### Q13. Preventing unnecessary clicks

HTML:

```html
<input type="radio" id="yes" checked>
```

Which code ensures the radio button is selected without clicking unnecessarily?

A.

```java
radio.click();
```

B.

```java
if(radio.isSelected()) {
    radio.click();
}
```

C.

```java
if(!radio.isSelected()) {
    radio.click();
}
```

D.

```java
radio.clear();
```

**Answer: C**

Explanation: `isSelected()` checks the current state. Clicking only when false avoids accidentally changing the state or triggering additional events.

### Q14. Selecting radio buttons using a loop

HTML:

```html
<input type="radio" name="course" value="java">
<input type="radio" name="course" value="python">
<input type="radio" name="course" value="sql">
```

Code:

```java
List<WebElement> radios =
    driver.findElements(By.name("course"));

for(WebElement r : radios) {
    if(r.getAttribute("value").equals("python")) {
        r.click();
    }
}
```

What is selected?

A. Java

B. Python

C. SQL

D. All three

**Answer: B**

Explanation: The loop identifies the radio button whose value is python and clicks only that element.

### Q15. Radio button disabled state

HTML:

```html
<input type="radio" id="option1" disabled>
```

Code:

```java
WebElement radio = driver.findElement(By.id("option1"));

System.out.println(radio.isSelected());
System.out.println(radio.isEnabled());
```

Output?

A. true, true

B. false, false

C. false, true

D. true, false

**Answer: B**

Explanation: The radio button is initially unchecked and disabled.

### Q16. Radio button selection verification

HTML:

```html
<input type="radio" name="plan" value="basic">
<input type="radio" name="plan" value="premium" checked>
```

Code:

```java
Assert.assertTrue(
    driver.findElement(
        By.cssSelector("input[value='basic']")
    ).isSelected()
);
```

What happens?

A. Test passes.

B. Test fails with AssertionError.

C. NoSuchElementException.

D. Compilation error.

**Answer: B**

Explanation: Premium is selected, not basic. TestNG's `assertTrue()` fails.

### Q17. Radio button count

HTML:

```html
<input type="radio" name="role">
<input type="radio" name="role">
<input type="radio" name="role">
```

Code:

```java
List<WebElement> list =
    driver.findElements(By.xpath("//input[@type='radio']"));

System.out.println(list.size());
```

Output?

A. 0

B. 1

C. 3

D. Exception

**Answer: C**

Explanation: `findElements()` returns all matching elements as a list.

### Q18. Radio button selection using TestNG

Code:

```java
@Test
public void testRadio() {

    WebElement radio = driver.findElement(By.id("male"));

    radio.click();

    Assert.assertFalse(radio.isSelected());
}
```

What is the outcome if the click succeeds and no other code changes the state?

A. Pass

B. Fail

C. Skip

D. Depends on browser

**Answer: B**

Explanation: After clicking, the radio button is selected. Therefore, `isSelected()` returns true, making `assertFalse()` fail.

---

## Section 3: Checkbox interactions (Q19-Q27)

### Q19. Checkbox toggle behaviour

HTML:

```html
<input type="checkbox" id="check">
```

Code:

```java
WebElement cb = driver.findElement(By.id("check"));

cb.click();
cb.click();

System.out.println(cb.isSelected());
```

Output?

A. true

B. false

C. null

D. Exception

**Answer: B**

Explanation: First click selects the checkbox. Second click deselects it.

### Q20. Select all checkboxes

HTML:

```html
<input type="checkbox" name="skill" value="java">
<input type="checkbox" name="skill" value="python">
<input type="checkbox" name="skill" value="sql">
```

Which code selects all checkboxes?

A.

```java
driver.findElement(By.name("skill")).click();
```

B.

```java
List<WebElement> list = driver.findElements(
    By.name("skill")
);

for(WebElement cb : list) {
    if(!cb.isSelected()) {
        cb.click();
    }
}
```

C.

```java
driver.findElements(By.name("skill")).clear();
```

D.

```java
driver.findElement(By.name("skill")).submit();
```

**Answer: B**

Explanation: `findElements()` returns all matching checkboxes. The condition ensures unchecked boxes are selected.

### Q21. Deselecting all checkboxes

HTML:

```html
<input type="checkbox" id="java" checked>
<input type="checkbox" id="python">
<input type="checkbox" id="sql" checked>
```

Which code deselects all selected checkboxes?

A.

```java
for(WebElement cb :
    driver.findElements(By.xpath("//input[@type='checkbox']"))) {
    if(cb.isSelected()) {
        cb.click();
    }
}
```

B.

```java
driver.findElement(By.id("java")).clear();
```

C.

```java
driver.findElements(By.xpath("//input")).clear();
```

D. Both A and B.

**Answer: A**

Explanation: `clear()` is intended for editable form controls, not checkbox state management. Use click conditionally.

### Q22. Checkbox count using XPath

HTML:

```html
<input type="checkbox" id="a">
<input type="checkbox" id="b">
<input type="radio" id="c">
<input type="checkbox" id="d">
```

Code:

```java
int count = driver.findElements(
    By.xpath("//input[@type='checkbox']")
).size();
```

Output?

A. 2

B. 3

C. 4

D. 1

**Answer: B**

Explanation: Three input elements have `type="checkbox"`.

### Q23. Checkbox with default checked state

HTML:

```html
<input type="checkbox" id="terms" checked>
```

Code:

```java
WebElement cb = driver.findElement(By.id("terms"));

if(!cb.isSelected()) {
    cb.click();
}

System.out.println(cb.isSelected());
```

Output?

A. false

B. true

C. null

D. Exception

**Answer: B**

Explanation: The checkbox is already selected, so no click is performed.

### Q24. Checkbox and TestNG assertion

Code:

```java
@Test
public void checkboxTest() {

    WebElement cb = driver.findElement(By.id("agree"));

    cb.click();

    Assert.assertEquals(cb.isSelected(), true);
}
```

What happens if the checkbox was initially unchecked?

A. Pass

B. Fail

C. Skip

D. TimeoutException

**Answer: A**

Explanation: Clicking the initially unchecked checkbox selects it. The expected and actual values are both true.

### Q25. Checkbox with hidden input

HTML:

```html
<input type="checkbox" id="hiddenCheck"
       style="display:none">
<label for="hiddenCheck">Accept</label>
```

Which interaction is generally appropriate?

A.

```java
driver.findElement(By.id("hiddenCheck")).click();
```

B.

```java
driver.findElement(By.tagName("label")).click();
```

C.

```java
driver.findElement(By.id("hiddenCheck")).clear();
```

D. `isDisplayed()` followed by `clear()`.

**Answer: B**

Explanation: The label is visible and associated with the checkbox. Clicking it activates the checkbox through the label's default HTML behaviour.

### Q26. Checkbox selection with partial matching

HTML:

```html
<input type="checkbox" value="Java Programming">
<input type="checkbox" value="Python Programming">
<input type="checkbox" value="SQL">
```

Which XPath selects the Java checkbox?

A.

```java
//input[contains(@value,'Java')]
```

B.

```java
//input[text()='Java']
```

C.

```java
//checkbox[@value='Java']
```

D.

```java
//input[@text='Java']
```

**Answer: A**

Explanation: `contains()` performs partial attribute matching. The other options use incorrect or unsuitable XPath expressions.

### Q27. Checkbox selection and stale element

Code:

```java
List<WebElement> boxes =
    driver.findElements(By.className("check"));

for(WebElement box : boxes) {
    box.click();
    driver.navigate().refresh();
}
```

What is the likely problem?

A. All elements remain valid after refresh.

B. Previously located elements become stale after refresh.

C. The refresh is ignored.

D. Only the first checkbox is selected and no exception is possible.

**Answer: B**

Explanation: Refreshing the page destroys the old DOM context. Previously stored WebElement references become stale. Re-locate elements after navigation.

---

## Section 4: Dropdown interactions (Q28-Q40)

### Q28. Select class constructor

HTML:

```html
<select id="country">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/0)

</select>
```

Code:

```java
WebElement element = driver.findElement(By.id("country"));
Select select = new Select(element);
```

Which statement is correct?

A. Select works with every HTML element.

B. Select works with HTML `select` elements.

C. Select works only with div elements.

D. Select works only with radio buttons.

**Answer: B**

Explanation: Selenium's `Select` class is designed specifically for native HTML select elements.

### Q29. `selectByVisibleText()`

HTML:

```html
<select id="city">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/1)

</select>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("city")));

s.selectByVisibleText("Bangalore");

System.out.println(s.getFirstSelectedOption().getAttribute("value"));
```

Output?

A. Bangalore

B. 1

C. 2

D. 3

**Answer: C**

Explanation: Visible text is Bangalore, but its corresponding value attribute is 2.

### Q30. `selectByValue()`

HTML:

```html
<select id="course">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/2)

</select>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("course")));
s.selectByValue("P");

System.out.println(s.getFirstSelectedOption().getText());
```

Output?

A. P

B. Python



**Answer: B**

Explanation: `selectByValue("P")` selects the option whose value attribute is P.

### Q31. `selectByIndex()`

HTML:

```html
<select id="course">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/4)

</select>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("course")));
s.selectByIndex(2);

System.out.println(s.getFirstSelectedOption().getText());
```

Output?



B. Python

C. SQL

D. IndexOutOfBoundsException

**Answer: C**

Explanation: `selectByIndex()` uses zero-based indexing.

### Q32. Multiple selection dropdown

HTML:

```html
<select id="skills" multiple>

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/6)

    <option value="2">Python</option>
    <option value="3">SQL</option>
</select>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("skills")));

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/7)

System.out.println(s.getAllSelectedOptions().size());
```

Output?

A. 0

B. 1

C. 2

D. 3

**Answer: C**

Explanation: Multiple-selection dropdowns allow more than one option to remain selected.

### Q33. `isMultiple()`

HTML:

```html
<select id="single">
    <option>Java</option>
</select>

<select id="multi" multiple>
    <option>Java</option>
</select>
```

Code:

```java
Select s1 = new Select(driver.findElement(By.id("single")));
Select s2 = new Select(driver.findElement(By.id("multi")));

System.out.println(s1.isMultiple());
System.out.println(s2.isMultiple());
```

Output?

A. true, true

B. false, true

C. true, false

D. false, false

**Answer: B**

Explanation: `isMultiple()` checks whether the HTML select element supports multiple selections.

### Q34. `deselectAll()`

HTML:

```html
<select id="skills" multiple>
    <option selected>Java</option>
    <option selected>Python</option>
</select>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("skills")));

s.deselectAll();

System.out.println(s.getAllSelectedOptions().size());
```

Output?

A. 2

B. 1

C. 0

D. Exception

**Answer: C**

Explanation: `deselectAll()` removes all selections from a multi-select dropdown.

### Q35. `deselectAll()` on a single-select dropdown

HTML:

```html
<select id="city">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/8)

</select>
```

Code:

```java

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/9)

s.deselectAll();
```

What happens?



B. All options get deselected.

C. UnsupportedOperationException.

D. NoSuchElementException.

**Answer: C**

Explanation: `deselectAll()` is not supported for single-selection dropdowns and throws `UnsupportedOperationException`.

### Q36. Dropdown option count

HTML:

```html
<select id="fruit">
    <option>Select</option>
    <option>Apple</option>
    <option>Mango</option>
    <option>Orange</option>
</select>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("fruit")));

System.out.println(s.getOptions().size());
```

Output?

A. 3

B. 4

C. 1

D. 0

**Answer: B**

Explanation: `getOptions()` returns all option elements, including the placeholder option.

### Q37. Selecting a non-existent option

HTML:

```html
<select id="city">
    <option>Chennai</option>
    <option>Bangalore</option>
</select>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("city")));

s.selectByVisibleText("Hyderabad");
```

What happens?

A. Hyderabad is automatically added.

B. NoSuchElementException.

C. InvalidSelectorException.

D. The first option is selected.

**Answer: B**

Explanation: Selenium cannot find an option with the requested visible text and throws `NoSuchElementException`.

### Q38. Dropdown with duplicate visible text

HTML:

```html
<select id="test">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/11)

</select>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("test")));

s.selectByVisibleText("Java");

System.out.println(
    s.getFirstSelectedOption().getAttribute("value")
);
```

What is the expected result?

A. 1

B. 2

C. 3

D. Exception

**Answer: A**

Explanation: For a single-select dropdown, the first matching option is selected when duplicate options have the same visible text.

### Q39. Using Select on a div-based dropdown

HTML:

```html
<div id="dropdown">
    <div>Java</div>
    <div>Python</div>
</div>
```

Code:

```java
Select s = new Select(driver.findElement(By.id("dropdown")));
```

What happens?

A. Select works normally.

B. UnexpectedTagNameException.

C. NoSuchElementException.

D. InvalidSelectorException.

**Answer: B**

Explanation: The Select constructor validates the tag name. A div is not a native HTML select element.

### Q40. Dynamic dropdown interaction

HTML:

```html
<select id="country">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/12)

</select>

<select id="state">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/13)

</select>
```

When India is selected, JavaScript dynamically adds states to the second dropdown.

Which approach is most reliable?

A. Immediately select the state after selecting India.

B. Use Thread.sleep(10000) always.

C. Use WebDriverWait to wait until the expected state option is present, then select it.

D. Refresh the page after selecting India.

**Answer: C**

Explanation: Dynamic dropdowns require synchronization. Explicit waits are preferable to fixed sleeps.

---

## Section 5: Advanced Selenium + TestNG scenarios (Q41-Q50)

### Q41. TestNG execution order

Code:

```java
@BeforeMethod
public void before() {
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
public void after() {
    System.out.println("After");
}
```

Which is the correct execution pattern?

A.

```text
Before
Test1
Test2
After
```

B.

```text
Before
Test1
After
Before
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

D. Random execution of all methods.

**Answer: B**

Explanation: `@BeforeMethod` and `@AfterMethod` execute around each test method.

### Q42. TestNG `priority`

Code:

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

Output?

A. A B C

B. B C A

C. C B A

D. Random

**Answer: B**

Explanation: Lower priority values execute first when the tests are otherwise eligible.

### Q43. TestNG dependency

Code:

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

What happens?

A. Both tests pass.

B. Dashboard executes normally.

C. Login fails and dashboard is skipped.

D. Dashboard executes before login.

**Answer: C**

Explanation: A dependent test is normally skipped when its dependency fails.

### Q44. `assertEquals()` with String

Code:

```java
String actual = "Selenium";

Assert.assertEquals(actual, "selenium");
```

What happens?

A. Pass

B. Fail

C. Skip

D. Compilation error

**Answer: B**

Explanation: String comparison through `assertEquals()` is case-sensitive.

### Q45. `assertAll()` behaviour

Code:

```java
@Test
public void test() {

    SoftAssert sa = new SoftAssert();

    sa.assertEquals(10, 20);
    sa.assertEquals("Java", "Python");

    sa.assertAll();
}
```

What happens?

A. Test passes because SoftAssert ignores failures.

B. Test fails at the first assertion.

C. Both assertions execute, then assertAll reports failures.

D. Second assertion never executes.

**Answer: C**

Explanation: `SoftAssert` collects assertion failures and reports them when `assertAll()` is called.

### Q46. StaleElementReferenceException

Code:

```java
WebElement button = driver.findElement(By.id("submit"));

driver.navigate().refresh();

button.click();
```

What is the likely result?

A. Successful click

B. StaleElementReferenceException

C. InvalidSelectorException

D. TimeoutException

**Answer: B**

Explanation: Refreshing replaces the document DOM. The previously located WebElement reference is stale.

### Q47. Implicit and explicit waits

Code:

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(20));

wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

Which statement is correct?

A. Explicit waits are not supported when implicit waits are configured.

B. Mixing implicit and explicit waits can cause unpredictable or unexpectedly long wait times.

C. Both waits always execute for exactly 30 seconds.

D. Implicit wait overrides all explicit waits.

**Answer: B**

Explanation: Selenium documentation discourages mixing implicit and explicit waits because their combined behaviour can produce unexpected timeout durations.

### Q48. TestNG `enabled=false`

Code:

```java
@Test
public void test1() {
    System.out.println("Test1");
}

@Test(enabled=false)
public void test2() {
    System.out.println("Test2");
}
```

What happens?

A. Both execute.

B. Only test1 executes.

C. Only test2 executes.

D. Both are skipped.

**Answer: B**

Explanation: `enabled=false` disables the test method.

### Q49. Dropdown and TestNG assertion

HTML:

```html
<select id="browser">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/14)

</select>
```

Code:

```java
@Test
public void browserTest() {

    Select s = new Select(
        driver.findElement(By.id("browser"))
    );

    s.selectByValue("firefox");

    Assert.assertEquals(
        s.getFirstSelectedOption().getText(),
        "Chrome"
    );
}
```

What is the result?

A. Pass

B. Fail

C. Skip

D. Exception

**Answer: B**

Explanation: Firefox is selected, so the actual visible text is Firefox, not Chrome.

### Q50. Advanced combined interaction

HTML:

```html
<form id="registration">

    <input type="radio" name="gender" value="male">

    <input type="radio" name="gender" value="female">

    <input type="checkbox" id="terms">

    <select id="country">

![](chatgpt-widget:5212e315-a831-4451-bca0-f9e8f1ea879c/15)

    </select>

    <button type="submit">Register</button>

</form>
```

Code:

```java
@Test
public void registrationTest() {

    driver.findElement(
        By.cssSelector("input[value='female']")
    ).click();

    WebElement terms =
        driver.findElement(By.id("terms"));

    if(!terms.isSelected()) {
        terms.click();
    }

    Select country = new Select(
        driver.findElement(By.id("country"))
    );

    country.selectByValue("usa");

    Assert.assertTrue(
        driver.findElement(
            By.cssSelector("input[value='female']")
        ).isSelected()
    );

    Assert.assertTrue(terms.isSelected());

    Assert.assertEquals(
        country.getFirstSelectedOption().getText(),
        "USA"
    );
}
```

What happens?

A. All assertions pass.

B. First assertion fails.

C. Second assertion fails.

D. Third assertion fails.

**Answer: A**

Explanation:

1. Female radio button is selected.
2. Terms checkbox is selected if it was unchecked.
3. USA is selected using its value attribute.
4. All three assertions evaluate to true.

---

## Quick revision: Important Selenium methods

| Method | Purpose |
| --- | --- |
| `click()` | Click an element |
| `sendKeys()` | Enter text |
| `clear()` | Clear editable input |
| `getText()` | Get visible text |
| `getAttribute()` | Get attribute/current property value |
| `getDomProperty()` | Get current DOM property |
| `isDisplayed()` | Check visibility |
| `isEnabled()` | Check enabled state |
| `isSelected()` | Check selection state |
| `getOptions()` | Get all dropdown options |
| `getFirstSelectedOption()` | Get first selected option |
| `getAllSelectedOptions()` | Get all selected options |
| `selectByIndex()` | Select by zero-based index |
| `selectByValue()` | Select by value attribute |
| `selectByVisibleText()` | Select by displayed text |
| `deselectAll()` | Deselect all options in multiselect |

## TestNG annotations to remember

| Annotation | Execution |
| --- | --- |
| `@BeforeSuite` | Once before suite |
| `@BeforeTest` | Before test tag in XML |
| `@BeforeClass` | Before first method in class |
| `@BeforeMethod` | Before each test method |
| `@Test` | Test execution |
| `@AfterMethod` | After each test method |
| `@AfterClass` | After all methods in class |
| `@AfterTest` | After test tag |
| `@AfterSuite` | Once after suite |

---

**Exam tip:** Pay particular attention to `getText()` vs `getAttribute("value")`, zero-based dropdown indexing, `deselectAll()` restrictions, checkbox toggle behaviour, radio grouping, TestNG dependencies, and stale element exceptions. These concepts are particularly useful for tricky code-output questions.

### ChatGPT

# Selenium WebDriver - Web Table Interactions: 20 Advanced MCQs

(Infosys assessment preparation) (Advanced · Code & Output Based)

Topics covered:

1. HTML table structure (`table`, `thead`, `tbody`, `tr`, `th`, `td`)
2. Row and column counting
3. Extracting cell values
4. Dynamic row and column indexing
5. XPath axes and table navigation
6. Finding data using loops
7. Handling pagination and dynamic tables
8. TestNG assertions with web tables

**Q1. Count the number of rows**

Consider this HTML:

```html
<table id="students">
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>
    <tr>
        <td>Arun</td>
        <td>22</td>
    </tr>
    <tr>
        <td>Rahul</td>
        <td>23</td>
    </tr>
    <tr>
        <td>Kiran</td>
        <td>21</td>
    </tr>
</table>
```

Java code:

```java
WebElement table = driver.findElement(By.id("students"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

System.out.println(rows.size());
```

What is the output?

A. 3

B. 4

C. 6

D. 2

**Answer: B - 4**

Explanation: There are four `tr` elements, including the header row.

---

**Q2. Count the number of columns**

HTML:

```html
<table id="emp">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Salary</th>
        <th>Department</th>
    </tr>
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>40000</td>
        <td>IT</td>
    </tr>
</table>
```

Java:

```java
WebElement table = driver.findElement(By.id("emp"));

WebElement firstRow =
    table.findElement(By.tagName("tr"));

List<WebElement> columns =
    firstRow.findElements(By.tagName("th"));

System.out.println(columns.size());
```

Output?

A. 2

B. 3

C. 4

D. 8

**Answer: C - 4**

Explanation: The first row contains four header cells (`th`).

---

**Q3. Extract a specific cell**

HTML:

```html
<table id="marks">
    <tr>
        <th>Name</th>
        <th>Maths</th>
        <th>Science</th>
    </tr>
    <tr>
        <td>Arun</td>
        <td>90</td>
        <td>85</td>
    </tr>
    <tr>
        <td>Rahul</td>
        <td>80</td>
        <td>95</td>
    </tr>
</table>
```

Java:

```java
WebElement table = driver.findElement(By.id("marks"));

List<WebElement> rows =
    table.findElements(By.tagName("tr"));

WebElement row = rows.get(2);

List<WebElement> cells =
    row.findElements(By.tagName("td"));

System.out.println(cells.get(1).getText());
```

Output?

A. Rahul

B. 80

C. 95

D. 85

**Answer: B - 80**

Explanation:

- `rows.get(2)` selects the third row (Rahul).
- `cells.get(1)` selects the second data cell (Maths = 80).

---

**Q4. XPath indexing**

HTML:

```html
<table id="employee">
    <tr>
        <td>101</td>
        <td>Arun</td>
    </tr>
    <tr>
        <td>102</td>
        <td>Rahul</td>
    </tr>
    <tr>
        <td>103</td>
        <td>Kiran</td>
    </tr>
</table>
```

Java:

```java
String name = driver.findElement(
    By.xpath("//table[@id='employee']/tr[2]/td[2]")
).getText();

System.out.println(name);
```

Output?

A. Arun

B. Rahul

C. Kiran

D. 102

**Answer: B - Rahul**

Explanation: XPath positions start at 1, unlike Java List indexing, which starts at 0.

---

**Q5. Difference between Java indexing and XPath indexing**

HTML:

```html
<table id="data">
    <tr><td>A</td></tr>
    <tr><td>B</td></tr>
    <tr><td>C</td></tr>
</table>
```

Java:

```java
List<WebElement> rows =
    driver.findElements(
        By.xpath("//table[@id='data']//tr")
    );

System.out.println(rows.get(1).getText());
```

Output?

A. A

B. B

C. C

D. IndexOutOfBoundsException

**Answer: B - B**

Explanation: Java List indexing starts from zero. `get(1)` returns the second row.

---

**Q6. Nested loop - print complete table**

HTML:

```html
<table id="data">
    <tr>
        <td>A</td>
        <td>B</td>
    </tr>
    <tr>
        <td>C</td>
        <td>D</td>
    </tr>
</table>
```

Java:

```java
List<WebElement> rows =
    driver.findElements(By.xpath("//table[@id='data']//tr"));

for(WebElement row : rows) {

    List<WebElement> cells =
        row.findElements(By.tagName("td"));

    for(WebElement cell : cells) {
        System.out.print(cell.getText() + " ");
    }

    System.out.println();
}
```

Output?

A.

```text
A B
C D
```

B.

```text
A
B
C
D
```

C.

```text
A B C D
```

D. Compilation error

**Answer: A**

Explanation: Outer loop iterates through rows, inner loop iterates through cells in each row.

---

**Q7. Find employee salary by name**

HTML:

```html
<table id="emp">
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
        <td>Rahul</td>
        <td>45000</td>
    </tr>
    <tr>
        <td>103</td>
        <td>Kiran</td>
        <td>50000</td>
    </tr>
</table>
```

Java:

```java
String salary = driver.findElement(
    By.xpath("//table[@id='emp']//tr[td[normalize-space()='Rahul']]/td[3]")
).getText();

System.out.println(salary);
```

Output?

A. 30000

B. 45000

C. 50000

D. Rahul

**Answer: B - 45000**

Explanation: The XPath locates the row containing Rahul and then selects its third cell.

---

**Q8. Count only data rows**

HTML:

```html
<table id="students">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
        </tr>
    </thead>

    <tbody>
        <tr><td>1</td><td>A</td></tr>
        <tr><td>2</td><td>B</td></tr>
        <tr><td>3</td><td>C</td></tr>
    </tbody>
</table>
```

Java:

```java
int count = driver.findElements(
    By.xpath("//table[@id='students']/tbody/tr")
).size();

System.out.println(count);
```

Output?

A. 2

B. 3

C. 4

D. 1

**Answer: B - 3**

Explanation: The XPath specifically selects `tr` elements inside `tbody`, excluding the header.

---

**Q9. Using `following-sibling`**

HTML:

```html
<table id="emp">
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>IT</td>
    </tr>
    <tr>
        <td>102</td>
        <td>Rahul</td>
        <td>HR</td>
    </tr>
</table>
```

Java:

```java
String result = driver.findElement(
    By.xpath("//td[text()='Arun']/following-sibling::td[2]")
).getText();

System.out.println(result);
```

Output?

A. 101

B. Arun

C. IT

D. HR

**Answer: C - IT**

Explanation: `following-sibling::td[2]` selects the second following sibling cell relative to Arun.

---

**Q10. Using `preceding-sibling`**

HTML:

```html
<table>
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td>IT</td>
    </tr>
</table>
```

Java:

```java
String result = driver.findElement(
    By.xpath("//td[text()='IT']/preceding-sibling::td[1]")
).getText();

System.out.println(result);
```

Output?

A. 101

B. Arun

C. IT

D. Empty string

**Answer: B - Arun**

Explanation: The nearest preceding sibling of IT is Arun.

---

**Q11. `findElement()` versus `findElements()`**

HTML:

```html
<table id="data">
    <tr><td>A</td></tr>
    <tr><td>B</td></tr>
</table>
```

Java:

```java
List<WebElement> cells = driver.findElements(
    By.xpath("//table[@id='data']//td")
);

System.out.println(cells.get(5).getText());
```

What happens?

A. A

B. B

C. NoSuchElementException

D. IndexOutOfBoundsException

**Answer: D - IndexOutOfBoundsException**

Explanation: `findElements()` returns two elements. Valid indices are 0 and 1. Accessing index 5 causes a Java `IndexOutOfBoundsException`.

---

**Q12. Table cell text with whitespace**

HTML:

```html
<table id="data">
    <tr>
        <td>  Selenium   WebDriver  </td>
    </tr>
</table>
```

Java:

```java
String value = driver.findElement(
    By.xpath("//table[@id='data']//td")
).getText();

System.out.println(value.trim());
```

What is the most likely output?

A. `Selenium WebDriver`

B. `Selenium   WebDriver`

C. `Selenium   WebDriver`

D. Empty string

**Answer: A**

Explanation: WebDriver's `getText()` returns rendered text with whitespace normalization. `trim()` removes leading and trailing whitespace.

---

**Q13. Finding a row based on cell value**

HTML:

```html
<table id="products">
    <tr>
        <td>101</td>
        <td>Laptop</td>
        <td>50000</td>
    </tr>
    <tr>
        <td>102</td>
        <td>Mobile</td>
        <td>20000</td>
    </tr>
    <tr>
        <td>103</td>
        <td>Tablet</td>
        <td>15000</td>
    </tr>
</table>
```

Java:

```java
List<WebElement> rows =
    driver.findElements(By.xpath("//table[@id='products']/tr"));

for(WebElement row : rows) {

    if(row.getText().contains("Mobile")) {
        System.out.println(
            row.findElements(By.tagName("td"))
               .get(2).getText()
        );
    }
}
```

Output?

A. 50000

B. 20000

C. 15000

D. Mobile

**Answer: B - 20000**

Explanation: The loop finds the row containing Mobile and extracts its third cell.

---

**Q14. Using `last()` in XPath**

HTML:

```html
<table id="emp">
    <tr><td>101</td><td>Arun</td></tr>
    <tr><td>102</td><td>Rahul</td></tr>
    <tr><td>103</td><td>Kiran</td></tr>
</table>
```

Java:

```java
String name = driver.findElement(
    By.xpath("//table[@id='emp']//tr[last()]/td[2]")
).getText();

System.out.println(name);
```

Output?

A. Arun

B. Rahul

C. Kiran

D. 103

**Answer: C - Kiran**

Explanation: `last()` identifies the last matching row in the selected node set.

---

**Q15. Find the highest salary**

HTML:

```html
<table id="emp">
    <tr><td>Arun</td><td>30000</td></tr>
    <tr><td>Rahul</td><td>50000</td></tr>
    <tr><td>Kiran</td><td>40000</td></tr>
</table>
```

Java:

```java
List<WebElement> rows =
    driver.findElements(By.xpath("//table[@id='emp']/tr"));

int max = 0;

for(WebElement row : rows) {

    int salary = Integer.parseInt(
        row.findElements(By.tagName("td"))
           .get(1).getText()
    );

    if(salary > max) {
        max = salary;
    }
}

System.out.println(max);
```

Output?

A. 30000

B. 40000

C. 50000

D. 120000

**Answer: C - 50000**

Explanation: The loop extracts each salary, converts it into an integer and maintains the maximum value.

---

**Q16. Table with `th` and `td`**

HTML:

```html
<table id="data">
    <tr>
        <th>ID</th>
        <th>Name</th>
    </tr>
    <tr>
        <td>101</td>
        <td>Arun</td>
    </tr>
</table>
```

Java:

```java
List<WebElement> cells =
    driver.findElements(
        By.xpath("//table[@id='data']//td")
    );

System.out.println(cells.size());
```

Output?

A. 2

B. 4

C. 3

D. 1

**Answer: A - 2**

Explanation: The XPath selects only `td` elements. Header cells (`th`) are excluded.

---

**Q17. Clicking a button inside a particular row**

HTML:

```html
<table id="emp">
    <tr>
        <td>101</td>
        <td>Arun</td>
        <td><button>Edit</button></td>
    </tr>

    <tr>
        <td>102</td>
        <td>Rahul</td>
        <td><button>Edit</button></td>
    </tr>
</table>
```

Which XPath clicks Rahul's Edit button?

A.

```java
//button[text()='Edit']
```

B.

```java
//tr[td[text()='Rahul']]//button
```

C.

```java
//td[text()='Rahul']/button
```

D.

```java
//tr[2]/td[2]
```

**Answer: B**

Explanation: First identify the row containing Rahul, then locate the button inside that row. Option A could select the first Edit button instead.

---

**Q18. Dynamic table and explicit wait**

HTML initially:

```html
<table id="orders">
    <tbody>
        <tr>
            <td>Loading...</td>
        </tr>
    </tbody>
</table>
```

After an API response, the table becomes:

```html
<table id="orders">
    <tbody>
        <tr><td>101</td><td>Completed</td></tr>
        <tr><td>102</td><td>Pending</td></tr>
    </tbody>
</table>
```

Which approach is best to wait for the completed order?

A.

```java
Thread.sleep(10000);
```

B.

```java
new WebDriverWait(driver, Duration.ofSeconds(10))
    .until(ExpectedConditions.textToBePresentInElementLocated(
        By.xpath("//table[@id='orders']"),
        "Completed"
    ));
```

C.

```java
driver.navigate().refresh();
```

D.

```java
driver.findElement(By.id("orders")).click();
```

**Answer: B**

Explanation: `textToBePresentInElementLocated()` waits until the expected text appears within the table.

---

**Q19. Pagination and table data**

Suppose a table displays 5 records per page. There are 20 total records and 4 pages.

Java:

```java
int totalRows = 0;

for(int page = 1; page <= 4; page++) {

    List<WebElement> rows =
        driver.findElements(
            By.xpath("//table[@id='data']/tbody/tr")
        );

    totalRows += rows.size();

    if(page < 4) {
        driver.findElement(By.id("next")).click();

        new WebDriverWait(driver, Duration.ofSeconds(10))
            .until(ExpectedConditions.stalenessOf(rows.get(0)));
    }
}

System.out.println(totalRows);
```

Assuming each page loads exactly 5 new rows and the old DOM is replaced, what is the output?

A. 5

B. 15

C. 20

D. 4

**Answer: C - 20**

Explanation:

- Page 1: 5 rows
- Page 2: 5 rows
- Page 3: 5 rows
- Page 4: 5 rows

Total = 20.

The stale-element wait synchronizes with replacement of the old page's row.

---

**Q20. Advanced combined table interaction with TestNG**

HTML:

```html
<table id="employees">
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Department</th>
            <th>Action</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>101</td>
            <td>Arun</td>
            <td>IT</td>
            <td><button>Delete</button></td>
        </tr>

        <tr>
            <td>102</td>
            <td>Rahul</td>
            <td>HR</td>
            <td><button>Delete</button></td>
        </tr>

        <tr>
            <td>103</td>
            <td>Kiran</td>
            <td>Finance</td>
            <td><button>Delete</button></td>
        </tr>
    </tbody>
</table>
```

Java:

```java
@Test
public void tableTest() {

    List<WebElement> rows = driver.findElements(
        By.xpath("//table[@id='employees']/tbody/tr")
    );

    int count = 0;

    for(WebElement row : rows) {

        List<WebElement> cells =
            row.findElements(By.tagName("td"));

        if(cells.get(2).getText().equals("HR")) {

            System.out.println(cells.get(1).getText());

            cells.get(3)
                 .findElement(By.tagName("button"))
                 .click();

            count++;
        }
    }

    Assert.assertEquals(count, 1);
}
```

Assume clicking Delete does not remove the row. What is the output and test result?

A.

```text
Rahul
```

Test passes.

B.

```text
Arun
Rahul
Kiran
```

Test passes.

C.

```text
Rahul
```

Test fails.

D. StaleElementReferenceException.

**Answer: A - Rahul, Test passes.**

Explanation:

1. The loop iterates through all three employee rows.
2. It checks the third cell (Department).
3. Only Rahul belongs to HR.
4. Rahul is printed and his Delete button is clicked.
5. `count` becomes 1.
6. `Assert.assertEquals(1, 1)` passes.

---

## Final revision: Important XPath expressions for web tables

| Requirement | XPath |
| --- | --- |
| All table rows | `//table[@id='data']//tr` |
| All data cells | `//table[@id='data']//td` |
| All header cells | `//table[@id='data']//th` |
| Second row | `//table[@id='data']//tr[2]` |
| Third column | `//table[@id='data']//tr/td[3]` |
| Last row | `//table[@id='data']//tr[last()]` |
| Row containing Rahul | `//tr[td='Rahul']` |
| Rahul's salary | `//tr[td='Rahul']/td[3]` |
| Next sibling cell | `//td[text()='Arun']/following-sibling::td[1]` |
| Previous sibling cell | `//td[text()='IT']/preceding-sibling::td[1]` |
| Button inside Rahul's row | `//tr[td='Rahul']//button` |

**Five tricky concepts to master for the exam:**

1. XPath indexing starts at 1; Java List indexing starts at 0.
2. `findElements()` returns an empty list when no element matches; it does not throw `NoSuchElementException`.
3. `tr` counts rows, while `td` and `th` identify different cell types.
4. After pagination or DOM replacement, old WebElement references may become stale.
5. Always scope your XPath to the correct table. Multiple tables on the same page can otherwise return incorrect results.

### ChatGPT

# Selenium WebDriver - Frames Interaction: 30 Advanced & Tricky MCQs

(Infosys assessment preparation) (Advanced level)

**Scope strictly limited to:**

1. Master HTML page and individual frame HTML pages.
2. Accessing frames using name.
3. Accessing frames using index.
4. `parentFrame()` interaction.
5. Nested frames and switching between parent and child frames.
6. WebElement interactions inside frames.
7. Exceptions, TestNG assertions and code-output questions.

**Important:** No questions on `defaultContent()`.

---

## Section 1: Understanding frames and switching (Q1-Q8)

### Q1. Understanding parentFrame()

HTML master page:

```html
<html>
<body>
    <iframe name="frame1" src="frame1.html"></iframe>
</body>
</html>
```

Java:

```java
driver.switchTo().frame("frame1");

System.out.println(
    driver.getTitle()
);

driver.switchTo().parentFrame();

System.out.println(
    driver.getTitle()
);
```

What happens?

A. Both titles belong to frame1.

B. First title belongs to frame1, second belongs to master page.

C. Both titles belong to master page.

D. NoSuchFrameException.

**Answer: B**

Explanation: `parentFrame()` switches from the current frame to its immediate parent browsing context.

### Q2. Parent frame of a top-level page

Java:

```java
driver.get("https://example.com");

driver.switchTo().parentFrame();

System.out.println(driver.getTitle());
```

What happens?

A. NoSuchFrameException.

B. WebDriver switches to a nonexistent parent.

C. WebDriver remains in the top-level browsing context.

D. StaleElementReferenceException.

**Answer: C**

Explanation: When already in the top-level browsing context, there is no parent frame to switch to. The current context remains unchanged.

### Q3. Frame switching using name

HTML:

```html
<iframe name="loginFrame" src="login.html"></iframe>
<iframe name="paymentFrame" src="payment.html"></iframe>
```

Java:

```java
driver.switchTo().frame("loginFrame");

driver.switchTo().parentFrame();

driver.switchTo().frame("paymentFrame");

System.out.println("Success");
```

What is the output if both frames exist and are accessible?

A. Success

B. NoSuchFrameException

C. InvalidSelectorException

D. StaleElementReferenceException

**Answer: A**

Explanation: First, WebDriver enters loginFrame, returns to its parent, and then enters paymentFrame.

### Q4. Parent-child relationship

HTML:

```html
<iframe name="parent">
    <iframe name="child"></iframe>
</iframe>
```

Java:

```java
driver.switchTo().frame("parent");
driver.switchTo().frame("child");

driver.switchTo().parentFrame();

driver.findElement(By.id("parentElement")).click();
```

Assume `parentElement` exists in the parent frame. What happens?

A. Click succeeds.

B. NoSuchElementException.

C. NoSuchFrameException.

D. ElementNotInteractableException.

**Answer: A**

Explanation: `parentFrame()` moves from child to its immediate parent frame.

### Q5. Parent frame called twice

HTML:

```text
Master Page
    |
    |-- Frame A
           |
           |-- Frame B
                  |
                  |-- Frame C
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");
driver.switchTo().frame("C");

driver.switchTo().parentFrame();
driver.switchTo().parentFrame();
```

Where is WebDriver now?

A. Master page

B. Frame A

C. Frame B

D. Frame C

**Answer: B**

Explanation:

- Initially in C.
- First `parentFrame()` → B.
- Second `parentFrame()` → A.

### Q6. Parent frame and element visibility

HTML:

```html
<iframe name="frame1">
    <input id="username">
</iframe>
```

Java:

```java
driver.switchTo().frame("frame1");

driver.switchTo().parentFrame();

driver.findElement(By.id("username")).sendKeys("Admin");
```

What happens?

A. Text entered successfully.

B. NoSuchElementException.

C. NoSuchFrameException.

D. InvalidSelectorException.

**Answer: B**

Explanation: After switching to the parent, WebDriver cannot directly locate elements inside the child frame.

### Q7. Switching back and forth

HTML:

```html
<iframe name="frame1">
    <input id="name">
</iframe>
```

Java:

```java
driver.switchTo().frame("frame1");

driver.findElement(By.id("name")).sendKeys("Arun");

driver.switchTo().parentFrame();

driver.switchTo().frame("frame1");

System.out.println(
    driver.findElement(By.id("name")).getAttribute("value")
);
```

Output?

A. Empty string

B. Arun

C. null

D. NoSuchElementException

**Answer: B**

Explanation: Switching between frames does not clear the input value. The value remains in the frame's DOM.

### Q8. Parent frame with nested frames

HTML structure:

```text
Master
  |
  |-- Frame A
        |
        |-- Frame B
        |
        |-- Frame C
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");

driver.switchTo().parentFrame();

driver.switchTo().frame("C");
```

What is the final frame context?

A. Master

B. Frame A

C. Frame B

D. Frame C

**Answer: D**

Explanation: The sequence is A → B → A → C.

---

## Section 2: Advanced parentFrame() code-output questions (Q9-Q18)

### Q9. Frame switching and multiple parent calls

HTML:

```text
Master
  |
  |-- A
        |
        |-- B
              |
              |-- C
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");
driver.switchTo().frame("C");

driver.switchTo().parentFrame();

driver.findElement(By.id("bElement")).click();

driver.switchTo().parentFrame();

driver.findElement(By.id("aElement")).click();
```

Assume both elements exist in their respective frames. What happens?

A. Both clicks succeed.

B. First click succeeds, second fails.

C. First click fails, second succeeds.

D. Both clicks fail.

**Answer: A**

Explanation:

- First parent switch moves C → B.
- `bElement` is located in B.
- Second parent switch moves B → A.
- `aElement` is located in A.

### Q10. Parent frame after switching using index

HTML:

```html
<iframe src="a.html"></iframe>
<iframe src="b.html"></iframe>
<iframe src="c.html"></iframe>
```

Java:

```java
driver.switchTo().frame(2);

driver.switchTo().parentFrame();

driver.switchTo().frame(0);

System.out.println("Completed");
```

Output?

A. Completed

B. NoSuchFrameException

C. StaleElementReferenceException

D. InvalidSelectorException

**Answer: A**

Explanation: Frame indices are zero-based. Index 2 selects the third frame. Parent switching returns to the master page, and index 0 selects the first frame.

### Q11. Parent frame called three times

HTML:

```text
Master
  |
  |-- A
        |
        |-- B
              |
              |-- C
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");
driver.switchTo().frame("C");

driver.switchTo().parentFrame();
driver.switchTo().parentFrame();
driver.switchTo().parentFrame();

driver.findElement(By.id("masterElement")).click();
```

What happens if `masterElement` exists only in the master page?

A. Click succeeds.

B. NoSuchElementException.

C. NoSuchFrameException.

D. ElementClickInterceptedException.

**Answer: A**

Explanation: Three parent switches move C → B → A → Master.

### Q12. Incorrect parent navigation

HTML:

```text
Master
  |
  |-- Frame A
        |
        |-- Frame B
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");

driver.switchTo().parentFrame();

driver.findElement(By.id("masterElement")).click();
```

Assume `masterElement` exists only in Master. What happens?

A. Click succeeds.

B. NoSuchElementException.

C. NoSuchFrameException.

D. Compilation error.

**Answer: B**

Explanation: One `parentFrame()` call from B moves only to A, not directly to Master.

### Q13. Frame index changes

HTML:

```html
<iframe name="first"></iframe>
<iframe name="second"></iframe>
```

Java:

```java
driver.switchTo().frame(1);

driver.switchTo().parentFrame();

driver.switchTo().frame(1);

System.out.println("Done");
```

What is the result?

A. Done

B. NoSuchFrameException

C. InvalidSelectorException

D. StaleElementReferenceException

**Answer: A**

Explanation: The second frame is selected, then WebDriver returns to its parent. Index 1 is still a valid frame index.

### Q14. Parent frame and WebElement reference

Java:

```java
driver.switchTo().frame("frame1");

WebElement input =
    driver.findElement(By.id("username"));

driver.switchTo().parentFrame();

driver.switchTo().frame("frame1");

input.sendKeys("Admin");
```

Assume the frame and its DOM have not changed. What happens?

A. Always StaleElementReferenceException.

B. Text entry can succeed because the same DOM element is still valid.

C. NoSuchFrameException.

D. Compilation error.

**Answer: B**

Explanation: Merely switching out of and back into a frame does not necessarily invalidate the existing WebElement reference. It can still be used if the underlying element remains attached to the same document.

### Q15. Parent frame and frame identification

HTML:

```html
<iframe name="outer">
    <iframe name="inner"></iframe>
</iframe>
```

Java:

```java
driver.switchTo().frame("outer");

driver.switchTo().frame("inner");

driver.switchTo().parentFrame();

driver.switchTo().frame("inner");

System.out.println("Success");
```

Output?

A. Success

B. NoSuchFrameException

C. NoSuchElementException

D. InvalidSelectorException

**Answer: A**

Explanation: After moving from inner to outer, the inner frame is again accessible as a child of outer.

### Q16. Switching parent inside a loop

HTML:

```text
Master
  |
  |-- A
        |
        |-- B
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");

for(int i = 0; i < 2; i++) {
    driver.switchTo().parentFrame();
}
```

Where is WebDriver after the loop?

A. B

B. A

C. Master

D. Unknown frame

**Answer: C**

Explanation:

- First iteration: B → A.
- Second iteration: A → Master.

### Q17. Parent frame and button interaction

HTML:

```html
<iframe name="frame1">
    <button id="submit">Submit</button>
</iframe>
```

Java:

```java
driver.switchTo().frame("frame1");

WebElement btn = driver.findElement(By.id("submit"));

driver.switchTo().parentFrame();

btn.click();
```

Assume the DOM has not changed. Which statement is correct?

A. The button reference is automatically invalidated by parentFrame().

B. The click can succeed because the element reference still points to the same frame element.

C. NoSuchElementException must occur.

D. The button moves into the parent frame.

**Answer: B**

Explanation: Switching context alone does not detach the element from its document. A previously acquired WebElement reference can remain usable.

### Q18. Parent navigation and incorrect frame index

HTML:

```html
<iframe name="A"></iframe>
<iframe name="B"></iframe>
```

Java:

```java
driver.switchTo().frame("A");

driver.switchTo().parentFrame();

driver.switchTo().frame(5);
```

What happens?

A. Frame B is selected.

B. NoSuchFrameException.

C. Index 5 selects the sixth frame.

D. StaleElementReferenceException.

**Answer: B**

Explanation: Only two frames exist, with indices 0 and 1. Index 5 is invalid.

---

## Section 3: Nested frames, synchronization and exceptions (Q19-Q26)

### Q19. Explicit wait for a child frame

HTML:

```html
<iframe name="parentFrame">
    <iframe name="childFrame"></iframe>
</iframe>
```

The child frame loads dynamically.

Which is the best approach?

A.

```java
driver.switchTo().frame("parentFrame");
driver.switchTo().frame("childFrame");
```

B.

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(
    By.name("parentFrame")
));

wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(
    By.name("childFrame")
));
```

C.

```java
driver.switchTo().parentFrame();
```

D.

```java
driver.findElement(By.name("childFrame")).click();
```

**Answer: B**

Explanation: The explicit wait ensures that each frame is available before switching into it. The second frame is searched relative to the currently selected parent frame.

### Q20. Parent frame after a failed child switch

HTML:

```html
<iframe name="parent">
    <iframe name="child"></iframe>
</iframe>
```

Java:

```java
driver.switchTo().frame("parent");

try {
    driver.switchTo().frame("invalidChild");
}
catch(NoSuchFrameException e) {
    System.out.println("Frame not found");
}

driver.switchTo().parentFrame();

System.out.println("Parent reached");
```

Assuming the parent frame was successfully selected, what is printed?

A.

```text
Frame not found
Parent reached
```

B.

```text
Parent reached
```

C. Only `Frame not found`

D. Unhandled exception

**Answer: A**

Explanation: The failed child switch throws `NoSuchFrameException`. The current context remains the parent frame, so `parentFrame()` returns to the master page.

### Q21. Frame locator using WebElement

HTML:

```html
<iframe id="frame1" name="login"></iframe>
```

Java:

```java
WebElement frameElement =
    driver.findElement(By.id("frame1"));

driver.switchTo().frame(frameElement);

driver.switchTo().parentFrame();

driver.switchTo().frame(frameElement);

System.out.println("Entered again");
```

What happens if the frame DOM element remains unchanged?

A. Entered again

B. NoSuchFrameException

C. StaleElementReferenceException

D. InvalidSelectorException

**Answer: A**

Explanation: The same WebElement can be used again when it remains attached to the DOM.

### Q22. Frame loading after parent navigation

HTML:

```text
Master
  |
  |-- Frame A
        |
        |-- Frame B
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");

driver.switchTo().parentFrame();

driver.findElement(By.id("aButton")).click();

driver.switchTo().parentFrame();

driver.switchTo().frame("A");
driver.switchTo().frame("B");

driver.findElement(By.id("bButton")).click();
```

Assume both buttons exist and are interactable. Result?

A. Both clicks succeed.

B. Only A button succeeds.

C. Only B button succeeds.

D. NoSuchFrameException.

**Answer: A**

Explanation: The code correctly navigates B → A → Master → A → B.

### Q23. Parent frame and TestNG assertion

HTML:

```html
<iframe name="frame1">
    <p id="message">Hello</p>
</iframe>
```

Java:

```java
@Test
public void testFrame() {

    driver.switchTo().frame("frame1");

    String text = driver.findElement(
        By.id("message")
    ).getText();

    driver.switchTo().parentFrame();

    Assert.assertEquals(text, "Hello");
}
```

What is the result?

A. Pass

B. Fail

C. Skip

D. NoSuchFrameException

**Answer: A**

Explanation: The String value is extracted before switching to the parent. Switching context does not change the already stored String.

### Q24. Parent frame and stale reference after refresh

Java:

```java
driver.switchTo().frame("frame1");

WebElement button =
    driver.findElement(By.id("submit"));

driver.switchTo().parentFrame();

driver.navigate().refresh();

driver.switchTo().frame("frame1");

button.click();
```

What is the likely result?

A. Successful click

B. StaleElementReferenceException

C. NoSuchFrameException

D. InvalidSelectorException

**Answer: B**

Explanation: Refresh replaces the page DOM. The previously stored button reference becomes stale.

### Q25. Multiple frames with identical names

HTML:

```html
<iframe name="content"></iframe>
<iframe name="content"></iframe>
```

Java:

```java
driver.switchTo().frame("content");
```

Which statement is correct?

A. Both frames are selected simultaneously.

B. WebDriver selects the first matching frame in the relevant context.

C. Selenium always throws NoSuchFrameException.

D. Both frames are merged.

**Answer: B**

Explanation: When multiple frames share the same name, name-based switching selects the first matching frame in the current browsing context. Use a more specific locator to avoid ambiguity.

### Q26. Parent frame inside nested frame with explicit wait

HTML:

```text
Master
  |
  |-- A
        |
        |-- B
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");

driver.switchTo().parentFrame();

new WebDriverWait(driver, Duration.ofSeconds(10))
    .until(ExpectedConditions.visibilityOfElementLocated(
        By.id("parentElement")
    ));

System.out.println("Visible");
```

Assume `parentElement` is visible inside A. What is the output?

A. Visible

B. TimeoutException

C. NoSuchFrameException

D. StaleElementReferenceException

**Answer: A**

Explanation: After `parentFrame()`, the active browsing context is A. The explicit wait locates the element within A.

---

## Section 4: Expert-level combined code questions (Q27-Q30)

### Q27. Trace the frame hierarchy

HTML:

```text
Master
  |
  |-- A
        |
        |-- B
              |
              |-- C
```

Java:

```java
driver.switchTo().frame("A");

driver.switchTo().frame("B");

driver.switchTo().frame("C");

driver.switchTo().parentFrame();

driver.switchTo().parentFrame();

driver.findElement(By.id("elementB")).click();

driver.switchTo().parentFrame();

driver.findElement(By.id("elementMaster")).click();
```

Assume `elementB` exists in B and `elementMaster` exists in Master. What happens?

A. Both clicks succeed.

B. First click succeeds, second fails.

C. First click fails, second succeeds.

D. Both fail.

**Answer: A**

Explanation:

| Operation | Current context |
| --- | --- |
| Enter A | A |
| Enter B | B |
| Enter C | C |
| Parent | B |
| Parent | A |
| Click elementB | Fails |

Correction to trace: The actual first click fails because WebDriver is in A, not B. Execution stops there, so the second click is never reached.

**Correct answer: C is not correct either. The correct answer is that the first click fails and the second is not executed.**

### Q28. Frame context after parentFrame() in a TestNG method

HTML:

```text
Master
  |
  |-- A
        |
        |-- B
```

Java:

```java
@Test
public void frameTest() {

    driver.switchTo().frame("A");

    driver.switchTo().frame("B");

    driver.switchTo().parentFrame();

    Assert.assertTrue(
        driver.findElement(By.id("aElement")).isDisplayed()
    );

    driver.switchTo().parentFrame();

    Assert.assertTrue(
        driver.findElement(By.id("masterElement")).isDisplayed()
    );
}
```

Assuming both elements are visible in their respective frames, what happens?

A. Both assertions pass.

B. First assertion fails.

C. Second assertion fails.

D. Both assertions fail.

**Answer: A**

Explanation:

- First parent switch: B → A.
- `aElement` is found in A.
- Second parent switch: A → Master.
- `masterElement` is found in Master.

### Q29. Parent frame with a nested frame loop

HTML:

```text
Master
  |
  |-- A
        |
        |-- B
```

Java:

```java
driver.switchTo().frame("A");
driver.switchTo().frame("B");

for(int i = 0; i < 3; i++) {
    driver.switchTo().parentFrame();
}

System.out.println(
    driver.findElement(By.id("masterElement")).isDisplayed()
);
```

What is the result?

A. true

B. false

C. NoSuchElementException

D. NoSuchFrameException

**Answer: A**

Explanation:

- First iteration: B → A.
- Second iteration: A → Master.
- Third iteration: remains Master.
- The master element is located successfully.

### Q30. Complex nested frame interaction

HTML:

```text
Master
  |
  |-- Frame A
        |
        |-- Frame B
              |
              |-- Frame C
```

Java:

```java
@Test
public void nestedFrameTest() {

    driver.switchTo().frame("A");

    driver.switchTo().frame("B");

    driver.switchTo().frame("C");

    driver.findElement(By.id("cInput"))
          .sendKeys("Selenium");

    driver.switchTo().parentFrame();

    driver.findElement(By.id("bInput"))
          .sendKeys("TestNG");

    driver.switchTo().parentFrame();

    driver.findElement(By.id("aInput"))
          .sendKeys("Java");

    Assert.assertTrue(
        driver.findElement(By.id("aInput"))
              .getAttribute("value")
              .equals("Java")
    );
}
```

Assume all fields exist and are interactable in their respective frames. What happens?

A. All three text fields receive their values and assertion passes.

B. Only cInput receives its value.

C. Only aInput receives its value.

D. NoSuchElementException occurs at bInput.

**Answer: A**

Explanation:

| Operation | Active frame | Value entered |
| --- | --- | --- |
| Enter A → B → C | C | Selenium |
| `parentFrame()` | B | TestNG |
| `parentFrame()` | A | Java |
| Assertion | A | Pass |

---

## Quick revision: parentFrame() rules

| Situation | Behaviour |
| --- | --- |
| Current frame is C inside B | Moves to B |
| Current frame is B inside A | Moves to A |
| Current frame is A inside Master | Moves to Master |
| Current context is Master | Remains in Master |
| Called multiple times | Moves up one level per call |
| Child frame does not exist | `NoSuchFrameException` when switching into it |
| Element belongs to child frame | Cannot locate it from parent using ordinary locator |
| DOM refreshed | Old WebElement references can become stale |

**Most important exam trap:** `parentFrame()` moves exactly one level upward, not directly to the master page. Always trace the frame hierarchy before predicting the output.

### ChatGPT

# Selenium WebDriver - JavaScriptExecutor: Scrolling in Selenium

(Infosys assessment preparation) (50 MCQs) (Conceptual + Advanced tricky)

Based on your syllabus screenshot, the questions cover:

1. Scroll down by 500 pixels.
2. Scroll up by 500 pixels.
3. Scroll to the bottom of the page.
4. Scroll to the top of the page.
5. Scroll to a specific element using `scrollIntoView()`.
6. Scroll to an element and align it to the top.
7. Scroll to an element and align it to the centre.

**Part 1:** 20 conceptual MCQs.

**Part 2:** 30 advanced code-output and tricky MCQs.

---

# Part 1 - 20 Conceptual MCQs

### Q1. What is JavaScriptExecutor in Selenium?

A. An interface used to execute JavaScript code inside the browser.

B. A class used to execute Java programs.

C. An interface used only for mouse interactions.

D. A class used to handle browser windows.

**Answer: A**

Explanation: `JavascriptExecutor` is an interface that allows Selenium WebDriver to execute JavaScript within the browser.

### Q2. How do you create a JavaScriptExecutor reference?

A.

```java
JavascriptExecutor js = new JavascriptExecutor();
```

B.

```java
JavascriptExecutor js =
    (JavascriptExecutor) driver;
```

C.

```java
JavascriptExecutor js = driver;
```

D.

```java
JavascriptExecutor js =
    new ChromeDriver();
```

**Answer: B**

Explanation: WebDriver implementations such as ChromeDriver implement the JavascriptExecutor interface. We perform typecasting.

### Q3. Which method executes JavaScript synchronously?

A. `executeAsyncScript()`

B. `executeJava()`

C. `executeScript()`

D. `runScript()`

**Answer: C**

Explanation: `executeScript()` executes JavaScript synchronously and returns its result.

### Q4. Which method scrolls down by 500 pixels relative to the current position?

A.

```java
js.executeScript("window.scrollTo(0,500)");
```

B.

```java
js.executeScript("window.scrollBy(0,500)");
```

C.

```java
js.executeScript("window.scrollBy(500,0)");
```

D.

```java
js.executeScript("document.scrollDown(500)");
```

**Answer: B**

Explanation: `scrollBy(x, y)` scrolls relative to the current position. Positive Y means downward.

### Q5. Which JavaScript command scrolls up by 500 pixels?

A.

```java
js.executeScript("window.scrollBy(0,-500)");
```

B.

```java
js.executeScript("window.scrollBy(0,500)");
```

C.

```java
js.executeScript("window.scrollTo(0,500)");
```

D.

```java
js.executeScript("window.scrollUp(500)");
```

**Answer: A**

Explanation: Negative Y values scroll upward.

### Q6. Which command scrolls to the bottom of the page?

A.

```java
js.executeScript("window.scrollTo(0,0)");
```

B.

```java
js.executeScript(
    "window.scrollTo(0,document.body.scrollHeight)"
);
```

C.

```java
js.executeScript("window.scrollBy(0,-500)");
```

D.

```java
js.executeScript("window.scrollToBottom()");
```

**Answer: B**

Explanation: `document.body.scrollHeight` represents the body's total scrollable content height. In complex layouts, `document.documentElement.scrollHeight` is another useful option.

### Q7. Which command scrolls to the top of the page?

A.

```java
js.executeScript("window.scrollTo(0,0)");
```

B.

```java
js.executeScript("window.scrollBy(0,500)");
```

C.

```java
js.executeScript("window.scrollTo(0,500)");
```

D.

```java
js.executeScript("window.scrollTop()");
```

**Answer: A**

Explanation: The coordinates `(0,0)` represent the top-left scroll position.

### Q8. What is the purpose of `scrollIntoView()`?

A. Deletes an element.

B. Makes an element visible within its scrollable ancestor.

C. Clicks an element.

D. Refreshes the browser.

**Answer: B**

Explanation: `scrollIntoView()` scrolls the relevant scrollable container or containers to bring the element into view.

### Q9. Which is the correct syntax for scrolling to a specific WebElement?

A.

```java
js.executeScript(
    "arguments[0].scrollIntoView();", element
);
```

B.

```java
js.executeScript(
    "scrollIntoView(element);"
);
```

C.

```java
js.scrollIntoView(element);
```

D.

```java
driver.scroll(element);
```

**Answer: A**

Explanation: `arguments[0]` refers to the first argument passed to the JavaScript execution method.

### Q10. How do you scroll to an element and align it to the top?

A.

```java
js.executeScript(
    "arguments[0].scrollIntoView(true);", element
);
```

B.

```java
js.executeScript(
    "arguments[0].scrollIntoView(false);", element
);
```

C.

```java
js.executeScript("window.scrollTo(0,0)");
```

D.

```java
js.executeScript("arguments[0].click()", element);
```

**Answer: A**

Explanation: Passing `true` aligns the element's top edge with the top of its scrollable area.

### Q11. How do you scroll to an element and align it to the bottom?

A.

```java
js.executeScript(
    "arguments[0].scrollIntoView(true);", element
);
```

B.

```java
js.executeScript(
    "arguments[0].scrollIntoView(false);", element
);
```

C.

```java
js.executeScript("window.scrollTo(0,0)");
```

D.

```java
js.executeScript("window.scrollBy(0,500)");
```

**Answer: B**

Explanation: `false` aligns the element's bottom edge with the bottom of its scrollable area.

### Q12. Which option scrolls an element to the centre?

A.

```java
js.executeScript(
 "arguments[0].scrollIntoView({block:'center'});",
 element
);
```

B.

```java
js.executeScript(
 "arguments[0].scrollIntoView(false);",
 element
);
```

C.

```java
js.executeScript("window.scrollTo(0,0)");
```

D.

```java
js.executeScript(
 "arguments[0].scrollIntoView(true);",
 element
);
```

**Answer: A**

Explanation: `block: 'center'` vertically aligns the element to the centre of its scrollable area.

### Q13. What does `arguments[0]` represent?

A. First JavaScript statement.

B. First WebElement or argument passed from Java.

C. First browser window.

D. First HTML tag.

**Answer: B**

Explanation: Java arguments supplied to `executeScript()` are available through the JavaScript `arguments` object.

### Q14. Which is the correct way to retrieve the page's total content height?

A.

```javascript
document.body.scrollHeight
```

B.

```javascript
document.body.innerHeight
```

C.

```javascript
window.scrollHeight
```

D.

```javascript
document.height()
```

**Answer: A**

Explanation: `scrollHeight` represents the total content height, including content outside the visible scrolling area.

### Q15. What is the difference between `scrollBy()` and `scrollTo()`?

A. Both always scroll to the bottom.

B. `scrollBy()` uses relative movement; `scrollTo()` specifies an absolute position.

C. `scrollTo()` uses relative movement; `scrollBy()` uses absolute position.

D. Both are used only for scrolling elements.

**Answer: B**

Explanation:

- `scrollBy(0, 500)` moves 500 pixels from the current position.
- `scrollTo(0, 500)` moves to vertical position 500.

### Q16. What does `window.scrollY` return?

A. Horizontal scrolling position.

B. Current vertical scrolling position.

C. Total page height.

D. Browser window width.

**Answer: B**

Explanation: `window.scrollY` returns the number of pixels the document is currently scrolled vertically.

### Q17. What does `window.scrollX` return?

A. Current horizontal scrolling position.

B. Current vertical scrolling position.

C. Total page width.

D. Browser height.

**Answer: A**

Explanation: `window.scrollX` returns the horizontal scroll offset.

### Q18. Which method supports smooth scrolling?

A.

```javascript
window.scrollTo({
    top: 500,
    behavior: 'smooth'
});
```

B.

```javascript
window.scrollSmooth(500);
```

C.

```javascript
window.scrollBySmooth(500);
```

D.

```javascript
document.smoothScroll();
```

**Answer: A**

Explanation: The ScrollToOptions object supports `top`, `left` and `behavior` properties.

### Q19. What is the return value of this JavaScript statement?

```java
Object result = js.executeScript(
    "window.scrollBy(0,500);"
);
```

A. Integer 500

B. Boolean true

C. null

D. WebElement

**Answer: C**

Explanation: `window.scrollBy()` does not return a meaningful value. The JavaScript expression evaluates to undefined, which Selenium represents as null.

### Q20. Which is the major advantage of JavaScriptExecutor scrolling?

A. It automatically handles all synchronization.

B. It can programmatically scroll elements or containers without relying on keyboard or mouse wheel actions.

C. It automatically clicks every visible element.

D. It disables browser scrolling restrictions.

**Answer: B**

Explanation: JavaScriptExecutor provides programmatic control over scrolling, including scrolling specific elements into view.

---

# Part 2 - 30 Advanced & Tricky MCQs

These questions are more difficult. Pay attention to the difference between relative and absolute scrolling, execution order, JavaScript return values, element positioning and TestNG assertions.

### Q21. Predict the output - Multiple scrollBy()

Assume the page initially has a vertical scroll position of 0.

```java
JavascriptExecutor js =
    (JavascriptExecutor) driver;

js.executeScript("window.scrollBy(0,500)");

js.executeScript("window.scrollBy(0,300)");

System.out.println(
    js.executeScript("return window.scrollY")
);
```

What is the output?

A. 300

B. 500

C. 800

D. 0

**Answer: C - 800**

Explanation:

- First scroll: 500 pixels.
- Second scroll: 300 pixels.
- Total: 800 pixels.

### Q22. scrollTo() versus scrollBy()

Initial scroll position = 0.

```java
js.executeScript("window.scrollBy(0,500)");

js.executeScript("window.scrollTo(0,200)");

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Output?

A. 700

B. 500

C. 200

D. 0

**Answer: C - 200**

Explanation: `scrollTo()` specifies an absolute position and overrides the previous scroll position.

### Q23. Negative and positive scrolling

Initial scroll position = 1000.

```java
js.executeScript("window.scrollBy(0,-400)");

js.executeScript("window.scrollBy(0,200)");

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Output?

A. 800

B. 600

C. 1200

D. 1400

**Answer: A - 800**

Explanation:

1000 - 400 + 200 = 800.

### Q24. Scroll to bottom and then up

Assume the document's maximum vertical scroll position is 3000 pixels.

```java
js.executeScript(
    "window.scrollTo(0,document.body.scrollHeight)"
);

js.executeScript("window.scrollBy(0,-500)");

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Assuming the body's scrollHeight is 3000 and there is no difference between the requested and actual maximum scroll position, output?

A. 3000

B. 2500

C. 500

D. 0

**Answer: B - 2500**

Explanation: The first statement scrolls to 3000, and the second moves upward by 500.

### Q25. scrollIntoView(true) behaviour

HTML:

```html
<div style="height:2000px"></div>

<button id="submit">Submit</button>
```

Java:

```java
WebElement btn =
    driver.findElement(By.id("submit"));

js.executeScript(
    "arguments[0].scrollIntoView(true);", btn
);
```

What happens?

A. Button is clicked.

B. Button's top edge is aligned with the top of its scrollable area.

C. Button is aligned at the bottom.

D. Page scrolls to the absolute top.

**Answer: B**

Explanation: `scrollIntoView(true)` aligns the element at the top. It does not click the button.

### Q26. scrollIntoView(false) behaviour

HTML:

```html
<div style="height:2000px"></div>

<button id="submit">Submit</button>
```

Java:

```java
WebElement btn =
    driver.findElement(By.id("submit"));

js.executeScript(
    "arguments[0].scrollIntoView(false);", btn
);
```

What happens?

A. Button aligns at the top.

B. Button aligns at the bottom.

C. Button gets clicked.

D. Page refreshes.

**Answer: B**

Explanation: `false` requests bottom alignment.

### Q27. Scroll into centre

Java:

```java
WebElement element =
    driver.findElement(By.id("footer"));

js.executeScript(
    "arguments[0].scrollIntoView({block:'center'});",
    element
);
```

What is the expected behaviour?

A. Footer is aligned at the top.

B. Footer is aligned at the bottom.

C. Footer is positioned approximately at the vertical centre of its scrollable area.

D. Browser moves to a new tab.

**Answer: C**

Explanation: `block: 'center'` requests vertical centre alignment.

### Q28. Horizontal versus vertical scrolling

Initial scroll position:

```text
scrollX = 0
scrollY = 0
```

Java:

```java
js.executeScript("window.scrollBy(500,0)");

System.out.println(
    js.executeScript("return window.scrollX")
);

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Assume the page has sufficient horizontal scrollable content.

Output?

A. 0, 500

B. 500, 0

C. 500, 500

D. 0, 0

**Answer: B - 500, 0**

Explanation: First argument represents horizontal movement; second represents vertical movement.

### Q29. Using JavaScriptExecutor with WebElement

Java:

```java
WebElement element =
    driver.findElement(By.id("login"));

js.executeScript(
    "arguments[0].scrollIntoView(true);",
    element
);
```

What is `arguments[0]`?

A. The driver object.

B. The login WebElement.

C. The browser title.

D. The current URL.

**Answer: B**

Explanation: The WebElement is passed as the first argument to `executeScript()`.

### Q30. Scroll and click

Java:

```java
WebElement button =
    driver.findElement(By.id("submit"));

js.executeScript(
    "arguments[0].scrollIntoView(true);",
    button
);

button.click();
```

What happens?

A. Only scrolling occurs; click is not attempted.

B. Scrolling occurs, followed by a normal Selenium click.

C. JavaScript automatically clicks the button.

D. The page refreshes.

**Answer: B**

Explanation: `scrollIntoView()` only scrolls. The following `button.click()` is a separate WebDriver interaction.

### Q31. JavaScript click versus Selenium click

Java:

```java
WebElement button =
    driver.findElement(By.id("submit"));

js.executeScript(
    "arguments[0].scrollIntoView(true);",
    button
);

js.executeScript(
    "arguments[0].click();",
    button
);
```

Which statement is correct?

A. Both JavaScript statements perform scrolling.

B. First statement scrolls; second invokes the element's DOM click method.

C. First statement clicks; second scrolls.

D. Both statements refresh the page.

**Answer: B**

Explanation: JavaScript `element.click()` invokes the DOM click method. It is not identical to a physical user click through WebDriver.

### Q32. Return value of scrollIntoView()

Java:

```java
Object result = js.executeScript(
    "return arguments[0].scrollIntoView(true);",
    driver.findElement(By.id("footer"))
);

System.out.println(result);
```

Output?

A. true

B. false

C. null

D. WebElement

**Answer: C**

Explanation: `scrollIntoView()` returns undefined, which Selenium maps to null.

### Q33. Scroll position after scrollTo()

Assume maximum vertical scroll position is 2000.

```java
js.executeScript("window.scrollTo(0,1500)");

js.executeScript("window.scrollTo(0,500)");

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Output?

A. 2000

B. 1500

C. 500

D. 1000

**Answer: C - 500**

Explanation: `scrollTo()` sets the absolute position. The second call replaces the first position.

### Q34. Scrolling beyond maximum page height

Assume maximum vertical scroll position is 2500.

```java
js.executeScript("window.scrollTo(0,5000)");

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Output?

A. 5000

B. 2500

C. 0

D. InvalidArgumentException

**Answer: B - 2500**

Explanation: The browser clamps the requested position to the maximum available scroll position.

### Q35. Scrolling with smooth behaviour

Java:

```java
js.executeScript(
    "window.scrollTo({top:1000, behavior:'smooth'});"
);

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Which statement is correct?

A. The output is guaranteed to be 1000 immediately.

B. The output may be an intermediate position because smooth scrolling is asynchronous.

C. The browser throws an exception.

D. Smooth scrolling is impossible through JavaScriptExecutor.

**Answer: B**

Explanation: Smooth scrolling takes time. An immediate read may occur before the animation reaches its target.

### Q36. Scroll element inside a container

HTML:

```html
<div id="container"
     style="height:200px; overflow:auto;">

    <div style="height:1000px">
        <button id="submit">Submit</button>
    </div>

</div>
```

Java:

```java
WebElement button =
    driver.findElement(By.id("submit"));

js.executeScript(
    "arguments[0].scrollIntoView(true);",
    button
);
```

What happens?

A. Only the entire browser window can scroll.

B. The relevant scrollable ancestor can scroll to reveal the button.

C. The container is deleted.

D. The button is clicked.

**Answer: B**

Explanation: `scrollIntoView()` can scroll the element's scrollable ancestors, including an overflow container.

### Q37. Scroll the container itself

HTML:

```html
<div id="container"
     style="height:200px; overflow:auto;">
    <div style="height:1000px">Content</div>
</div>
```

Java:

```java
WebElement container =
    driver.findElement(By.id("container"));

js.executeScript(
    "arguments[0].scrollTop = 500;",
    container
);

System.out.println(
    js.executeScript(
        "return arguments[0].scrollTop;",
        container
    )
);
```

Assuming the container can scroll at least 500 pixels, output?

A. 0

B. 200

C. 500

D. 1000

**Answer: C - 500**

Explanation: `scrollTop` represents the vertical scrolling offset of an element, not the page.

### Q38. Difference between page scroll and container scroll

HTML:

```html
<div id="box" style="height:100px; overflow:auto;">
    <div style="height:1000px">Content</div>
</div>
```

Java:

```java
WebElement box = driver.findElement(By.id("box"));

js.executeScript(
    "arguments[0].scrollTop = 300;",
    box
);

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Assuming the main page has not scrolled, output?

A. 300

B. 100

C. 0

D. 1000

**Answer: C - 0**

Explanation: Scrolling an individual container does not necessarily change the main window's vertical scroll position.

### Q39. Scroll to bottom using documentElement

Java:

```java
js.executeScript(
    "window.scrollTo(0, document.documentElement.scrollHeight)"
);
```

What is the purpose of `document.documentElement.scrollHeight`?

A. Get the browser width.

B. Get the total scrollable height of the root document element.

C. Get the current scroll position.

D. Get the number of HTML elements.

**Answer: B**

Explanation: It provides the root document element's scroll height, useful for scrolling toward the bottom.

### Q40. Using scrollIntoView with block and inline

Java:

```java
js.executeScript(
    "arguments[0].scrollIntoView({" +
    "block:'center', inline:'center'});",
    element
);
```

What is the expected behaviour?

A. Aligns the element to the top-left.

B. Aligns the element approximately to the centre horizontally and vertically within the relevant scrollable area.

C. Clicks the element.

D. Scrolls only vertically to the bottom.

**Answer: B**

Explanation: `block` controls vertical alignment and `inline` controls horizontal alignment.

---

### Q41. TestNG assertion on scroll position

Java:

```java
@Test
public void scrollTest() {

    js.executeScript("window.scrollTo(0,500)");

    Long position = (Long) js.executeScript(
        "return window.scrollY"
    );

    Assert.assertEquals(position.longValue(), 500L);
}
```

Assume the document has enough scrollable height and the position is applied immediately. What happens?

A. Test passes.

B. Test fails because scrollY returns String.

C. ClassCastException is guaranteed.

D. NoSuchElementException.

**Answer: A**

Explanation: Selenium maps a JavaScript integer result to a Java numeric type, commonly Long. The assertion compares 500 with 500.

### Q42. Incorrect JavaScriptExecutor declaration

Which code is incorrect?

A.

```java
JavascriptExecutor js =
    (JavascriptExecutor) driver;
```

B.

```java
js.executeScript("window.scrollBy(0,500)");
```

C.

```java
JavascriptExecutor js =
    new JavascriptExecutor();
```

D.

```java
js.executeScript(
    "window.scrollTo(0,0)"
);
```

**Answer: C**

Explanation: `JavascriptExecutor` is an interface. It cannot be instantiated directly.

### Q43. Scroll position using scrollBy and scrollTo

Initial position = 100.

```java
js.executeScript("window.scrollBy(0,200)");

js.executeScript("window.scrollTo(0,400)");

js.executeScript("window.scrollBy(0,100)");

System.out.println(
    js.executeScript("return window.scrollY")
);
```

Output?

A. 300

B. 400

C. 500

D. 600

**Answer: C - 500**

Explanation:

- Initial = 100.
- scrollBy 200 → 300.
- scrollTo 400 → 400.
- scrollBy 100 → 500.

### Q44. Scrolling to element and checking visibility

Java:

```java
WebElement footer =
    driver.findElement(By.id("footer"));

js.executeScript(
    "arguments[0].scrollIntoView(true);",
    footer
);

System.out.println(footer.isDisplayed());
```

What is the expected output if the footer exists and is not hidden?

A. true

B. false

C. null

D. Compilation error

**Answer: A**

Explanation: Scrolling brings the element into view. `isDisplayed()` checks whether the element is displayed, not whether it was previously inside the viewport.

### Q45. ScrollIntoView and fixed headers

HTML:

```html
<header style="position:fixed; top:0;">
    Header
</header>

<div style="height:1500px"></div>

<button id="submit">Submit</button>
```

Java:

```java
WebElement button =
    driver.findElement(By.id("submit"));

js.executeScript(
    "arguments[0].scrollIntoView(true);",
    button
);
```

What is the possible problem?

A. The header is automatically removed.

B. The button may be positioned behind or obscured by the fixed header.

C. The button is automatically clicked.

D. The browser switches tabs.

**Answer: B**

Explanation: `scrollIntoView(true)` does not automatically account for fixed headers. CSS `scroll-margin-top` or a custom offset can help.

### Q46. Scroll into view with smooth behaviour

Java:

```java
js.executeScript(
    "arguments[0].scrollIntoView({" +
    "behavior:'smooth', block:'center'});",
    element
);
```

Which statement is correct?

A. It scrolls immediately to the top.

B. It requests smooth scrolling and centre alignment.

C. It clicks the element after scrolling.

D. It is invalid JavaScript.

**Answer: B**

Explanation: Both `behavior` and `block` are supported options for `scrollIntoView()`.

### Q47. JavaScriptExecutor and asynchronous scrolling

Java:

```java
js.executeScript(
    "window.scrollTo({top:1500, behavior:'smooth'});"
);

new WebDriverWait(driver, Duration.ofSeconds(10))
    .until(d ->
        (Long)((JavascriptExecutor)d)
            .executeScript("return window.scrollY") >= 1490
    );

System.out.println("Reached");
```

Assume the page can scroll to at least 1500 and the browser supports smooth scrolling. What happens?

A. Reached is printed after the scroll position reaches at least 1490.

B. Reached is printed immediately without waiting.

C. NoSuchElementException.

D. The browser refreshes.

**Answer: A**

Explanation: The explicit wait repeatedly checks the current vertical scroll position until the condition becomes true.

### Q48. Find the correct scroll command

You want to scroll down by 500 pixels and then return to the original position.

Initial position = 1000.

Which code achieves this?

A.

```java
js.executeScript("window.scrollBy(0,500)");
js.executeScript("window.scrollBy(0,-500)");
```

B.

```java
js.executeScript("window.scrollTo(0,500)");
js.executeScript("window.scrollTo(0,1000)");
```

C. Both A and B.

D. Neither A nor B.

**Answer: C**

Explanation:

- A: 1000 → 1500 → 1000.
- B: 1000 → 500 → 1000.

Both return to the original position.

### Q49. Advanced combined scrolling and TestNG

HTML:

```html
<div style="height:2000px"></div>

<button id="submit">Submit</button>

<div style="height:1000px"></div>
```

Java:

```java
@Test
public void testScroll() {

    WebElement button =
        driver.findElement(By.id("submit"));

    js.executeScript(
        "arguments[0].scrollIntoView({block:'center'});",
        button
    );

    Long position = (Long) js.executeScript(
        "return window.scrollY"
    );

    System.out.println(position);

    Assert.assertTrue(button.isDisplayed());
}
```

Which statement is correct?

A. The button is centred approximately within its scrollable area and the assertion can pass.

B. The button is automatically clicked.

C. The button is aligned at the bottom.

D. The assertion must fail because scrolling changes the DOM.

**Answer: A**

Explanation: `scrollIntoView({block:'center'})` requests vertical centre alignment. Scrolling alone does not remove or hide the button.

### Q50. Expert-level output question

Initial vertical scroll position = 0.

Java:

```java
@Test
public void advancedScroll() {

    js.executeScript("window.scrollBy(0,500)");

    js.executeScript("window.scrollBy(0,500)");

    js.executeScript("window.scrollTo(0,300)");

    js.executeScript("window.scrollBy(0,200)");

    Long position = (Long) js.executeScript(
        "return window.scrollY"
    );

    System.out.println(position);

    Assert.assertEquals(position.longValue(), 500L);
}
```

Assuming the page has sufficient scrollable height and all operations are immediate, what happens?

A. Prints 1000 and test fails.

B. Prints 500 and test passes.

C. Prints 700 and test fails.

D. Prints 300 and test fails.

**Answer: B - 500, Test passes.**

Explanation:

| Operation | Scroll position |
| --- | --- |
| Initial | 0 |
| scrollBy(0,500) | 500 |
| scrollBy(0,500) | 1000 |
| scrollTo(0,300) | 300 |
| scrollBy(0,200) | 500 |

Final position = 500.

---

# Final exam revision - Selenium scrolling commands

| Requirement | JavaScript |
| --- | --- |
| Scroll down 500 px | `window.scrollBy(0,500)` |
| Scroll up 500 px | `window.scrollBy(0,-500)` |
| Scroll right 500 px | `window.scrollBy(500,0)` |
| Scroll left 500 px | `window.scrollBy(-500,0)` |
| Scroll to bottom | `window.scrollTo(0,document.documentElement.scrollHeight)` |
| Scroll to top | `window.scrollTo(0,0)` |
| Scroll to absolute Y position | `window.scrollTo(0,1000)` |
| Scroll element into view | `arguments[0].scrollIntoView()` |
| Align element to top | `arguments[0].scrollIntoView(true)` |
| Align element to bottom | `arguments[0].scrollIntoView(false)` |
| Align element to centre | `arguments[0].scrollIntoView({block:'center'})` |
| Scroll element container | `arguments[0].scrollTop = 500` |
| Get current vertical position | `window.scrollY` |
| Get current horizontal position | `window.scrollX` |
| Get total document height | `document.documentElement.scrollHeight` |

## Five important exam traps

1. **scrollBy vs scrollTo:** Relative movement versus absolute positioning.
2. **scrollIntoView(true) vs false:** Top alignment versus bottom alignment.
3. **arguments$0$:** First Java argument passed to JavaScript.
4. **scrollTop vs scrollY:** Element container position versus window position.
5. **Smooth scrolling:** An immediate scroll-position check may capture an intermediate position.

**Remember:** JavaScriptExecutor scrolling does not automatically mean an element is clickable. Scrolling, visibility and interactability are three different things.

### ChatGPT

# Selenium WebDriver - Automating Multiple Browser Tabs and Windows

(Infosys assessment preparation) (50 MCQs) (Moderate + Advanced)

This question set covers the three topics in your syllabus:

1. Sample HTML - Home page and multiple tabs.
2. Selenium WebDriver + TestNG code snippets.
3. Important methods for handling multiple browser tabs and windows.

**Question distribution:**

- Part 1: 20 moderate theory-based MCQs.
- Part 2: 30 advanced, tricky code-based and output-based MCQs.

Assume Selenium 4 and Java unless mentioned otherwise.

# Part 1 - 20 Theory-based MCQs

### Q1. Which Selenium method returns the handle of the currently active browser window?

A. `getWindowHandles()`

B. `getWindowHandle()`

C. `getCurrentWindow()`

D. `getActiveWindow()`

**Answer: B**

Explanation: `getWindowHandle()` returns a unique String identifier for the current browser window or tab.

### Q2. Which method returns handles of all currently open browser windows and tabs?

A. `getWindowHandle()`

B. `getAllWindows()`

C. `getWindowHandles()`

D. `getTabs()`

**Answer: C**

Explanation: `getWindowHandles()` returns a `Set<String>` containing handles of all open windows or tabs in the current WebDriver session.

### Q3. What is the return type of `getWindowHandles()`?

A. `String`

B. `List<String>`

C. `Set<String>`

D. `ArrayList<WebElement>`

**Answer: C**

Explanation: It returns a Set because window handles are unique identifiers.

### Q4. What is the return type of `getWindowHandle()`?

A. `String`

B. `Set<String>`

C. `WebElement`

D. `int`

**Answer: A**

Explanation: It returns the unique handle of the current browsing context as a String.

### Q5. Which method switches Selenium's control to another browser tab or window?

A. `driver.switchTo().window(handle)`

B. `driver.switchWindow(handle)`

C. `driver.getWindow(handle)`

D. `driver.openWindow(handle)`

**Answer: A**

Explanation: `switchTo().window()` switches the WebDriver's current browsing context to the specified handle.

### Q6. What is the difference between a browser tab and a browser window from Selenium's perspective?

A. Tabs use getWindowHandle(), windows use getWindowHandles().

B. Selenium uses window handles to identify both tabs and windows.

C. Selenium cannot automate tabs.

D. Tabs are identified using WebElement.

**Answer: B**

Explanation: Selenium treats both browser tabs and separate browser windows as browsing contexts identified by window handles.

### Q7. What happens when you call `driver.close()`?

A. Closes all browser windows.

B. Closes only the current browser window or tab.

C. Closes the WebDriver session and all tabs.

D. Refreshes the current page.

**Answer: B**

Explanation: `close()` closes the currently focused browsing context.

### Q8. What happens when you call `driver.quit()`?

A. Closes only the current tab.

B. Closes all windows associated with the WebDriver session and ends the session.

C. Minimizes the browser.

D. Switches to the parent tab.

**Answer: B**

Explanation: `quit()` terminates the WebDriver session and closes its associated browser windows.

### Q9. Which collection is best suited for storing multiple window handles?

A. `HashMap<Integer, WebElement>`

B. `Set<String>`

C. `String[]` only

D. `Stack<WebElement>`

**Answer: B**

Explanation: Window handles are unique String identifiers, and Selenium returns them as a Set.

### Q10. Can Selenium directly switch to a tab using its visible tab title?

A. Yes, using `switchTo().title()`.

B. Yes, using `getTitle()`.

C. No, normally you switch using a window handle and then verify the title.

D. No, Selenium cannot identify tab titles.

**Answer: C**

Explanation: First switch using the handle, then use `driver.getTitle()` to verify the tab.

### Q11. Which method returns the title of the currently selected tab?

A. `getWindowHandle()`

B. `getTitle()`

C. `getWindowHandles()`

D. `getCurrentTitle()`

**Answer: B**

Explanation: `getTitle()` returns the title of the currently active browsing context.

### Q12. What happens if you switch to an invalid or closed window handle?

A. NoSuchWindowException.

B. NoSuchElementException.

C. TimeoutException.

D. InvalidSelectorException.

**Answer: A**

Explanation: Selenium throws `NoSuchWindowException` when the requested window does not exist in the current session.

### Q13. Which method can create a new browser tab in Selenium 4?

A. `driver.createTab()`

B. `driver.switchTo().newWindow(WindowType.TAB)`

C. `driver.openTab()`

D. `driver.newTab()`

**Answer: B**

Explanation: Selenium 4 provides `newWindow(WindowType.TAB)` to create a new tab and switch to it.

### Q14. Which statement creates a new separate browser window in Selenium 4?

A.

```java
driver.switchTo().newWindow(WindowType.WINDOW);
```

B.

```java
driver.newWindow();
```

C.

```java
driver.openWindow();
```

D.

```java
driver.switchTo().window(WindowType.WINDOW);
```

**Answer: A**

Explanation: `WindowType.WINDOW` creates a new browser window.

### Q15. Does `driver.switchTo().window(handle)` close the previously active tab?

A. Yes, automatically.

B. No, it only changes the active browsing context.

C. Yes, if the tab is inactive.

D. Only in Chrome.

**Answer: B**

Explanation: Switching does not close any existing tabs or windows.

### Q16. What is the purpose of `ExpectedConditions.numberOfWindowsToBe(2)`?

A. Waits until two HTML elements are visible.

B. Waits until the browser has exactly two window handles.

C. Opens two tabs.

D. Closes two windows.

**Answer: B**

Explanation: It is an explicit wait condition that checks whether the number of open windows matches the expected count.

### Q17. Which exception may occur when using a WebElement from a tab whose page DOM has been refreshed?

A. NoSuchWindowException.

B. StaleElementReferenceException.

C. NoSuchFrameException.

D. InvalidSelectorException.

**Answer: B**

Explanation: A WebElement reference can become stale when its underlying DOM element is detached or replaced.

### Q18. What is the purpose of `Set<String> handles = driver.getWindowHandles()`?

A. Stores all HTML elements.

B. Stores all browser window and tab identifiers.

C. Stores all browser URLs.

D. Stores all browser titles.

**Answer: B**

Explanation: Each handle identifies a currently open browsing context.

### Q19. Which statement about window handles is correct?

A. Window handles are always integers.

B. Window handles are unique within a WebDriver session.

C. Window handles always follow alphabetical order.

D. Window handles are the same as tab titles.

**Answer: B**

Explanation: Handles are unique identifiers within the session. Do not depend on their iteration order.

### Q20. Which is the recommended approach to switch to a newly opened tab?

A. Assume the new tab is always at index 1.

B. Capture existing handles, wait for the additional handle, identify the new handle and switch to it.

C. Use `Thread.sleep()` only.

D. Use `getTitle()` without switching.

**Answer: B**

Explanation: Comparing the old and new handle sets is more reliable than assuming a particular tab index.

---

# Part 2 - 30 Advanced and Tricky MCQs

These questions focus on code execution, TestNG, handle comparison, tab switching, exceptions and output prediction.

## Section A - Window handle and switching logic

### Q21. Predict the output.

Assume the browser initially has one tab.

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

String child = driver.getWindowHandle();

System.out.println(parent.equals(child));
```

A. true

B. false

C. null

D. Compilation error

**Answer: B - false**

Explanation: Creating a new tab creates a different browsing context with a different handle.

### Q22. What is the output?

Initially, two tabs are open.

```java
Set<String> handles = driver.getWindowHandles();

System.out.println(handles.size());
```

A. 0

B. 1

C. 2

D. Compilation error

**Answer: C - 2**

Explanation: Both open tabs are represented by window handles.

### Q23. Identify the correct code to switch to a newly opened tab.

```java
String parent = driver.getWindowHandle();

Set<String> handles = driver.getWindowHandles();
```

A.

```java
for(String handle : handles) {
    driver.switchTo().window(handle);
}
```

B.

```java
for(String handle : handles) {
    if(!handle.equals(parent)) {
        driver.switchTo().window(handle);
    }
}
```

C.

```java
driver.switchTo().window(parent);
```

D.

```java
driver.close();
```

**Answer: B**

Explanation: The parent handle is excluded, so Selenium switches to the other handle. This assumes exactly one additional tab exists.

### Q24. Predict the output.

Initially one tab is open.

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

driver.close();

System.out.println(
    driver.getWindowHandle().equals(parent)
);
```

A. true

B. false

C. NoSuchWindowException

D. Compilation error

**Answer: C - NoSuchWindowException**

Explanation: `close()` closes the newly selected tab. WebDriver does not automatically switch back to the parent tab. The current browsing context is now closed.

### Q25. What happens?

Initially two tabs are open.

```java
String parent = driver.getWindowHandle();

for(String handle : driver.getWindowHandles()) {
    driver.switchTo().window(handle);
    driver.close();
}
```

A. Both tabs close successfully.

B. First tab closes and the next iteration may fail with NoSuchWindowException.

C. Only the second tab closes.

D. Browser refreshes.

**Answer: B**

Explanation: Closing the currently selected tab leaves WebDriver associated with a closed browsing context. A subsequent switch or command may produce `NoSuchWindowException`. A safer approach is to retain valid handles and close each while managing the remaining browsing contexts.

### Q26. Identify the incorrect statement.

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

driver.get("https://example.com");

driver.switchTo().window(parent);
```

A. A new tab is created.

B. The new tab navigates to example.com.

C. WebDriver switches back to the original tab.

D. The new tab is automatically closed.

**Answer: D**

Explanation: Switching back does not close the newly created tab.

### Q27. Predict the output.

Initially one tab is open.

```java
driver.switchTo().newWindow(WindowType.TAB);

System.out.println(
    driver.getWindowHandles().size()
);
```

A. 0

B. 1

C. 2

D. 3

**Answer: C - 2**

Explanation: The original tab remains open and a new tab is created.

### Q28. What happens when this code executes?

```java
String handle = driver.getWindowHandle();

driver.close();

driver.switchTo().window(handle);
```

A. Successfully switches to the same window.

B. NoSuchWindowException.

C. NoSuchElementException.

D. InvalidSelectorException.

**Answer: B**

Explanation: The handle refers to the closed window. Switching to it is invalid.

### Q29. Consider:

```java
Set<String> handles = driver.getWindowHandles();

for(String handle : handles) {
    System.out.println(handle);
}
```

Which statement is correct?

A. Handles are printed in the exact order tabs were opened.

B. Handles are printed in alphabetical order.

C. The iteration order is not guaranteed to represent tab-opening order.

D. Only the current handle is printed.

**Answer: C**

Explanation: A Set does not provide a reliable tab-order contract. Never depend on handle iteration order to identify the newest tab.

### Q30. Predict the result.

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

driver.switchTo().window(parent);

driver.close();

System.out.println(driver.getWindowHandles().size());
```

Initially one tab existed.

A. 0

B. 1

C. 2

D. NoSuchWindowException before printing

**Answer: A - 0**

Explanation:

1. Initially one tab exists.
2. New tab is created: two tabs.
3. Switch to parent.
4. Close parent: one tab remains.

Correction: The correct output is **1**, not 0. The newly created tab remains open.

## Section B - Advanced TestNG and multiple tab interactions

### Q31. Predict the result.

```java
@Test
public void testTabs() {

    String parent = driver.getWindowHandle();

    driver.switchTo().newWindow(WindowType.TAB);

    Assert.assertNotEquals(
        parent,
        driver.getWindowHandle()
    );
}
```

A. Test passes.

B. Test fails.

C. NoSuchWindowException.

D. Compilation error.

**Answer: A**

Explanation: The new tab has a different window handle from the original tab.

### Q32. What happens?

```java
@Test
public void testWindow() {

    String parent = driver.getWindowHandle();

    driver.switchTo().newWindow(WindowType.TAB);

    driver.close();

    Assert.assertEquals(
        driver.getWindowHandle(),
        parent
    );
}
```

A. Test passes.

B. Test fails.

C. NoSuchWindowException.

D. TimeoutException.

**Answer: C**

Explanation: After closing the newly selected tab, WebDriver does not automatically switch to the parent. Calling `getWindowHandle()` on the closed context causes `NoSuchWindowException`.

### Q33. Which code correctly waits for a newly opened tab?

A.

```java
new WebDriverWait(driver, Duration.ofSeconds(10))
    .until(ExpectedConditions.numberOfWindowsToBe(2));
```

B.

```java
Thread.sleep(10000);
```

C.

```java
driver.getWindowHandles();
```

D.

```java
driver.waitForTab();
```

**Answer: A**

Explanation: `numberOfWindowsToBe(2)` waits until exactly two browsing contexts are present.

### Q34. Predict the result.

Initially one tab is open.

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

driver.switchTo().window(parent);

System.out.println(driver.getWindowHandles().size());
```

A. 1

B. 2

C. 0

D. NoSuchWindowException

**Answer: B - 2**

Explanation: Switching back to the original tab does not close the new tab.

### Q35. What happens?

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

driver.get("https://example.com");

String title = driver.getTitle();

driver.switchTo().window(parent);

System.out.println(title);
```

Assume the page title is Example Domain.

A. Original tab's title.

B. Example Domain.

C. null.

D. NoSuchWindowException.

**Answer: B - Example Domain**

Explanation: The title is stored in a String before switching back to the parent tab.

### Q36. Identify the correct approach to close a child tab and return to the parent.

A.

```java
driver.close();
driver.getWindowHandle();
```

B.

```java
driver.close();
driver.switchTo().window(parent);
```

C.

```java
driver.quit();
```

D.

```java
driver.switchTo().newWindow(WindowType.TAB);
```

**Answer: B**

Explanation: Closing a child tab does not automatically activate its parent in WebDriver. Explicitly switch to the parent handle.

### Q37. Predict the output.

Initially two tabs are open.

```java
Set<String> handles = driver.getWindowHandles();

String first = handles.iterator().next();

driver.switchTo().window(first);

driver.close();

System.out.println(driver.getWindowHandles().size());
```

A. 0

B. 1

C. 2

D. NoSuchWindowException

**Answer: B - 1**

Explanation: The selected tab is closed, while the other tab remains open. Retrieving the handle set queries the remaining active session windows.

### Q38. What is the problem with this code?

```java
String parent = driver.getWindowHandle();

driver.findElement(By.id("openTab")).click();

driver.switchTo().window(
    driver.getWindowHandles().iterator().next()
);
```

A. No issue; always switches to the newly opened tab.

B. It may switch to the parent because Set iteration order is not guaranteed.

C. It closes the parent tab.

D. It creates a new browser window.

**Answer: B**

Explanation: The first handle returned by the Set is not guaranteed to be the new tab's handle. Compare handles instead.

### Q39. Which code correctly identifies a newly opened tab when exactly one new tab is expected?

A.

```java
Set<String> oldHandles = driver.getWindowHandles();

driver.findElement(By.id("openTab")).click();

Set<String> newHandles = driver.getWindowHandles();

newHandles.removeAll(oldHandles);

String child = newHandles.iterator().next();

driver.switchTo().window(child);
```

B.

```java
driver.switchTo().window("2");
```

C.

```java
driver.switchTo().window("newTab");
```

D.

```java
driver.close();
```

**Answer: A**

Explanation: The set difference identifies handles that did not exist before the click. In production, use an explicit wait before computing the difference.

### Q40. What is the output?

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

String child = driver.getWindowHandle();

driver.switchTo().window(parent);

driver.switchTo().window(child);

System.out.println(driver.getWindowHandle().equals(child));
```

A. true

B. false

C. null

D. NoSuchWindowException

**Answer: A - true**

Explanation: The final switch selects the child tab again.

## Section C - Expert-level tricky code and output questions

### Q41. Three browser tabs

Initially one tab is open.

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

String child1 = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

String child2 = driver.getWindowHandle();

System.out.println(driver.getWindowHandles().size());
```

Output?

A. 1

B. 2

C. 3

D. 4

**Answer: C - 3**

Explanation: Original tab + child1 + child2 = three tabs.

### Q42. Switching between three tabs

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);
String child1 = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);
String child2 = driver.getWindowHandle();

driver.switchTo().window(child1);

System.out.println(driver.getWindowHandle().equals(child2));
```

A. true

B. false

C. null

D. NoSuchWindowException

**Answer: B - false**

Explanation: The currently selected tab is child1, not child2.

### Q43. Closing tabs in sequence

Initially three tabs are open.

```java
Set<String> handles = driver.getWindowHandles();

for(String handle : handles) {

    driver.switchTo().window(handle);

    driver.close();
}

System.out.println("Completed");
```

What is the most accurate statement?

A. Always prints Completed.

B. The loop is unsafe because it attempts to continue after closing the current browsing context; switching to another valid remaining handle is not inherently invalid, but the final iteration leaves no open window.

C. It always throws StaleElementReferenceException.

D. It closes only one tab.

**Answer: B**

Explanation: WebDriver can switch to other still-open handles after closing one tab. However, after the final tab is closed, the WebDriver session has no remaining browsing context. The loop's final body completes if no further WebDriver command is issued.

### Q44. Window title validation

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

driver.get("https://example.com");

String title = driver.getTitle();

Assert.assertEquals(title, "Example Domain");

driver.switchTo().window(parent);
```

What happens if the page loads with the expected title?

A. Test passes.

B. Test fails because tabs cannot be switched.

C. NoSuchWindowException.

D. Compilation error.

**Answer: A**

Explanation: The assertion checks the child tab's title before switching back to the parent.

### Q45. Window handle comparison

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

String child = driver.getWindowHandle();

driver.close();

driver.switchTo().window(parent);

System.out.println(
    driver.getWindowHandle().equals(parent)
);
```

Output?

A. true

B. false

C. NoSuchWindowException

D. null

**Answer: A - true**

Explanation: The child tab is closed, then WebDriver explicitly switches back to the still-open parent.

### Q46. Wait for two tabs and switch

```java
String parent = driver.getWindowHandle();

driver.findElement(By.id("openTab")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.until(
    ExpectedConditions.numberOfWindowsToBe(2)
);

for(String handle : driver.getWindowHandles()) {

    if(!handle.equals(parent)) {
        driver.switchTo().window(handle);
        break;
    }
}

System.out.println(driver.getTitle());
```

Assuming the click opens exactly one new tab and it loads successfully, what happens?

A. Prints the new tab's title.

B. Prints the parent's title.

C. Closes the new tab.

D. Throws NoSuchWindowException.

**Answer: A**

Explanation: The explicit wait ensures the second handle exists, and the comparison identifies the new tab.

### Q47. New tab created using Selenium 4

```java
driver.switchTo().newWindow(WindowType.TAB);

driver.get("https://example.com");

driver.switchTo().newWindow(WindowType.TAB);

System.out.println(driver.getWindowHandles().size());
```

Initially one tab was open. Output?

A. 1

B. 2

C. 3

D. 4

**Answer: C - 3**

Explanation: Two new tabs are created, while the original tab remains open.

### Q48. TestNG execution with close()

```java
@Test
public void test1() {

    String parent = driver.getWindowHandle();

    driver.switchTo().newWindow(WindowType.TAB);

    driver.close();

    driver.switchTo().window(parent);

    Assert.assertEquals(
        driver.getWindowHandle(),
        parent
    );
}
```

What is the result?

A. Pass

B. Fail

C. NoSuchWindowException

D. TimeoutException

**Answer: A**

Explanation: The new tab is closed and the original tab is explicitly selected before the assertion.

### Q49. Advanced multiple-tab navigation

Initially one tab is open.

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);
String child1 = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);
String child2 = driver.getWindowHandle();

driver.switchTo().window(child1);

driver.close();

driver.switchTo().window(child2);

System.out.println(
    driver.getWindowHandles().size()
);
```

Output?

A. 1

B. 2

C. 3

D. NoSuchWindowException

**Answer: B - 2**

Explanation:

- Initially one tab.
- Create child1: two tabs.
- Create child2: three tabs.
- Close child1: two tabs remain.
- Switch to child2 successfully.

### Q50. Ultimate tricky question - close vs quit

Initially three tabs are open in one WebDriver session.

```java
String parent = driver.getWindowHandle();

driver.switchTo().newWindow(WindowType.TAB);

driver.switchTo().newWindow(WindowType.TAB);

driver.close();

System.out.println(
    driver.getWindowHandles().size()
);

driver.quit();
```

What is the result?

A. Prints 3, then closes all tabs.

B. Prints 2, then closes all remaining tabs and terminates the session.

C. Prints 1, then closes only one tab.

D. Throws NoSuchWindowException before printing.

**Answer: B - 2**

Explanation:

1. Initially three tabs.
2. First new tab → four.
3. Second new tab → five.
4. `close()` closes the currently selected tab → four remain.

Correction: The correct answer is **not B's printed value**. The output is **4**, followed by `quit()` closing the remaining four tabs and terminating the session. Therefore, none of the original options is correct.

---

# Final revision - Important Selenium methods

| Method | Purpose |
| --- | --- |
| `getWindowHandle()` | Returns current tab/window handle |
| `getWindowHandles()` | Returns all open handles |
| `switchTo().window(handle)` | Switches to a specific tab/window |
| `switchTo().newWindow(WindowType.TAB)` | Creates a new tab and switches to it |
| `switchTo().newWindow(WindowType.WINDOW)` | Creates a new browser window and switches to it |
| `getTitle()` | Returns current tab title |
| `getCurrentUrl()` | Returns current tab URL |
| `close()` | Closes only the current tab/window |
| `quit()` | Closes all session windows and terminates WebDriver |
| `numberOfWindowsToBe(n)` | Waits for exactly n open windows |

## Most important code pattern for your exam

**Scenario: Open a new tab, switch to it, validate title, close it and return to the parent.**

```java
@Test
public void handleMultipleTabs() {

    String parent = driver.getWindowHandle();

    driver.findElement(By.id("openTab")).click();

    WebDriverWait wait =
        new WebDriverWait(driver, Duration.ofSeconds(10));

    wait.until(
        ExpectedConditions.numberOfWindowsToBe(2)
    );

    for(String handle : driver.getWindowHandles()) {

        if(!handle.equals(parent)) {

            driver.switchTo().window(handle);
            break;
        }
    }

    Assert.assertEquals(
        driver.getTitle(),
        "Example Domain"
    );

    driver.close();

    driver.switchTo().window(parent);
}
```

**Five traps to remember for Infosys MCQs:**

1. `getWindowHandle()` returns String; `getWindowHandles()` returns Set of String.
2. Window handles have no guaranteed opening order.
3. `close()` closes the current tab, not all tabs.
4. After `close()`, explicitly switch to a valid remaining handle.
5. `quit()` terminates the entire WebDriver session.

### ChatGPT

# Selenium WebDriver - Handling JavaScript Popups, Alerts, Confirmations and Prompts

(Infosys assessment preparation) (40 MCQs) (Advanced code-based practice)

**Question distribution:**

- Part 1: 10 conceptual MCQs.
- Part 2: 30 advanced and tricky MCQs with HTML snippets, Selenium Java code and output prediction.

All questions cover Selenium WebDriver with Java and TestNG.

## Important HTML popup types

Before attempting the questions, understand these three JavaScript popup types.

**1. Alert popup**

```html
<button onclick="alert('Welcome!')">
    Show Alert
</button>
```

- Contains a message and OK button.
- Use `accept()` to close it.

---

**2. Confirmation popup**

```html
<button onclick="confirm('Are you sure?')">
    Confirm
</button>
```

- Contains OK and Cancel buttons.
- `accept()` means OK.
- `dismiss()` means Cancel.

---

**3. Prompt popup**

```html
<button onclick="prompt('Enter your name:')">
    Enter Name
</button>
```

- Contains a text input, OK and Cancel.
- `sendKeys()` enters text.
- `accept()` submits the entered value.
- `dismiss()` cancels the prompt.

### Important Selenium Alert methods

| Method | Purpose |
| --- | --- |
| `driver.switchTo().alert()` | Switch to alert |
| `alert.accept()` | Click OK |
| `alert.dismiss()` | Click Cancel |
| `alert.getText()` | Retrieve popup message |
| `alert.sendKeys("Sai")` | Enter text into prompt |
| `ExpectedConditions.alertIsPresent()` | Wait for alert |

---

# Part 1 - 10 Conceptual MCQs

### Q1. Which interface is used to handle JavaScript alerts in Selenium?

A. WebElement

B. Alert

C. JavascriptExecutor

D. Window

**Answer: B**

Explanation: Selenium provides the `Alert` interface to interact with JavaScript alert, confirmation and prompt dialogs.

### Q2. Which command switches WebDriver control to an alert?

A. `driver.alert()`

B. `driver.switchTo().alert()`

C. `driver.getAlert()`

D. `driver.switchTo().popup()`

**Answer: B**

Explanation: `switchTo().alert()` returns an Alert reference representing the currently active JavaScript dialog.

### Q3. Which popup supports entering text?

A. Alert

B. Confirmation

C. Prompt

D. All three

**Answer: C**

Explanation: A prompt contains a text input field and supports `sendKeys()`.

### Q4. What does `accept()` do in a confirmation popup?

A. Clicks Cancel.

B. Clicks OK.

C. Refreshes the page.

D. Closes the browser.

**Answer: B**

Explanation: `accept()` accepts the confirmation dialog.

### Q5. What does `dismiss()` do in a confirmation popup?

A. Clicks OK.

B. Clicks Cancel.

C. Enters text.

D. Retrieves the message.

**Answer: B**

Explanation: `dismiss()` cancels the confirmation dialog.

### Q6. Which method retrieves the message displayed in an alert?

A. `getMessage()`

B. `getText()`

C. `getAlertText()`

D. `getValue()`

**Answer: B**

Explanation: `getText()` retrieves the alert's displayed text.

### Q7. What happens if `driver.switchTo().alert()` is executed when no alert is present?

A. Returns null.

B. NoAlertPresentException.

C. NoSuchElementException.

D. TimeoutException automatically.

**Answer: B**

Explanation: Selenium throws `NoAlertPresentException` when no alert is available at the time of switching.

### Q8. Which ExpectedCondition is used to wait for an alert?

A. `alertIsPresent()`

B. `elementIsPresent()`

C. `popupIsPresent()`

D. `windowIsPresent()`

**Answer: A**

Explanation:

```java
wait.until(ExpectedConditions.alertIsPresent());
```

It waits until an alert is available and returns its Alert reference.

### Q9. Are JavaScript alerts normal HTML DOM elements?

A. Yes, they can be located using XPath.

B. Yes, they can be located using CSS selectors.

C. No, they are browser-native JavaScript dialogs.

D. They are WebElements.

**Answer: C**

Explanation: JavaScript dialogs are browser-native dialogs, not ordinary HTML DOM elements. Handle them using Selenium's Alert interface.

### Q10. What is the difference between `accept()` and `dismiss()` in a prompt?

A. Both submit the prompt.

B. `accept()` submits the entered value; `dismiss()` cancels the prompt.

C. Both enter text.

D. `dismiss()` submits the entered value.

**Answer: B**

Explanation: Accepting a prompt returns the entered text from `window.prompt()`. Dismissing it returns null.

---

# Part 2 - 30 Advanced and Tricky MCQs

## Section A - Alert popup HTML + Selenium code

### Q11. Predict the output.

HTML:

```html
<button id="btn"
 onclick="alert('Welcome to Selenium')">
 Show Alert
</button>
```

Java:

```java
driver.findElement(By.id("btn")).click();

Alert a = driver.switchTo().alert();

System.out.println(a.getText());
```

What is printed?

A. Show Alert

B. Welcome to Selenium

C. null

D. NoSuchElementException

**Answer: B**

Explanation: Clicking the button triggers the alert. `getText()` retrieves its message.

### Q12. What happens?

HTML:

```html
<button onclick="alert('Hello')">
 Alert
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.accept();

System.out.println("Completed");
```

A. Hello is printed.

B. Completed is printed.

C. NoAlertPresentException.

D. Compilation error.

**Answer: B**

Explanation: The alert is accepted and dismissed. The subsequent print statement executes.

### Q13. Identify the incorrect statement.

HTML:

```html
<button onclick="alert('Testing')">
 Click
</button>
```

A.

```java
Alert a = driver.switchTo().alert();
a.accept();
```

B.

```java
Alert a = driver.switchTo().alert();
System.out.println(a.getText());
```

C.

```java
Alert a = driver.switchTo().alert();
a.sendKeys("Sai");
```

D.

```java
Alert a = driver.switchTo().alert();
a.dismiss();
```

**Answer: C**

Explanation: `sendKeys()` is intended for prompt dialogs with a text input. A simple alert has no text input.

### Q14. What is the result?

HTML:

```html
<button onclick="alert('Delete successful')">
 Delete
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.dismiss();
```

A. Alert is dismissed.

B. Alert remains open.

C. Alert is accepted.

D. Browser closes.

**Answer: A**

Explanation: `dismiss()` closes the alert. For a simple alert, both accept and dismiss close it.

### Q15. Predict the result.

HTML:

```html
<button onclick="alert('Welcome')">
 Open
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

System.out.println(a.getText());

a.accept();

System.out.println(a.getText());
```

A. Welcome, Welcome

B. Welcome, NoAlertPresentException

C. NoAlertPresentException immediately.

D. null, null

**Answer: B**

Explanation: The first `getText()` succeeds. After `accept()`, the dialog is closed. Calling `getText()` on the old alert reference will normally result in `NoAlertPresentException`.

---

## Section B - Confirmation popup HTML + Selenium code

### Q16. Predict the output.

HTML:

```html
<p id="result"></p>

<button onclick="
document.getElementById('result').innerHTML =
confirm('Are you sure?');
">
 Confirm
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.accept();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. true

B. false

C. Are you sure?

D. null

**Answer: A**

Explanation: `confirm()` returns Boolean true when OK is selected.

### Q17. What happens when dismiss() is executed?

HTML:

```html
<p id="result"></p>

<button onclick="
document.getElementById('result').innerHTML =
confirm('Delete record?');
">
 Delete
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.dismiss();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. true

B. false

C. Delete record?

D. NoAlertPresentException

**Answer: B**

Explanation: Clicking Cancel causes JavaScript `confirm()` to return false.

### Q18. What is printed?

HTML:

```html
<script>
function check() {
    let result = confirm("Continue?");
    document.getElementById("out").innerHTML = result;
}
</script>

<button onclick="check()">Continue</button>
<p id="out"></p>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

System.out.println(a.getText());

a.dismiss();
```

A. true

B. false

C. Continue?

D. null

**Answer: C**

Explanation: `getText()` returns the confirmation message, not its Boolean result.

### Q19. Predict the output.

HTML:

```html
<button onclick="confirm('Proceed?')">
 Proceed
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.accept();

System.out.println("OK clicked");

a.dismiss();
```

A. OK clicked

B. NoAlertPresentException after printing OK clicked

C. NoAlertPresentException before printing OK clicked

D. Compilation error

**Answer: B**

Explanation: The first `accept()` closes the dialog. The print statement executes. A second interaction with the closed dialog fails.

### Q20. Which statement is correct?

HTML:

```html
<button onclick="confirm('Are you sure?')">
 Confirm
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

System.out.println(a.getText());

a.dismiss();
```

A. The popup message is printed and Cancel is selected.

B. The popup message is printed and OK is selected.

C. The browser closes.

D. The prompt accepts a text value.

**Answer: A**

Explanation: `getText()` retrieves the message and `dismiss()` selects Cancel.

---

## Section C - Prompt popup HTML + Selenium code

### Q21. Predict the output.

HTML:

```html
<p id="output"></p>

<button onclick="
let name = prompt('Enter your name:');
document.getElementById('output').innerHTML = name;
">
 Enter
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.sendKeys("Sai");

a.accept();

System.out.println(
    driver.findElement(By.id("output")).getText()
);
```

A. Enter your name

B. Sai

C. null

D. NoSuchElementException

**Answer: B**

Explanation: `sendKeys()` enters Sai into the prompt. `accept()` submits the value, which is displayed in the paragraph.

### Q22. What is the result?

HTML:

```html
<p id="output"></p>

<button onclick="
let name = prompt('Enter name:');
document.getElementById('output').innerHTML = name;
">
 Enter
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.sendKeys("John");

a.dismiss();

System.out.println(
    driver.findElement(By.id("output")).getText()
);
```

A. John

B. null as text

C. Empty string

D. NoAlertPresentException

**Answer: B**

Explanation: `prompt()` returns JavaScript null when Cancel is selected. Assigning null to `innerHTML` converts it into the text `"null"`.

### Q23. What is the output?

HTML:

```html
<button onclick="prompt('Enter age:')">
 Enter Age
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

System.out.println(a.getText());

a.sendKeys("25");

System.out.println(a.getText());
```

A. Enter age: followed by 25

B. Enter age: followed by Enter age:

C. 25 followed by 25

D. NoAlertPresentException

**Answer: B**

Explanation: `getText()` returns the prompt message, not the text entered into its input field.

### Q24. What happens?

HTML:

```html
<button onclick="prompt('Enter city:')">
 City
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.sendKeys("Chennai");

a.accept();

a.sendKeys("Bangalore");
```

A. Bangalore replaces Chennai.

B. Chennai is submitted, then the final sendKeys fails.

C. Both values are submitted.

D. Compilation error.

**Answer: B**

Explanation: After `accept()`, the prompt closes. Calling `sendKeys()` on the dismissed prompt fails with `NoAlertPresentException`.

### Q25. Predict the output.

HTML:

```html
<p id="result"></p>

<button onclick="
let x = prompt('Enter value:','100');
document.getElementById('result').innerHTML = x;
">
 Enter
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

System.out.println(a.getText());

a.accept();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. 100 followed by 100

B. Enter value: followed by 100

C. null followed by 100

D. Compilation error

**Answer: B**

Explanation: The first argument to `prompt()` is the message; the second is the default input value. Accepting without changing it submits `"100"`.

---

## Section D - Advanced tricky Selenium and TestNG questions

### Q26. What happens when an alert is not present?

```java
@Test
public void testAlert() {

    Alert a = driver.switchTo().alert();

    System.out.println(a.getText());
}
```

Assume no alert is open.

A. Prints null.

B. NoAlertPresentException.

C. NoSuchElementException.

D. Test passes.

**Answer: B**

Explanation: Selenium cannot switch to an alert that does not exist.

### Q27. Identify the correct code to wait for an alert.

A.

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

Alert a = wait.until(
    ExpectedConditions.alertIsPresent()
);
```

B.

```java
driver.waitForAlert();
```

C.

```java
wait.until(ExpectedConditions.elementToBeClickable(
    By.id("alert")
));
```

D.

```java
Alert a = driver.findAlert();
```

**Answer: A**

Explanation: `alertIsPresent()` waits until an alert appears and returns its Alert reference.

### Q28. Predict the output.

HTML:

```html
<button onclick="alert('First')">
 First
</button>

<button onclick="alert('Second')">
 Second
</button>
```

Java:

```java
driver.findElements(By.tagName("button"))
      .get(0).click();

Alert a = driver.switchTo().alert();

System.out.println(a.getText());

a.accept();

driver.findElements(By.tagName("button"))
      .get(1).click();

System.out.println(
    driver.switchTo().alert().getText()
);
```

A. First followed by Second

B. Second followed by First

C. First followed by NoAlertPresentException

D. Compilation error

**Answer: A**

Explanation: The first button triggers the first alert. After accepting it, the second button can trigger the second alert.

### Q29. What happens?

HTML:

```html
<button onclick="alert('Welcome')">
 Open
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

String text = driver.switchTo().alert().getText();

Assert.assertEquals(text, "Hello");
```

A. Test passes.

B. AssertionError.

C. NoAlertPresentException.

D. TimeoutException.

**Answer: B**

Explanation: Actual text is `"Welcome"`, but expected text is `"Hello"`.

### Q30. Identify the issue.

HTML:

```html
<button onclick="alert('Hello')">
 Alert
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

driver.findElement(By.xpath("//button")).click();
```

A. Both buttons are clicked.

B. Second WebElement interaction may fail because a JavaScript alert is blocking normal page interaction.

C. Alert automatically closes.

D. Selenium ignores the alert.

**Answer: B**

Explanation: An open JavaScript dialog blocks normal page interaction. Selenium may throw `UnhandledAlertException` if an operation is attempted without handling the alert.

### Q31. Predict the output.

HTML:

```html
<p id="result"></p>

<button onclick="
let x = confirm('Proceed?');
document.getElementById('result').innerHTML = x;
">
 Click
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

String text = a.getText();

a.accept();

System.out.println(text);
```

A. true

B. false

C. Proceed?

D. null

**Answer: C**

Explanation: `getText()` stores the alert message in a String before the dialog is accepted.

### Q32. What is the output?

HTML:

```html
<button onclick="alert('Testing')">
 Test
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.accept();

System.out.println(a);
```

A. Testing

B. Alert object reference may be printed.

C. null is guaranteed.

D. NoSuchElementException.

**Answer: B**

Explanation: `a` is a Java reference to the Alert implementation. Accepting the dialog does not automatically set that Java reference to null. Its printed representation is implementation-dependent.

### Q33. Predict the result.

HTML:

```html
<button onclick="prompt('Enter OTP:')">
 OTP
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.sendKeys("1234");

System.out.println(a.getText());

a.accept();
```

A. 1234

B. Enter OTP:

C. null

D. NoAlertPresentException

**Answer: B**

Explanation: `getText()` returns the prompt message, not the input value.

### Q34. What happens when this code executes?

HTML:

```html
<button onclick="alert('Hello')">
 Alert
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.accept();

a.accept();
```

A. Both calls succeed.

B. First succeeds; second throws NoAlertPresentException.

C. First fails; second succeeds.

D. Both throw NoAlertPresentException.

**Answer: B**

Explanation: After the first accept, the alert is no longer present.

### Q35. Identify the correct assertion.

HTML:

```html
<button onclick="confirm('Delete?')">
 Delete
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.dismiss();
```

Which assertion can verify that Cancel was selected, assuming the page displays the confirm result in an element with id `result`?

A.

```java
Assert.assertEquals(
    driver.findElement(By.id("result")).getText(),
    "false"
);
```

B.

```java
Assert.assertEquals(
    a.getText(), "false"
);
```

C.

```java
Assert.assertTrue(a.isDisplayed());
```

D.

```java
Assert.assertEquals(
    driver.getTitle(), "false"
);
```

**Answer: A**

Explanation: `confirm()` returns false after Cancel. The page can display that result as text.

### Q36. Advanced prompt behaviour.

HTML:

```html
<p id="result"></p>

<button onclick="
let name = prompt('Name?', 'Guest');
document.getElementById('result').innerHTML = name;
">
 Enter
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.sendKeys("Admin");

a.accept();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

Output?

A. Guest

B. Admin

C. Name?

D. null

**Answer: B**

Explanation: `sendKeys("Admin")` enters the new value, replacing the prompt's default text.

### Q37. What is the purpose of this code?

```java
Alert a = wait.until(
    ExpectedConditions.alertIsPresent()
);

String message = a.getText();

Assert.assertEquals(message, "Success");

a.accept();
```

A. Waits for an HTML element.

B. Waits for an alert, verifies its text and accepts it.

C. Opens a new browser tab.

D. Dismisses an alert without reading it.

**Answer: B**

Explanation: This is a common alert validation workflow in Selenium TestNG automation.

### Q38. Predict the output.

HTML:

```html
<p id="result"></p>

<button onclick="
let answer = confirm('Continue?');
document.getElementById('result').innerHTML = answer;
">
 Continue
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

Alert a = driver.switchTo().alert();

a.accept();

a.dismiss();
```

A. Test passes.

B. Second interaction throws NoAlertPresentException.

C. Result becomes false.

D. Result becomes null.

**Answer: B**

Explanation: Accepting the confirmation closes the dialog. Calling dismiss afterwards cannot operate on a dialog that no longer exists.

### Q39. Advanced exception handling.

HTML:

```html
<button onclick="alert('Warning')">
 Warning
</button>
```

Java:

```java
driver.findElement(By.tagName("button")).click();

try {
    Alert a = driver.switchTo().alert();

    System.out.println(a.getText());

    a.accept();

} catch(NoAlertPresentException e) {

    System.out.println("No Alert");
}
```

What happens?

A. Warning

B. No Alert

C. Both Warning and No Alert

D. Compilation error

**Answer: A**

Explanation: The alert is present, so the try block executes successfully and the catch block is skipped.

### Q40. Ultimate tricky MCQ - Combined popup interaction.

HTML:

```html
<p id="result"></p>

<button id="btn" onclick="
alert('Welcome');

let choice = confirm('Continue?');

let name = prompt('Enter name:', 'Guest');

document.getElementById('result').innerHTML =
choice + '-' + name;
">
 Start
</button>
```

Java:

```java
driver.findElement(By.id("btn")).click();

Alert a = driver.switchTo().alert();

System.out.println(a.getText());

a.accept();

Alert b = driver.switchTo().alert();

System.out.println(b.getText());

b.dismiss();

Alert c = driver.switchTo().alert();

System.out.println(c.getText());

c.sendKeys("Sai");

c.accept();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

What is the output?

A.

```text
Welcome
Continue?
Enter name:
false-Sai
```

B.

```text
Welcome
Continue?
Enter name:
true-Sai
```

C.

```text
Welcome
false
Sai
```

D. NoAlertPresentException after the first alert.

(Answer: A)

Explanation:

1. First alert displays `Welcome`; accept it.
2. Confirmation displays `Continue?`; dismiss it, returning false.
3. Prompt displays `Enter name:`; enter Sai and accept.
4. JavaScript combines the values into `false-Sai`.

---

# Final revision - Important exam traps

| Concept | Remember |
| --- | --- |
| Alert | Message + OK |
| Confirm | Message + OK + Cancel |
| Prompt | Message + text input + OK + Cancel |
| `accept()` | OK |
| `dismiss()` | Cancel |
| `getText()` | Reads popup message |
| `sendKeys()` | Enters prompt text |
| `alertIsPresent()` | Explicit wait |
| `NoAlertPresentException` | No active alert |
| `UnhandledAlertException` | Unexpected dialog blocks an operation |

## Important distinction: Alert vs HTML popup

| JavaScript alert | HTML modal popup |
| --- | --- |
| Browser-native dialog | Part of HTML DOM |
| Use `switchTo().alert()` | Use XPath/CSS |
| Use `accept()` / `dismiss()` | Use WebElement click |
| Cannot inspect using normal DOM locators | Can inspect using browser DevTools |

**Exam tip:** The most common tricky questions involve calling `accept()` twice, using `sendKeys()` on an alert, confusing `getText()` with prompt input, and forgetting to handle an unexpected alert before interacting with the page.

### ChatGPT

# Selenium WebDriver - Actions Class: Drag and Drop & Mouse Actions

(Infosys assessment preparation) (45 MCQs) (Advanced code + output questions)

Based on your syllabus screenshot, the questions cover:

1. Drag and Drop using Actions class.
2. Mouse Hover - `moveToElement()`.
3. Double Click - `doubleClick()`.
4. Right Click - `contextClick()`.
5. Important Actions class methods.
6. HTML event handling with Selenium TestNG code.

**Question distribution:**

- Part 1: 15 moderate conceptual MCQs.
- Part 2: 30 advanced HTML + Selenium code-based MCQs.

Assume Selenium 4, Java and TestNG.

# Part 1 - 15 Moderate Conceptual MCQs

### Q1. Which class is used to perform mouse and keyboard interactions in Selenium?

A. Mouse

B. Actions

C. WebElement

D. JavascriptExecutor

**Answer: B**

Explanation: Selenium provides the `Actions` class to perform complex user interactions such as mouse hover, drag and drop, double click and right click.

### Q2. How do you create an Actions class object?

A.

```java
Actions act = new Actions();
```

B.

```java
Actions act = new Actions(driver);
```

C.

```java
Actions act = driver.Actions();
```

D.

```java
Actions act = driver.getActions();
```

**Answer: B**

Explanation: Actions requires the WebDriver instance to perform browser interactions.

### Q3. Which method performs drag and drop?

A. `drag()`

B. `drop()`

C. `dragAndDrop()`

D. `moveAndDrop()`

**Answer: C**

Explanation:

```java
act.dragAndDrop(source, target).perform();
```

### Q4. Which method is used for mouse hover?

A. `hover()`

B. `moveToElement()`

C. `mouseOver()`

D. `moveMouse()`

**Answer: B**

Explanation: `moveToElement()` moves the mouse pointer to the centre of the specified WebElement by default.

### Q5. Which method performs a double click?

A. `doubleClick()`

B. `twoClick()`

C. `clickTwice()`

D. `multipleClick()`

**Answer: A**

Explanation:

```java
act.doubleClick(element).perform();
```

### Q6. Which method performs a right-click operation?

A. `rightClick()`

B. `contextClick()`

C. `mouseRightClick()`

D. `rightButton()`

**Answer: B**

Explanation: `contextClick()` performs a context-click, generally equivalent to right-click.

### Q7. What is the purpose of `perform()`?

A. Locates the element.

B. Executes the built interaction sequence.

C. Refreshes the browser.

D. Creates an Actions object.

**Answer: B**

Explanation: `perform()` executes the action sequence. Without executing the sequence, the interaction is not performed.

### Q8. What is the purpose of `build()`?

A. Builds an Action object from the accumulated actions.

B. Builds an HTML page.

C. Creates a WebDriver instance.

D. Locates the target element.

**Answer: A**

Explanation:

```java
Action action = act
    .moveToElement(element)
    .click()
    .build();

action.perform();
```

`build()` creates a composite Action, and `perform()` executes it.

### Q9. Which method is used to hold the mouse button?

A. `hold()`

B. `clickAndHold()`

C. `mouseHold()`

D. `pressMouse()`

**Answer: B**

Explanation: `clickAndHold()` presses and holds the left mouse button.

### Q10. Which method releases a previously held mouse button?

A. `release()`

B. `mouseUp()`

C. `drop()`

D. `endClick()`

**Answer: A**

Explanation: `release()` releases the currently held mouse button, optionally at a specified WebElement.

### Q11. Which is the correct sequence for manually performing drag and drop?

A. `release().clickAndHold().moveToElement()`

B. `clickAndHold().moveToElement().release()`

C. `moveToElement().release().clickAndHold()`

D. `doubleClick().release()`

**Answer: B**

Explanation: First hold the source, move to the target and release the mouse button.

### Q12. What does `moveToElement(element, xOffset, yOffset)` do?

A. Moves to the element's centre.

B. Moves to a specified offset from the element's top-left corner.

C. Clicks the element.

D. Scrolls the element to the bottom.

**Answer: B**

Explanation: The offsets are relative to the element's in-view centre point?

Important correction: Selenium's `moveToElement(element, xOffset, yOffset)` offsets are relative to the element's in-view centre point, not its top-left corner.

### Q13. What is the difference between `click()` and `doubleClick()` in Actions?

A. Both perform the same interaction.

B. `click()` performs a single click; `doubleClick()` performs a double-click interaction.

C. `doubleClick()` performs right-click.

D. `click()` performs drag and drop.

**Answer: B**

Explanation: `doubleClick()` generates a double-click interaction using the left mouse button.

### Q14. Which method is used to pause an Actions sequence?

A. `wait()`

B. `sleep()`

C. `pause(Duration.ofSeconds(2))`

D. `delay()`

**Answer: C**

Explanation:

```java
act.moveToElement(element)
   .pause(Duration.ofSeconds(2))
   .click()
   .perform();
```

### Q15. What happens if you use `moveToElement()` on an element that is not interactable or cannot be reached?

A. It always succeeds.

B. It may result in MoveTargetOutOfBoundsException or another interaction-related exception.

C. It automatically refreshes the page.

D. It automatically performs a click.

**Answer: B**

Explanation: The element must have a usable position in the viewport. Depending on the failure, Selenium can throw interaction-related exceptions.

---

# Part 2 - 30 Advanced HTML + Selenium Code-Based MCQs

## Section A - Drag and Drop: HTML + Selenium

### Q16. Predict the output.

HTML:

```html
<div id="source"
     draggable="true">
    Source
</div>

<div id="target">
    Target
</div>

<script>
document.getElementById("target")
.addEventListener("drop", function() {
    this.innerHTML = "Dropped";
});
</script>
```

Java:

```java
WebElement source =
    driver.findElement(By.id("source"));

WebElement target =
    driver.findElement(By.id("target"));

Actions act = new Actions(driver);

act.dragAndDrop(source, target).perform();

System.out.println(target.getText());
```

A. Source

B. Target

C. Dropped

D. NoSuchElementException

**Answer: B**

Explanation: The HTML does not implement the complete native HTML5 drag-and-drop protocol. The target has no `dragover` handler calling `preventDefault()`, so the drop event is not guaranteed to fire. Selenium's Actions sequence alone does not guarantee a successful HTML5 drop.

### Q17. What is the purpose of `dragAndDrop()`?

A. Clicks the source and target separately.

B. Holds the source, moves to the target and releases.

C. Double-clicks the source.

D. Right-clicks the target.

**Answer: B**

Explanation: It performs a compound drag-and-drop interaction.

### Q18. Predict the output.

HTML:

```html
<div id="source">A</div>
<div id="target">B</div>
```

Java:

```java
WebElement source =
    driver.findElement(By.id("source"));

WebElement target =
    driver.findElement(By.id("target"));

Actions act = new Actions(driver);

act.clickAndHold(source)
   .moveToElement(target)
   .release()
   .perform();

System.out.println(target.getText());
```

A. A

B. B

C. Empty string

D. Compilation error

**Answer: B**

Explanation: The HTML does not implement a drop handler that changes the target text. Actions performs mouse interactions but does not automatically transfer text between elements.

### Q19. What happens when `release()` is omitted?

HTML:

```html
<div id="source">Source</div>
<div id="target">Target</div>
```

Java:

```java
Actions act = new Actions(driver);

act.clickAndHold(
    driver.findElement(By.id("source"))
)
.moveToElement(
    driver.findElement(By.id("target"))
)
.perform();
```

A. Mouse is explicitly released at the target.

B. Mouse button remains held at the end of the performed sequence.

C. Source gets double-clicked.

D. Browser closes.

**Answer: B**

Explanation: `clickAndHold()` presses the mouse button. Without a subsequent release action, the sequence ends with the button held.

### Q20. Identify the correct code.

HTML:

```html
<div id="drag">Drag</div>
<div id="drop">Drop</div>
```

Which code performs drag and drop?

A.

```java
act.dragAndDrop(
    driver.findElement(By.id("drag")),
    driver.findElement(By.id("drop"))
).perform();
```

B.

```java
act.doubleClick(
    driver.findElement(By.id("drag"))
).perform();
```

C.

```java
act.contextClick(
    driver.findElement(By.id("drop"))
).perform();
```

D.

```java
act.moveToElement(
    driver.findElement(By.id("drop"))
).perform();
```

**Answer: A**

Explanation: `dragAndDrop(source, target)` is the dedicated drag-and-drop operation.

### Q21. Advanced output question.

HTML:

```html
<div id="box"
     onmousedown="this.innerHTML='Held'">
    Original
</div>
```

Java:

```java
WebElement box =
    driver.findElement(By.id("box"));

Actions act = new Actions(driver);

act.clickAndHold(box).perform();

System.out.println(box.getText());
```

A. Original

B. Held

C. null

D. Compilation error

**Answer: B**

Explanation: `clickAndHold()` triggers the mouse-down event. The HTML handler changes the content to Held.

### Q22. Predict the output.

HTML:

```html
<div id="box"
     onmouseup="this.innerHTML='Released'">
    Original
</div>
```

Java:

```java
WebElement box =
    driver.findElement(By.id("box"));

Actions act = new Actions(driver);

act.clickAndHold(box)
   .release()
   .perform();

System.out.println(box.getText());
```

A. Original

B. Released

C. Held

D. null

**Answer: B**

Explanation: `release()` triggers the mouse-up event, and the HTML handler changes the text.

### Q23. What happens?

HTML:

```html
<div id="source"
     onmousedown="this.innerHTML='Start'">
    Source
</div>

<div id="target"
     onmouseup="this.innerHTML='End'">
    Target
</div>
```

Java:

```java
Actions act = new Actions(driver);

act.clickAndHold(
    driver.findElement(By.id("source"))
)
.moveToElement(
    driver.findElement(By.id("target"))
)
.release()
.perform();

System.out.println(
    driver.findElement(By.id("source")).getText()
);

System.out.println(
    driver.findElement(By.id("target")).getText()
);
```

A.

```text
Start
End
```

B.

```text
Source
Target
```

C.

```text
End
Start
```

D. NoSuchElementException

**Answer: A**

Explanation:

- `clickAndHold()` triggers `mousedown` on source.
- `release()` triggers `mouseup` on target.

### Q24. Which statement about `dragAndDropBy()` is correct?

HTML:

```html
<div id="box">Box</div>
```

A. Moves the element to another WebElement.

B. Drags the element by the specified X and Y offsets.

C. Double-clicks the element.

D. Performs right-click.

**Answer: B**

Explanation:

```java
act.dragAndDropBy(element, 100, 50).perform();
```

The offsets are relative to the element's initial position.

### Q25. Predict the output.

HTML:

```html
<div id="box"
 onmousedown="this.innerHTML='Down'"
 onmouseup="this.innerHTML='Up'">
 Original
</div>
```

Java:

```java
WebElement box =
    driver.findElement(By.id("box"));

Actions act = new Actions(driver);

act.clickAndHold(box)
   .release(box)
   .perform();

System.out.println(box.getText());
```

A. Original

B. Down

C. Up

D. Compilation error

**Answer: C**

Explanation: Mouse-down changes the text to Down. Mouse-up then changes it to Up.

---

## Section B - Mouse Hover: moveToElement()

### Q26. Predict the output.

HTML:

```html
<div id="menu"
     onmouseover="this.innerHTML='Hovered'">
    Menu
</div>
```

Java:

```java
WebElement menu =
    driver.findElement(By.id("menu"));

Actions act = new Actions(driver);

act.moveToElement(menu).perform();

System.out.println(menu.getText());
```

A. Menu

B. Hovered

C. null

D. NoSuchElementException

**Answer: B**

Explanation: Moving the pointer onto the element triggers the mouseover event.

### Q27. What is the output?

HTML:

```html
<div id="menu"
     onmouseenter="this.innerHTML='Entered'"
     onmouseleave="this.innerHTML='Left'">
    Menu
</div>
```

Java:

```java
Actions act = new Actions(driver);

WebElement menu =
    driver.findElement(By.id("menu"));

act.moveToElement(menu).perform();

System.out.println(menu.getText());

act.moveByOffset(200, 200).perform();

System.out.println(menu.getText());
```

A.

```text
Entered
Left
```

B.

```text
Menu
Menu
```

C.

```text
Left
Entered
```

D.

```text
Entered
Entered
```

**Answer: A**, assuming the offset moves the pointer outside the menu.

Explanation: `moveToElement()` triggers mouseenter, and moving away triggers mouseleave.

### Q28. What is the difference between `moveToElement()` and `moveByOffset()`?

A. Both perform identical operations.

B. `moveToElement()` moves to an element; `moveByOffset()` moves relative to the current pointer position.

C. `moveByOffset()` moves to an element.

D. `moveToElement()` performs right-click.

**Answer: B**

Explanation: `moveByOffset(x,y)` uses the current pointer position as its reference.

### Q29. Predict the output.

HTML:

```html
<div id="parent">
    Parent
    <div id="child">Child</div>
</div>
```

Java:

```java
Actions act = new Actions(driver);

act.moveToElement(
    driver.findElement(By.id("parent"))
).perform();

System.out.println(
    driver.findElement(By.id("parent")).isDisplayed()
);
```

A. true

B. false

C. null

D. NoSuchElementException

**Answer: A**

Explanation: Mouse hover does not hide or remove the parent element.

### Q30. What happens?

HTML:

```html
<div id="menu"
 onmouseover="this.style.backgroundColor='red'">
 Menu
</div>
```

Java:

```java
Actions act = new Actions(driver);

act.moveToElement(
    driver.findElement(By.id("menu"))
);
```

A. Background becomes red.

B. No interaction is executed because perform() is missing.

C. Browser refreshes.

D. Element is deleted.

**Answer: B**

Explanation: `perform()` is required to execute the interaction sequence.

### Q31. Advanced mouse hover output.

HTML:

```html
<div id="menu"
 onmouseenter="this.innerHTML='Entered'"
 onmouseover="this.innerHTML='Over'">
 Menu
</div>
```

Java:

```java
Actions act = new Actions(driver);

act.moveToElement(
    driver.findElement(By.id("menu"))
).perform();

System.out.println(
    driver.findElement(By.id("menu")).getText()
);
```

A. Menu

B. Entered

C. Over

D. null

**Answer: C**

Explanation: Entering the element triggers `mouseenter` followed by `mouseover`. The second handler overwrites the first handler's text.

### Q32. Which method moves the mouse to the element and clicks it?

A.

```java
act.moveToElement(element).perform();
```

B.

```java
act.moveToElement(element)
   .click()
   .perform();
```

C.

```java
act.clickAndHold(element).perform();
```

D.

```java
act.moveByOffset(10,10).perform();
```

**Answer: B**

Explanation: `moveToElement()` alone only moves the pointer. `click()` must be added separately.

---

## Section C - Double Click and Right Click

### Q33. Predict the output.

HTML:

```html
<p id="result">Original</p>

<button id="btn"
 ondblclick="
 document.getElementById('result').innerHTML='Double Clicked'
 ">
 Click
</button>
```

Java:

```java
Actions act = new Actions(driver);

WebElement btn =
    driver.findElement(By.id("btn"));

act.doubleClick(btn).perform();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. Original

B. Double Clicked

C. Click

D. null

**Answer: B**

Explanation: `doubleClick()` generates a double-click interaction, triggering the `dblclick` handler.

### Q34. Predict the output.

HTML:

```html
<p id="result">Original</p>

<button id="btn"
 onclick="
 document.getElementById('result').innerHTML='Clicked'
 "
 ondblclick="
 document.getElementById('result').innerHTML='Double'
 ">
 Test
</button>
```

Java:

```java
Actions act = new Actions(driver);

act.doubleClick(
    driver.findElement(By.id("btn"))
).perform();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. Original

B. Clicked

C. Double

D. Test

**Answer: C**

Explanation: A double-click generates two click events followed by a double-click event. The final `ondblclick` handler changes the text to Double.

### Q35. Predict the output.

HTML:

```html
<p id="result">Original</p>

<button id="btn"
 oncontextmenu="
 document.getElementById('result').innerHTML='Right Clicked';
 return false;
 ">
 Right Click
</button>
```

Java:

```java
Actions act = new Actions(driver);

act.contextClick(
    driver.findElement(By.id("btn"))
).perform();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. Original

B. Right Clicked

C. Right Click

D. null

**Answer: B**

Explanation: `contextClick()` triggers the context-menu event. `return false` prevents the browser's default context menu.

### Q36. What happens if `return false` is removed?

HTML:

```html
<button id="btn"
 oncontextmenu="
 document.body.style.backgroundColor='red';
 ">
 Right Click
</button>
```

Java:

```java
Actions act = new Actions(driver);

act.contextClick(
    driver.findElement(By.id("btn"))
).perform();
```

A. The background can become red, and the browser's default context menu may also appear.

B. Right-click is ignored.

C. Browser closes.

D. Element is automatically double-clicked.

**Answer: A**

Explanation: The event handler executes, but the default context-menu behaviour is not cancelled.

### Q37. Predict the output.

HTML:

```html
<p id="result">Original</p>

<button id="btn"
 onclick="
 document.getElementById('result').innerHTML='Single';
 "
 ondblclick="
 document.getElementById('result').innerHTML='Double';
 ">
 Test
</button>
```

Java:

```java
Actions act = new Actions(driver);

act.click(
    driver.findElement(By.id("btn"))
).perform();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. Original

B. Single

C. Double

D. null

**Answer: B**

Explanation: A single click triggers `onclick`, not `ondblclick`.

### Q38. What happens?

HTML:

```html
<button id="btn"
 oncontextmenu="return false">
 Right Click
</button>
```

Java:

```java
Actions act = new Actions(driver);

act.contextClick(
    driver.findElement(By.id("btn"))
).perform();

System.out.println("Done");
```

A. Done is printed.

B. Compilation error.

C. NoSuchElementException.

D. Browser necessarily closes.

**Answer: A**

Explanation: The context-menu event is cancelled. Selenium continues executing after the interaction.

---

## Section D - Advanced Actions class and TestNG tricky questions

### Q39. Identify the output.

HTML:

```html
<p id="result">Original</p>

<button id="btn"
 onmousedown="
 document.getElementById('result').innerHTML='Down';
 "
 onmouseup="
 document.getElementById('result').innerHTML='Up';
 ">
 Click
</button>
```

Java:

```java
Actions act = new Actions(driver);

WebElement btn =
    driver.findElement(By.id("btn"));

act.clickAndHold(btn)
   .release(btn)
   .perform();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. Original

B. Down

C. Up

D. null

**Answer: C**

Explanation: Mouse-down triggers Down, then mouse-up overwrites it with Up.

### Q40. Predict the output.

HTML:

```html
<p id="result">Original</p>

<button id="btn"
 onmousedown="
 document.getElementById('result').innerHTML='Down';
 "
 onclick="
 document.getElementById('result').innerHTML='Click';
 ">
 Test
</button>
```

Java:

```java
Actions act = new Actions(driver);

act.click(
    driver.findElement(By.id("btn"))
).perform();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

A. Original

B. Down

C. Click

D. null

**Answer: C**

Explanation: The sequence triggers mousedown followed by mouseup and click. The final onclick handler overwrites the text.

### Q41. What is the result?

```java
Actions act = new Actions(driver);

Action action = act
    .moveToElement(element)
    .doubleClick()
    .build();

action.perform();
```

A. Only hover happens.

B. Hover followed by double-click happens.

C. Only right-click happens.

D. Compilation error.

**Answer: B**

Explanation: `build()` creates a composite action containing both interactions. `perform()` executes it.

### Q42. Identify the correct statement.

```java
Actions act = new Actions(driver);

act.moveToElement(element)
   .doubleClick(element)
   .perform();
```

A. Moves to the element, then double-clicks it.

B. Only double-clicks the element.

C. Performs right-click.

D. Performs drag and drop.

**Answer: A**

Explanation: Actions are chained and executed in sequence when `perform()` is called.

### Q43. Predict the result.

HTML:

```html
<button id="btn"
 ondblclick="this.innerHTML='Done'">
 Test
</button>
```

Java:

```java
Actions act = new Actions(driver);

act.doubleClick(
    driver.findElement(By.id("btn"))
);

System.out.println("Before");

act.perform();

System.out.println(
    driver.findElement(By.id("btn")).getText()
);
```

A.

```text
Before
Done
```

B.

```text
Done
Before
```

C.

```text
Test
Before
```

D. Compilation error.

**Answer: A**

Explanation: The first statement only builds the action sequence. `Before` prints before `perform()` executes the double-click.

### Q44. Advanced TestNG question.

HTML:

```html
<p id="result">Original</p>

<button id="btn"
 onclick="
 document.getElementById('result').innerHTML='Clicked';
 ">
 Test
</button>
```

Java:

```java
@Test
public void testClick() {

    Actions act = new Actions(driver);

    act.click(
        driver.findElement(By.id("btn"))
    ).perform();

    Assert.assertEquals(
        driver.findElement(By.id("result")).getText(),
        "Clicked"
    );
}
```

What happens?

A. Test passes.

B. AssertionError.

C. NoSuchElementException.

D. Compilation error.

**Answer: A**

Explanation: The click triggers the onclick handler, updating the paragraph to Clicked.

### Q45. Ultimate tricky question - Multiple mouse actions.

HTML:

```html
<p id="result">Original</p>

<button id="btn"
 onmouseover="
 document.getElementById('result').innerHTML='Hover';
 "
 onmousedown="
 document.getElementById('result').innerHTML='Down';
 "
 onmouseup="
 document.getElementById('result').innerHTML='Up';
 "
 onclick="
 document.getElementById('result').innerHTML='Click';
 "
 ondblclick="
 document.getElementById('result').innerHTML='Double';
 ">
 Test
</button>
```

Java:

```java
Actions act = new Actions(driver);

WebElement btn =
    driver.findElement(By.id("btn"));

act.moveToElement(btn)
   .click()
   .doubleClick()
   .perform();

System.out.println(
    driver.findElement(By.id("result")).getText()
);
```

What is the final output?

A. Hover

B. Click

C. Up

D. Double

(Answer: D)

Explanation:

1. `moveToElement()` triggers mouseover → Hover.
2. `click()` triggers mouse-down, mouse-up and click → Click.
3. `doubleClick()` generates another double-click interaction, including mouse and click events, followed by dblclick → Double.

The last event handler determines the final text.

---

# Quick revision - Important Actions class methods

| Method | Purpose |
| --- | --- |
| `click()` | Single left-click |
| `doubleClick()` | Double-click |
| `contextClick()` | Right-click |
| `moveToElement()` | Mouse hover |
| `moveByOffset(x,y)` | Move relative to pointer |
| `clickAndHold()` | Press and hold left button |
| `release()` | Release held button |
| `dragAndDrop(source,target)` | Drag source to target |
| `dragAndDropBy(element,x,y)` | Drag by offsets |
| `pause(Duration)` | Pause interaction sequence |
| `keyDown()` | Press keyboard key |
| `keyUp()` | Release keyboard key |
| `sendKeys()` | Send keyboard input |
| `build()` | Build composite Action |
| `perform()` | Execute interaction |

## Five important Infosys exam traps

1. `build()` does not execute an action; `perform()` executes it.
2. `moveToElement()` only moves the pointer; it does not click.
3. `clickAndHold()` requires `release()` to release the mouse button.
4. `contextClick()` is right-click, not double-click.
5. Double-click can trigger two `click` events and one `dblclick` event.

**Important practical note:** HTML5 drag-and-drop applications sometimes do not respond correctly to Selenium's basic `dragAndDrop()` because they depend on browser-specific drag events and `DataTransfer`. In those cases, the implementation may require a different interaction strategy.

### ChatGPT

# Selenium WebDriver - Dynamic Web Elements & Waits

(Infosys assessment preparation) (60 MCQs) (Moderate + Advanced)

**Topics covered:**

1. Implicit Wait - `implicitlyWait()`
2. Explicit Wait - `WebDriverWait`
3. `ExpectedConditions`
4. `Thread.sleep()`
5. Differences between implicit, explicit and static waits.
6. Dynamic web elements and AJAX loading.
7. Advanced Selenium Java + TestNG implementation questions.

**Question distribution:**

- Part 1: 40 conceptual MCQs.
- Part 2: 20 advanced implementation and output-based MCQs.

Assume Selenium 4, Java and TestNG.

# Part 1 - 40 Conceptual MCQs

## Section A - Implicit Wait (Q1-Q12)

### Q1. What is an implicit wait in Selenium?

A. Waits for a particular element to become clickable.

B. Defines the maximum time WebDriver waits when locating elements.

C. Waits for the entire browser to load images.

D. Pauses Java execution for a fixed duration.

**Answer: B**

Explanation: Implicit wait tells WebDriver to poll the DOM for an element when locating it until the specified timeout expires.

### Q2. Which is the correct Selenium 4 syntax for implicit wait?

A.

```java
driver.manage().timeouts().implicitlyWait(10);
```

B.

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));
```

C.

```java
driver.implicitlyWait(10);
```

D.

```java
driver.wait(10);
```

**Answer: B**

Explanation: Selenium 4 uses `Duration` to specify the implicit wait timeout.

### Q3. What is the default implicit wait time?

A. 5 seconds

B. 10 seconds

C. 30 seconds

D. 0 seconds

**Answer: D**

Explanation: By default, Selenium does not wait for elements. The implicit wait is zero.

### Q4. Implicit wait is applicable to which methods?

A. Only click()

B. Only sendKeys()

C. Element-location operations such as findElement() and findElements()

D. All Java statements

**Answer: C**

Explanation: Implicit wait affects element-location operations, not arbitrary Java execution or every WebElement interaction.

### Q5. What happens when an element is found before the implicit wait expires?

A. Selenium continues waiting until the full timeout.

B. Selenium immediately returns the element.

C. Selenium throws TimeoutException.

D. Browser refreshes.

**Answer: B**

Explanation: The specified time is a maximum wait, not a mandatory waiting duration.

### Q6. What happens if an element is not found within the implicit wait?

A. NoSuchElementException

B. TimeoutException

C. ElementNotInteractableException

D. StaleElementReferenceException

**Answer: A**

Explanation: `findElement()` throws `NoSuchElementException` after the implicit wait expires.

### Q7. What happens if `implicitlyWait()` is called again with a different duration?

A. Both wait durations are added.

B. The latest duration replaces the previous duration.

C. Selenium throws an exception.

D. Both waits execute simultaneously.

**Answer: B**

Explanation: Implicit wait is a session-level timeout setting. The latest setting replaces the earlier one.

### Q8. Is implicit wait applicable to dynamically loaded AJAX elements?

A. No.

B. Yes, when the element is not yet present in the DOM.

C. Only for static HTML.

D. Only for dropdowns.

**Answer: B**

Explanation: It can wait for an element to appear in the DOM, even when AJAX loads it asynchronously.

### Q9. Does implicit wait guarantee that an element becomes clickable?

A. Yes.

B. No, it only affects element location.

C. Yes, if set to 30 seconds.

D. Only in Chrome.

**Answer: B**

Explanation: An element may exist in the DOM but still be hidden, disabled or obstructed.

### Q10. What happens when `findElements()` cannot find any matching elements after the implicit wait?

A. NoSuchElementException

B. Returns null

C. Returns an empty list

D. TimeoutException

**Answer: C**

Explanation: `findElements()` returns an empty list rather than throwing `NoSuchElementException`.

### Q11. Which statement about implicit wait is correct?

A. It applies only to one WebElement.

B. It is configured for the WebDriver session.

C. It is configured separately for every XPath.

D. It is a JavaScript wait.

**Answer: B**

Explanation: Once configured, the implicit wait applies to subsequent element-location operations throughout the session.

### Q12. Which wait is generally unsuitable when you need to wait for a particular condition such as visibility or clickability?

A. Explicit wait

B. WebDriverWait

C. Implicit wait

D. FluentWait

**Answer: C**

Explanation: Implicit wait does not support condition-specific waiting.

---

## Section B - Explicit Wait and WebDriverWait (Q13-Q28)

### Q13. What is explicit wait?

A. Waits for a fixed duration regardless of element state.

B. Waits until a specified condition becomes true or the timeout expires.

C. Waits for the complete website to close.

D. Waits only for page loading.

**Answer: B**

Explanation: Explicit wait is condition-based.

### Q14. Which class is used for explicit waits?

A. WebElementWait

B. WebDriverWait

C. ElementWait

D. BrowserWait

**Answer: B**

Explanation: `WebDriverWait` is Selenium's specialized explicit-wait implementation.

### Q15. What is the correct syntax?

A.

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));
```

B.

```java
WebDriverWait wait = new WebDriverWait(10);
```

C.

```java
WebDriverWait wait =
    new WebDriverWait(Duration.ofSeconds(10));
```

D.

```java
wait.driver(10);
```

**Answer: A**

Explanation: Selenium 4 WebDriverWait accepts a WebDriver and a Duration.

### Q16. Which method is used to execute an explicit wait condition?

A. sleep()

B. until()

C. perform()

D. execute()

**Answer: B**

Explanation:

```java
wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

### Q17. What happens when an explicit wait condition becomes true before the timeout?

A. It continues waiting until the timeout.

B. It immediately returns the condition's result.

C. It throws TimeoutException.

D. It refreshes the page.

**Answer: B**

Explanation: Explicit wait stops as soon as the expected condition is satisfied.

### Q18. Which ExpectedCondition checks whether an element is present in the DOM?

A. visibilityOfElementLocated()

B. presenceOfElementLocated()

C. elementToBeClickable()

D. invisibilityOfElementLocated()

**Answer: B**

Explanation: Presence checks DOM existence, not visibility.

### Q19. Which condition checks whether an element is visible?

A. presenceOfElementLocated()

B. visibilityOfElementLocated()

C. titleContains()

D. alertIsPresent()

**Answer: B**

Explanation: Visibility requires the element to be present and visible with non-zero dimensions.

### Q20. Which condition checks whether an element is visible and enabled?

A. elementToBeClickable()

B. presenceOfElementLocated()

C. invisibilityOf()

D. textToBePresentInElement()

**Answer: A**

Explanation: `elementToBeClickable()` checks visibility and enabled state. It does not guarantee that no other element will intercept the click.

### Q21. Which condition waits until an element disappears?

A. visibilityOf()

B. invisibilityOfElementLocated()

C. presenceOfElementLocated()

D. elementToBeClickable()

**Answer: B**

Explanation: It succeeds when the element is invisible, absent or stale.

### Q22. Which ExpectedCondition is used to wait for an alert?

A. alertPresent()

B. alertIsPresent()

C. waitForAlert()

D. popupPresent()

**Answer: B**

Explanation:

```java
wait.until(ExpectedConditions.alertIsPresent());
```

### Q23. Which condition waits for a particular page title?

A. titleIs()

B. titleContains()

C. Both A and B

D. titlePresent()

**Answer: C**

Explanation:

- `titleIs("Dashboard")` checks exact title equality.
- `titleContains("Dashboard")` checks whether the title contains the supplied text.

### Q24. What is the default polling interval of WebDriverWait in Selenium 4?

A. 100 milliseconds

B. 250 milliseconds

C. 500 milliseconds

D. 5 seconds

**Answer: C**

Explanation: The default polling interval is 500 milliseconds. It can be customized.

### Q25. What happens when an explicit wait condition is not satisfied before the timeout?

A. NoSuchElementException always.

B. TimeoutException.

C. InterruptedException.

D. Compilation error.

**Answer: B**

Explanation: `WebDriverWait` throws `TimeoutException` when the condition does not become true in time.

### Q26. What is FluentWait?

A. A wait that supports custom timeout, polling interval and ignored exceptions.

B. A wait that only works for alerts.

C. A fixed sleep method.

D. A wait that only works with Chrome.

**Answer: A**

Explanation: `FluentWait` provides configurable timeout, polling and exception handling.

### Q27. Which method customizes polling frequency?

A. `pollingEvery()`

B. `pollFrequency()`

C. `setPolling()`

D. `frequency()`

**Answer: A**

Explanation:

```java
wait.pollingEvery(Duration.ofMillis(250));
```

### Q28. Which statement is correct about mixing implicit and explicit waits?

A. It is always recommended.

B. It can cause unpredictable or longer-than-expected wait durations.

C. Both waits become identical.

D. Selenium automatically disables implicit wait.

**Answer: B**

Explanation: Implicit wait can affect element-location calls inside explicit-wait conditions, making actual wait durations difficult to predict. Prefer setting implicit wait to zero when using explicit waits extensively.

---

## Section C - Thread.sleep() and Wait Comparison (Q29-Q40)

### Q29. What is Thread.sleep()?

A. Selenium explicit wait.

B. Java method that pauses the current thread for a specified duration.

C. Selenium implicit wait.

D. Browser loading condition.

**Answer: B**

Explanation: `Thread.sleep()` belongs to Java's Thread class, not Selenium.

### Q30. Which package contains Thread?

A. java.util

B. java.lang

C. org.openqa.selenium

D. java.io

**Answer: B**

Explanation: Thread belongs to `java.lang`, which is imported automatically.

### Q31. What is the return type of Thread.sleep()?

A. int

B. boolean

C. void

D. WebElement

**Answer: C**

Explanation: It does not return any value.

### Q32. Which exception must be handled when using Thread.sleep()?

A. NoSuchElementException

B. InterruptedException

C. TimeoutException

D. WebDriverException

**Answer: B**

Explanation: `Thread.sleep()` declares `InterruptedException`, which must be handled or declared.

### Q33. What is the main disadvantage of Thread.sleep()?

A. It cannot pause Java execution.

B. It waits for the complete specified duration even if the element becomes ready earlier.

C. It only works with Chrome.

D. It automatically refreshes the page.

**Answer: B**

Explanation: It is a static wait and does not check element conditions.

### Q34. Which wait is generally most efficient for dynamic elements?

A. Thread.sleep()

B. Explicit wait

C. Fixed 60-second sleep

D. No wait

**Answer: B**

Explanation: Explicit wait returns as soon as the required condition is satisfied.

### Q35. Which wait is best for waiting for an element to become invisible after a loading spinner?

A. implicitlyWait()

B. Thread.sleep()

C. invisibilityOfElementLocated()

D. elementToBeClickable()

**Answer: C**

Explanation: It waits specifically for the spinner to disappear.

### Q36. What is the difference between implicit wait and Thread.sleep()?

A. Both are Selenium waits.

B. Implicit wait applies to element lookup; Thread.sleep pauses the Java thread.

C. Thread.sleep checks DOM continuously.

D. Implicit wait always pauses for the full duration.

**Answer: B**

Explanation: They have completely different mechanisms.

### Q37. Can Thread.sleep() be used inside a TestNG test method?

A. No.

B. Yes, with InterruptedException handled or declared.

C. Only in @BeforeMethod.

D. Only in @AfterMethod.

**Answer: B**

Explanation: It is ordinary Java code and can be used in any appropriate test method.

### Q38. What happens when Thread.sleep(5000) is executed?

A. Waits for five milliseconds.

B. Waits for five seconds.

C. Waits until an element appears.

D. Waits for five minutes.

**Answer: B**

Explanation: The argument is in milliseconds.

### Q39. Which statement is correct?

A. Explicit wait can wait for a specific condition.

B. Implicit wait can wait for element clickability.

C. Thread.sleep() automatically detects AJAX completion.

D. All three waits work identically.

**Answer: A**

Explanation: Explicit wait supports condition-based synchronization.

### Q40. Which is the best practice for Selenium automation?

A. Use Thread.sleep() everywhere.

B. Set implicit wait to 60 seconds for every project.

C. Prefer explicit waits for specific dynamic-element conditions.

D. Avoid all waits.

**Answer: C**

Explanation: Condition-based waits improve synchronization and reduce unnecessary execution delays.

---

# Part 2 - 20 Advanced Implementation-Based MCQs

Assume the following common imports:

```java
import org.openqa.selenium.*;
import org.openqa.selenium.support.ui.*;
import org.testng.Assert;
import org.testng.annotations.Test;

import java.time.Duration;
```

## Section A - Implicit Wait Implementation

### Q41. Predict the output.

HTML:

```html
<button id="btn"
 onclick="
 setTimeout(function(){
   let e = document.createElement('p');
   e.id = 'msg';
   e.innerHTML = 'Loaded';
   document.body.appendChild(e);
 }, 2000);
 ">
 Load
</button>
```

Java:

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(5));

driver.findElement(By.id("btn")).click();

WebElement msg =
    driver.findElement(By.id("msg"));

System.out.println(msg.getText());
```

A. NoSuchElementException

B. Loaded

C. null

D. TimeoutException

**Answer: B**

Explanation: The element appears after approximately two seconds, within the five-second implicit wait.

### Q42. Predict the output.

HTML:

```html
<p id="msg">Hello</p>
```

Java:

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));

long start = System.currentTimeMillis();

WebElement e =
    driver.findElement(By.id("missing"));

System.out.println(e.getText());
```

A. Hello

B. NoSuchElementException after waiting up to approximately 10 seconds.

C. TimeoutException immediately.

D. null

**Answer: B**

Explanation: The element does not exist. `findElement()` waits up to the configured implicit timeout before throwing `NoSuchElementException`.

### Q43. What is printed?

HTML:

```html
<p class="msg">One</p>
<p class="msg">Two</p>
```

Java:

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(5));

List<WebElement> list =
    driver.findElements(By.className("msg"));

System.out.println(list.size());
```

A. 0

B. 1

C. 2

D. TimeoutException

**Answer: C**

Explanation: Both matching elements are already present, so `findElements()` returns a list containing two elements.

### Q44. Predict the output.

HTML:

```html
<p id="hidden" style="display:none">
 Hidden text
</p>
```

Java:

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));

WebElement e =
    driver.findElement(By.id("hidden"));

System.out.println(e.isDisplayed());
```

A. true

B. false

C. NoSuchElementException

D. TimeoutException

**Answer: B**

Explanation: Implicit wait only helps locate the element. It does not wait for visibility.

### Q45. What happens?

Java:

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));

driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(3));

WebElement e =
    driver.findElement(By.id("missing"));
```

A. Waits 13 seconds.

B. Waits 10 seconds.

C. Waits up to approximately 3 seconds.

D. Compilation error.

**Answer: C**

Explanation: The second configuration replaces the first.

---

## Section B - Explicit Wait Implementation

### Q46. Predict the output.

HTML:

```html
<button id="btn"
 onclick="
 setTimeout(function(){
   document.getElementById('msg').style.display='block';
 },2000);
 ">
 Show
</button>

<p id="msg" style="display:none">
 Welcome
</p>
```

Java:

```java
driver.findElement(By.id("btn")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

WebElement msg = wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("msg")
    )
);

System.out.println(msg.getText());
```

A. NoSuchElementException

B. Welcome

C. Empty string

D. TimeoutException

**Answer: B**

Explanation: The element already exists but is initially hidden. The explicit wait waits until it becomes visible.

### Q47. Identify the correct result.

HTML:

```html
<button id="btn"
 onclick="
 setTimeout(function(){
   document.getElementById('msg').innerHTML='Done';
 },2000);
 ">
 Start
</button>

<p id="msg"></p>
```

Java:

```java
driver.findElement(By.id("btn")).click();

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(
    ExpectedConditions.textToBePresentInElementLocated(
        By.id("msg"), "Done"
    )
);

System.out.println(
    driver.findElement(By.id("msg")).getText()
);
```

A. Start

B. Done

C. Empty string

D. TimeoutException

**Answer: B**

Explanation: The wait polls until the element contains the expected text.

### Q48. What happens?

HTML:

```html
<button id="btn">Submit</button>
```

Java:

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

WebElement btn = wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("btn")
    )
);

System.out.println(btn.isEnabled());
```

A. true

B. false

C. TimeoutException

D. NoSuchElementException

**Answer: A**

Explanation: The element is present, visible and enabled, so the condition succeeds.

### Q49. Predict the result.

HTML:

```html
<button id="btn"
 disabled>
 Submit
</button>
```

Java:

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(3));

wait.until(
    ExpectedConditions.elementToBeClickable(
        By.id("btn")
    )
);

System.out.println("Ready");
```

A. Ready

B. TimeoutException

C. NoSuchElementException

D. Compilation error

**Answer: B**

Explanation: The button remains disabled, so the clickable condition never succeeds.

### Q50. Predict the output.

HTML:

```html
<p id="loader">Loading...</p>

<script>
setTimeout(function(){
    document.getElementById("loader").remove();
}, 2000);
</script>
```

Java:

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

C. null

D. TimeoutException

**Answer: A**

Explanation: The loader disappears after two seconds. The invisibility condition returns true.

### Q51. What happens?

HTML:

```html
<p id="msg">Loading</p>
```

Java:

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(3));

wait.until(
    ExpectedConditions.textToBePresentInElementLocated(
        By.id("msg"), "Success"
    )
);

System.out.println("Completed");
```

A. Completed

B. TimeoutException

C. NoAlertPresentException

D. NoSuchWindowException

**Answer: B**

Explanation: The text remains Loading and never changes to Success within the timeout.

### Q52. What is the result?

Java:

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

wait.pollingEvery(Duration.ofMillis(200));

WebElement element = wait.until(
    ExpectedConditions.presenceOfElementLocated(
        By.id("dynamic")
    )
);
```

A. Checks approximately every 10 seconds.

B. Checks approximately every 200 milliseconds until success or timeout.

C. Checks exactly once.

D. Waits for 200 seconds.

**Answer: B**

Explanation: The polling interval controls how frequently the condition is evaluated.

### Q53. Identify the correct implementation for waiting until a dropdown becomes visible.

HTML:

```html
<select id="city" style="display:none">

![](chatgpt-widget:d36471c8-a8e5-40c9-a656-8f0aa4473b7a/0)

</select>
```

A.

```java
wait.until(
    ExpectedConditions.presenceOfElementLocated(
        By.id("city")
    )
);
```

B.

```java
wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("city")
    )
);
```

C.

```java
Thread.sleep(5000);
```

D.

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(5));
```

**Answer: B**

Explanation: The requirement is visibility, not merely DOM presence.

### Q54. Predict the result.

Java:

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(
    ExpectedConditions.titleIs("Dashboard")
);

System.out.println("Page loaded");
```

Actual browser title:

```text
Dashboard - Admin Portal
```

A. Page loaded

B. TimeoutException

C. NoSuchElementException

D. Compilation error

**Answer: B**

Explanation: `titleIs()` requires an exact match. Use `titleContains("Dashboard")` if partial matching is required.

### Q55. What happens?

Java:

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(
    ExpectedConditions.urlContains("dashboard")
);

System.out.println("Navigation completed");
```

Actual URL:

```text
https://example.com/dashboard/home
```

A. Navigation completed

B. TimeoutException

C. NoSuchElementException

D. InterruptedException

**Answer: A**

Explanation: The URL contains the substring `dashboard`.

---

## Section C - Thread.sleep(), Combined Waits and Tricky Cases

### Q56. Predict the output.

HTML:

```html
<p id="msg">Hello</p>
```

Java:

```java
Thread.sleep(3000);

System.out.println(
    driver.findElement(By.id("msg")).getText()
);
```

A. Hello

B. TimeoutException

C. Compilation error

D. NoAlertPresentException

**Answer: A**

Explanation: The thread pauses for three seconds, then Selenium locates the existing element. The code must handle or declare `InterruptedException`.

### Q57. What is the issue with this code?

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(5));

wait.until(
    ExpectedConditions.presenceOfElementLocated(
        By.id("missing")
    )
);
```

A. It always waits exactly five seconds.

B. It can take longer than five seconds because the implicit wait affects element lookup inside the explicit wait.

C. It immediately returns null.

D. Compilation error.

**Answer: B**

Explanation: Mixing implicit and explicit waits can cause longer and unpredictable wait durations. The explicit wait's timeout should not be treated as a strict upper bound when implicit wait is also active.

### Q58. Advanced TestNG output.

HTML:

```html
<button id="btn"
 onclick="
 setTimeout(function(){
 document.getElementById('result').innerHTML='Success';
 },1000);
 ">
 Submit
</button>

<p id="result"></p>
```

Java:

```java
@Test
public void test() {

    driver.findElement(By.id("btn")).click();

    WebDriverWait wait =
        new WebDriverWait(driver, Duration.ofSeconds(5));

    wait.until(
        ExpectedConditions.textToBePresentInElementLocated(
            By.id("result"), "Success"
        )
    );

    Assert.assertEquals(
        driver.findElement(By.id("result")).getText(),
        "Success"
    );

    System.out.println("PASS");
}
```

A. PASS

B. FAIL

C. TimeoutException

D. NoSuchElementException

**Answer: A**

Explanation: The text changes after one second, within the five-second explicit wait. The assertion succeeds.

### Q59. What is printed?

Java:

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

long start = System.currentTimeMillis();

wait.until(d -> true);

long end = System.currentTimeMillis();

System.out.println(end - start < 1000);
```

A. true

B. false

C. TimeoutException

D. Compilation error

**Answer: A**

Explanation: The condition immediately returns true. Explicit wait does not wait for the entire ten seconds.

### Q60. Ultimate tricky question - All three waits.

Java:

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(4));

WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(8));

long start = System.currentTimeMillis();

wait.until(
    ExpectedConditions.presenceOfElementLocated(
        By.id("missing")
    )
);

System.out.println("Completed");
```

Assume the element never appears.

What is the most accurate answer?

A. It always throws TimeoutException after exactly eight seconds.

B. It always throws NoSuchElementException after exactly four seconds.

C. The explicit wait eventually times out, but implicit waiting inside each lookup can make the total duration longer than the explicit timeout.

D. It prints Completed immediately.

(Answer: C)

Explanation:

- Implicit wait affects each `findElement()` call.
- Explicit wait repeatedly evaluates the expected condition.
- The implicit wait can delay individual condition evaluations.
- Combining the two makes the overall timeout difficult to predict.

---

# Final Quick Revision Cheat Sheet

## 1. Difference between all three waits

| Feature | Implicit | Explicit | Thread.sleep |
| --- | --- | --- | --- |
| Type | Global element-location wait | Condition-based wait | Static Java wait |
| Class | WebDriver | WebDriverWait | Thread |
| Condition-based | No | Yes | No |
| Early exit | When element is located | When condition succeeds | No |
| Scope | Session | Specific condition | Current thread |
| Exception | NoSuchElementException for failed findElement | TimeoutException | InterruptedException |
| Best use | Simple element-location synchronization | Dynamic UI synchronization | Rare temporary pauses |

## 2. Important ExpectedConditions for exams

| Method | Purpose |
| --- | --- |
| `presenceOfElementLocated()` | Element exists in DOM |
| `visibilityOfElementLocated()` | Element exists and is visible |
| `elementToBeClickable()` | Visible and enabled |
| `invisibilityOfElementLocated()` | Element disappears or is invisible |
| `textToBePresentInElementLocated()` | Expected text appears |
| `titleIs()` | Exact title match |
| `titleContains()` | Partial title match |
| `urlToBe()` | Exact URL match |
| `urlContains()` | Partial URL match |
| `alertIsPresent()` | Alert appears |
| `numberOfElementsToBe()` | Wait for a specific element count |
| `stalenessOf()` | Wait for an old element reference to become stale |

## 3. Three important code templates to memorize

**Implicit wait**

```java
driver.manage().timeouts()
      .implicitlyWait(Duration.ofSeconds(10));
```

**Explicit wait**

```java
WebDriverWait wait =
    new WebDriverWait(driver, Duration.ofSeconds(10));

WebElement element = wait.until(
    ExpectedConditions.visibilityOfElementLocated(
        By.id("username")
    )
);
```

**Thread.sleep**

```java
try {
    Thread.sleep(3000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
```

**My recommendation for your Infosys assessment:** Pay special attention to Q10, Q18-Q21, Q24-Q28, Q44, Q49-Q55 and Q57-Q60. These test the subtle differences between DOM presence, visibility, clickability, polling and timeout behaviour.

### ChatGPT

# Selenium TestNG - Excel & CSV Data-Driven Testing MCQs

(Infosys assessment preparation) (50 MCQs) (Conceptual + Advanced Code Output)

Topics covered:

1. Apache POI - XSSF and XLSX files.
2. `XSSFWorkbook`, `XSSFSheet`, `XSSFRow`, `XSSFCell`.
3. `getSheet()`, `getRow()`, `getCell()`.
4. `getStringCellValue()`, `setCellValue()`.
5. Reading Excel data using FileInputStream.
6. Writing Excel data using FileOutputStream.
7. Creating sheets, rows and cells.
8. CSV reading using OpenCSV `CSVReader`.
9. `readNext()`, `readAll()`, `close()`.
10. Excel and CSV parameterization in Selenium TestNG.

Assume Apache POI 5.x, OpenCSV and Selenium 4.

# Part 1 - 20 Conceptual MCQs

### Q1. Which library is commonly used to read and write Excel files in Java?

A. Selenium

B. Apache POI

C. JDBC

D. TestNG

**Answer: B**

Explanation: Apache POI supports reading and writing Microsoft Office documents, including Excel.

### Q2. Which class is used to work with `.xlsx` files?

A. HSSFWorkbook

B. XSSFWorkbook

C. CSVWorkbook

D. ExcelWorkbook

**Answer: B**

Explanation:

- `XSSFWorkbook` - `.xlsx` format.
- `HSSFWorkbook` - older `.xls` format.

### Q3. What is the purpose of XSSFWorkbook?

A. Represents a single Excel cell.

B. Represents an Excel workbook.

C. Represents a single row.

D. Represents a CSV file.

**Answer: B**

### Q4. Which class represents an Excel sheet?

A. XSSFRow

B. XSSFSheet

C. XSSFCell

D. XSSFColumn

**Answer: B**

### Q5. Which class represents a row?

A. XSSFRow

B. XSSFSheet

C. XSSFWorkbook

D. XSSFCell

**Answer: A**

### Q6. Which class represents an individual cell?

A. XSSFCell

B. XSSFCell

C. XSSFColumn

D. XSSFValue

**Answer: B**

### Q7. Which method retrieves a sheet by its name?

A. `getRow()`

B. `getCell()`

C. `getSheet()`

D. `getSheetName()`

**Answer: C**

Example:

```java
XSSFSheet sheet = workbook.getSheet("Login");
```

### Q8. Which method retrieves a row using its index?

A. `getRow()`

B. `getCell()`

C. `getSheet()`

D. `getRowIndex()`

**Answer: A**

Example:

```java
XSSFRow row = sheet.getRow(1);
```

### Q9. Which method retrieves a cell using its index?

A. `getCell()`

B. `getRow()`

C. `getSheet()`

D. `getColumn()`

**Answer: A**

Example:

```java
XSSFCell cell = row.getCell(2);
```

### Q10. What is the starting index of Excel rows and columns in Apache POI?

A. 1

B. 0

C. -1

D. 2

**Answer: B**

Explanation: Apache POI uses zero-based indexing.

| Excel position | POI index |
| --- | --- |
| A1 | Row 0, Cell 0 |
| B1 | Row 0, Cell 1 |
| A2 | Row 1, Cell 0 |
| C3 | Row 2, Cell 2 |

### Q11. Which method retrieves a cell value as a String?

A. `getCellValue()`

B. `getStringCellValue()`

C. `getValue()`

D. `readCell()`

**Answer: B**

### Q12. Which method writes a value into a cell?

A. `getStringCellValue()`

B. `setCellValue()`

C. `writeCell()`

D. `putCell()`

**Answer: B**

Example:

```java
cell.setCellValue("Sai");
```

### Q13. Which class is used to read an Excel file?

A. FileOutputStream

B. FileInputStream

C. FileWriter

D. BufferedWriter

**Answer: B**

Explanation: FileInputStream reads the Excel file's bytes.

### Q14. Which class is used to save modifications to an Excel file?

A. FileInputStream

B. FileOutputStream

C. FileReader

D. Scanner

**Answer: B**

Explanation: FileOutputStream writes the modified workbook to a file.

### Q15. Which method returns the physical number of rows containing row records?

A. `getLastRowNum()`

B. `getPhysicalNumberOfRows()`

C. Both are identical.

D. `getRowCount()`

**Answer: B**

Explanation:

- `getPhysicalNumberOfRows()` returns the number of defined rows.
- `getLastRowNum()` returns the zero-based index of the last defined row.

### Q16. Which method returns the last cell index plus one for a row?

A. `getLastCellNum()`

B. `getPhysicalNumberOfCells()`

C. `getCellCount()`

D. `getColumnIndex()`

**Answer: A**

Explanation: `getLastCellNum()` returns a short value and is exclusive of the last index.

### Q17. Which method creates a new sheet?

A. `createRow()`

B. `createCell()`

C. `createSheet()`

D. `newSheet()`

**Answer: C**

### Q18. Which method creates a new row?

A. `createRow()`

B. `createCell()`

C. `createSheet()`

D. `newRow()`

**Answer: A**

### Q19. Which method creates a new cell?

A. `createCell()`

B. `createRow()`

C. `createSheet()`

D. `addCell()`

**Answer: A**

### Q20. Which library class is commonly used to read CSV files?

A. CSVWorkbook

B. CSVReader

C. CSVSheet

D. CSVCell

**Answer: B**

Explanation: OpenCSV provides `CSVReader` for reading comma-separated files.

---

# Part 2 - 30 Advanced Implementation and Output-Based MCQs

## Section A - Excel Reading using XSSF

### Q21. Predict the output.

Excel data:

| A | B |
| --- | --- |
| Name | Age |
| Rahul | 22 |

Java:

```java
FileInputStream fis =
    new FileInputStream("data.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

XSSFSheet sheet = wb.getSheet("Sheet1");

XSSFRow row = sheet.getRow(1);

XSSFCell cell = row.getCell(0);

System.out.println(cell.getStringCellValue());
```

A. Name

B. Rahul

C. 22

D. Null

(Answer: B)

Explanation: Row index 1 represents the second row, and cell index 0 represents column A.

### Q22. Predict the output.

Excel data:

| A | B |
| --- | --- |
| Name | Age |
| Rahul | 22 |

Java:

```java
XSSFRow row = sheet.getRow(1);

XSSFCell cell = row.getCell(1);

System.out.println(cell.getNumericCellValue());
```

A. Rahul

B. 22.0

C. "22"

D. Compilation error

**Answer: B**

Explanation: `getNumericCellValue()` returns a double.

### Q23. What happens?

Excel:

| A |
| --- |
| 100 |

Java:

```java
XSSFCell cell =
    sheet.getRow(0).getCell(0);

System.out.println(cell.getStringCellValue());
```

A. 100

B. "100"

C. IllegalStateException

D. null

**Answer: C**

Explanation: The cell contains a numeric value. `getStringCellValue()` cannot directly retrieve a numeric cell as a string.

Use:

```java
cell.getNumericCellValue();
```

Or use `DataFormatter` for a formatted String representation.

### Q24. Predict the output.

Excel:

| A |
| --- |
| 10 |
| 20 |
| 30 |

Java:

```java
System.out.println(
    sheet.getLastRowNum()
);
```

A. 3

B. 2

C. 1

D. 0

**Answer: B**

Explanation: Rows are indexed from zero. The third row has index 2.

### Q25. Predict the output.

Excel:

| A | B | C |
| --- | --- | --- |
| 10 | 20 | 30 |

Java:

```java
XSSFRow row = sheet.getRow(0);

System.out.println(row.getLastCellNum());
```

A. 2

B. 3

C. 0

D. 1

**Answer: B**

Explanation: The last cell index is 2, but `getLastCellNum()` returns 3.

### Q26. What happens?

Excel:

| A | B |
| --- | --- |
| Rahul | 22 |

Java:

```java
XSSFRow row = sheet.getRow(5);

System.out.println(row.getCell(0));
```

A. Rahul

B. null

C. NoSuchElementException

D. IllegalStateException

**Answer: B**

Explanation: If the requested row does not exist, `getRow()` returns null. Calling `getCell()` on that null reference would cause NullPointerException.

### Q27. Predict the output.

Excel:

| A | B |
| --- | --- |
| Rahul | 22 |

Java:

```java
XSSFRow row = sheet.getRow(0);

XSSFCell cell = row.getCell(5);

System.out.println(cell);
```

A. null

B. Rahul

C. 22

D. IndexOutOfBoundsException

**Answer: A**

Explanation: If the cell at that index has not been created, `getCell()` returns null.

### Q28. What is the output?

Java:

```java
XSSFRow row = sheet.getRow(0);

XSSFCell cell = row.getCell(0);

cell.setCellValue("Updated");

System.out.println(cell.getStringCellValue());
```

A. Original

B. Updated

C. null

D. IllegalStateException

**Answer: B**

Explanation: `setCellValue()` modifies the existing cell value in memory.

### Q29. What happens?

Java:

```java
XSSFRow row = sheet.createRow(5);

XSSFCell cell = row.createCell(2);

cell.setCellValue("Hello");

System.out.println(
    sheet.getRow(5).getCell(2).getStringCellValue()
);
```

A. Hello

B. null

C. IndexOutOfBoundsException

D. Compilation error

**Answer: A**

Explanation: `createRow(5)` creates the sixth row, and `createCell(2)` creates the third cell.

### Q30. What is the correct output?

Excel:

| A |
| --- |
| 100 |

Java:

```java
XSSFCell cell = sheet.getRow(0).getCell(0);

System.out.println(cell.getCellType());
```

A. STRING

B. NUMERIC

C. BOOLEAN

D. FORMULA

**Answer: B**

Explanation: Numeric values are represented by `CellType.NUMERIC`.

---

## Section B - Excel Writing and Parameterization

### Q31. What happens?

Java:

```java
XSSFWorkbook wb = new XSSFWorkbook();

XSSFSheet sheet = wb.createSheet("Login");

XSSFRow row = sheet.createRow(0);

row.createCell(0).setCellValue("Username");

row.createCell(1).setCellValue("Password");

FileOutputStream fos =
    new FileOutputStream("login.xlsx");

wb.write(fos);

fos.close();
wb.close();
```

A. Creates an Excel file containing a Login sheet with two headers.

B. Creates only a CSV file.

C. Compilation error.

D. Deletes the workbook.

**Answer: A**

Explanation: `createSheet()`, `createRow()` and `createCell()` create the Excel structure, and `write()` saves it.

### Q32. Identify the problem.

```java
FileInputStream fis =
    new FileInputStream("data.xlsx");

XSSFWorkbook wb = new XSSFWorkbook(fis);

XSSFSheet sheet = wb.getSheet("Sheet1");

sheet.getRow(0).getCell(0).setCellValue("New");

wb.write(fis);
```

A. Correct implementation.

B. Incorrect because FileInputStream is used for writing.

C. Incorrect because getSheet() cannot read Excel.

D. Incorrect because setCellValue() cannot modify a workbook.

**Answer: B**

Explanation: Use `FileOutputStream` to save modifications.

```java
FileOutputStream fos =
    new FileOutputStream("data.xlsx");

wb.write(fos);
```

### Q33. Predict the output.

Excel:

| A |
| --- |
| Username |
| Rahul |
| Priya |
| Arjun |

Java:

```java
for (int i = 1; i <= sheet.getLastRowNum(); i++) {

    System.out.println(
        sheet.getRow(i).getCell(0).getStringCellValue()
    );
}
```

A.

```text
Username
Rahul
Priya
```

B.

```text
Rahul
Priya
Arjun
```

C.

```text
Arjun
Priya
Rahul
```

D. No output

**Answer: B**

Explanation: Loop starts from index 1, skipping the header, and ends at the last row index.

### Q34. What is the problem?

```java
for (int i = 0; i <= sheet.getPhysicalNumberOfRows(); i++) {
    System.out.println(
        sheet.getRow(i).getCell(0)
    );
}
```

Excel contains three rows, indexed 0, 1 and 2.

A. Correct implementation.

B. It may throw NullPointerException at index 3.

C. It prints exactly three rows without error.

D. Compilation error.

**Answer: B**

Explanation: `getPhysicalNumberOfRows()` returns 3, but valid indexes are 0-2. The loop should use `<` instead of `<=` for this simple contiguous-row case.

### Q35. What happens?

```java
XSSFRow row = sheet.getRow(0);

row.createCell(0).setCellValue("New Value");

row.createCell(0).setCellValue("Updated Value");

System.out.println(
    row.getCell(0).getStringCellValue()
);
```

A. New Value

B. Updated Value

C. Both values

D. IllegalStateException

**Answer: B**

Explanation: Creating a cell at an already-existing index replaces the cell at that index. The second value is retained.

### Q36. Which is the correct way to read numeric and string Excel cells without assuming their type?

A.

```java
String value = cell.getStringCellValue();
```

B.

```java
double value = cell.getNumericCellValue();
```

C.

```java
DataFormatter formatter = new DataFormatter();
String value = formatter.formatCellValue(cell);
```

D.

```java
cell.getValue();
```

**Answer: C**

Explanation: `DataFormatter` returns a formatted String representation of different cell types, including numeric and string cells.

### Q37. Advanced TestNG parameterization question.

Excel:

| Username | Password |
| --- | --- |
| user1 | pass1 |
| user2 | pass2 |

Java:

```java
@DataProvider(name = "loginData")
public Object[][] getData() throws Exception {

    Object[][] data = new Object[2][2];

    XSSFWorkbook wb =
        new XSSFWorkbook(new FileInputStream("data.xlsx"));

    XSSFSheet sheet = wb.getSheet("Sheet1");

    for (int i = 1; i <= 2; i++) {
        data[i - 1][0] =
            sheet.getRow(i).getCell(0).getStringCellValue();

        data[i - 1][1] =
            sheet.getRow(i).getCell(1).getStringCellValue();
    }

    wb.close();

    return data;
}

@Test(dataProvider = "loginData")
public void loginTest(String username, String password) {
    System.out.println(username + " " + password);
}
```

What is the output?

A.

```text
user1 pass1
user2 pass2
```

B.

```text
user2 pass2
user1 pass1
```

C.

```text
Username Password
Username Password
```

D. Compilation error

**Answer: A**

Explanation: TestNG executes the test once for each DataProvider row.

### Q38. What is the main issue with the following code?

```java
XSSFWorkbook wb =
    new XSSFWorkbook(new FileInputStream("data.xlsx"));

XSSFSheet sheet = wb.getSheet("Sheet1");

System.out.println(
    sheet.getRow(0).getCell(0).getStringCellValue()
);
```

A. No issue in reading the cell.

B. Workbook and input stream are not explicitly closed.

C. getSheet() is incorrect.

D. XSSFWorkbook cannot read files.

**Answer: B**

Explanation: Use try-with-resources to release file and workbook resources.

```java
try (FileInputStream fis =
         new FileInputStream("data.xlsx");
     XSSFWorkbook wb = new XSSFWorkbook(fis)) {

    XSSFSheet sheet = wb.getSheet("Sheet1");
}
```

---

## Section C - CSV Reading using CSVReader

### Q39. Which library provides CSVReader?

A. Apache POI

B. OpenCSV

C. Selenium

D. TestNG

**Answer: B**

Explanation: OpenCSV is a Java library used for reading and writing CSV files.

### Q40. Which constructor is commonly used to create a CSVReader?

A.

```java
CSVReader reader = new CSVReader("data.csv");
```

B.

```java
CSVReader reader =
    new CSVReader(new FileReader("data.csv"));
```

C.

```java
CSVReader reader = new CSVReader();
```

D.

```java
CSVReader reader =
    new CSVReader(new FileInputStream("data.csv"));
```

**Answer: B**

Explanation: CSVReader commonly accepts a Reader, such as FileReader.

### Q41. What does `readNext()` return?

A. String

B. String$$

C. Object$$$$

D. List

### ChatGPT

# TestNG Listeners (ITestListener) + Log4j - 50 Conceptual MCQs

(Infosys assessment preparation) (50 MCQs) (Moderate difficulty)

**Topics covered**

**Part 1 - TestNG Listeners (Q1-Q30)**

1. What is ITestListener?
2. Methods provided by ITestListener.
3. Implementing ITestListener.
4. BaseTest.java and MyListener.java.
5. LoginTest.java integration.
6. Registering listeners using testng.xml.
7. Execution flow and listener invocation.

**Part 2 - Log4j (Q31-Q50)**

1. Log4j introduction and components.
2. Loggers.
3. Logger hierarchy and levels.
4. Appenders.
5. Log4j XML configuration.
6. Root logger and individual logger configuration.

*As requested, no questions about Log4j layouts.*

# Part 1 - TestNG Listeners (30 MCQs)

### Q1. What is ITestListener in TestNG?

A. An interface used to create Selenium WebDriver objects.

B. An interface used to listen to test execution events and perform actions when those events occur.

C. A class used to execute test cases.

D. An annotation used to skip test cases.

**Answer: B**

Explanation: `ITestListener` provides callback methods that are automatically invoked during TestNG test execution events.

### Q2. Which package contains ITestListener?

A. `org.openqa.selenium`

B. `org.testng.annotations`

C. `org.testng`

D. `org.testng.listeners`

**Answer: C**

Explanation:

```java
import org.testng.ITestListener;
```

### Q3. Which keyword is used to implement ITestListener?

A. extends

B. implements

C. import

D. interface

**Answer: B**

Explanation:

```java
public class MyListener implements ITestListener
```

### Q4. Which method is invoked when a test method starts execution?

A. onTestSuccess()

B. onTestStart()

C. onStart()

D. onExecutionStart()

**Answer: B**

### Q5. Which method is invoked when a test case passes?

A. onTestPass()

B. onTestSuccess()

C. onTestComplete()

D. onSuccess()

**Answer: B**

### Q6. Which method is invoked when a test case fails?

A. onTestFailure()

B. onFailure()

C. onTestError()

D. onTestException()

**Answer: A**

### Q7. Which method is invoked when a test case is skipped?

A. onTestSkip()

B. onTestSkipped()

C. onSkip()

D. onTestIgnored()

**Answer: B**

### Q8. Which method is invoked before the execution of tests belonging to an ITestContext?

A. onTestStart()

B. onStart()

C. onFinish()

D. onTestSuccess()

**Answer: B**

Explanation: `onStart(ITestContext context)` is invoked before the test methods in the corresponding test context execute.

### Q9. Which method is invoked after all test methods belonging to an ITestContext have finished?

A. onTestFinish()

B. onFinish()

C. onExecutionComplete()

D. onTestEnd()

**Answer: B**

### Q10. What is the purpose of onTestFailedButWithinSuccessPercentage()?

A. Invoked whenever a test passes.

B. Invoked when a test fails but remains within its configured success percentage.

C. Invoked when a test is skipped.

D. Invoked when the entire suite finishes.

**Answer: B**

### Q11. Which interface is commonly used to access information about a test method inside listener callbacks?

A. IWebDriver

B. ITestResult

C. ITestCase

D. ITestMethod

**Answer: B**

Explanation: `ITestResult` provides information about the test execution, including its method, status and throwable.

### Q12. Which method of ITestResult retrieves the test method name?

A. getTestName()

B. getMethod().getMethodName()

C. getClassName()

D. getName()

**Answer: B**

### Q13. Which method retrieves the exception associated with a failed test?

A. getError()

B. getThrowable()

C. getExceptionMessage()

D. getFailure()

**Answer: B**

### Q14. What is the purpose of ITestContext?

A. Stores only WebDriver objects.

B. Provides information about the current TestNG test context and its execution.

C. Creates Excel files.

D. Manages browser cookies.

**Answer: B**

### Q15. Which method retrieves the name of the TestNG test from ITestContext?

A. getTestName()

B. getName()

C. getSuiteName()

D. getContextName()

**Answer: B**

### Q16. What is the purpose of BaseTest.java in a Selenium TestNG framework?

A. To store only HTML files.

B. To provide common setup and teardown functionality shared by test classes.

C. To implement all listener callback methods.

D. To configure Log4j appenders.

**Answer: B**

Explanation: BaseTest commonly contains WebDriver initialization and browser cleanup using TestNG configuration annotations.

### Q17. Which annotation is commonly used in BaseTest to initialize WebDriver before each test method?

A. @AfterMethod

B. @BeforeMethod

C. @AfterSuite

D. @Test

**Answer: B**

### Q18. Which annotation is commonly used to close the browser after each test method?

A. @BeforeMethod

B. @BeforeTest

C. @AfterMethod

D. @BeforeSuite

**Answer: C**

### Q19. If LoginTest extends BaseTest, what is the advantage?

A. LoginTest automatically becomes an ITestListener.

B. LoginTest can reuse the common setup and teardown methods inherited from BaseTest.

C. LoginTest does not need @Test.

D. LoginTest automatically executes twice.

**Answer: B**

### Q20. Where should listener callback methods generally be implemented?

A. BaseTest.java only.

B. MyListener.java.

C. LoginTest.java only.

D. pom.xml.

**Answer: B**

### Q21. How can a listener be registered using testng.xml?

A.

```xml
<listener class="MyListener"/>
```

B.

```xml
<listeners>
    <listener class-name="MyListener"/>
</listeners>
```

C.

```xml
<test-listener>MyListener</test-listener>
```

D.

```xml
<test class="MyListener"/>
```

**Answer: B**

Explanation: The listener is registered inside the `listeners` element using `class-name`.

### Q22. Where is the listeners element generally placed in testng.xml?

A. Inside the suite element.

B. Inside the test method.

C. Inside the class element.

D. Inside the parameter element.

**Answer: A**

### Q23. What happens when a listener is registered in testng.xml?

A. It executes only when called manually.

B. TestNG automatically invokes its applicable callback methods during execution.

C. It replaces all test methods.

D. It executes before compilation.

**Answer: B**

### Q24. Can a listener be registered using the @Listeners annotation?

A. Yes.

B. No, only XML registration is possible.

C. Only using Selenium.

D. Only using Maven.

**Answer: A**

Example:

```java
@Listeners(MyListener.class)
public class LoginTest {
}
```

### Q25. What happens if a test method fails an assertion?

A. onTestSuccess() is invoked.

B. onTestFailure() is invoked.

C. onStart() is invoked.

D. No listener method is invoked.

**Answer: B**

Explanation: A failed assertion causes the test result to be marked as failed, triggering the failure callback.

### Q26. Which method can be used to obtain the test status from ITestResult?

A. getStatus()

B. getResult()

C. getTestStatus()

D. getExecutionStatus()

**Answer: A**

Explanation: Common statuses include `SUCCESS`, `FAILURE` and `SKIP`.

### Q27. What is the return type of onTestSuccess()?

A. boolean

B. String

C. void

D. ITestResult

**Answer: C**

### Q28. Can ITestListener be used to capture screenshots when a test fails?

A. Yes, by implementing onTestFailure() and using WebDriver screenshot functionality.

B. No, listeners cannot interact with Selenium.

C. Only through testng.xml.

D. Only through @BeforeMethod.

**Answer: A**

### Q29. Which statement about ITestListener is correct?

A. It must extend TestNG class.

B. It is an interface that can be implemented by a custom listener class.

C. It is an annotation.

D. It can only listen to successful tests.

**Answer: B**

### Q30. What is the correct general execution sequence for a listener and a test method?

A. onTestSuccess() → onTestStart() → Test method

B. onTestStart() → Test method execution → onTestSuccess() or onTestFailure()

C. Test method → onStart() → onTestStart()

D. onFinish() → Test method → onTestFailure()

**Answer: B**

Explanation: The listener receives the start event, then receives the appropriate result callback after the test method finishes.

---

# Part 2 - Log4j (20 Conceptual MCQs)

## Section A - Log4j Fundamentals and Loggers

### Q31. What is Log4j?

A. A Java testing framework.

B. A Java logging framework used to record application execution information.

C. A browser automation framework.

D. A database connectivity framework.

**Answer: B**

Explanation: Log4j helps developers record messages such as application information, warnings and errors.

### Q32. Which are the main components of Log4j?

A. Logger, Appender and Layout.

B. Driver, WebElement and WebDriver.

C. Test, Suite and Method.

D. Workbook, Sheet and Row.

**Answer: A**

Explanation: Loggers generate logging events, appenders determine their destinations, and layouts control formatting. Layout questions are excluded from this set.

### Q33. What is the responsibility of a Logger?

A. Sends log messages to a database only.

B. Generates logging messages from application code.

C. Creates Excel sheets.

D. Executes Selenium test cases.

**Answer: B**

### Q34. Which method is commonly used to obtain a Logger in Log4j 1.x?

A. Logger.createLogger()

B. Logger.getLogger()

C. Logger.newLogger()

D. Logger.getInstance()

**Answer: B**

Example:

```java
Logger log = Logger.getLogger(MyClass.class);
```

### Q35. Which method is commonly used to obtain a Logger in Log4j 2?

A. LogManager.getLogger()

B. Logger.getLogger()

C. LogManager.createLogger()

D. Logger.newInstance()

**Answer: A**

Explanation: Be careful about the Log4j version. Log4j 1.x and Log4j 2 use different APIs.

### Q36. Which of the following is NOT a standard Log4j 1.x logging level?

A. DEBUG

B. INFO

C. WARN

D. SUCCESS

**Answer: D**

Explanation: Standard Log4j 1.x levels include TRACE, DEBUG, INFO, WARN, ERROR and FATAL.

### Q37. Which logging level indicates the most severe problem among these options?

A. DEBUG

B. INFO

C. ERROR

D. FATAL

**Answer: D**

### Q38. Which logging level is commonly used for general application execution information?

A. INFO

B. FATAL

C. ERROR

D. TRACE

**Answer: A**

### Q39. Which logging level is used for detailed debugging information?

A. FATAL

B. ERROR

C. DEBUG

D. WARN

**Answer: C**

### Q40. What is the purpose of setting a logger level?

A. Determines which logging events are enabled for that logger.

B. Determines the browser type.

C. Determines the number of test cases.

D. Creates an Excel workbook.

**Answer: A**

Explanation: A configured logging threshold filters out events below the specified severity level.

---

## Section B - Appenders and XML Configuration

### Q41. What is an Appender in Log4j?

A. A component that determines where log messages are sent.

B. A component that creates test cases.

C. A component that initializes WebDriver.

D. A component that stores Java classes.

**Answer: A**

### Q42. Which appender displays log messages on the console?

A. FileAppender

B. ConsoleAppender

C. JDBCAppender

D. RollingFileAppender

**Answer: B**

### Q43. Which appender writes log messages to a file?

A. ConsoleAppender

B. FileAppender

C. NullAppender

D. TestAppender

**Answer: B**

### Q44. Which appender is used to create a new log file when a configured file-size limit is reached?

A. ConsoleAppender

B. FileAppender

C. RollingFileAppender

D. NullAppender

**Answer: C**

### Q45. Which appender creates separate log files based on time-based rollover policies?

A. DailyRollingFileAppender (Log4j 1.x)

B. ConsoleAppender

C. NullAppender

D. SimpleAppender

**Answer: A**

Explanation: Log4j 2 provides rolling appenders with time-based triggering policies as well.

### Q46. What is the purpose of log4j.properties or log4j.xml?

A. To configure logging behaviour.

B. To configure Selenium locators.

C. To configure TestNG assertions.

D. To configure database tables.

**Answer: A**

### Q47. In Log4j XML configuration, what is the purpose of the root element?

A. Defines the root logger and its logging configuration.

B. Defines the Java main method.

C. Defines Selenium WebDriver.

D. Defines TestNG test methods.

**Answer: A**

### Q48. What is the purpose of the rootLogger configuration?

A. Defines the default logging threshold and associated appenders for the root logger.

B. Creates a browser window.

C. Executes all TestNG test methods.

D. Defines the Java package.

**Answer: A**

### Q49. Consider the following Log4j 1.x XML configuration:

```xml
<log4j:configuration>

    <appender name="console"
              class="org.apache.log4j.ConsoleAppender"/>

    <appender name="file"
              class="org.apache.log4j.FileAppender"/>

    <root>
        <priority value="INFO"/>
        <appender-ref ref="console"/>
        <appender-ref ref="file"/>
    </root>

</log4j:configuration>
```

Which statement is correct?

A. Logs are sent only to the console.

B. Logs are sent only to the file.

C. Logs are sent to both console and file appenders, subject to their configuration.

D. No logs are generated.

**Answer: C**

Explanation: Multiple appenders can be attached to the same root logger.

### Q50. Consider the following Log4j 1.x XML configuration:

```xml
<log4j:configuration>

    <appender name="console"
              class="org.apache.log4j.ConsoleAppender"/>

    <root>
        <priority value="ERROR"/>
        <appender-ref ref="console"/>
    </root>

</log4j:configuration>
```

Which logging statements are eligible to pass the root logger's level threshold?

A. DEBUG and INFO only.

B. TRACE, DEBUG and INFO only.

C. ERROR and FATAL.

D. All logging levels.

**Answer: C**

Explanation: With an ERROR threshold, ERROR and more severe FATAL messages are enabled. Less severe messages are filtered out.

---

# Quick Revision - Important TestNG Listener Methods

| Method | When invoked |
| --- | --- |
| `onTestStart()` | Before each test method |
| `onTestSuccess()` | When test passes |
| `onTestFailure()` | When test fails |
| `onTestSkipped()` | When test is skipped |
| `onTestFailedButWithinSuccessPercentage()` | Failure within success-percentage allowance |
| `onStart()` | Before test context execution |
| `onFinish()` | After test context execution |
| `onTestFailedWithTimeout()` | When a test fails due to timeout |

# Quick Revision - Log4j Components

| Component | Responsibility |
| --- | --- |
| Logger | Generates logging events |
| Appender | Sends logging events to destinations |
| Root Logger | Default parent logger |
| ConsoleAppender | Displays logs in console |
| FileAppender | Writes logs to a file |
| RollingFileAppender | Rolls over log files based on configured policies |
| Logger Level | Filters logging events by severity |

**Important:** These Log4j questions use both Log4j 1.x and Log4j 2 terminology where indicated. Your older `Logger.getLogger()` and `log4j.xml` examples generally correspond to Log4j 1.x, so pay particular attention to version-specific syntax in the assessment.

### ChatGPT

# Selenium - SSL/TLS Certificate Handling: 30 MCQs

(Infosys assessment preparation) (30 MCQs) (Moderate + Tricky)

**Topics covered:**

- SSL and TLS fundamentals.
- SSL certificate and its components.
- Browser-server handshake.
- Public key and session key.
- Certificate validation.
- Expired, missing and untrusted certificates.
- HTTPS security warnings.
- Selenium `ChromeOptions`.
- `setAcceptInsecureCerts(true)`.
- Code-based and output-based questions.

## Section A - Conceptual MCQs (Q1-Q15)

### Q1. What is SSL?

A. A programming language used for browser automation.

B. A security protocol used to establish encrypted communication between a browser and server.

C. A database management system.

D. A browser extension.

**Answer: B**

Explanation: SSL provides secure communication by encrypting data exchanged between client and server. TLS is its modern successor.

### Q2. Which protocol replaced SSL?

A. HTTP

B. FTP

C. TLS

D. TCP

**Answer: C**

Explanation: Transport Layer Security (TLS) replaced SSL and is used in modern HTTPS communication.

### Q3. What is the primary purpose of an SSL certificate?

A. To increase website loading speed.

B. To verify the server's identity and enable secure HTTPS communication.

C. To store browser cookies.

D. To execute JavaScript.

**Answer: B**

### Q4. Which of the following information is generally present in an SSL certificate?

A. Website domain name.

B. Server public key.

C. Certificate issuer and validity period.

D. All of the above.

**Answer: D**

### Q5. Who generally issues SSL/TLS certificates?

A. Browser.

B. Certificate Authority (CA).

C. Selenium WebDriver.

D. Operating system compiler.

**Answer: B**

Explanation: A trusted Certificate Authority digitally signs certificates to establish trust in the certificate's authenticity.

### Q6. What is the purpose of a Certificate Authority?

A. To generate Selenium test cases.

B. To issue and digitally sign certificates after validating the required identity information.

C. To encrypt every HTTP request independently.

D. To manage browser tabs.

**Answer: B**

### Q7. What happens when a browser accesses an HTTPS website?

A. Browser immediately sends plain-text data.

B. Browser and server establish a secure TLS connection.

C. Browser disables encryption.

D. Browser automatically downloads Selenium.

**Answer: B**

### Q8. During the TLS handshake, what does the server generally provide to the browser?

A. Database password.

B. Digital certificate.

C. Selenium WebDriver object.

D. Browser cookies.

**Answer: B**

### Q9. What does the browser verify when receiving a certificate?

A. Domain name.

B. Validity period.

C. Certificate trust chain and issuer.

D. All of the above.

**Answer: D**

### Q10. What is the purpose of the public key in a server certificate?

A. It helps establish authenticated cryptographic communication.

B. It stores website passwords.

C. It directly encrypts every web page.

D. It identifies the browser version.

**Answer: A**

Explanation: The certificate's public key participates in authentication and, depending on the TLS key-exchange mechanism, may support key establishment. Modern TLS commonly uses ephemeral key exchange.

### Q11. What is a session key?

A. A permanent password stored in the browser.

B. A shared symmetric cryptographic key used to protect communication during a TLS session.

C. A website username.

D. A certificate issuer's private key.

**Answer: B**

### Q12. Which encryption technique is commonly used for actual data transfer in HTTPS?

A. Symmetric encryption.

B. Only asymmetric encryption.

C. No encryption.

D. Base64 encoding.

**Answer: A**

Explanation: Symmetric encryption is efficient for encrypting application data after TLS establishes the session keys.

### Q13. What happens when a website's certificate expires?

A. Website automatically changes to HTTP.

B. Browser may display a certificate validity warning.

C. Browser deletes all cookies.

D. Website becomes faster.

**Answer: B**

### Q14. What happens if the certificate domain does not match the website domain?

A. Browser displays a domain mismatch warning.

B. Browser automatically changes the domain.

C. Browser accepts it in all cases.

D. Selenium closes permanently.

**Answer: A**

### Q15. What does the browser's "Your connection is not private" warning generally indicate?

A. Website has no images.

B. Browser cannot establish the expected trusted HTTPS connection.

C. JavaScript is disabled.

D. Browser does not support HTML.

**Answer: B**

---

## Section B - Advanced Selenium and Implementation MCQs (Q16-Q30)

### Q16. Which Selenium class is used to configure Chrome browser capabilities and options?

A. FirefoxOptions

B. ChromeOptions

C. WebElement

D. Actions

**Answer: B**

### Q17. Which method allows Chrome to accept insecure SSL/TLS certificates?

A. `acceptSSL(true)`

B. `setAcceptInsecureCerts(true)`

C. `enableSSL(true)`

D. `ignoreCertificate(true)`

**Answer: B**

### Q18. Identify the correct Selenium implementation.

A.

```java
ChromeOptions co = new ChromeOptions();

co.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver(co);
```

B.

```java
WebDriver driver = new ChromeDriver();

driver.setAcceptInsecureCerts(true);
```

C.

```java
ChromeOptions co = new ChromeOptions();

co.acceptSSL(true);
```

D.

```java
ChromeDriver.setSSL(true);
```

**Answer: A**

### Q19. What is the purpose of the following code?

```java
ChromeOptions co = new ChromeOptions();

co.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver(co);
```

A. Disables HTTPS completely.

B. Configures the Chrome WebDriver session to accept insecure certificates.

C. Installs a new SSL certificate on the server.

D. Converts HTTP into HTTPS.

**Answer: B**

### Q20. Predict the behaviour.

```java
ChromeOptions co = new ChromeOptions();

co.setAcceptInsecureCerts(false);

WebDriver driver = new ChromeDriver(co);

driver.get("https://self-signed.badssl.com/");
```

Assume the browser does not trust the certificate.

A. Certificate validation is relaxed.

B. Browser may display a certificate security warning.

C. Selenium installs a trusted certificate.

D. HTTPS is automatically converted to HTTP.

**Answer: B**

Explanation: Setting the capability to false does not relax certificate validation.

### Q21. What happens if `setAcceptInsecureCerts(true)` is configured?

A. All certificate errors are permanently fixed on the server.

B. Browser session is configured to accept certificates that would otherwise be considered insecure.

C. Website's certificate expiry date is extended.

D. Certificate Authority is automatically changed.

**Answer: B**

### Q22. Consider the code:

```java
ChromeOptions co = new ChromeOptions();

co.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver(co);

driver.get("https://example.com");
```

Where is the insecure certificate acceptance configuration applied?

A. To all browsers installed on the machine.

B. To the configured WebDriver browser session.

C. Permanently to the operating system.

D. To the website's server.

**Answer: B**

### Q23. Which statement about `setAcceptInsecureCerts(true)` is correct?

A. It encrypts HTTP communication.

B. It bypasses all authentication mechanisms.

C. It relaxes browser certificate validation for the WebDriver session.

D. It generates a new certificate.

**Answer: C**

### Q24. What is the output of the following code?

```java
ChromeOptions co = new ChromeOptions();

co.setAcceptInsecureCerts(true);

System.out.println("Configured");

WebDriver driver = new ChromeDriver(co);
```

Assuming browser initialization succeeds:

A. Configured

B. Compilation error

C. SSLException

D. NoSuchMethodError

**Answer: A**

Explanation: The message is printed after configuring ChromeOptions and before creating the driver.

### Q25. A website has an expired certificate. Selenium is configured with:

```java
co.setAcceptInsecureCerts(true);
```

What is the expected behaviour?

A. The certificate expiry date changes.

B. The server certificate is renewed.

C. The browser session may proceed despite the certificate validity error.

D. The browser switches to HTTP automatically.

**Answer: C**

### Q26. A certificate is issued by an untrusted Certificate Authority. What is the expected browser behaviour without accepting insecure certificates?

A. Browser may display a certificate trust warning.

B. Browser automatically trusts every CA.

C. Browser deletes the certificate.

D. Selenium automatically renews it.

**Answer: A**

### Q27. Consider the following Selenium code:

```java
ChromeOptions co = new ChromeOptions();

co.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver();

driver.get("https://self-signed.badssl.com/");
```

What is the issue?

A. Correct implementation because ChromeOptions was configured.

B. Configured ChromeOptions was not passed to ChromeDriver.

C. ChromeOptions cannot handle SSL.

D. Selenium does not support HTTPS.

**Answer: B**

Explanation: The correct implementation is:

```java
WebDriver driver = new ChromeDriver(co);
```

### Q28. Which statement is TRUE regarding TLS encryption?

A. The server's certificate directly encrypts every message exchanged.

B. The shared session keys are used for symmetric encryption of application data.

C. The browser sends all passwords in plain text during HTTPS.

D. TLS does not require a handshake.

**Answer: B**

### Q29. Consider the following code:

```java
ChromeOptions co = new ChromeOptions();

co.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver(co);

driver.get("https://example.com");

System.out.println(driver.getTitle());
```

Which statement is correct?

A. The title can be retrieved if navigation succeeds.

B. The title cannot be retrieved because SSL is enabled.

C. Selenium automatically disables HTTPS.

D. `getTitle()` works only with HTTP.

**Answer: A**

Explanation: Accepting insecure certificates does not prevent normal browser operations such as retrieving the page title.

### Q30. Which is the BEST practice when handling certificate errors in Selenium automation?

A. Always enable insecure certificates in production.

B. Ignore all certificate warnings.

C. Use trusted and valid certificates wherever possible; enable insecure certificate acceptance only when required for controlled testing environments.

D. Disable HTTPS for every test.

(Answer: C)

Explanation: Accepting insecure certificates is useful for self-signed certificate testing, but it weakens certificate validation and should not be used indiscriminately.

---

## Quick revision - Important exam points

| Concept | Remember |
| --- | --- |
| SSL | Older security protocol |
| TLS | Modern successor to SSL |
| HTTPS | HTTP over TLS |
| SSL certificate | Establishes server identity |
| CA | Certificate Authority |
| Public key | Used in authentication/key establishment |
| Session key | Protects actual communication |
| Expired certificate | Validity warning |
| Untrusted certificate | Trust warning |
| Domain mismatch | Identity mismatch |
| ChromeOptions | Configures Chrome |
| `setAcceptInsecureCerts(true)` | Accepts insecure certificates |
| `new ChromeDriver(co)` | Launches Chrome with options |

**Most important tricky exam distinction:** `setAcceptInsecureCerts(true)` does not install, renew, repair or validate a certificate. It configures the browser session to accept certificates that fail normal trust validation.

### ChatGPT

# TestNG ITestListener - 70 MCQs for Infosys Assessment

(Exam preparation) (70 Questions) (Moderate to Advanced)

The questions are divided into two sections:

- **Part 1: 20 conceptual MCQs** - Listener methods, interfaces, annotations, XML registration, execution flow, BaseTest and ITestResult.
- **Part 2: 50 code-based MCQs** - Java + TestNG snippets, execution order, output prediction, exception handling, dependency failures, screenshots and listener registration.

Every question has four options, the correct answer and an explanation.

# Part 1 - 20 Conceptual MCQs

### Q1. What is the primary purpose of ITestListener?

A. To execute test methods automatically.

B. To listen to different events during TestNG test execution.

C. To configure browser drivers.

D. To create HTML pages.

(Answer: B)

**Explanation:** ITestListener monitors events such as test start, success, failure and skip.

### Q2. Which package contains the ITestListener interface?

A. `org.openqa.selenium`

B. `org.testng`

C. `org.testng.annotations`

D. `org.testng.listeners`

(Answer: B)

**Explanation:** Import it using `import org.testng.ITestListener;`.

### Q3. Which keyword is used to implement ITestListener?

A. extends

B. implements

C. super

D. interface

(Answer: B)

**Explanation:** ITestListener is an interface, so a custom listener class implements it.

### Q4. Which method is invoked when a test method begins execution?

A. onStart()

B. onTestStart()

C. onTestSuccess()

D. onFinish()

(Answer: B)

**Explanation:** `onTestStart(ITestResult result)` is called when an individual test method starts.

### Q5. Which method is invoked when a test method passes?

A. onTestComplete()

B. onTestSuccess()

C. onFinish()

D. onTestPassed()

(Answer: B)

**Explanation:** It is invoked after successful execution of an individual test method.

### Q6. Which method is invoked when a test method fails?

A. onTestError()

B. onFailure()

C. onTestFailure()

D. onTestException()

(Answer: C)

**Explanation:** It is commonly used to log failure details and capture screenshots.

### Q7. Which method is invoked when a test method is skipped?

A. onTestSkip()

B. onTestSkipped()

C. onSkip()

D. onTestIgnored()

(Answer: B)

**Explanation:** It is called when TestNG marks an individual test as skipped.

### Q8. What is the purpose of onStart(ITestContext context)?

A. Starts the browser.

B. Executes before test methods belonging to the respective TestNG test context.

C. Executes before every @Test method.

D. Executes after the entire suite.

(Answer: B)

**Explanation:** It is associated with a TestNG `<test>` context, not an individual test method.

### Q9. What is the purpose of onFinish(ITestContext context)?

A. Executes after every test method.

B. Executes after the test methods belonging to the respective test context have finished.

C. Executes before browser initialization.

D. Executes before the suite starts.

(Answer: B)

### Q10. Which interface is used to access individual test execution information?

A. ITestContext

B. ITestResult

C. ISuite

D. IWebDriver

(Answer: B)

**Explanation:** ITestResult provides test name, status, method information and associated throwable.

### Q11. Which method retrieves the test method name from ITestResult?

A. getName()

B. getMethod().getMethodName()

C. getTestName()

D. getClassName()

(Answer: B)

### Q12. Which method retrieves the exception associated with a failed test?

A. getException()

B. getThrowable()

C. getError()

D. getFailure()

(Answer: B)

### Q13. Which method retrieves the execution status from ITestResult?

A. getStatus()

B. getExecution()

C. getTestStatus()

D. getResult()

(Answer: A)

### Q14. Which annotation registers a listener at the test class level?

A. @TestListener

B. @Listeners

C. @Listener

D. @TestNGListener

(Answer: B)

### Q15. Where is the listener registered in testng.xml?

A. Inside `<classes>`.

B. Inside `<methods>`.

C. Inside `<listeners>`.

D. Inside `<parameters>`.

(Answer: C)

### Q16. What is the primary responsibility of BaseTest.java?

A. To implement all listener methods.

B. To provide reusable browser initialization and teardown functionality.

C. To generate TestNG XML.

D. To capture screenshots only.

(Answer: B)

### Q17. Which annotation is generally used for WebDriver initialization before every test method?

A. @BeforeSuite

B. @BeforeMethod

C. @AfterMethod

D. @AfterTest

(Answer: B)

### Q18. Which interface provides suite-level execution callbacks?

A. ITestListener

B. ITestContext

C. ISuiteListener

D. ITestResult

(Answer: C)

**Explanation:** `ISuiteListener` provides `onStart(ISuite)` and `onFinish(ISuite)`.

### Q19. What is the purpose of @Listeners(MyListener.class)?

A. Executes MyListener as a test method.

B. Registers MyListener as a TestNG listener.

C. Makes MyListener a superclass of the test class.

D. Executes only failed test methods.

(Answer: B)

### Q20. Which statement about ITestListener is correct?

A. It executes test methods.

B. It replaces @BeforeMethod and @AfterMethod.

C. It observes test execution events and allows custom actions through callbacks.

D. It can only capture screenshots.

(Answer: C)

---

# Part 2 - 50 Advanced Code-Based MCQs

## Section A - Listener execution and output prediction (Q21-Q35)

### Q21. Predict the output.

```java
public class MyListener implements ITestListener {

    public void onTestStart(ITestResult result) {
        System.out.println("START");
    }

    public void onTestSuccess(ITestResult result) {
        System.out.println("SUCCESS");
    }
}

public class LoginTest {

    @Test
    public void login() {
        System.out.println("LOGIN");
    }
}
```

Assume the listener is correctly registered.

A.

```text
LOGIN
START
SUCCESS
```

B.

```text
START
LOGIN
SUCCESS
```

C.

```text
SUCCESS
START
LOGIN
```

D.

```text
START
SUCCESS
LOGIN
```

(Answer: B)

**Explanation:** The start callback runs before the test method, and the success callback runs after successful execution.

### Q22. Predict the output.

```java
public class MyListener implements ITestListener {

    public void onTestStart(ITestResult r) {
        System.out.println("START");
    }

    public void onTestFailure(ITestResult r) {
        System.out.println("FAILED");
    }
}

@Test
public void test() {
    System.out.println("EXECUTING");
    Assert.assertEquals(10, 20);
}
```

A.

```text
START
FAILED
EXECUTING
```

B.

```text
EXECUTING
START
FAILED
```

C.

```text
START
EXECUTING
FAILED
```

D.

```text
START
EXECUTING
SUCCESS
```

(Answer: C)

**Explanation:** The assertion fails after printing EXECUTING, so TestNG invokes `onTestFailure()`.

### Q23. What is the output?

```java
@Test
public void test1() {
    System.out.println("TEST1");
}

@Test
public void test2() {
    System.out.println("TEST2");
}
```

Listener:

```java
public void onTestStart(ITestResult r) {
    System.out.println("START");
}

public void onTestSuccess(ITestResult r) {
    System.out.println("PASS");
}
```

Assume both methods pass and execution is sequential. Ignore the relative ordering of the two independent test methods.

A. Two START and two PASS messages.

B. One START and one PASS message.

C. Two START messages only.

D. Two PASS messages only.

(Answer: A)

**Explanation:** Each test method independently triggers its start and success callbacks.

### Q24. Predict the output.

```java
@Test
public void test1() {
    System.out.println("A");
    Assert.fail();
}

@Test
public void test2() {
    System.out.println("B");
}
```

Assume both tests are independent.

A. Both tests fail.

B. test1 fails, test2 passes.

C. test1 passes, test2 fails.

D. Both tests are skipped.

(Answer: B)

**Explanation:** An assertion failure affects the current test method, not independent test methods.

### Q25. Predict the output.

```java
@Test
public void login() {
    System.out.println("LOGIN");
    throw new RuntimeException();
}
```

Listener:

```java
public void onTestFailure(ITestResult r) {
    System.out.println(r.getName());
}
```

A.

```text
LOGIN
login
```

B.

```text
login
LOGIN
```

C.

```text
LOGIN
SUCCESS
```

D.

```text
No output
```

(Answer: A)

**Explanation:** The test prints LOGIN, then throws an exception. The listener retrieves the test method name using `getName()`.

### Q26. What happens here?

```java
@Test
public void test1() {
    Assert.fail();
}

@Test(dependsOnMethods = "test1")
public void test2() {
    System.out.println("TEST2");
}
```

Listener:

```java
public void onTestSkipped(ITestResult r) {
    System.out.println("SKIPPED: " + r.getName());
}
```

A. test2 executes normally.

B. test2 is skipped because its dependency failed.

C. Both tests pass.

D. test2 executes before test1.

(Answer: B)

**Explanation:** A dependent method is normally skipped when its required method fails.

### Q27. What is the output?

```java
@Test
public void test1() {
    System.out.println("ONE");
}

@Test(dependsOnMethods = "test1")
public void test2() {
    System.out.println("TWO");
}
```

Assume both tests pass.

A. TWO, ONE

B. ONE, TWO

C. Only ONE

D. Only TWO

(Answer: B)

**Explanation:** TestNG executes the dependency before the dependent test.

### Q28. Which callback is triggered for the following test?

```java
@Test(enabled = false)
public void test1() {
    System.out.println("HELLO");
}
```

A. onTestSuccess()

B. onTestFailure()

C. onTestSkipped()

D. onTestStart()

(Answer: C****Explanation**)

### ChatGPT

# Selenium POM (Page Object Model) - 50 MCQs

(Infosys assessment preparation) (50 Questions) (Moderate + Advanced)

- **Part 1:** 30 theoretical MCQs covering POM architecture, advantages, packages, page classes, BaseTest, TestNG XML and maintainability.
- **Part 2:** 20 Java + Selenium + TestNG code-based MCQs covering implementation, output prediction, inheritance, locators, constructors and parameterization.

Each question includes the correct answer and explanation.

# Part 1 - 30 Theoretical MCQs

### Q1. What is Page Object Model (POM)?

A. A Selenium WebDriver method.

B. A design pattern that separates page elements and page operations from test logic.

C. A TestNG annotation.

D. A browser configuration technique.

(Answer: B)

**Explanation:** POM organizes the application into page classes containing WebElements, locators and page-related operations.

### Q2. What is the primary objective of POM?

A. Increase browser resolution.

B. Improve maintainability, reusability and readability of automation scripts.

C. Eliminate Selenium WebDriver.

D. Reduce the number of HTML elements.

(Answer: B)

### Q3. In POM, where are the web element locators generally maintained?

A. TestCases package.

B. Pages package.

C. testng.xml.

D. Base package only.

(Answer: B)

### Q4. What is the responsibility of LoginPage.java?

A. Execute all TestNG test cases.

B. Store login page locators and provide login-related operations.

C. Configure TestNG XML.

D. Generate execution reports.

(Answer: B)

### Q5. What is the responsibility of LoginTest.java?

A. Store username and password locators.

B. Execute login-related test scenarios using page class methods.

C. Initialize every page element.

D. Define HTML elements.

(Answer: B)

### Q6. What is the role of BaseTest.java?

A. Store all page-specific locators.

B. Handle common browser initialization and teardown.

C. Store all test assertions.

D. Create HTML pages.

(Answer: B)

### Q7. Which of the following is NOT a direct advantage of POM?

A. Code reusability.

B. Maintainability.

C. Readability.

D. Automatic elimination of all synchronization issues.

(Answer: D)

**Explanation:** POM improves organization but does not automatically solve explicit waits, implicit waits or synchronization issues.

### Q8. Suppose the login button's XPath changes. In a properly implemented POM framework, where should the change generally be made?

A. Every test method.

B. LoginPage.java.

C. testng.xml.

D. BaseTest.java.

(Answer: B)

**Explanation:** Centralizing the locator in the page class means that dependent tests can continue using the same page operation.

### Q9. Which of the following is a correct POM structure?

A.

```text
Project
 ├── Base
 ├── Pages
 ├── TestCases
 └── testng.xml
```

B.

```text
Project
 ├── HTML
 ├── CSS
 └── Browser
```

C.

```text
Project
 ├── Chrome
 ├── Firefox
 └── Edge
```

D.

```text
Project
 ├── Database
 └── Server
```

(Answer: A)

### Q10. Which class typically contains the username and password WebElements?

A. LoginTest

B. LoginPage

C. BaseTest

D. TestNGRunner

(Answer: B)

### Q11. Which of the following is an example of a page operation?

A. `login()`

B. `@BeforeMethod`

C. `@Test`

D. `<suite>`

(Answer: A)

**Explanation:** `login()` can encapsulate entering credentials and clicking the login button.

### Q12. In POM, what is encapsulation?

A. Keeping page locators and related operations inside page classes.

B. Writing every locator inside test methods.

C. Creating multiple browser windows.

D. Removing WebDriver.

(Answer: A)

### Q13. Which package is generally responsible for test scenarios?

A. Base

B. Pages

C. TestCases

D. Drivers

(Answer: C)

### Q14. What is the role of testng.xml in the described framework?

A. Store all XPath expressions.

B. Configure and execute test classes and pass parameters.

C. Define Java constructors.

D. Store browser screenshots.

(Answer: B)

### Q15. Which annotation can be used to pass parameters from testng.xml to a TestNG test?

A. `@FindBy`

B. `@Parameters`

C. `@WebElement`

D. `@PageFactory`

(Answer: B)

### Q16. Which TestNG annotation is commonly used for browser initialization?

A. `@AfterMethod`

B. `@BeforeMethod`

C. `@Test`

D. `@Listeners`

(Answer: B)

### Q17. Which annotation is commonly used for browser teardown?

A. `@BeforeMethod`

B. `@AfterMethod`

C. `@BeforeTest`

D. `@Parameters`

(Answer: B)

### Q18. What happens if the login button locator changes but all test cases directly contain the old XPath?

A. All tests automatically update.

B. Multiple test classes may need modification.

C. Selenium automatically finds the new XPath.

D. TestNG updates the XPath.

(Answer: B)

**Explanation:** This is precisely the maintenance problem POM helps reduce.

### Q19. Which statement about page classes is correct?

A. A page class should contain only TestNG test methods.

B. A page class generally represents a web page and its interactions.

C. A page class must extend TestNG.

D. A page class cannot contain WebElements.

(Answer: B)

### Q20. Which statement about POM is correct?

A. POM is a Selenium built-in annotation.

B. POM is a design pattern and not a mandatory Selenium framework feature.

C. POM replaces Java.

D. POM is a browser driver.

(Answer: B)

### Q21. Which class should generally contain the `driver.quit()` operation in the given architecture?

A. LoginPage.java

B. BaseTest.java

C. HomePage.java

D. ContactPage.java

(Answer: B)

### Q22. What is the benefit of reusing LoginPage methods in multiple test classes?

A. Each test class needs separate login locators.

B. Login functionality can be implemented once and reused.

C. WebDriver becomes unnecessary.

D. TestNG execution is disabled.

(Answer: B)

### Q23. Which of the following best describes the relationship between POM and TestNG?

A. POM replaces TestNG.

B. TestNG is used for test execution, while POM organizes page interactions and test code.

C. Both are browser drivers.

D. POM is a TestNG listener.

(Answer: B)

### Q24. What is the purpose of a HomePage.java class?

A. Maintain Home page elements and actions.

B. Maintain only browser initialization.

C. Execute every application test.

D. Configure Maven dependencies.

(Answer: A)

### Q25. In POM, which approach is recommended?

A. Put every XPath in every test method.

B. Keep page-specific locators and interactions in corresponding page classes.

C. Put all browser logic inside testng.xml.

D. Create one WebDriver per WebElement.

(Answer: B)

### Q26. What is the major benefit of separating BaseTest and LoginPage?

A. It separates browser lifecycle management from page-specific operations.

B. It eliminates all Java classes.

C. It prevents browser navigation.

D. It eliminates TestNG.

(Answer: A)

### Q27. What is a major drawback of a poorly designed POM framework?

A. Too much separation of responsibilities is impossible.

B. Page classes can become unnecessarily large and tightly coupled if responsibilities are not organized properly.

C. WebDriver cannot be used.

D. TestNG cannot execute test methods.

(Answer: B)

### Q28. Which class should contain the operation `enterUsername()`?

A. LoginPage

B. LoginTest

C. BaseTest

D. testng.xml

(Answer: A)

### Q29. What is the purpose of creating separate page classes for LoginPage, HomePage and ContactPage?

A. To represent different application pages and organize their interactions independently.

B. To create separate browsers for every page.

C. To eliminate WebDriver.

D. To create separate TestNG suites automatically.

(Answer: A)

### Q30. Which sequence correctly represents the POM execution flow?

A. TestCase → Page class → WebDriver interaction → Application.

B. Page class → testng.xml → HTML compilation.

C. WebDriver → TestNG → Page class → Browser initialization.

D. Application → BaseTest → XML → Java compiler.

(Answer: A)

**Explanation:** Test methods invoke page operations, which interact with application elements through WebDriver.

---

# Part 2 - 20 Advanced Code-Based MCQs

## Section A - POM implementation and output prediction

### Q31. Predict the output.

**LoginPage.java**

```java
public class LoginPage {

    public void login() {
        System.out.println("Login performed");
    }
}
```

**LoginTest.java**

```java
@Test
public void testLogin() {

    LoginPage lp = new LoginPage();

    lp.login();

    System.out.println("Test completed");
}
```

A.

```text
Test completed
Login performed
```

B.

```text
Login performed
Test completed
```

C.

```text
LoginPage
Test completed
```

D. Compilation error.

(Answer: B)

**Explanation:** The login method executes first, followed by the next print statement.

### Q32. Identify the problem.

```java
public class LoginPage {

    WebDriver driver;

    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }

    public void login() {
        driver.findElement(By.id("username"))
              .sendKeys("admin");
    }
}
```

```java
@Test
public void testLogin() {

    LoginPage lp = new LoginPage(null);

    lp.login();
}
```

A. No issue.

B. NullPointerException occurs when accessing driver.

C. Compilation error because WebDriver cannot be passed to a constructor.

D. NoSuchElementException occurs immediately.

(Answer: B)

**Explanation:** The constructor receives null. Calling `findElement()` through that null reference causes NullPointerException.

### Q33. What is the output?

```java
public class LoginPage {

    public LoginPage() {
        System.out.println("Page Created");
    }

    public void login() {
        System.out.println("Login");
    }
}
```

```java
@Test
public void test() {

    LoginPage lp = new LoginPage();

    lp.login();
}
```

A.

```text
Login
Page Created
```

B.

```text
Page Created
Login
```

C.

```text
Page Created
Page Created
```

D. Compilation error.

(Answer: B)

**Explanation:** The constructor executes when the object is created, before the login method.

### Q34. What happens?

```java
public class LoginPage {

    WebDriver driver;

    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }
}

@Test
public void testLogin() {

    WebDriver driver = new ChromeDriver();

    LoginPage lp = new LoginPage(driver);

    driver.quit();

    lp.driver.get("https://example.com");
}
```

A. Website opens successfully.

B. WebDriverException may occur because the browser session was already terminated.

C. NullPointerException occurs.

D. Compilation error.

(Answer: B)

**Explanation:** The page object holds the same driver reference, but the underlying browser session has been quit.

### Q35. Predict the output.

```java
public class BaseTest {

    @BeforeMethod
    public void setup() {
        System.out.println("Browser started");
    }

    @AfterMethod
    public void close() {
        System.out.println("Browser closed");
    }
}
```

```java
public class LoginTest extends BaseTest {

    @Test
    public void test() {
        System.out.println("Login test");
    }
}
```

A.

```text
Login test
Browser started
Browser closed
```

B.

```text
Browser started
Login test
Browser closed
```

C.

```text
Browser closed
Login test
Browser started
```

D.

```text
Browser started
Browser closed
Login test
```

(Answer: B)

**Explanation:** The inherited setup and teardown methods execute around the test method.

### Q36. Identify the correct constructor implementation.

```java
public class LoginPage {

    WebDriver driver;
}
```

Which option correctly initializes the driver?

A.

```java
public LoginPage(WebDriver driver) {
    driver = driver;
}
```

B.

```java
public LoginPage(WebDriver driver) {
    this.driver = driver;
}
```

C.

```java
public LoginPage() {
    this.driver = WebDriver;
}
```

D.

```java
public LoginPage(WebDriver driver) {
    WebDriver = this.driver;
}
```

(Answer: B)

**Explanation:** `this.driver` refers to the instance variable, while `driver` refers to the constructor parameter.

### Q37. What is the output?

```java
public class LoginPage {

    public void enterUsername() {
        System.out.println("Username entered");
    }

    public void enterPassword() {
        System.out.println("Password entered");
    }

    public void clickLogin() {
        System.out.println("Login clicked");
    }
}
```

```java
@Test
public void test() {

    LoginPage lp = new LoginPage();

    lp.enterUsername();
    lp.enterPassword();
    lp.clickLogin();
}
```

A.

```text
Password entered
Username entered
Login clicked
```

B.

```text
Username entered
Password entered
Login clicked
```

C.

```text
Login clicked
Username entered
Password entered
```

D. Compilation error.

(Answer: B)

**Explanation:** Java executes statements sequentially.

### Q38. What is the output?

```java
public class LoginPage {

    public String getTitle() {
        return "Login Page";
    }
}
```

```java
@Test
public void test() {

    LoginPage lp = new LoginPage();

    System.out.println(lp.getTitle());
}
```

A. null

B. Login Page

C. getTitle

D. Compilation error.

(Answer: B)

**Explanation:** The method returns a String, which is printed by the test.

### Q39. What is the issue?

```java
public class LoginPage {

    @FindBy(id = "username")
    WebElement username;

    public void enterUsername() {
        username.sendKeys("admin");
    }
}
```

A. `@FindBy` automatically initializes the WebElement in every situation.

B. PageFactory initialization is missing if PageFactory is being used.

C. WebElement cannot be declared inside a page class.

D. `sendKeys()` is invalid.

(Answer: B)

**Explanation:** With PageFactory, initialize the elements using:

```java
PageFactory.initElements(driver, this);
```

### Q40. Which implementation correctly follows constructor-based POM?

A.

```java
public class LoginPage {

    WebDriver driver;

    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }
}
```

B.

```java
public class LoginPage {

    WebDriver driver;

    public void LoginPage() {
        driver = new ChromeDriver();
    }
}
```

C.

```java
public class LoginPage {

    WebDriver driver;

    public LoginPage() {
        driver = null;
    }
}
```

D.

```java
public class LoginPage {

    WebDriver driver;

    public LoginPage(WebDriver driver) {
        driver = null;
    }
}
```

(Answer: A)

**Explanation:** The constructor receives the existing WebDriver instance and assigns it to the page object.

---

## Section B - Advanced TestNG XML and POM integration

### Q41. Consider the following XML.

```xml
<suite name="Suite">

    <test name="Login">

        <parameter name="browser" value="chrome"/>
        <parameter name="url" value="https://example.com"/>

        <classes>
            <class name="TestCases.LoginTest"/>
        </classes>

    </test>

</suite>
```

Which annotation is used to receive the parameters?

A. `@Test`

B. `@Parameters`

C. `@FindBy`

D. `@Listeners`

(Answer: B)

**Explanation:** The test method or configuration method can receive XML parameters using `@Parameters`.

### Q42. Predict the output.

```java
public class LoginTest {

    @Test
    @Parameters({"browser"})
    public void testLogin(String browser) {
        System.out.println(browser);
    }
}
```

XML:

```xml
<parameter name="browser" value="chrome"/>
```

A. Browser

B. Chrome

C. chrome

D. null

(Answer: C)

**Explanation:** The parameter value is passed as a String and printed without modification.

### Q43. What happens if the parameter is not present in testng.xml?

```java
@Test
@Parameters({"browser"})
public void test(String browser) {
    System.out.println(browser);
}
```

A. TestNG always passes chrome.

B. TestNG can report a missing parameter error unless a default value is configured.

C. Java automatically initializes it to null.

D. The method is automatically skipped.

(Answer: B)

**Explanation:** Required XML parameters must be supplied or a suitable default must be defined using `@Optional`.

### Q44. Identify the correct approach for browser initialization using XML parameters.

A.

```java
@BeforeMethod
@Parameters({"browser"})
public void setup(String browser) {
    if(browser.equals("chrome")) {
        driver = new ChromeDriver();
    }
}
```

B.

```java
@BeforeMethod
public void setup() {
    driver = browser;
}
```

C.

```java
@Test
public void setup() {
    driver = new WebDriver();
}
```

D.

```java
@BeforeMethod
public void setup(String browser) {
    driver = new ChromeDriver(browser);
}
```

(Answer: A)

**Explanation:** A configuration method can receive XML parameters. The full implementation should also handle other supported browser values and invalid input.

### Q45. What is the output?

```java
public class BaseTest {

    @BeforeMethod
    public void setup() {
        System.out.println("BASE");
    }
}

public class LoginTest extends BaseTest {

    @BeforeMethod
    public void loginSetup() {
        System.out.println("LOGIN SETUP");
    }

    @Test
    public void test() {
        System.out.println("TEST");
    }
}
```

A.

```text
LOGIN SETUP
BASE
TEST
```

B.

```text
BASE
LOGIN SETUP
TEST
```

C.

```text
TEST
BASE
LOGIN SETUP
```

D.

```text
BASE
TEST
LOGIN SETUP
```

(Answer: B)

**Explanation:** Superclass configuration methods are normally executed before subclass configuration methods.

### Q46. What is the problem?

```java
public class LoginPage {

    WebDriver driver;

    public void login() {
        driver.findElement(By.id("login")).click();
    }
}
```

```java
@Test
public void testLogin() {

    LoginPage lp = new LoginPage();

    lp.login();
}
```

A. LoginPage requires a constructor accepting WebDriver or another valid initialization mechanism.

B. `findElement()` cannot be used in POM.

C. `click()` is a TestNG method.

D. LoginPage must implement ITestListener.

(Answer: A)

**Explanation:** The driver field is never initialized, so using it causes NullPointerException.

### Q47. Consider:

```java
public class LoginPage {

    WebDriver driver;

    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }

    public void login() {
        driver.findElement(By.id("login")).click();
    }
}
```

```java
@Test
public void testLogin() {

    WebDriver driver = new ChromeDriver();

    LoginPage lp = new LoginPage(driver);

    lp.login();
}
```

Which statement is correct?

A. LoginPage uses a different browser automatically.

B. LoginPage uses the same WebDriver instance passed by LoginTest.

C. LoginPage creates a new ChromeDriver.

D. LoginPage cannot access WebDriver.

(Answer: B)

**Explanation:** Constructor injection passes the existing WebDriver reference to the page object.

### Q48. What is the output?

```java
public class LoginPage {

    public String login() {
        return "SUCCESS";
    }
}

@Test
public void testLogin() {

    LoginPage lp = new LoginPage();

    String result = lp.login();

    Assert.assertEquals(result, "SUCCESS");

    System.out.println("PASSED");
}
```

A. SUCCESS

B. PASSED

C. AssertionError

D. null

(Answer: B)

**Explanation:** The assertion succeeds, and the next statement prints PASSED.

### Q49. Identify the mistake.

```java
public class LoginPage {

    WebDriver driver;

    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }

    public void login() {
        driver.findElement(By.id("username"))
              .sendKeys("admin");
    }
}

public class LoginTest {

    @Test
    public void test() {
        LoginPage lp = new LoginPage();
        lp.login();
    }
}
```

A. Missing WebDriver argument while creating LoginPage.

B. Missing @FindBy annotation.

C. Missing ITestListener.

D. Missing @AfterMethod inside LoginPage.

(Answer: A)

**Explanation:** The only declared constructor requires a WebDriver argument. The test must pass an initialized driver.

### Q50. Which option represents the BEST POM implementation?

A. Test classes contain all XPath locators and all WebDriver interactions.

B. Page classes maintain locators and reusable page actions, BaseTest handles common browser lifecycle, and TestCases contain test scenarios and assertions.

C. BaseTest contains every page locator, every test case and every business operation.

D. All Java code is placed inside testng.xml.

(Answer: B)

**Explanation:** This separates responsibilities and makes the automation framework easier to maintain and extend.

---

## Quick revision - POM interview and exam traps

| Topic | Key point |
| --- | --- |
| POM | Design pattern |
| BaseTest | Browser initialization and teardown |
| LoginPage | Login locators and actions |
| HomePage | Home page locators and actions |
| LoginTest | Test scenarios and assertions |
| Constructor injection | Pass existing WebDriver to page object |
| `this.driver` | Refers to instance variable |
| `@FindBy` | Declares PageFactory locator |
| `PageFactory.initElements()` | Initializes PageFactory elements |
| `@Parameters` | Receives XML parameters |
| `@BeforeMethod` | Setup before each test method |
| `@AfterMethod` | Teardown after each test method |

**One important distinction:** POM and PageFactory are not the same. POM is the design pattern; PageFactory is a Selenium-supported mechanism that can be used to initialize page elements declared using `@FindBy`.

### ChatGPT

# Log4j - 60 MCQs for Infosys Selenium Assessment

(Exam preparation) (20 Theory + 40 Code-based) (Moderate to Advanced)

**Scope strictly followed:**

- Loggers and logging levels.
- Logger creation and configuration.
- Root logger and named loggers.
- Log4j configuration using Java.
- `log4j.properties` configuration.
- ConsoleAppender.
- FileAppender.
- RollingFileAppender.
- File paths, append mode, file size and backup files.
- Logger and appender thresholds.
- Multiple appenders and logger hierarchy.

No questions on Layout.

**Code version assumption:** The examples primarily use traditional Log4j 1.x APIs (`Logger`, `PropertyConfigurator`, `log4j.properties`), commonly found in Selenium training material. Log4j 2 uses different APIs and configuration syntax.

# Part 1 - 20 Theoretical MCQs

### Q1. What is Log4j?

A. Java testing framework.

B. Java logging framework used to record application and test execution information.

C. Browser automation tool.

D. Database management tool.

(Answer: B)

**Explanation:** Log4j records information, warnings, errors and debugging messages during application execution.

### Q2. Which component is responsible for generating log messages?

A. Appender

B. Logger

C. WebDriver

D. TestNG

(Answer: B)

**Explanation:** Logger is used inside Java code to generate messages using methods such as `info()`, `debug()` and `error()`.

### Q3. Which component determines where log messages are written?

A. Logger

B. Appender

C. TestNG

D. JVM

(Answer: B)

**Explanation:** Appenders determine the destination of log messages.

### Q4. Which of the following is NOT a standard Log4j logging level?

A. FATAL

B. ERROR

C. WARNING

D. DEBUG

(Answer: C)

**Explanation:** The traditional Log4j 1.x level is `WARN`, not `WARNING`.

### Q5. Arrange the following Log4j levels from highest severity to lowest.

A. DEBUG, INFO, WARN, ERROR, FATAL

B. FATAL, ERROR, WARN, INFO, DEBUG

C. INFO, DEBUG, ERROR, WARN, FATAL

D. ERROR, FATAL, INFO, DEBUG, WARN

(Answer: B)

### Q6. Which logging level is used for very serious errors?

A. DEBUG

B. INFO

C. WARN

D. FATAL

(Answer: D)

### Q7. Which logging level is generally used for normal execution information?

A. INFO

B. FATAL

C. ERROR

D. DEBUG

(Answer: A)

### Q8. Which logging level is generally used for detailed debugging information?

A. FATAL

B. DEBUG

C. ERROR

D. WARN

(Answer: B)

### Q9. Which appender displays log messages in the console?

A. FileAppender

B. RollingFileAppender

C. ConsoleAppender

D. DatabaseAppender

(Answer: C)

### Q10. Which appender writes log messages to a file?

A. ConsoleAppender

B. FileAppender

C. TestAppender

D. BrowserAppender

(Answer: B)

### Q11. What is the primary purpose of RollingFileAppender?

A. Display logs only in the console.

B. Create new log files when configured rollover conditions are reached.

C. Delete all log messages.

D. Disable logging automatically.

(Answer: B)

### Q12. What is the purpose of a root logger?

A. It is the top-level logger in the logger hierarchy.

B. It is used only for Selenium errors.

C. It creates browser instances.

D. It stores screenshots.

(Answer: A)

### Q13. Which method creates or retrieves a logger associated with a Java class?

A. `Logger.create()`

B. `Logger.getLogger()`

C. `Logger.newLogger()`

D. `Logger.start()`

(Answer: B)

### Q14. Which method is used to configure Log4j using a properties file?

A. `Logger.load()`

B. `PropertyConfigurator.configure()`

C. `Logger.properties()`

D. `LogManager.read()`

(Answer: B)

### Q15. Which configuration statement sets the root logger level to INFO and attaches a console appender?

A. `log4j.rootLogger=INFO, console`

B. `log4j.rootLogger=console, INFO`

C. `log4j.logger=INFO`

D. `log4j.appender=INFO, console`

(Answer: A)

### Q16. What is the purpose of the append property in FileAppender?

A. Determines whether new log messages are added to an existing file or the file is overwritten.

B. Determines the log level.

C. Determines the logger name.

D. Determines the browser type.

(Answer: A)

### Q17. What happens when append is set to false in FileAppender?

A. New messages are added to the existing file.

B. The existing file is overwritten when the appender opens it.

C. Logging is disabled permanently.

D. Messages are displayed only in the console.

(Answer: B)

### Q18. What is the purpose of maxBackupIndex in RollingFileAppender?

A. Specifies the maximum number of backup files retained.

B. Specifies the number of loggers.

C. Specifies the maximum number of test cases.

D. Specifies the number of appenders.

(Answer: A)

### Q19. What is the purpose of maxFileSize in RollingFileAppender?

A. Specifies the maximum configured size before rollover.

B. Specifies the number of log levels.

C. Specifies the number of test methods.

D. Specifies the maximum browser memory.

(Answer: A)

### Q20. Which statement is correct about Log4j?

A. One logger can have multiple appenders.

B. One logger can only write to one appender.

C. Appenders create Java test cases.

D. Logger is used only for fatal errors.

(Answer: A)

---

# Part 2 - 40 Advanced Code-Based MCQs

## Section A - Logger creation and logging levels (Q21-Q30)

### Q21. Predict the output.

```java
import org.apache.log4j.Logger;

public class Test {

    static Logger log = Logger.getLogger(Test.class);

    public static void main(String[] args) {

        log.info("Test Started");
        log.error("Test Failed");
    }
}
```

Assume both INFO and ERROR are enabled and a console appender is configured.

A.

```text
Test Started
```

B.

```text
Test Failed
```

C.

```text
Test Started
Test Failed
```

D. Compilation error.

(Answer: C)

**Explanation:** Both messages are eligible for logging when the effective logger level permits INFO and ERROR.

### Q22. What is the output?

```java
Logger log = Logger.getLogger(Test.class);

log.debug("Debug Message");
log.info("Info Message");
log.warn("Warning Message");
log.error("Error Message");
```

Configuration:

```properties
log4j.rootLogger=WARN, console
```

A.

```text
Debug Message
Info Message
Warning Message
Error Message
```

B.

```text
Warning Message
Error Message
```

C.

```text
Info Message
Error Message
```

D.

```text
Error Message
```

(Answer: B)

**Explanation:** WARN permits WARN, ERROR and FATAL messages. DEBUG and INFO are filtered out.

### Q23. Predict the output.

```java
Logger log = Logger.getLogger(Test.class);

log.debug("A");
log.info("B");
log.warn("C");
log.error("D");
log.fatal("E");
```

Configuration:

```properties
log4j.rootLogger=ERROR, console
```

A. A, B, C, D, E

B. C, D, E

C. D, E

D. E only

(Answer: C)

**Explanation:** ERROR allows ERROR and FATAL messages.

### Q24. What happens?

```java
Logger log = Logger.getLogger(Test.class);

log.debug("DEBUG");
log.info("INFO");
log.warn("WARN");
```

Configuration:

```properties
log4j.rootLogger=FATAL, console
```

A. All three messages appear.

B. Only DEBUG appears.

C. Only WARN appears.

D. None of these messages appears.

(Answer: D)

**Explanation:** All three messages have lower severity than FATAL.

### Q25. Predict the output.

```java
Logger log = Logger.getLogger(Test.class);

log.info("ONE");
log.warn("TWO");
log.error("THREE");
```

Configuration:

```properties
log4j.rootLogger=INFO, console
```

A.

```text
ONE
TWO
THREE
```

B.

```text
TWO
THREE
```

C.

```text
THREE
```

D.

```text
ONE
```

(Answer: A)

**Explanation:** INFO enables INFO and all higher-severity levels.

### Q26. Identify the correct logger declaration.

A.

```java
Logger log = Logger.getLogger(Test.class);
```

B.

```java
Logger log = new Logger();
```

C.

```java
Logger log = Logger.create(Test.class);
```

D.

```java
Logger log = new Logger(Test.class);
```

(Answer: A)

**Explanation:** `Logger.getLogger()` retrieves the logger associated with the given class or name.

### Q27. What happens?

```java
Logger log = Logger.getLogger(Test.class);

log.info("START");

log.setLevel(Level.ERROR);

log.info("MIDDLE");

log.error("END");
```

Assume a console appender is configured.

A.

```text
START
MIDDLE
END
```

B.

```text
START
END
```

C.

```text
MIDDLE
END
```

D.

```text
END
```

(Answer: B)

**Explanation:** Before changing the level, INFO is eligible. After setting ERROR, the INFO message is filtered, while ERROR is logged.

### Q28. What is the output?

```java
Logger log = Logger.getLogger(Test.class);

log.setLevel(Level.DEBUG);

log.debug("DEBUG");
log.info("INFO");
```

Assume the root logger is configured as ERROR and the logger has a working console appender inherited through the root hierarchy.

A. No messages.

B. DEBUG and INFO.

C. Only ERROR.

D. Only DEBUG.

(Answer: B)

**Explanation:** The named logger's explicit DEBUG level overrides the inherited root logger level for this logger.

### Q29. What happens?

```java
Logger log = Logger.getLogger(Test.class);

log.info("A");
log.info("B");
log.info("C");
```

A. Only A is logged.

B. Only C is logged.

C. All three messages are eligible for logging.

D. Duplicate logger exception occurs.

(Answer: C)

**Explanation:** A logger can generate multiple log messages during execution.

### Q30. Which code correctly checks whether DEBUG logging is enabled before generating an expensive message?

A.

```java
if (log.isDebugEnabled()) {
    log.debug("Detailed information");
}
```

B.

```java
if (log.debug()) {}
```

C.

```java
if (log.isEnabled()) {}
```

D.

```java
if (log.debugEnabled()) {}
```

(Answer: A)

**Explanation:** `isDebugEnabled()` checks whether DEBUG messages are currently enabled.

---

## Section B - log4j.properties configuration (Q31-Q40)

### Q31. Consider this configuration.

```properties
log4j.rootLogger=INFO, console

log4j.appender.console=org.apache.log4j.ConsoleAppender
```

What is the role of `console` in the root logger declaration?

A. Logger class name.

B. Appender reference name.

C. Log level.

D. Java package name.

(Answer: B)

**Explanation:** `console` identifies the appender configured using `log4j.appender.console`.

### Q32. Identify the correct FileAppender configuration.

A.

```properties
log4j.rootLogger=INFO, file

log4j.appender.file=org.apache.log4j.FileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.Append=true
```

B.

```properties
log4j.file=INFO
```

C.

```properties
log4j.appender=FileAppender
```

D.

```properties
log4j.rootLogger=file, INFO
```

(Answer: A)

**Explanation:** The appender is assigned a class, file destination and append behaviour.

### Q33. What happens with this configuration?

```properties
log4j.rootLogger=DEBUG, file

log4j.appender.file=org.apache.log4j.FileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.Append=false
```

A. Existing file content is retained and new messages are added.

B. Existing file content is overwritten when the appender opens the file.

C. No file is created.

D. Logs are displayed only in the console.

(Answer: B)

**Explanation:** Append=false causes the existing log file to be overwritten when opened.

### Q34. Predict the result.

```properties
log4j.rootLogger=ERROR, console

log4j.appender.console=org.apache.log4j.ConsoleAppender
```

Java:

```java
log.debug("A");
log.info("B");
log.error("C");
```

A. A, B, C

B. A, B

C. C only

D. B, C

(Answer: C)

**Explanation:** The root logger level is ERROR, so DEBUG and INFO are filtered.

### Q35. What is the purpose of this property?

```properties
log4j.appender.file.Append=true
```

A. Overwrites existing logs.

B. Adds new log messages to the existing file.

C. Deletes the log file.

D. Creates a new logger.

(Answer: B)

### Q36. Identify the mistake.

```properties
log4j.rootLogger=INFO, file

log4j.appender.file=org.apache.log4j.FileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.Append=true
```

Assume the file appender is being configured without a layout property.

A. Logger level is invalid.

B. Appender class is invalid.

C. Traditional Log4j 1.x FileAppender configuration normally also needs a layout configuration to operate correctly.

D. Append=true is invalid.

(Answer: C)

**Explanation:** Although this quiz does not test Layout concepts, practical Log4j 1.x appender configuration needs the appropriate layout setup. The logging destination and level configuration shown are otherwise valid.

### Q37. Consider:

```properties
log4j.rootLogger=INFO, console, file
```

What does this configuration mean?

A. Logger has two logging levels.

B. Root logger is configured to use two appenders.

C. Two root loggers are created.

D. Only file logging is enabled.

(Answer: B)

**Explanation:** Both named appenders are attached to the root logger.

### Q38. What happens?

```properties
log4j.rootLogger=INFO, file

log4j.appender.file=org.apache.log4j.FileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.Append=true
```

Java:

```java
log.debug("A");
log.info("B");
log.error("C");
```

A. All three messages are written.

B. Only A is written.

C. B and C are written.

D. Only C is written.

(Answer: C)

**Explanation:** INFO and ERROR meet the root logger's INFO threshold.

### Q39. What is the purpose of this configuration?

```properties
log4j.logger.tests.LoginTest=DEBUG
```

A. Creates a named logger configuration for tests.LoginTest.

B. Creates a new appender.

C. Deletes all root logger configurations.

D. Disables logging for LoginTest.

(Answer: A)

**Explanation:** It configures the logger associated with the specified category at DEBUG level. It inherits appenders from the root hierarchy unless configured otherwise.

### Q40. What happens when this configuration is used?

```properties
log4j.rootLogger=INFO, console

log4j.logger.tests.LoginTest=ERROR
```

For `tests.LoginTest`:

```java
log.info("START");
log.error("FAILED");
```

A. Both messages appear.

B. Only START appears.

C. Only FAILED appears.

D. Neither appears.

(Answer: C)

**Explanation:** The named logger's explicit ERROR level overrides the inherited INFO level.

---

## Section C - ConsoleAppender, FileAppender and RollingFileAppender (Q41-Q50)

### Q41. Identify the correct ConsoleAppender configuration.

A.

```properties
log4j.rootLogger=DEBUG, console

log4j.appender.console=org.apache.log4j.ConsoleAppender
```

B.

```properties
log4j.rootLogger=console, DEBUG
```

C.

```properties
log4j.console=ConsoleAppender
```

D.

```properties
log4j.appender=console
```

(Answer: A)

**Explanation:** The root logger references the console appender, and the appender is configured with its fully qualified class name.

### Q42. Consider:

```properties
log4j.rootLogger=INFO, console, file
```

Java:

```java
log.info("LOGIN STARTED");
```

Assume both appenders are correctly configured. Where is the message written?

A. Only console.

B. Only file.

C. Both console and file.

D. Neither.

(Answer: C)

**Explanation:** Multiple appenders can receive the same eligible logging event.

### Q43. What happens?

```properties
log4j.rootLogger=DEBUG, file

log4j.appender.file=org.apache.log4j.RollingFileAppender
log4j.appender.file.File=logs/application.log
log4j.appender.file.MaxFileSize=1MB
log4j.appender.file.MaxBackupIndex=3
```

A. Maximum three test methods can execute.

B. File rollover is configured around 1 MB, with up to three backup files retained.

C. Three different root loggers are created.

D. The log file is deleted after 1 MB.

(Answer: B)

**Explanation:** RollingFileAppender rolls over when its configured maximum file size is reached and maintains the configured backup count.

### Q44. What does this configuration mean?

```properties
log4j.appender.file.MaxBackupIndex=5
```

A. Five loggers are created.

B. Up to five backup files are retained.

C. Five log levels are enabled.

D. Five appenders are created.

(Answer: B)

### Q45. What happens when MaxBackupIndex is set to zero?

```properties
log4j.appender.file.MaxBackupIndex=0
```

A. Unlimited backup files are created.

B. No backup files are retained during rollover.

C. Five backup files are created.

D. Logging is disabled.

(Answer: B)

**Explanation:** With zero backup index, rollover does not retain numbered backup files.

### Q46. Which appender is suitable when a Selenium automation project generates large log files over time?

A. ConsoleAppender only.

B. RollingFileAppender.

C. WebElementAppender.

D. TestNGAppender.

(Answer: B)

**Explanation:** RollingFileAppender prevents a single log file from growing indefinitely by rolling over based on configured conditions.

### Q47. What is the output destination?

```properties
log4j.rootLogger=ERROR, console, file
```

Java:

```java
log.error("LOGIN FAILED");
```

Assume both appenders are configured correctly.

A. Only console.

B. Only file.

C. Both console and file.

D. Neither.

(Answer: C)

### Q48. Consider:

```properties
log4j.rootLogger=DEBUG, file

log4j.appender.file=org.apache.log4j.FileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.Append=true
```

What happens after running the program multiple times?

A. The old file is always overwritten.

B. New messages are appended to the existing file.

C. A separate file is automatically created for each execution.

D. All messages are deleted.

(Answer: B)

### Q49. What is the primary difference between FileAppender and RollingFileAppender?

A. FileAppender writes to files, while RollingFileAppender additionally supports configured rollover.

B. FileAppender supports only DEBUG.

C. RollingFileAppender writes only to the console.

D. Both are identical.

(Answer: A)

### Q50. Identify the correct configuration for both console and rolling file logging.

A.

```properties
log4j.rootLogger=INFO, console, file

log4j.appender.console=org.apache.log4j.ConsoleAppender

log4j.appender.file=org.apache.log4j.RollingFileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.MaxFileSize=2MB
log4j.appender.file.MaxBackupIndex=4
```

B.

```properties
log4j.rootLogger=console, file
```

C.

```properties
log4j.rootLogger=INFO
log4j.appender=RollingFileAppender
```

D.

```properties
log4j.rootLogger=ERROR, browser
```

(Answer: A)

**Explanation:** It configures two destinations, including a rolling file appender. In a complete traditional Log4j 1.x configuration, the required appender layout settings must also be supplied.

---

## Section D - Advanced tricky configuration and output questions (Q51-Q60)

### Q51. Predict the output.

```java
Logger log = Logger.getLogger(Test.class);

log.setLevel(Level.WARN);

log.info("INFO");
log.warn("WARN");
log.error("ERROR");
```

Assume the root logger has a DEBUG level and a console appender.

A.

```text
INFO
WARN
ERROR
```

B.

```text
WARN
ERROR
```

C.

```text
ERROR
```

D. No output.

(Answer: B)

**Explanation:** The explicit WARN level of the named logger overrides the inherited DEBUG level.

### Q52. What happens?

```properties
log4j.rootLogger=INFO, console

log4j.appender.console=org.apache.log4j.ConsoleAppender
```

```java
Logger log = Logger.getLogger(Test.class);

log.debug("A");
log.info("B");
```

A. A only.

B. B only.

C. Both A and B.

D. Neither.

(Answer: B)

**Explanation:** DEBUG is below INFO, so only the INFO event is eligible.

### Q53. Identify the output.

```java
Logger log = Logger.getLogger(Test.class);

log.error("ERROR MESSAGE");
```

Configuration:

```properties
log4j.rootLogger=INFO, console
log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.Threshold=FATAL
```

A. ERROR MESSAGE appears.

B. ERROR MESSAGE is filtered by the appender.

C. Compilation error.

D. Logger is automatically disabled.

(Answer: B)

**Explanation:** Even though ERROR is allowed by the logger, the appender's FATAL threshold rejects it.

### Q54. What is the output?

```java
Logger log = Logger.getLogger(Test.class);

log.fatal("FATAL");
log.error("ERROR");
```

Configuration:

```properties
log4j.rootLogger=DEBUG, console
log4j.appender.console.Threshold=ERROR
```

A. Both messages.

B. Only ERROR.

C. Only FATAL.

D. Neither.

(Answer: A)

**Explanation:** Both ERROR and FATAL satisfy the appender's ERROR threshold.

### Q55. What happens with this code?

```java
Logger log = Logger.getLogger(Test.class);

log.setLevel(Level.OFF);

log.error("ERROR");
log.fatal("FATAL");
```

A. Both messages appear.

B. Only ERROR appears.

C. Only FATAL appears.

D. Neither message appears.

(Answer: D)

**Explanation:** `Level.OFF` disables logging for this logger.

### Q56. Consider:

```properties
log4j.rootLogger=INFO, console

log4j.logger.tests.LoginTest=DEBUG
```

Java inside LoginTest:

```java
Logger log = Logger.getLogger(LoginTest.class);

log.debug("DEBUG MESSAGE");
log.info("INFO MESSAGE");
```

What is the result?

A. Only INFO MESSAGE.

B. Both messages.

C. Only DEBUG MESSAGE.

D. Neither.

(Answer: B)

**Explanation:** The named logger has an explicit DEBUG level, which is more permissive than the inherited root INFO level.

### Q57. Identify the problem.

```java
Logger log = Logger.getLogger(Test.class);

PropertyConfigurator.configure("config.properties");

log.info("START");
```

Assume the properties file exists and contains valid Log4j configuration.

A. PropertyConfigurator cannot load configuration.

B. The logger is created before configuration, but the configuration can still apply to it.

C. Logger must always be created after configuration.

D. Compilation error.

(Answer: B)

**Explanation:** PropertyConfigurator configures the logging repository, including existing logger instances. Creating the logger before loading configuration is not inherently incorrect.

### Q58. What happens?

```java
Logger log = Logger.getLogger(Test.class);

log.info("START");

BasicConfigurator.configure();

log.info("END");
```

Assume no previous Log4j configuration exists and the default BasicConfigurator setup succeeds.

A. Only START is displayed.

B. Only END is displayed.

C. Both messages are displayed.

D. Compilation error.

(Answer: B)

**Explanation:** BasicConfigurator configures a console appender with a root level of DEBUG. The first message is generated before configuration, so it has no configured appender to receive it. The second is logged after configuration.

### Q59. What is the problem with this configuration?

```properties
log4j.rootLogger=INFO, file

log4j.appender.file=org.apache.log4j.FileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.Append=true
```

Assume the `logs` directory does not exist.

A. Log4j automatically creates all missing parent directories in every case.

B. File creation may fail because the parent directory does not exist.

C. INFO is an invalid logging level.

D. FileAppender cannot create log files.

(Answer: B)

**Explanation:** Create the parent directory before initializing the appender, or ensure the configured path is valid and writable.

### Q60. Consider the following Selenium code.

```java
public class LoginTest {

    static Logger log =
        Logger.getLogger(LoginTest.class);

    @Test
    public void testLogin() {

        log.info("Test Started");

        try {
            log.debug("Opening browser");

            Assert.fail("Login failed");

        } catch (AssertionError e) {

            log.error("Test Failed");

        } finally {

            log.info("Test Finished");
        }
    }
}
```

Configuration:

```properties
log4j.rootLogger=INFO, console
```

What messages are eligible for logging?

A.

```text
Test Started
Opening browser
Test Failed
Test Finished
```

B.

```text
Test Started
Test Failed
Test Finished
```

C.

```text
Opening browser
Test Failed
```

D.

```text
Test Failed
```

(Answer: B)

**Explanation:**

1. `Test Started` is INFO, so it is logged.
2. `Opening browser` is DEBUG, so it is filtered.
3. `Assert.fail()` throws AssertionError, which is caught.
4. `Test Failed` is ERROR, so it is logged.
5. The finally block executes, and `Test Finished` is logged at INFO.

The assertion failure is caught, so TestNG may consider the test successful unless the error is rethrown or the test is explicitly failed.

---

# Quick revision - Important Log4j configuration syntax

## 1. Java logger configuration

```java
import org.apache.log4j.Logger;
import org.apache.log4j.PropertyConfigurator;

public class LoginTest {

    static Logger log = Logger.getLogger(LoginTest.class);

    public static void main(String[] args) {

        PropertyConfigurator.configure("log4j.properties");

        log.debug("Debug message");
        log.info("Test started");
        log.warn("Warning message");
        log.error("Test failed");
        log.fatal("Critical error");
    }
}
```

## 2. ConsoleAppender configuration

```properties
log4j.rootLogger=INFO, console

log4j.appender.console=org.apache.log4j.ConsoleAppender
```

## 3. FileAppender configuration

```properties
log4j.rootLogger=DEBUG, file

log4j.appender.file=org.apache.log4j.FileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.Append=true
```

## 4. RollingFileAppender configuration

```properties
log4j.rootLogger=DEBUG, file

log4j.appender.file=org.apache.log4j.RollingFileAppender
log4j.appender.file.File=logs/test.log
log4j.appender.file.MaxFileSize=1MB
log4j.appender.file.MaxBackupIndex=3
```

## 5. Multiple appenders

```properties
log4j.rootLogger=INFO, console, file
```

## 6. Important configuration properties

| Property | Purpose |
| --- | --- |
| `rootLogger` | Configures root logger |
| `Logger.getLogger()` | Creates/retrieves logger |
| `PropertyConfigurator.configure()` | Loads properties configuration |
| `Append=true` | Preserves existing file content |
| `Append=false` | Overwrites existing file when opened |
| `File` | Specifies log file location |
| `MaxFileSize` | Maximum file size before rollover |
| `MaxBackupIndex` | Number of backup files retained |
| `Threshold` | Minimum severity accepted by an appender |
| `Level.OFF` | Disables logging for the logger |

**Important exam distinction:**

- Logger level decides which messages the logger allows.
- Appender threshold decides which of those messages the particular appender accepts.
- A message must pass both filters to reach that appender.

**Preparation tip:** Practise Q22-Q28, Q32-Q40 and Q51-Q60 particularly well. These test the most common output-prediction traps involving logger levels, appender thresholds and configuration inheritance.

### ChatGPT

# Selenium Reporting + Selenium Grid - 50 Theoretical MCQs

(Infosys assessment preparation) (50 MCQs) (Moderate to Advanced)

**Coverage:**

- Q1-Q25: TestNG Reporting, Reporter class and Extent Reports.
- Q26-Q50: Selenium Grid, Hub, Nodes, parallel execution and architecture.

Each question includes the correct answer and a short explanation.

# Part 1 - TestNG Reporting and Extent Reports (25 MCQs)

### Q1. What is the primary purpose of reporting in Selenium WebDriver?

A. To execute test cases.

B. To generate execution results containing passed, failed and skipped test cases.

C. To locate web elements.

D. To initialize browsers.

(Answer: B)

**Explanation:** Reporting provides a summary and details of test execution results.

### Q2. Which reports are automatically generated by TestNG after execution?

A. index.html and emailable-report.html

B. login.html and home.html

C. extent.html and selenium.html

D. report.xml and browser.html

(Answer: A)

### Q3. What is the purpose of `index.html` in TestNG?

A. Displays only failed test cases.

B. Displays the main test execution summary, including passed, failed and skipped tests.

C. Stores Selenium locators.

D. Stores browser configuration.

(Answer: B)

### Q4. What is the purpose of `emailable-report.html`?

A. It is a report designed to be shared through email.

B. It stores WebDriver objects.

C. It executes test cases.

D. It contains only screenshots.

(Answer: A)

### Q5. Which class is used to add custom log messages to TestNG reports?

A. ExtentReports

B. Reporter

C. WebDriver

D. TestListener

(Answer: B)

### Q6. Which package contains the TestNG Reporter class?

A. `org.openqa.selenium`

B. `org.testng`

C. `org.apache.log4j`

D. `java.util`

(Answer: B)

### Q7. Which method is used to log messages using TestNG Reporter?

A. `Reporter.write()`

B. `Reporter.log()`

C. `Reporter.print()`

D. `Reporter.info()`

(Answer: B)

### Q8. Which statement about Reporter.log() is correct?

A. It creates a browser instance.

B. It adds custom execution messages to TestNG reporting output.

C. It automatically takes screenshots.

D. It replaces the @Test annotation.

(Answer: B)

### Q9. What is Extent Reports?

A. A browser automation framework.

B. An external reporting library used to generate detailed and customizable test reports.

C. A Selenium locator strategy.

D. A database management tool.

(Answer: B)

### Q10. Which class manages the overall Extent Report?

A. ExtentTest

B. ExtentReports

C. ExtentSparkReporter

D. Reporter

(Answer: B)

### Q11. Which class is responsible for generating the HTML report using Spark reporting?

A. ExtentTest

B. ExtentReports

C. ExtentSparkReporter

D. TestNGReporter

(Answer: C)

### Q12. What is the purpose of ExtentTest?

A. Creates individual test entries and records their results and logs.

B. Starts the Selenium Grid.

C. Initializes ChromeDriver.

D. Configures the TestNG suite.

(Answer: A)

### Q13. Which method is commonly used to create an individual test in Extent Reports?

A. `createTest()`

B. `startTestCase()`

C. `newTest()`

D. `addTestCase()`

(Answer: A)

### Q14. Which method is used to generate or write the report after recording test results?

A. `flush()`

B. `closeTest()`

C. `writeTest()`

D. `execute()`

(Answer: A)

**Explanation:** `extent.flush()` writes the accumulated report information to the configured report destination.

### Q15. Which method records a passed test in Extent Reports?

A. `test.pass()`

B. `test.successful()`

C. `test.complete()`

D. `test.execute()`

(Answer: A)

### Q16. Which method records a failed test?

A. `test.error()`

B. `test.fail()`

C. `test.exception()`

D. `test.stop()`

(Answer: B)

### Q17. Which method records a skipped test?

A. `test.skip()`

B. `test.ignore()`

C. `test.disabled()`

D. `test.stop()`

(Answer: A)

### Q18. Which of the following is a feature of Extent Reports?

A. Detailed execution logs.

B. Screenshots in reports.

C. Passed, failed and skipped status.

D. All of the above.

(Answer: D)

### Q19. Which component connects the ExtentReports instance with the Spark reporter?

A. `attachReporter()`

B. `connectReporter()`

C. `addReporter()`

D. `setReporter()`

(Answer: A)

### Q20. What is the purpose of attaching screenshots to Extent Reports?

A. To increase browser execution speed.

B. To provide visual evidence of test execution, particularly failures.

C. To execute failed test cases automatically.

D. To replace TestNG assertions.

(Answer: B)

### Q21. Which of the following is the correct order for basic Extent Report initialization?

A. Create ExtentReports → Create ExtentSparkReporter → Attach reporter → Create tests → Flush.

B. Create tests → Flush → Create ExtentReports.

C. Flush → Attach reporter → Create tests.

D. Create ExtentTest → Execute browser → Delete report.

(Answer: A)

### Q22. What happens if `extent.flush()` is not called after recording test results?

A. The report is always guaranteed to be updated immediately.

B. The latest report information may not be written to the output file.

C. The browser automatically closes.

D. TestNG execution is cancelled.

(Answer: B)

### Q23. Which reporting mechanism is built into TestNG?

A. Extent Reports

B. Reporter class and TestNG's built-in HTML reports.

C. Log4j

D. Selenium Grid

(Answer: B)

### Q24. What is the main difference between TestNG Reporter and Extent Reports?

A. Reporter adds execution messages, while Extent Reports provides richer customizable HTML reporting.

B. Both are browser drivers.

C. Reporter executes tests, while Extent Reports locates elements.

D. Both are identical.

(Answer: A)

### Q25. Which combination is correct?

A. ExtentReports - Overall report management; ExtentSparkReporter - HTML reporting; ExtentTest - Individual test entry.

B. ExtentReports - Browser initialization; ExtentSparkReporter - WebElement; ExtentTest - Grid node.

C. ExtentReports - Test execution; ExtentSparkReporter - Assertions; ExtentTest - Browser.

D. All three perform identical operations.

(Answer: A)

---

# Part 2 - Selenium Grid (25 MCQs)

### Q26. What is Selenium Grid?

A. A reporting framework.

B. A Selenium component used to execute tests across multiple machines, browsers and operating systems.

C. A Java logging framework.

D. A browser plugin.

(Answer: B)

### Q27. What is the primary purpose of Selenium Grid?

A. To reduce regression test execution time through distributed and parallel execution.

B. To generate HTML reports.

C. To store XPath expressions.

D. To replace TestNG.

(Answer: A)

### Q28. What is a Hub in the traditional Selenium Grid architecture?

A. A browser.

B. A central component that receives test requests and coordinates their execution across nodes.

C. A Java class.

D. A reporting tool.

(Answer: B)

### Q29. What is a Node in Selenium Grid?

A. A component that executes tests assigned to it using available browser capabilities.

B. A component that generates TestNG reports.

C. A component that stores HTML locators.

D. A component that manages Java dependencies.

(Answer: A)

### Q30. Which component is responsible for distributing test requests to suitable nodes in the traditional Hub-and-Node architecture?

A. TestNG Reporter

B. Hub

C. ExtentTest

D. ChromeDriver only

(Answer: B)

### Q31. Which of the following is a major benefit of Selenium Grid?

A. Parallel execution.

B. Cross-browser testing.

C. Cross-platform testing.

D. All of the above.

(Answer: D)

### Q32. Suppose a regression suite contains 100 independent test cases and three available Grid nodes. What is the major benefit?

A. Each node must execute all 100 tests.

B. Tests can be distributed across the nodes to execute simultaneously.

C. Only one node can execute tests.

D. TestNG is not required.

(Answer: B)

### Q33. Which of the following represents a valid Grid testing setup?

A. Node 1 - Chrome, Node 2 - Firefox, Node 3 - Edge.

B. Node 1 - HTML, Node 2 - CSS, Node 3 - Java.

C. Node 1 - Logger, Node 2 - Reporter, Node 3 - ExtentReports.

D. Node 1 - XPath, Node 2 - CSS selector, Node 3 - ID.

(Answer: A)

### Q34. What is cross-browser testing?

A. Testing an application using different browsers.

B. Testing different databases.

C. Testing different Java versions only.

D. Testing only one browser multiple times.

(Answer: A)

### Q35. What is cross-platform testing?

A. Testing an application across different operating systems or platforms.

B. Testing only Chrome versions.

C. Testing only HTML elements.

D. Testing only database queries.

(Answer: A)

### Q36. Which Selenium Grid architecture is associated with a central Hub and multiple Nodes?

A. Traditional Hub-and-Node architecture.

B. Page Object Model.

C. Model-View-Controller.

D. Singleton architecture.

(Answer: A)

### Q37. What is the role of a Grid Node?

A. It receives assigned sessions and runs browser instances.

B. It generates email reports.

C. It stores TestNG annotations.

D. It creates Java packages.

(Answer: A)

### Q38. Can multiple nodes have the same browser type?

A. No, each node must have a different browser.

B. Yes, multiple nodes can provide the same browser type or different browser configurations.

C. Only Chrome can be duplicated.

D. Only Firefox can be duplicated.

(Answer: B)

### Q39. What happens if all suitable nodes are busy?

A. The request may wait in the queue until a suitable slot becomes available or the configured queue limit is reached.

B. Selenium automatically creates unlimited nodes.

C. The test is always marked passed.

D. TestNG is automatically uninstalled.

(Answer: A)

### Q40. What is the purpose of parallel execution in Selenium Grid?

A. Execute independent tests simultaneously across available execution environments.

B. Execute one test multiple times sequentially.

C. Generate screenshots.

D. Eliminate WebDriver.

(Answer: A)

### Q41. Which WebDriver implementation is commonly used to execute tests remotely on Selenium Grid?

A. ChromeDriver

B. RemoteWebDriver

C. HtmlUnitDriver only

D. EventFiringWebDriver only

(Answer: B)

**Explanation:** RemoteWebDriver communicates with a remote Selenium Grid endpoint to create and control browser sessions.

### Q42. What information is generally provided when creating a remote browser session?

A. Grid URL and browser capabilities/options.

B. Only the username.

C. Only the HTML page.

D. Only the TestNG report path.

(Answer: A)

### Q43. Which class is used to specify Chrome browser capabilities in a remote Selenium execution?

A. ChromeOptions

B. ExtentReports

C. Reporter

D. Logger

(Answer: A)

### Q44. Which statement about Selenium Grid is correct?

A. It eliminates the need for Selenium WebDriver.

B. It enables remote browser execution across different machines.

C. It only supports local Chrome execution.

D. It is only used for report generation.

(Answer: B)

### Q45. What is a browser slot in Selenium Grid?

A. An available execution capacity for a browser session on a node.

B. A position in the HTML DOM.

C. A TestNG annotation.

D. A screenshot location.

(Answer: A)

### Q46. What is the purpose of browser capabilities in Selenium Grid?

A. To describe the required browser and execution environment for a session.

B. To create HTML reports.

C. To generate Java packages.

D. To store test case results.

(Answer: A)

### Q47. Which of the following is a potential advantage of distributing tests across multiple machines?

A. Reduced total execution time when tests can run independently and resources are sufficient.

B. Guaranteed elimination of all test failures.

C. Guaranteed elimination of synchronization issues.

D. Elimination of browser drivers.

(Answer: A)

### Q48. What happens if a Grid node does not have the browser capability required by a test request?

A. The request cannot be assigned to that node.

B. The node automatically converts Chrome into Firefox.

C. The test is marked passed.

D. The node executes the test without a browser.

(Answer: A)

### Q49. Which statement correctly describes Selenium Grid 4?

A. It only supports the old standalone Hub architecture.

B. It introduced a modular architecture with components such as Router, Distributor, Session Map, New Session Queue and Nodes.

C. It removed remote browser execution.

D. It is only a reporting framework.

(Answer: B)

**Explanation:** Grid 4 has a more modular architecture. Its standalone mode can run the components together, while distributed mode allows them to be deployed separately.

### Q50. Which statement best describes the relationship between TestNG and Selenium Grid?

A. TestNG manages test execution and can provide parallel scheduling, while Selenium Grid provides remote browser infrastructure for distributed execution.

B. Selenium Grid replaces TestNG completely.

C. TestNG is a Grid Node.

D. Both are reporting libraries.

(Answer: A)

---

## Important last-minute revision table

| Concept | Remember |
| --- | --- |
| `index.html` | Main TestNG report |
| `emailable-report.html` | Shareable HTML report |
| `Reporter.log()` | Custom TestNG execution messages |
| `ExtentReports` | Manages overall report |
| `ExtentSparkReporter` | Generates Spark HTML report |
| `ExtentTest` | Individual test entry |
| `extent.flush()` | Writes report information |
| `test.pass()` | Passed status |
| `test.fail()` | Failed status |
| `test.skip()` | Skipped status |
| Selenium Grid | Distributed and parallel execution |
| Hub | Coordinates test requests in traditional architecture |
| Node | Executes browser sessions |
| RemoteWebDriver | Connects to remote Grid |
| ChromeOptions | Chrome browser configuration |
| Browser slot | Capacity for a browser session |
| Grid 4 | Modular Grid architecture |

**Exam traps to prioritise:**

1. `Reporter.log()` vs Log4j logger methods.
2. `ExtentReports` vs `ExtentSparkReporter` vs `ExtentTest`.
3. `flush()` vs `createTest()`.
4. Hub vs Node responsibilities.
5. `WebDriver` vs `RemoteWebDriver`.
6. Parallel execution vs cross-browser testing.
7. Traditional Hub-and-Node architecture vs Selenium Grid 4 architecture.

# java MCQs

### ChatGPT

# Java ArrayList - 25 MCQs (Generic List)

**Topic:** `List arr = new ArrayList();`

These questions cover declaration, initialization, methods, insertion, retrieval, traversal, modification, deletion, searching, duplicates, null values, indexes, exceptions, and edge cases.

**Level:** Moderate to Advanced | Java Collections Framework

---

## Section 1: Declaration and Initialization

**Q1. What happens when the following code executes?**

```java
List arr = new ArrayList();
arr.add(10);
arr.add("Java");
arr.add(20.5);

System.out.println(arr);
```

A) Compilation error

B) `[10, Java, 20.5]`

C) `[10, 20, 20.5]`

D) Runtime exception

**Answer: B) `[10, Java, 20.5]`**

Explanation: Raw `List` allows heterogeneous objects because it does not specify a generic type.

---

**Q2. What is the initial size of an ArrayList?**

```java
List arr = new ArrayList();
System.out.println(arr.size());
```

A) 10

B) 1

C) 0

D) Compilation error

**Answer: C) 0**

Explanation: The default capacity and initial size are different concepts. Size is initially zero.

---

**Q3. What will happen?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

System.out.println(arr.get(3));
```

A) 30

B) null

C) IndexOutOfBoundsException

D) Compilation error

**Answer: C) IndexOutOfBoundsException**

Explanation: Valid indexes are `0`, `1`, and `2`. ArrayList does not return null for an invalid index.

---

**Q4. Which statement correctly inserts an element at index 1?**

```java
List arr = new ArrayList();
arr.add(10);
arr.add(30);
```

A) `arr.add(1, 20);`

B) `arr.set(1, 20);`

C) `arr.insert(1, 20);`

D) `arr.addElement(1, 20);`

**Answer: A) `arr.add(1, 20);`**

Explanation: The indexed `add()` method inserts an element and shifts existing elements to the right.

---

## Section 2: Adding and Inserting Elements

**Q5. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(1, 15);

System.out.println(arr);
```

A) `[10, 20, 15]`

B) `[10, 15, 20]`

C) `[15, 10, 20]`

D) `[10, 20, 1, 15]`

**Answer: B) `[10, 15, 20]`**

Explanation: `add(index, element)` inserts at the specified position.

---

**Q6. What happens when adding an element at an index greater than the current size?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);

arr.add(5, 50);
```

A) Element is added at the end.

B) Null values are inserted automatically.

C) IndexOutOfBoundsException

D) Compilation error

**Answer: C) IndexOutOfBoundsException**

Explanation: For indexed insertion, the index must be between `0` and `size()` inclusive.

---

**Q7. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);

arr.add(1, 10);

System.out.println(arr);
```

A) `[10, 20, 10]`

B) `[10, 10, 20]`

C) `[20, 10, 10]`

D) Compilation error

**Answer: B) `[10, 10, 20]`**

Explanation: ArrayList allows duplicate elements.

---

**Q8. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(null);
arr.add(20);
arr.add(null);

System.out.println(arr);
```

A) `[10, 20]`

B) `[10, null, 20, null]`

C) NullPointerException

D) Compilation error

**Answer: B) `[10, null, 20, null]`**

Explanation: ArrayList permits multiple null values.

---

**Q9. What does `addAll()` do?**

```java
List arr1 = new ArrayList();
arr1.add(10);
arr1.add(20);

List arr2 = new ArrayList();
arr2.add(30);
arr2.add(40);

arr1.addAll(arr2);

System.out.println(arr1);
```

A) `[10, 20]`

B) `[30, 40]`

C) `[10, 20, 30, 40]`

D) `[10, 30, 20, 40]`

**Answer: C) `[10, 20, 30, 40]`**

Explanation: `addAll()` appends all elements from the specified collection.

---

## Section 3: Retrieval and Searching

**Q10. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);
arr.add(20);

System.out.println(arr.indexOf(20));
```

A) 1

B) 3

C) 2

D) -1

**Answer: A) 1**

Explanation: `indexOf()` returns the first occurrence of the specified element.

---

**Q11. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);
arr.add(20);

System.out.println(arr.lastIndexOf(20));
```

A) 1

B) 2

C) 3

D) -1

**Answer: C) 3**

Explanation: `lastIndexOf()` returns the last occurrence.

---

**Q12. What does `contains()` return?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);

System.out.println(arr.contains(30));
```

A) 30

B) null

C) false

D) Compilation error

**Answer: C) false**

Explanation: `contains()` checks whether an element exists using equality comparison.

---

**Q13. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);

System.out.println(arr.contains("10"));
```

A) true

B) false

C) 10

D) ClassCastException

**Answer: B) false**

Explanation: Integer `10` and String `"10"` are different objects and are not equal.

---

## Section 4: Modification Methods

**Q14. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.set(1, 50);

System.out.println(arr);
```

A) `[10, 20, 30, 50]`

B) `[10, 50, 30]`

C) `[50, 10, 20, 30]`

D) `[10, 20, 50]`

**Answer: B) `[10, 50, 30]`**

Explanation: `set()` replaces the existing element without changing the list size.

---

**Q15. What is the difference between `add()` and `set()`?**

A) Both insert elements.

B) `add()` replaces elements, `set()` inserts elements.

C) `add()` inserts elements, `set()` replaces elements.

D) Both delete elements.

**Answer: C) `add()` inserts elements, `set()` replaces elements.**

Explanation:

- `add(index, element)` shifts existing elements.
- `set(index, element)` replaces the element at that position.

---

**Q16. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.set(3, 40);

System.out.println(arr);
```

A) `[10, 20, 30, 40]`

B) `[10, 20, 40]`

C) IndexOutOfBoundsException

D) `[10, 20, 30]`

**Answer: C) IndexOutOfBoundsException**

Explanation: `set()` requires an existing valid index. Unlike `add(index, element)`, it cannot insert at `size()`.

---

## Section 5: Removal Methods and Edge Cases

**Q17. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.remove(1);

System.out.println(arr);
```

A) `[10, 30]`

B) `[20, 30]`

C) `[10, 20]`

D) `[10, 20, 30]`

**Answer: A) `[10, 30]`**

Explanation: `remove(int index)` removes the element at the specified index.

---

**Q18. What happens in this code?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.remove(Integer.valueOf(20));

System.out.println(arr);
```

A) `[10, 30]`

B) `[20, 30]`

C) `[10, 20]`

D) Compilation error

**Answer: A) `[10, 30]`**

Explanation: `remove(Object)` removes the first matching object. `Integer.valueOf(20)` ensures the object-based overload is called.

---

**Q19. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.remove(20);
```

A) Removes element 20.

B) Removes element at index 20.

C) IndexOutOfBoundsException

D) Compilation error

**Answer: C) IndexOutOfBoundsException**

Explanation: Since `20` is an integer literal, Java selects `remove(int index)`, not `remove(Object o)`. Index 20 does not exist.

This is a very important ArrayList interview and exam edge case.

---

**Q20. What happens?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.removeAll(arr);

System.out.println(arr);
```

A) `[10, 20, 30]`

B) `[10]`

C) `[]`

D) Runtime exception

**Answer: C) `[]`**

Explanation: `removeAll()` removes all elements that are present in the specified collection. Passing the same list removes all its elements.

---

**Q21. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);
arr.add(40);

arr.retainAll(Arrays.asList(20, 40, 50));

System.out.println(arr);
```

A) `[10, 30]`

B) `[20, 40]`

C) `[20, 40, 50]`

D) `[]`

**Answer: B) `[20, 40]`**

Explanation: `retainAll()` retains only the elements that are also present in the specified collection.

---

## Section 6: Traversal and Iteration

**Q22. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

for(Object obj : arr) {
    System.out.print(obj + " ");
}
```

A) `0 1 2`

B) `10 20 30`

C) Compilation error

D) Runtime exception

**Answer: B) `10 20 30`**

Explanation: Enhanced for loop traverses elements in insertion order.

---

**Q23. What happens when an ArrayList is structurally modified inside an enhanced for loop?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

for(Object obj : arr) {
    if(obj.equals(20)) {
        arr.remove(obj);
    }
}

System.out.println(arr);
```

A) `[10, 30]` always

B) ConcurrentModificationException

C) Compilation error

D) `[10, 20, 30]` always

**Answer: B) ConcurrentModificationException (typically)**

Explanation: ArrayList iterators are fail-fast. Structural modification directly through the list while iterating can cause this exception. The exact point at which it is detected is not guaranteed.

Correct approach:

```java
Iterator itr = arr.iterator();

while(itr.hasNext()) {
    Object obj = itr.next();

    if(obj.equals(20)) {
        itr.remove();
    }
}
```

---

## Section 7: Utility Methods and Advanced Edge Cases

**Q24. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

System.out.println(arr.subList(1, 3));
```

A) `[10, 20]`

B) `[20, 30]`

C) `[20, 30, 10]`

D) IndexOutOfBoundsException

**Answer: B) `[20, 30]`**

Explanation: `subList(fromIndex, toIndex)` uses an inclusive starting index and exclusive ending index.

For `subList(1, 3)`, indexes 1 and 2 are selected.

---

**Q25. What is the output?**

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

System.out.println(arr.isEmpty());

arr.clear();

System.out.println(arr.size());
System.out.println(arr.isEmpty());
```

A)

```text
true
0
true
```

B)

```text
false
0
true
```

C)

```text
false
3
false
```

D) Compilation error

**Answer: B)**

Explanation:

- Initially, the list contains elements, so `isEmpty()` returns false.
- `clear()` removes all elements.
- `size()` returns 0.
- `isEmpty()` returns true.

---

# Quick Revision - ArrayList Methods

| Method | Purpose |
| --- | --- |
| `add(obj)` | Adds element at end |
| `add(index,obj)` | Inserts at specified index |
| `addAll(collection)` | Adds all collection elements |
| `get(index)` | Retrieves element |
| `set(index,obj)` | Replaces element |
| `remove(index)` | Removes by index |
| `remove(obj)` | Removes first matching object |
| `removeAll(collection)` | Removes matching elements |
| `retainAll(collection)` | Retains matching elements |
| `contains(obj)` | Checks element existence |
| `indexOf(obj)` | First matching index |
| `lastIndexOf(obj)` | Last matching index |
| `size()` | Returns number of elements |
| `isEmpty()` | Checks whether list is empty |
| `clear()` | Removes all elements |
| `subList(from,to)` | Returns a backed view of a range |
| `toArray()` | Converts list to array |
| `iterator()` | Forward traversal |
| `listIterator()` | Forward and backward traversal |

## Important exam edge cases

| Situation | Result |
| --- | --- |
| Duplicate elements | Allowed |
| Multiple null values | Allowed |
| Heterogeneous elements in raw List | Allowed |
| `get(size())` | IndexOutOfBoundsException |
| `add(size(), obj)` | Valid |
| `set(size(), obj)` | IndexOutOfBoundsException |
| `remove(1)` | Removes index 1 |
| `remove(Integer.valueOf(1))` | Removes object 1 |
| `indexOf(nonExisting)` | -1 |
| `contains(nonExisting)` | false |
| `clear()` | Size becomes 0 |
| `subList(1,3)` | Index 1 and 2 |

**Exam tip:** Pay special attention to overloaded methods `remove(int index)` vs `remove(Object obj)`, `add()` vs `set()`, and modification during iteration. These are particularly useful edge cases in Java Collections MCQs.

### ChatGPT

# Java ArrayList - 30 Difficult MCQs (Integer & String)

**Focus:** `ArrayList<Integer>` and `ArrayList<String>` with insertion, removal, replacement, element manipulation, traversal, safe modification, and tricky edge cases.

(Advanced level) (30 MCQs)

These questions specifically cover expressions such as:

```java
list.add(2, list.get(0) + list.get(1));
list.set(1, list.get(0) + list.get(2));
list.remove(list.get(1));
list.set(0, list.get(1) * list.get(2));
```

Assume the following imports wherever required:

```java
import java.util.*;
```

## Section 1 - Integer ArrayList: Add, Get, Set and Expressions

**Q1. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

list.add(1, list.get(0) + list.get(2));

System.out.println(list);
```

A) `[10, 20, 30, 40]`

B) `[10, 40, 20, 30]`

C) `[40, 10, 20, 30]`

D) `[10, 50, 20, 30]`

**Answer: B) `[10, 40, 20, 30]`**

Explanation: `list.get(0) + list.get(2)` = 10 + 30 = 40. It is inserted at index 1.

---

**Q2. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(5, 10, 15, 20)
);

list.set(1, list.get(0) + list.get(3));

System.out.println(list);
```

A) `[5, 25, 15, 20]`

B) `[5, 10, 15, 25]`

C) `[25, 10, 15, 20]`

D) `[5, 25, 15, 25]`

**Answer: A) `[5, 25, 15, 20]`**

Explanation: `set()` replaces index 1 with 5 + 20 = 25.

---

**Q3. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(2, 4, 6)
);

list.add(list.get(0) + list.get(1));
list.set(0, list.get(2) * 2);

System.out.println(list);
```

A) `[12, 4, 6, 6]`

B) `[2, 4, 6, 6]`

C) `[12, 4, 6, 10]`

D) `[2, 4, 12, 6]`

**Answer: A) `[12, 4, 6, 6]`**

Explanation:

1. `add(2 + 4)` → `[2, 4, 6, 6]`
2. `set(0, 6 * 2)` → `[12, 4, 6, 6]`

---

**Q4. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40)
);

list.add(2, list.get(1) + list.get(2));

System.out.println(list);
```

A) `[10, 20, 50, 30, 40]`

B) `[10, 20, 50, 40]`

C) `[10, 50, 20, 30, 40]`

D) `[10, 20, 30, 50, 40]`

**Answer: A) `[10, 20, 50, 30, 40]`**

Explanation: The expression is evaluated before insertion. Original index 1 = 20 and index 2 = 30. Their sum is 50.

---

**Q5. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30)
);

list.set(1, list.get(0));
list.set(0, list.get(1) + list.get(2));

System.out.println(list);
```

A) `[40, 10, 30]`

B) `[30, 10, 30]`

C) `[40, 20, 30]`

D) `[10, 10, 30]`

**Answer: A) `[40, 10, 30]`**

Explanation:

- First set: `[10, 10, 30]`
- Second set: index 0 = 10 + 30 = 40.

---

**Q6. What happens?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30)
);

list.add(3, list.get(0) + list.get(1));

System.out.println(list);
```

A) `[10, 20, 30, 30]`

B) IndexOutOfBoundsException

C) `[30, 10, 20, 30]`

D) Compilation error

**Answer: A) `[10, 20, 30, 30]`**

Explanation: `add(index, element)` permits insertion at `index == size()`. The expression evaluates to 30.

---

## Section 2 - Remove: Integer Index vs Integer Object

**Q7. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40)
);

list.remove(2);

System.out.println(list);
```

A) `[10, 20, 40]`

B) `[10, 30, 40]`

C) `[20, 30, 40]`

D) `[10, 20, 30]`

**Answer: A) `[10, 20, 40]`**

Explanation: `remove(2)` selects `remove(int index)` and removes the element at index 2.

---

**Q8. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40)
);

list.remove(Integer.valueOf(20));

System.out.println(list);
```

A) `[10, 30, 40]`

B) `[10, 20, 40]`

C) `[20, 30, 40]`

D) IndexOutOfBoundsException

**Answer: A) `[10, 30, 40]`**

Explanation: `Integer.valueOf(20)` invokes `remove(Object)`, which removes the matching value.

---

**Q9. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 20, 30)
);

list.remove(Integer.valueOf(20));

System.out.println(list);
```

A) `[10, 30]`

B) `[10, 20, 30]`

C) `[10, 20, 20]`

D) `[20, 20, 30]`

**Answer: B) `[10, 20, 30]`**

Explanation: `remove(Object)` removes only the first occurrence.

---

**Q10. What happens?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30)
);

list.remove(list.get(1));

System.out.println(list);
```

A) `[10, 30]`

B) `[20, 30]`

C) IndexOutOfBoundsException

D) `[10, 20]`

**Answer: C) IndexOutOfBoundsException**

Explanation:

- `list.get(1)` returns Integer 20.
- That Integer is unboxed because the selected overload is `remove(int)`.
- It tries to remove index 20.

**Important:** This is different from `list.remove(Integer.valueOf(list.get(1)))`.

---

**Q11. How can you correctly remove the element at index 1 using an Integer ArrayList?**

A) `list.remove(Integer.valueOf(1));`

B) `list.remove(1);`

C) `list.delete(1);`

D) `list.removeObject(1);`

**Answer: B) `list.remove(1);`**

Explanation: `remove(int index)` removes the element at index 1.

---

**Q12. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5)
);

list.remove(Integer.valueOf(list.get(0) + list.get(1)));

System.out.println(list);
```

A) `[1, 2, 3, 4, 5]`

B) `[1, 3, 4, 5]`

C) `[2, 3, 4, 5]`

D) IndexOutOfBoundsException

**Answer: A) `[1, 2, 3, 4, 5]`**

Explanation: 1 + 2 = 3. The list contains Integer 3, so it should be removed!

Correct output: **B) `[1, 2, 4, 5]`**

---

## Section 3 - String ArrayList: Modification and Concatenation

**Q13. What is the output?**

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("Java", "Python", "SQL")
);

list.add(1, list.get(0) + list.get(2));

System.out.println(list);
```

A) `[Java, PythonSQL, Python, SQL]`

B) `[Java, JavaSQL, Python, SQL]`

C) `[JavaSQL, Java, Python, SQL]`

D) `[Java, Python, SQL, JavaSQL]`

**Answer: B) `[Java, JavaSQL, Python, SQL]`**

Explanation: `"Java" + "SQL"` gives `"JavaSQL"`.

---

**Q14. What is the output?**

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("A", "B", "C", "D")
);

list.set(1, list.get(0) + list.get(2));
list.set(3, list.get(1) + list.get(2));

System.out.println(list);
```

A) `[A, AC, C, ACC]`

B) `[A, AC, C, ABC]`

C) `[A, B, C, D]`

D) `[AC, B, C, ACC]`

**Answer: A) `[A, AC, C, ACC]`**

Explanation:

- First set: index 1 = A + C = AC.
- Second set: index 3 = AC + C = ACC.

---

**Q15. What is the output?**

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("Hello", "Java")
);

list.add(list.get(0).substring(0, 2));

System.out.println(list);
```

A) `[Hello, Java, He]`

B) `[Hello, Java, Hello]`

C) `[He, Java]`

D) Compilation error

**Answer: A) `[Hello, Java, He]`**

Explanation: `substring(0, 2)` extracts characters at indexes 0 and 1.

---

**Q16. What is the output?**

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("apple", "banana", "cherry")
);

list.set(0, list.get(1).toUpperCase());
list.remove("banana");

System.out.println(list);
```

A) `[BANANA, cherry]`

B) `[apple, cherry]`

C) `[BANANA, banana, cherry]`

D) `[BANANA, cherry, apple]`

**Answer: A) `[BANANA, cherry]`**

Explanation: First replaces apple with BANANA. Then removes the lowercase `"banana"`.

---

**Q17. What is the output?**

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("A", "B", "A", "C")
);

System.out.println(list.indexOf("A"));
System.out.println(list.lastIndexOf("A"));
```

A)

```text
0
2
```

B)

```text
2
0
```

C)

```text
0
0
```

D)

```text
-1
2
```

**Answer: A)**

Explanation: `indexOf()` returns the first occurrence; `lastIndexOf()` returns the last occurrence.

---

## Section 4 - Safe Modification During Traversal

**Q18. Which is the correct way to remove elements while traversing an ArrayList using an Iterator?**

A)

```java
for(Object obj : list) {
    if(obj.equals("Java"))
        list.remove(obj);
}
```

B)

```java
Iterator<String> itr = list.iterator();

while(itr.hasNext()) {
    if(itr.next().equals("Java")) {
        itr.remove();
    }
}
```

C)

```java
for(int i = 0; i < list.size(); i++) {
    list.remove(i);
}
```

D) All are equally safe.

**Answer: B)**

Explanation: `Iterator.remove()` safely removes the last element returned by `next()`.

---

**Q19. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40, 50)
);

Iterator<Integer> itr = list.iterator();

while(itr.hasNext()) {
    Integer n = itr.next();

    if(n % 20 == 0) {
        itr.remove();
    }
}

System.out.println(list);
```

A) `[10, 30, 50]`

B) `[10, 20, 30, 40, 50]`

C) `[20, 40]`

D) ConcurrentModificationException

**Answer: A) `[10, 30, 50]`**

Explanation: Iterator safely removes 20 and 40 during traversal.

---

**Q20. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5, 6)
);

ListIterator<Integer> itr = list.listIterator();

while(itr.hasNext()) {
    Integer n = itr.next();

    if(n % 2 == 0) {
        itr.set(n * 10);
    }
}

System.out.println(list);
```

A) `[10, 20, 30, 40, 50, 60]`

B) `[1, 20, 3, 40, 5, 60]`

C) `[1, 2, 3, 4, 5, 6]`

D) ConcurrentModificationException

**Answer: B) `[1, 20, 3, 40, 5, 60]`**

Explanation: `ListIterator.set()` replaces the last returned element. It does not structurally modify the list.

---

**Q21. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4)
);

ListIterator<Integer> itr = list.listIterator();

while(itr.hasNext()) {
    Integer n = itr.next();

    if(n == 2) {
        itr.add(25);
    }
}

System.out.println(list);
```

A) `[1, 2, 25, 3, 4]`

B) `[1, 25, 2, 3, 4]`

C) `[1, 2, 3, 4, 25]`

D) ConcurrentModificationException

**Answer: A) `[1, 2, 25, 3, 4]`**

Explanation: `ListIterator.add()` inserts an element immediately before the element that would be returned by the next call to `next()`.

---

**Q22. What happens?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30)
);

ListIterator<Integer> itr = list.listIterator();

itr.next();
itr.next();

itr.remove();
itr.remove();

System.out.println(list);
```

A) `[10, 30]`

B) `[30]`

C) IllegalStateException

D) ConcurrentModificationException

**Answer: C) IllegalStateException**

Explanation: After `remove()`, another `remove()` cannot be called until another `next()` or `previous()` call.

---

**Q23. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40)
);

for(int i = list.size() - 1; i >= 0; i--) {
    if(list.get(i) % 20 == 0) {
        list.remove(i);
    }
}

System.out.println(list);
```

A) `[10, 30]`

B) `[20, 40]`

C) `[10, 20, 30, 40]`

D) ConcurrentModificationException

**Answer: A) `[10, 30]`**

Explanation: Removing elements from the end towards the beginning avoids index shifting problems with unvisited elements.

---

## Section 5 - Advanced Traversal and Modification Edge Cases

**Q24. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5)
);

for(int i = 0; i < list.size(); i++) {
    if(list.get(i) % 2 == 0) {
        list.remove(i);
    }
}

System.out.println(list);
```

A) `[1, 3, 5]`

B) `[1, 3, 4, 5]`

C) `[1, 2, 3, 5]`

D) ConcurrentModificationException

**Answer: B) `[1, 3, 4, 5]`**

Explanation:

- At index 1, 2 is removed.
- 3 shifts to index 1.
- The loop increments to index 2, skipping 3.
- At index 3, 5 is checked.

This is a logical error, not a ConcurrentModificationException.

---

**Q25. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5, 6)
);

for(int i = 0; i < list.size(); i++) {
    if(list.get(i) % 2 == 0) {
        list.remove(i);
        i--;
    }
}

System.out.println(list);
```

A) `[1, 3, 5]`

B) `[1, 2, 3, 4, 5, 6]`

C) `[1, 3, 4, 5]`

D) ConcurrentModificationException

**Answer: A) `[1, 3, 5]`**

Explanation: Decrementing `i` after removal ensures the element shifted into the removed element's position is checked.

---

**Q26. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4)
);

list.replaceAll(n -> n * 2);

System.out.println(list);
```

A) `[1, 2, 3, 4]`

B) `[2, 4, 6, 8]`

C) `[2, 3, 4, 5]`

D) Compilation error

**Answer: B) `[2, 4, 6, 8]`**

Explanation: `replaceAll()` applies the given operator to every element and replaces each existing value.

---

**Q27. What is the output?**

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("java", "python", "sql", "javascript")
);

list.removeIf(s -> s.length() <= 4);

System.out.println(list);
```

A) `[java, python, javascript]`

B) `[python, javascript]`

C) `[sql, javascript]`

D) `[]`

**Answer: B) `[python, javascript]`**

Explanation: `removeIf()` removes every element satisfying the condition. It safely performs bulk removal without manually modifying the list during enhanced for traversal.

---

**Q28. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5)
);

list.removeIf(n -> n % 2 == 0);
list.replaceAll(n -> n * 10);

System.out.println(list);
```

A) `[10, 20, 30, 40, 50]`

B) `[10, 30, 50]`

C) `[1, 3, 5]`

D) `[20, 40]`

**Answer: B) `[10, 30, 50]`**

Explanation:

1. `removeIf()` removes 2 and 4.
2. `replaceAll()` multiplies remaining values by 10.

---

**Q29. What happens?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30)
);

List<Integer> sub = list.subList(0, 2);

list.add(40);

System.out.println(sub);
```

A) `[10, 20]`

B) `[10, 20, 30]`

C) ConcurrentModificationException

D) `[10, 20, 40]`

**Answer: C) ConcurrentModificationException (typically)**

Explanation: `subList()` returns a backed view, not an independent ArrayList. A structural modification to the parent list outside the view invalidates the view.

---

**Q30. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30)
);

Iterator<Integer> itr = list.iterator();

while(itr.hasNext()) {
    Integer n = itr.next();

    if(n == 20) {
        list.set(1, 200);
    }
}

System.out.println(list);
```

A) `[10, 200, 30]`

B) ConcurrentModificationException

C) `[10, 20, 30]`

D) IllegalStateException

**Answer: A) `[10, 200, 30]`**

Explanation: `set()` is a non-structural modification. It does not change the size of the ArrayList or its structural modification count. Therefore, the iterator can continue without a ConcurrentModificationException.

---

# Final Revision - Safe ArrayList Modification

These are the most important patterns to remember for difficult programming MCQs.

## 1. Safe removal approaches

| Approach | Safe? |
| --- | --- |
| `iterator.remove()` | (Yes) |
| `listIterator.remove()` | (Yes) |
| `list.removeIf(condition)` | (Yes) |
| Normal for loop from last index to first | (Yes) |
| Normal for loop with `i--` after removal | (Yes) |
| Enhanced for + `list.remove()` | (Unsafe) |
| Iterator + `list.remove()` | (Unsafe) |

## 2. Safe modification without structural changes

| Operation | Structural modification? |
| --- | --- |
| `list.set(index, value)` | No |
| `list.add(value)` | Yes |
| `list.add(index, value)` | Yes |
| `list.remove(index)` | Yes |
| `list.clear()` | Yes |
| `list.replaceAll()` | No |
| `list.sort()` | No |
| `listIterator.set()` | No |
| `listIterator.add()` | Yes |
| `listIterator.remove()` | Yes |

## 3. Most important tricky expressions

| Expression | Meaning |
| --- | --- |
| `list.add(1, list.get(0) + list.get(1))` | Insert sum at index 1 |
| `list.set(1, list.get(0) * 2)` | Replace index 1 |
| `list.remove(1)` | Remove index 1 |
| `list.remove(Integer.valueOf(1))` | Remove value 1 |
| `list.remove(list.get(1))` | Remove by unboxed index value |
| `list.add(list.get(0))` | Append first element's value |
| `list.set(0, list.get(1))` | Copy second element into first |
| `list.removeIf(n -> n % 2 == 0)` | Remove all even values |

**One critical concept:** ArrayList is fail-fast, not thread-safe. Fail-fast behavior is a best-effort bug-detection mechanism, not a synchronization guarantee. For actual concurrent access, consider `CopyOnWriteArrayList` for read-heavy workloads or external synchronization when appropriate.

### ChatGPT

# Java HashSet - 20 MCQs (Moderate to Advanced)

**Topics covered:** `HashSet<Integer>`, `HashSet<String>`, `add()`, `remove()`, `contains()`, traversal, duplicates, null values, HashSet behavior, modification during iteration, `equals()` and `hashCode()`.

(20 MCQs) (Tricky edge cases)

Assume imports:

```java
import java.util.*;
```

## Section 1 - Add and Duplicate Handling

**Q1. What is the output?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(10);
set.add(30);

System.out.println(set.size());
```

A) 4

B) 3

C) 2

D) Compilation error

**Answer: B) 3**

Explanation: HashSet does not allow duplicate elements. The second 10 is ignored.

---

**Q2. What does `add()` return when an element already exists?**

```java
HashSet<String> set = new HashSet<>();

System.out.println(set.add("Java"));
System.out.println(set.add("Java"));
```

A)

```text
true
true
```

B)

```text
false
false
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

**Answer: C)**

Explanation:

- First insertion returns true.
- Duplicate insertion returns false.

---

**Q3. What is the output?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

set.add(10 + 20);

System.out.println(set.size());
```

A) 3

B) 4

C) 2

D) 1

**Answer: A) 3**

Explanation: `10 + 20` evaluates to 30, which already exists.

---

**Q4. What is the output?**

```java
HashSet<String> set = new HashSet<>();

set.add("Java");
set.add("java");
set.add("JAVA");

System.out.println(set.size());
```

A) 1

B) 2

C) 3

D) 0

**Answer: C) 3**

Explanation: String comparison is case-sensitive. All three strings are different.

---

**Q5. What happens?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(null);
set.add(null);
set.add(10);

System.out.println(set.size());
```

A) 3

B) 2

C) NullPointerException

D) Compilation error

**Answer: B) 2**

Explanation: HashSet allows one null element. Duplicate null insertion is ignored.

---

## Section 2 - Remove and Contains

**Q6. What is the output?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

System.out.println(set.remove(20));
System.out.println(set.remove(20));
```

A)

```text
true
true
```

B)

```text
false
false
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

**Answer: C)**

Explanation: First call removes 20 successfully. Second call cannot find 20.

---

**Q7. What is the output?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

System.out.println(set.contains(40));
System.out.println(set.contains(10));
```

A)

```text
true
true
```

B)

```text
false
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
false
```

**Answer: B)**

Explanation: `contains()` checks whether an element exists.

---

**Q8. What is the output?**

```java
HashSet<String> set = new HashSet<>();

set.add("Apple");
set.add("Banana");
set.add("Cherry");

set.remove("apple");

System.out.println(set.contains("Apple"));
System.out.println(set.size());
```

A)

```text
false
2
```

B)

```text
true
3
```

C)

```text
false
3
```

D)

```text
true
2
```

**Answer: B)**

Explanation: `"apple"` and `"Apple"` are different strings. Removal fails.

---

**Q9. What is the output?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

set.removeAll(Arrays.asList(10, 30, 50));

System.out.println(set);
```

A) Contains 10, 20, 30

B) Contains only 20

C) Contains 10 and 30

D) Empty set

**Answer: B) Contains only 20**

Explanation: `removeAll()` removes all matching elements from the HashSet.

---

**Q10. What is the output?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);
set.add(40);

set.retainAll(Arrays.asList(20, 40, 60));

System.out.println(set.size());
```

A) 4

B) 3

C) 2

D) 1

**Answer: C) 2**

Explanation: Only 20 and 40 are retained.

---

## Section 3 - Traversal and Modification

**Q11. What is true about HashSet traversal?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

for(Integer n : set) {
    System.out.println(n);
}
```

A) Always prints 10, 20, 30.

B) Always prints 30, 20, 10.

C) Prints elements in insertion order.

D) Does not guarantee any particular iteration order.

**Answer: D)**

Explanation: HashSet does not guarantee insertion order or sorted order.

---

**Q12. What happens?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

for(Integer n : set) {
    if(n == 20) {
        set.remove(n);
    }
}
```

A) Always removes 20 safely.

B) ConcurrentModificationException may occur.

C) Compilation error.

D) HashSet automatically skips the element.

**Answer: B) ConcurrentModificationException may occur**

Explanation: Modifying the HashSet directly during enhanced for traversal is unsafe. HashSet's iterator is fail-fast.

---

**Q13. Which is the correct way to remove elements during HashSet traversal?**

A)

```java
for(Integer n : set) {
    set.remove(n);
}
```

B)

```java
Iterator<Integer> itr = set.iterator();

while(itr.hasNext()) {
    Integer n = itr.next();

    if(n % 2 == 0) {
        itr.remove();
    }
}
```

C)

```java
set.removeIf(n -> n % 2 == 0);
```

D) Both B and C.

**Answer: D) Both B and C.**

Explanation: `Iterator.remove()` and `removeIf()` provide safe removal mechanisms.

---

**Q14. What is the output?**

```java
HashSet<Integer> set = new HashSet<>(
    Arrays.asList(1, 2, 3, 4, 5, 6)
);

set.removeIf(n -> n % 2 == 0);

System.out.println(set.size());
```

A) 6

B) 2

C) 3

D) 0

**Answer: C) 3**

Explanation: Even numbers 2, 4, and 6 are removed. Remaining elements are 1, 3, and 5.

---

**Q15. What happens?**

```java
HashSet<Integer> set = new HashSet<>(
    Arrays.asList(10, 20, 30)
);

Iterator<Integer> itr = set.iterator();

itr.next();
itr.remove();

itr.remove();
```

A) Removes two elements.

B) IllegalStateException.

C) ConcurrentModificationException.

D) Compilation error.

**Answer: B) IllegalStateException**

Explanation: An iterator can remove only the element returned by its most recent `next()` call, and only once.

---

## Section 4 - HashSet with Expressions and Edge Cases

**Q16. What is the output?**

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);

set.add(10 + 20);
set.add(20 + 10);

System.out.println(set.size());
```

A) 4

B) 3

C) 2

D) 1

**Answer: B) 3**

Explanation:

- 10
- 20
- 30
- 30 again (duplicate)

Only three unique elements exist.

---

**Q17. What is the output?**

```java
HashSet<String> set = new HashSet<>();

set.add("Java");
set.add("Python");

set.remove("Java" + "Python");

System.out.println(set.size());
```

A) 0

B) 1

C) 2

D) Compilation error

**Answer: C) 2**

Explanation: `"JavaPython"` is not present in the set, so removal does nothing.

---

**Q18. What is the output?**

```java
HashSet<Integer> set1 = new HashSet<>();
HashSet<Integer> set2 = new HashSet<>();

set1.add(10);
set1.add(20);

set2.add(20);
set2.add(10);

System.out.println(set1.equals(set2));
```

A) true

B) false

C) Compilation error

D) Runtime exception

**Answer: A) true**

Explanation: Set equality checks whether both sets contain the same elements, irrespective of order.

---

## Section 5 - Advanced Hashing and Object Equality

**Q19. What is the output?**

```java
HashSet<String> set = new HashSet<>();

String s1 = new String("Java");
String s2 = new String("Java");

set.add(s1);
set.add(s2);

System.out.println(set.size());
```

A) 1

B) 2

C) 0

D) Compilation error

**Answer: A) 1**

Explanation: String overrides `equals()` and `hashCode()`. Both String objects have equal content, so only one is stored.

---

**Q20. What is the output?**

```java
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {

        HashSet<Student> set = new HashSet<>();

        set.add(new Student(101));
        set.add(new Student(101));

        System.out.println(set.size());
    }
}
```

A) 1

B) 2

C) 0

D) Compilation error

**Answer: B) 2**

Explanation: Student has not overridden `equals()` and `hashCode()`. Therefore, the two separate Student objects are treated as different objects under the default Object implementations.

---

# Final Revision - HashSet Methods

| Method | Purpose |
| --- | --- |
| `add(obj)` | Adds unique element |
| `remove(obj)` | Removes specified element |
| `contains(obj)` | Checks element existence |
| `size()` | Returns number of elements |
| `isEmpty()` | Checks whether set is empty |
| `clear()` | Removes all elements |
| `addAll(collection)` | Adds unique elements from collection |
| `removeAll(collection)` | Removes matching elements |
| `retainAll(collection)` | Retains matching elements |
| `iterator()` | Traverses elements |
| `removeIf(condition)` | Removes elements satisfying condition |
| `equals(set)` | Compares set contents |
| `hashCode()` | Returns hash code of set |

## Important HashSet edge cases

| Concept | Important point |
| --- | --- |
| Duplicates | Not allowed |
| Null | One null allowed |
| Insertion order | Not guaranteed |
| Sorting | Not guaranteed |
| `add()` | Returns false for duplicates |
| `remove()` | Returns false if element absent |
| `contains()` | Uses equality and hashing |
| Traversal modification | Use Iterator.remove() |
| Custom objects | Override equals() and hashCode() |
| Mutable object keys | Avoid changing fields involved in hashing while stored |
| Thread safety | HashSet is not synchronized |

**Important interview concept:** HashSet internally uses a HashMap to store elements. Elements are stored as keys in the internal HashMap, with a common dummy value.

For your next practice, the most important advanced topic is **HashSet with custom classes: overriding `equals()` and `hashCode()`, multiple fields, duplicate objects, and mutable fields**.

### ChatGPT

# Java HashMap - 20 MCQs (Moderate to Advanced)

**Topics:** `put()`, `get()`, `remove()`, `replace()`, `putIfAbsent()`, `containsKey()`, `containsValue()`, duplicate keys, null keys, null values, traversal, and edge cases.

(20 MCQs) (Advanced level)

Assume the following import:

```java
import java.util.*;
```

## Section 1 - put() and Duplicate Keys

**Q1. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(1, "Spring");

System.out.println(map.get(1));
System.out.println(map.size());
```

A)

```text
Java
3
```

B)

```text
Spring
2
```

C)

```text
Java
2
```

D)

```text
Spring
3
```

**Answer: B)**

Explanation: HashMap does not allow duplicate keys. Inserting an existing key replaces its previous value.

---

**Q2. What is the output?**

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("A", 10);
map.put("B", 20);
map.put("C", 30);

map.put("B", map.get("A") + map.get("C"));

System.out.println(map.get("B"));
```

A) 20

B) 30

C) 40

D) 60

**Answer: C) 40**

Explanation: `map.get("A") + map.get("C")` = 10 + 30 = 40. The old value of B is replaced.

---

**Q3. What is the output?**

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(1, 10);
map.put(2, 20);

map.put(3, map.get(1) + map.get(2));
map.put(1, map.get(3) * 2);

System.out.println(map);
```

A) `{1=20, 2=20, 3=30}`

B) `{1=60, 2=20, 3=30}`

C) `{1=10, 2=20, 3=30}`

D) `{1=60, 2=20, 3=60}`

**Answer: B) `{1=60, 2=20, 3=30}`**

Explanation:

1. Key 3 receives 10 + 20 = 30.
2. Key 1 receives 30 × 2 = 60.

---

**Q4. What is the output?**

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("Java", 10);
map.put("Python", 20);

System.out.println(map.put("Java", 50));
System.out.println(map.get("Java"));
```

A)

```text
50
50
```

B)

```text
10
50
```

C)

```text
null
50
```

D)

```text
10
10
```

**Answer: B)**

Explanation: `put()` returns the previous value associated with the key. The new value becomes 50.

---

## Section 2 - get() and Retrieval

**Q5. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.get(3));
```

A) 0

B) Empty string

C) null

D) KeyNotFoundException

**Answer: C) null**

Explanation: `get()` returns null when the key is not present.

---

**Q6. What is the output?**

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(1, 100);
map.put(2, null);

System.out.println(map.get(1));
System.out.println(map.get(2));
System.out.println(map.get(3));
```

A)

```text
100
0
null
```

B)

```text
100
null
null
```

C) NullPointerException

D) Compilation error

**Answer: B)**

Explanation: HashMap allows null values. Both an absent key and a key mapped to null return null from `get()`.

---

**Q7. How can you distinguish between an absent key and a key mapped to null?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, null);
```

A) `map.get(1)`

B) `map.containsValue(null)`

C) `map.containsKey(1)`

D) `map.size()`

**Answer: C) `map.containsKey(1)`**

Explanation: `get()` returns null in both cases. `containsKey()` confirms whether the key actually exists.

---

**Q8. What is the output?**

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(1, 10);
map.put(2, 20);

System.out.println(map.getOrDefault(3, 100));
System.out.println(map.getOrDefault(1, 100));
```

A)

```text
100
100
```

B)

```text
null
10
```

C)

```text
100
10
```

D)

```text
10
20
```

**Answer: C)**

Explanation: `getOrDefault()` returns the default value only when the key is absent.

---

## Section 3 - remove() and Edge Cases

**Q9. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.remove(1));
System.out.println(map.size());
```

A)

```text
1
1
```

B)

```text
Java
1
```

C)

```text
null
2
```

D)

```text
Java
2
```

**Answer: B)**

Explanation: `remove(key)` returns the value associated with the removed key.

---

**Q10. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.remove(3));
System.out.println(map.size());
```

A)

```text
null
2
```

B)

```text
false
2
```

C)

```text
3
1
```

D) KeyNotFoundException

**Answer: A)**

Explanation: Removing a nonexistent key returns null and leaves the map unchanged.

---

**Q11. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.remove(1, "Python"));
System.out.println(map.size());
```

A)

```text
true
1
```

B)

```text
false
2
```

C)

```text
null
2
```

D)

```text
false
1
```

**Answer: B)**

Explanation: `remove(key, value)` removes the mapping only if both key and value match.

---

## Section 4 - replace() and putIfAbsent()

**Q12. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

map.replace(1, "Spring");

System.out.println(map.get(1));
```

A) Java

B) Spring

C) null

D) Compilation error

**Answer: B) Spring**

Explanation: `replace(key, value)` replaces the value only if the key already exists.

---

**Q13. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");

System.out.println(map.replace(2, "Python"));
System.out.println(map.size());
```

A)

```text
Python
2
```

B)

```text
null
1
```

C)

```text
false
1
```

D) Compilation error

**Answer: B)**

Explanation: `replace()` does not insert a new key. If the key does not exist, it returns null.

---

**Q14. What is the output?**

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(1, 10);
map.put(2, 20);

map.replace(1, 10, 100);

System.out.println(map.get(1));
```

A) 10

B) 20

C) 100

D) null

**Answer: C) 100**

Explanation: `replace(key, oldValue, newValue)` replaces the value only when the existing value matches the specified old value.

---

**Q15. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");

map.putIfAbsent(1, "Spring");
map.putIfAbsent(2, "Python");

System.out.println(map);
```

A) `{1=Spring, 2=Python}`

B) `{1=Java, 2=Python}`

C) `{1=Java}`

D) `{1=Spring}`

**Answer: B)**

Explanation: `putIfAbsent()` does not replace an existing non-null value. It inserts the new mapping for key 2.

---

**Q16. What is the output?**

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, null);

map.putIfAbsent(1, "Java");

System.out.println(map.get(1));
```

A) null

B) Java

C) Compilation error

D) NullPointerException

**Answer: B) Java**

Explanation: `putIfAbsent()` treats a key mapped to null as absent for this operation and inserts the new value.

---

## Section 5 - Advanced HashMap Operations

**Q17. What is the output?**

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("A", 10);
map.put("B", 20);

map.compute("A", (k, v) -> v + 50);

System.out.println(map.get("A"));
```

A) 10

B) 50

C) 60

D) null

**Answer: C) 60**

Explanation: `compute()` calculates a new value using the key and current value.

---

**Q18. What is the output?**

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("A", 10);
map.put("B", 20);

map.computeIfPresent("A", (k, v) -> v * 2);

System.out.println(map.get("A"));
```

A) 10

B) 20

C) 30

D) null

**Answer: B) 20**

Explanation: `computeIfPresent()` executes the function when the key is mapped to a non-null value.

---

**Q19. What happens?**

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(1, 10);
map.put(2, 20);
map.put(3, 30);

for(Integer key : map.keySet()) {
    if(key == 2) {
        map.remove(key);
    }
}
```

A) Removes key 2 safely.

B) ConcurrentModificationException may occur.

C) Compilation error.

D) HashMap automatically skips key 2.

**Answer: B) ConcurrentModificationException may occur**

Explanation: Removing entries directly from the map while iterating over its key set is unsafe.

Safe approach:

```java
Iterator<Integer> itr = map.keySet().iterator();

while(itr.hasNext()) {
    Integer key = itr.next();

    if(key == 2) {
        itr.remove();
    }
}
```

---

**Q20. What is the output?**

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("A", 10);
map.put("B", 20);
map.put("C", 30);

map.merge("A", 5, (oldValue, newValue) ->
    oldValue + newValue
);

map.merge("D", 40, (oldValue, newValue) ->
    oldValue + newValue
);

System.out.println(map.get("A"));
System.out.println(map.get("D"));
```

A)

```text
10
40
```

B)

```text
15
40
```

C)

```text
15
null
```

D)

```text
5
40
```

**Answer: B)**

Explanation:

- Key A exists: 10 + 5 = 15.
- Key D does not exist: inserts 40 directly.

---

# Final Revision - HashMap Methods

| Method | Purpose |
| --- | --- |
| `put(key,value)` | Inserts or updates mapping |
| `get(key)` | Retrieves value |
| `remove(key)` | Removes mapping by key |
| `remove(key,value)` | Removes if both match |
| `replace(key,value)` | Replaces existing value |
| `replace(key,old,new)` | Conditional replacement |
| `putIfAbsent(key,value)` | Inserts if absent or mapped to null |
| `getOrDefault(key,default)` | Returns default if key absent |
| `containsKey(key)` | Checks key |
| `containsValue(value)` | Checks value |
| `compute(key,function)` | Computes mapping |
| `computeIfAbsent(key,function)` | Computes if absent or mapped to null |
| `computeIfPresent(key,function)` | Computes if mapped to non-null |
| `merge(key,value,function)` | Merges existing mapping |
| `keySet()` | Returns keys |
| `values()` | Returns values |
| `entrySet()` | Returns key-value pairs |
| `clear()` | Removes all mappings |

## Important HashMap edge cases

| Situation | Result |
| --- | --- |
| Duplicate key | Old value replaced |
| Duplicate values | Allowed |
| Null key | One allowed |
| Null values | Multiple allowed |
| Missing key using get() | null |
| Missing key using remove() | null |
| Missing key using replace() | No insertion |
| `put()` existing key | Returns previous value |
| `remove(key,value)` wrong value | Returns false |
| `replace(key,old,new)` wrong old value | Returns false |
| `putIfAbsent()` existing non-null key | No replacement |
| `putIfAbsent()` null-valued key | Inserts new value |
| Iteration order | Not guaranteed |

**Exam tip:** Concentrate on the differences between `put()`, `putIfAbsent()`, `replace()`, `compute()`, and `merge()`. Also practise questions where the return value of a method is printed, because HashMap methods often return something different from the updated map value.

### ChatGPT

# Java Comparable and Comparator - 30 MCQs

**Level:** Moderate to Advanced
**Topics:** Sorting custom objects based on ID, Name, Salary; ascending and descending order; `Comparable`, `Comparator`, `compareTo()`, `compare()`, lambda expressions, anonymous classes, and multiple-field sorting.

All questions focus on predicting the output after sorting.

## Section 1 - Comparable (Natural Ordering)

For Q1-Q5, consider this class:

```java
class Employee implements Comparable<Employee> {
    int id;
    String name;
    double salary;

    Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public int compareTo(Employee e) {
        return this.id - e.id;
    }

    public String toString() {
        return id + " " + name + " " + salary;
    }
}
```

**Q1. What is the output?**

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(103, "Arun", 50000));
list.add(new Employee(101, "Bala", 40000));
list.add(new Employee(102, "Kumar", 60000));

Collections.sort(list);

for(Employee e : list)
    System.out.println(e.id);
```

A) 103 102 101

B) 101 102 103

C) 102 101 103

D) Original insertion order

**Answer: B) 101 102 103**

Explanation: `compareTo()` compares IDs in ascending order.

---

**Q2. What is the output if `compareTo()` is changed to this?**

```java
public int compareTo(Employee e) {
    return e.id - this.id;
}
```

A) 101 102 103

B) 102 103 101

C) 103 102 101

D) Compilation error

**Answer: C) 103 102 101**

Explanation: Reversing the subtraction produces descending ID order.

---

**Q3. What happens if the following is used?**

```java
public int compareTo(Employee e) {
    return this.name.compareTo(e.name);
}
```

A) Employees sorted by ID ascending.

B) Employees sorted by salary ascending.

C) Employees sorted by name alphabetically.

D) Compilation error.

**Answer: C) Employees sorted by name alphabetically.**

Explanation: String's `compareTo()` performs lexicographical comparison.

---

**Q4. What is the output?**

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(103, "Arun", 50000));
list.add(new Employee(101, "Bala", 40000));
list.add(new Employee(102, "Kumar", 60000));

Collections.sort(list);

System.out.println(list.get(0).name);
System.out.println(list.get(2).salary);
```

A)

```text
Bala
50000.0
```

B)

```text
Arun
60000.0
```

C)

```text
Kumar
40000.0
```

D)

```text
Bala
60000.0
```

**Answer: D)**

Explanation: After ID ascending sorting, order is 101, 102, 103. First name is Bala and last salary is 50000.0.

---

**Q5. Which statement is correct?**

A) Comparable is implemented by a separate sorting class.

B) Comparable is implemented inside the class whose objects need natural ordering.

C) Comparable supports only descending order.

D) Comparable cannot sort custom objects.

**Answer: B)**

Explanation: Comparable defines the natural ordering inside the class using `compareTo()`.

## Section 2 - Comparator (Sorting by ID, Name and Salary)

For Q6-Q10, assume:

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
}
```

**Q6. What is the output?**

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(103, "Arun", 50000));
list.add(new Employee(101, "Bala", 40000));
list.add(new Employee(102, "Kumar", 60000));

Comparator<Employee> c = (e1, e2) ->
    e1.id - e2.id;

list.sort(c);

for(Employee e : list)
    System.out.print(e.id + " ");
```

A) 103 102 101

B) 101 102 103

C) 102 101 103

D) 103 101 102

**Answer: B) 101 102 103**

Explanation: Comparator compares the first employee's ID with the second employee's ID.

---

**Q7. What is the output?**

```java
Comparator<Employee> c = (e1, e2) ->
    e2.id - e1.id;

list.sort(c);
```

A) ID ascending

B) ID descending

C) Salary ascending

D) Name ascending

**Answer: B) ID descending**

Explanation: Reversing the comparison produces descending order.

---

**Q8. What is the output?**

```java
Comparator<Employee> c = (e1, e2) ->
    e1.name.compareTo(e2.name);

list.sort(c);
```

Assume names are:

```text
Arun
Bala
Kumar
```

A) Kumar, Bala, Arun

B) Arun, Bala, Kumar

C) Bala, Arun, Kumar

D) Original insertion order

**Answer: B) Arun, Bala, Kumar**

Explanation: `String.compareTo()` sorts alphabetically in ascending lexicographical order.

---

**Q9. What is the output?**

```java
Comparator<Employee> c = (e1, e2) ->
    Double.compare(e1.salary, e2.salary);

list.sort(c);

for(Employee e : list)
    System.out.print(e.salary + " ");
```

Assume salaries are 50000, 40000 and 60000.

A) 60000 50000 40000

B) 40000 50000 60000

C) 50000 40000 60000

D) 40000 60000 50000

**Answer: B) 40000 50000 60000**

Explanation: `Double.compare()` compares double values in ascending order.

---

**Q10. What is the output?**

```java
Comparator<Employee> c = (e1, e2) ->
    Double.compare(e2.salary, e1.salary);

list.sort(c);

for(Employee e : list)
    System.out.print(e.salary + " ");
```

A) 40000 50000 60000

B) 50000 60000 40000

C) 60000 50000 40000

D) 40000 60000 50000

**Answer: C) 60000 50000 40000**

Explanation: Second salary is compared against first salary, producing descending order.

---

## Section 3 - Comparator as a Separate Class

**Q11. What is the output?**

```java
class IdComparator implements Comparator<Employee> {

    public int compare(Employee e1, Employee e2) {
        return e1.id - e2.id;
    }
}
```

Usage:

```java
Collections.sort(list, new IdComparator());
```

A) ID descending

B) ID ascending

C) Name ascending

D) Salary ascending

**Answer: B) ID ascending**

Explanation: The comparator implementation compares employee IDs in ascending order.

---

**Q12. What is the output?**

```java
class SalaryComparator implements Comparator<Employee> {

    public int compare(Employee e1, Employee e2) {
        return Double.compare(e2.salary, e1.salary);
    }
}
```

Usage:

```java
Collections.sort(list, new SalaryComparator());
```

A) Salary ascending

B) Salary descending

C) ID descending

D) Name descending

**Answer: B) Salary descending**

Explanation: The comparator reverses the salary comparison.

---

**Q13. Which statement correctly sorts employees by name using a separate comparator class?**

A)

```java
Collections.sort(list);
```

B)

```java
Collections.sort(list, new NameComparator());
```

C)

```java
list.compareTo(new NameComparator());
```

D)

```java
list.sort(new Employee());
```

**Answer: B)**

Explanation: `Collections.sort(list, comparator)` accepts a Comparator implementation.

---

**Q14. What is the output?**

```java
Comparator<Employee> c =
    Comparator.comparingInt(e -> e.id);

list.sort(c.reversed());

for(Employee e : list)
    System.out.print(e.id + " ");
```

Assume IDs are 103, 101, 102.

A) 101 102 103

B) 103 102 101

C) 102 101 103

D) 103 101 102

**Answer: B) 103 102 101**

Explanation:

- `comparingInt()` sorts ascending.
- `reversed()` reverses the comparator.

---

**Q15. What is the output?**

```java
Comparator<Employee> c =
    Comparator.comparing(e -> e.name);

list.sort(c.reversed());

for(Employee e : list)
    System.out.print(e.name + " ");
```

Assume names are Arun, Bala, Kumar.

A) Arun Bala Kumar

B) Kumar Bala Arun

C) Bala Kumar Arun

D) Arun Kumar Bala

**Answer: B) Kumar Bala Arun**

Explanation: Names are sorted in reverse alphabetical order.

---

## Section 4 - Multiple-Field Sorting

**Q16. What is the output?**

Consider:

| ID | Name | Salary |
| --- | --- | --- |
| 103 | Arun | 50000 |
| 101 | Bala | 40000 |
| 102 | Kumar | 40000 |
| 104 | Deepak | 60000 |

Code:

```java
Comparator<Employee> c =
    Comparator.comparingDouble(e -> e.salary);

list.sort(c);
```

Which is the correct salary ordering?

A) 60000, 50000, 40000, 40000

B) 40000, 40000, 50000, 60000

C) 50000, 40000, 40000, 60000

D) 40000, 50000, 60000, 40000

**Answer: B)**

Explanation: Salary is sorted in ascending order. Employees having equal salaries retain their relative insertion order because Java's list sorting is stable.

---

**Q17. What is the output?**

Using the same employee data:

```java
Comparator<Employee> c =
    Comparator.comparingDouble((Employee e) -> e.salary)
              .thenComparingInt(e -> e.id);

list.sort(c);

for(Employee e : list)
    System.out.print(e.id + " ");
```

A) 103 101 102 104

B) 101 102 103 104

C) 102 101 103 104

D) 104 103 101 102

**Answer: B) 101 102 103 104**

Explanation:

1. Primary sorting: Salary ascending.
2. Secondary sorting: ID ascending when salaries are equal.

---

**Q18. What is the output?**

```java
Comparator<Employee> c =
    Comparator.comparingDouble((Employee e) -> e.salary)
              .thenComparing(e -> e.name);

list.sort(c);
```

Assume:

| ID | Name | Salary |
| --- | --- | --- |
| 1 | Kumar | 40000 |
| 2 | Arun | 40000 |
| 3 | Bala | 50000 |

A) Kumar, Arun, Bala

B) Arun, Kumar, Bala

C) Bala, Arun, Kumar

D) Kumar, Bala, Arun

**Answer: B) Arun, Kumar, Bala**

Explanation:

- Salary ascending is the primary criterion.
- Name ascending is the secondary criterion for equal salaries.

---

**Q19. What is the output?**

```java
Comparator<Employee> c =
    Comparator.comparingDouble((Employee e) -> e.salary)
              .reversed()
              .thenComparingInt(e -> e.id);

list.sort(c);
```

Assume:

| ID | Salary |
| --- | --- |
| 103 | 50000 |
| 101 | 40000 |
| 102 | 40000 |
| 104 | 60000 |

A) 101 102 103 104

B) 104 103 101 102

C) 104 103 102 101

D) 101 102 104 103

**Answer: B) 104 103 101 102**

Explanation:

- Salary descending.
- ID ascending when salaries are equal.

Important: `thenComparingInt()` is applied after reversing the primary salary comparator.

---

**Q20. What is the output?**

```java
Comparator<Employee> c =
    Comparator.comparingInt((Employee e) -> e.id)
              .reversed()
              .thenComparing(e -> e.name);

list.sort(c);
```

Assume:

| ID | Name |
| --- | --- |
| 102 | Kumar |
| 102 | Arun |
| 101 | Bala |

A) Kumar, Arun, Bala

B) Arun, Kumar, Bala

C) Bala, Arun, Kumar

D) Bala, Kumar, Arun

**Answer: B) Arun, Kumar, Bala**

Explanation:

- ID descending.
- For equal IDs, name ascending.

---

## Section 5 - Tricky Comparable and Comparator Behaviour

**Q21. What happens when the following code executes?**

```java
class Employee implements Comparable<Employee> {

    int id;

    public int compareTo(Employee e) {
        return this.id - e.id;
    }
}
```

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee());
Collections.sort(list);
```

A) Compilation error because Employee does not have a parameterized constructor.

B) Compilation error because Employee does not implement Comparator.

C) Compilation succeeds.

D) Runtime exception because ID is not initialized.

**Answer: C) Compilation succeeds.**

Explanation: The default constructor is available because no constructor was explicitly declared. The single-element list requires no comparisons.

---

**Q22. What happens when this code executes?**

```java
class Employee {
    int id;
}
```

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee());
list.add(new Employee());

Collections.sort(list);
```

A) Sorts by ID automatically.

B) Compilation error.

C) ClassCastException at runtime.

D) NullPointerException.

**Answer: C) ClassCastException**

Explanation: Employee does not implement Comparable, and no Comparator is supplied. When sorting requires a comparison, the runtime cannot compare the objects.

---

**Q23. What is the output?**

```java
class Employee implements Comparable<Employee> {

    int id;

    Employee(int id) {
        this.id = id;
    }

    public int compareTo(Employee e) {
        return this.id - e.id;
    }
}
```

```java
TreeSet<Employee> set = new TreeSet<>();

set.add(new Employee(101));
set.add(new Employee(102));
set.add(new Employee(101));

System.out.println(set.size());
```

A) 3

B) 2

C) 1

D) Compilation error

**Answer: B) 2**

Explanation: TreeSet uses natural ordering. When `compareTo()` returns zero, TreeSet treats the objects as duplicates, even though Employee has not overridden `equals()`.

---

**Q24. What is the output?**

```java
class Employee implements Comparable<Employee> {

    int id;

    Employee(int id) {
        this.id = id;
    }

    public int compareTo(Employee e) {
        return 0;
    }
}
```

```java
TreeSet<Employee> set = new TreeSet<>();

set.add(new Employee(101));
set.add(new Employee(102));
set.add(new Employee(103));

System.out.println(set.size());
```

A) 3

B) 2

C) 1

D) 0

**Answer: C) 1**

Explanation: Every comparison returns zero. TreeSet considers every new employee equivalent to the existing element for sorting and uniqueness.

---

**Q25. What is the output?**

```java
class Employee implements Comparable<Employee> {

    int id;

    Employee(int id) {
        this.id = id;
    }

    public int compareTo(Employee e) {
        return Integer.compare(this.id, e.id);
    }
}
```

```java
Employee e1 = new Employee(101);
Employee e2 = new Employee(102);

System.out.println(e1.compareTo(e2) < 0);
System.out.println(e2.compareTo(e1) > 0);
```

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

Explanation:

- If the current employee ID is smaller, comparison returns a negative number.
- If the current employee ID is larger, comparison returns a positive number.

---

## Section 6 - Advanced Comparator Edge Cases

**Q26. What is the output?**

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("Banana", "apple", "Cherry")
);

Collections.sort(list);

System.out.println(list);
```

A) `[apple, Banana, Cherry]`

B) `[Banana, Cherry, apple]`

C) `[Cherry, Banana, apple]`

D) `[apple, Cherry, Banana]`

**Answer: B) `[Banana, Cherry, apple]`**

Explanation: String natural ordering is case-sensitive. Uppercase letters sort before lowercase letters in Unicode ordering.

---

**Q27. What is the output?**

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(50, 10, 40, 20, 30)
);

list.sort((a, b) -> b - a);

System.out.println(list);
```

A) `[10, 20, 30, 40, 50]`

B) `[50, 40, 30, 20, 10]`

C) `[20, 10, 30, 40, 50]`

D) Original insertion order

**Answer: B) `[50, 40, 30, 20, 10]`**

Explanation: Comparing `b - a` sorts in descending order.

---

**Q28. What is the output?**

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(101, "Bala", 40000));
list.add(new Employee(102, "Arun", 50000));
list.add(new Employee(103, "Kumar", 60000));

list.sort(
    Comparator.comparingInt((Employee e) -> e.id)
              .reversed()
);

list.sort(
    Comparator.comparing(e -> e.name)
);

for(Employee e : list)
    System.out.print(e.id + " ");
```

A) 103 102 101

B) 101 102 103

C) 102 101 103

D) 103 101 102

**Answer: B) 101 102 103**

Explanation:

1. First sort: ID descending → 103, 102, 101.
2. Second sort: Name ascending → Arun, Bala, Kumar.
3. The second sort rearranges the list according to names, so final IDs are 102, 101, 103.

**Correction: The correct answer is C) 102 101 103.**

---

**Q29. What is the output?**

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(103, "Arun", 50000));
list.add(new Employee(101, "Bala", 40000));
list.add(new Employee(102, "Kumar", 60000));

Comparator<Employee> c = new Comparator<Employee>() {

    public int compare(Employee e1, Employee e2) {
        if(e1.salary > e2.salary)
            return 1;
        else if(e1.salary < e2.salary)
            return -1;
        else
            return 0;
    }
};

list.sort(c);

for(Employee e : list)
    System.out.print(e.id + " ");
```

A) 103 101 102

B) 102 103 101

C) 101 103 102

D) 102 101 103

**Answer: C) 101 103 102**

Explanation: The anonymous Comparator class sorts salary ascending:

- 40000 → ID 101
- 50000 → ID 103
- 60000 → ID 102

---

**Q30. What is the output?**

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(103, "Arun", 50000));
list.add(new Employee(101, "Bala", 40000));
list.add(new Employee(102, "Kumar", 40000));
list.add(new Employee(104, "Deepak", 60000));

Comparator<Employee> c =
    Comparator.comparingDouble((Employee e) -> e.salary)
              .reversed()
              .thenComparing((e1, e2) ->
                  e1.name.compareTo(e2.name)
              );

list.sort(c);

for(Employee e : list)
    System.out.print(e.name + " ");
```

A) Deepak Arun Bala Kumar

B) Deepak Arun Kumar Bala

C) Arun Deepak Bala Kumar

D) Kumar Bala Arun Deepak

**Answer: A) Deepak Arun Bala Kumar**

Explanation:

1. Salary descending: 60000, 50000, 40000, 40000.
2. For equal salary, name ascending: Bala before Kumar.

---

# Final Revision - Comparable vs Comparator

| Comparable | Comparator |
| --- | --- |
| `java.lang.Comparable` | `java.util.Comparator` |
| Implemented inside the class | Can be a separate class |
| `compareTo()` | `compare()` |
| Defines natural ordering | Defines custom ordering |
| Generally one natural ordering | Multiple different orderings |
| `Collections.sort(list)` | `Collections.sort(list, comparator)` |
| `list.sort(null)` uses natural ordering | `list.sort(comparator)` uses custom ordering |

## Important sorting syntax

| Requirement | Syntax |
| --- | --- |
| ID ascending | `Comparator.comparingInt(e -> e.id)` |
| ID descending | `Comparator.comparingInt(e -> e.id).reversed()` |
| Salary ascending | `Comparator.comparingDouble(e -> e.salary)` |
| Salary descending | `Comparator.comparingDouble(e -> e.salary).reversed()` |
| Name ascending | `Comparator.comparing(e -> e.name)` |
| Name descending | `Comparator.comparing((Employee e) -> e.name).reversed()` |
| Salary asc, ID asc | `comparingDouble(...).thenComparingInt(...)` |
| Salary desc, ID asc | `comparingDouble(...).reversed().thenComparingInt(...)` |
| ID asc, Name desc | `comparingInt(...).thenComparing(Comparator.comparing((Employee e) -> e.name).reversed())` |

## Five important exam traps

1. `compareTo()` belongs to Comparable; `compare()` belongs to Comparator.
2. Negative return means first object comes before second; positive means after; zero means equal for sorting.
3. `Collections.sort(list)` requires natural ordering.
4. `Collections.sort(list, comparator)` uses the provided custom ordering.
5. `TreeSet` uses comparison results to determine duplicates; `ArrayList` sorting does not remove duplicates.

**One correction to Q4 in Section 1:** The correct option is A (`Bala`, `50000.0`), not D.

Also, when implementing comparisons for integers and doubles, prefer `Integer.compare()` and `Double.compare()` over subtraction to avoid integer overflow and incorrect comparisons.

### ChatGPT

# Java Lambda Expressions - 50 Output-Based MCQs

These questions cover functional interfaces, lambda syntax, single-line and multi-line lambdas, method references, and the four important functional interfaces: `Predicate`, `Function`, `Consumer`, and `Supplier`.

**Assume Java 8 or later.** Unless stated otherwise, required imports are available:

```java
import java.util.*;
import java.util.function.*;
```

Answers and explanations are given immediately after each question.

## Section 1: Functional interfaces and lambda basics

### Q1. What is the output?

```java
@FunctionalInterface
interface Test {
    void show();
}

public class Main {
    public static void main(String[] args) {
        Test t = () -> System.out.println("Hello Java");
        t.show();
    }
}
```

A) Compilation error
B) Hello Java
C) null
D) No output

**Answer: B) Hello Java**

Explanation: A functional interface has exactly one abstract method. The lambda provides its implementation.

---

### Q2. What happens?

```java
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}

public class Main {
    public static void main(String[] args) {
        Calculator c = (a, b) -> a + b;
        System.out.println(c.add(10, 20));
    }
}
```

A) 10
B) 20
C) 30
D) Compilation error

**Answer: C) 30**

Explanation: The expression `a + b` is returned automatically because this is a single-expression lambda.

---

### Q3. What is the output?

```java
interface Test {
    void display();
}

public class Main {
    public static void main(String[] args) {
        Test t = () -> System.out.println("A");
        t.display();
        t.display();
    }
}
```

A) A
B) AA
C) Compilation error
D) No output

**Answer: B) AA**

Explanation: Every invocation of `display()` executes the lambda body.

---

### Q4. Identify the compilation issue.

```java
interface Test {
    void show();
    void print();
}

public class Main {
    public static void main(String[] args) {
        Test t = () -> System.out.println("Hello");
    }
}
```

A) No error
B) Compilation error because the interface has two abstract methods
C) Compilation error because lambda cannot use `println()`
D) Runtime exception

**Answer: B) Compilation error because the interface has two abstract methods**

Explanation: A lambda can implement a functional interface, which must have exactly one abstract method.

---

### Q5. What is the output?

```java
@FunctionalInterface
interface Test {
    void show();

    default void display() {
        System.out.println("Default");
    }
}

public class Main {
    public static void main(String[] args) {
        Test t = () -> System.out.println("Lambda");
        t.show();
        t.display();
    }
}
```

A) Lambda
B) Default
C) Lambda followed by Default
D) Compilation error

**Answer: C) Lambda followed by Default**

Explanation: Default methods do not count as abstract methods. The lambda implements only `show()`.

---

### Q6. What happens?

```java
@FunctionalInterface
interface Test {
    void show();

    static void print() {
        System.out.println("Static");
    }
}

public class Main {
    public static void main(String[] args) {
        Test t = () -> System.out.println("Lambda");
        t.show();
        Test.print();
    }
}
```

A) Lambda only
B) Static only
C) Lambda followed by Static
D) Compilation error

**Answer: C) Lambda followed by Static**

Explanation: Static methods belong to the interface itself and are called using the interface name.

---

### Q7. What is the output?

```java
@FunctionalInterface
interface Test {
    int calculate(int x);
}

public class Main {
    public static void main(String[] args) {
        Test t = x -> x * x;
        System.out.println(t.calculate(5));
    }
}
```

A) 5
B) 10
C) 25
D) Compilation error

**Answer: C) 25**

Explanation: The lambda takes one integer and returns its square.

---

### Q8. Which lambda is valid for this interface?

```java
interface Test {
    int calculate(int a, int b);
}
```

A) `a, b -> a + b`
B) `(a, b) -> a + b`
C) `(int a, b) -> a + b`
D) `() -> a + b`

**Answer: B) `(a, b) -> a + b`**

Explanation:

- Multiple parameters require parentheses.
- If one parameter has an explicit type, all parameters must have explicit types.
- A lambda must match the method's parameter count.

---

### Q9. What is the output?

```java
interface Test {
    void display(String message);
}

public class Main {
    public static void main(String[] args) {
        Test t = message -> System.out.println(message.toUpperCase());
        t.display("java");
    }
}
```

A) java
B) JAVA
C) Java
D) Compilation error

**Answer: B) JAVA**

Explanation: `toUpperCase()` converts the string to uppercase.

---

### Q10. What happens?

```java
@FunctionalInterface
interface Test {
    void show();
}

public class Main {
    public static void main(String[] args) {
        Test t = () -> {
            System.out.println("One");
            System.out.println("Two");
        };

        t.show();
    }
}
```

A) One
B) Two
C) One followed by Two
D) Compilation error

**Answer: C) One followed by Two**

Explanation: A multi-line lambda uses curly braces. Multiple statements are allowed in its body.

---

## Section 2: Single-line and multi-line lambda expressions

### Q11. What is the output?

```java
interface Test {
    int calculate(int a);
}

public class Main {
    public static void main(String[] args) {
        Test t = a -> {
            return a + 10;
        };

        System.out.println(t.calculate(5));
    }
}
```

A) 5
B) 10
C) 15
D) Compilation error

**Answer: C) 15**

Explanation: A multi-line lambda with a block body must explicitly use `return` when returning a value.

---

### Q12. What happens?

```java
interface Test {
    int calculate(int a);
}

public class Main {
    public static void main(String[] args) {
        Test t = a -> {
            a * 2;
        };

        System.out.println(t.calculate(5));
    }
}
```

A) 10
B) 5
C) Compilation error
D) Runtime exception

**Answer: C) Compilation error**

Explanation: A block lambda returning a value must contain a valid `return` statement.

Correct version:

```java
Test t = a -> {
    return a * 2;
};
```

---

### Q13. What is the output?

```java
interface Test {
    void calculate(int a);
}

public class Main {
    public static void main(String[] args) {
        Test t = a -> {
            int result = a * 2;
            System.out.println(result);
        };

        t.calculate(10);
    }
}
```

A) 10
B) 20
C) Compilation error
D) No output

**Answer: B) 20**

Explanation: The interface method returns `void`, so the lambda can execute statements without returning a value.

---

### Q14. What is the output?

```java
interface Test {
    int calculate(int a, int b);
}

public class Main {
    public static void main(String[] args) {
        Test t = (int a, int b) -> {
            int sum = a + b;
            return sum * 2;
        };

        System.out.println(t.calculate(5, 10));
    }
}
```

A) 15
B) 20
C) 30
D) Compilation error

**Answer: C) 30**

Explanation: First, `5 + 10 = 15`. Then `15 * 2 = 30`.

---

### Q15. What is the output?

```java
interface Test {
    void show(int x);
}

public class Main {
    public static void main(String[] args) {
        int value = 10;

        Test t = x -> {
            System.out.println(x + value);
        };

        value = 20;

        t.show(5);
    }
}
```

A) 15
B) 25
C) Compilation error
D) Runtime exception

**Answer: C) Compilation error**

Explanation: A local variable captured by a lambda must be final or effectively final. Since `value` is reassigned, it cannot be captured.

---

### Q16. What is the output?

```java
interface Test {
    void show();
}

public class Main {
    public static void main(String[] args) {
        int value = 10;

        Test t = () -> System.out.println(value);

        t.show();
    }
}
```

A) 0
B) 10
C) Compilation error
D) null

**Answer: B) 10**

Explanation: `value` is effectively final because it is initialized once and never reassigned.

---

### Q17. What is the output?

```java
interface Test {
    void show();
}

public class Main {
    public static void main(String[] args) {
        Test t = () -> System.out.println("Executed");

        System.out.println("Before");
        t.show();
        System.out.println("After");
    }
}
```

A) Executed, Before, After
B) Before, After, Executed
C) Before, Executed, After
D) Compilation error

**Answer: C) Before, Executed, After**

Explanation: Defining a lambda does not execute its body. The body runs when the functional method is invoked.

---

## Section 3: Predicate interface

`Predicate<T>` represents a condition and returns a boolean.

Important method: `test(T value)`.

### Q18. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = x -> x > 10;

        System.out.println(p.test(15));
        System.out.println(p.test(5));
    }
}
```

A) true, true
B) false, false
C) true, false
D) false, true

**Answer: C) true, false**

Explanation: 15 is greater than 10; 5 is not.

---

### Q19. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = x -> x % 2 == 0;

        System.out.println(p.test(8));
        System.out.println(p.test(9));
    }
}
```

A) true, false
B) false, true
C) true, true
D) false, false

**Answer: A) true, false**

Explanation: 8 is even; 9 is odd.

---

### Q20. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p1 = x -> x > 10;
        Predicate<Integer> p2 = x -> x < 20;

        Predicate<Integer> p3 = p1.and(p2);

        System.out.println(p3.test(15));
        System.out.println(p3.test(25));
    }
}
```

A) true, true
B) false, false
C) true, false
D) false, true

**Answer: C) true, false**

Explanation: `and()` requires both predicates to return true.

---

### Q21. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p1 = x -> x > 10;
        Predicate<Integer> p2 = x -> x < 5;

        System.out.println(p1.or(p2).test(3));
        System.out.println(p1.or(p2).test(8));
    }
}
```

A) true, false
B) false, true
C) true, true
D) false, false

**Answer: A) true, false**

Explanation: `or()` returns true if at least one predicate is true.

---

### Q22. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = x -> x > 10;

        System.out.println(p.negate().test(15));
        System.out.println(p.negate().test(5));
    }
}
```

A) true, false
B) false, true
C) true, true
D) false, false

**Answer: B) false, true**

Explanation: `negate()` reverses the predicate's result.

---

### Q23. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<String> p = String::isEmpty;

        System.out.println(p.test(""));
        System.out.println(p.test("Java"));
    }
}
```

A) true, false
B) false, true
C) true, true
D) Compilation error

**Answer: A) true, false**

Explanation: `String::isEmpty` is a method reference. It invokes `isEmpty()` on the supplied string.

---

### Q24. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = x -> x % 2 == 0;

        Predicate<Integer> q = p.and(x -> x > 5);

        System.out.println(q.test(8));
        System.out.println(q.test(4));
    }
}
```

A) true, false
B) false, true
C) true, true
D) false, false

**Answer: A) true, false**

Explanation: The number must be even and greater than 5.

---

## Section 4: Function interface

`Function<T, R>` accepts an input of type `T` and returns a result of type `R`.

Important method: `apply(T value)`.

### Q25. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f = x -> x * 2;

        System.out.println(f.apply(10));
    }
}
```

A) 10
B) 20
C) 100
D) Compilation error

**Answer: B) 20**

Explanation: `apply(10)` passes 10 to the lambda and returns 20.

---

### Q26. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, Integer> f = s -> s.length();

        System.out.println(f.apply("Java"));
    }
}
```

A) Java
B) 3
C) 4
D) Compilation error

**Answer: C) 4**

Explanation: The function accepts a String and returns an Integer representing its length.

---

### Q27. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f1 = x -> x + 5;
        Function<Integer, Integer> f2 = x -> x * 2;

        System.out.println(f1.andThen(f2).apply(10));
    }
}
```

A) 25
B) 30
C) 20
D) 35

**Answer: B) 30**

Explanation:

`andThen()` executes the first function and then the second.

- `f1(10) = 15`
- `f2(15) = 30`

---

### Q28. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f1 = x -> x + 5;
        Function<Integer, Integer> f2 = x -> x * 2;

        System.out.println(f1.compose(f2).apply(10));
    }
}
```

A) 25
B) 30
C) 20
D) 35

**Answer: B) 25**

Explanation: `compose()` executes the supplied function first, then the current function.

- `f2(10) = 20`
- `f1(20) = 25`

Correction: The correct option is **A) 25**.

---

### Q29. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, String> f = String::toUpperCase;

        System.out.println(f.apply("hello"));
    }
}
```

A) hello
B) Hello
C) HELLO
D) Compilation error

**Answer: C) HELLO**

Explanation: The method reference invokes `toUpperCase()` on the supplied String.

---

### Q30. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f = Function.identity();

        System.out.println(f.apply(100));
    }
}
```

A) 0
B) 100
C) null
D) Compilation error

**Answer: B) 100**

Explanation: `Function.identity()` returns a function that returns its input unchanged.

---

### Q31. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, Integer> f1 = s -> s.length();
        Function<Integer, String> f2 = n -> "Length: " + n;

        System.out.println(f1.andThen(f2).apply("Programming"));
    }
}
```

A) Programming
B) Length: 11
C) Length: 10
D) Compilation error

**Answer: B) Length: 11**

Explanation:

- `"Programming".length()` is 11.
- The second function produces `"Length: 11"`.

---

## Section 5: Consumer interface

`Consumer<T>` accepts an input and performs an operation. It does not return a value.

Important method: `accept(T value)`.

### Q32. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<String> c = s -> System.out.println(s);

        c.accept("Java");
    }
}
```

A) null
B) Java
C) Compilation error
D) No output

**Answer: B) Java**

Explanation: `accept()` passes the string to the consumer.

---

### Q33. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<Integer> c = x -> System.out.println(x * 2);

        c.accept(5);
    }
}
```

A) 5
B) 10
C) 25
D) Compilation error

**Answer: B) 10**

Explanation: Consumer executes the operation but does not return a result.

---

### Q34. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<String> c1 = s -> System.out.print(s.toUpperCase());
        Consumer<String> c2 = s -> System.out.print(s.length());

        c1.andThen(c2).accept("java");
    }
}
```

A) java4
B) JAVA4
C) 4JAVA
D) Compilation error

**Answer: B) JAVA4**

Explanation: `andThen()` executes `c1` first and `c2` second.

---

### Q35. What happens?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<Integer> c = x -> x * 2;

        c.accept(10);
    }
}
```

A) 20
B) 10
C) Compilation error
D) No output

**Answer: C) Compilation error**

Explanation: A Consumer lambda must be compatible with a `void` method. An expression statement such as `x * 2` is not a valid statement expression.

Correct version:

```java
Consumer<Integer> c = x -> System.out.println(x * 2);
```

---

### Q36. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3);

        Consumer<Integer> c = x -> System.out.print(x + " ");

        list.forEach(c);
    }
}
```

A) 1 2 3
B) 3 2 1
C) 1 2 3 4
D) Compilation error

**Answer: A) 1 2 3**

Explanation: `forEach()` applies the consumer to every element in encounter order.

---

### Q37. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<String> c1 = s -> System.out.print("A" + s);
        Consumer<String> c2 = s -> System.out.print("B" + s);

        c2.andThen(c1).accept("Java");
    }
}
```

A) AJavaBJava
B) BJavaAJava
C) JavaJava
D) Compilation error

**Answer: B) BJavaAJava**

Explanation: `c2` executes first because it is the consumer on which `andThen()` is called.

---

## Section 6: Supplier interface

`Supplier<T>` does not accept any input. It supplies a value.

Important method: `get()`.

### Q38. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Supplier<String> s = () -> "Hello Java";

        System.out.println(s.get());
    }
}
```

A) null
B) Hello Java
C) Compilation error
D) No output

**Answer: B) Hello Java**

Explanation: `get()` executes the supplier and returns its value.

---

### Q39. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Supplier<Integer> s = () -> 100;

        System.out.println(s.get() + s.get());
    }
}
```

A) 100
B) 200
C) 0
D) Compilation error

**Answer: B) 200**

Explanation: Each `get()` invocation returns 100. The two values are added.

---

### Q40. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        int count = 0;

        Supplier<Integer> s = () -> 10;

        System.out.println(s.get());
        System.out.println(s.get());
    }
}
```

A) 10, 10
B) 10, 0
C) 0, 10
D) Compilation error

**Answer: A) 10, 10**

Explanation: A supplier is not automatically executed only once. Every `get()` call invokes its body.

---

### Q41. What happens?

```java
public class Main {
    public static void main(String[] args) {
        Supplier<String> s = () -> System.out.println("Hello");

        System.out.println(s.get());
    }
}
```

A) Hello
B) null
C) Compilation error
D) No output

**Answer: C) Compilation error**

Explanation: `Supplier<String>` must return a String. `System.out.println()` returns `void`.

Correct version:

```java
Supplier<String> s = () -> {
    System.out.println("Hello");
    return "Java";
};
```

---

## Section 7: Method references

Method references are a shorter form of certain lambda expressions.

Common forms:

1. Static method: `ClassName::staticMethod`
2. Instance method of a particular object: `object::instanceMethod`
3. Instance method of an arbitrary object of a particular type: `ClassName::instanceMethod`
4. Constructor reference: `ClassName::new`

### Q42. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, Integer> f = Integer::parseInt;

        System.out.println(f.apply("123"));
    }
}
```

A) 123
B) "123"
C) Compilation error
D) NumberFormatException

**Answer: A) 123**

Explanation: `Integer::parseInt` is a static method reference. It converts the String into an integer.

---

### Q43. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<String> c = System.out::println;

        c.accept("Method Reference");
    }
}
```

A) Method Reference
B) null
C) Compilation error
D) No output

**Answer: A) Method Reference**

Explanation: `System.out::println` refers to the `println()` method of the existing `PrintStream` object.

---

### Q44. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, String> f = String::toLowerCase;

        System.out.println(f.apply("JAVA"));
    }
}
```

A) JAVA
B) Java
C) java
D) Compilation error

**Answer: C) java**

Explanation: This is an instance method reference on an arbitrary String object. The input becomes the target object.

---

### Q45. What is the output?

```java
class Student {
    Student() {
        System.out.println("Student created");
    }
}

public class Main {
    public static void main(String[] args) {
        Supplier<Student> s = Student::new;

        Student st = s.get();
    }
}
```

A) No output
B) Student created
C) Compilation error
D) null

**Answer: B) Student created**

Explanation: `Student::new` is a constructor reference. Calling `get()` creates a new Student object.

---

### Q46. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Ram", "Sam", "Raj");

        names.forEach(System.out::println);
    }
}
```

A) Ram Sam Raj
B) Raj Sam Ram
C) Compilation error
D) No output

**Answer: A) Ram Sam Raj**

Explanation: `forEach()` invokes `println()` for every element in list order.

---

## Section 8: Mixed and tricky output-based questions

### Q47. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = x -> x > 5;
        Function<Integer, Integer> f = x -> x * 10;
        Consumer<Integer> c = x -> System.out.println(x);
        Supplier<Integer> s = () -> 8;

        int value = s.get();

        if (p.test(value)) {
            c.accept(f.apply(value));
        }
    }
}
```

A) 8
B) 80
C) 10
D) No output

**Answer: B) 80**

Explanation:

- Supplier returns 8.
- Predicate checks `8 > 5`, which is true.
- Function converts 8 into 80.
- Consumer prints 80.

---

### Q48. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f = x -> x + 2;

        Predicate<Integer> p = x -> x % 2 == 0;

        int value = f.apply(4);

        System.out.println(p.test(value));
    }
}
```

A) true
B) false
C) 6
D) Compilation error

**Answer: A) true**

Explanation:

- Function returns `4 + 2 = 6`.
- Predicate checks whether 6 is even.
- Result is `true`.

---

### Q49. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<String> names =
            Arrays.asList("Ram", "Arun", "Raj", "Kumar");

        Predicate<String> p = s -> s.startsWith("R");

        Consumer<String> c = System.out::println;

        names.stream()
             .filter(p)
             .forEach(c);
    }
}
```

A) Ram, Arun, Raj, Kumar
B) Ram, Raj
C) Arun, Kumar
D) No output

**Answer: B) Ram, Raj**

Explanation:

- `filter(p)` retains names starting with `R`.
- `forEach(c)` prints those names.
- The encounter order is preserved.

---

### Q50. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Supplier<Integer> s = () -> 5;

        Function<Integer, Integer> f = x -> x * x;

        Predicate<Integer> p = x -> x > 20;

        Consumer<Integer> c = x -> System.out.println("Result: " + x);

        int result = f.apply(s.get());

        if (p.test(result)) {
            c.accept(result);
        } else {
            System.out.println("Condition failed");
        }
    }
}
```

A) Result: 25
B) Condition failed
C) Result: 5
D) Compilation error

**Answer: A) Result: 25**

Explanation:

1. Supplier returns 5.
2. Function calculates `5 * 5 = 25`.
3. Predicate checks `25 > 20`, which is true.
4. Consumer prints `Result: 25`.

---

## Quick revision: Four functional interfaces

| Interface | Input | Output | Main method |
| --- | --- | --- | --- |
| `Predicate<T>` | T | boolean | `test()` |
| `Function<T,R>` | T | R | `apply()` |
| `Consumer<T>` | T | void | `accept()` |
| `Supplier<T>` | None | T | `get()` |

## Lambda syntax revision

| Type | Syntax |
| --- | --- |
| No parameter | `() -> statement` |
| One parameter | `x -> statement` |
| Multiple parameters | `(a, b) -> statement` |
| Explicit parameter types | `(int a, int b) -> statement` |
| Single-line with return | `x -> x * 2` |
| Multi-line with return | `x -> { int y = x * 2; return y; }` |
| Multi-line void | `x -> { System.out.println(x); }` |

## Important exam traps

1. A functional interface has one abstract method. Default and static methods do not count toward that number.
2. A single-expression lambda can return its expression's value without writing `return`.
3. A block lambda returning a value must explicitly use `return`.
4. A lambda's captured local variables must be final or effectively final.
5. `Predicate` returns boolean; `Function` returns a value; `Consumer` returns void; `Supplier` takes no arguments.
6. `andThen()` executes the current function/consumer first. `compose()` executes the supplied function first.
7. Method references do not execute the referenced method when assigned; they execute when the functional method is invoked.
8. `ClassName::instanceMethod` and `object::instanceMethod` are different method-reference forms.

**One important correction in the questions:** Q28's final answer is **A) 25**, not B. The calculation is `f2(10) = 20`, followed by `f1(20) = 25`.

For exam revision, pay particular attention to Q12, Q15, Q27-Q28, Q35, and Q41. These test common compilation errors and functional-interface execution order.

### ChatGPT

Let's test your Java Regular Expressions knowledge with 20 advanced, output-based questions. This first round covers `\\w`, `\\d`, `\\s`, `[a-z]`, character classes, quantifiers, grouping, alternation, anchors, escaping and tricky `String.matches()` behavior.

(Advanced level) (Round 1 of 3)

**Quiz rule:** Select your answers and submit to see explanations. The remaining 30 questions can follow in the next rounds.

## Java Regex - Advanced MCQ Challenge

### 1. What is printed?

```java
System.out.println("abc123".matches("\\w+"));
```

- A. true  
Feedback: The word-character class matches letters and digits, and + requires one or more.
- B. false  
Feedback: Letters and digits are both included in the word-character class.
- C. Compilation error  
Feedback: The Java string correctly escapes the regex backslash.
- D. Runtime exception  
Feedback: This valid regex does not cause a runtime exception.

Correct answers: A

Hint: Remember what characters belong to the regex word-character class.

### 2. What is the output?

```java
System.out.println("abc_123".matches("[a-z]+"));
```

- A. true  
Feedback: The underscore and digits are not included in the lowercase-letter range.
- B. false  
Feedback: The pattern permits lowercase letters only, but the input also contains an underscore and digits.
- C. Compilation error  
Feedback: The character range is valid Java regex syntax.
- D. Runtime exception  
Feedback: The pattern is valid and does not throw an exception.

Correct answers: B

Hint: Compare every character in the input with the permitted character range.

### 3. What is printed?

```java
System.out.println("12345".matches("\\d{3,5}"));
```

- A. false  
Feedback: The input contains five digits, which is within the inclusive range.
- B. true  
Feedback: The quantifier accepts a minimum of three and maximum of five digits.
- C. Compilation error  
Feedback: The escaped digit class and bounded quantifier are valid.
- D. Runtime exception  
Feedback: There is no invalid regex construct here.

Correct answers: B

Hint: The two numbers inside the curly braces specify a minimum and maximum.

### 4. What is the result?

```java
System.out.println("Java 8".matches("Java\\s\\d"));
```

- A. true  
Feedback: The input has Java, one whitespace character, and one digit.
- B. false  
Feedback: The input matches all three required portions of the pattern.
- C. Compilation error  
Feedback: Both regex shorthand classes are correctly escaped in the Java string.
- D. Runtime exception  
Feedback: The pattern is valid.

Correct answers: A

Hint: Break the regex into its literal text, whitespace class and digit class.

### 5. What is printed?

```java
System.out.println("hello123".matches("[a-zA-Z]+\\d+"));
```

- A. false  
Feedback: The letters are followed by digits, satisfying both consecutive parts.
- B. true  
Feedback: The input contains one or more letters followed by one or more digits.
- C. Compilation error  
Feedback: The character ranges and digit shorthand are valid.
- D. Runtime exception  
Feedback: This valid pattern does not throw an exception.

Correct answers: B

Hint: The pattern requires letters first and digits afterward.

### 6. What is the output?

```java
System.out.println("abc123".matches("\\D+"));
```

- A. true  
Feedback: The input contains digits, which the non-digit class excludes.
- B. false  
Feedback: The uppercase D matches non-digit characters, but the input includes digits.
- C. Compilation error  
Feedback: The uppercase shorthand class is valid.
- D. Runtime exception  
Feedback: The regex is valid.

Correct answers: B

Hint: Uppercase D is the complement of lowercase d.

### 7. What is printed?

```java
System.out.println("abc".matches("[a-z]{2,}"));
```

- A. false  
Feedback: The input has three lowercase letters, meeting the minimum of two.
- B. true  
Feedback: The pattern accepts two or more lowercase letters.
- C. Compilation error  
Feedback: The open-ended bounded quantifier is valid.
- D. Runtime exception  
Feedback: The pattern is valid.

Correct answers: B

Hint: A comma without an upper bound means there is no maximum.

### 8. What is the output?

```java
System.out.println("cat".matches("cat|dog"));
```

- A. false  
Feedback: The first alternative exactly matches the input.
- B. true  
Feedback: Alternation accepts either the complete cat alternative or the dog alternative.
- C. Compilation error  
Feedback: The alternation operator is valid regex syntax.
- D. Runtime exception  
Feedback: The expression is a valid pattern.

Correct answers: B

Hint: The vertical bar means OR.

### 9. What is printed?

```java
System.out.println("abab".matches("(ab)+"));
```

- A. false  
Feedback: The group ab is repeated twice, which satisfies one or more repetitions.
- B. true  
Feedback: The grouped sequence ab occurs consecutively twice.
- C. Compilation error  
Feedback: The capturing group and quantifier are valid.
- D. Runtime exception  
Feedback: The pattern is valid.

Correct answers: B

Hint: The plus applies to the entire parenthesized group.

### 10. What is printed?

```java
System.out.println("abc".matches("a.*"));
```

- A. false  
Feedback: The pattern starts with a and permits any number of following characters.
- B. true  
Feedback: The input starts with a, and the dot-star portion matches the remaining characters.
- C. Compilation error  
Feedback: The dot and star operators are valid.
- D. Runtime exception  
Feedback: This pattern is valid.

Correct answers: B

Hint: A dot matches a character, while star allows zero or more repetitions.

### 11. What is printed?

```java
System.out.println("abc".matches("^a.*c$"));
```

- A. true  
Feedback: The input begins with a and ends with c, with any middle sequence allowed.
- B. false  
Feedback: Both boundary conditions are satisfied.
- C. Compilation error  
Feedback: The anchors and wildcard are valid regex syntax.
- D. Runtime exception  
Feedback: This is a valid pattern.

Correct answers: A

Hint: The caret and dollar sign assert the beginning and end of the input.

### 12. What is the output?

```java
System.out.println("123abc".matches("\\d+.*"));
```

- A. true  
Feedback: The input begins with one or more digits, and the remaining characters are matched by dot-star.
- B. false  
Feedback: The trailing wildcard portion allows the letters after the digits.
- C. Compilation error  
Feedback: The pattern is correctly escaped and valid.
- D. Runtime exception  
Feedback: No invalid regex construct is present.

Correct answers: A

Hint: Check whether the digits occur at the start, followed by any sequence.

### 13. Which inputs return true for this pattern? Select every correct option.

```java
String regex = "[A-Z][a-z]+";
```

- A. Java  
Feedback: J is uppercase and ava consists of lowercase letters.
- B. JAVA  
Feedback: The letters after the first character are uppercase, not lowercase.
- C. Hello  
Feedback: H is uppercase and ello contains lowercase letters.
- D. hello  
Feedback: The first character is lowercase, not uppercase.

Correct answers: A, C

Hint: The first character has a different case requirement from every subsequent character.

### 14. What is printed?

```java
System.out.println("a_b".matches("\\w+"));
```

- A. true  
Feedback: The word-character class includes letters and underscores.
- B. false  
Feedback: Underscore is included in the word-character class.
- C. Compilation error  
Feedback: The Java string correctly escapes the backslash.
- D. Runtime exception  
Feedback: The regex is valid.

Correct answers: A

Hint: The word-character class is broader than just alphabetic characters and digits.

### 15. What is printed?

```java
System.out.println("a b".matches("\\w\\s\\w"));
```

- A. true  
Feedback: The input contains a word character, a space, and another word character.
- B. false  
Feedback: Each of the three input characters matches its corresponding regex token.
- C. Compilation error  
Feedback: All three regex tokens are valid and escaped correctly.
- D. Runtime exception  
Feedback: This pattern is valid.

Correct answers: A

Hint: This pattern requires exactly three characters in a specific order.

### 16. In Java, `"hello world".matches("hello")` returns false because String.matches() requires the entire input to match the regex.

- true. True  
Feedback: The pattern hello does not match the trailing space and word, so the entire input does not match.
- false. False  
Feedback: The assertion is accurate: matches() checks the entire input, not just a substring.

Correct answers: true

Hint: Distinguish whole-input matching from finding a matching substring.

### 17. What is the output?

```java
System.out.println("123".matches("[0-9]*"));
```

- A. false  
Feedback: All three characters are within the digit range.
- B. true  
Feedback: The star quantifier permits zero or more digits, and all input characters are digits.
- C. Compilation error  
Feedback: The digit range and star quantifier are valid.
- D. Runtime exception  
Feedback: The regex is valid.

Correct answers: B

Hint: The range [0-9] represents digits, and star allows repetition.

### 18. What is printed?

```java
System.out.println("file.txt".matches("file\\.txt"));
```

- A. false  
Feedback: The escaped dot represents a literal period, matching the filename.
- B. true  
Feedback: The backslash escapes the regex dot so it matches a literal period.
- C. Compilation error  
Feedback: The Java string uses a valid escaped backslash.
- D. Runtime exception  
Feedback: The pattern is valid.

Correct answers: B

Hint: In regex, an unescaped dot has a special meaning. Consider what escaping it does.

### 19. What is printed?

```java
System.out.println("123abc".matches("[0-9]+[a-z]+"));
```

- A. false  
Feedback: The input has a digit sequence followed by a lowercase-letter sequence.
- B. true  
Feedback: Both required groups occur in the correct order and cover the entire input.
- C. Compilation error  
Feedback: The two character ranges and quantifiers are valid.
- D. Runtime exception  
Feedback: No invalid regex syntax is present.

Correct answers: B

Hint: Check the order of the two character groups and whether the entire string is covered.

### 20. What is printed?

```java
System.out.println("12345".matches("\\d{2,4}"));
```

- A. true  
Feedback: The pattern allows at most four digits, while the input has five.
- B. false  
Feedback: The input has five digits, exceeding the maximum of four.
- C. Compilation error  
Feedback: The bounded quantifier is valid.
- D. Runtime exception  
Feedback: This is a valid regex pattern.

Correct answers: B

Hint: Check both the minimum and maximum repetition limits.

### ChatGPT

# Java Regex - Remaining 30 Advanced MCQs (Questions 21-50)

**Topic:** `String.matches()` with `\\w`, `\\W`, `\\d`, `\\D`, `\\s`, `\\S`, character classes, quantifiers, groups, alternation, and anchors.

Choose the correct option before checking the answer below each question.

## Questions 21-30

**Q21. What is the output?**

```java
String s = "Java_123";
System.out.println(s.matches("\\w+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: `\\w` matches letters, digits, and underscore. `+` requires one or more characters.

---

**Q22. Which string matches `[a-zA-Z]+`?**

A. `Java123`
B. `Java`
C. `JAVA_`
D. `java 8`

**Answer: B - Java**

Explanation: `[a-zA-Z]` permits only uppercase and lowercase English letters. `+` requires at least one.

---

**Q23. What is the output?**

```java
String s = "12345";
System.out.println(s.matches("[0-9]{3,5}"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: `{3,5}` allows between 3 and 5 digits. The string contains exactly 5.

---

**Q24. What is the output?**

```java
String s = "Java@123";
System.out.println(s.matches("\\w+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: B - false**

Explanation: `@` is not a word character. `\\w` accepts letters, digits, and underscore.

---

**Q25. Which pattern matches exactly four digits?**

A. `[0-9]+`
B. `[0-9]{4}`
C. `[0-9]{1,4}`
D. `\\d*`

**Answer: B - `[0-9]{4}`**

Explanation: `{4}` requires exactly four occurrences.

---

**Q26. What is the output?**

```java
String s = "abc123";
System.out.println(s.matches("[^0-9]+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: B - false**

Explanation: `[^0-9]` matches any character except a digit. Since the string contains digits, the whole string does not match.

---

**Q27. What is the output?**

```java
String s = "HELLO";
System.out.println(s.matches("[A-Z]{5}"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: All five characters are uppercase letters.

---

**Q28. Which string matches `\\D+`?**

A. `12345`
B. `abc123`
C. `Hello`
D. `123abc`

**Answer: C - Hello**

Explanation: `\\D` matches any non-digit character. `+` requires one or more non-digits, with no digits allowed.

---

**Q29. What is the output?**

```java
String s = " ";
System.out.println(s.matches("\\s"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: `\\s` matches one whitespace character. The string contains one space.

---

**Q30. What is the output?**

```java
String s = "A1 B2";
System.out.println(s.matches("\\S+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: B - false**

Explanation: `\\S` matches non-whitespace characters. The space in the string prevents the entire string from matching.

---

## Questions 31-40

**Q31. What is the output?**

```java
String s = "ababab";
System.out.println(s.matches("(ab)+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: `(ab)+` requires the group `ab` to repeat one or more times.

---

**Q32. Which string matches `(cat|dog)`?**

A. `catdog`
B. `dog`
C. `cats`
D. `Cat`

**Answer: B - dog**

Explanation: `|` means OR. The pattern matches exactly `cat` or `dog`.

---

**Q33. What is the output?**

```java
String s = "123abc";
System.out.println(s.matches("\\d+\\w+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation:

- `\\d+` matches one or more digits.
- `\\w+` matches one or more word characters.
- The string has digits followed by letters.

---

**Q34. What is the output?**

```java
String s = "abc123";
System.out.println(s.matches("[a-z]+[0-9]+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: The pattern requires lowercase letters first, followed by digits.

---

**Q35. Which string matches `a*b+`?**

A. `aaa`
B. `aaabbb`
C. `bbb`
D. `aab`

**Answers: B, C and D**

Explanation:

- `a*` allows zero or more `a` characters.
- `b+` requires one or more `b` characters.
- Therefore, `aaabbb`, `bbb`, and `aab` all match.

---

**Q36. What is the output?**

```java
String s = "abc";
System.out.println(s.matches("a.c"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: `.` matches any single character except line terminators by default. Here it matches `b`.

---

**Q37. Which pattern matches a literal dot between two words?**

A. `\\w.\\w`
B. `\\w\\.\\w`
C. `\\w*\\.\\w*`
D. `[a-z].[a-z]`

**Answer: B - `\\w\\.\\w`**

Explanation: `\\.` represents a literal period. An unescaped `.` is a wildcard.

---

**Q38. What is the output?**

```java
String s = "hello";
System.out.println(s.matches("^hello$"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: `^` represents the beginning and `$` represents the end of the input.

---

**Q39. What is the output?**

```java
String s = "hello123";
System.out.println(s.matches("hello"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: B - false**

Explanation: `String.matches()` checks the entire string. It does not merely search for a matching substring.

---

**Q40. Which pattern accepts a string containing only uppercase letters or digits?**

A. `[A-Z0-9]+`
B. `[A-z0-9]+`
C. `[A-Z]+[0-9]+`
D. `\\w+`

**Answer: A - `[A-Z0-9]+`**

Explanation: The character class allows uppercase letters and digits in any order. `+` requires at least one character.

---

## Questions 41-50

**Q41. What is the output?**

```java
String s = "123";
System.out.println(s.matches("\\d{2,}"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: `{2,}` means at least two occurrences. The string contains three digits.

---

**Q42. Which string matches `[^a-z]+`?**

A. `hello`
B. `HELLO123`
C. `Hello`
D. `hello123`

**Answer: B - HELLO123**

Explanation: `[^a-z]` accepts every character except lowercase letters. `+` requires one or more such characters.

---

**Q43. What is the output?**

```java
String s = "a1b2c3";
System.out.println(s.matches("([a-z][0-9])+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: The group `[a-z][0-9]` represents one lowercase letter followed by one digit. `+` repeats the group.

---

**Q44. What is the output?**

```java
String s = "12345";
System.out.println(s.matches("\\d{1,3}"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: B - false**

Explanation: `{1,3}` allows only one to three digits. The input has five digits.

---

**Q45. Which pattern matches an optional minus sign followed by one or more digits?**

A. `-\\d+`
B. `-?\\d+`
C. `- *\\d+`
D. `\\D+`

**Answer: B - `-?\\d+`**

Explanation:

- `-` represents a literal minus sign.
- `?` makes it optional.
- `\\d+` requires one or more digits.

---

**Q46. What is the output?**

```java
String s = "abc123";
System.out.println(s.matches("[a-z]{3}\\d{3}"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: Exactly three lowercase letters followed by exactly three digits.

---

**Q47. Which string matches `\\w{3,5}`?**

A. `ab`
B. `abc`
C. `abcdef`
D. `ab@c`

**Answer: B - abc**

Explanation: The pattern accepts 3 to 5 word characters. `@` is not a word character.

---

**Q48. What is the output?**

```java
String s = "Java\n";
System.out.println(s.matches("Java."));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: B - false**

Explanation: By default, `.` does not match a line terminator such as `\n`. Also, `matches()` checks the entire string.

---

**Q49. What is the output?**

```java
String s = "abc";
System.out.println(s.matches("[a-z]*"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation: `[a-z]` matches lowercase letters, and `*` allows zero or more occurrences.

---

**Q50. What is the output?**

```java
String s = "AB123xyz";
System.out.println(s.matches("[A-Z]+\\d+[a-z]+"));
```

A. `true`
B. `false`
C. Compilation error
D. Runtime exception

**Answer: A - true**

Explanation:

- `[A-Z]+` matches `AB`.
- `\\d+` matches `123`.
- `[a-z]+` matches `xyz`.

The complete string follows the required sequence.

---

## Quick revision: Java regex symbols

| Regex | Meaning |
|---|---|
| `\\w` | Word character: letter, digit, underscore |
| `\\W` | Non-word character |
| `\\d` | Digit |
| `\\D` | Non-digit |
| `\\s` | Whitespace |
| `\\S` | Non-whitespace |
| `[a-z]` | Lowercase letter |
| `[A-Z]` | Uppercase letter |
| `[0-9]` | Digit |
| `[^a-z]` | Anything except lowercase letters |
| `.` | Any character except line terminators by default |
| `*` | Zero or more |
| `+` | One or more |
| `?` | Zero or one |
| `{n}` | Exactly n occurrences |
| `{n,m}` | Between n and m occurrences |
| `()` | Grouping |
| `|` | OR |
| `^` | Beginning |
| `$` | End |
| `\\.` | Literal dot |

**Important exam point:** In Java source code, write `\\w`, not `\w`, because the backslash must be escaped inside a Java string literal. Also, `String.matches()` always checks the complete string.

### ChatGPT

# Java I/O Streams - 50 MCQs

(Quiz 1 of 3) (Questions 1-20 of 50)

This quiz covers **Byte Streams, Character Streams, and Buffered Streams** in Java. Questions include conceptual MCQs, code-output questions, stream selection, and tricky exam scenarios.

## Java I/O Streams - Advanced MCQ Quiz

### 1. Which Java I/O classes are primarily used to read and write raw binary data such as images and PDF files?

- A. FileReader and FileWriter  
Feedback: These are character-oriented classes designed for text data.
- B. FileInputStream and FileOutputStream  
Feedback: These byte-oriented classes read and write raw bytes.
- C. BufferedReader and BufferedWriter  
Feedback: These classes buffer character data rather than raw binary data.
- D. PrintReader and PrintWriter  
Feedback: PrintWriter writes formatted text; PrintReader is not a standard Java class.

Correct answers: B

Hint: Think about whether the stream processes bytes or characters.

### 2. Which class is designed to read characters from a text file?

- A. FileInputStream  
Feedback: FileInputStream reads bytes, not decoded characters.
- B. FileReader  
Feedback: FileReader is a character stream used to read text files.
- C. FileOutputStream  
Feedback: FileOutputStream writes bytes.
- D. BufferedOutputStream  
Feedback: BufferedOutputStream buffers byte output.

Correct answers: B

Hint: Look for the character-oriented counterpart of FileInputStream.

### 3. What does InputStream.read() return when the end of the stream is reached?

- A. 0  
Feedback: Zero can be a valid byte value and does not indicate EOF.
- B. -1  
Feedback: The read method returns -1 to indicate end of stream.
- C. null  
Feedback: The method returns an int, not null.
- D. IOException  
Feedback: EOF is normally indicated by -1, not by an exception.

Correct answers: B

Hint: The return type is int so it can represent all byte values plus a special marker.

### 4. What is the output of this code?

```java
String s = "ABC";
byte[] b = s.getBytes();
System.out.println(b.length);
```

- A. 2  
Feedback: There are three ASCII-compatible characters in the string.
- B. 3  
Feedback: Each of these three characters occupies one byte in the default UTF-8-compatible encoding.
- C. 6  
Feedback: These characters do not require two bytes each in UTF-8.
- D. Compilation error  
Feedback: String.getBytes() is a valid method returning a byte array.

Correct answers: B

Hint: Consider the UTF-8 encoding size of each uppercase English letter.

### 5. Which class reads a line of text efficiently using an internal character buffer?

- A. FileInputStream  
Feedback: This reads bytes and does not provide readLine().
- B. BufferedReader  
Feedback: BufferedReader buffers character input and provides readLine().
- C. BufferedOutputStream  
Feedback: This buffers byte output.
- D. FileOutputStream  
Feedback: This writes bytes rather than reading text lines.

Correct answers: B

Hint: Look for the reader class that provides readLine().

### 6. What is the output?

```java
String s = "Java";
char[] c = s.toCharArray();
System.out.println(c[2]);
```

- A. J  
Feedback: Index 0 contains J.
- B. a  
Feedback: Index 1 contains a.
- C. v  
Feedback: Index 2 contains v.
- D. Java  
Feedback: The expression accesses one character, not the whole array.

Correct answers: C

Hint: Java arrays use zero-based indexing.

### 7. FileInputStream.read() returns an int so that it can represent byte values from 0 to 255 and the EOF marker -1.

- true. True  
Feedback: The int return type represents all unsigned byte values and the separate -1 EOF marker.
- false. False  
Feedback: The statement correctly describes why read() returns int rather than byte.

Correct answers: true

Hint: Consider how EOF can be distinguished from a valid byte value.

### 8. What does the following code print?

```java
String s = "Hello";
byte[] arr = s.getBytes();
System.out.println(arr[0]);
```

- A. H  
Feedback: The array element is a byte, so println prints its numeric value.
- B. 72  
Feedback: The UTF-8/ASCII-compatible byte value of uppercase H is 72.
- C. 0  
Feedback: The first byte represents H, not a zero byte.
- D. 5  
Feedback: Five is the string length, not the first byte value.

Correct answers: B

Hint: Remember the numeric character encoding value of uppercase H.

### 9. Which constructor opens a FileOutputStream in append mode?

- A. new FileOutputStream(file)  
Feedback: This constructor truncates an existing file rather than appending.
- B. new FileOutputStream(file, true)  
Feedback: The boolean true enables append mode.
- C. new FileOutputStream(true, file)  
Feedback: The constructor argument order is incorrect.
- D. new FileOutputStream(file, false)  
Feedback: False disables append mode and overwrites existing content.

Correct answers: B

Hint: The append flag is a boolean constructor argument.

### 10. What is the main purpose of BufferedInputStream?

- A. Convert bytes into characters  
Feedback: Character decoding is not its primary responsibility.
- B. Buffer byte input to reduce underlying read operations  
Feedback: It reads chunks into an internal buffer, reducing direct access to the underlying source.
- C. Write formatted text  
Feedback: It is an input stream, not a formatted text writer.
- D. Automatically encrypt input data  
Feedback: It does not provide encryption.

Correct answers: B

Hint: Think about how buffering improves I/O efficiency.

### 11. What is the output?

```java
String s = "Java";
char[] c = s.toCharArray();
System.out.println(c.length);
```

- A. 3  
Feedback: The string contains four characters, not three.
- B. 4  
Feedback: The character array contains one element for each character.
- C. 5  
Feedback: The array length is not five.
- D. Compilation error  
Feedback: toCharArray() is a valid String method.

Correct answers: B

Hint: Count the characters in the string.

### 12. Which of the following are character-based Java I/O classes? Select every correct answer.

- A. FileReader  
Feedback: FileReader extends Reader and processes characters.
- B. FileWriter  
Feedback: FileWriter extends Writer and writes characters.
- C. FileInputStream  
Feedback: FileInputStream is byte-oriented.
- D. BufferedReader  
Feedback: BufferedReader is a character-oriented buffered reader.

Correct answers: A, B, D

Hint: Reader and Writer are the two major character-stream base classes.

### 13. Which method of BufferedReader reads one complete line and returns null when no more lines exist?

- A. read()  
Feedback: read() reads a single character and returns an int.
- B. readLine()  
Feedback: readLine() returns a line as a String, or null at EOF.
- C. nextLine()  
Feedback: nextLine() belongs to Scanner, not BufferedReader.
- D. readAll()  
Feedback: BufferedReader does not define a standard readAll() method.

Correct answers: B

Hint: This method returns a String rather than an integer.

### 14. What is the output?

```java
String s = "Hi";
System.out.println(s.length());
```

- A. 1  
Feedback: The string has two characters.
- B. 2  
Feedback: The length of the string Hi is two.
- C. 3  
Feedback: There are not three characters.
- D. Compilation error  
Feedback: String.length() is a valid method.

Correct answers: B

Hint: Count H and i.

### 15. Closing a BufferedReader also closes the underlying Reader from which it was constructed.

- true. True  
Feedback: Closing a buffered wrapper closes its underlying reader as part of the close chain.
- false. False  
Feedback: The underlying reader is closed when the BufferedReader is closed.

Correct answers: true

Hint: Consider how wrapper streams manage their underlying resources.

### 16. What does BufferedWriter.newLine() do?

- A. Writes the literal characters backslash and n  
Feedback: It writes the platform-specific line separator, not those two literal characters.
- B. Writes a platform-specific line separator  
Feedback: newLine() writes the line separator appropriate to the current platform.
- C. Closes the writer  
Feedback: close() closes the writer; newLine() only writes a line separator.
- D. Flushes and deletes the buffer  
Feedback: It writes a line separator and does not delete the buffer.

Correct answers: B

Hint: Different operating systems may use different line-ending sequences.

### 17. What happens when this code executes?

```java
FileOutputStream fos = new FileOutputStream("a.txt");
fos.write(65);
fos.close();
```

- A. Writes the text 65  
Feedback: write(int) writes the low-order byte, not the decimal text representation.
- B. Writes the byte whose value is 65  
Feedback: The low-order eight bits of 65 are written to the file.
- C. Writes the character A using a Writer  
Feedback: This is a byte stream; it writes byte value 65.
- D. Throws an exception because write accepts byte[] only  
Feedback: OutputStream provides write(int) as well as write(byte[]).

Correct answers: B

Hint: OutputStream.write(int) writes only the lowest eight bits.

### 18. Which statement about FileReader is most accurate?

- A. It reads raw binary data without decoding  
Feedback: FileReader is character-oriented and decodes bytes into characters.
- B. It reads characters from a file using a character encoding  
Feedback: FileReader is a character stream that decodes file bytes into characters.
- C. It writes characters to a file  
Feedback: FileWriter is used for writing characters.
- D. It is a subclass of InputStream  
Feedback: FileReader belongs to the Reader class hierarchy.

Correct answers: B

Hint: Compare the Reader and InputStream class hierarchies.

### 19. What is the output?

```java
String s = "ABC";
System.out.println((int)s.charAt(1));
```

- A. 65  
Feedback: 65 is the character code for A at index 0.
- B. 66  
Feedback: The character at index 1 is B, whose numeric value is 66.
- C. 67  
Feedback: 67 is the character code for C at index 2.
- D. 1  
Feedback: The index is 1, but the code prints the numeric value of the character.

Correct answers: B

Hint: Use zero-based indexing and the character code of B.

### 20. Which statement correctly describes flush() for an output stream or writer?

- A. It closes the stream permanently  
Feedback: close() closes the stream; flush() does not.
- B. It forces buffered output to be sent to the underlying destination  
Feedback: flush() pushes buffered output onward without closing the stream.
- C. It clears the file contents  
Feedback: flush() does not erase existing file contents.
- D. It reads remaining input  
Feedback: flush() is an output operation, not an input operation.

Correct answers: B

Hint: Think about output that is waiting in an internal buffer.

After completing these 20, the next quiz will contain questions 21-40, followed by the final 10 questions.

### ChatGPT

# Java Enum - 50 Advanced MCQs

(50 Questions) (Java 5+ concepts)

Topics covered:

1. Enum creation and declaration
2. `values()` and `ordinal()`
3. `switch` with enum
4. `if-else` with enum
5. Enum traversal using enhanced `for` loop
6. Enum constructors, instance variables and methods
7. Output-based and tricky mixed questions

**Quiz instruction:** Attempt all 50 questions first. The answer key is at the end so you can test yourself without seeing the answers immediately.

## Section 1 - Enum creation and basics (Q1-Q10)

**Q1. Which is the correct way to declare an enum in Java?**

A.

```java
class Day enum { MON, TUE }
```

B.

```java
enum Day { MON, TUE, WED }
```

C.

```java
Enum Day = { MON, TUE }
```

D.

```java
enum class Day { MON, TUE }
```

**Q2. What is the output?**

```java
enum Color {
    RED, GREEN, BLUE
}

public class Main {
    public static void main(String args) {
        Color c = Color.GREEN;
        System.out.println(c);
    }
}
```

A. `1`

B. `GREEN`

C. `Color.GREEN`

D. Compilation error

**Q3. Which statement about enum constants is correct?**

A. Enum constants are ordinary strings.

B. Enum constants are implicitly public, static and final.

C. Enum constants can be modified after declaration.

D. Enum constants must be declared inside a constructor.

**Q4. What is the output?**

```java
enum Level {
    LOW, MEDIUM, HIGH
}

public class Main {
    public static void main(String args) {
        Level l = Level.HIGH;
        System.out.println(l == Level.HIGH);
    }
}
```

A. `true`

B. `false`

C. `HIGH`

D. Compilation error

**Q5. Which statement correctly assigns an enum constant to a variable?**

A.

```java
String day = Day.MONDAY;
```

B.

```java
Day day = MONDAY;
```

C.

```java
Day day = Day.MONDAY;
```

D.

```java
enum day = Day.MONDAY;
```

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

**Q7. What is the output?**

```java
enum Status {
    ACTIVE, INACTIVE
}

public class Main {
    public static void main(String args) {
        Status s = Status.ACTIVE;
        s = Status.INACTIVE;
        System.out.println(s);
    }
}
```

A. `ACTIVE`

B. `INACTIVE`

C. `1`

D. Compilation error

**Q8. Which statement is invalid?**

```java
enum Browser {
    CHROME, FIREFOX, EDGE
}
```

A.

```java
Browser b = Browser.CHROME;
```

B.

```java
Browser b = Browser.EDGE;
```

C.

```java
Browser b = null;
```

D.

```java
Browser b = "CHROME";
```

**Q9. What is the output?**

```java
enum Size {
    SMALL, MEDIUM, LARGE
}

public class Main {
    public static void main(String args) {
        Size s1 = Size.SMALL;
        Size s2 = Size.SMALL;

        System.out.println(s1 == s2);
    }
}
```

A. `true`

B. `false`

C. Compilation error

D. Runtime exception

**Q10. Which statement about enum declaration is correct?**

A. An enum can extend another class.

B. An enum can implement an interface.

C. An enum cannot contain methods.

D. An enum cannot have constructors.

## Section 2 - `values()` and `ordinal()` (Q11-Q20)

**Q11. What does `values()` return?**

```java
enum Day {
    MON, TUE, WED, THU
}
```

A. `String`

B. `int`

C. An array of the enum type

D. An ArrayList

**Q12. What is the output?**

```java
enum Day {
    MON, TUE, WED, THU
}

public class Main {
    public static void main(String args) {
        System.out.println(Day.values().length);
    }
}
```

A. `3`

B. `4`

C. `0`

D. Compilation error

**Q13. What is the output?**

```java
enum Month {
    JAN, FEB, MAR, APR
}

public class Main {
    public static void main(String args) {
        System.out.println(Month.MAR.ordinal());
    }
}
```

A. `2`

B. `3`

C. `MAR`

D. `1`

**Q14. What is the output?**

```java
enum Traffic {
    RED, YELLOW, GREEN
}

public class Main {
    public static void main(String args) {
        System.out.println(Traffic.GREEN.ordinal());
    }
}
```

A. `1`

B. `2`

C. `3`

D. `GREEN`

**Q15. What is the output?**

```java
enum Subject {
    JAVA, PYTHON, SQL, HTML
}

public class Main {
    public static void main(String args) {
        Subject arr = Subject.values();
        System.out.println(arr[1]);
    }
}
```

A. `JAVA`

B. `PYTHON`

C. `1`

D. Compilation error

**Q16. What is the output?**

```java
enum Week {
    MON, TUE, WED, THU, FRI
}

public class Main {
    public static void main(String args) {
        for (Week w : Week.values()) {
            System.out.print(w.ordinal() + " ");
        }
    }
}
```

A. `1 2 3 4 5`

B. `0 1 2 3 4`

C. `MON TUE WED THU FRI`

D. `0 1 2 3 5`

**Q17. What is the output?**

```java
enum Animal {
    DOG, CAT, LION
}

public class Main {
    public static void main(String args) {
        System.out.println(Animal.values()[2]);
    }
}
```

A. `DOG`

B. `CAT`

C. `LION`

D. `2`

**Q18. What happens here?**

```java
enum Level {
    LOW, MEDIUM, HIGH
}

public class Main {
    public static void main(String args) {
        System.out.println(Level.HIGH.ordinal() + 1);
    }
}
```

A. `2`

B. `3`

C. `4`

D. Compilation error

**Q19. What is the output?**

```java
enum Status {
    NEW, PROCESSING, COMPLETED
}

public class Main {
    public static void main(String args) {
        Status arr = Status.values();
        arr[0] = Status.COMPLETED;

        System.out.println(Status.values()[0]);
    }
}
```

A. `COMPLETED`

B. `NEW`

C. `PROCESSING`

D. Runtime exception

**Q20. Which statement is correct about `ordinal()`?**

A. It returns the name of the enum constant.

B. It returns the zero-based position of the enum constant.

C. It returns the number of enum constants.

D. It returns the memory address of the constant.

## Section 3 - Enum with switch and if-else (Q21-Q30)

**Q21. What is the output?**

```java
enum Day {
    MON, TUE, WED
}

public class Main {
    public static void main(String args) {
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
    }
}
```

A. `Monday`

B. `Tuesday`

C. `Other`

D. Compilation error

**Q22. What is the output?**

```java
enum Color {
    RED, GREEN, BLUE
}

public class Main {
    public static void main(String args) {
        Color c = Color.RED;

        switch (c) {
            case RED:
                System.out.print("A");
            case GREEN:
                System.out.print("B");
            case BLUE:
                System.out.print("C");
        }
    }
}
```

A. `A`

B. `AB`

C. `ABC`

D. Compilation error

**Q23. Which is the correct syntax for an enum constant inside a traditional switch statement?**

A. `case Color.RED:`

B. `case RED:`

C. `case "RED":`

D. `case 0:`

**Q24. What is the output?**

```java
enum Role {
    ADMIN, USER, GUEST
}

public class Main {
    public static void main(String args) {
        Role r = Role.USER;

        if (r == Role.ADMIN) {
            System.out.println("Admin");
        } else if (r == Role.USER) {
            System.out.println("User");
        } else {
            System.out.println("Guest");
        }
    }
}
```

A. `Admin`

B. `User`

C. `Guest`

D. Compilation error

**Q25. What is the output?**

```java
enum Grade {
    A, B, C, D
}

public class Main {
    public static void main(String args) {
        Grade g = Grade.C;

        if (g.ordinal() > 1) {
            System.out.println("Pass");
        } else {
            System.out.println("Fail");
        }
    }
}
```

A. `Pass`

B. `Fail`

C. `C`

D. Compilation error

**Q26. What happens when this code executes?**

```java
enum Day {
    MON, TUE, WED
}

public class Main {
    public static void main(String args) {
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
    }
}
```

A. `One`

B. `Two`

C. `Three`

D. `Other`

**Q27. What is the output?**

```java
enum Payment {
    CASH, CARD, UPI
}

public class Main {
    public static void main(String args) {
        Payment p = Payment.UPI;

        if (p != Payment.CASH) {
            System.out.println("Digital or card");
        } else {
            System.out.println("Cash");
        }
    }
}
```

A. `Cash`

B. `Digital or card`

C. `UPI`

D. Compilation error

**Q28. What is the output?**

```java
enum Mode {
    ON, OFF
}

public class Main {
    public static void main(String args) {
        Mode m = Mode.ON;

        switch (m) {
            case ON:
                System.out.println(1);
                break;
            default:
                System.out.println(0);
        }
    }
}
```

A. `0`

B. `1`

C. `ON`

D. Compilation error

**Q29. Which statement about enum switch cases is correct?**

A. Enum cases must use quoted String values.

B. Enum cases use the constant name without the enum type prefix.

C. Enum cases must use ordinal numbers.

D. Enum types cannot be used in switch statements.

**Q30. What is the output?**

```java
enum Result {
    PASS, FAIL
}

public class Main {
    public static void main(String args) {
        Result r = Result.FAIL;

        if (r == Result.PASS || r == Result.FAIL) {
            System.out.println("Valid");
        } else {
            System.out.println("Invalid");
        }
    }
}
```

A. `Valid`

B. `Invalid`

C. `FAIL`

D. Compilation error

## Section 4 - Enum traversal and loops (Q31-Q40)

**Q31. What is the output?**

```java
enum Day {
    MON, TUE, WED
}

public class Main {
    public static void main(String args) {
        for (Day d : Day.values()) {
            System.out.print(d + " ");
        }
    }
}
```

A. `0 1 2`

B. `MON TUE WED`

C. `MON TUE`

D. Compilation error

**Q32. What is the output?**

```java
enum Number {
    ONE, TWO, THREE, FOUR
}

public class Main {
    public static void main(String args) {
        for (int i = 0; i < Number.values().length; i++) {
            System.out.print(Number.values()[i].ordinal() + " ");
        }
    }
}
```

A. `1 2 3 4`

B. `0 1 2 3`

C. `ONE TWO THREE FOUR`

D. `0 1 2 4`

**Q33. What is the output?**

```java
enum Color {
    RED, GREEN, BLUE, YELLOW
}

public class Main {
    public static void main(String args) {
        for (Color c : Color.values()) {
            if (c.ordinal() % 2 == 0) {
                System.out.print(c + " ");
            }
        }
    }
}
```

A. `RED GREEN`

B. `GREEN YELLOW`

C. `RED BLUE`

D. `BLUE YELLOW`

**Q34. What is the output?**

```java
enum Size {
    SMALL, MEDIUM, LARGE
}

public class Main {
    public static void main(String args) {
        for (Size s : Size.values()) {
            System.out.print(s.ordinal() + 1 + " ");
        }
    }
}
```

A. `0 1 2`

B. `1 2 3`

C. `SMALL MEDIUM LARGE`

D. Compilation error

**Q35. What is the output?**

```java
enum Browser {
    CHROME, FIREFOX, EDGE, SAFARI
}

public class Main {
    public static void main(String args) {
        for (int i = Browser.values().length - 1; i >= 0; i--) {
            System.out.print(Browser.values()[i] + " ");
        }
    }
}
```

A. `CHROME FIREFOX EDGE SAFARI`

B. `SAFARI EDGE FIREFOX CHROME`

C. `EDGE FIREFOX CHROME SAFARI`

D. Compilation error

**Q36. What is the output?**

```java
enum Level {
    LOW, MEDIUM, HIGH
}

public class Main {
    public static void main(String args) {
        int count = 0;

        for (Level l : Level.values()) {
            if (l.ordinal() >= 1) {
                count++;
            }
        }

        System.out.println(count);
    }
}
```

A. `1`

B. `2`

C. `3`

D. `0`

**Q37. What is the output?**

```java
enum Day {
    MON, TUE, WED, THU, FRI
}

public class Main {
    public static void main(String args) {
        for (Day d : Day.values()) {
            if (d == Day.WED) {
                break;
            }
            System.out.print(d + " ");
        }
    }
}
```

A. `MON TUE`

B. `MON TUE WED`

C. `WED THU FRI`

D. `MON TUE WED THU FRI`

**Q38. What is the output?**

```java
enum Color {
    RED, GREEN, BLUE
}

public class Main {
    public static void main(String args) {
        for (Color c : Color.values()) {
            if (c == Color.GREEN) {
                continue;
            }
            System.out.print(c + " ");
        }
    }
}
```

A. `RED GREEN BLUE`

B. `GREEN`

C. `RED BLUE`

D. `BLUE`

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

**Q40. What is the output?**

```java
enum Status {
    NEW, IN_PROGRESS, DONE
}

public class Main {
    public static void main(String args) {
        int sum = 0;

        for (Status s : Status.values()) {
            sum += s.ordinal();
        }

        System.out.println(sum);
    }
}
```

A. `3`

B. `6`

C. `2`

D. `0`

## Section 5 - Enum constructors, variables and mixed questions (Q41-Q50)

**Q41. What is the output?**

```java
enum Traffic {
    RED(10), GREEN(20), YELLOW(30);

    int time;

    Traffic(int time) {
        this.time = time;
    }
}

public class Main {
    public static void main(String args) {
        System.out.println(Traffic.GREEN.time);
    }
}
```

A. `10`

B. `20`

C. `30`

D. Compilation error

**Q42. What is the output?**

```java
enum Season {
    SUMMER(40), WINTER(20), RAINY(30);

    int temperature;

    Season(int temperature) {
        this.temperature = temperature;
    }
}

public class Main {
    public static void main(String args) {
        Season s = Season.WINTER;
        System.out.println(s.temperature + 5);
    }
}
```

A. `20`

B. `25`

C. `30`

D. Compilation error

**Q43. What is the output?**

```java
enum Employee {
    DEV(1000), TESTER(2000), MANAGER(3000);

    int salary;

    Employee(int salary) {
        this.salary = salary;
    }
}

public class Main {
    public static void main(String args) {
        for (Employee e : Employee.values()) {
            System.out.print(e.salary / 1000 + " ");
        }
    }
}
```

A. `1 2 3`

B. `1000 2000 3000`

C. `0 1 2`

D. Compilation error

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

public class Main {
    public static void main(String args) {
        System.out.println(Operation.SUBTRACT.calculate(10, 4));
    }
}
```

A. `14`

B. `6`

C. `10`

D. Compilation error

**Q45. What happens here?**

```java
enum Status {
    ACTIVE, INACTIVE;

    Status() {
        System.out.println("Constructor");
    }
}

public class Main {
    public static void main(String args) {
        Status s = Status.ACTIVE;
    }
}
```

A. Prints `Constructor` once.

B. Prints `Constructor` twice.

C. Prints nothing.

D. Compilation error.

**Q46. What is the output?**

```java
enum Product {
    MOBILE(100), LAPTOP(200), TABLET(300);

    int price;

    Product(int price) {
        this.price = price;
    }
}

public class Main {
    public static void main(String args) {
        Product p = Product.LAPTOP;

        if (p.price > 150) {
            System.out.println("Expensive");
        } else {
            System.out.println("Cheap");
        }
    }
}
```

A. `Cheap`

B. `Expensive`

C. `200`

D. Compilation error

**Q47. What is the output?**

```java
enum Account {
    SAVINGS(1), CURRENT(2);

    int code;

    Account(int code) {
        this.code = code;
    }
}

public class Main {
    public static void main(String args) {
        Account a = Account.SAVINGS;

        switch (a) {
            case SAVINGS:
                System.out.println(a.code);
                break;
            case CURRENT:
                System.out.println(a.code);
                break;
        }
    }
}
```

A. `0`

B. `1`

C. `2`

D. Compilation error

**Q48. What is the output?**

```java
enum Vehicle {
    CAR(4), BIKE(2), BUS(6);

    int wheels;

    Vehicle(int wheels) {
        this.wheels = wheels;
    }
}

public class Main {
    public static void main(String args) {
        int total = 0;

        for (Vehicle v : Vehicle.values()) {
            total += v.wheels;
        }

        System.out.println(total);
    }
}
```

A. `10`

B. `12`

C. `14`

D. `6`

**Q49. What is the output?**

```java
enum Course {
    JAVA(5), PYTHON(3), SQL(4);

    int duration;

    Course(int duration) {
        this.duration = duration;
    }
}

public class Main {
    public static void main(String args) {
        Course c = Course.PYTHON;

        System.out.println(c.ordinal() + c.duration);
    }
}
```

A. `3`

B. `4`

C. `5`

D. `6`

**Q50. What is the output?**

```java
enum Payment {
    CASH(100), CARD(200), UPI(300);

    int amount;

    Payment(int amount) {
        this.amount = amount;
    }
}

public class Main {
    public static void main(String args) {
        int total = 0;

        for (Payment p : Payment.values()) {
            if (p.ordinal() % 2 == 0) {
                total += p.amount;
            }
        }

        System.out.println(total);
    }
}
```

A. `100`

B. `200`

C. `400`

D. `600`

---

## Answer key

**Reveal answer key**

## Important exam revision

| Concept | Remember |
| --- | --- |
| `enum` | Defines a fixed set of constants |
| `values()` | Returns an array of enum constants |
| `ordinal()` | Returns zero-based position |
| `name()` | Returns the exact enum constant name |
| `switch` | Use constant names in traditional case labels |
| `if` | Compare enum constants using `==` |
| Enhanced for | `for (Day d : Day.values())` |
| Constructor | Cannot be public or protected |
| Instance variable | Each enum constant has its own associated value |
| `null` | Can be assigned to an enum variable, but cannot be switched on |

**Important:** `ordinal()` is the declaration position, not a business code. If an enum has a custom field such as `price`, `code`, or `duration`, use that field instead of relying on ordinal positions.

### ChatGPT

# Java I/O - Remaining 30 MCQs (Questions 21-50)

These continue the Byte Streams, Character Streams, and Buffered Streams quiz. The questions focus on **tricky code, file operations, output prediction, exceptions, buffering, and stream behaviour**.

**Assumptions:** Java 8+, each code snippet is independent, and any file contents are explicitly stated. Where a question modifies a file, assume the operation succeeds unless the question asks about an exception.

## Part 1: Byte streams - Questions 21-30

**Q21. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] data = {65, 66, 67};

        ByteArrayInputStream in = new ByteArrayInputStream(data);

        int a = in.read();
        int b = in.read();

        System.out.println((char) a);
        System.out.println(in.read());
        System.out.println((char) b);
    }
}
```

A)

```text
A
B
C
```

B)

```text
A
67
B
```

C)

```text
65
66
67
```

D)

```text
A
67
C
```

**Q22. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] data = {10, 20, 30};

        ByteArrayInputStream in = new ByteArrayInputStream(data);

        System.out.println(in.read());
        in.skip(1);
        System.out.println(in.read());
        System.out.println(in.read());
    }
}
```

A)

```text
10
20
30
```

B)

```text
10
30
-1
```

C)

```text
10
30
```

D)

```text
10
20
-1
```

**Q23. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        ByteArrayOutputStream out = new ByteArrayOutputStream();

        out.write(65);
        out.write(66);
        out.write(67);

        byte[] result = out.toByteArray();

        for (byte b : result) {
            System.out.print((char) b);
        }
    }
}
```

A) `656667`

B) `ABC`

C) `65 66 67`

D) Compilation error

**Q24. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        ByteArrayOutputStream out = new ByteArrayOutputStream();

        out.write(300);

        System.out.println(out.toByteArray()[0]);
    }
}
```

A) `300`

B) `44`

C) `255`

D) Runtime exception

**Q25. What happens here?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] data = {65, 66};

        ByteArrayInputStream in = new ByteArrayInputStream(data);

        in.close();

        System.out.println(in.read());
    }
}
```

A) `-1`

B) `65`

C) IOException

D) Compilation error

**Q26. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] data = {(byte) 200};

        ByteArrayInputStream in = new ByteArrayInputStream(data);

        int value = in.read();

        System.out.println(value);
        System.out.println((byte) value);
    }
}
```

A)

```text
-56
-56
```

B)

```text
200
-56
```

C)

```text
200
200
```

D)

```text
-56
200
```

**Q27. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] data = {1, 2, 3, 4};

        ByteArrayInputStream in = new ByteArrayInputStream(data);

        System.out.println(in.available());

        in.read();
        in.read();

        System.out.println(in.available());
    }
}
```

A)

```text
4
2
```

B)

```text
4
4
```

C)

```text
2
2
```

D)

```text
4
1
```

**Q28. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] data = {10, 20, 30, 40};

        ByteArrayInputStream in = new ByteArrayInputStream(data);

        in.mark(2);
        in.read();
        in.read();

        in.reset();

        System.out.println(in.read());
    }
}
```

A) `10`

B) `20`

C) `30`

D) IOException

**Q29. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] data = {65, 66, 67};

        ByteArrayInputStream in = new ByteArrayInputStream(data);

        int value;

        while ((value = in.read()) != -1) {
            System.out.print(value + " ");
        }
    }
}
```

A) `A B C`

B) `65 66 67`

C) `65 66 67 -1`

D) `ABC`

**Q30. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] data = {1, 2, 3};

        ByteArrayInputStream in = new ByteArrayInputStream(data);

        byte[] buffer = new byte[5];

        int count = in.read(buffer, 0, 5);

        System.out.println(count);
        System.out.println(buffer[0]);
        System.out.println(buffer[3]);
    }
}
```

A)

```text
5
1
0
```

B)

```text
3
1
0
```

C)

```text
3
1
-1
```

D)

```text
5
1
-1
```

---

## Part 2: Character streams - Questions 31-40

**Q31. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringReader reader = new StringReader("JAVA");

        System.out.println((char) reader.read());
        System.out.println((char) reader.read());

        reader.skip(1);

        System.out.println((char) reader.read());
    }
}
```

A)

```text
J
A
A
```

B)

```text
J
A
V
```

C)

```text
J
V
A
```

D)

```text
74
65
65
```

**Q32. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringWriter writer = new StringWriter();

        writer.write("Java");
        writer.append("IO");

        System.out.println(writer.toString());
    }
}
```

A) `Java`

B) `IO`

C) `JavaIO`

D) Compilation error

**Q33. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringReader reader = new StringReader("HELLO");

        char[] arr = new char[3];

        int count = reader.read(arr, 0, 3);

        System.out.println(count);
        System.out.println(new String(arr));
    }
}
```

A)

```text
3
HEL
```

B)

```text
5
HELLO
```

C)

```text
3
HELLO
```

D)

```text
-1
```

**Q34. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringReader reader = new StringReader("ABC");

        System.out.println(reader.read());

        reader.close();

        System.out.println(reader.read());
    }
}
```

A)

```text
65
66
```

B)

```text
65
-1
```

C) IOException

D) Compilation error

**Q35. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringReader reader = new StringReader("A\nB\nC");

        BufferedReader br = new BufferedReader(reader);

        System.out.println(br.readLine());
        System.out.println(br.readLine());
        System.out.println(br.readLine());
        System.out.println(br.readLine());
    }
}
```

A)

```text
A
B
C
null
```

B)

```text
A
B
C
```

C)

```text
A
B
C
-1
```

D) IOException

**Q36. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringWriter sw = new StringWriter();

        BufferedWriter bw = new BufferedWriter(sw);

        bw.write("Hello");
        bw.write("World");

        System.out.println(sw.toString());

        bw.flush();

        System.out.println(sw.toString());
    }
}
```

A)

```text
HelloWorld
HelloWorld
```

B)

```text

HelloWorld
```

C)

```text
Hello
HelloWorld
```

D) IOException

**Q37. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringReader sr = new StringReader("12345");

        BufferedReader br = new BufferedReader(sr);

        br.mark(10);

        System.out.print((char) br.read());
        System.out.print((char) br.read());

        br.reset();

        System.out.println((char) br.read());
    }
}
```

A) `123`

B) `121`

C) `121`

D) `12345`

**Q38. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringReader sr = new StringReader("ABC");

        BufferedReader br = new BufferedReader(sr);

        System.out.println(br.read());
        System.out.println(br.read());
        System.out.println(br.read());
        System.out.println(br.read());
    }
}
```

A)

```text
A
B
C
-1
```

B)

```text
65
66
67
-1
```

C)

```text
65
66
67
0
```

D) Compilation error

**Q39. What is the output?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringWriter sw = new StringWriter();

        sw.write("ABCDE", 1, 3);

        System.out.println(sw.toString());
    }
}
```

A) `ABC`

B) `BCD`

C) `CDE`

D) `ABCDE`

**Q40. What happens here?**

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        StringReader sr = new StringReader("JAVA");

        BufferedReader br = new BufferedReader(sr);

        br.close();

        System.out.println(br.readLine());
    }
}
```

A) `JAVA`

B) `null`

C) IOException

D) Compilation error

---

## Part 3: Buffered streams and file-based questions - Questions 41-50

**Q41. What is the output?**

Assume `data.txt` initially contains `ABC`.

```java
import java.io.*;
import java.nio.file.*;

public class Main {
    public static void main(String[] args) throws Exception {
        Path path = Paths.get("data.txt");

        try (BufferedWriter bw = Files.newBufferedWriter(
                path, java.nio.charset.StandardCharsets.UTF_8)) {
            bw.write("XYZ");
        }

        System.out.println(new String(
            Files.readAllBytes(path),
            java.nio.charset.StandardCharsets.UTF_8
        ));
    }
}
```

A) `ABCXYZ`

B) `ABC`

C) `XYZ`

D) IOException

**Q42. What is the output?**

Assume `data.txt` initially contains `HELLO`.

```java
import java.io.*;
import java.nio.file.*;

public class Main {
    public static void main(String[] args) throws Exception {
        Path path = Paths.get("data.txt");

        try (BufferedWriter bw = Files.newBufferedWriter(
                path,
                java.nio.charset.StandardCharsets.UTF_8,
                StandardOpenOption.APPEND)) {
            bw.write("JAVA");
        }

        System.out.println(new String(
            Files.readAllBytes(path),
            java.nio.charset.StandardCharsets.UTF_8
        ));
    }
}
```

A) `JAVA`

B) `HELLO`

C) `HELLOJAVA`

D) `JAVAHELLO`

**Q43. What is the output?**

Assume `data.txt` contains these three lines:

```text
Apple
Banana
Cherry
```

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(new FileReader("data.txt"));

        String line;

        while ((line = br.readLine()) != null) {
            System.out.print(line.charAt(0));
        }

        br.close();
    }
}
```

A) `AppleBananaCherry`

B) `ABC`

C) `A B C`

D) `null`

**Q44. What is the output?**

Assume `data.txt` contains `ABCDE`.

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        try (FileReader fr = new FileReader("data.txt")) {
            BufferedReader br = new BufferedReader(fr);

            System.out.println(br.read());
            System.out.println(br.readLine());
        }
    }
}
```

A)

```text
65
BCDE
```

B)

```text
A
BCDE
```

C)

```text
65
ABCDE
```

D) IOException

**Q45. What is the output?**

Assume `data.txt` initially contains `OLD`.

```java
import java.io.*;
import java.nio.file.*;

public class Main {
    public static void main(String[] args) throws Exception {
        try (FileOutputStream fos =
                new FileOutputStream("data.txt", true)) {
            fos.write("NEW".getBytes("UTF-8"));
        }

        System.out.println(new String(
            Files.readAllBytes(Paths.get("data.txt")),
            "UTF-8"
        ));
    }
}
```

A) `NEW`

B) `OLD`

C) `OLDNEW`

D) `NEWOLD`

**Q46. What is the output?**

Assume `data.txt` contains `ABCDE`.

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        try (BufferedInputStream bis = new BufferedInputStream(
                new FileInputStream("data.txt"))) {

            System.out.println((char) bis.read());

            bis.mark(10);

            System.out.println((char) bis.read());
            System.out.println((char) bis.read());

            bis.reset();

            System.out.println((char) bis.read());
        }
    }
}
```

A)

```text
A
B
C
B
```

B)

```text
A
B
C
D
```

C)

```text
A
B
C
A
```

D) IOException

**Q47. What is the output?**

Assume `data.txt` contains `HELLO`.

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        try (BufferedInputStream bis = new BufferedInputStream(
                new FileInputStream("data.txt"))) {

            byte[] arr = new byte[2];

            int count = bis.read(arr);

            System.out.println(count);
            System.out.println(new String(arr, "UTF-8"));
        }
    }
}
```

A)

```text
5
HELLO
```

B)

```text
2
HE
```

C)

```text
2
HE
```

D)

```text
5
HE
```

**Q48. What is the output?**

Assume `data.txt` initially contains `A`.

```java
import java.io.*;
import java.nio.file.*;

public class Main {
    public static void main(String[] args) throws Exception {
        try (FileOutputStream fos =
                new FileOutputStream("data.txt")) {

            BufferedOutputStream bos = new BufferedOutputStream(fos);

            bos.write('B');
            bos.write('C');

            bos.flush();
        }

        System.out.println(new String(
            Files.readAllBytes(Paths.get("data.txt")),
            "UTF-8"
        ));
    }
}
```

A) `ABC`

B) `A`

C) `BC`

D) Empty output

**Q49. What happens here?**

Assume `data.txt` contains `JAVA`.

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(
                new FileReader("data.txt"));

        br.close();

        System.out.println(br.readLine());
    }
}
```

A) Prints `JAVA`

B) Prints `null`

C) Throws IOException

D) Prints an empty line

**Q50. What is the output?**

Assume `data.txt` contains `ABCDE`.

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        try (BufferedReader br = new BufferedReader(
                new FileReader("data.txt"))) {

            br.mark(10);

            System.out.print((char) br.read());
            System.out.print((char) br.read());

            br.skip(2);

            br.reset();

            System.out.println((char) br.read());
        }
    }
}
```

A) `ABE`

B) `ABA`

C) `ABC`

D) `AB A`

## Answer key with explanations

Questions 37 and 47 have duplicate answer choices in the question list. Their correct outputs are clarified below.

| Q | Answer | Explanation |
| --- | --- | --- |
| 21 | B | `read()` returns integer byte values. The reads produce `A`, `67`, then `B`. |
| 22 | B | `skip(1)` skips byte `20`; the next read returns `30`, then EOF (`-1`). |
| 23 | B | `ByteArrayOutputStream` stores the bytes representing `ABC`. |
| 24 | B | `write(300)` stores only the lowest 8 bits: `300 % 256 = 44`. |
| 25 | B | `ByteArrayInputStream.close()` has no effect; reading still works. |
| 26 | B | `read()` returns an unsigned value (`200`); casting it to `byte` produces `-56`. |
| 27 | A | `available()` reports remaining bytes: initially 4, then 2. |
| 28 | A | `reset()` moves the stream back to its marked position, so the next byte is `10`. |
| 29 | B | `read()` returns integer byte values, not characters. |
| 30 | B | Only 3 bytes are available; the remaining array positions retain their default value `0`. |
| 31 | A | Reads `J`, `A`, skips `V`, then reads `A`. |
| 32 | C | `append("IO")` adds to the existing string `Java`. |
| 33 | A | Three characters are read into the array: `HEL`. |
| 34 | C | Reading a closed `StringReader` throws `IOException`. |
| 35 | A | `readLine()` returns `null` when no more lines remain. |
| 36 | B | Buffered characters are not sent to the underlying writer until `flush()` or `close()`. |
| 37 | - | Correct output: `ABA`. `reset()` returns to the marked position. |
| 38 | B | `BufferedReader.read()` returns integer character codes: 65, 66, 67, then -1. |
| 39 | B | `write("ABCDE", 1, 3)` writes three characters starting at index 1: `BCD`. |
| 40 | C | Reading from a closed `BufferedReader` throws `IOException`. |
| 41 | C | Default `newBufferedWriter` options truncate the existing file. |
| 42 | C | `APPEND` adds `JAVA` to the existing `HELLO`. |
| 43 | B | The first character of each line is printed: `ABC`. |
| 44 | A | `read()` consumes `A` and returns 65; `readLine()` reads the remaining `BCDE`. |
| 45 | C | The `true` argument enables append mode. |
| 46 | A | Mark is set after reading `A`; reset returns to `B`. |
| 47 | - | Correct output: `2` followed by `HE`. The array length is 2, so only two bytes are read. |
| 48 | C | `FileOutputStream` truncates the file; the buffered bytes `BC` are flushed. |
| 49 | C | Reading after closing the buffered reader throws `IOException`. |
| 50 | B | Mark is set at the beginning; after reset, the next character is `A`. |

## Important tricky concepts to remember

| Concept | What to remember |
| --- | --- |
| `InputStream.read()` | Returns 0-255 or `-1` at EOF. |
| `Reader.read()` | Returns a character code or `-1` at EOF. |
| `read(byte[])` | Returns the number of bytes actually read. |
| `read(char[])` | Returns the number of characters actually read. |
| `BufferedReader.readLine()` | Returns `null` at EOF; line terminators are not included. |
| `BufferedWriter.flush()` | Sends buffered characters to the underlying writer. |
| `BufferedOutputStream.flush()` | Sends buffered bytes to the underlying output stream. |
| `mark()` / `reset()` | Save and restore a supported stream position. |
| `close()` | Closes the stream; subsequent reads generally throw `IOException`. |
| `FileOutputStream(file)` | Overwrites/truncates the existing file. |
| `FileOutputStream(file, true)` | Appends to the existing file. |
| `newBufferedWriter(path)` | Creates or truncates the file by default. |
| `newBufferedWriter(path, APPEND)` | Appends to the existing file. |

**Two especially important exam traps:**

1. `InputStream.read()` returns an integer, not a `byte`. This is why the valid range is 0-255, even though Java's `byte` range is -128 to 127.
2. `BufferedWriter.write()` does not necessarily write immediately to the underlying destination. Use `flush()` when you need to force buffered output to be passed on.

### ChatGPT

# Java Collections with Custom Classes - 30 Advanced MCQs for Infosys Preparation

This set focuses specifically on **collections containing user-defined objects**, such as:

- `List<Employee>`
- `ArrayList<Student>`
- `Set<Product>`
- `HashSet<Employee>`
- `Map<Integer, Employee>`
- `HashMap<String, Student>`
- `Map<String, List<Employee>>`
- `List<Map<String, Integer>>`
- `Map<Employee, List<String>>`

The questions cover object references, constructors, `equals()`, `hashCode()`, `Comparable`, `Comparator`, duplicate handling, sorting, mutable objects, map keys, nested collections, and output prediction.

**Assumptions:** Java 8+, required imports are present, and each question is an independent program unless otherwise stated. Focus on the actual output, not just the collection definition.

## Section 1: List with custom classes (Q1-Q8)

**Q1. Object reference sharing in `List<Employee>`**

What is the output?

```java
import java.util.*;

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

**Q2. `contains()` without overriding `equals()`**

What is the output?

```java
import java.util.*;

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

A) `true`

B) `false`

C) Compilation error

D) Runtime exception

**Q3. `contains()` with overridden `equals()`**

What is the output?

```java
import java.util.*;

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

A) `true`

B) `false`

C) Compilation error

D) Depends on hashCode

**Q4. `remove()` with custom objects**

What is the output?

```java
import java.util.*;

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

**Q5. Removing objects while iterating**

What happens?

```java
import java.util.*;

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

A) Prints `2`

B) Prints `3`

C) Throws `ConcurrentModificationException`

D) Compilation error

**Q6. `List.remove()` overload confusion**

What is the output?

```java
import java.util.*;

class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }
}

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

A) `[10, 30]`

B) `[10, 20]`

C) `[20, 30]`

D) `[10, 20, 30]`

**Q7. Sorting `List<Employee>` using Comparator**

What is the output?

```java
import java.util.*;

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

A) `1 2 3`

B) `3 2 1`

C) `2 1 3`

D) Compilation error

**Q8. Sorting by multiple fields**

What is the output?

```java
import java.util.*;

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

A) `25:30000 25:20000 30:10000`

B) `30:10000 25:20000 25:30000`

C) `25:20000 25:30000 30:10000`

D) `25:20000 30:10000 25:30000`

---

## Section 2: Set with custom classes (Q9-Q15)

**Q9. `HashSet` without `equals()` and `hashCode()`**

What is the output?

```java
import java.util.*;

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

A) `1`

B) `2`

C) `0`

D) Compilation error

**Q10. `HashSet` with both methods overridden**

What is the output?

```java
import java.util.*;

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

A) `1`

B) `2`

C) `3`

D) `0`

**Q11. Only `hashCode()` overridden**

What is the output?

```java
import java.util.*;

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

A) `1`

B) `2`

C) `0`

D) Compilation error

**Q12. Only `equals()` overridden**

What is the output?

```java
import java.util.*;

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

A) Always `1`

B) Always `2`

C) `1` or `2` depending on hash collisions

D) Compilation error

**Q13. `TreeSet` with Comparable**

What is the output?

```java
import java.util.*;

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

A) `30 10 20`

B) `10 20 30`

C) `20 10 30`

D) Compilation error

**Q14. `TreeSet` comparison and duplicate detection**

What is the output?

```java
import java.util.*;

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

**Q15. `LinkedHashSet` and insertion order**

What is the output?

```java
import java.util.*;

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

A) `[10, 20, 30]`

B) `[30, 10, 20]`

C) `[30, 10, 20, 10]`

D) Order is always random

---

## Section 3: Map with custom classes (Q16-Q23)

**Q16. Duplicate keys in `HashMap`**

What is the output?

```java
import java.util.*;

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

**Q17. Custom object as a HashMap key**

What is the output?

```java
import java.util.*;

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

A) `null`

B) `Java`

C) Compilation error

D) Runtime exception

**Q18. Mutable object used as a map key**

What is the most likely output?

```java
import java.util.*;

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

**Q19. `getOrDefault()` with custom object values**

What is the output?

```java
import java.util.*;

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

**Q20. `computeIfAbsent()` with `Map<Integer, List<Employee>>`**

What is the output?

```java
import java.util.*;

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

**Q21. `Map.replace()`**

What is the output?

```java
import java.util.*;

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

**Q22. `Map.merge()` with a custom object**

What is the output?

```java
import java.util.*;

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

A) `10000`

B) `5000`

C) `15000`

D) `null`

**Q23. `Map<Employee, List<String>>`**

What is the output?

```java
import java.util.*;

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

---

## Section 4: Nested collections, streams, edge cases (Q24-Q30)

**Q24. `List<Map<String, Integer>>` - nested collection modification**

What is the output?

```java
import java.util.*;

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

**Q25. Same List object stored under multiple Map keys**

What is the output?

```java
import java.util.*;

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

**Q26. Shallow copy of a collection**

What is the output?

```java
import java.util.*;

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

**Q27. `Arrays.asList()` with custom objects**

What happens?

```java
import java.util.*;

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

A) Prints `3`, then completes successfully.

B) Prints `3`, then throws `UnsupportedOperationException`.

C) Throws `UnsupportedOperationException` at `set()`.

D) Compilation error.

**Q28. `List.of()` immutability**

What happens?

```java
import java.util.*;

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

A) Prints `1`, then throws exception.

B) Prints `100`, then throws `UnsupportedOperationException`.

C) Prints `100`, then removes the employee.

D) Compilation error.

**Q29. `distinct()` with custom objects**

What is the output?

```java
import java.util.*;
import java.util.stream.*;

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

A) `1`

B) `2`

C) `3`

D) Compilation error

**Q30. `TreeMap` with a custom comparator**

What is the output?

```java
import java.util.*;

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

## Answer key and explanations

Try solving all 30 before checking the answers.

| Q | Answer | Explanation |
| --- | --- | --- |
| 1 | B | Both list positions refer to the same object. Changing `e.id` changes both observations. |
| 2 | B | Without overriding `equals()`, `Student` uses `Object.equals()`, which checks reference identity. |
| 3 | A | `ArrayList.contains()` uses `equals()`, not `hashCode()`. |
| 4 | B | `ArrayList.remove(Object)` uses `equals()`. The object with ID 2 is removed. |
| 5 | A | The list becomes size 2. The iterator's next `hasNext()` returns false, so no subsequent `next()` detects the modification. |
| 6 | A | `remove(1)` selects the index overload, removing the second element. |
| 7 | B | `b.id - a.id` sorts in descending ID order. |
| 8 | C | First sort by age ascending, then salary ascending. |
| 9 | B | Two different objects are stored because neither method is overridden. |
| 10 | B | Both equality and hash code use ID, so duplicate ID 10 is rejected. |
| 11 | B | Same hash code does not mean equal objects. `equals()` still uses reference identity. |
| 12 | B | Both objects have the same ID but inherit identity-based `hashCode()`. Their hash codes are generally different, so both are stored. |
| 13 | B | `TreeSet` uses `compareTo()` to maintain ascending order. |
| 14 | B | The comparator returns zero for both ID 10 objects. The second is treated as a duplicate. |
| 15 | B | `LinkedHashSet` preserves insertion order and rejects duplicates. |
| 16 | B | A duplicate map key replaces its previous value. |
| 17 | B | `HashMap` finds the second employee because `equals()` and `hashCode()` use the same ID. |
| 18 | B | Mutating a key's hash-related field can make its existing entry unreachable through normal lookup. |
| 19 | A | `getOrDefault()` returns the default object without inserting it into the map. |
| 20 | B | `computeIfAbsent()` creates the list only once for key 1. Both employees are added to it. |
| 21 | C | `replace()` does nothing for a missing key. Key 1 gets the new value. |
| 22 | C | `merge()` combines the existing salary and incoming salary: 10,000 + 5,000. |
| 23 | B | `e1` and `e2` are equal map keys. The list retrieved using `e2` is the same stored list. |
| 24 | B | The map stored inside the list is modified directly. |
| 25 | B | Both map entries refer to the same `skills` list. |
| 26 | C | The copied list is separate, but both lists refer to the same employee object. |
| 27 | B | `Arrays.asList()` supports `set()` but not structural modifications such as `add()`. |
| 28 | B | `List.of()` prevents structural changes, but its contained objects can still be mutable. |
| 29 | B | Stream `distinct()` uses `equals()` and `hashCode()`. |
| 30 | B | `TreeMap` treats keys with comparator result zero as the same key. The second value replaces the first. |

---

## Critical concepts for Infosys exams

These are the distinctions you should be able to identify immediately in output-based questions.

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

### 2. Know these four custom-class situations

| Class implementation | HashSet behaviour for two different objects with same ID |
| --- | --- |
| Neither method overridden | Usually stores both |
| Only `equals()` overridden | Usually stores both; contract is violated if equal objects have different hash codes |
| Only `hashCode()` overridden | Stores both because identity-based `equals()` returns false |
| Both overridden correctly | Stores one |

**Important:** Always override `equals()` and `hashCode()` together when using custom objects as `HashSet` elements or `HashMap` keys.

### 3. Collection declaration patterns to practise

```java
List<Employee> employees = new ArrayList<>();

Set<Employee> employeesSet = new HashSet<>();

Map<Integer, Employee> employeeMap = new HashMap<>();

Map<String, List<Employee>> departmentMap = new HashMap<>();

List<Map<String, Integer>> records = new ArrayList<>();

Map<Employee, List<String>> employeeSkills = new HashMap<>();

Set<Employee> sortedEmployees = new TreeSet<>(
    Comparator.comparingInt(e -> e.id)
);
```

### 4. Five tricky rules

1. **List:** Allows duplicate objects and preserves insertion order.
2. **HashSet:** Does not guarantee iteration order.
3. **TreeSet:** A comparator result of `0` means the elements are duplicates for that set, even if `equals()` returns false.
4. **HashMap:** A duplicate key replaces the previous value; it does not create a second entry.
5. **Nested collections:** A shallow copy copies references, not the contained objects.

**My recommendation for Infosys preparation:** Give special attention to Q5, Q11-Q14, Q18, Q20, Q23, Q26-Q30. These test the interaction between Java object behaviour and collection internals, rather than simple collection syntax.

### ChatGPT

# Spring Framework - 30 Code-Based MCQs for Infosys Preparation

These questions cover the complete Spring IoC topics you mentioned:

1. `@Configuration` and `@Bean`
2. Multiple beans inside one configuration class
3. Dependency injection between beans
4. `@Component`, `@Service`, `@Repository`, `@Controller`
5. `@ComponentScan` and `@Value`
6. `ApplicationContext` and `getBean()`
7. Bean names, types, scopes and lifecycle
8. Spring CRUD application configuration
9. Identifying correct and incorrect Spring configurations
10. Output-based questions

**Assumptions:** Spring Framework 6, Java 17+, annotation-based configuration, and required imports are assumed. Each question is independent. Where a database is involved, assume the database and required dependencies are configured correctly.

---

# Section 1 - Java-based configuration: `@Configuration` and `@Bean`

### Q1. What is the output?

```java
import org.springframework.context.annotation.*;

class Student {
    void display() {
        System.out.println("Student Bean");
    }
}

@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student s = context.getBean(Student.class);

        s.display();
    }
}
```

A) Compilation error

B) Student Bean

C) null

D) No output

**Answer: B) Student Bean**

**Explanation:**

- `@Configuration` marks the class as a Spring configuration class.
- `@Bean` tells Spring to create and manage the returned `Student` object.
- `getBean(Student.class)` retrieves that object from the container.

### Q2. Is this configuration correct?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }

    @Bean
    public Employee employee() {
        return new Employee();
    }
}
```

A) Incorrect: only one `@Bean` is allowed.

B) Correct: multiple beans can be declared in one configuration class.

C) Incorrect: every bean requires a separate configuration class.

D) Incorrect: `@Bean` cannot be used with Java-based configuration.

**Answer: B) Correct**

**Explanation:** One `@Configuration` class can contain multiple `@Bean` methods. Spring registers each returned object as a separate bean.

### Q3. What is the output?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student s1 = context.getBean(Student.class);
        Student s2 = context.getBean(Student.class);

        System.out.println(s1 == s2);
    }
}
```

A) true

B) false

C) Compilation error

D) null

**Answer: A) true**

**Explanation:** By default, Spring beans have singleton scope. Both calls return the same managed object.

### Q4. What is the output?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }

    @Bean
    public Employee employee() {
        return new Employee();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        System.out.println(context.getBeanDefinitionCount() > 0);
    }
}
```

A) false

B) true

C) 0

D) Compilation error

**Answer: B) true**

**Explanation:** The configuration class and its bean definitions are registered in the application context. The exact count can include infrastructure beans, so checking whether it is greater than zero returns `true`.

### Q5. Is this configuration correct?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Object obj = context.getBean("student");

        System.out.println(obj.getClass().getSimpleName());
    }
}
```

A) Incorrect: `getBean()` only accepts class types.

B) Correct: bean name can be used to retrieve a bean.

C) Compilation error

D) No output

**Answer: B) Correct**

**Explanation:** The default bean name for a `@Bean` method is its method name, which is `student`.

### Q6. What is the output?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student s = context.getBean("student", Student.class);

        System.out.println(s != null);
    }
}
```

A) true

B) false

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: A) true**

**Explanation:** `getBean("student", Student.class)` retrieves the bean by name and checks/casts it to the requested type.

### Q7. What happens?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Employee e = context.getBean(Employee.class);
    }
}
```

A) Employee object is created automatically.

B) Returns null.

C) NoSuchBeanDefinitionException.

D) Compilation error.

**Answer: C) NoSuchBeanDefinitionException**

**Explanation:** The container only knows about the registered `Student` bean. It does not automatically create an `Employee` just because `getBean(Employee.class)` is called.

### Q8. What is the output?

```java
@Configuration
class AppConfig {

    @Bean(name = "myStudent")
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        System.out.println(
            context.containsBean("myStudent")
        );

        System.out.println(
            context.containsBean("student")
        );
    }
}
```

A)

```text
true
true
```

B)

```text
true
false
```

C)

```text
false
true
```

D)

```text
false
false
```

**Answer: B**

**Explanation:** Specifying `name = "myStudent"` overrides the default bean name `student`.

---

# Section 2 - Dependency injection between `@Bean` methods

### Q9. What is the output?

```java
class Engine {
    void start() {
        System.out.println("Engine Started");
    }
}

class Car {
    Engine engine;

    Car(Engine engine) {
        this.engine = engine;
    }

    void drive() {
        engine.start();
        System.out.println("Car Started");
    }
}

@Configuration
class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }

    @Bean
    public Car car(Engine engine) {
        return new Car(engine);
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        context.getBean(Car.class).drive();
    }
}
```

A)

```text
Car Started
Engine Started
```

B)

```text
Engine Started
Car Started
```

C) Compilation error

D) No output

**Answer: B**

**Explanation:** Spring automatically supplies the `Engine` bean as the parameter to the `car()` bean method. This is dependency injection.

### Q10. Is this configuration correct?

```java
@Configuration
class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }

    @Bean
    public Car car() {
        return new Car(engine());
    }
}
```

A) Incorrect: a bean method cannot call another bean method.

B) Correct: Spring manages the call between bean methods in a full `@Configuration` class.

C) Incorrect: constructor injection is not allowed.

D) Compilation error.

**Answer: B) Correct**

**Explanation:** In a full `@Configuration` class, Spring enhances bean method calls to return the managed bean rather than creating a separate object. This behaviour assumes the default `proxyBeanMethods = true`.

### Q11. What is the output?

```java
@Configuration(proxyBeanMethods = false)
class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }

    @Bean
    public Car car() {
        return new Car(engine());
    }
}
```

Assume:

```java
class Engine {}

class Car {
    Engine engine;

    Car(Engine engine) {
        this.engine = engine;
    }
}
```

Main method:

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

Engine e = context.getBean(Engine.class);
Car c = context.getBean(Car.class);

System.out.println(e == c.engine);
```

A) true

B) false

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: B) false**

**Explanation:** With `proxyBeanMethods = false`, the direct call `engine()` is an ordinary Java method call. It creates another `Engine` object instead of retrieving the managed bean.

The better approach is to inject the bean as a method parameter:

```java
@Bean
public Car car(Engine engine) {
    return new Car(engine);
}
```

### Q12. What is the output?

```java
class Address {
    String city = "Chennai";
}

class Employee {
    Address address;

    Employee(Address address) {
        this.address = address;
    }
}

@Configuration
class AppConfig {

    @Bean
    Address address() {
        return new Address();
    }

    @Bean
    Employee employee(Address address) {
        return new Employee(address);
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Employee e = context.getBean(Employee.class);

        System.out.println(e.address.city);
    }
}
```

A) null

B) Chennai

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: B) Chennai**

**Explanation:** The `Address` bean is injected into the `Employee` bean automatically.

---

# Section 3 - Stereotype annotations and component scanning

### Q13. Which annotation is used to identify a general Spring-managed component?

```java
@Component
class Student {
}
```

A) `@Bean`

B) `@Component`

C) `@Autowired`

D) `@Configuration`

**Answer: B) `@Component`**

**Explanation:** `@Component` marks a class for automatic detection during component scanning.

### Q14. Is this configuration correct?

```java
@Component
class Student {
}

@Configuration
@ComponentScan(basePackages = "com.example")
class AppConfig {
}
```

A) Correct, if `Student` is under `com.example`.

B) Incorrect: `@ComponentScan` cannot be used with `@Configuration`.

C) Incorrect: `@Component` needs `@Bean`.

D) Compilation error.

**Answer: A) Correct**

**Explanation:** `@ComponentScan` searches the specified package and its subpackages for classes annotated with stereotype annotations.

### Q15. Which annotation is most appropriate for a service/business logic class?

```java
@Service
class StudentService {
    public void register() {
        System.out.println("Student Registered");
    }
}
```

A) `@Repository`

B) `@Controller`

C) `@Service`

D) `@Configuration`

**Answer: C) `@Service`**

**Explanation:** `@Service` is used to identify the service/business logic layer.

### Q16. Which annotation is normally used for the DAO/repository layer?

```java
@Repository
class StudentRepository {
}
```

A) `@Service`

B) `@Repository`

C) `@Controller`

D) `@Bean`

**Answer: B) `@Repository`**

**Explanation:** `@Repository` identifies persistence-layer classes. It can also participate in translating supported persistence exceptions into Spring's `DataAccessException` hierarchy when the required exception translation infrastructure is enabled.

### Q17. Which annotation is used for the MVC controller layer?

```java
@Controller
class StudentController {
}
```

A) `@Controller`

B) `@Service`

C) `@Repository`

D) `@ComponentScan`

**Answer: A) `@Controller`**

**Explanation:** `@Controller` identifies a Spring MVC controller that handles web requests. For REST APIs, `@RestController` is commonly used.

### Q18. What is the output?

```java
@Component("studentBean")
class Student {
}

@Configuration
@ComponentScan(basePackageClasses = Student.class)
class AppConfig {
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        System.out.println(
            context.containsBean("studentBean")
        );
    }
}
```

A) true

B) false

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: A) true**

**Explanation:** `basePackageClasses` tells Spring to scan the package containing `Student`. The explicit component name is `studentBean`.

### Q19. What is the output?

```java
@Component("myStudent")
class Student {
}

@Configuration
@ComponentScan(basePackageClasses = Student.class)
class AppConfig {
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student s = context.getBean("myStudent", Student.class);

        System.out.println(s != null);
    }
}
```

A) true

B) false

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: A) true**

**Explanation:** The `value` attribute of `@Component` specifies the bean name. The bean can be retrieved using that name.

---

# Section 4 - `@Value`, `@Autowired` and `ApplicationContext`

### Q20. What is the output?

```java
@Component
class Student {

    @Value("Dhakshan")
    String name;
}

@Configuration
@ComponentScan(basePackageClasses = Student.class)
class AppConfig {
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student s = context.getBean(Student.class);

        System.out.println(s.name);
    }
}
```

A) null

B) Dhakshan

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: B) Dhakshan**

**Explanation:** `@Value` injects the specified literal value into the field.

### Q21. What is the output?

```java
@Component
class Student {

    @Value("#{10 + 20}")
    int marks;
}
```

Assume the bean is registered and retrieved.

```java
System.out.println(student.marks);
```

A) 10

B) 20

C) 30

D) Compilation error

**Answer: C) 30**

**Explanation:** `#{...}` is a Spring Expression Language (SpEL) expression. Spring evaluates the expression and injects the result.

### Q22. Is this configuration correct?

```java
@Component
class Engine {
}

@Component
class Car {

    @Autowired
    Engine engine;
}
```

A) Correct, if both classes are discovered through component scanning.

B) Incorrect: `@Autowired` only works on constructors.

C) Incorrect: `@Component` cannot be used for dependency injection.

D) Compilation error.

**Answer: A) Correct**

**Explanation:** Field injection is supported. Spring finds the `Engine` bean and injects it into the `Car` bean.

### Q23. What happens if two beans of the same type exist?

```java
@Component
class Engine {
}

@Component
class PetrolEngine extends Engine {
}

@Component
class DieselEngine extends Engine {
}

@Component
class Car {

    @Autowired
    Engine engine;
}
```

Assume all components are scanned.

A) PetrolEngine is always injected.

B) DieselEngine is always injected.

C) NoUniqueBeanDefinitionException.

D) null is injected.

**Answer: C) NoUniqueBeanDefinitionException**

**Explanation:** Spring finds multiple candidates of type `Engine`. Without a way to distinguish them, injection is ambiguous.

One solution is `@Primary`; another is `@Qualifier`.

### Q24. What is the output?

```java
@Component
class PetrolEngine extends Engine {
}

@Component
class DieselEngine extends Engine {
}

@Component
class Car {

    @Autowired
    @Qualifier("petrolEngine")
    Engine engine;
}
```

Assume all components are scanned and `Engine` is a valid class.

```java
System.out.println(car.engine.getClass().getSimpleName());
```

A) Engine

B) PetrolEngine

C) DieselEngine

D) NoUniqueBeanDefinitionException

**Answer: B) PetrolEngine**

**Explanation:** `@Qualifier` selects a specific bean by name when multiple beans of the same type exist.

### Q25. What is the output?

```java
@Component
class Student {
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Object obj = context.getBean("student");

        System.out.println(obj instanceof Student);
    }
}
```

Assume `AppConfig` scans the package containing `Student`.

A) true

B) false

C) Compilation error

D) null

**Answer: A) true**

**Explanation:** By default, a class annotated with `@Component` receives a bean name based on its class name with the first character converted to lowercase: `student`.

### Q26. What is the output?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student s = context.getBean(Student.class);

        System.out.println(s != null);

        context.close();
    }
}
```

A) true

B) false

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: A) true**

**Explanation:** `AnnotationConfigApplicationContext` is an implementation of `ApplicationContext`. It registers the configuration, creates the bean, and provides the `close()` method to shut down the context and trigger destruction callbacks.

---

# Section 5 - CRUD application and configuration concepts

### Q27. Identify the correct layer arrangement.

Consider:

```java
@Repository
class StudentRepository {
    public void save() {
        System.out.println("Saved to database");
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    public void register() {
        repository.save();
    }
}

@Controller
class StudentController {

    @Autowired
    StudentService service;

    public void registerStudent() {
        service.register();
    }
}
```

Which is the correct dependency flow?

A) Repository → Controller → Service

B) Controller → Service → Repository

C) Service → Repository → Controller

D) Controller → Repository → Service

**Answer: B) Controller → Service → Repository**

**Explanation:**

- Controller receives the request.
- Service handles business logic.
- Repository performs database operations.

The controller should generally not directly perform database operations.

### Q28. Is this Spring CRUD configuration correct?

```java
@Repository
class StudentRepository {

    public void save(Student student) {
        System.out.println("Student saved");
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    public void addStudent(Student student) {
        repository.save(student);
    }
}

@Configuration
@ComponentScan(basePackageClasses = StudentService.class)
class AppConfig {
}
```

A) Correct

B) Incorrect: `@Repository` cannot be injected into `@Service`.

C) Incorrect: `@Service` cannot have `@Autowired`.

D) Compilation error

**Answer: A) Correct**

**Explanation:** Component scanning detects both the repository and service. Spring creates both beans and injects the repository into the service.

### Q29. What is the output?

```java
@Repository
class StudentRepository {
    void save() {
        System.out.println("SAVE");
    }

    void update() {
        System.out.println("UPDATE");
    }

    void delete() {
        System.out.println("DELETE");
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    void perform() {
        repository.save();
        repository.update();
        repository.delete();
    }
}
```

Assume the beans are registered and `perform()` is called.

A)

```text
SAVE
UPDATE
DELETE
```

B)

```text
DELETE
UPDATE
SAVE
```

C) No output

D) NullPointerException

**Answer: A**

**Explanation:** The service invokes the repository methods in the order they are written. This illustrates how a service layer delegates CRUD operations to the repository layer.

### Q30. Which configuration is correct for starting a Java-based Spring IoC container?

**Option A**

```java
@Configuration
class AppConfig {
    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student student = context.getBean(Student.class);
    }
}
```

**Option B**

```java
@Configuration
class AppConfig {
    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(Student.class);

        Student student = context.getBean(Student.class);
    }
}
```

**Option C**

```java
class AppConfig {
    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student student = context.getBean(Student.class);
    }
}
```

**Option D**

```java
@Configuration
class AppConfig {
    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        Student student = new Student();
    }
}
```

A) A only

B) A and B

C) A and C

D) All four

**Answer: A) A only**

**Explanation:**

- A correctly registers a configuration class and retrieves the Spring-managed bean.
- B registers `Student.class` as a configuration source instead of registering `AppConfig.class`; it does not register the `student` bean defined in `AppConfig`.
- C is missing `@Configuration` or another appropriate configuration registration mechanism, so its `@Bean` method is not processed as a configuration bean definition.
- D creates an ordinary Java object instead of retrieving a Spring-managed bean.

---

# Final revision: Spring IoC annotations

| Annotation / class | Purpose |
| --- | --- |
| `@Configuration` | Declares a Java configuration class |
| `@Bean` | Registers the object returned by a method as a Spring bean |
| `@Component` | Marks a general Spring-managed class |
| `@Service` | Marks the business logic layer |
| `@Repository` | Marks the persistence/data-access layer |
| `@Controller` | Marks the MVC controller layer |
| `@ComponentScan` | Searches packages for annotated components |
| `@Value` | Injects literal values, property values or SpEL expressions |
| `@Autowired` | Injects a dependency |
| `@Qualifier` | Selects a particular bean when multiple candidates exist |
| `@Primary` | Makes one bean the preferred candidate |
| `ApplicationContext` | Spring IoC container interface |
| `getBean()` | Retrieves a bean from the container |

## Important exam distinction

| Java configuration | Annotation-based component scanning |
| --- | --- |
| Uses `@Configuration` | Uses stereotype annotations |
| Uses `@Bean` methods | Uses `@Component`, `@Service`, etc. |
| Developer explicitly defines bean creation | Spring discovers eligible classes |
| Useful for third-party classes and explicit configuration | Useful for application classes |

**Remember this complete CRUD flow:**

**Controller**

Receives HTTP request

**Service**

Business logic · validation · transactions

**Repository**

Database CRUD operations

**Database**

Stores and retrieves records

For Infosys, make sure you can identify which bean gets created, which dependency gets injected, whether a configuration is valid, and what exception occurs when a bean is missing or ambiguous.

### ChatGPT

# Spring Framework - 30 More Advanced Code-Based MCQs (31-60)

(Infosys preparation) (Java + Spring IoC)

These questions continue from the previous set. They cover configuration correctness, bean naming, `@Bean`, component scanning, `@Value`, `@Autowired`, `@Qualifier`, `@Primary`, `ApplicationContext`, bean scope, lifecycle, and CRUD layer interactions.

**Assumptions:** Spring Framework 6, Java 17+, and required imports are present. Each question is independent. Answers and explanations follow every question.

## Section 1 - Configuration and bean registration

### Q31. What is the output?

```java
class Student {
    String name;

    Student() {
        name = "Ram";
    }
}

@Configuration
class AppConfig {

    @Bean
    public Student getStudent() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student s = context.getBean("getStudent", Student.class);

        System.out.println(s.name);
    }
}
```

A) null

B) Ram

C) getStudent

D) NoSuchBeanDefinitionException

**Answer: B) Ram**

**Explanation:** The default bean name is the `@Bean` method name, `getStudent`. The constructor initializes `name` to `"Ram"`.

### Q32. Is this configuration correct?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }

    @Bean
    public Student student2() {
        return new Student();
    }
}
```

A) Incorrect because two beans cannot have the same return type.

B) Correct because Spring can register multiple beans of the same type.

C) Compilation error.

D) Only the first bean is registered.

**Answer: B) Correct**

**Explanation:** Spring allows multiple beans of the same type. However, injecting that type without a qualifier or primary designation can cause ambiguity.

### Q33. What happens?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }

    @Bean
    public Student student2() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student s = context.getBean(Student.class);
    }
}
```

A) First Student is returned.

B) Second Student is returned.

C) NoUniqueBeanDefinitionException.

D) NoSuchBeanDefinitionException.

**Answer: C) NoUniqueBeanDefinitionException**

**Explanation:** Two beans match the requested type. Spring cannot decide which one to return.

### Q34. What is the output?

```java
@Configuration
class AppConfig {

    @Bean(name = {"student", "studentBean"})
    public Student createStudent() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        System.out.println(context.containsBean("student"));
        System.out.println(context.containsBean("studentBean"));
    }
}
```

A)

```text
true
false
```

B)

```text
false
true
```

C)

```text
true
true
```

D)

```text
false
false
```

**Answer: C**

**Explanation:** `@Bean` supports multiple names (aliases). Both names refer to the same bean.

### Q35. What is the output?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext();

        context.register(AppConfig.class);
        context.refresh();

        System.out.println(context.getBean(Student.class) != null);

        context.close();
    }
}
```

A) true

B) false

C) IllegalStateException

D) NoSuchBeanDefinitionException

**Answer: A) true**

**Explanation:** You can create an empty annotation-based context, register configuration classes, and call `refresh()` to initialize it.

---

## Section 2 - Dependency injection and qualifiers

### Q36. What is the output?

```java
class Engine {
    String type = "Petrol";
}

class Car {
    Engine engine;

    Car(Engine engine) {
        this.engine = engine;
    }
}

@Configuration
class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }

    @Bean
    public Car car(Engine engine) {
        return new Car(engine);
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        System.out.println(context.getBean(Car.class).engine.type);
    }
}
```

A) null

B) Petrol

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: B) Petrol**

**Explanation:** Spring injects the `Engine` bean into the `car()` bean method parameter.

### Q37. What is the output?

```java
@Component
class Engine {
    String type = "Petrol";
}

@Component
class Car {
    Engine engine;

    @Autowired
    public Car(Engine engine) {
        this.engine = engine;
    }
}
```

Assume component scanning is configured.

```java
Car car = context.getBean(Car.class);
System.out.println(car.engine.type);
```

A) null

B) Petrol

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: B) Petrol**

**Explanation:** Constructor injection is supported. Spring resolves the constructor dependency and passes the `Engine` bean.

### Q38. What is the output?

```java
@Component
class Engine {
}

@Component
class Car {
    Engine engine;

    @Autowired
    public void setEngine(Engine engine) {
        this.engine = engine;
    }
}
```

Assume component scanning is configured.

```java
Car car = context.getBean(Car.class);
System.out.println(car.engine != null);
```

A) true

B) false

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: A) true**

**Explanation:** `@Autowired` on a setter allows Spring to inject the dependency through that method.

### Q39. What is the output?

```java
interface Payment {
    String pay();
}

@Component("upi")
class UpiPayment implements Payment {
    public String pay() {
        return "UPI";
    }
}

@Component("card")
class CardPayment implements Payment {
    public String pay() {
        return "CARD";
    }
}

@Component
class OrderService {

    @Autowired
    @Qualifier("card")
    Payment payment;
}
```

Assume component scanning is configured.

```java
OrderService service = context.getBean(OrderService.class);
System.out.println(service.payment.pay());
```

A) UPI

B) CARD

C) NoUniqueBeanDefinitionException

D) null

**Answer: B) CARD**

**Explanation:** `@Qualifier("card")` selects the bean registered under the name `card`.

### Q40. What is the output?

```java
interface Payment {
    String pay();
}

@Component
@Primary
class UpiPayment implements Payment {
    public String pay() {
        return "UPI";
    }
}

@Component
class CardPayment implements Payment {
    public String pay() {
        return "CARD";
    }
}

@Component
class OrderService {

    @Autowired
    Payment payment;
}
```

Assume component scanning is configured.

```java
OrderService service = context.getBean(OrderService.class);
System.out.println(service.payment.pay());
```

A) UPI

B) CARD

C) NoUniqueBeanDefinitionException

D) null

**Answer: A) UPI**

**Explanation:** `@Primary` tells Spring to prefer that bean when multiple candidates match a single-valued dependency.

---

## Section 3 - `@Component`, `@Value`, and scanning

### Q41. What is the output?

```java
@Component
class Employee {

    @Value("50000")
    int salary;
}
```

Assume component scanning is configured.

```java
Employee e = context.getBean(Employee.class);
System.out.println(e.salary);
```

A) 0

B) 50000

C) "50000"

D) Compilation error

**Answer: B) 50000**

**Explanation:** Spring converts the supplied string value to the target primitive type.

### Q42. What is the output?

```java
@Component
class Employee {

    @Value("#{10000 * 2}")
    int salary;
}
```

Assume the bean is registered.

```java
System.out.println(employee.salary);
```

A) 10000

B) 20000

C) "#"

D) null

**Answer: B) 20000**

**Explanation:** `#{...}` is a SpEL expression. Spring evaluates the multiplication expression and injects its result.

### Q43. What is the output?

Assume `application.properties` contains:

```properties
student.name=Arun
```

Java class:

```java
@Component
class Student {

    @Value("${student.name}")
    String name;
}
```

The properties file is loaded into the Spring environment.

```java
System.out.println(student.name);
```

A) student.name

B) Arun

C) null

D) NoSuchBeanDefinitionException

**Answer: B) Arun**

**Explanation:** `${...}` resolves a property from Spring's `Environment` or property sources. It is different from SpEL's `#{...}`.

### Q44. Is this configuration correct?

```java
@Component
class Student {
}

@Configuration
@ComponentScan("com.example.service")
class AppConfig {
}
```

Assume `Student` is in package `com.example.model`.

A) Correct: all packages are scanned.

B) Incorrect: only `com.example.service` and its subpackages are scanned.

C) Compilation error.

D) `Student` is automatically registered because it has `@Component`.

**Answer: B) Incorrect for discovering Student**

**Explanation:** Component scanning only searches the specified package and its descendants. `com.example.model` is a sibling package, not a subpackage of `com.example.service`.

### Q45. What is the output?

```java
@Component
class Student {
}

@Configuration
@ComponentScan(basePackageClasses = Student.class)
class AppConfig {
}
```

Assume `Student` is in `com.example.model`.

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

System.out.println(context.getBean(Student.class) != null);
```

A) true

B) false

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: A) true**

**Explanation:** `basePackageClasses` uses the package containing the specified class as the scan starting point.

---

## Section 4 - ApplicationContext and bean scopes

### Q46. What is the output?

```java
@Configuration
class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Object a = context.getBean("student");
        Object b = context.getBean("student");

        System.out.println(a == b);
    }
}
```

A) true

B) false

C) null

D) Compilation error

**Answer: A) true**

**Explanation:** Singleton is the default Spring bean scope. The same bean instance is returned for both calls.

### Q47. What is the output?

```java
@Configuration
class AppConfig {

    @Bean
    @Scope("prototype")
    public Student student() {
        return new Student();
    }
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Student a = context.getBean(Student.class);
        Student b = context.getBean(Student.class);

        System.out.println(a == b);
    }
}
```

A) true

B) false

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: B) false**

**Explanation:** Prototype scope creates a new object each time the bean is requested from the container.

### Q48. What is the output?

```java
@Component
@Scope("prototype")
class Student {
}

@Configuration
@ComponentScan(basePackageClasses = Student.class)
class AppConfig {
}
```

```java
Student a = context.getBean(Student.class);
Student b = context.getBean(Student.class);

System.out.println(a == b);
```

A) true

B) false

C) null

D) Compilation error

**Answer: B) false**

**Explanation:** `@Scope("prototype")` works with component-scanned beans as well as `@Bean` methods.

### Q49. What is the output?

```java
@Component
class Student {
}

@Configuration
@ComponentScan(basePackageClasses = Student.class)
class AppConfig {
}
```

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

System.out.println(context.getBeanNamesForType(Student.class).length);
```

A) 0

B) 1

C) 2

D) Compilation error

**Answer: B) 1**

**Explanation:** One `Student` bean is discovered and registered. `getBeanNamesForType()` returns the names of matching beans.

### Q50. What happens?

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

context.getBean(Student.class);
context.close();

context.getBean(Student.class);
```

A) The bean is retrieved successfully twice.

B) The second retrieval throws an exception because the context is closed.

C) Returns null.

D) Compilation error.

**Answer: B****Explanation:** A closed application context cannot be used to retrieve beans. Attempting to access it after closure results in**

### ChatGPT

# Spring Dependency Injection - `@Autowired` with CRUD: 30 Code-Based MCQs

**Infosys preparation | Beginner to advanced | Output and configuration-based**

First, understand the main concept. Then practise the 30 MCQs covering field injection, setter injection, constructor injection, CRUD operations, and Spring configuration.

## 1. Why do we need `@Autowired`?

Suppose you have three classes:

- `StudentController` - receives requests.
- `StudentService` - handles business logic.
- `StudentRepository` - performs database operations.

The service depends on the repository. The controller depends on the service.

Without Spring dependency injection, you would manually create objects:

```java
class StudentService {
    StudentRepository repository = new StudentRepository();
}

class StudentController {
    StudentService service = new StudentService();
}
```

This creates tight coupling.

Problems:

1. You are responsible for creating dependencies.
2. Replacing an implementation requires changing code.
3. Testing becomes harder because dependencies are created internally.
4. Object lifecycle and configuration are not managed centrally.

**With Spring IoC and `@Autowired`:**

Spring creates the repository, injects it into the service, creates the service, and injects it into the controller.

**StudentController**

Depends on StudentService

Dependency injection

**StudentService**

Depends on StudentRepository

Dependency injection

**StudentRepository**

Database operations

`@Autowired` tells Spring to resolve a dependency from its IoC container and inject the matching bean.

**Important:** `@Autowired` does not create the dependency by itself. The required dependency must be available as a Spring bean.

## 2. Three ways to use `@Autowired`

### A. Field injection (property injection)

Spring injects the dependency directly into the field.

```java
@Repository
class StudentRepository {
    public void save() {
        System.out.println("Student saved");
    }
}

@Service
class StudentService {

    @Autowired
    private StudentRepository repository;

    public void addStudent() {
        repository.save();
    }
}
```

How it works:

1. Spring creates `StudentRepository`.
2. Spring creates `StudentService`.
3. Spring injects the repository into the `repository` field.
4. When `addStudent()` executes, it uses the injected repository.

**Advantages:** Simple and less code.

**Disadvantages:** Difficult to unit-test without Spring, dependencies are hidden, and fields cannot be `final`.

### B. Setter injection

Spring calls the setter method and passes the dependency.

```java
@Repository
class StudentRepository {
    public void save() {
        System.out.println("Student saved");
    }
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }

    public void addStudent() {
        repository.save();
    }
}
```

How it works:

1. Spring creates the service.
2. Spring finds the `@Autowired` setter.
3. Spring passes the repository bean to the setter.
4. The setter stores the dependency.

**Useful when:** The dependency is optional or needs to be changed after object construction.

### C. Constructor injection

Spring passes the dependency while creating the object.

```java
@Repository
class StudentRepository {
    public void save() {
        System.out.println("Student saved");
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    @Autowired
    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    public void addStudent() {
        repository.save();
    }
}
```

How it works:

1. Spring identifies the constructor dependency.
2. Spring finds the `StudentRepository` bean.
3. Spring passes it to the constructor.
4. The service is created with its dependency already available.

**Advantages:** Dependencies are explicit, fields can be `final`, and unit testing is easier.

(Recommended) Constructor injection is generally preferred for mandatory dependencies.

Note: If a Spring bean has only one constructor, `@Autowired` is not required on that constructor.

## 3. How all three approaches fit into CRUD

Here is a simple in-memory CRUD example. It uses a `Map` instead of a database so that you can understand dependency injection independently of SQL and JPA.

```java
class Student {
    private int id;
    private String name;

    public Student(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

**Repository - data operations**

```java
@Repository
class StudentRepository {

    private Map<Integer, Student> students = new HashMap<>();

    public void save(Student student) {
        students.put(student.getId(), student);
    }

    public Student findById(int id) {
        return students.get(id);
    }

    public void update(Student student) {
        students.put(student.getId(), student);
    }

    public void delete(int id) {
        students.remove(id);
    }
}
```

**Service - business logic with constructor injection**

```java
@Service
class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    public void add(Student student) {
        repository.save(student);
    }

    public Student get(int id) {
        return repository.findById(id);
    }

    public void update(Student student) {
        repository.update(student);
    }

    public void delete(int id) {
        repository.delete(id);
    }
}
```

**Controller - setter injection**

```java
@Controller
class StudentController {

    private StudentService service;

    @Autowired
    public void setService(StudentService service) {
        this.service = service;
    }

    public void addStudent() {
        service.add(new Student(1, "Ram"));
    }
}
```

**Configuration and execution**

```java
@Configuration
@ComponentScan(basePackageClasses = StudentController.class)
class AppConfig {
}

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        StudentController controller =
            context.getBean(StudentController.class);

        controller.addStudent();
    }
}
```

In this example, Spring creates and wires all three objects. Notice that we never write `new StudentRepository()` or `new StudentService()` in the controller or service.

---

# 4. 30 Spring `@Autowired` MCQs for Infosys

**Instructions:** Each question is independent. Assume required imports, classes, and component scanning are configured wherever specified. For output questions, assume the application context starts successfully unless the question tests startup failure.

## Section A - Field injection (Q1-Q7)

### Q1. What is the output?

```java
@Repository
class StudentRepository {
    void save() {
        System.out.println("Saved");
    }
}

@Service
class StudentService {
    @Autowired
    StudentRepository repository;

    void add() {
        repository.save();
    }
}
```

Assume both beans are scanned.

```java
StudentService s = context.getBean(StudentService.class);
s.add();
```

A) null

B) Saved

C) NullPointerException

D) Compilation error

**Answer: B) Saved**

**Explanation:** Spring injects the repository into the service field before the service is used.

### Q2. What happens?

```java
@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    void display() {
        System.out.println(repository == null);
    }
}
```

Assume `StudentRepository` is also annotated with `@Repository` and both classes are scanned.

A) true

B) false

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: B) false**

**Explanation:** The repository bean is injected, so the field is not null.

### Q3. What happens if the dependency is not registered?

```java
@Service
class StudentService {

    @Autowired
    StudentRepository repository;
}
```

Assume `StudentRepository` is not a Spring bean.

A) Spring creates it automatically.

B) Field remains null.

C) NoSuchBeanDefinitionException during context initialization.

D) Compilation error.

**Answer: C**

**Explanation:** By default, `@Autowired` has `required = true`. A missing mandatory dependency causes context initialization to fail.

### Q4. What is the output?

```java
@Repository
class StudentRepository {
    String getName() {
        return "Ram";
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    String getStudent() {
        return repository.getName();
    }
}
```

Assume both beans are scanned.

```java
System.out.println(
    context.getBean(StudentService.class).getStudent()
);
```

A) null

B) Ram

C) StudentRepository

D) Exception

**Answer: B) Ram**

**Explanation:** The service calls the method on the injected repository.

### Q5. Is this configuration correct?

```java
@Service
class StudentService {

    @Autowired
    private StudentRepository repository;

    public void save() {
        repository.save();
    }
}
```

A) Correct

B) Incorrect: `@Autowired` cannot be used on private fields.

C) Incorrect: only constructors support autowiring.

D) Compilation error.

**Answer: A) Correct**

**Explanation:** Spring supports field injection on private fields using reflection. However, constructor injection is generally preferred for mandatory dependencies.

### Q6. What is the output?

```java
@Repository
class StudentRepository {
    String getValue() {
        return "DATABASE";
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    void display() {
        System.out.println(repository.getValue());
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class).display();
```

A) StudentService

B) DATABASE

C) null

D) Compilation error

**Answer: B) DATABASE**

**Explanation:** The repository object is injected and its method is invoked.

### Q7. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired(required = false)
    StudentRepository repository;

    void display() {
        System.out.println(repository == null);
    }
}
```

Assume no `StudentRepository` bean is registered.

A) true

B) false

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: A) true**

**Explanation:** `required = false` makes the field dependency optional. If no matching bean exists, the field remains null.

---

## Section B - Setter injection (Q8-Q14)

### Q8. What is the output?

```java
@Repository
class StudentRepository {
    void save() {
        System.out.println("Repository");
    }
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }

    void add() {
        repository.save();
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class).add();
```

A) null

B) Repository

C) NullPointerException

D) Compilation error

**Answer: B) Repository**

**Explanation:** Spring invokes the setter and supplies the repository bean.

### Q9. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }

    boolean check() {
        return repository != null;
    }
}
```

Assume both beans are scanned.

```java
System.out.println(
    context.getBean(StudentService.class).check()
);
```

A) true

B) false

C) null

D) Exception

**Answer: A) true**

**Explanation:** The setter is automatically called during bean initialization and receives the repository.

### Q10. Is this configuration correct?

```java
@Service
class StudentService {

    private StudentRepository repository;

    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }
}
```

A) Correct: Spring automatically injects every setter.

B) Incorrect: the setter needs `@Autowired` for automatic setter injection.

C) Compilation error.

D) Spring creates a new repository whenever the setter is called.

**Answer: B**

**Explanation:** A normal setter is not automatically used for dependency injection. Add `@Autowired` to the setter, or use constructor injection.

### Q11. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
        System.out.println("Injected");
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class);
```

A) Injected

B) No output

C) Compilation error

D) NullPointerException

**Answer: A) Injected**

**Explanation:** Spring calls the annotated setter during bean initialization, so its print statement executes.

### Q12. What is the output?

```java
@Repository
class StudentRepository {
    String getData() {
        return "Student Data";
    }
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }

    void display() {
        System.out.println(repository.getData());
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class).display();
```

A) Student Data

B) null

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: A) Student Data**

**Explanation:** Setter injection provides the repository before the service method is invoked.

### Q13. Which method is the injection point?

```java
@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }
}
```

A) Constructor

B) Setter

C) Field

D) Static method

**Answer: B) Setter**

**Explanation:** The dependency is passed through `setRepository()`.

### Q14. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }

    @Autowired
    public void setRepositoryAgain(StudentRepository repository) {
        System.out.println(repository != null);
    }
}
```

Assume both beans are scanned.

A) true

B) false

C) NoUniqueBeanDefinitionException

D) Compilation error

**Answer: A) true**

**Explanation:** Both annotated methods are injection points. Spring can inject the same singleton repository into both methods.

---

## Section C - Constructor injection (Q15-Q21)

### Q15. What is the output?

```java
@Repository
class StudentRepository {
    void save() {
        System.out.println("Saved");
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    @Autowired
    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    void add() {
        repository.save();
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class).add();
```

A) Saved

B) null

C) NullPointerException

D) Compilation error

**Answer: A) Saved**

**Explanation:** Spring passes the repository into the constructor. The final field is initialized during object creation.

### Q16. Is this configuration correct?

```java
@Service
class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}
```

A) Correct, if the repository is a Spring bean.

B) Incorrect because `@Autowired` is mandatory on every constructor.

C) Compilation error.

D) Repository is always null.

**Answer: A) Correct**

**Explanation:** If a Spring-managed class has only one constructor, Spring automatically uses it for constructor injection. `@Autowired` is optional.

### Q17. What is the output?

```java
@Repository
class StudentRepository {
    String name() {
        return "Repository";
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    void display() {
        System.out.println(repository.name());
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class).display();
```

A) Repository

B) null

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: A) Repository**

**Explanation:** The dependency is available as soon as the service constructor finishes.

### Q18. What happens?

```java
@Service
class StudentService {

    private final StudentRepository repository;

    public StudentService() {
        this.repository = null;
    }

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}
```

Assume `StudentRepository` is a bean and there is no `@Autowired` on either constructor.

A) Spring always chooses the parameterized constructor.

B) Spring always chooses the no-argument constructor.

C) Spring cannot resolve which constructor to use and bean creation fails.

D) Compilation error.

**Answer: C**

**Explanation:** When multiple constructors exist, Spring needs a clear injection choice. Annotate the intended constructor with `@Autowired`, or redesign the class to have a single constructor.

### Q19. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    private final StudentRepository repository;

    @Autowired
    public StudentService(StudentRepository repository) {
        this.repository = repository;
        System.out.println("Constructor Called");
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class);
```

A) Constructor Called

B) No output

C) Compilation error

D) NullPointerException

**Answer: A) Constructor Called**

**Explanation:** The constructor executes when Spring creates the service bean.

### Q20. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    boolean check() {
        return repository != null;
    }
}
```

Assume both beans are scanned.

```java
System.out.println(
    context.getBean(StudentService.class).check()
);
```

A) true

B) false

C) null

D) Compilation error

**Answer: A) true**

**Explanation:** The single constructor is automatically used for injection. The repository is not null.

### Q21. Which injection approach allows mandatory dependencies to be stored in `final` fields?

A) Field injection

B) Setter injection

C) Constructor injection

D) Static injection

**Answer: C) Constructor injection**

**Explanation:** A final field must be initialized during construction. Constructor injection is the natural way to guarantee this.

---

## Section D - CRUD operations using dependency injection (Q22-Q30)

For these questions, consider the following model:

```java
class Student {
    int id;
    String name;

    Student(int id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

### Q22. What is the output?

```java
@Repository
class StudentRepository {

    Map<Integer, Student> map = new HashMap<>();

    void save(Student s) {
        map.put(s.id, s);
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    void add(Student s) {
        repository.save(s);
    }
}
```

Assume both beans are scanned.

```java
StudentService service = context.getBean(StudentService.class);

service.add(new Student(1, "Ram"));

System.out.println(
    service.repository.map.size()
);
```

A) 0

B) 1

C) null

D) NoSuchBeanDefinitionException

**Answer: B) 1**

**Explanation:** The service delegates the save operation to the injected repository. One record is inserted.

### Q23. What is the output?

```java
@Repository
class StudentRepository {

    Map<Integer, Student> map = new HashMap<>();

    void save(Student s) {
        map.put(s.id, s);
    }

    Student findById(int id) {
        return map.get(id);
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    Student get(int id) {
        return repository.findById(id);
    }
}
```

Assume both beans are scanned.

```java
StudentService service = context.getBean(StudentService.class);

service.repository.save(new Student(10, "Sam"));

System.out.println(service.get(10).name);
```

A) null

B) Sam

C) 10

D) Exception

**Answer: B) Sam**

**Explanation:** The service retrieves the record through the repository. The injected repository is the same singleton bean.

### Q24. What is the output?

```java
@Repository
class StudentRepository {

    Map<Integer, Student> map = new HashMap<>();

    void save(Student s) {
        map.put(s.id, s);
    }

    void delete(int id) {
        map.remove(id);
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    void deleteStudent(int id) {
        repository.delete(id);
    }
}
```

Assume both beans are scanned.

```java
StudentRepository repo = context.getBean(StudentRepository.class);
StudentService service = context.getBean(StudentService.class);

repo.save(new Student(1, "Ram"));
service.deleteStudent(1);

System.out.println(repo.map.containsKey(1));
```

A) true

B) false

C) null

D) Compilation error

**Answer: B) false**

**Explanation:** The service deletes the entry through the repository. `containsKey(1)` returns false.

### Q25. What is the output?

```java
@Repository
class StudentRepository {

    Map<Integer, Student> map = new HashMap<>();

    void save(Student s) {
        map.put(s.id, s);
    }

    void update(Student s) {
        map.put(s.id, s);
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    void updateStudent(Student s) {
        repository.update(s);
    }
}
```

Assume both beans are scanned.

```java
StudentRepository repo = context.getBean(StudentRepository.class);
StudentService service = context.getBean(StudentService.class);

repo.save(new Student(1, "Ram"));
service.updateStudent(new Student(1, "Sam"));

System.out.println(repo.map.get(1).name);
```

A) Ram

B) Sam

C) null

D) Exception

**Answer: B) Sam**

**Explanation:** `Map.put()` replaces the existing value when the key already exists. The update changes the student with ID 1 to Sam.

### Q26. What is the output?

```java
@Repository
class StudentRepository {

    List<Student> students = new ArrayList<>();

    void save(Student s) {
        students.add(s);
    }

    List<Student> findAll() {
        return students;
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    List<Student> getAll() {
        return repository.findAll();
    }
}
```

Assume both beans are scanned.

```java
StudentRepository repo = context.getBean(StudentRepository.class);
StudentService service = context.getBean(StudentService.class);

repo.save(new Student(1, "Ram"));
repo.save(new Student(2, "Sam"));

System.out.println(service.getAll().size());
```

A) 0

B) 1

C) 2

D) null

**Answer: C) 2**

**Explanation:** The service retrieves the list from the repository, which contains two students.

### Q27. What happens?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    StudentService() {
        System.out.println(repository == null);
    }
}
```

Assume both beans are scanned.

A) true

B) false

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: A) true**

**Explanation:** With field injection, the constructor executes before Spring injects the field. Therefore, the field is still null during construction.

This is a very important difference between field injection and constructor injection.

### Q28. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    private StudentRepository repository;

    StudentService() {
        System.out.println(repository == null);
    }

    @Autowired
    void setRepository(StudentRepository repository) {
        this.repository = repository;
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class);
```

A) true

B) false

C) Compilation error

D) NoSuchBeanDefinitionException

**Answer: A) true**

**Explanation:** The constructor executes first. Setter injection happens after the object is constructed.

### Q29. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
        System.out.println(repository == null);
    }
}
```

Assume both beans are scanned.

```java
context.getBean(StudentService.class);
```

A) true

B) false

C) Compilation error

D) NullPointerException

**Answer: B) false**

**Explanation:** Constructor injection supplies the dependency as the object is created. The repository is already available inside the constructor.

### Q30. Which is the best configuration for a mandatory CRUD repository dependency?

**Option A - Field injection**

```java
@Service
class StudentService {

    @Autowired
    private StudentRepository repository;
}
```

**Option B - Setter injection**

```java
@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }
}
```

**Option C - Constructor injection**

```java
@Service
class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}
```

**Option D - Manual object creation**

```java
@Service
class StudentService {

    private StudentRepository repository =
        new StudentRepository();
}
```

A) A

B) B

C) C

D) D

**Answer: C) Constructor injection**

**Explanation:** For a mandatory dependency, constructor injection is generally the best choice because:

- The dependency is explicit.
- The field can be `final`.
- The object cannot be constructed without the dependency.
- Unit testing is easier.
- It avoids manually creating unmanaged repository objects.

---

## 5. Final comparison - Remember for the Infosys exam

| Feature | Field | Setter | Constructor |
| --- | --- | --- | --- |
| Injection happens | After construction | After construction | During construction |
| Annotation location | Field | Setter method | Constructor |
| Can use `final` field | No | No | Yes |
| Mandatory dependency | Not ideal | Not ideal | Best choice |
| Optional dependency | Possible | Suitable | Possible with appropriate design |
| Unit testing | Less convenient | Convenient | Very convenient |
| Recommended use | Generally avoid | Optional dependencies | Mandatory dependencies |

**Three important output traps:**

```java
// Field injection
@Autowired
StudentRepository repository;

StudentService() {
    System.out.println(repository == null); // true
}
```

```java
// Setter injection
@Autowired
void setRepository(StudentRepository repository) {
    this.repository = repository;
    System.out.println(repository == null); // false
}
```

```java
// Constructor injection
StudentService(StudentRepository repository) {
    this.repository = repository;
    System.out.println(repository == null); // false
}
```

The key difference: **field and setter injection happen after construction; constructor injection happens during construction.** This is one of the most important concepts to master for Spring output-based questions.

### ChatGPT

# Spring Framework - 30 More Code-Based MCQs (Q31-Q60)

(Infosys assessment preparation)

**Difficulty:** Moderate to Advanced

These questions cover `@Autowired`, constructor selection, multiple beans, `@Qualifier`, `@Primary`, optional dependencies, circular dependencies, bean scopes, CRUD operations, and Spring IoC behaviour.

Assume Java 8+ and Spring Framework 5.x or later. Each question is independent. Answers and explanations are given immediately after each question.

---

## Section A - Advanced `@Autowired` concepts (Q31-Q38)

### Q31. What is the output?

```java
@Repository
class StudentRepository {
    String getName() {
        return "Repository";
    }
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }

    void display() {
        System.out.println(repository.getName());
    }
}
```

Assume both classes are scanned.

```java
context.getBean(StudentService.class).display();
```

A) Repository

B) null

C) Compilation error

D) NoUniqueBeanDefinitionException

**Answer: A) Repository**

**Explanation:** Spring uses the single constructor to create the service and also invokes the annotated setter. Both receive the same singleton repository bean.

### Q32. What happens?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    StudentService() {
        System.out.println("Service created");
    }
}
```

Assume both classes are scanned.

A) Compilation error

B) Service created

C) No output

D) NullPointerException

**Answer: B) Service created**

**Explanation:** Spring invokes the no-argument constructor first and subsequently injects the repository into the field.

### Q33. What happens when the context starts?

```java
@Repository("mysql")
class MySQLRepository {
}

@Repository("oracle")
class OracleRepository {
}

@Service
class StudentService {

    @Autowired
    private MySQLRepository mysql;

    @Autowired
    private OracleRepository oracle;
}
```

A) NoUniqueBeanDefinitionException

B) NoSuchBeanDefinitionException

C) Successful injection

D) Compilation error

**Answer: C) Successful injection**

**Explanation:** The dependencies are different types. Spring can resolve each dependency by type without ambiguity.

### Q34. What is the output?

```java
interface Payment {
    void pay();
}

@Component
class UpiPayment implements Payment {
    public void pay() {
        System.out.println("UPI");
    }
}

@Component
class CardPayment implements Payment {
    public void pay() {
        System.out.println("CARD");
    }
}

@Service
class PaymentService {

    @Autowired
    Payment payment;
}
```

Assume all components are scanned.

A) UPI

B) CARD

C) NoUniqueBeanDefinitionException

D) null

**Answer: C) NoUniqueBeanDefinitionException**

**Explanation:** Two beans implement `Payment`. Spring cannot choose one automatically when injecting a single `Payment` without a qualifier or primary bean.

### Q35. What is the output?

```java
interface Payment {
    String pay();
}

@Component
@Primary
class UpiPayment implements Payment {
    public String pay() {
        return "UPI";
    }
}

@Component
class CardPayment implements Payment {
    public String pay() {
        return "CARD";
    }
}

@Service
class PaymentService {

    @Autowired
    Payment payment;
}
```

Assume all components are scanned.

```java
System.out.println(
    context.getBean(PaymentService.class).payment.pay()
);
```

A) UPI

B) CARD

C) NoUniqueBeanDefinitionException

D) null

**Answer: A) UPI**

**Explanation:** `@Primary` gives preference to `UpiPayment` when Spring must resolve one bean among multiple candidates of the same type.

### Q36. What is the output?

```java
interface Payment {
    String pay();
}

@Component("upi")
class UpiPayment implements Payment {
    public String pay() {
        return "UPI";
    }
}

@Component("card")
class CardPayment implements Payment {
    public String pay() {
        return "CARD";
    }
}

@Service
class PaymentService {

    @Autowired
    @Qualifier("card")
    Payment payment;
}
```

Assume all components are scanned.

```java
System.out.println(
    context.getBean(PaymentService.class).payment.pay()
);
```

A) UPI

B) CARD

C) NoUniqueBeanDefinitionException

D) Compilation error

**Answer: B) CARD**

**Explanation:** `@Qualifier("card")` tells Spring to inject the bean named `card`.

### Q37. What happens?

```java
@Component
@Primary
class UpiPayment implements Payment {
}

@Component
@Primary
class CardPayment implements Payment {
}

@Service
class PaymentService {

    @Autowired
    Payment payment;
}
```

Assume both payment beans implement `Payment` and all components are scanned.

A) UPI is injected

B) CARD is injected

C) NoUniqueBeanDefinitionException

D) Compilation error

**Answer: C) NoUniqueBeanDefinitionException**

**Explanation:** There are two primary candidates of the same type. Spring cannot resolve the ambiguity.

### Q38. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired(required = false)
    private StudentRepository repository;

    void display() {
        System.out.println(repository == null);
    }
}
```

Assume `StudentRepository` is registered as a bean.

```java
context.getBean(StudentService.class).display();
```

A) true

B) false

C) NoSuchBeanDefinitionException

D) Compilation error

**Answer: B) false**

**Explanation:** `required = false` does not prevent injection. It only allows the dependency to be absent. Since the bean exists, Spring injects it.

---

## Section B - Multiple beans and dependency resolution (Q39-Q45)

### Q39. What is the output?

```java
interface Repository {
    String getName();
}

@Component("first")
class FirstRepository implements Repository {
    public String getName() {
        return "FIRST";
    }
}

@Component("second")
class SecondRepository implements Repository {
    public String getName() {
        return "SECOND";
    }
}

@Service
class StudentService {

    @Autowired
    @Qualifier("first")
    Repository repository;

    void display() {
        System.out.println(repository.getName());
    }
}
```

A) FIRST

B) SECOND

C) NoUniqueBeanDefinitionException

D) null

**Answer: A) FIRST**

**Explanation:** The qualifier selects the `first` implementation.

### Q40. What is the output?

```java
interface Repository {
}

@Component("studentRepository")
class StudentRepository implements Repository {
}

@Component("employeeRepository")
class EmployeeRepository implements Repository {
}

@Service
class ApplicationService {

    @Autowired
    Repository studentRepository;
}
```

Assume all components are scanned.

A) StudentRepository is injected

B) EmployeeRepository is injected

C) NoUniqueBeanDefinitionException

D) NoSuchBeanDefinitionException

**Answer: A) StudentRepository is injected**

**Explanation:** When multiple beans match by type, Spring can use the injection-point name as a fallback candidate name. Here the field name `studentRepository` matches the bean name.

### Q41. What is the output?

```java
@Component
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    List<StudentRepository> repositories;

    void display() {
        System.out.println(repositories.size());
    }
}
```

Assume exactly one `StudentRepository` bean is scanned.

A) 0

B) 1

C) NoUniqueBeanDefinitionException

D) NoSuchBeanDefinitionException

**Answer: B) 1**

**Explanation:** Spring can inject all matching beans into a collection. Since there is one matching bean, the list contains one element.

### Q42. What is the output?

```java
@Component
class StudentRepository {
}

@Component
class EmployeeRepository {
}

@Service
class ApplicationService {

    @Autowired
    List<Object> repositories;

    void display() {
        System.out.println(repositories.size());
    }
}
```

Assume these are the only two application beans of the relevant types.

A) 0

B) 1

C) 2

D) NoUniqueBeanDefinitionException

**Answer: C) 2**

**Explanation:** Both application beans are assignable to `Object`. Spring injects both into the collection. In a real application, additional infrastructure beans and collection injection details may affect broad `Object` injection, so this is best understood as a simplified example of collection injection.

### Q43. What is the output?

```java
@Component
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    Optional<StudentRepository> repository;

    void display() {
        System.out.println(repository.isPresent());
    }
}
```

Assume `StudentRepository` is not registered.

A) true

B) false

C) NoSuchBeanDefinitionException

D) NullPointerException

**Answer: B) false**

**Explanation:** Spring supports injection of `Optional<T>`. When no matching bean exists, it injects `Optional.empty()`.

### Q44. What happens?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    private StudentRepository repository;

    @Autowired
    private StudentRepository repository2;
}
```

Assume only one `StudentRepository` bean is registered.

A) NoUniqueBeanDefinitionException

B) Both fields receive the same bean

C) Second field remains null

D) Compilation error

**Answer: B) Both fields receive the same bean**

**Explanation:** Spring beans are singleton by default. Both fields are injected with the same repository instance.

### Q45. What is the output?

```java
@Repository
class StudentRepository {
    String getName() {
        return "RAM";
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    @Autowired
    StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    void display() {
        System.out.println(repository.getName());
    }
}
```

A) RAM

B) null

C) NoUniqueBeanDefinitionException

D) Compilation error

**Answer: A) RAM**

**Explanation:** Constructor injection works with `@Autowired`. Since this is the only constructor, the annotation is optional.

---

## Section C - Spring IoC and bean lifecycle (Q46-Q52)

### Q46. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;
}
```

Assume both are singleton beans.

```java
StudentService s1 = context.getBean(StudentService.class);
StudentService s2 = context.getBean(StudentService.class);

System.out.println(s1 == s2);
```

A) true

B) false

C) null

D) Exception

**Answer: A) true**

**Explanation:** Spring's default bean scope is singleton. Both lookups return the same service instance.

### Q47. What is the output?

```java
@Repository
@Scope("prototype")
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;
}
```

Assume all beans are scanned.

```java
StudentService s1 = context.getBean(StudentService.class);
StudentService s2 = context.getBean(StudentService.class);

System.out.println(s1.repository == s2.repository);
```

A) true

B) false

C) null

D) Exception

**Answer: A) true**

**Explanation:** Although the repository is prototype-scoped, the singleton service receives a repository instance when the service is created. Spring does not automatically retrieve a fresh prototype dependency every time the singleton is accessed.

### Q48. What is the output?

```java
@Repository
@Scope("prototype")
class StudentRepository {
}

@Service
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}
```

Assume all beans are scanned.

```java
StudentService s1 = context.getBean(StudentService.class);
StudentService s2 = context.getBean(StudentService.class);

System.out.println(s1 == s2);
```

A) true

B) false

C) null

D) Exception

**Answer: A) true**

**Explanation:** The service itself has singleton scope by default. Its prototype dependency is injected once when that singleton is created.

### Q49. What happens?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;
}
```

Assume `StudentService` is scanned but `StudentRepository` is not registered.

A) Service is created with null repository.

B) NoSuchBeanDefinitionException or an unsatisfied dependency failure during context startup.

C) Repository is created automatically.

D) Compilation error.

**Answer: B**

**Explanation:** A required autowired dependency must be resolvable. Spring cannot complete creation of the service bean.

### Q50. What happens?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    void display() {
        System.out.println("Service");
    }
}
```

Assume the context is closed before this statement executes:

```java
context.getBean(StudentService.class).display();
```

A) Service

B) null

C) IllegalStateException

D) NoUniqueBeanDefinitionException

**Answer: C) IllegalStateException**

**Explanation:** A closed `ApplicationContext` cannot be used to retrieve beans.

### Q51. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    @PostConstruct
    void init() {
        System.out.println(repository != null);
    }
}
```

Assume both beans are scanned and the required annotation imports are present.

A) true

B) false

C) null

D) Compilation error

**Answer: A) true**

**Explanation:** Dependency injection takes place before the `@PostConstruct` initialization callback. Therefore, the repository is already injected.

### Q52. What is the output?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    @PreDestroy
    void destroy() {
        System.out.println("Destroyed");
    }
}
```

Assume the context is closed normally.

A) Destroyed

B) No output

C) Compilation error

D) NullPointerException

**Answer: A) Destroyed**

**Explanation:** Spring invokes the `@PreDestroy` callback for managed singleton beans when the context is closed normally. Prototype beans are not managed for destruction in the same way.

---

## Section D - CRUD, repository, and dependency injection scenarios (Q53-Q60)

For the following questions, assume the Student model has `id` and `name` fields with appropriate getters and constructors.

### Q53. What is the output?

```java
@Repository
class StudentRepository {

    Map<Integer, String> data = new HashMap<>();

    void save(int id, String name) {
        data.put(id, name);
    }

    String find(int id) {
        return data.get(id);
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    void add(int id, String name) {
        repository.save(id, name);
    }

    String get(int id) {
        return repository.find(id);
    }
}
```

Assume both beans are scanned.

```java
StudentService service = context.getBean(StudentService.class);

service.add(101, "Arun");

System.out.println(service.get(101));
```

A) null

B) Arun

C) 101

D) Exception

**Answer: B) Arun**

**Explanation:** The service delegates the insert and retrieval operations to its injected repository.

### Q54. What is the output?

```java
@Repository
class StudentRepository {

    Map<Integer, String> data = new HashMap<>();

    void save(int id, String name) {
        data.put(id, name);
    }

    void update(int id, String name) {
        data.replace(id, name);
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    void update(int id, String name) {
        repository.update(id, name);
    }
}
```

Assume both beans are scanned.

```java
StudentRepository repo = context.getBean(StudentRepository.class);
StudentService service = context.getBean(StudentService.class);

repo.save(1, "Ram");
service.update(1, "Kumar");

System.out.println(repo.data.get(1));
```

A) Ram

B) Kumar

C) null

D) Exception

**Answer: B) Kumar**

**Explanation:** `replace()` updates the value for an existing key. The service uses the injected repository to perform the update.

### Q55. What is the output?

```java
@Repository
class StudentRepository {

    List<String> students = new ArrayList<>();

    void save(String name) {
        students.add(name);
    }

    void delete(String name) {
        students.remove(name);
    }
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public void setRepository(StudentRepository repository) {
        this.repository = repository;
    }

    void add(String name) {
        repository.save(name);
    }

    void remove(String name) {
        repository.delete(name);
    }
}
```

Assume both beans are scanned.

```java
StudentService service = context.getBean(StudentService.class);

service.add("Ram");
service.add("Sam");
service.remove("Ram");

System.out.println(service.repository.students);
```

A) `[Ram, Sam]`

B) `[Sam]`

C) `[Ram]`

D) `[]`

**Answer: B) `[Sam]`**

**Explanation:** Both names are added, then `Ram` is removed. The remaining list contains only Sam.

### Q56. What happens?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}
```

A) Correct, field injection and constructor injection both work.

B) Compilation error because the final field is missing.

C) Spring always throws NoUniqueBeanDefinitionException.

D) Repository is always null.

**Answer: A) Correct**

**Explanation:** The constructor is used to inject the repository, and field injection is also configured. Both injection points can receive the same bean. This is redundant, however, and should generally be avoided.

### Q57. What is the output?

```java
@Repository
class StudentRepository {
    String getData() {
        return "DB";
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    String getData() {
        return repository.getData();
    }
}

@RestController
class StudentController {

    @Autowired
    StudentService service;

    void display() {
        System.out.println(service.getData());
    }
}
```

Assume all components are scanned.

```java
context.getBean(StudentController.class).display();
```

A) DB

B) null

C) NoUniqueBeanDefinitionException

D) Compilation error

**Answer: A) DB**

**Explanation:** The controller receives the service, and the service receives the repository. This demonstrates chained dependency injection.

### Q58. What is the output?

```java
@Repository
class StudentRepository {

    int count = 0;

    void save() {
        count++;
    }
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    void add() {
        repository.save();
    }
}
```

Assume both beans are singleton and scanned.

```java
StudentService s1 = context.getBean(StudentService.class);
StudentService s2 = context.getBean(StudentService.class);

s1.add();
s2.add();

System.out.println(s1.repository.count);
```

A) 0

B) 1

C) 2

D) Exception

**Answer: C) 2**

**Explanation:** Both service references point to the same singleton service, and both use the same singleton repository. Each call increments the same counter.

### Q59. What happens?

```java
@Repository
class StudentRepository {
}

@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    StudentService() {
        repository.save();
    }
}
```

Assume `StudentRepository` is a valid bean and its `save()` method exists.

A) Student is saved successfully.

B) NullPointerException during service construction.

C) NoSuchBeanDefinitionException.

D) Compilation error.

**Answer: B) NullPointerException**

**Explanation:** The service constructor executes before field injection. At that point, `repository` is null. This is a classic reason to prefer constructor injection.

### Q60. Which configuration correctly creates and injects a repository using Java-based Spring configuration?

**Option A**

```java
@Configuration
class AppConfig {

    @Bean
    StudentRepository studentRepository() {
        return new StudentRepository();
    }

    @Bean
    StudentService studentService(StudentRepository repository) {
        return new StudentService(repository);
    }
}
```

**Option B**

```java
@Configuration
class AppConfig {

    @Bean
    StudentRepository studentRepository() {
        return null;
    }
}
```

**Option C**

```java
class AppConfig {

    @Bean
    StudentRepository studentRepository() {
        return new StudentRepository();
    }
}
```

**Option D**

```java
@Configuration
class AppConfig {

    StudentRepository studentRepository() {
        return new StudentRepository();
    }
}
```

A) A only

B) B only

C) C only

D) D only

**Answer: A) A only**

**Explanation:**

- **A:** Correct. Both objects are registered as beans, and Spring passes the repository into the service factory method.
- **B:** The method is syntactically a bean factory method, but it returns null rather than a usable repository instance.
- **C:** Without a configuration candidate registration, the class is not automatically processed as a configuration class.
- **D:** The method lacks `@Bean`, so it does not register a repository bean.

---

## Important revision table

| Concept | Remember |
| --- | --- |
| `@Autowired` | Injects a matching Spring bean |
| `@Qualifier` | Selects a particular bean |
| `@Primary` | Gives a bean preference |
| `required=false` | Allows a missing dependency |
| `Optional<T>` | Supports optional dependency |
| `List<T>` | Injects all matching beans |
| Constructor injection | Dependency supplied during construction |
| Field injection | Dependency supplied after construction |
| Setter injection | Spring invokes the annotated setter |
| Singleton | One instance per bean definition/container |
| Prototype | New instance for each bean lookup |
| `@PostConstruct` | Runs after dependency injection |
| `@PreDestroy` | Runs during managed bean destruction |

**High-priority exam traps:** Q27-Q29, Q34-Q40, Q47-Q50, Q51-Q52, and Q59. These test the differences between injection timing, bean selection, and object lifecycle.

### ChatGPT

# Spring ORM vs Spring Data JPA - 30 Code-Based MCQs

(Infosys assessment preparation)

**Topics covered:**

- Spring ORM vs Spring Data JPA
- `HibernateTemplate`
- `SessionFactory`
- `JpaRepository`
- `CrudRepository`
- Repository interfaces
- Entity mapping
- Save, update, delete and find operations
- Custom queries
- JPQL and native SQL
- Transactions
- Dependency injection
- CRUD output-based questions

**Assumptions:** Spring Framework 5+, Spring Data JPA, Hibernate 5+, Java 8+. Each question is independent.

---

## Section A - Spring ORM vs Spring Data (Q1-Q8)

### Q1. Which statement correctly describes Spring ORM?

A) Spring ORM provides only repository interfaces.

B) Spring ORM integrates ORM frameworks such as Hibernate and JPA with Spring.

C) Spring ORM replaces Hibernate.

D) Spring ORM is a database server.

**Answer: B**

### Q2. Which statement correctly describes Spring Data JPA?

A) It requires manually writing every CRUD method.

B) It provides repository abstractions that reduce boilerplate CRUD code.

C) It replaces the database.

D) It cannot work with Hibernate.

**Answer: B**

### Q3. Consider the following Spring ORM code.

```java
@Repository
class StudentDao {

    @Autowired
    private HibernateTemplate template;

    public void save(Student student) {
        template.save(student);
    }
}
```

Which component is responsible for executing the Hibernate operation?

A) `HibernateTemplate`

B) `@Repository`

C) `@Autowired`

D) `@Entity`

**Answer: A**

### Q4. Consider this Spring Data JPA repository.

```java
@Repository
interface StudentRepository
        extends JpaRepository<Student, Integer> {
}
```

Which method is inherited?

A) `insertStudent()`

B) `save()`

C) `createStudent()`

D) `insert()`

**Answer: B**

### Q5. Which approach requires implementing the DAO CRUD methods manually?

A) Spring Data JPA repository interface

B) `JpaRepository`

C) Traditional DAO using Hibernate `Session`

D) `CrudRepository`

**Answer: C**

### Q6. What is the output?

```java
interface StudentRepository
        extends CrudRepository<Student, Integer> {
}

@Autowired
StudentRepository repository;

System.out.println(repository instanceof CrudRepository);
```

A) true

B) false

C) Compilation error

D) Runtime exception

**Answer: A**

### Q7. Which repository provides pagination and sorting support in addition to CRUD operations?

A) `CrudRepository`

B) `JpaRepository`

C) `Repository`

D) `HibernateTemplate`

**Answer: B**

### Q8. What is the correct difference?

A) Spring ORM is a database; Spring Data is an ORM.

B) Spring ORM integrates ORM technologies; Spring Data provides repository abstractions.

C) Both are database engines.

D) Spring Data cannot use Spring ORM.

**Answer: B**

---

## Section B - Spring ORM CRUD using Hibernate (Q9-Q15)

### Q9. What is the output?

```java
@Repository
class StudentDao {

    @Autowired
    private HibernateTemplate template;

    public void save(Student s) {
        template.save(s);
        System.out.println("Saved");
    }
}
```

```java
dao.save(new Student(1, "Ram"));
```

A) Saved

B) Compilation error

C) null

D) No output

**Answer: A**

### Q10. Which method is commonly used in `HibernateTemplate` to retrieve an entity by its primary key?

```java
Student student =
    template.get(Student.class, 101);
```

A) `find()`

B) `get()`

C) `select()`

D) `retrieve()`

**Answer: B**

### Q11. What does the following code perform?

```java
public void deleteStudent(int id) {
    Student student = template.get(Student.class, id);

    if (student != null) {
        template.delete(student);
    }
}
```

A) Deletes all students.

B) Deletes a student with the specified ID if found.

C) Updates the student.

D) Inserts a student.

**Answer: B**

### Q12. Which method updates an existing persistent entity using `HibernateTemplate`?

A) `template.update(student)`

B) `template.insert(student)`

C) `template.modify(student)`

D) `template.change(student)`

**Answer: A**

### Q13. What is the output?

```java
@Repository
class StudentDao {

    @Autowired
    HibernateTemplate template;

    public Student find(int id) {
        return template.get(Student.class, id);
    }
}
```

Assume the record does not exist.

A) Empty Student object

B) null

C) Compilation error

D) Always throws an exception

**Answer: B**

### Q14. Which Spring ORM class provides Hibernate integration through a template-based API?

A) `JdbcTemplate`

B) `HibernateTemplate`

C) `JpaRepository`

D) `CrudRepository`

**Answer: B**

### Q15. What is the output?

```java
@Repository
class StudentDao {

    @Autowired
    HibernateTemplate template;

    public List<Student> findAll() {
        return template.loadAll(Student.class);
    }
}
```

Which operation is performed?

A) Retrieves all Student entities.

B) Retrieves only one Student.

C) Deletes all students.

D) Updates all students.

**Answer: A**

---

## Section C - Spring Data JPA CRUD (Q16-Q23)

### Q16. Consider:

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {
}
```

What does the second generic parameter represent?

A) Entity name

B) Primary key type

C) Database name

D) Repository name

**Answer: B**

### Q17. What is the output?

```java
StudentRepository repository =
    context.getBean(StudentRepository.class);

Student s = new Student(1, "Ram");

repository.save(s);

System.out.println(repository.findById(1).isPresent());
```

Assume the transaction commits successfully and the entity is persisted.

A) true

B) false

C) null

D) Compilation error

**Answer: A**

### Q18. Which method retrieves all records?

A) `findAll()`

B) `find()`

C) `get()`

D) `selectAll()`

**Answer: A**

### Q19. What is the output?

```java
repository.save(new Student(1, "Ram"));
repository.save(new Student(2, "Sam"));

System.out.println(repository.count());
```

Assume both saves commit successfully and no other records exist.

A) 0

B) 1

C) 2

D) null

**Answer: C**

### Q20. Which method deletes a record using its primary key?

A) `deleteById(1)`

B) `removeById(1)`

C) `delete(1)`

D) `remove(1)`

**Answer: A**

### Q21. What is the output?

```java
repository.save(new Student(1, "Ram"));

repository.deleteById(1);

System.out.println(repository.existsById(1));
```

Assume the delete commits successfully.

A) true

B) false

C) null

D) Exception

**Answer: B**

### Q22. What does `findById()` return in Spring Data JPA?

A) Student

B) List

C) Optional

D) Stream

**Answer: C**

### Q23. What is the output?

```java
repository.save(new Student(1, "Ram"));

Optional<Student> result =
    repository.findById(1);

System.out.println(result.get().getName());
```

Assume the save commits successfully and the getter is implemented.

A) Ram

B) null

C) Optional

D) Compilation error

**Answer: A**

---

## Section D - Custom queries and repository methods (Q24-Q27)

### Q24. Consider:

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {

    List<Student> findByName(String name);
}
```

What does the method perform?

A) Finds students using the name property.

B) Deletes students using the name.

C) Updates the name.

D) Inserts a student.

**Answer: A**

### Q25. What is the output?

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {

    long countByName(String name);
}
```

Assume the database contains:

| ID | Name |
| --- | --- |
| 1 | Ram |
| 2 | Sam |
| 3 | Ram |

```java
System.out.println(repository.countByName("Ram"));
```

A) 1

B) 2

C) 3

D) 0

**Answer: B**

### Q26. Which annotation is used to define a custom JPQL query?

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {

    @Query("SELECT s FROM Student s WHERE s.name = ?1")
    List<Student> search(String name);
}
```

A) `@SQL`

B) `@Query`

C) `@Select`

D) `@RepositoryQuery`

**Answer: B**

### Q27. What does `nativeQuery = true` mean?

```java
@Query(
    value = "SELECT * FROM student WHERE name = ?1",
    nativeQuery = true
)
List<Student> search(String name);
```

A) Query uses JPQL.

B) Query uses native SQL.

C) Query uses HQL only.

D) Query is executed without a database.

**Answer: B**

---

## Section E - Advanced CRUD and transaction concepts (Q28-Q30)

### Q28. What happens when `save()` is called for an existing entity with an existing ID?

```java
Student student = repository.findById(1).get();

student.setName("Kumar");

repository.save(student);
```

Assume the entity is managed and the transaction commits.

A) Always inserts a second row.

B) Updates the existing entity.

C) Deletes the existing row.

D) Compilation error.

**Answer: B**

### Q29. What is the purpose of `@Transactional`?

```java
@Service
class StudentService {

    @Autowired
    StudentRepository repository;

    @Transactional
    public void addStudent(Student student) {
        repository.save(student);
    }
}
```

A) Creates a database.

B) Manages transaction boundaries around the method.

C) Creates an entity.

D) Replaces `@Autowired`.

**Answer: B**

### Q30. What is the output?

```java
@Entity
class Student {

    @Id
    private int id;

    private String name;

    public Student() {
    }

    public Student(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

```java
interface StudentRepository
        extends JpaRepository<Student, Integer> {
}
```

Assume a valid JPA configuration and an empty database.

```java
repository.save(new Student(10, "Ram"));

System.out.println(
    repository.findById(10).get().getName()
);
```

A) null

B) Ram

C) 10

D) Compilation error

**Answer: B**

---

## Quick answer key

| Questions | Answers |
| --- | --- |
| 1-5 | B, B, A, B, C |
| 6-10 | A, B, B, A, B |
| 11-15 | B, A, B, B, A |
| 16-20 | B, A, A, C, A |
| 21-25 | B, C, A, A, B |
| 26-30 | B, B, B, B, B |

### ChatGPT

# Spring ORM vs Spring Data JPA - 30 More Code-Based MCQs (Q31-Q60)

(Infosys exam preparation)

**Difficulty:** Moderate to Advanced

Topics: Hibernate DAO, `HibernateTemplate`, `SessionFactory`, `EntityManager`, `JpaRepository`, `CrudRepository`, entity states, `save()`, `merge()`, JPQL, native SQL, derived queries, transactions, pagination, sorting, and CRUD output questions.

**Assumption:** Spring Framework 5+, Spring Data JPA, Hibernate 5+, Java 8+. Each question is independent. Answers only, without explanations.

---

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

A) true

B) false

C) null

D) Compilation error

**Answer: A**

### Q32. Which method obtains the current Hibernate session?

```java
Session session = factory.________();
```

A) `openSession()`

B) `getCurrentSession()`

C) `getSession()`

D) Both A and B

**Answer: D**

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

A) Student object

B) null

C) Compilation error

D) Always throws an exception

**Answer: A**

### Q34. Which Hibernate operation retrieves an entity without necessarily loading it immediately from the database?

A) `get()`

B) `load()`

C) `save()`

D) `delete()`

**Answer: B**

### Q35. What happens?

```java
Session session = factory.openSession();

Student student =
    session.get(Student.class, 100);

System.out.println(student == null);

session.close();
```

Assume ID 100 does not exist.

A) true

B) false

C) Compilation error

D) ObjectNotFoundException

**Answer: A**

### Q36. Which operation is used to insert an entity using Hibernate `Session`?

A) `session.save(student)`

B) `session.find(student)`

C) `session.select(student)`

D) `session.retrieve(student)`

**Answer: A**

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

A) Completed

B) null

C) Compilation error

D) No output

**Answer: A**

### Q38. Which method is commonly used to update a detached entity using Hibernate `Session`?

A) `session.update(student)`

B) `session.insert(student)`

C) `session.select(student)`

D) `session.add(student)`

**Answer: A**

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

A) true

B) false

C) null

D) Compilation error

**Answer: A**

### Q40. Which method is used to persist a new entity using JPA `EntityManager`?

A) `save()`

B) `persist()`

C) `insert()`

D) `create()`

**Answer: B**

### Q41. What is the output?

```java
Student student =
    entityManager.find(Student.class, 10);

System.out.println(student == null);
```

Assume ID 10 exists.

A) true

B) false

C) Compilation error

D) Exception

**Answer: B**

### Q42. What happens?

```java
Student student = new Student(1, "Ram");

entityManager.persist(student);

System.out.println(entityManager.contains(student));
```

Assume execution occurs inside an active transaction and the entity is managed.

A) true

B) false

C) null

D) Compilation error

**Answer: A**

### Q43. Which method is used to synchronize the persistence context with the database?

A) `commit()`

B) `flush()`

C) `save()`

D) `refresh()`

**Answer: B**

### Q44. What is the output?

```java
Student student =
    entityManager.find(Student.class, 1);

student.setName("Kumar");

entityManager.flush();

System.out.println(student.getName());
```

Assume the entity exists and the transaction is active.

A) Ram

B) Kumar

C) null

D) Compilation error

**Answer: B**

### Q45. Which JPA method removes a managed entity?

A) `entityManager.delete(student)`

B) `entityManager.remove(student)`

C) `entityManager.drop(student)`

D) `entityManager.destroy(student)`

**Answer: B**

---

## Section C - Spring Data JPA repository methods (Q46-Q52)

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

A) true

B) false

C) Compilation error

D) null

**Answer: B**

### Q47. Which method retrieves a record and throws an exception if the ID is absent?

A) `findById(id)`

B) `getReferenceById(id)`

C) `findAll()`

D) `existsById(id)`

**Answer: B**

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

A) 1

B) 2

C) 3

D) 4

**Answer: B**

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

A) 1

B) 2

C) 3

D) 4

**Answer: B**

### Q50. Which method name represents a derived query for students whose age is greater than 20?

A) `findByAgeGreaterThan(int age)`

B) `findByAgeMore(int age)`

C) `selectByAge(int age)`

D) `getGreaterAge(int age)`

**Answer: A**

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

A) 1

B) 2

C) 3

D) 4

**Answer: C**

### Q52. Which method retrieves students ordered by name in ascending order?

A) `findAllOrderByName()`

B) `findAll(Sort.by("name"))`

C) `findBySort("name")`

D) `sortAll("name")`

**Answer: B**

---

## Section D - JPQL, native SQL and custom update queries (Q53-Q56)

### Q53. Which query is valid JPQL?

Assume `Student` is an entity with a `name` property.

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

**Answer: B**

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

A) 1

B) 2

C) 3

D) 4

**Answer: C**

### Q55. Which annotations are required for a modifying JPQL query?

```java
@________
@________
@Query("UPDATE Student s SET s.name = ?1 WHERE s.id = ?2")
int updateName(String name, int id);
```

A) `@Select`, `@Query`

B) `@Modifying`, `@Query`

C) `@Transactional`, `@Select`

D) `@Update`, `@Query`

**Answer: B**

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

A) 2

B) 3

C) 5

D) 0

**Answer: A**

---

## Section E - Transactions, entity states and advanced CRUD (Q57-Q60)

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

A) Student is committed.

B) Student is rolled back.

C) Student is deleted manually.

D) Compilation error.

**Answer: B**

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

A) Ram

B) Sam

C) null

D) Compilation error

**Answer: B**

### Q59. What happens?

```java
Student student =
    entityManager.find(Student.class, 1);

entityManager.detach(student);

student.setName("Sam");

entityManager.flush();
```

Assume the student exists and no other managed changes occur.

A) Database name is updated to Sam.

B) Detached entity's name changes in memory, but that change is not automatically synchronized to the database.

C) Student is deleted.

D) Compilation error.

**Answer: B**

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

**Answer: A**

---

## Answer key

| Questions | Answers |
| --- | --- |
| 31-35 | A, D, A, B, A |
| 36-40 | A, A, A, B, B |
| 41-45 | B, A, B, B, B |
| 46-50 | B, B, B, B, A |
| 51-55 | C, B, B, C, B |
| 56-60 | A, B, B, B, A |

### ChatGPT

# Spring Boot - `@SpringBootApplication`: 30 MCQs

**Important:** There is no standard Spring Boot annotation named `@Springboot`. The main annotation is `@SpringBootApplication` (capital B and A). It is generally used on the main class of a Spring Boot application.

It is a combination of three annotations:

1. `@SpringBootConfiguration` - identifies the class as a Spring configuration class.
2. `@EnableAutoConfiguration` - enables Spring Boot's automatic configuration.
3. `@ComponentScan` - scans the package and subpackages for Spring components.

## 30 MCQs - Infosys preparation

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

(Answer: B)

---

**Q2. `@SpringBootApplication` is a combination of how many major annotations?**

A) 2

B) 3

C) 4

D) 5

(Answer: B)

---

**Q3. Which three annotations are included in `@SpringBootApplication`?**

A) `@Configuration`, `@Bean`, `@Autowired`

B) `@SpringBootConfiguration`, `@EnableAutoConfiguration`, `@ComponentScan`

C) `@Component`, `@Service`, `@Repository`

D) `@EnableWebMvc`, `@Configuration`, `@Bean`

(Answer: B)

---

**Q4. What is the primary purpose of `@EnableAutoConfiguration`?**

A) Automatically creates database tables

B) Automatically configures beans based on classpath dependencies and application settings

C) Automatically creates Java classes

D) Automatically generates REST APIs

(Answer: B)

---

**Q5. What is the purpose of `@ComponentScan`?**

A) Scans database tables

B) Scans Java packages for Spring-managed components

C) Scans external websites

D) Scans Maven dependencies only

(Answer: B)

---

**Q6. What is the purpose of `@SpringBootConfiguration`?**

A) Marks a class as a source of Spring bean definitions and configuration

B) Enables database connectivity

C) Enables component scanning only

D) Starts the embedded Tomcat server

(Answer: A)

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

(Answer: C)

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

(Answer: C)

---

**Q9. What happens if the main application class is placed in `com.example.app`, while the controller is in `com.example.controller`?**

A) Controller is always scanned

B) Controller is outside the default scan scope

C) Application will not compile

D) Spring automatically moves the controller

(Answer: B)

---

**Q10. Which annotation can explicitly specify packages for component scanning?**

A) `@ComponentScan`

B) `@Autowired`

C) `@Bean`

D) `@Primary`

(Answer: A)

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

(Answer: B)

---

**Q12. Which method is commonly used to start a Spring Boot application?**

A) `SpringApplication.start()`

B) `SpringApplication.run()`

C) `SpringBoot.initialize()`

D) `ApplicationContext.start()`

(Answer: B)

---

**Q13. What does `SpringApplication.run()` return?**

A) `String`

B) `ApplicationContext` / a configurable application context

C) `void`

D) `Class`

(Answer: B)

---

**Q14. Which annotation enables Spring Boot's auto-configuration when used independently of `@SpringBootApplication`?**

A) `@EnableAutoConfiguration`

B) `@EnableComponent`

C) `@EnableBeans`

D) `@EnableSpringBoot`

(Answer: A)

---

**Q15. What happens when `@EnableAutoConfiguration` is used?**

A) Spring Boot configures beans based on conditions, dependencies and application configuration

B) All possible beans are created unconditionally

C) All database tables are deleted

D) All classes become components

(Answer: A)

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

(Answer: A)

---

**Q17. Which annotation is a specialized form of `@Configuration` used by Spring Boot?**

A) `@SpringBootConfiguration`

B) `@SpringBootComponent`

C) `@SpringBootBean`

D) `@SpringBootService`

(Answer: A)

---

**Q18. What happens if `@SpringBootApplication` is removed from the main class without replacing its functionality?**

A) Spring Boot automatically performs all three functions anyway

B) The application may lose component scanning and auto-configuration

C) Java compilation always fails

D) Maven stops working

(Answer: B)

---

**Q19. Which annotation can be used to exclude specific auto-configurations?**

A) `@ComponentScan`

B) `@SpringBootApplication(exclude = ...)`

C) `@Autowired(exclude = ...)`

D) `@Bean(exclude = ...)`

(Answer: B)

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

(Answer: B)

---

**Q21. Which annotation can be used to specify the base package for scanning?**

A) `@ComponentScan(basePackages = "com.example.service")`

B) `@Autowired(basePackages = "com.example.service")`

C) `@Bean(basePackages = "com.example.service")`

D) `@Primary(basePackages = "com.example.service")`

(Answer: A)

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

(Answer: A)

---

**Q23. Which annotation is used to indicate that a class provides Spring MVC REST endpoints?**

A) `@RestController`

B) `@SpringBootApplication`

C) `@EnableAutoConfiguration`

D) `@Bean`

(Answer: A)

---

**Q24. What is the default embedded web server used by Spring Boot's typical Spring MVC starter?**

A) Jetty

B) Undertow

C) Tomcat

D) GlassFish

(Answer: C)

---

**Q25. Which starter commonly provides the dependencies required for Spring MVC and REST applications?**

A) `spring-boot-starter-data-jpa`

B) `spring-boot-starter-web`

C) `spring-boot-starter-test`

D) `spring-boot-starter-security`

(Answer: B)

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

(Answer: A)

---

**Q27. Which property can be used to change the default embedded server port?**

A) `server.port`

B) `spring.port`

C) `tomcat.server`

D) `application.port`

(Answer: A)

---

**Q28. What does `@SpringBootApplication(scanBasePackages = "com.example")` do?**

A) Configures the database package

B) Sets the base package for component scanning

C) Disables auto-configuration

D) Registers only repository interfaces

(Answer: B)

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

(Answer: A)

---

**Q30. Which statement about `@SpringBootApplication` is correct?**

A) It replaces every annotation in Spring Framework

B) It combines configuration, auto-configuration and component scanning

C) It is used only for database configuration

D) It is used only for REST controllers

(Answer: B)

### ChatGPT

# Spring Boot - 20 More MCQs (Q31-Q50)

**Infosys preparation | Code-based and concept-based | Answer after each question | No explanations**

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

(Answer: B)

---

**Q32. Which attribute of `@SpringBootApplication` allows excluding multiple auto-configuration classes?**

A) `exclude`

B) `excludeName`

C) Both A and B

D) `disable`

(Answer: C)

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

(Answer: A)

---

**Q34. Which annotation should be used when a class needs to be registered as a Spring bean through component scanning?**

A) `@Autowired`

B) `@Component`

C) `@Bean`

D) `@Value`

(Answer: B)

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

(Answer: C)

---

**Q36. Which annotation is used to enable configuration properties binding in Spring Boot?**

A) `@EnableConfigurationProperties`

B) `@EnableProperties`

C) `@ConfigurationBinding`

D) `@AutowiredProperties`

(Answer: A)

---

**Q37. What is the purpose of `@ConfigurationProperties`?**

A) Maps external configuration properties to Java objects

B) Creates database tables

C) Enables component scanning

D) Creates REST endpoints

(Answer: A)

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

(Answer: B)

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

(Answer: A)

---

**Q40. What is the default behavior of Spring Boot auto-configuration?**

A) Configures beans based on conditions and backs off when certain user-defined beans already exist

B) Always creates every available bean

C) Ignores dependencies

D) Configures only database beans

(Answer: A)

---

**Q41. Which annotation is used to mark a class as a Spring MVC controller that returns response data directly, typically as JSON?**

A) `@Controller`

B) `@RestController`

C) `@Service`

D) `@Repository`

(Answer: B)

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

(Answer: C)

---

**Q43. Which file is commonly used to configure Spring Boot application properties?**

A) `web.xml`

B) `application.properties`

C) `pom.xml`

D) `beans.xml`

(Answer: B)

---

**Q44. What is the correct property to configure the application name?**

A) `spring.application.name`

B) `application.name`

C) `server.application`

D) `spring.server.name`

(Answer: A)

---

**Q45. What is the purpose of `@ConditionalOnClass` in Spring Boot auto-configuration?**

A) Creates a class dynamically

B) Applies configuration when a specified class is present on the classpath

C) Scans all Java classes

D) Checks whether a database table exists

(Answer: B)

---

**Q46. Which annotation is used to execute a method after the Spring application context has been initialized and the application is ready to service requests?**

A) `@PostConstruct`

B) `@PreDestroy`

C) `@EventListener(ApplicationReadyEvent.class)`

D) `@Bean`

(Answer: C)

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

(Answer: A)

---

**Q48. Which of the following is true about `@SpringBootApplication`?**

A) It can be used only with interfaces

B) It is typically placed on the main configuration class

C) It must be placed on every controller

D) It replaces `@Entity`

(Answer: B)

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

(Answer: C)

---

**Q50. Which statement about `SpringApplication.run()` is correct?**

A) It creates only a Java object

B) It bootstraps the Spring application, creates the application context and starts the application

C) It only performs component scanning

D) It only starts the database connection

(Answer: B)

### ChatGPT

# Spring Boot REST API - 30 Code-Based MCQs (Q51-Q80)

Infosys assessment preparation | CRUD operations | Controller + Service + Repository | Answers after each question | No explanations

Assume the following common entity and repository wherever required:

```java
@Entity
class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private double salary;

    // Getters and setters
}
```

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}
```

## Section 1 - @PathVariable and @RequestParam

**Q51. What is the output of this endpoint when `/employees/10` is requested?**

```java
@GetMapping("/employees/{id}")
public String getEmployee(@PathVariable int id) {
    return "Employee ID: " + id;
}
```

A) Employee ID: 0

B) Employee ID: 10

C) Employee ID: null

D) 404 Not Found

(Answer: B)

---

**Q52. What is the output when the request is `/employees?name=Rahul`?**

```java
@GetMapping("/employees")
public String getEmployee(@RequestParam String name) {
    return name;
}
```

A) employees

B) Rahul

C) null

D) Compilation error

(Answer: B)

---

**Q53. What happens when the following request is sent?**

```java
@GetMapping("/employees")
public String getEmployee(
        @RequestParam String name,
        @RequestParam int age) {
    return name + " " + age;
}
```

Request:

```http
GET /employees?name=Ram
```

A) Ram 0

B) Ram null

C) HTTP 400 Bad Request

D) HTTP 404 Not Found

(Answer: C)

---

**Q54. What is the output?**

```java
@GetMapping("/employees")
public String getEmployee(
        @RequestParam(defaultValue = "Guest") String name) {
    return name;
}
```

Request:

```http
GET /employees
```

A) null

B) Empty string

C) Guest

D) HTTP 400

(Answer: C)

---

**Q55. What is the output?**

```java
@GetMapping("/employees")
public String getEmployee(
        @RequestParam(required = false) String name) {
    return name == null ? "No Name" : name;
}
```

Request:

```http
GET /employees
```

A) null

B) No Name

C) Empty string

D) HTTP 400

(Answer: B)

---

**Q56. What is the output?**

```java
@GetMapping("/employees/{id}")
public String getEmployee(
        @PathVariable("id") Long employeeId) {
    return "ID: " + employeeId;
}
```

Request:

```http
GET /employees/25
```

A) ID: 25

B) ID: employeeId

C) ID: null

D) Compilation error

(Answer: A)

---

**Q57. Which request correctly invokes this endpoint?**

```java
@GetMapping("/employees/{id}/salary")
public double getSalary(
        @PathVariable Long id,
        @RequestParam double bonus) {
    return id + bonus;
}
```

A) `GET /employees?id=10&bonus=500`

B) `GET /employees/10/salary?bonus=500`

C) `GET /employees/10/salary/500`

D) `POST /employees/10/salary?bonus=500`

(Answer: B)

---

**Q58. What is the output?**

```java
@GetMapping("/employees")
public String search(
        @RequestParam List<String> skills) {
    return skills.toString();
}
```

Request:

```http
GET /employees?skills=Java&skills=Spring&skills=SQL
```

A) `[Java]`

B) `[Java, Spring, SQL]`

C) `Java Spring SQL` as one String

D) HTTP 400

(Answer: B)

---

## Section 2 - @RequestBody and ResponseEntity

**Q59. What does `@RequestBody` do in a REST controller?**

A) Reads query parameters

B) Binds the HTTP request body to a Java object

C) Reads URL path variables

D) Sends a response body only

(Answer: B)

---

**Q60. Consider this endpoint:**

```java
@PostMapping("/employees")
public Employee addEmployee(@RequestBody Employee employee) {
    return employee;
}
```

Request body:

```json
{
  "name": "Arun",
  "salary": 50000
}
```

What does the method return?

A) Employee object containing Arun and 50000

B) Employee ID only

C) HTTP 404

D) Empty response

(Answer: A)

---

**Q61. Which HTTP status code is returned by default when a Spring MVC `@PostMapping` method successfully returns an object without explicitly setting a status?**

```java
@PostMapping("/employees")
public Employee save(@RequestBody Employee employee) {
    return employee;
}
```

A) 200 OK

B) 201 Created

C) 204 No Content

D) 404 Not Found

(Answer: A)

---

**Q62. What is the purpose of `ResponseEntity`?**

A) It only stores database entities

B) It allows control over HTTP status, headers and response body

C) It replaces `@RequestBody`

D) It performs database CRUD automatically

(Answer: B)

---

**Q63. What is the HTTP status code returned by this endpoint?**

```java
@GetMapping("/employees/{id}")
public ResponseEntity<Employee> getEmployee(
        @PathVariable Long id) {
    return ResponseEntity.notFound().build();
}
```

A) 200

B) 201

C) 204

D) 404

(Answer: D)

---

**Q64. What does the following code return?**

```java
@GetMapping("/employees")
public ResponseEntity<String> getEmployees() {
    return ResponseEntity
            .status(HttpStatus.OK)
            .body("Employee List");
}
```

A) HTTP 404 with Employee List

B) HTTP 200 with Employee List

C) HTTP 201 with Employee List

D) HTTP 204 with Employee List

(Answer: B)

---

**Q65. Which code correctly returns HTTP 201 Created with the saved employee?**

A)

```java
return ResponseEntity.ok(employee);
```

B)

```java
return ResponseEntity.status(HttpStatus.CREATED).body(employee);
```

C)

```java
return ResponseEntity.notFound().build();
```

D)

```java
return ResponseEntity.noContent().build();
```

(Answer: B)

---

**Q66. What is the status code returned by this endpoint?**

```java
@DeleteMapping("/employees/{id}")
public ResponseEntity<Void> deleteEmployee(
        @PathVariable Long id) {
    return ResponseEntity.noContent().build();
}
```

A) 200

B) 201

C) 204

D) 404

(Answer: C)

---

## Section 3 - Service Layer and CRUD Operations

Assume the service layer is injected into the controller using constructor injection.

**Q67. Which layer should generally contain business logic in a layered Spring Boot REST application?**

A) Controller

B) Service

C) Entity

D) Main application class

(Answer: B)

---

**Q68. What is the output of the following service method?**

```java
@Service
class EmployeeService {

    @Autowired
    EmployeeRepository repository;

    public List<Employee> getAllEmployees() {
        return repository.findAll();
    }
}
```

A) Returns all employees from the repository

B) Returns only one employee

C) Deletes all employees

D) Inserts a new employee

(Answer: A)

---

**Q69. What does `findById(10L)` return?**

```java
public Optional<Employee> getEmployee(Long id) {
    return repository.findById(id);
}
```

A) Employee directly

B) Optional containing Employee if found, otherwise empty

C) Boolean

D) List of employees

(Answer: B)

---

**Q70. What is the output when employee ID 100 does not exist?**

```java
public Employee getEmployee(Long id) {
    return repository.findById(id)
            .orElseThrow(() ->
                new RuntimeException("Employee not found"));
}
```

A) Returns null

B) Returns an empty Optional

C) Throws RuntimeException with message Employee not found

D) Creates employee ID 100

(Answer: C)

---

**Q71. Which repository method is used to save a new employee?**

A) `findAll()`

B) `save(employee)`

C) `deleteAll()`

D) `existsById()`

(Answer: B)

---

**Q72. What does the following code do?**

```java
public Employee updateEmployee(
        Long id, Employee updatedEmployee) {

    Employee employee = repository.findById(id)
            .orElseThrow(() ->
                new RuntimeException("Not found"));

    employee.setName(updatedEmployee.getName());
    employee.setSalary(updatedEmployee.getSalary());

    return repository.save(employee);
}
```

A) Inserts a new employee regardless of ID

B) Updates the existing employee if found

C) Deletes the employee

D) Updates all employees

(Answer: B)

---

**Q73. What happens when the employee ID does not exist in this method?**

```java
public void deleteEmployee(Long id) {
    repository.deleteById(id);
}
```

A) Always returns null

B) The repository may throw `EmptyResultDataAccessException`

C) Automatically creates the employee

D) Returns an empty list

(Answer: B)

---

**Q74. Which is the correct controller-to-service-to-repository flow?**

A) Repository → Controller → Service → Database

B) Controller → Service → Repository → Database

C) Service → Database → Controller → Repository

D) Controller → Repository → Database → Service

(Answer: B)

---

## Section 4 - Complete REST API Code-Based Questions

**Q75. What is the output of this endpoint?**

```java
@RestController
@RequestMapping("/employees")
class EmployeeController {

    @Autowired
    EmployeeService service;

    @GetMapping("/{id}")
    public ResponseEntity<Employee> getEmployee(
            @PathVariable Long id) {

        Employee employee = service.getEmployee(id);
        return ResponseEntity.ok(employee);
    }
}
```

Assume employee ID 5 exists.

A) HTTP 404

B) HTTP 201

C) HTTP 200 with employee details

D) HTTP 204

(Answer: C)

---

**Q76. Identify the correct mapping for creating an employee using JSON request data.**

A)

```java
@GetMapping("/employees")
public Employee add(@RequestBody Employee employee) {
    return employee;
}
```

B)

```java
@PostMapping("/employees")
public Employee add(@RequestBody Employee employee) {
    return employee;
}
```

C)

```java
@DeleteMapping("/employees")
public Employee add(@RequestBody Employee employee) {
    return employee;
}
```

D)

```java
@PutMapping("/employees")
public Employee add(@PathVariable Employee employee) {
    return employee;
}
```

(Answer: B)

---

**Q77. What is the output of this controller method?**

```java
@PutMapping("/{id}")
public ResponseEntity<Employee> update(
        @PathVariable Long id,
        @RequestBody Employee employee) {

    Employee updated = service.updateEmployee(id, employee);

    return ResponseEntity.ok(updated);
}
```

A) HTTP 200 with updated employee, if update succeeds

B) HTTP 201 always

C) HTTP 204 always

D) HTTP 404 always

(Answer: A)

---

**Q78. Which code correctly handles an employee not found using `ResponseEntity`?**

A)

```java
@GetMapping("/{id}")
public ResponseEntity<Employee> get(@PathVariable Long id) {
    Employee emp = service.getEmployee(id);
    return ResponseEntity.ok(emp);
}
```

B)

```java
@GetMapping("/{id}")
public ResponseEntity<Employee> get(@PathVariable Long id) {
    return service.getEmployee(id) == null
            ? ResponseEntity.notFound().build()
            : ResponseEntity.ok(service.getEmployee(id));
}
```

C)

```java
@GetMapping("/{id}")
public ResponseEntity<Employee> get(@PathVariable Long id) {
    return ResponseEntity.created(null).build();
}
```

D)

```java
@GetMapping("/{id}")
public ResponseEntity<Employee> get(@PathVariable Long id) {
    return ResponseEntity.noContent().build();
}
```

(Answer: B)

---

**Q79. What is the output?**

```java
@RestController
@RequestMapping("/employees")
class EmployeeController {

    @GetMapping("/search")
    public String search(
            @RequestParam String name,
            @RequestParam(defaultValue = "0") double minSalary) {

        return name + " " + minSalary;
    }
}
```

Request:

```http
GET /employees/search?name=Kumar
```

A) Kumar null

B) Kumar 0.0

C) null 0.0

D) HTTP 400

(Answer: B)

---

**Q80. Identify the correct implementation of a complete CRUD controller using a service layer.**

A)

```java
@RestController
@RequestMapping("/employees")
class EmployeeController {

    @Autowired
    EmployeeService service;

    @GetMapping
    public List<Employee> getAll() {
        return service.getAllEmployees();
    }

    @PostMapping
    public Employee add(@RequestBody Employee employee) {
        return service.saveEmployee(employee);
    }

    @PutMapping("/{id}")
    public Employee update(
            @PathVariable Long id,
            @RequestBody Employee employee) {
        return service.updateEmployee(id, employee);
    }

    @DeleteMapping("/{id}")
    public void delete(@PathVariable Long id) {
        service.deleteEmployee(id);
    }
}
```

B)

```java
@RestController
class EmployeeController {

    @Autowired
    EmployeeRepository repository;

    @GetMapping
    public void getAll() {
        repository.deleteAll();
    }
}
```

C)

```java
@Service
class EmployeeController {
    @GetMapping
    public List<Employee> getAll() {
        return null;
    }
}
```

D)

```java
@Repository
class EmployeeController {
    @PostMapping
    public void add() {
    }
}
```

(Answer: A)

### ChatGPT

# Spring Boot REST API - 30 More MCQs (Q81-Q110)

Infosys preparation | Advanced code-based questions | CRUD | RequestParam | PathVariable | RequestBody | ResponseEntity | Service layer | Exception handling

Assume the following repository:

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}
```

## Section 1 - Request Mapping and Parameters

**Q81. What is the output?**

```java
@GetMapping("/employees/{id}")
public String get(@PathVariable("id") int empId) {
    return "ID=" + empId;
}
```

Request: `GET /employees/15`

A) ID=null

B) ID=15

C) ID=0

D) Compilation error

(Answer: B)

---

**Q82. What happens when this request is executed?**

```java
@GetMapping("/search")
public String search(@RequestParam int age) {
    return "Age=" + age;
}
```

Request: `GET /search?age=abc`

A) Age=0

B) Age=abc

C) HTTP 400 Bad Request

D) HTTP 500 Internal Server Error

(Answer: C)

---

**Q83. What is the output?**

```java
@GetMapping("/search")
public String search(
        @RequestParam(required = false) String city,
        @RequestParam(defaultValue = "18") int age) {

    return city + " " + age;
}
```

Request: `GET /search?city=Chennai`

A) Chennai null

B) Chennai 18

C) null 18

D) HTTP 400

(Answer: B)

---

**Q84. What is the output?**

```java
@GetMapping("/employees/{id}")
public String get(@PathVariable Long id) {
    return id.getClass().getSimpleName();
}
```

Request: `GET /employees/100`

A) Integer

B) Long

C) String

D) Object

(Answer: B)

---

**Q85. Which request matches this endpoint?**

```java
@GetMapping("/employees/{id}")
public String get(
        @PathVariable Long id,
        @RequestParam String department) {
    return id + " " + department;
}
```

A) `GET /employees?id=10&department=IT`

B) `GET /employees/10?department=IT`

C) `POST /employees/10/IT`

D) `GET /employees/10/IT`

(Answer: B)

---

**Q86. What happens when the following endpoint receives `GET /employees?active=true`?**

```java
@GetMapping("/employees")
public String get(@RequestParam boolean active) {
    return active ? "Active" : "Inactive";
}
```

A) Active

B) Inactive

C) null

D) HTTP 404

(Answer: A)

---

**Q87. What is the output?**

```java
@GetMapping("/employees")
public String get(@RequestParam List<Integer> ids) {
    return String.valueOf(ids.stream().mapToInt(i -> i).sum());
}
```

Request: `GET /employees?ids=10&ids=20&ids=30`

A) 10

B) 20

C) 30

D) 60

(Answer: D)

---

## Section 2 - RequestBody and HTTP Methods

**Q88. Which HTTP method is generally used to retrieve employee details?**

A) POST

B) GET

C) DELETE

D) PATCH

(Answer: B)

---

**Q89. Which HTTP method is generally used to create a new employee?**

A) GET

B) POST

C) DELETE

D) HEAD

(Answer: B)

---

**Q90. What is the difference between PUT and PATCH?**

A) PUT is generally used for full resource replacement; PATCH is used for partial updates

B) PUT deletes resources; PATCH creates resources

C) Both are used only for retrieving resources

D) There is no difference in their intended semantics

(Answer: A)

---

**Q91. What happens when the following request is sent?**

```java
@PostMapping("/employees")
public String add(@RequestBody Employee employee) {
    return employee.getName();
}
```

Request body:

```json
{
  "name": "Karthik",
  "salary": 60000
}
```

A) Karthik

B) null

C) Employee

D) HTTP 404

(Answer: A)

---

**Q92. Which annotation is responsible for converting incoming JSON into a Java object?**

A) `@PathVariable`

B) `@RequestParam`

C) `@RequestBody`

D) `@ResponseBody`

(Answer: C)

---

**Q93. What happens if a request body contains invalid JSON?**

```java
@PostMapping("/employees")
public Employee add(@RequestBody Employee employee) {
    return employee;
}
```

A) Spring automatically corrects the JSON

B) The request generally fails with HTTP 400 Bad Request

C) HTTP 201 is always returned

D) The method receives an empty Employee object in every case

(Answer: B)

---

**Q94. What is the output?**

```java
@DeleteMapping("/employees/{id}")
public String delete(@PathVariable Long id) {
    return "Deleted " + id;
}
```

Request: `DELETE /employees/25`

A) Deleted 25

B) Deleted null

C) HTTP 201

D) Compilation error

(Answer: A)

---

## Section 3 - ResponseEntity

**Q95. What is the HTTP status returned?**

```java
@GetMapping("/test")
public ResponseEntity<String> test() {
    return ResponseEntity.accepted().body("Processing");
}
```

A) 200

B) 201

C) 202

D) 204

(Answer: C)

---

**Q96. What does the following code return?**

```java
@GetMapping("/test")
public ResponseEntity<Void> test() {
    return ResponseEntity.ok().build();
}
```

A) HTTP 200 with no response body

B) HTTP 201 with a body

C) HTTP 204

D) HTTP 404

(Answer: A)

---

**Q97. Which method returns HTTP 201 Created?**

A) `ResponseEntity.ok()`

B) `ResponseEntity.created(uri)`

C) `ResponseEntity.notFound()`

D) `ResponseEntity.noContent()`

(Answer: B)

---

**Q98. What is the output?**

```java
@GetMapping("/employee")
public ResponseEntity<String> employee() {
    return ResponseEntity
            .status(400)
            .body("Invalid Employee");
}
```

A) HTTP 200 with Invalid Employee

B) HTTP 201 with Invalid Employee

C) HTTP 400 with Invalid Employee

D) HTTP 404 with Invalid Employee

(Answer: C)

---

**Q99. What is the purpose of `ResponseEntity.notFound().build()`?**

A) Returns HTTP 200

B) Returns HTTP 201

C) Returns HTTP 204

D) Returns HTTP 404 with no response body

(Answer: D)

---

**Q100. Which code returns HTTP 200 with an employee list?**

A)

```java
return ResponseEntity.ok(employeeList);
```

B)

```java
return ResponseEntity.created(null).build();
```

C)

```java
return ResponseEntity.noContent().build();
```

D)

```java
return ResponseEntity.notFound().build();
```

(Answer: A)

---

## Section 4 - Service Layer and Repository CRUD

**Q101. What is the output?**

```java
@Service
class EmployeeService {

    @Autowired
    EmployeeRepository repository;

    public long getCount() {
        return repository.count();
    }
}
```

A) Returns employee count

B) Returns employee ID

C) Deletes all employees

D) Returns employee list

(Answer: A)

---

**Q102. What does this method return?**

```java
public boolean employeeExists(Long id) {
    return repository.existsById(id);
}
```

A) Employee object

B) Boolean

C) Optional

D) List

(Answer: B)

---

**Q103. What happens when `findAll()` is executed?**

```java
public List<Employee> getEmployees() {
    return repository.findAll();
}
```

A) Returns all employee records

B) Returns only the first employee

C) Deletes all employees

D) Returns employee count

(Answer: A)

---

**Q104. What is the output?**

```java
public Employee saveEmployee(Employee employee) {
    employee.setSalary(75000);
    return repository.save(employee);
}
```

If the incoming employee has salary 50000, what salary is passed for saving?

A) 50000

B) 75000

C) 0

D) null

(Answer: B)

---

**Q105. What does `repository.deleteAll()` do?**

A) Deletes one employee

B) Deletes employees matching an ID

C) Deletes all records managed by that repository

D) Deletes the database schema

(Answer: C)

---

**Q106. What is the output?**

```java
public Employee getEmployee(Long id) {
    return repository.findById(id)
            .orElse(null);
}
```

If the employee does not exist:

A) Throws NoSuchElementException

B) Returns null

C) Returns empty Optional

D) Creates a new employee

(Answer: B)

---

## Section 5 - Advanced REST API and Exception Handling

**Q107. What is the purpose of `@RestControllerAdvice`?**

A) Global exception handling and shared controller advice

B) Database connection management

C) Entity mapping

D) Component scanning only

(Answer: A)

---

**Q108. What is the purpose of `@ExceptionHandler`?**

```java
@ExceptionHandler(RuntimeException.class)
public ResponseEntity<String> handle(RuntimeException ex) {
    return ResponseEntity
            .status(HttpStatus.BAD_REQUEST)
            .body(ex.getMessage());
}
```

A) Handles the specified exception type in the applicable controller/advice

B) Creates a new database table

C) Automatically retries all failed requests

D) Starts the Spring application

(Answer: A)

---

**Q109. What happens when this endpoint is called?**

```java
@GetMapping("/employees/{id}")
public ResponseEntity<Employee> get(@PathVariable Long id) {

    Optional<Employee> employee = repository.findById(id);

    if (employee.isPresent()) {
        return ResponseEntity.ok(employee.get());
    }

    return ResponseEntity.notFound().build();
}
```

If employee ID 10 does not exist:

A) HTTP 200

B) HTTP 201

C) HTTP 204

D) HTTP 404

(Answer: D)

---

**Q110. Identify the correct implementation for creating an employee through a service layer and returning HTTP 201.**

A)

```java
@PostMapping
public ResponseEntity<Employee> create(
        @RequestBody Employee employee) {

    Employee saved = service.saveEmployee(employee);

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(saved);
}
```

B)

```java
@GetMapping
public ResponseEntity<Employee> create(
        @RequestBody Employee employee) {

    return ResponseEntity.ok(employee);
}
```

C)

```java
@DeleteMapping
public ResponseEntity<Employee> create(
        @RequestBody Employee employee) {

    return ResponseEntity.notFound().build();
}
```

D)

```java
@PostMapping
public void create(@RequestBody Employee employee) {
    service.deleteEmployee(employee.getId());
}
```

(Answer: A)

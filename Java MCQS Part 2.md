# ArrayList MCQs

### ChatGPT

# Java Generic List - ArrayList (20 MCQs)

**Focus:** `List arr = new ArrayList();`

These questions cover declaration, insertion, retrieval, traversal, modification, deletion, type casting, duplicate elements, indexing, edge cases, and runtime exceptions.

**Important:** Since `List` is used as the reference type and `ArrayList` as the implementation, questions also test methods available through the `List` interface.

---

### Q1. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

System.out.println(arr.get(1));
```

A) 10

B) 20

C) 30

D) Compilation error

**Answer: B) 20**

Explanation: `get(index)` retrieves an element using zero-based indexing.

---

### Q2. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.add(1, 100);

System.out.println(arr);
```

A) `[10, 20, 30, 100]`

B) `[100, 10, 20, 30]`

C) `[10, 100, 20, 30]`

D) `[10, 20, 100, 30]`

**Answer: C) `[10, 100, 20, 30]`**

Explanation: `add(index, element)` inserts the element at the specified index and shifts subsequent elements to the right.

---

### Q3. What happens when this code executes?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);

arr.add(5, 100);

System.out.println(arr);
```

A) `[10, 20, 100]`

B) `[100, 10, 20]`

C) IndexOutOfBoundsException

D) Compilation error

**Answer: C) IndexOutOfBoundsException**

Explanation: For insertion, the valid index range is `0` to `size()`. Here, size is 2, so index 5 is invalid.

---

### Q4. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.set(1, 200);

System.out.println(arr);
```

A) `[10, 20, 30, 200]`

B) `[10, 200, 30]`

C) `[200, 10, 20, 30]`

D) Compilation error

**Answer: B) `[10, 200, 30]`**

Explanation: `set(index, element)` replaces the existing element. It does not insert a new element.

---

### Q5. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

System.out.println(arr.remove(1));
System.out.println(arr);
```

A)

```text
20
[10, 30]
```

B)

```text
1
[10, 20, 30]
```

C)

```text
20
[10, 20, 30]
```

D) Compilation error

**Answer: A**

Explanation: `remove(1)` removes the element at index 1 and returns the removed element.

---

### Q6. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

System.out.println(arr.remove(Integer.valueOf(20)));
System.out.println(arr);
```

A)

```text
20
[10, 30]
```

B)

```text
1
[10, 30]
```

C)

```text
20
[10, 20, 30]
```

D) Compilation error

**Answer: A**

Explanation: `remove(Object)` removes the first matching object. `Integer.valueOf(20)` ensures the object-removal overload is selected instead of `remove(int index)`.

---

### Q7. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(10);
arr.add(30);

System.out.println(arr.indexOf(10));
System.out.println(arr.lastIndexOf(10));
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

D) Compilation error

**Answer: A**

Explanation:

- `indexOf()` returns the first occurrence.
- `lastIndexOf()` returns the last occurrence.

---

### Q8. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

System.out.println(arr.contains(20));
System.out.println(arr.contains(50));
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

**Answer: C**

Explanation: `contains()` checks whether an element exists in the ArrayList using equality comparison.

---

### Q9. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

for (Object obj : arr) {
    System.out.print(obj + " ");
}
```

A) `10 20 30`

B) `0 1 2`

C) Compilation error

D) Runtime exception

**Answer: A) `10 20 30`**

Explanation: Enhanced for-loop traverses elements in insertion order. Because `arr` is a raw List, each element is received as an Object.

---

### Q10. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

Iterator itr = arr.iterator();

while (itr.hasNext()) {
    System.out.print(itr.next() + " ");
}
```

A) `10 20 30`

B) `30 20 10`

C) `0 1 2`

D) Compilation error

**Answer: A) `10 20 30`**

Explanation:

- `hasNext()` checks whether another element exists.
- `next()` retrieves the next element.
- `iterator()` traverses in forward order.

---

### Q11. What happens?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

Iterator itr = arr.iterator();

while (itr.hasNext()) {
    Object obj = itr.next();

    if (obj.equals(20)) {
        arr.remove(obj);
    }
}
```

A) Element 20 is removed successfully.

B) ConcurrentModificationException may occur.

C) IndexOutOfBoundsException occurs.

D) Compilation error.

**Answer: B) ConcurrentModificationException may occur.**

Explanation: Modifying an ArrayList directly while iterating using its iterator can cause `ConcurrentModificationException`.

Correct approach:

```java
Iterator itr = arr.iterator();

while (itr.hasNext()) {
    Object obj = itr.next();

    if (obj.equals(20)) {
        itr.remove();
    }
}
```

Explanation: Use `Iterator.remove()` for safe removal during iterator traversal.

---

### Q12. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

arr.clear();

System.out.println(arr.size());
System.out.println(arr.isEmpty());
```

A)

```text
3
false
```

B)

```text
0
true
```

C)

```text
0
false
```

D) Compilation error

**Answer: B**

Explanation:

- `clear()` removes all elements.
- `size()` returns 0.
- `isEmpty()` returns true.

---

### Q13. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);

List arr2 = new ArrayList();

arr2.add(30);
arr2.add(40);

arr.addAll(arr2);

System.out.println(arr);
```

A) `[10, 20]`

B) `[30, 40]`

C) `[10, 20, 30, 40]`

D) Compilation error

**Answer: C) `[10, 20, 30, 40]`**

Explanation: `addAll(Collection)` appends all elements from another collection.

---

### Q14. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);
arr.add(40);

arr.removeAll(Arrays.asList(20, 40));

System.out.println(arr);
```

A) `[10, 30]`

B) `[20, 40]`

C) `[10, 20, 30, 40]`

D) `[10, 30, 40]`

**Answer: A) `[10, 30]`**

Explanation: `removeAll()` removes every element that is also present in the supplied collection.

---

### Q15. What is the output?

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

Explanation: `retainAll()` retains only elements present in both collections.

---

### Q16. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add("Java");
arr.add(20.5);
arr.add(true);

System.out.println(arr);
```

A) Compilation error

B) `[10, Java, 20.5, true]`

C) Runtime exception

D) `[10, 20.5]`

**Answer: B) `[10, Java, 20.5, true]`**

Explanation: A raw ArrayList can store heterogeneous objects because it does not enforce a specific generic type.

Note: This is one reason using generics is recommended.

---

### Q17. What happens?

```java
List arr = new ArrayList();

arr.add(10);
arr.add("Java");

Integer num = (Integer) arr.get(1);

System.out.println(num);
```

A) Prints 10

B) Prints Java

C) ClassCastException

D) Compilation error

**Answer: C) ClassCastException**

Explanation: `get(1)` returns `"Java"` as an Object. Casting a String object to Integer causes a runtime `ClassCastException`.

---

### Q18. What is the output?

```java
List arr = new ArrayList();

arr.add(null);
arr.add(10);
arr.add(null);

System.out.println(arr.size());
System.out.println(arr.contains(null));
System.out.println(arr.indexOf(null));
```

A)

```text
2
true
0
```

B)

```text
3
true
0
```

C)

```text
3
false
-1
```

D) Compilation error

**Answer: B**

Explanation:

- ArrayList allows multiple null values.
- `size()` counts null elements.
- `contains(null)` returns true.
- `indexOf(null)` returns the first null index.

---

### Q19. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

List sub = arr.subList(1, 3);

System.out.println(sub);
System.out.println(arr);
```

A)

```text
[20, 30]
[10, 20, 30]
```

B)

```text
[10, 20]
[10, 20, 30]
```

C)

```text
[20, 30]
[20, 30]
```

D) Runtime exception

**Answer: A**

Explanation: `subList(fromIndex, toIndex)` returns a view of the original list.

- Starting index is inclusive.
- Ending index is exclusive.
- Here, elements at indices 1 and 2 are returned.

Important edge case: Structural modification of the original list outside the returned sublist can invalidate the view and may cause `ConcurrentModificationException`.

---

### Q20. What is the output?

```java
List arr = new ArrayList();

arr.add(10);
arr.add(20);
arr.add(30);

ListIterator itr = arr.listIterator();

while (itr.hasNext()) {
    itr.next();
}

while (itr.hasPrevious()) {
    System.out.print(itr.previous() + " ");
}
```

A) `10 20 30`

B) `30 20 10`

C) `20 10 30`

D) Compilation error

**Answer: B) `30 20 10`**

Explanation: `ListIterator` supports bidirectional traversal.

- `hasNext()` and `next()` move forward.
- `hasPrevious()` and `previous()` move backward.

---

## Quick revision - ArrayList methods

| Method | Purpose |
| --- | --- |
| `add(e)` | Add element at end |
| `add(index,e)` | Insert at index |
| `get(index)` | Retrieve element |
| `set(index,e)` | Replace element |
| `remove(index)` | Remove by index |
| `remove(Object)` | Remove matching object |
| `size()` | Number of elements |
| `isEmpty()` | Check whether empty |
| `clear()` | Remove all elements |
| `contains(e)` | Check element existence |
| `indexOf(e)` | First occurrence |
| `lastIndexOf(e)` | Last occurrence |
| `addAll(c)` | Add all elements |
| `removeAll(c)` | Remove matching elements |
| `retainAll(c)` | Retain common elements |
| `iterator()` | Forward traversal |
| `listIterator()` | Forward and backward traversal |
| `subList(a,b)` | Get a backed view |
| `toArray()` | Convert to array |

## Important Infosys exam edge cases

1. ArrayList allows duplicate elements.
2. ArrayList allows multiple null values.
3. ArrayList maintains insertion order.
4. `get()` and `set()` use zero-based indexing.
5. `add(index, element)` allows index equal to size.
6. `get(size())` throws IndexOutOfBoundsException.
7. `remove(1)` removes the element at index 1.
8. `remove(Integer.valueOf(1))` removes the Integer object 1.
9. ArrayList is not synchronized by default.
10. Its iterators are generally fail-fast.
11. Raw List allows heterogeneous elements.
12. Incorrect explicit casting can cause ClassCastException.

**Exam tip:** Pay special attention to the overloaded `remove()` methods, `set()` versus `add()`, iterator modification, and raw List type casting. These are particularly useful areas for code-output MCQs.

### ChatGPT

# Java ArrayList - Advanced Modification & Traversal MCQs (20 Questions)

**Level:** Difficult - Infosys assessment preparation

**Focus areas:**

- `ArrayList<Integer>` and `ArrayList<String>`
- `add()`, `add(index, element)`, `set()`, `remove()`
- `add(i, list.get(0) + list.get(1))`
- `set(i, list.get(i) + list.get(i+1))`
- Dynamic index modification
- Safe modification during traversal
- `Iterator` and `ListIterator`
- `ConcurrentModificationException`
- `removeIf()`, `replaceAll()`, `Collections`
- Edge cases involving indexes, autoboxing and strings

Assume the following imports wherever required:

```java
import java.util.*;
import java.util.function.*;
```

---

### Q1. Addition using existing elements

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

list.add(1, list.get(0) + list.get(2));

System.out.println(list);
```

A) `[10, 30, 20, 30]`

B) `[10, 40, 20, 30]`

C) `[40, 10, 20, 30]`

D) `[10, 20, 40, 30]`

**Answer: B) `[10, 40, 20, 30]`**

Explanation:

- `list.get(0)` = 10
- `list.get(2)` = 30
- Sum = 40
- Insert 40 at index 1.

Remember: `add(index, element)` inserts without replacing.

---

### Q2. Addition with dynamic indexing

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(2);
list.add(4);
list.add(6);
list.add(8);

for (int i = 0; i < list.size(); i++) {
    if (list.get(i) % 2 == 0) {
        list.add(i, list.get(i) + 1);
        i++;
    }
}

System.out.println(list);
```

A) `[3, 2, 5, 4, 7, 6, 9, 8]`

B) `[2, 3, 4, 5, 6, 7, 8, 9]`

C) Infinite loop

D) ConcurrentModificationException

**Answer: A) `[3, 2, 5, 4, 7, 6, 9, 8]`**

Explanation:

- At index 0, insert 3 before 2.
- `i++` skips the original 2.
- At index 2, insert 5 before 4.
- Similarly insert 7 and 9.

The extra increment prevents processing the same original element repeatedly.

---

### Q3. Difference between add and set

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(10);
list.add(20);
list.add(30);

list.set(1, list.get(0) + list.get(2));

System.out.println(list);
```

A) `[10, 40, 20, 30]`

B) `[10, 40, 30]`

C) `[40, 20, 30]`

D) `[10, 20, 40]`

**Answer: B) `[10, 40, 30]`**

Explanation:

`set(1, 40)` replaces the element at index 1. Unlike `add()`, it does not increase the list size.

---

### Q4. Updating elements during traversal

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(1);
list.add(2);
list.add(3);
list.add(4);

for (int i = 0; i < list.size(); i++) {
    list.set(i, list.get(i) * 2);
}

System.out.println(list);
```

A) `[1, 2, 3, 4]`

B) `[2, 4, 6, 8]`

C) `[2, 2, 6, 4]`

D) ConcurrentModificationException

**Answer: B) `[2, 4, 6, 8]`**

Explanation: `set()` is a non-structural modification. It does not change the list size and does not invalidate an iterator through structural modification.

---

### Q5. Removing elements using a normal for loop

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40, 50)
);

for (int i = 0; i < list.size(); i++) {
    if (list.get(i) % 20 == 0) {
        list.remove(i);
    }
}

System.out.println(list);
```

A) `[10, 30, 50]`

B) `[10, 30, 40, 50]`

C) `[10, 50]`

D) ConcurrentModificationException

**Answer: B) `[10, 30, 40, 50]`**

Explanation:

- Remove 20 at index 1.
- 30 shifts to index 1.
- Loop increments to index 2.
- 40 is removed? No: index 2 contains 40, so it is removed.

Therefore, the actual output is `[10, 30, 50]`.

(Correct answer: A)

Important: Removing an element shifts subsequent elements left. Incrementing `i` can skip elements.

---

### Q6. Safe removal using Iterator

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40, 50)
);

Iterator<Integer> itr = list.iterator();

while (itr.hasNext()) {
    Integer n = itr.next();

    if (n % 20 == 0) {
        itr.remove();
    }
}

System.out.println(list);
```

A) `[10, 30, 50]`

B) `[10, 20, 30, 40, 50]`

C) ConcurrentModificationException

D) `[20, 40]`

**Answer: A) `[10, 30, 50]`**

Explanation: `Iterator.remove()` safely removes the last element returned by `next()` without causing ConcurrentModificationException.

---

### Q7. Iterator next() and remove() edge case

What happens?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30)
);

Iterator<Integer> itr = list.iterator();

itr.remove();

System.out.println(list);
```

A) `[20, 30]`

B) `[10, 20, 30]`

C) IllegalStateException

D) ConcurrentModificationException

**Answer: C) IllegalStateException**

Explanation: `Iterator.remove()` must be called after `next()` and can be called only once per successful `next()`.

---

### Q8. Calling remove() twice

What happens?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30)
);

Iterator<Integer> itr = list.iterator();

itr.next();
itr.remove();
itr.remove();

System.out.println(list);
```

A) `[20, 30]`

B) `[30]`

C) IllegalStateException

D) ConcurrentModificationException

**Answer: C) IllegalStateException**

Explanation: After removing an element, another `remove()` requires another successful `next()` call.

---

### Q9. ConcurrentModificationException using enhanced for loop

What happens?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40)
);

for (Integer n : list) {
    if (n == 20) {
        list.remove(n);
    }
}

System.out.println(list);
```

A) `[10, 30, 40]` always

B) ConcurrentModificationException

C) Compilation error

D) IllegalStateException

**Answer: B) ConcurrentModificationException**

Explanation: Enhanced for-loop uses an iterator internally. Direct structural modification through `list.remove()` can invalidate the iterator.

Note: Fail-fast behavior is best-effort, so do not depend on an exception being guaranteed in every possible execution.

---

### Q10. Using removeIf()

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8)
);

list.removeIf(n -> n % 2 == 0);

System.out.println(list);
```

A) `[2, 4, 6, 8]`

B) `[1, 3, 5, 7]`

C) `[1, 2, 3, 4, 5, 6, 7, 8]`

D) ConcurrentModificationException

**Answer: B) `[1, 3, 5, 7]`**

Explanation: `removeIf()` removes all elements satisfying the predicate. It is a convenient way to remove multiple matching elements safely.

---

### Q11. String modification using set()

What is the output?

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("Java", "Python", "Spring")
);

list.set(1, list.get(0) + list.get(2));

System.out.println(list);
```

A) `[Java, Python, Spring, JavaSpring]`

B) `[Java, JavaSpring, Spring]`

C) `[JavaSpring, Python, Spring]`

D) Compilation error

**Answer: B) `[Java, JavaSpring, Spring]`**

Explanation: String `+` performs concatenation. `set()` replaces the element at index 1.

---

### Q12. String modification using add()

What is the output?

```java
ArrayList<String> list = new ArrayList<>(
    Arrays.asList("A", "B", "C", "D")
);

list.add(2, list.get(0) + list.get(3));

System.out.println(list);
```

A) `[A, B, AD, C, D]`

B) `[A, AD, B, C, D]`

C) `[AD, A, B, C, D]`

D) `[A, B, C, D, AD]`

**Answer: A) `[A, B, AD, C, D]`**

Explanation: The expression is evaluated using the original list before insertion. `"A" + "D"` produces `"AD"`.

---

### Q13. Dynamic set() with adjacent elements

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5)
);

for (int i = 0; i < list.size() - 1; i++) {
    list.set(i, list.get(i) + list.get(i + 1));
}

System.out.println(list);
```

A) `[3, 5, 7, 9, 5]`

B) `[3, 5, 7, 9, 10]`

C) `[3, 6, 10, 15, 5]`

D) `[1, 3, 5, 7, 5]`

**Answer: A) `[3, 5, 7, 9, 5]`**

Explanation: Each iteration uses the updated value at the current index and the original next element.

- Index 0: 1 + 2 = 3
- Index 1: 2 + 3 = 5
- Index 2: 3 + 4 = 7
- Index 3: 4 + 5 = 9

---

### Q14. Modification using ListIterator.set()

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40)
);

ListIterator<Integer> itr = list.listIterator();

while (itr.hasNext()) {
    int n = itr.next();

    if (n >= 30) {
        itr.set(n + 100);
    }
}

System.out.println(list);
```

A) `[10, 20, 130, 140]`

B) `[110, 120, 130, 140]`

C) `[10, 20, 30, 40]`

D) ConcurrentModificationException

**Answer: A) `[10, 20, 130, 140]`**

Explanation: `ListIterator.set()` replaces the last element returned by `next()` or `previous()`. It does not structurally modify the list.

---

### Q15. ListIterator.add() during traversal

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3)
);

ListIterator<Integer> itr = list.listIterator();

while (itr.hasNext()) {
    int n = itr.next();

    if (n == 2) {
        itr.add(100);
    }
}

System.out.println(list);
```

A) `[1, 2, 100, 3]`

B) `[1, 100, 2, 3]`

C) `[1, 2, 3, 100]`

D) ConcurrentModificationException

**Answer: A) `[1, 2, 100, 3]`**

Explanation: `ListIterator.add()` inserts the element immediately before the element that would be returned by a subsequent `next()` call.

It also updates the iterator's internal modification tracking, so no ConcurrentModificationException occurs.

---

### Q16. Removing adjacent elements safely using reverse traversal

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 40, 50, 60)
);

for (int i = list.size() - 1; i >= 0; i--) {
    if (list.get(i) % 20 == 0) {
        list.remove(i);
    }
}

System.out.println(list);
```

A) `[10, 30, 50]`

B) `[10, 20, 30, 40, 50, 60]`

C) `[30, 50]`

D) ConcurrentModificationException

**Answer: A) `[10, 30, 50]`**

Explanation: Reverse traversal avoids skipping elements because removing an element at index `i` does not change the indexes of elements before it.

This is a useful alternative to iterator-based removal.

---

### Q17. Integer remove() overload trap

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(10, 20, 30, 20)
);

list.remove(20);

System.out.println(list);
```

A) `[10, 30, 20]`

B) `[10, 20, 30]`

C) `[10, 20, 30, 20]`

D) IndexOutOfBoundsException

**Answer: D) IndexOutOfBoundsException**

Explanation: This question tests an important overload trap.

`remove(20)` selects:

```java
remove(int index)
```

It attempts to remove index 20, which does not exist.

To remove the Integer object 20:

```java
list.remove(Integer.valueOf(20));
```

Output:

```text
[10, 30, 20]
```

---

### Q18. replaceAll() during modification

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5)
);

list.replaceAll(n -> n * n);

System.out.println(list);
```

A) `[1, 2, 3, 4, 5]`

B) `[1, 4, 9, 16, 25]`

C) `[2, 4, 6, 8, 10]`

D) ConcurrentModificationException

**Answer: B) `[1, 4, 9, 16, 25]`**

Explanation: `replaceAll()` applies the operator to each element and replaces the existing elements. It is non-structural modification.

---

### Q19. Concurrent modification using iterator and set()

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4)
);

Iterator<Integer> itr = list.iterator();

while (itr.hasNext()) {
    int n = itr.next();

    if (n == 2) {
        int index = list.indexOf(n);
        list.set(index, 100);
    }
}

System.out.println(list);
```

A) ConcurrentModificationException

B) `[1, 100, 3, 4]`

C) `[1, 2, 3, 4]`

D) IllegalStateException

**Answer: B) `[1, 100, 3, 4]`**

Explanation: This is a tricky case.

`set()` is non-structural. Therefore, it does not increment the structural modification count (`modCount`) and does not invalidate the iterator.

However, direct `set()` changes the underlying list value. The iterator can continue traversing.

---

### Q20. Combination of modification and traversal

What is the output?

```java
ArrayList<Integer> list = new ArrayList<>(
    Arrays.asList(1, 2, 3, 4, 5)
);

ListIterator<Integer> itr = list.listIterator();

while (itr.hasNext()) {
    int n = itr.next();

    if (n % 2 == 0) {
        itr.set(n * 10);
        itr.add(n + 100);
    }
}

System.out.println(list);
```

A) `[1, 20, 102, 3, 40, 104, 5]`

B) `[1, 2, 102, 3, 4, 104, 5]`

C) `[1, 20, 3, 40, 5]`

D) ConcurrentModificationException

**Answer: A) `[1, 20, 102, 3, 40, 104, 5]`**

Explanation:

- 1: No modification.
- 2: Replace 2 with 20 and insert 102 after it.
- 3: No modification.
- 4: Replace 4 with 40 and insert 104 after it.
- 5: No modification.

`ListIterator` supports both replacement and insertion during traversal without invalidating itself.

---

## Final exam revision: Which modification is safe?

| Modification | During traversal? | Result |
| --- | --- | --- |
| `list.set(i, value)` | Yes | Safe, non-structural |
| `list.add(value)` | Directly during iterator traversal | May cause CME |
| `list.remove(value)` | Directly during iterator traversal | May cause CME |
| `itr.remove()` | Yes | Safe |
| `itr.add(value)` | ListIterator | Safe |
| `itr.set(value)` | ListIterator | Safe |
| `list.removeIf(condition)` | As a standalone operation | Safe |
| `list.replaceAll(operator)` | As a standalone operation | Safe |
| Reverse `for` + `list.remove(i)` | Yes | Safe |
| Forward `for` + `list.remove(i)` | Yes | Can skip elements |

## Five important traps to remember

1. **`add(index, value)` vs `set(index, value)`**: insertion versus replacement.
2. **`remove(2)` vs `remove(Integer.valueOf(2))`**: index versus object.
3. **Forward deletion**: shifting elements can cause skipped elements.
4. **Iterator modification**: use `itr.remove()`, not `list.remove()`.
5. **`set()` during iterator traversal**: does not structurally modify the list, so it is permitted.

**Most important for your Infosys assessment:** Practise Q2, Q5, Q7, Q13, Q15, Q17, Q19 and Q20 again. These test the subtle differences between list modification, iterator state and index shifting.

### ChatGPT

# Java HashSet - 20 MCQs (Moderate to Advanced)

**Infosys Assessment Preparation**

**Topics covered:** `HashSet<Integer>`, `HashSet<String>`, `add()`, `remove()`, `contains()`, traversal, duplicates, null values, iterator modification, `equals()`, `hashCode()`, `removeIf()`, `retainAll()`, `addAll()`, and edge cases.

**Assume imports:**

```java
import java.util.*;
```

**Important:** HashSet does not maintain insertion order or sorted order. Do not assume a particular traversal order when predicting output.

---

### Q1. Duplicate elements

What is the output?

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(10);
set.add(30);
set.add(20);

System.out.println(set.size());
System.out.println(set.contains(10));
```

A)

```text
5
true
```

B)

```text
3
true
```

C)

```text
3
false
```

D) Compilation error

**Answer: B**

Explanation: HashSet does not allow duplicate elements. Only 10, 20 and 30 are stored.

---

### Q2. add() return value

What is the output?

```java
HashSet<String> set = new HashSet<>();

System.out.println(set.add("Java"));
System.out.println(set.add("Python"));
System.out.println(set.add("Java"));
```

A)

```text
true
true
true
```

B)

```text
true
false
true
```

C)

```text
true
true
false
```

D)

```text
false
false
false
```

**Answer: C**

Explanation: `add()` returns:

- `true` when a new element is added.
- `false` when the element already exists.

---

### Q3. Removing elements

What is the output?

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

System.out.println(set.remove(20));
System.out.println(set.remove(50));
System.out.println(set.size());
```

A)

```text
true
false
2
```

B)

```text
false
true
2
```

C)

```text
true
true
1
```

D)

```text
false
false
3
```

**Answer: A**

Explanation: `remove()` returns true if the specified element was present and successfully removed.

---

### Q4. Adding null values

What is the output?

```java
HashSet<Integer> set = new HashSet<>();

set.add(null);
set.add(10);
set.add(null);
set.add(20);

System.out.println(set.size());
System.out.println(set.contains(null));
```

A)

```text
4
true
```

B)

```text
3
true
```

C)

```text
2
false
```

D) NullPointerException

**Answer: B**

Explanation: HashSet permits one null element. Duplicate null values are ignored.

---

### Q5. String duplicates and case sensitivity

What is the output?

```java
HashSet<String> set = new HashSet<>();

set.add("Java");
set.add("java");
set.add("JAVA");
set.add("Java");

System.out.println(set.size());
```

A) 1

B) 2

C) 3

D) 4

**Answer: C) 3**

Explanation: String equality is case-sensitive.

`"Java"`, `"java"` and `"JAVA"` are three different strings.

---

### Q6. Traversing HashSet using enhanced for loop

Which statement is correct?

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

for (Integer n : set) {
    System.out.println(n);
}
```

A) Always prints 10, 20, 30 in insertion order.

B) Always prints 30, 20, 10.

C) Traversal order is not guaranteed.

D) Compilation error.

**Answer: C**

Explanation: HashSet does not guarantee insertion order or sorted order. Never predict a fixed traversal sequence.

---

### Q7. Iterator traversal

What is the output?

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.add(20);
set.add(30);

Iterator<Integer> itr = set.iterator();

int sum = 0;

while (itr.hasNext()) {
    sum += itr.next();
}

System.out.println(sum);
```

A) 30

B) 60

C) 100

D) Depends on HashSet order

**Answer: B) 60**

Explanation: Traversal order is unspecified, but the sum is always 10 + 20 + 30 = 60.

---

### Q8. Removing during iterator traversal

What is the output?

```java
HashSet<Integer> set = new HashSet<>(
    Arrays.asList(10, 20, 30, 40, 50)
);

Iterator<Integer> itr = set.iterator();

while (itr.hasNext()) {
    Integer n = itr.next();

    if (n % 20 == 0) {
        itr.remove();
    }
}

System.out.println(set.size());
System.out.println(set.contains(20));
System.out.println(set.contains(40));
```

A)

```text
5
true
true
```

B)

```text
3
false
false
```

C)

```text
3
true
false
```

D) ConcurrentModificationException

**Answer: B**

Explanation: `Iterator.remove()` safely removes the last element returned by `next()`.

Both 20 and 40 are removed.

---

### Q9. Calling remove() before next()

What happens?

```java
HashSet<Integer> set = new HashSet<>(
    Arrays.asList(10, 20, 30)
);

Iterator<Integer> itr = set.iterator();

itr.remove();
```

A) Removes the first element.

B) Removes all elements.

C) IllegalStateException.

D) ConcurrentModificationException.

**Answer: C) IllegalStateException**

Explanation: Iterator `remove()` must be called after a successful `next()` call.

---

### Q10. Direct modification during iteration

What happens?

```java
HashSet<Integer> set = new HashSet<>(
    Arrays.asList(10, 20, 30, 40)
);

for (Integer n : set) {
    if (n == 20) {
        set.remove(n);
    }
}
```

A) Always removes 20 successfully.

B) ConcurrentModificationException may occur.

C) Compilation error.

D) NullPointerException.

**Answer: B**

Explanation: Enhanced for-loop internally uses an iterator. Direct structural modification of the HashSet during iteration can cause ConcurrentModificationException.

Fail-fast behavior is best-effort, so the exception is not guaranteed in every execution.

---

### Q11. Safe modification using removeIf()

What is the output?

```java
HashSet<Integer> set = new HashSet<>(
    Arrays.asList(1, 2, 3, 4, 5, 6)
);

set.removeIf(n -> n % 2 == 0);

System.out.println(set.size());
System.out.println(set.contains(2));
System.out.println(set.contains(3));
```

A)

```text
6
true
true
```

B)

```text
3
false
true
```

C)

```text
3
true
false
```

D) ConcurrentModificationException

**Answer: B**

Explanation: `removeIf()` removes all elements satisfying the condition. Here, all even numbers are removed.

---

### Q12. HashSet with addAll()

What is the output?

```java
HashSet<Integer> set1 = new HashSet<>(
    Arrays.asList(10, 20, 30)
);

HashSet<Integer> set2 = new HashSet<>(
    Arrays.asList(20, 30, 40, 50)
);

set1.addAll(set2);

System.out.println(set1.size());
System.out.println(set1.contains(50));
```

A)

```text
7
true
```

B)

```text
5
true
```

C)

```text
4
false
```

D)

```text
3
true
```

**Answer: B**

Explanation: `addAll()` adds only unique elements. Final elements are 10, 20, 30, 40 and 50.

---

### Q13. retainAll()

What is the output?

```java
HashSet<Integer> set1 = new HashSet<>(
    Arrays.asList(10, 20, 30, 40)
);

HashSet<Integer> set2 = new HashSet<>(
    Arrays.asList(20, 40, 60)
);

set1.retainAll(set2);

System.out.println(set1.size());
System.out.println(set1.contains(20));
System.out.println(set1.contains(10));
```

A)

```text
2
true
false
```

B)

```text
4
true
true
```

C)

```text
3
false
true
```

D)

```text
0
false
false
```

**Answer: A**

Explanation: `retainAll()` retains only common elements. Final set contains 20 and 40.

---

### Q14. removeAll()

What is the output?

```java
HashSet<String> set1 = new HashSet<>(
    Arrays.asList("Java", "Python", "C", "JavaScript")
);

HashSet<String> set2 = new HashSet<>(
    Arrays.asList("Python", "C")
);

set1.removeAll(set2);

System.out.println(set1.size());
System.out.println(set1.contains("Java"));
System.out.println(set1.contains("Python"));
```

A)

```text
2
true
false
```

B)

```text
4
true
true
```

C)

```text
2
false
true
```

D)

```text
0
false
false
```

**Answer: A**

Explanation: `removeAll()` removes every element that is present in the specified collection.

---

### Q15. HashSet with custom equals() and hashCode()

What is the output?

```java
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        Student s = (Student) obj;
        return this.id == s.id;
    }

    @Override
    public int hashCode() {
        return id;
    }
}

public class Main {
    public static void main(String[] args) {

        HashSet<Student> set = new HashSet<>();

        set.add(new Student(101));
        set.add(new Student(101));
        set.add(new Student(102));

        System.out.println(set.size());
    }
}
```

A) 1

B) 2

C) 3

D) Compilation error

**Answer: B) 2**

Explanation:

- Both Student objects with ID 101 are logically equal.
- `equals()` identifies them as equal.
- `hashCode()` provides the same hash code.
- Therefore, the duplicate is not inserted.

---

### Q16. Overriding equals() without hashCode()

What is the most accurate answer?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        Employee e = (Employee) obj;
        return this.id == e.id;
    }
}

public class Main {
    public static void main(String[] args) {

        HashSet<Employee> set = new HashSet<>();

        set.add(new Employee(10));
        set.add(new Employee(10));

        System.out.println(set.size());
    }
}
```

A) Always 1

B) Always 2

C) May be 1 or 2 depending on hash distribution.

D) Compilation error.

**Answer: C**

Explanation: Overriding `equals()` without overriding `hashCode()` violates the hashCode contract.

Equal objects must have equal hash codes. Since these objects inherit identity-based hash codes, they may be placed in different buckets and both retained.

**Exam tip:** Always override both `equals()` and `hashCode()` when using custom objects in HashSet.

---

### Q17. Mutable object inside HashSet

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

    @Override
    public boolean equals(Object obj) {
        Student s = (Student) obj;
        return this.id == s.id;
    }
}

public class Main {
    public static void main(String[] args) {

        HashSet<Student> set = new HashSet<>();

        Student s = new Student(10);

        set.add(s);

        s.id = 20;

        System.out.println(set.contains(s));
    }
}
```

A) Always true

B) Always false

C) Usually false because the object's hash code changed after insertion.

D) Compilation error.

**Answer: C**

Explanation: HashSet places an object into a bucket using its hash code during insertion. Changing a field involved in `hashCode()` can make subsequent lookup fail.

Avoid modifying equality-related fields while an object is stored in a HashSet.

---

### Q18. HashSet equality

What is the output?

```java
HashSet<Integer> set1 = new HashSet<>(
    Arrays.asList(10, 20, 30)
);

HashSet<Integer> set2 = new HashSet<>(
    Arrays.asList(30, 20, 10)
);

System.out.println(set1.equals(set2));
```

A) true

B) false

C) Compilation error

D) Depends on insertion order

**Answer: A) true**

Explanation: Set equality compares elements, not insertion order. Both sets contain exactly the same elements.

---

### Q19. HashSet and null removal

What is the output?

```java
HashSet<String> set = new HashSet<>();

set.add(null);
set.add("Java");
set.add("Python");

System.out.println(set.remove(null));
System.out.println(set.contains(null));
System.out.println(set.size());
```

A)

```text
true
false
2
```

B)

```text
false
true
3
```

C)

```text
true
true
2
```

D) NullPointerException

**Answer: A**

Explanation: HashSet supports one null element. `remove(null)` removes it successfully, and subsequent `contains(null)` returns false.

---

### Q20. Combination of HashSet operations

What is the output?

```java
HashSet<Integer> set = new HashSet<>(
    Arrays.asList(1, 2, 3, 4, 5, 6)
);

Iterator<Integer> itr = set.iterator();

while (itr.hasNext()) {

    int n = itr.next();

    if (n % 2 == 0) {
        itr.remove();
    }
}

set.add(10);
set.add(3);
set.remove(1);

System.out.println(set.size());
System.out.println(set.contains(2));
System.out.println(set.contains(3));
System.out.println(set.contains(10));
```

A)

```text
4
false
true
true
```

B)

```text
3
false
true
true
```

C)

```text
5
true
true
true
```

D) ConcurrentModificationException

**Answer: A**

Explanation:

Initial elements: `{1, 2, 3, 4, 5, 6}`

1. Iterator removes 2, 4 and 6.
2. Remaining elements: `{1, 3, 5}`.
3. Add 10: `{1, 3, 5, 10}`.
4. Add 3: ignored because duplicate.
5. Remove 1: `{3, 5, 10}`.

Therefore, the actual output is:

```text
3
false
true
true
```

(Correct answer: B)

---

## Important HashSet methods - Quick revision

| Method | Purpose |
| --- | --- |
| `add(e)` | Adds unique element |
| `remove(e)` | Removes element |
| `contains(e)` | Checks existence |
| `size()` | Returns element count |
| `isEmpty()` | Checks whether empty |
| `clear()` | Removes all elements |
| `iterator()` | Traverses elements |
| `addAll(c)` | Union operation |
| `retainAll(c)` | Intersection operation |
| `removeAll(c)` | Removes common elements |
| `removeIf(p)` | Removes matching elements |

## Critical edge cases for Infosys

1. HashSet permits one null element.
2. Duplicate elements are not allowed.
3. Insertion order is not guaranteed.
4. `add()` returns false for duplicates.
5. `remove()` returns false if the element does not exist.
6. `Iterator.remove()` is safe during traversal.
7. Direct structural modification during iteration may cause ConcurrentModificationException.
8. `equals()` and `hashCode()` must be overridden consistently.
9. Modifying hash-related fields after insertion can break lookup.
10. HashSet is not synchronized.
11. HashSet equality does not depend on insertion order.
12. HashSet does not provide index-based operations like ArrayList.

**Important preparation point:** Q15-Q17 are particularly important for understanding how HashSet works internally with custom objects. Q8-Q11 cover safe and unsafe modification during traversal.

### ChatGPT

# Java HashMap - 20 MCQs (Moderate to Advanced)

**Infosys Assessment Preparation**

**Topics:** `HashMap<Integer, String>`, `HashMap<String, Integer>`, `put()`, `get()`, `remove()`, `replace()`, `putIfAbsent()`, `containsKey()`, `containsValue()`, duplicate keys, null keys, null values, traversal, `entrySet()`, `keySet()`, `values()`, `compute()`, `merge()`, and edge cases.

**Assume imports:**

```java
import java.util.*;
```

---

### Q1. Duplicate keys using put()

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(1, "Spring");

System.out.println(map.size());
System.out.println(map.get(1));
```

A)

```text
3
Java
```

B)

```text
2
Spring
```

C)

```text
2
Java
```

D)

```text
3
Spring
```

**Answer: B**

Explanation: HashMap does not allow duplicate keys. When an existing key is inserted again, its value is replaced. Size remains 2.

---

### Q2. put() return value

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

System.out.println(map.put(1, "Java"));
System.out.println(map.put(1, "Python"));
System.out.println(map.put(2, "Spring"));
```

A)

```text
null
Java
null
```

B)

```text
Java
Python
Spring
```

C)

```text
null
null
null
```

D) Compilation error

**Answer: A**

Explanation: `put()` returns the previous value associated with the key.

- First insertion: null.
- Second insertion: Java.
- Third insertion: null.

---

### Q3. get() with a nonexistent key

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.get(3));
System.out.println(map.getOrDefault(3, "Not Found"));
```

A)

```text
Not Found
Not Found
```

B)

```text
null
Not Found
```

C)

```text
null
null
```

D) NullPointerException

**Answer: B**

Explanation:

- `get()` returns null if the key is absent.
- `getOrDefault()` returns the specified default value if the key is absent.

---

### Q4. Difference between containsKey() and containsValue()

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(10, "Java");
map.put(20, "Python");

System.out.println(map.containsKey(10));
System.out.println(map.containsValue("Java"));
System.out.println(map.containsKey("Java"));
```

A)

```text
true
true
false
```

B)

```text
true
false
true
```

C)

```text
false
true
true
```

D)

```text
true
true
true
```

**Answer: A**

Explanation:

- `containsKey()` checks keys.
- `containsValue()` checks values.
- Java is a value, not a key.

---

### Q5. remove(key)

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");

System.out.println(map.remove(2));
System.out.println(map.remove(5));
System.out.println(map.size());
```

A)

```text
Python
null
2
```

B)

```text
true
false
2
```

C)

```text
Python
Python
3
```

D) Compilation error

**Answer: A**

Explanation: `remove(key)` returns the removed value. If the key does not exist, it returns null.

---

### Q6. remove(key, value)

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.remove(1, "Python"));
System.out.println(map.remove(1, "Java"));

System.out.println(map);
```

A)

```text
true
false
{2=Python}
```

B)

```text
false
true
{2=Python}
```

C)

```text
false
false
{1=Java, 2=Python}
```

D) Compilation error

**Answer: B**

Explanation: `remove(key, value)` removes an entry only if both key and value match.

---

### Q7. replace(key, value)

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.replace(1, "Spring"));
System.out.println(map.replace(3, "C++"));

System.out.println(map.get(1));
System.out.println(map.size());
```

A)

```text
Java
null
Spring
2
```

B)

```text
Spring
C++
Spring
3
```

C)

```text
null
null
Java
2
```

D) Compilation error

**Answer: A**

Explanation:

- `replace(key, value)` replaces only if the key exists.
- It returns the previous value.
- If the key does not exist, it returns null.

---

### Q8. replace(key, oldValue, newValue)

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");

System.out.println(map.replace(1, "Python", "Spring"));
System.out.println(map.replace(1, "Java", "Spring"));

System.out.println(map.get(1));
```

A)

```text
true
false
Java
```

B)

```text
false
true
Spring
```

C)

```text
true
true
Spring
```

D)

```text
false
false
Java
```

**Answer: B**

Explanation: The three-argument replace operation updates the value only if the existing value matches the specified old value.

---

### Q9. putIfAbsent()

What is the output?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");

System.out.println(map.putIfAbsent(1, "Python"));
System.out.println(map.putIfAbsent(2, "Spring"));

System.out.println(map.get(1));
System.out.println(map.get(2));
```

A)

```text
Java
null
Java
Spring
```

B)

```text
Python
Spring
Python
Spring
```

C)

```text
null
null
Python
Spring
```

D) Compilation error

**Answer: A**

Explanation: `putIfAbsent()` inserts a value only when the key is absent or currently mapped to null.

- Key 1 already maps to Java, so no replacement.
- Key 2 is absent, so Spring is inserted.

---

### Q10. Null key and null values

What is the output?

```java
HashMap<String, Integer> map = new HashMap<>();

map.put(null, 10);
map.put("A", null);
map.put(null, 20);
map.put("B", 30);

System.out.println(map.size());
System.out.println(map.get(null));
System.out.println(map.get("A"));
```

A)

```text
4
10
null
```

B)

```text
3
20
null
```

C)

```text
3
10
null
```

D) NullPointerException

**Answer: B**

Explanation:

- HashMap allows one null key.
- HashMap allows multiple null values.
- Inserting null key again replaces its previous value.

---

### Q11. Distinguishing absent key and null value

What is the output?

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("A", null);

System.out.println(map.get("A"));
System.out.println(map.get("B"));

System.out.println(map.containsKey("A"));
System.out.println(map.containsKey("B"));
```

A)

```text
null
null
true
false
```

B)

```text
null
null
false
false
```

C)

```text
0
0
true
true
```

D) NullPointerException

**Answer: A**

Explanation: `get()` returns null in both cases, but `containsKey()` distinguishes a present key with a null value from an absent key.

---

### Q12. Updating values using get()

What is the output?

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("A", 10);
map.put("B", 20);
map.put("C", 30);

map.put("A", map.get("A") + map.get("B"));

System.out.println(map.get("A"));
System.out.println(map.size());
```

A)

```text
10
3
```

B)

```text
30
3
```

C)

```text
30
4
```

D) NullPointerException

**Answer: B**

Explanation: `get("A") + get("B")` evaluates to 10 + 20 = 30. Existing key A is updated, so size remains 3.

---

### Q13. Traversal using entrySet()

What is the correct way to traverse both keys and values?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

for (Map.Entry<Integer, String> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " " + entry.getValue());
}
```

A) Compilation error

B) Correct traversal of key-value pairs

C) Only values are printed

D) ConcurrentModificationException always occurs

**Answer: B**

Explanation: `entrySet()` returns a set of key-value entries.

- `getKey()` retrieves the key.
- `getValue()` retrieves the value.

Traversal order is not guaranteed.

---

### Q14. Traversal using keySet()

What is the output?

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(1, 10);
map.put(2, 20);
map.put(3, 30);

int sum = 0;

for (Integer key : map.keySet()) {
    sum += map.get(key);
}

System.out.println(sum);
```

A) 6

B) 30

C) 60

D) Depends on HashMap order

**Answer: C) 60**

Explanation: `keySet()` provides all keys. `get(key)` retrieves corresponding values. Although traversal order is unspecified, the sum remains 60.

---

### Q15. Modifying values during entrySet() traversal

What is the output?

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(1, 10);
map.put(2, 20);
map.put(3, 30);

for (Map.Entry<Integer, Integer> entry : map.entrySet()) {
    entry.setValue(entry.getValue() * 2);
}

System.out.println(map.get(1));
System.out.println(map.get(2));
System.out.println(map.get(3));
```

A)

```text
10
20
30
```

B)

```text
20
40
60
```

C) ConcurrentModificationException

D) Compilation error

**Answer: B**

Explanation: `Map.Entry.setValue()` changes an existing value without structurally modifying the HashMap.

---

### Q16. ConcurrentModificationException during traversal

What happens?

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");

for (Integer key : map.keySet()) {
    if (key == 2) {
        map.remove(key);
    }
}
```

A) Always removes key 2 successfully.

B) ConcurrentModificationException may occur.

C) Compilation error.

D) IllegalStateException.

**Answer: B**

Explanation: Direct structural modification of the HashMap during iterator-based traversal can cause ConcurrentModificationException.

Safe alternative:

```java
Iterator<Integer> itr = map.keySet().iterator();

while (itr.hasNext()) {
    Integer key = itr.next();

    if (key == 2) {
        itr.remove();
    }
}
```

---

### Q17. compute() method

What is the output?

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("A", 10);
map.put("B", 20);

map.compute("A", (key, value) -> value + 5);

map.compute("B", (key, value) -> value * 2);

System.out.println(map.get("A"));
System.out.println(map.get("B"));
```

A)

```text
10
20
```

B)

```text
15
40
```

C)

```text
5
40
```

D) Compilation error

**Answer: B**

Explanation: `compute()` calculates a new value using the existing key and its current value.

- A: 10 + 5 = 15.
- B: 20 × 2 = 40.

---

### Q18. computeIfAbsent()

What is the output?

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("A", 10);

map.computeIfAbsent("A", key -> 100);
map.computeIfAbsent("B", key -> 200);

System.out.println(map.get("A"));
System.out.println(map.get("B"));
```

A)

```text
100
200
```

B)

```text
10
200
```

C)

```text
10
null
```

D) Compilation error

**Answer: B**

Explanation: `computeIfAbsent()` calculates and inserts a value only if the key is absent or currently mapped to null.

---

### Q19. merge() method

What is the output?

```java
HashMap<String, Integer> map = new HashMap<>();

map.put("Java", 10);
map.put("Python", 20);

map.merge("Java", 5, (oldValue, newValue) -> oldValue + newValue);

map.merge("C++", 15, (oldValue, newValue) -> oldValue + newValue);

System.out.println(map.get("Java"));
System.out.println(map.get("C++"));
```

A)

```text
10
15
```

B)

```text
15
15
```

C)

```text
5
15
```

D) NullPointerException

**Answer: B**

Explanation:

- Existing Java value: 10 + 5 = 15.
- C++ key is absent, so 15 is inserted directly.

---

### Q20. Advanced combination of put(), replace(), remove() and get()

What is the output?

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(1, 10);
map.put(2, 20);
map.put(3, 30);

map.put(2, map.get(1) + map.get(3));

map.replace(1, map.get(2) - 10);

map.remove(3);

map.putIfAbsent(4, map.get(2) + map.get(1));

System.out.println(map.size());
System.out.println(map.get(1));
System.out.println(map.get(2));
System.out.println(map.get(3));
System.out.println(map.get(4));
```

A)

```text
3
30
40
null
70
```

B)

```text
3
40
40
null
80
```

C)

```text
4
30
40
30
70
```

D)

```text
4
30
40
null
70
```

**Answer: A**

Explanation - step by step:

Initial map:

```text
{1=10, 2=20, 3=30}
```

1. `put(2, 10 + 30)`:

```text
{1=10, 2=40, 3=30}
```

2. `replace(1, 40 - 10)`:

```text
{1=30, 2=40, 3=30}
```

3. `remove(3)`:

```text
{1=30, 2=40}
```

4. `putIfAbsent(4, 40 + 30)`:

```text
{1=30, 2=40, 4=70}
```

Final size = 3.

---

## Quick revision - HashMap methods

| Method | Purpose |
| --- | --- |
| `put(k,v)` | Insert or update |
| `get(k)` | Retrieve value |
| `getOrDefault(k,v)` | Retrieve with default |
| `remove(k)` | Remove by key |
| `remove(k,v)` | Remove matching key-value pair |
| `replace(k,v)` | Replace existing value |
| `replace(k,old,new)` | Conditional replacement |
| `putIfAbsent(k,v)` | Insert if absent or mapped to null |
| `containsKey(k)` | Check key |
| `containsValue(v)` | Check value |
| `keySet()` | Retrieve all keys |
| `values()` | Retrieve all values |
| `entrySet()` | Retrieve key-value entries |
| `compute()` | Recalculate value |
| `computeIfAbsent()` | Calculate if absent or null |
| `computeIfPresent()` | Calculate if present and non-null |
| `merge()` | Merge existing and supplied values |
| `clear()` | Remove all entries |

## Important Infosys edge cases

1. HashMap allows one null key and multiple null values.
2. Duplicate keys replace existing values.
3. Duplicate values are allowed.
4. `put()` returns the previous value.
5. `get()` returns null for an absent key or a key mapped to null.
6. `containsKey()` distinguishes these two cases.
7. `replace()` does not insert a missing key.
8. `putIfAbsent()` also inserts when the existing mapping is null.
9. `entry.setValue()` is a non-structural modification.
10. Direct structural modification during iteration may cause ConcurrentModificationException.
11. HashMap does not guarantee insertion order.
12. HashMap is not synchronized.

**My recommendation for your Infosys test:** Give extra attention to Q2, Q6, Q8, Q9, Q11, Q15, Q16 and Q20. These are particularly useful for testing overloaded methods, null handling, traversal and modification behaviour.

### ChatGPT

# Java Comparable and Comparator - 20 MCQs

(Infosys Assessment Preparation) (Moderate to Advanced)

**Topics:** Sorting custom objects based on ID, Name, Salary; ascending and descending order; `Comparable`, `Comparator`, `compareTo()`, `compare()`, lambda expressions, anonymous classes, multiple-field sorting, and tie-breaking.

**Important rules:**

```java
// Comparable: Natural ordering
class Employee implements Comparable<Employee> {
    public int compareTo(Employee e) {
        return this.id - e.id;
    }
}

// Comparator: Custom ordering
Comparator<Employee> c =
    (e1, e2) -> e1.salary - e2.salary;
```

For Strings:

```java
e1.name.compareTo(e2.name); // Ascending
e2.name.compareTo(e1.name); // Descending
```

Assume necessary imports and getters/setters are available. Each question gives the relevant class and sorting logic.

---

## Q1. Comparable - ID ascending order

What is the output?

```java
class Employee implements Comparable<Employee> {
    int id;

    Employee(int id) {
        this.id = id;
    }

    public int compareTo(Employee e) {
        return this.id - e.id;
    }

    public String toString() {
        return id + "";
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(30));
list.add(new Employee(10));
list.add(new Employee(20));

Collections.sort(list);

System.out.println(list);
```

A) `[30, 20, 10]`

B) `[10, 20, 30]`

C) `[20, 10, 30]`

D) Compilation error

**Answer: B) `[10, 20, 30]`**

Explanation: `this.id - e.id` sorts in ascending order. `Collections.sort()` uses the class's natural ordering defined by Comparable.

---

## Q2. Comparable - ID descending order

What is the output?

```java
class Employee implements Comparable<Employee> {
    int id;

    Employee(int id) {
        this.id = id;
    }

    public int compareTo(Employee e) {
        return e.id - this.id;
    }

    public String toString() {
        return id + "";
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(10));
list.add(new Employee(30));
list.add(new Employee(20));

Collections.sort(list);

System.out.println(list);
```

A) `[10, 20, 30]`

B) `[30, 20, 10]`

C) `[20, 30, 10]`

D) `[10, 30, 20]`

**Answer: B) `[30, 20, 10]`**

Explanation: `e.id - this.id` reverses the comparison and produces descending order.

---

## Q3. Comparator class - Salary ascending

What is the output?

```java
class Employee {
    int id;
    int salary;

    Employee(int id, int salary) {
        this.id = id;
        this.salary = salary;
    }

    public String toString() {
        return id + "";
    }
}

class SalaryComparator implements Comparator<Employee> {

    public int compare(Employee e1, Employee e2) {
        return e1.salary - e2.salary;
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(1, 50000));
list.add(new Employee(2, 30000));
list.add(new Employee(3, 40000));

Collections.sort(list, new SalaryComparator());

System.out.println(list);
```

A) `[1, 2, 3]`

B) `[2, 3, 1]`

C) `[3, 2, 1]`

D) `[1, 3, 2]`

**Answer: B) `[2, 3, 1]`**

Explanation: Salary ascending means lowest salary first: 30000, 40000, 50000.

---

## Q4. Comparator class - Salary descending

What is the output?

```java
class SalaryComparator implements Comparator<Employee> {

    public int compare(Employee e1, Employee e2) {
        return e2.salary - e1.salary;
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(1, 50000));
list.add(new Employee(2, 30000));
list.add(new Employee(3, 40000));

Collections.sort(list, new SalaryComparator());

System.out.println(list);
```

A) `[2, 3, 1]`

B) `[1, 3, 2]`

C) `[3, 1, 2]`

D) `[1, 2, 3]`

**Answer: B) `[1, 3, 2]`**

Explanation: `e2.salary - e1.salary` sorts salaries from highest to lowest.

---

## Q5. Comparator - Name ascending

What is the output?

```java
class Employee {
    String name;

    Employee(String name) {
        this.name = name;
    }

    public String toString() {
        return name;
    }
}

class NameComparator implements Comparator<Employee> {

    public int compare(Employee e1, Employee e2) {
        return e1.name.compareTo(e2.name);
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee("Rahul"));
list.add(new Employee("Arun"));
list.add(new Employee("Kiran"));

Collections.sort(list, new NameComparator());

System.out.println(list);
```

A) `[Rahul, Kiran, Arun]`

B) `[Arun, Kiran, Rahul]`

C) `[Kiran, Arun, Rahul]`

D) `[Rahul, Arun, Kiran]`

**Answer: B) `[Arun, Kiran, Rahul]`**

Explanation: String `compareTo()` sorts lexicographically (dictionary-like ordering, based on Unicode values).

---

## Q6. Comparator - Name descending

What is the output?

```java
class NameComparator implements Comparator<Employee> {

    public int compare(Employee e1, Employee e2) {
        return e2.name.compareTo(e1.name);
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee("Rahul"));
list.add(new Employee("Arun"));
list.add(new Employee("Kiran"));

Collections.sort(list, new NameComparator());

System.out.println(list);
```

A) `[Arun, Kiran, Rahul]`

B) `[Rahul, Kiran, Arun]`

C) `[Kiran, Rahul, Arun]`

D) `[Rahul, Arun, Kiran]`

**Answer: B) `[Rahul, Kiran, Arun]`**

Explanation: Reversing the String comparison produces descending alphabetical order.

---

## Q7. Comparator using Lambda - ID ascending

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(30, 50000));
list.add(new Employee(10, 30000));
list.add(new Employee(20, 40000));

list.sort((e1, e2) -> e1.id - e2.id);

System.out.println(list);
```

A) `[30, 20, 10]`

B) `[10, 20, 30]`

C) `[20, 10, 30]`

D) Compilation error

**Answer: B) `[10, 20, 30]`**

Explanation: Lambda expression implements Comparator's `compare()` method. `list.sort()` accepts a Comparator.

---

## Q8. Comparator using Lambda - Salary descending

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(1, 40000));
list.add(new Employee(2, 60000));
list.add(new Employee(3, 30000));

list.sort((e1, e2) -> e2.salary - e1.salary);

System.out.println(list);
```

A) `[3, 1, 2]`

B) `[2, 1, 3]`

C) `[1, 2, 3]`

D) `[3, 2, 1]`

**Answer: B) `[2, 1, 3]`**

Explanation: Salary descending: 60000, 40000, 30000.

---

## Q9. Multiple fields - Salary ascending, ID ascending

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(3, 40000));
list.add(new Employee(1, 30000));
list.add(new Employee(2, 40000));
list.add(new Employee(4, 30000));

list.sort(
    Comparator.comparingInt((Employee e) -> e.salary)
              .thenComparingInt(e -> e.id)
);

System.out.println(list);
```

A) `[1, 4, 2, 3]`

B) `[4, 1, 3, 2]`

C) `[2, 3, 1, 4]`

D) `[1, 2, 3, 4]`

**Answer: A) `[1, 4, 2, 3]`**

Explanation:

First sort by salary ascending:

- 30000: IDs 1, 4
- 40000: IDs 2, 3

Then `thenComparingInt()` sorts equal salaries by ID ascending.

---

## Q10. Multiple fields - Salary descending, ID ascending

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(3, 40000));
list.add(new Employee(1, 30000));
list.add(new Employee(2, 40000));
list.add(new Employee(4, 30000));

list.sort(
    Comparator.comparingInt((Employee e) -> e.salary)
              .reversed()
              .thenComparingInt(e -> e.id)
);

System.out.println(list);
```

A) `[2, 3, 1, 4]`

B) `[3, 2, 4, 1]`

C) `[1, 4, 2, 3]`

D) `[4, 1, 3, 2]`

**Answer: A) `[2, 3, 1, 4]`**

Explanation:

1. Salary descending: 40000 before 30000.
2. Equal salaries are sorted by ID ascending.

Important: `reversed()` applies to the salary comparator before `thenComparingInt()` is added.

---

## Q11. Comparable and Comparator together

What is the output?

```java
class Employee implements Comparable<Employee> {
    int id;
    int salary;

    Employee(int id, int salary) {
        this.id = id;
        this.salary = salary;
    }

    public int compareTo(Employee e) {
        return this.id - e.id;
    }

    public String toString() {
        return id + "";
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(3, 30000));
list.add(new Employee(1, 50000));
list.add(new Employee(2, 40000));

Collections.sort(
    list,
    (e1, e2) -> e2.salary - e1.salary
);

System.out.println(list);
```

A) `[1, 2, 3]`

B) `[3, 2, 1]`

C) `[1, 3, 2]`

D) `[2, 1, 3]`

**Answer: A) `[1, 2, 3]`**

Explanation: When a Comparator is explicitly passed to `Collections.sort()`, it takes precedence over the natural ordering defined by Comparable.

Salary descending gives 50000, 40000, 30000, corresponding to IDs 1, 2, 3.

---

## Q12. Collections.sort() without Comparator

What happens?

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(3));
list.add(new Employee(1));
list.add(new Employee(2));

Collections.sort(list);
```

A) Sorts by ID automatically.

B) Compilation error.

C) ClassCastException at runtime.

D) NullPointerException.

**Answer: C) ClassCastException**

Explanation: `Collections.sort(list)` requires the elements to implement Comparable. Since Employee does not implement Comparable, the runtime cannot determine natural ordering.

---

## Q13. Comparator returns zero

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(1, 30000));
list.add(new Employee(2, 30000));
list.add(new Employee(3, 30000));

list.sort((e1, e2) -> e1.salary - e2.salary);

for (Employee e : list) {
    System.out.print(e.id + " ");
}
```

A) `3 2 1`

B) `1 2 3`

C) Any order is guaranteed.

D) Compilation error.

**Answer: B) `1 2 3`**

Explanation: All salary comparisons return zero. Java's `List.sort()` is stable, so elements with equal comparator results retain their original relative order.

---

## Q14. String comparison - Case sensitivity

What is the output?

```java
ArrayList<String> list = new ArrayList<>();

list.add("banana");
list.add("Apple");
list.add("apple");

Collections.sort(list);

System.out.println(list);
```

A) `[Apple, apple, banana]`

B) `[apple, Apple, banana]`

C) `[banana, Apple, apple]`

D) `[Apple, banana, apple]`

**Answer: A) `[Apple, apple, banana]`**

Explanation: String natural ordering is case-sensitive and based on Unicode values. Uppercase letters sort before lowercase letters in this example.

---

## Q15. Comparator using comparing()

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(1, 50000));
list.add(new Employee(2, 30000));
list.add(new Employee(3, 40000));

list.sort(
    Comparator.comparing(e -> e.salary)
);

System.out.println(list);
```

A) `[1, 2, 3]`

B) `[2, 3, 1]`

C) `[3, 2, 1]`

D) Compilation error.

**Answer: B) `[2, 3, 1]`**

Explanation: `Comparator.comparing()` creates a comparator using the extracted salary key, in ascending natural order.

---

## Q16. Comparator reversed()

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(1, 50000));
list.add(new Employee(2, 30000));
list.add(new Employee(3, 40000));

list.sort(
    Comparator.comparingInt((Employee e) -> e.salary)
              .reversed()
);

System.out.println(list);
```

A) `[2, 3, 1]`

B) `[1, 3, 2]`

C) `[3, 1, 2]`

D) `[1, 2, 3]`

**Answer: B) `[1, 3, 2]`**

Explanation: The comparator first sorts salary ascending, then `reversed()` reverses the ordering.

---

## Q17. Anonymous Comparator class

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee(1, 40000));
list.add(new Employee(2, 60000));
list.add(new Employee(3, 20000));

Collections.sort(list, new Comparator<Employee>() {

    public int compare(Employee e1, Employee e2) {
        return e1.salary - e2.salary;
    }
});

System.out.println(list);
```

A) `[2, 1, 3]`

B) `[3, 1, 2]`

C) `[1, 2, 3]`

D) `[2, 3, 1]`

**Answer: B) `[3, 1, 2]`**

Explanation: Anonymous Comparator class sorts employees based on salary ascending: 20000, 40000, 60000.

---

## Q18. Comparable - String name ascending

What is the output?

```java
class Employee implements Comparable<Employee> {

    String name;

    Employee(String name) {
        this.name = name;
    }

    public int compareTo(Employee e) {
        return this.name.compareTo(e.name);
    }

    public String toString() {
        return name;
    }
}

ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee("Vijay"));
list.add(new Employee("Arun"));
list.add(new Employee("Kiran"));

Collections.sort(list);

System.out.println(list);
```

A) `[Vijay, Kiran, Arun]`

B) `[Arun, Kiran, Vijay]`

C) `[Kiran, Arun, Vijay]`

D) `[Vijay, Arun, Kiran]`

**Answer: B) `[Arun, Kiran, Vijay]`**

Explanation: Comparable defines natural ordering based on the employee name. `String.compareTo()` sorts alphabetically.

---

## Q19. Multiple-field comparator - Name ascending, Salary descending

What is the output?

```java
ArrayList<Employee> list = new ArrayList<>();

list.add(new Employee("Arun", 30000));
list.add(new Employee("Arun", 50000));
list.add(new Employee("Bala", 40000));
list.add(new Employee("Bala", 20000));

list.sort(
    Comparator.comparing((Employee e) -> e.name)
              .thenComparing(
                  Comparator.comparingInt((Employee e) -> e.salary)
                            .reversed()
              )
);

for (Employee e : list) {
    System.out.println(e.name + " " + e.salary);
}
```

A)

```text
Arun 30000
Arun 50000
Bala 20000
Bala 40000
```

B)

```text
Arun 50000
Arun 30000
Bala 40000
Bala 20000
```

C)

```text
Bala 40000
Bala 20000
Arun 50000
Arun 30000
```

D)

```text
Arun 50000
Bala 40000
Arun 30000
Bala 20000
```

**Answer: B**

Explanation:

First field: Name ascending.

Second field: Salary descending for employees with the same name.

---

## Q20. Tricky - Comparator integer subtraction overflow

What is the correct answer?

```java
ArrayList<Integer> list = new ArrayList<>();

list.add(Integer.MAX_VALUE);
list.add(-1);
list.add(0);

list.sort((a, b) -> a - b);

System.out.println(list);
```

A) `[-1, 0, 2147483647]`

B) `[0, -1, 2147483647]`

C) `[2147483647, 0, -1]`

D) Sorting may produce an incorrect result due to integer overflow.

**Answer: D**

Explanation: Subtracting two integers in a comparator can overflow.

For safe ascending integer sorting, use:

```java
list.sort(Integer::compare);
```

For descending:

```java
list.sort(Comparator.reverseOrder());
```

---

## Final revision - Comparable vs Comparator

| Comparable | Comparator |
| --- | --- |
| `implements Comparable<T>` | `implements Comparator<T>` |
| `compareTo()` | `compare()` |
| Defined inside the class | Can be a separate class |
| Defines natural ordering | Defines custom ordering |
| `Collections.sort(list)` | `Collections.sort(list, comparator)` |
| One natural ordering | Multiple custom orderings |

### Ascending and descending syntax

| Requirement | Syntax |
| --- | --- |
| ID ascending | `e1.id - e2.id` |
| ID descending | `e2.id - e1.id` |
| Salary ascending | `Integer.compare(e1.salary, e2.salary)` |
| Salary descending | `Integer.compare(e2.salary, e1.salary)` |
| Name ascending | `e1.name.compareTo(e2.name)` |
| Name descending | `e2.name.compareTo(e1.name)` |
| Salary ascending using Comparator | `Comparator.comparingInt(e -> e.salary)` |
| Salary descending | `Comparator.comparingInt((Employee e) -> e.salary).reversed()` |
| Name ascending | `Comparator.comparing(e -> e.name)` |
| Multiple fields | `comparing(...).thenComparing(...)` |

### Five important exam traps

1. If both Comparable and Comparator exist, an explicitly supplied Comparator takes precedence.
2. `compareTo()` and `compare()` must return negative, zero or positive values, not necessarily -1, 0 or 1.
3. `Collections.sort(list)` requires Comparable.
4. Java's list sorting is stable: equal elements retain their relative order.
5. Avoid integer subtraction in comparators because of overflow; prefer `Integer.compare()` and `Comparator.comparingInt()`.

**Preparation priority:** Q9, Q10, Q11, Q12, Q13, Q19 and Q20 are particularly important for code-output questions involving sorting.

### ChatGPT

# Java Lambda Expressions - 50 Output-Based MCQs

These questions cover functional interfaces, different lambda-expression syntaxes, single-line and multi-line lambdas, method references, and the four important functional interfaces: **`Predicate`**, **`Function`**, **`Consumer`**, and **`Supplier`**.

**Assume Java 8 or later.** Required imports are available:

```java
import java.util.*;
import java.util.function.*;
```

## Section 1: Functional Interfaces and Lambda Basics

### Q1. What is the output?

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}

public class Main {
    public static void main(String[] args) {
        Calculator c = (a, b) -> a + b;
        System.out.println(c.calculate(10, 20));
    }
}
```

A) 10
B) 20
C) 30
D) Compilation error

**Answer: C) 30**

**Explanation:** A lambda implements the single abstract method of a functional interface. Here, `calculate()` returns the sum.

---

### Q2. What is the output?

```java
@FunctionalInterface
interface Message {
    void display();
}

public class Main {
    public static void main(String[] args) {
        Message m = () -> System.out.println("Hello Java");
        m.display();
    }
}
```

A) Hello Java
B) null
C) Compilation error
D) No output

**Answer: A) Hello Java**

**Explanation:** A lambda with no parameters uses empty parentheses `()`. The lambda body executes when `display()` is called.

---

### Q3. What is the output?

```java
interface Test {
    int show(int a);
}

public class Main {
    public static void main(String[] args) {
        Test t = a -> a * a;
        System.out.println(t.show(5));
    }
}
```

A) 10
B) 25
C) 5
D) Compilation error

**Answer: B) 25**

**Explanation:** Parentheses around a single parameter are optional. `a -> a * a` returns the square of the argument.

---

### Q4. What is the output?

```java
interface Demo {
    int calculate(int a, int b);
}

public class Main {
    public static void main(String[] args) {
        Demo d = (int a, int b) -> a * b;
        System.out.println(d.calculate(4, 5));
    }
}
```

A) 9
B) 20
C) 45
D) Compilation error

**Answer: B) 20**

**Explanation:** Explicit parameter types are allowed in lambda expressions. Both parameters must have their types declared when using this style.

---

### Q5. What is the output?

```java
interface Printer {
    void print(String s);
}

public class Main {
    public static void main(String[] args) {
        Printer p = s -> {
            System.out.println("Value: " + s);
            System.out.println(s.length());
        };

        p.print("Java");
    }
}
```

A)

```text
Value: Java
4
```

B)

```text
Java
4
```

C) Compilation error
D) Value: Java

**Answer: A**

**Explanation:** A multi-line lambda uses curly braces. Since the method returns `void`, explicit `return` is not required.

---

### Q6. What is the output?

```java
interface Operation {
    int execute(int a);
}

public class Main {
    public static void main(String[] args) {
        Operation op = a -> {
            int result = a * 2;
            return result + 5;
        };

        System.out.println(op.execute(10));
    }
}
```

A) 20
B) 25
C) 15
D) Compilation error

**Answer: B) 25**

**Explanation:** Multi-line lambdas with non-void return types must return a compatible value.

---

### Q7. Which statement about a functional interface is correct?

A) It must contain exactly one method in total.
B) It can contain multiple abstract methods.
C) It can contain only one abstract method but multiple default and static methods.
D) It cannot contain default methods.

**Answer: C**

**Explanation:** A functional interface has exactly one abstract method. It can also have multiple default and static methods. Methods inherited from `Object` do not count towards the single abstract method restriction.

---

### Q8. What happens when you compile this code?

```java
@FunctionalInterface
interface MyInterface {
    void display();
    void print();
}
```

A) Compiles successfully
B) Compilation error
C) Runtime exception
D) Only the first method is considered

**Answer: B) Compilation error**

**Explanation:** The interface declares two abstract methods, so it cannot be a functional interface.

---

### Q9. What is the output?

```java
interface Demo {
    void show();
}

public class Main {
    public static void main(String[] args) {
        Demo d = () -> System.out.println("Lambda");

        d.show();
        d.show();
    }
}
```

A) Lambda
B) Lambda Lambda
C) Compilation error
D) No output

**Answer: B) Lambda Lambda**

**Explanation:** The lambda body executes every time the functional interface method is invoked.

---

### Q10. What is the output?

```java
interface Test {
    int calculate(int a);
}

public class Main {
    public static void main(String[] args) {
        Test t = a -> a + 10;

        System.out.println(t.calculate(5));
        System.out.println(t.calculate(15));
    }
}
```

A)

```text
15
25
```

B)

```text
5
15
```

C)

```text
10
10
```

D) Compilation error

**Answer: A**

**Explanation:** The lambda is reused with different arguments. It adds 10 to each argument.

---

## Section 2: Predicate Functional Interface

`Predicate<T>` represents a condition and has the following abstract method:

```java
boolean test(T t);
```

### Q11. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = n -> n > 10;

        System.out.println(p.test(15));
        System.out.println(p.test(5));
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

D) Compilation error

**Answer: A**

**Explanation:** `Predicate.test()` evaluates the condition and returns a boolean.

---

### Q12. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = n -> n % 2 == 0;

        System.out.println(p.test(8));
        System.out.println(p.test(9));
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

D) Compilation error

**Answer: A**

**Explanation:** The predicate checks whether a number is even.

---

### Q13. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p1 = n -> n > 10;
        Predicate<Integer> p2 = n -> n < 20;

        Predicate<Integer> p3 = p1.and(p2);

        System.out.println(p3.test(15));
        System.out.println(p3.test(25));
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

D) Compilation error

**Answer: A**

**Explanation:** `and()` combines two predicates using logical AND. The number must satisfy both conditions.

---

### Q14. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p1 = n -> n > 10;
        Predicate<Integer> p2 = n -> n % 2 == 0;

        Predicate<Integer> p3 = p1.or(p2);

        System.out.println(p3.test(5));
        System.out.println(p3.test(12));
    }
}
```

A)

```text
false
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
false
```

D) Compilation error

**Answer: A**

**Explanation:** `or()` returns true when at least one predicate is true.

---

### Q15. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = n -> n > 10;

        System.out.println(p.negate().test(5));
        System.out.println(p.negate().test(15));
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

D) Compilation error

**Answer: A**

**Explanation:** `negate()` reverses the predicate's result. It converts true to false and false to true.

---

### Q16. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(10, 15, 20, 25, 30);

        Predicate<Integer> p = n -> n > 20;

        list.stream()
            .filter(p)
            .forEach(System.out::println);
    }
}
```

A)

```text
10
15
20
```

B)

```text
25
30
```

C)

```text
20
25
30
```

D) Compilation error

**Answer: B**

**Explanation:** `filter()` accepts a Predicate and retains only elements for which `test()` returns true.

---

### Q17. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<String> p = s -> s.startsWith("J");

        System.out.println(p.test("Java"));
        System.out.println(p.test("Python"));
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

D) Compilation error

**Answer: A**

**Explanation:** `startsWith("J")` checks whether the string begins with uppercase `J`.

---

### Q18. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<String> p = s -> s.length() >= 5;

        System.out.println(p.test("Java"));
        System.out.println(p.test("Python"));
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

D) Compilation error

**Answer: B**

**Explanation:** `"Java"` has length 4, while `"Python"` has length 6.

---

### Q19. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<Integer> p = n -> n > 0;

        Predicate<Integer> q = p.and(n -> n < 100);

        System.out.println(q.test(50));
        System.out.println(q.test(150));
        System.out.println(q.test(-5));
    }
}
```

A)

```text
true
false
false
```

B)

```text
true
true
false
```

C)

```text
false
false
true
```

D) Compilation error

**Answer: A**

**Explanation:** Both conditions must be true: the number must be greater than 0 and less than 100.

---

### Q20. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Predicate<String> p = Predicate.isEqual("Java");

        System.out.println(p.test("Java"));
        System.out.println(p.test("java"));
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

D) Compilation error

**Answer: A**

**Explanation:** `Predicate.isEqual()` creates a predicate that checks equality using `equals()`. String equality is case-sensitive.

---

## Section 3: Function Functional Interface

`Function<T, R>` accepts an input of type `T` and returns a result of type `R`.

Its abstract method is:

```java
R apply(T t);
```

### Q21. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f = n -> n * n;

        System.out.println(f.apply(5));
    }
}
```

A) 10
B) 25
C) 5
D) Compilation error

**Answer: B) 25**

**Explanation:** `apply()` executes the function and returns the square of the input.

---

### Q22. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, Integer> f = s -> s.length();

        System.out.println(f.apply("Lambda"));
    }
}
```

A) 5
B) 6
C) 7
D) Compilation error

**Answer: B) 6**

**Explanation:** The function accepts a String and returns its length as an Integer.

---

### Q23. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f1 = n -> n * 2;
        Function<Integer, Integer> f2 = n -> n + 5;

        Function<Integer, Integer> f3 = f1.andThen(f2);

        System.out.println(f3.apply(10));
    }
}
```

A) 20
B) 25
C) 30
D) 15

**Answer: B) 25**

**Explanation:** `andThen()` executes the first function and then the second.

- `f1(10) = 20`
- `f2(20) = 25`

---

### Q24. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f1 = n -> n * 2;
        Function<Integer, Integer> f2 = n -> n + 5;

        Function<Integer, Integer> f3 = f1.compose(f2);

        System.out.println(f3.apply(10));
    }
}
```

A) 25
B) 30
C) 20
D) 15

**Answer: B) 30**

**Explanation:** `compose()` executes the supplied function first.

- `f2(10) = 15`
- `f1(15) = 30`

**Remember:** `andThen()` means first this, then that. `compose()` means first the supplied function, then this.

---

### Q25. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, String> f = s -> s.toUpperCase();

        System.out.println(f.apply("java"));
    }
}
```

A) java
B) Java
C) JAVA
D) Compilation error

**Answer: C) JAVA**

**Explanation:** `toUpperCase()` converts all characters to uppercase.

---

### Q26. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, Integer> f = s -> Integer.parseInt(s);

        System.out.println(f.apply("100") + 50);
    }
}
```

A) 10050
B) 150
C) 100
D) Compilation error

**Answer: B) 150**

**Explanation:** `parseInt()` converts the String `"100"` into the integer `100`. The addition is numeric.

---

### Q27. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("java", "python", "sql");

        Function<String, Integer> f = s -> s.length();

        names.stream()
             .map(f)
             .forEach(System.out::println);
    }
}
```

A)

```text
4
6
3
```

B)

```text
java
python
sql
```

C)

```text
4
5
3
```

D) Compilation error

**Answer: A**

**Explanation:** `map()` accepts a Function and transforms each String into its length.

---

### Q28. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, String> f = n -> "Number: " + n;

        System.out.println(f.apply(25));
    }
}
```

A) 25
B) Number: 25
C) Number:
D) Compilation error

**Answer: B) Number: 25**

**Explanation:** The Function accepts an Integer and returns a String.

---

### Q29. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f = Function.identity();

        System.out.println(f.apply(100));
    }
}
```

A) 0
B) 1
C) 100
D) Compilation error

**Answer: C) 100**

**Explanation:** `Function.identity()` returns a function that returns its input unchanged.

---

### Q30. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<Integer, Integer> f = n -> n + 10;

        Function<Integer, Integer> g = f.andThen(n -> n * 2);

        System.out.println(g.apply(5));
    }
}
```

A) 20
B) 25
C) 30
D) 15

**Answer: C) 30**

**Explanation:**

- First function: `5 + 10 = 15`
- Second function: `15 * 2 = 30`

---

## Section 4: Consumer Functional Interface

`Consumer<T>` accepts an input but does not return a result.

Its abstract method is:

```java
void accept(T t);
```

### Q31. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<String> c = s -> System.out.println(s);

        c.accept("Hello");
    }
}
```

A) Hello
B) null
C) Compilation error
D) No output

**Answer: A) Hello**

**Explanation:** `Consumer.accept()` executes an operation on the input and returns nothing.

---

### Q32. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<Integer> c = n -> System.out.println(n * 2);

        c.accept(10);
    }
}
```

A) 10
B) 20
C) 100
D) Compilation error

**Answer: B) 20**

**Explanation:** The Consumer prints double the supplied number.

---

### Q33. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<String> c1 = s -> System.out.print(s);
        Consumer<String> c2 = s -> System.out.print(s.toUpperCase());

        Consumer<String> c3 = c1.andThen(c2);

        c3.accept("java");
    }
}
```

A) JAVA
B) javaJAVA
C) JAVAjava
D) Compilation error

**Answer: B) javaJAVA**

**Explanation:** `andThen()` executes the first Consumer followed by the second Consumer.

---

### Q34. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3);

        Consumer<Integer> c = n -> System.out.println(n * n);

        list.forEach(c);
    }
}
```

A)

```text
1
2
3
```

B)

```text
1
4
9
```

C)

```text
2
4
6
```

D) Compilation error

**Answer: B**

**Explanation:** `forEach()` accepts a Consumer. Each list element is passed to the Consumer.

---

### Q35. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<String> c = s -> {
            System.out.println(s.length());
            System.out.println(s.toUpperCase());
        };

        c.accept("Java");
    }
}
```

A)

```text
4
JAVA
```

B)

```text
JAVA
4
```

C)

```text
4
Java
```

D) Compilation error

**Answer: A**

**Explanation:** Statements inside a multi-line Consumer execute in their written order.

---

### Q36. What happens when you compile this code?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<Integer> c = n -> n * 2;
        c.accept(10);
    }
}
```

A) Prints 20
B) Prints 10
C) Compilation error
D) Runtime exception

**Answer: C) Compilation error**

**Explanation:** Consumer's abstract method returns `void`. The expression `n * 2` is a value-returning expression, not a valid void-compatible statement expression here. Use:

```java
Consumer<Integer> c = n -> System.out.println(n * 2);
```

---

### Q37. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<Integer> c = n -> System.out.print(n + " ");

        c.accept(10);
        c.accept(20);
        c.accept(30);
    }
}
```

A) 10 20 30
B) 60
C) 30 20 10
D) Compilation error

**Answer: A) 10 20 30**

**Explanation:** Every `accept()` call executes the Consumer independently.

---

### Q38. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Consumer<String> c1 = s -> System.out.print(s + " ");
        Consumer<String> c2 = s -> System.out.print(s.length());

        c1.andThen(c2).accept("Hello");
    }
}
```

A) Hello 5
B) 5 Hello
C) Hello
D) Compilation error

**Answer: A) Hello 5**

**Explanation:** The first Consumer prints the String, and the second prints its length.

---

## Section 5: Supplier Functional Interface

`Supplier<T>` does not accept an input but returns a result.

Its abstract method is:

```java
T get();
```

### Q39. What is the output?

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

**Explanation:** `Supplier.get()` returns a value without accepting any arguments.

---

### Q40. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Supplier<Integer> s = () -> 100;

        System.out.println(s.get() + 50);
    }
}
```

A) 100
B) 150
C) 10050
D) Compilation error

**Answer: B) 150**

**Explanation:** `get()` returns an Integer. The addition is numeric.

---

### Q41. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        int x = 10;

        Supplier<Integer> s = () -> x * 2;

        System.out.println(s.get());
    }
}
```

A) 10
B) 20
C) 0
D) Compilation error

**Answer: B) 20**

**Explanation:** A lambda can access local variables that are final or effectively final. Since `x` is not modified, it is effectively final.

---

### Q42. What happens when you compile this code?

```java
public class Main {
    public static void main(String[] args) {
        int x = 10;

        Supplier<Integer> s = () -> x * 2;

        x = 20;

        System.out.println(s.get());
    }
}
```

A) Prints 20
B) Prints 40
C) Compilation error
D) Runtime exception

**Answer: C) Compilation error**

**Explanation:** A local variable captured by a lambda must be final or effectively final. Assigning `x = 20` violates this requirement.

---

### Q43. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Supplier<Double> s = () -> Math.random();

        System.out.println(s.get() >= 0 && s.get() < 1);
    }
}
```

A) Always true
B) Always false
C) Compilation error
D) Runtime exception

**Answer: A) Always true**

**Explanation:** `Math.random()` returns a value greater than or equal to 0 and less than 1. Both calls independently satisfy the condition.

---

### Q44. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        int[] count = {0};

        Supplier<Integer> s = () -> ++count[0];

        System.out.println(s.get());
        System.out.println(s.get());
        System.out.println(s.get());
    }
}
```

A)

```text
1
1
1
```

B)

```text
1
2
3
```

C)

```text
0
1
2
```

D) Compilation error

**Answer: B**

**Explanation:** The array reference is effectively final, so it can be captured. Its contents can still be modified. Each `get()` increments the array element.

---

## Section 6: Method References

Method references provide a shorter alternative to certain lambda expressions.

Important forms:

1. Static method reference: `ClassName::staticMethod`
2. Instance method reference: `object::instanceMethod`
3. Instance method reference using a class: `ClassName::instanceMethod`
4. Constructor reference: `ClassName::new`

### Q45. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("Java", "Python", "SQL");

        list.forEach(System.out::println);
    }
}
```

A)

```text
Java
Python
SQL
```

B)

```text
SQL
Python
Java
```

C) Compilation error
D) No output

**Answer: A**

**Explanation:** `System.out::println` is an instance method reference. It is equivalent to:

```java
list.forEach(s -> System.out.println(s));
```

---

### Q46. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        Function<String, Integer> f = Integer::parseInt;

        System.out.println(f.apply("123") + 10);
    }
}
```

A) 12310
B) 133
C) Compilation error
D) 123

**Answer: B) 133**

**Explanation:** `Integer::parseInt` is a static method reference equivalent to:

```java
s -> Integer.parseInt(s)
```

---

### Q47. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("java", "python", "sql");

        list.stream()
            .map(String::toUpperCase)
            .forEach(System.out::println);
    }
}
```

A)

```text
java
python
sql
```

B)

```text
JAVA
PYTHON
SQL
```

C)

```text
Java
Python
Sql
```

D) Compilation error

**Answer: B**

**Explanation:** `String::toUpperCase` is an instance method reference using a class name. Each String becomes the receiver of the method call.

---

### Q48. What is the output?

```java
class Employee {
    String name;

    Employee(String name) {
        this.name = name;
    }

    public String toString() {
        return name;
    }
}

public class Main {
    public static void main(String[] args) {
        Function<String, Employee> f = Employee::new;

        Employee e = f.apply("Rahul");

        System.out.println(e);
    }
}
```

A) Employee
B) Rahul
C) null
D) Compilation error

**Answer: B) Rahul**

**Explanation:** `Employee::new` is a constructor reference. It is equivalent to:

```java
name -> new Employee(name)
```

The overridden `toString()` returns the employee's name.

---

### Q49. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        String str = "hello";

        Supplier<Integer> s = str::length;

        System.out.println(s.get());
    }
}
```

A) 4
B) 5
C) hello
D) Compilation error

**Answer: B) 5**

**Explanation:** `str::length` is an instance method reference to the existing String object `str`. It is equivalent to:

```java
() -> str.length()
```

---

### Q50. What is the output?

```java
public class Main {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(5, 2, 8, 1, 3);

        list.sort(Integer::compareTo);

        list.forEach(System.out::print);
    }
}
```

A) 52813
B) 12358
C) 85321
D) Compilation error

**Answer: B) 12358**

**Explanation:** `Integer::compareTo` is used as a Comparator to sort integers in ascending order. `forEach(System.out::print)` prints the sorted elements without spaces.

---

## Important exam revision: Functional interfaces

| Interface | Abstract method | Input | Return |
| --- | --- | --- | --- |
| `Predicate<T>` | `test(T)` | One | Boolean |
| `Function<T,R>` | `apply(T)` | One | Result R |
| `Consumer<T>` | `accept(T)` | One | Void |
| `Supplier<T>` | `get()` | None | Result T |

### Important methods to remember

| Interface | Methods | Purpose |
| --- | --- | --- |
| Predicate | `and()` | Logical AND |
| Predicate | `or()` | Logical OR |
| Predicate | `negate()` | Reverse result |
| Predicate | `isEqual()` | Creates equality predicate |
| Function | `andThen()` | Execute second function after first |
| Function | `compose()` | Execute supplied function before current function |
| Function | `identity()` | Returns input unchanged |
| Consumer | `andThen()` | Execute consumers sequentially |
| Supplier | `get()` | Supplies a value |

### Lambda syntax quick revision

```java
// No parameter
() -> System.out.println("Hello");

// One parameter
n -> n * 2;

// Multiple parameters
(a, b) -> a + b;

// Explicit parameter types
(int a, int b) -> a + b;

// Single-line expression
n -> n * n;

// Multi-line body
n -> {
    int result = n * 2;
    return result + 5;
};

// Static method reference
Integer::parseInt;

// Existing object's instance method
System.out::println;

// Class instance method reference
String::toUpperCase;

// Constructor reference
Employee::new;
```

**High-priority exam traps:**

1. A functional interface must have exactly one abstract method.
2. `Predicate` returns `boolean`; `Function` returns a value; `Consumer` returns `void`; `Supplier` takes no input.
3. `andThen()` and `compose()` execute functions in different orders.
4. A lambda can capture only final or effectively final local variables.
5. A multi-line lambda returning a value requires an explicit `return`.
6. `ClassName::methodName` can refer to an instance method when the first functional-interface argument becomes the method receiver.
7. `ClassName::new` represents a constructor reference.
8. A lambda does not execute when it is assigned; it executes when its functional-interface method is invoked.

### ChatGPT

# Java Regex - 50 Advanced MCQs (Pattern Matching)

**Focus:** `matches()`, `\w`, `\W`, `\d`, `\D`, `\s`, `\S`, `[a-z]`, `[A-Z]`, character classes, quantifiers, groups, boundaries, lookaheads and Java regex escaping.

Assume Java 8 or later. Each question has four options, the correct answer and a one-line explanation.

## Section 1: Character classes and predefined regex

### Q1. What is the output?

```java
String s = "Java123";
System.out.println(s.matches("\\w+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `\w` matches word characters (letters, digits and underscore); `+` requires one or more.

### Q2. What is the output?

```java
String s = "Java@123";
System.out.println(s.matches("\\w+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `@` is not a word character, so the entire string does not match `\w+`.

### Q3. What is the output?

```java
System.out.println("abc_123".matches("\\w+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `\w` includes letters, digits and underscore.

### Q4. What is the output?

```java
System.out.println("Java@123".matches("\\W+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `\W` matches non-word characters, but the input also contains word characters.

### Q5. What is the output?

```java
System.out.println("@#$".matches("\\W+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: All three characters are non-word characters.

### Q6. What is the output?

```java
System.out.println("12345".matches("\\d+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `\d` matches a digit from 0 to 9.

### Q7. What is the output?

```java
System.out.println("12A45".matches("\\d+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `A` is not a digit, so the entire string fails the pattern.

### Q8. What is the output?

```java
System.out.println("ABC".matches("\\D+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `\D` matches non-digit characters.

### Q9. What is the output?

```java
System.out.println("Java 8".matches("\\S+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `\S` matches non-whitespace characters, but the input contains a space.

### Q10. What is the output?

```java
System.out.println("Java\t8".matches(".*\\s.*"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `\s` matches whitespace, including a tab character.

## Section 2: Character ranges and combinations

### Q11. What is the output?

```java
System.out.println("abcxyz".matches("[a-z]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `[a-z]` matches lowercase English letters.

### Q12. What is the output?

```java
System.out.println("abcXYZ".matches("[a-z]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `[a-z]` does not include uppercase letters.

### Q13. What is the output?

```java
System.out.println("ABCXYZ".matches("[A-Z]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `[A-Z]` matches uppercase English letters.

### Q14. What is the output?

```java
System.out.println("Java123".matches("[a-zA-Z0-9]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: The character class allows lowercase letters, uppercase letters and digits.

### Q15. What is the output?

```java
System.out.println("Java_123".matches("[a-zA-Z0-9]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: The character class does not include underscore.

### Q16. What is the output?

```java
System.out.println("abc123".matches("[a-z]+[0-9]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: The pattern requires one or more lowercase letters followed by one or more digits.

### Q17. What is the output?

```java
System.out.println("123abc".matches("[a-z]+[0-9]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: The order is reversed; the pattern expects letters before digits.

### Q18. What is the output?

```java
System.out.println("aBcD".matches("[a-zA-Z]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `[a-zA-Z]` accepts both uppercase and lowercase letters.

### Q19. What is the output?

```java
System.out.println("abc123".matches("[^0-9]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `[^0-9]` matches any character except a digit, but the input contains digits.

### Q20. What is the output?

```java
System.out.println("Java@".matches("[^0-9]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: Every character is non-numeric, so the negated character class matches the entire string.

## Section 3: Quantifiers - `*`, `+`, `?`, `{n}`

### Q21. What is the output?

```java
System.out.println("".matches("a*"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `*` means zero or more occurrences, so an empty string is valid.

### Q22. What is the output?

```java
System.out.println("".matches("a+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `+` requires at least one occurrence of `a`.

### Q23. What is the output?

```java
System.out.println("a".matches("a?"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `?` allows zero or one occurrence of `a`.

### Q24. What is the output?

```java
System.out.println("aa".matches("a?"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `a?` allows at most one `a`, whereas the input contains two.

### Q25. What is the output?

```java
System.out.println("aaaa".matches("a{4}"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `{4}` requires exactly four occurrences of `a`.

### Q26. What is the output?

```java
System.out.println("12345".matches("\\d{3,5}"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `{3,5}` accepts between three and five digits, inclusive.

### Q27. What is the output?

```java
System.out.println("123456".matches("\\d{3,5}"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: Six digits exceed the maximum permitted length of five.

### Q28. What is the output?

```java
System.out.println("Java123".matches("[a-zA-Z]{4}\\d{3}"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: The pattern requires exactly four letters followed by exactly three digits.

### Q29. What is the output?

```java
System.out.println("Java12".matches("[a-zA-Z]{4}\\d{3}"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: The pattern requires three digits after the four letters, but the input has only two.

### Q30. What is the output?

```java
System.out.println("abc".matches("[a-z]{2,}"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `{2,}` means at least two lowercase letters.

## Section 4: `matches()` behaviour, groups and boundaries

### Q31. What is the output?

```java
System.out.println("Java".matches("Java"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `String.matches()` checks whether the entire string matches the regex.

### Q32. What is the output?

```java
System.out.println("Java Programming".matches("Java"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `matches()` does not check for a substring; the entire input must match.

### Q33. What is the output?

```java
System.out.println("Java Programming".matches(".*Java.*"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `.*` allows any number of characters before and after `Java`.

### Q34. What is the output?

```java
System.out.println("Java".matches("J(ava)"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: Parentheses form a capturing group; `(ava)` matches the literal substring `ava`.

### Q35. What is the output?

```java
System.out.println("abab".matches("(ab)+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `(ab)+` matches one or more repetitions of the complete group `ab`.

### Q36. What is the output?

```java
System.out.println("abc123".matches("(?=.*[a-z])(?=.*\\d).*"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: Both positive lookaheads require at least one lowercase letter and one digit.

### Q37. What is the output?

```java
System.out.println("ABC123".matches("(?=.*[a-z])(?=.*\\d).*"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: The digit condition succeeds, but the lowercase-letter condition fails.

### Q38. What is the output?

```java
System.out.println("Java123".matches("^[A-Za-z]+\\d+$"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `^` and `$` represent the start and end of the input, requiring letters followed by digits.

### Q39. What is the output?

```java
System.out.println("Java 123".matches("\\bJava\\b.*"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `\b` is a word boundary, but `matches()` requires the entire string and the pattern lacks a matching initial `Java` followed by a word boundary in this case?

### Q40. What is the output?

```java
System.out.println("Java 123".matches("Java\\s\\d{3}"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `\s` matches the space, and `\d{3}` requires exactly three digits.

## Section 5: Advanced regex and Java-specific traps

### Q41. What is the output?

```java
System.out.println("abc123".matches("[a-z\\d]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `[a-z\\d]` accepts lowercase letters and digits.

### Q42. What is the output?

```java
System.out.println("abc@123".matches("[a-z\\d@]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: The character class explicitly permits lowercase letters, digits and `@`.

### Q43. What is the output?

```java
System.out.println("abc@123".matches("[a-z\\d]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `@` is not included in the character class.

### Q44. What is the output?

```java
System.out.println("a1B2".matches("(?=.*[A-Z])(?=.*[a-z])(?=.*\\d).*"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: The lookaheads independently require an uppercase letter, lowercase letter and digit.

### Q45. What is the output?

```java
System.out.println("Abc123".matches("(?=.*[A-Z])(?=.*[a-z])(?=.*\\d)[A-Za-z\\d]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: The string satisfies all three lookaheads and contains only permitted letters and digits.

### Q46. What is the output?

```java
System.out.println("abc".matches("[a-z&&[^aeiou]]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: `[a-z&&[^aeiou]]` matches lowercase consonants only, but `abc` contains the vowel `a`.

### Q47. What is the output?

```java
System.out.println("bcdf".matches("[a-z&&[^aeiou]]+"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: All characters are lowercase consonants, satisfying the character-class intersection.

### Q48. What is the output?

```java
System.out.println("Java\n".matches("Java"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: B) false**

Explanation: The input contains a newline after `Java`, so the complete string does not match the literal pattern.

### Q49. What is the output?

```java
System.out.println("123.45".matches("\\d+\\.\\d{2}"));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: `\\.` matches a literal decimal point, and `\\d{2}` requires exactly two digits after it.

### Q50. What is the output?

```java
System.out.println("User_123@gmail.com".matches(
    "[A-Za-z0-9_]+@[A-Za-z]+\\.com"
));
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: The username allows letters, digits and underscore; the domain allows letters followed by the literal `.com`.

---

## Quick regex reference for your Infosys assessment

| Regex | Meaning | Example |
|---|---|---|
| `\\w` | Word character | `a`, `7`, `_` |
| `\\W` | Non-word character | `@`, `#`, `$` |
| `\\d` | Digit | `0-9` |
| `\\D` | Non-digit | `A`, `@` |
| `\\s` | Whitespace | Space, tab, newline |
| `\\S` | Non-whitespace | `A`, `7`, `@` |
| `[a-z]` | Lowercase letters | `abc` |
| `[A-Z]` | Uppercase letters | `ABC` |
| `[0-9]` | Digits | `123` |
| `[^0-9]` | Anything except digits | `abc` |
| `*` | Zero or more | `a*` |
| `+` | One or more | `a+` |
| `?` | Zero or one | `a?` |
| `{n}` | Exactly n | `a{3}` |
| `{n,m}` | n to m | `a{2,5}` |
| `.` | Any character except line terminators by default | `a.c` |
| `^` | Start of input | `^Java` |
| `$` | End of input | `Java$` |
| `\\b` | Word boundary | `\\bJava\\b` |
| `()` | Group | `(ab)+` |
| `|` | OR | `Java|Python` |

**Important Java trap:** Java String regex syntax needs double escaping. For example, regex `\d+` must be written as `"\\d+"` in Java.

**Another important trap:** `String.matches()` checks the entire string, unlike `Matcher.find()`, which can locate a matching substring.

### ChatGPT

# Java I/O - Byte Streams, Character Streams and Buffered Streams: 30 Conceptual MCQs

**Infosys assessment preparation | Moderate to Advanced**

### 1. Which package contains the fundamental Java I/O stream classes?

A. `java.util`

B. `java.io`

C. `java.nio`

D. `java.lang`

**Answer: B. `java.io`**

Explanation: The traditional Java I/O classes, including `InputStream`, `OutputStream`, `Reader` and `Writer`, belong to `java.io`.

### 2. What is the primary difference between byte streams and character streams?

A. Byte streams handle text, while character streams handle binary data.

B. Byte streams handle 8-bit bytes, while character streams handle text characters.

C. Both handle data identically.

D. Character streams cannot read files.

**Answer: B.**

Explanation: Byte streams process raw bytes, whereas character streams are designed for text and character encoding/decoding.

### 3. Which is the superclass of all byte input stream classes?

A. Reader

B. InputStream

C. FileReader

D. BufferedReader

**Answer: B. `InputStream`**

Explanation: `InputStream` is the abstract base class for byte-oriented input streams.

### 4. Which is the superclass of all byte output stream classes?

A. Writer

B. OutputStream

C. FileOutputStream

D. BufferedOutputStream

**Answer: B. `OutputStream`**

Explanation: `OutputStream` is the abstract base class for byte-oriented output streams.

### 5. Which classes are the base classes for character input and output?

A. InputStream and OutputStream

B. Reader and Writer

C. FileInputStream and FileOutputStream

D. BufferedInputStream and BufferedOutputStream

**Answer: B. Reader and Writer**

Explanation: `Reader` and `Writer` are abstract base classes for character-oriented I/O.

### 6. Which class is appropriate for reading a text file character by character?

A. FileInputStream

B. FileReader

C. FileOutputStream

D. BufferedOutputStream

**Answer: B. `FileReader`**

Explanation: `FileReader` reads character data from a file using a character decoding mechanism.

### 7. Which class is appropriate for reading an image file?

A. FileReader

B. BufferedReader

C. FileInputStream

D. PrintWriter

**Answer: C. `FileInputStream`**

Explanation: Images contain binary data, so byte streams are appropriate.

### 8. Which class is specifically designed to improve the performance of byte input operations?

A. BufferedReader

B. BufferedInputStream

C. FileReader

D. InputStreamReader

**Answer: B. `BufferedInputStream`**

Explanation: It maintains an internal byte buffer and reduces frequent underlying I/O operations.

### 9. Which class provides buffering for character input?

A. BufferedInputStream

B. BufferedOutputStream

C. BufferedReader

D. FileInputStream

**Answer: C. `BufferedReader`**

Explanation: `BufferedReader` buffers character input and provides efficient reading methods such as `readLine()`.

### 10. Which method of BufferedReader reads an entire line of text?

A. `read()`

B. `readLine()`

C. `readAll()`

D. `nextLine()`

**Answer: B. `readLine()`**

Explanation: `readLine()` returns a line without its line-termination characters and returns `null` at the end of the stream.

### 11. What does the read() method return when the end of an InputStream is reached?

A. 0

B. -1

C. null

D. IOException

**Answer: B. -1**

Explanation: Byte input stream `read()` returns an integer from 0 to 255 or -1 when the end is reached.

### 12. What does Reader.read() return when the end of the stream is reached?

A. 0

B. -1

C. null

D. EOFException

**Answer: B. -1**

Explanation: Character input methods return -1 when no more characters are available.

### 13. Why are buffered streams generally faster than unbuffered streams?

A. They compress data before writing.

B. They reduce the number of underlying I/O operations.

C. They eliminate the need for files.

D. They automatically encrypt data.

**Answer: B.**

Explanation: Buffering groups multiple small read/write operations into fewer underlying operations.

### 14. Which statement about BufferedOutputStream is correct?

A. It converts bytes into characters.

B. It temporarily stores output bytes in an internal buffer.

C. It reads text line by line.

D. It only supports Unicode files.

**Answer: B.**

Explanation: `BufferedOutputStream` collects bytes in memory and writes them to the underlying stream when the buffer fills or is flushed.

### 15. What is the purpose of the flush() method?

A. Deletes buffered data.

B. Forces buffered output to be written to the underlying destination.

C. Closes the stream permanently.

D. Reads all remaining input.

**Answer: B.**

Explanation: `flush()` pushes pending buffered output to the underlying stream without closing it.

### 16. Which statement about close() is correct?

A. It only clears the buffer.

B. It closes the stream and releases associated resources.

C. It resets the file pointer to the beginning.

D. It converts a byte stream into a character stream.

**Answer: B.**

Explanation: Closing a stream releases its associated resources and normally flushes pending output first.

### 17. What happens when a buffered output stream is closed?

A. Pending buffered data is discarded.

B. Pending buffered data is flushed before closing.

C. The file is automatically deleted.

D. The buffer remains permanently accessible.

**Answer: B.**

Explanation: Closing a buffered output stream flushes its pending data before closing the underlying stream.

### 18. Which class acts as a bridge between byte streams and character streams?

A. BufferedInputStream

B. InputStreamReader

C. FileOutputStream

D. PrintStream

**Answer: B. `InputStreamReader`**

Explanation: `InputStreamReader` converts bytes from an input stream into characters using a character encoding.

### 19. Which class converts character output into bytes?

A. OutputStreamWriter

B. InputStreamReader

C. BufferedReader

D. FileReader

**Answer: A. `OutputStreamWriter`**

Explanation: `OutputStreamWriter` encodes characters into bytes and writes them to an underlying output stream.

### 20. Which combination is appropriate for efficient reading of text from a file?

A. BufferedInputStream + FileInputStream

B. BufferedReader + FileReader

C. BufferedOutputStream + FileWriter

D. PrintWriter + FileInputStream

**Answer: B.**

Explanation: `BufferedReader` adds character buffering to the character input provided by `FileReader`.

### 21. Which combination is appropriate for efficiently writing text to a file?

A. BufferedWriter + FileWriter

B. BufferedInputStream + FileReader

C. BufferedReader + FileOutputStream

D. BufferedInputStream + FileInputStream

**Answer: A.**

Explanation: `BufferedWriter` buffers character output before passing it to `FileWriter`.

### 22. Which of the following is true about FileInputStream?

A. It reads only ASCII characters.

B. It reads raw bytes from a file.

C. It reads complete lines.

D. It automatically converts bytes into Unicode characters.

**Answer: B.**

Explanation: `FileInputStream` reads raw binary data without performing character decoding.

### 23. Which of the following is true about FileWriter?

A. It writes raw bytes without encoding.

B. It writes character data to a file.

C. It reads binary data.

D. It only writes integer values.

**Answer: B.**

Explanation: `FileWriter` writes character data and encodes it into bytes using a character encoding.

### 24. What is the purpose of the append mode in FileWriter?

A. To overwrite existing file content.

B. To add new content at the end of an existing file.

C. To delete existing content.

D. To read the file from the end.

**Answer: B.**

Explanation: `new FileWriter("data.txt", true)` enables append mode rather than overwriting existing content.

### 25. What happens when FileOutputStream is created without specifying append mode?

A. Existing file content is preserved.

B. Existing file content is normally truncated.

C. Data is automatically appended.

D. The file is opened for reading only.

**Answer: B.**

Explanation: `new FileOutputStream("data.txt")` overwrites existing content by truncating the file if it exists.

### 26. Which statement about BufferedReader is correct?

A. It can only read binary data.

B. It provides the readLine() method.

C. It cannot wrap another Reader.

D. It writes data to files.

**Answer: B.**

Explanation: `BufferedReader` provides convenient line-oriented reading through `readLine()`.

### 27. Which of the following is the correct relationship between BufferedInputStream and FileInputStream?

A. BufferedInputStream converts FileInputStream into a Writer.

B. BufferedInputStream wraps FileInputStream to provide buffering.

C. FileInputStream wraps BufferedInputStream.

D. Both are character streams.

**Answer: B.**

Explanation: Buffered streams use composition to add buffering functionality to an underlying stream.

### 28. What is the advantage of using try-with-resources with Java I/O streams?

A. It automatically compresses files.

B. It automatically closes resources implementing AutoCloseable.

C. It prevents all I/O exceptions.

D. It automatically creates backup files.

**Answer: B.**

Explanation: Try-with-resources automatically closes declared resources when execution leaves the try block, including when an exception occurs.

### 29. Which statement about character encoding is correct?

A. Byte streams always understand UTF-8.

B. Character streams use character encoding to convert between bytes and characters.

C. Character streams cannot handle Unicode.

D. Byte streams automatically identify every text encoding.

**Answer: B.**

Explanation: Character stream bridges use encodings such as UTF-8 to decode bytes into characters or encode characters into bytes.

### 30. Which statement correctly differentiates BufferedInputStream and BufferedReader?

A. Both are byte streams.

B. BufferedInputStream buffers bytes, while BufferedReader buffers characters.

C. BufferedInputStream buffers characters, while BufferedReader buffers bytes.

D. Both are output streams.

**Answer: B.**

Explanation: `BufferedInputStream` extends byte input functionality, whereas `BufferedReader` extends character input functionality.

---

## Quick revision - Important classes

| Class | Stream type | Purpose |
| --- | --- | --- |
| `FileInputStream` | Byte input | Read file bytes |
| `FileOutputStream` | Byte output | Write file bytes |
| `BufferedInputStream` | Byte input | Buffered byte reading |
| `BufferedOutputStream` | Byte output | Buffered byte writing |
| `FileReader` | Character input | Read text files |
| `FileWriter` | Character output | Write text files |
| `BufferedReader` | Character input | Buffered reading and `readLine()` |
| `BufferedWriter` | Character output | Buffered character writing |
| `InputStreamReader` | Bridge | Bytes to characters |
| `OutputStreamWriter` | Bridge | Characters to bytes |
| `PrintWriter` | Character output | Convenient text formatting |

**Important exam points:**

- Byte streams: `InputStream`, `OutputStream`.
- Character streams: `Reader`, `Writer`.
- `read()` returns `-1` at EOF.
- `readLine()` returns `null` at EOF.
- `flush()` does not close a stream.
- `close()` releases resources.
- `BufferedReader` provides `readLine()`.
- `InputStreamReader` performs byte-to-character decoding.
- `OutputStreamWriter` performs character-to-byte encoding.
- Try-with-resources automatically closes resources.

### ChatGPT

# Java Enum - 50 Advanced MCQs

Infosys assessment preparation · Java 5+ · Conceptual, output-based and tricky questions

**Topics covered:** Enum creation, `values()`, `ordinal()`, switch, if-else, enhanced for loop, constructors, instance variables, methods, and enum with additional variables.

### Section 1: Enum creation and declaration

**1. Which is the correct way to declare an enum in Java?**

A.

```java
class Day { MON, TUE, WED }
```

B.

```java
enum Day { MON, TUE, WED }
```

C.

```java
interface Day { MON, TUE, WED }
```

D.

```java
enum Day() { MON, TUE, WED }
```

**Answer: B**

Explanation: An enum is declared using the `enum` keyword followed by its constants inside braces.

---

**2. What is the default access modifier of enum constants declared inside an enum?**

A. private

B. protected

C. public static final

D. default

**Answer: C**

Explanation: Enum constants are implicitly `public`, `static` and `final`.

---

**3. Which statement about Java enums is correct?**

A. An enum can extend multiple classes.

B. An enum can extend another enum.

C. An enum implicitly extends `java.lang.Enum`.

D. An enum cannot implement interfaces.

**Answer: C**

Explanation: Every enum implicitly extends `java.lang.Enum` and can implement interfaces, but cannot extend another class.

---

**4. Which declaration is invalid?**

A.

```java
enum Color { RED, GREEN, BLUE }
```

B.

```java
enum Status { ACTIVE, INACTIVE; }
```

C.

```java
enum Level { LOW, MEDIUM, HIGH }
```

D.

```java
enum Number extends Integer { ONE, TWO }
```

**Answer: D**

Explanation: An enum cannot explicitly extend another class because it already extends `java.lang.Enum`.

---

**5. Can an enum contain methods and variables?**

A. No, it can contain only constants.

B. Yes, it can contain instance variables, constructors and methods.

C. It can contain only static methods.

D. It can contain only abstract methods.

**Answer: B**

Explanation: Enums are special classes and can contain fields, constructors, instance methods and static methods.

---

**6. What is the output?**

```java
enum Day {
    MON, TUE, WED
}

public class Test {
    public static void main(String[] args) {
        System.out.println(Day.MON);
    }
}
```

A. 0

B. MON

C. Day.MON

D. Compilation error

**Answer: B**

Explanation: Printing an enum constant invokes its inherited `toString()` method, which normally returns its constant name.

---

**7. What happens when an enum constant is compared using `==`?**

```java
enum Status { ON, OFF }

public class Test {
    public static void main(String[] args) {
        Status s1 = Status.ON;
        Status s2 = Status.ON;

        System.out.println(s1 == s2);
    }
}
```

A. true

B. false

C. Compilation error

D. Runtime exception

**Answer: A**

Explanation: Enum constants are unique instances, so references to the same constant compare equal using `==`.

---

**8. Which statement about enum constructors is correct?**

A. Enum constructors must be public.

B. Enum constructors can be protected.

C. Enum constructors cannot be public or protected.

D. Enum constructors must be static.

**Answer: C**

Explanation: Enum constructors cannot be declared public or protected; they are effectively private.

---

**9. What is the output?**

```java
enum Size {
    SMALL, MEDIUM, LARGE
}

public class Test {
    public static void main(String[] args) {
        Size s = Size.valueOf("MEDIUM");
        System.out.println(s);
    }
}
```

A. 1

B. MEDIUM

C. medium

D. Compilation error

**Answer: B**

Explanation: `valueOf()` returns the enum constant whose name exactly matches the supplied string.

---

**10. What happens in this code?**

```java
enum Color { RED, GREEN, BLUE }

public class Test {
    public static void main(String[] args) {
        Color c = Color.valueOf("red");
        System.out.println(c);
    }
}
```

A. RED

B. red

C. Compilation error

D. IllegalArgumentException

**Answer: D**

Explanation: `valueOf()` is case-sensitive and throws `IllegalArgumentException` when no matching constant exists.

---

### Section 2: values() and ordinal()

**11. What does the `values()` method return?**

```java
enum Level { LOW, MEDIUM, HIGH }
```

A. String array

B. Integer array

C. Array of enum constants

D. ArrayList of enum constants

**Answer: C**

Explanation: The compiler provides a static `values()` method returning an array of the enum type.

---

**12. What is the output?**

```java
enum Level {
    LOW, MEDIUM, HIGH
}

public class Test {
    public static void main(String[] args) {
        System.out.println(Level.values().length);
    }
}
```

A. 2

B. 3

C. 0

D. Compilation error

**Answer: B**

Explanation: The enum contains three constants, so `values().length` returns 3.

---

**13. What is the output?**

```java
enum Level {
    LOW, MEDIUM, HIGH
}

public class Test {
    public static void main(String[] args) {
        System.out.println(Level.HIGH.ordinal());
    }
}
```

A. 3

B. 2

C. 1

D. HIGH

**Answer: B**

Explanation: `ordinal()` returns the zero-based position of an enum constant in its declaration.

---

**14. What is the output?**

```java
enum Day {
    MON, TUE, WED, THU
}

public class Test {
    public static void main(String[] args) {
        System.out.println(Day.THU.ordinal()
                         + Day.MON.ordinal());
    }
}
```

A. 3

B. 4

C. 5

D. 6

**Answer: A**

Explanation: THU has ordinal 3 and MON has ordinal 0, giving 3.

---

**15. What is the output?**

```java
enum Number {
    ONE, TWO, THREE, FOUR
}

public class Test {
    public static void main(String[] args) {
        Number[] arr = Number.values();

        System.out.println(arr[2].ordinal());
    }
}
```

A. 1

B. 2

C. 3

D. Compilation error

**Answer: B**

Explanation: `arr[2]` is THREE, whose ordinal is 2.

---

**16. What is the output?**

```java
enum Color {
    RED, GREEN, BLUE
}

public class Test {
    public static void main(String[] args) {
        for (Color c : Color.values()) {
            System.out.print(c.ordinal() + " ");
        }
    }
}
```

A. RED GREEN BLUE

B. 1 2 3

C. 0 1 2

D. Compilation error

**Answer: C**

Explanation: The ordinal positions of RED, GREEN and BLUE are 0, 1 and 2.

---

**17. What is the output?**

```java
enum Day {
    MON, TUE, WED
}

public class Test {
    public static void main(String[] args) {
        System.out.println(
            Day.values()[Day.TUE.ordinal()]
        );
    }
}
```

A. MON

B. TUE

C. WED

D. Compilation error

**Answer: B**

Explanation: TUE has ordinal 1, and `values()[1]` returns TUE.

---

**18. What happens when an invalid index is accessed?**

```java
enum Color { RED, GREEN }

public class Test {
    public static void main(String[] args) {
        System.out.println(Color.values()[2]);
    }
}
```

A. null

B. GREEN

C. ArrayIndexOutOfBoundsException

D. Compilation error

**Answer: C**

Explanation: The array has valid indexes 0 and 1, so index 2 causes a runtime exception.

---

**19. What is the output?**

```java
enum Status { NEW, PROCESSING, DONE }

public class Test {
    public static void main(String[] args) {
        System.out.println(
            Status.DONE.ordinal() -
            Status.NEW.ordinal()
        );
    }
}
```

A. 1

B. 2

C. 3

D. 0

**Answer: B**

Explanation: DONE has ordinal 2 and NEW has ordinal 0, so the difference is 2.

---

**20. Which statement about ordinal() is correct?**

A. It returns the constant name.

B. It returns the declaration position starting from 1.

C. It returns the declaration position starting from 0.

D. It returns the number of enum constants.

**Answer: C**

Explanation: `ordinal()` returns a zero-based declaration position; it should not generally be used as a permanent business identifier.

---

### Section 3: switch statement with enum

**21. What is the output?**

```java
enum Day { MON, TUE, WED }

public class Test {
    public static void main(String[] args) {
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

A. Monday

B. Tuesday

C. Other

D. Compilation error

**Answer: B**

Explanation: The switch matches the TUE enum constant and executes its case.

---

**22. What is the output?**

```java
enum Status { START, RUNNING, STOP }

public class Test {
    public static void main(String[] args) {
        Status s = Status.START;

        switch (s) {
            case START:
                System.out.print("A");
            case RUNNING:
                System.out.print("B");
                break;
            case STOP:
                System.out.print("C");
        }
    }
}
```

A. A

B. AB

C. ABC

D. B

**Answer: B**

Explanation: START executes first, and without a break, execution falls through into RUNNING.

---

**23. Which case label is correct when switching on an enum variable?**

```java
enum Color { RED, GREEN, BLUE }

Color c = Color.RED;

switch (c) {
    // Case label?
}
```

A. `case Color.RED:`

B. `case RED:`

C. `case "RED":`

D. `case 0:`

**Answer: B**

Explanation: In an enum switch statement, use the unqualified enum constant name as the case label.

---

**24. What happens when a switch statement on an enum has no default case and the enum variable contains a valid constant not explicitly handled?**

A. Compilation error

B. Runtime exception

C. No matching case executes, and execution continues after the switch.

D. The first case executes automatically.

**Answer: C**

Explanation: A switch without a matching case or default simply completes without executing a case body.

---

**25. What is the output?**

```java
enum Traffic { RED, YELLOW, GREEN }

public class Test {
    public static void main(String[] args) {
        Traffic t = Traffic.GREEN;

        switch (t) {
            case RED:
                System.out.println("STOP");
                break;
            case YELLOW:
                System.out.println("WAIT");
                break;
            case GREEN:
                System.out.println("GO");
                break;
        }
    }
}
```

A. STOP

B. WAIT

C. GO

D. Compilation error

**Answer: C**

Explanation: GREEN matches the third case, which prints GO.

---

**26. What happens in the following code?**

```java
enum Status { ON, OFF }

public class Test {
    public static void main(String[] args) {
        Status s = Status.ON;

        switch (s) {
            case ON:
                System.out.println("ON");
                break;
            case ON:
                System.out.println("SECOND");
                break;
        }
    }
}
```

A. ON

B. SECOND

C. Compilation error

D. Runtime exception

**Answer: C**

Explanation: Duplicate case labels are not allowed in a switch statement.

---

**27. What is the output?**

```java
enum Level { LOW, MEDIUM, HIGH }

public class Test {
    public static void main(String[] args) {
        Level l = Level.MEDIUM;

        switch (l) {
            case LOW:
                System.out.println(1);
                break;
            case MEDIUM:
                System.out.println(2);
            case HIGH:
                System.out.println(3);
                break;
        }
    }
}
```

A. 1

B. 2

C. 2 followed by 3

D. 3

**Answer: C**

Explanation: MEDIUM prints 2 and falls through to HIGH, which prints 3.

---

**28. What happens when a null enum reference is passed to a traditional switch statement?**

```java
enum Status { ON, OFF }

public class Test {
    public static void main(String[] args) {
        Status s = null;

        switch (s) {
            case ON:
                System.out.println("ON");
                break;
            default:
                System.out.println("OTHER");
        }
    }
}
```

A. OTHER

B. ON

C. NullPointerException

D. Compilation error

**Answer: C**

Explanation: Switching on a null enum reference causes a `NullPointerException`.

---

### Section 4: Enum with if-else statements

**29. What is the output?**

```java
enum Status { ACTIVE, INACTIVE }

public class Test {
    public static void main(String[] args) {
        Status s = Status.ACTIVE;

        if (s == Status.ACTIVE) {
            System.out.println("YES");
        } else {
            System.out.println("NO");
        }
    }
}
```

A. YES

B. NO

C. Compilation error

D. Runtime exception

**Answer: A**

Explanation: The enum reference matches the ACTIVE constant, so the if block executes.

---

**30. What is the output?**

```java
enum Color { RED, GREEN, BLUE }

public class Test {
    public static void main(String[] args) {
        Color c = Color.GREEN;

        if (c != Color.RED) {
            System.out.println("A");
        }

        if (c == Color.BLUE) {
            System.out.println("B");
        } else {
            System.out.println("C");
        }
    }
}
```

A. A

B. AC

C. ABC

D. C

**Answer: B**

Explanation: GREEN is not RED, so A prints; it is not BLUE, so the else block prints C.

---

**31. Which method is recommended for comparing an enum variable with a particular enum constant?**

A. `equalsIgnoreCase()`

B. `compareToIgnoreCase()`

C. `==`

D. `contains()`

**Answer: C**

Explanation: Enum constants are unique instances, so `==` is the preferred comparison.

---

**32. What is the output?**

```java
enum Level { LOW, MEDIUM, HIGH }

public class Test {
    public static void main(String[] args) {
        Level l = Level.HIGH;

        if (l.ordinal() > Level.MEDIUM.ordinal()) {
            System.out.println("Greater");
        } else {
            System.out.println("Smaller");
        }
    }
}
```

A. Greater

B. Smaller

C. Compilation error

D. Runtime exception

**Answer: A**

Explanation: HIGH has ordinal 2, which is greater than MEDIUM's ordinal 1.

---

### Section 5: Enum traversal using enhanced for loop

**33. What is the output?**

```java
enum Day { MON, TUE, WED }

public class Test {
    public static void main(String[] args) {
        for (Day d : Day.values()) {
            System.out.print(d + " ");
        }
    }
}
```

A. MON TUE WED

B. 0 1 2

C. WED TUE MON

D. Compilation error

**Answer: A**

Explanation: `values()` returns constants in their declaration order.

---

**34. What is the output?**

```java
enum Number { ONE, TWO, THREE, FOUR }

public class Test {
    public static void main(String[] args) {
        int count = 0;

        for (Number n : Number.values()) {
            if (n.ordinal() % 2 == 0) {
                count++;
            }
        }

        System.out.println(count);
    }
}
```

A. 1

B. 2

C. 3

D. 4

**Answer: B**

Explanation: ONE and THREE have even ordinal positions 0 and 2.

---

**35. What is the output?**

```java
enum Color { RED, GREEN, BLUE }

public class Test {
    public static void main(String[] args) {
        for (Color c : Color.values()) {
            if (c == Color.GREEN) {
                continue;
            }
            System.out.print(c + " ");
        }
    }
}
```

A. RED GREEN BLUE

B. GREEN

C. RED BLUE

D. BLUE RED

**Answer: C**

Explanation: `continue` skips printing GREEN and proceeds to the next iteration.

---

**36. What is the output?**

```java
enum Size { SMALL, MEDIUM, LARGE }

public class Test {
    public static void main(String[] args) {
        for (Size s : Size.values()) {
            System.out.print(s.ordinal() + "-");
            if (s == Size.MEDIUM) {
                break;
            }
        }
    }
}
```

A. 0-1-2-

B. 0-1-

C. 1-2-

D. 0-

**Answer: B**

Explanation: The loop prints ordinals 0 and 1, then exits when it reaches MEDIUM.

---

**37. What is the output?**

```java
enum Day { MON, TUE, WED, THU }

public class Test {
    public static void main(String[] args) {
        int sum = 0;

        for (Day d : Day.values()) {
            sum += d.ordinal();
        }

        System.out.println(sum);
    }
}
```

A. 4

B. 5

C. 6

D. 10

**Answer: C**

Explanation: The sum is 0 + 1 + 2 + 3 = 6.

---

**38. What is the output?**

```java
enum Status { NEW, PROCESSING, COMPLETED }

public class Test {
    public static void main(String[] args) {
        for (Status s : Status.values()) {
            if (s.ordinal() == 1) {
                System.out.print(s);
            }
        }
    }
}
```

A. NEW

B. PROCESSING

C. COMPLETED

D. Compilation error

**Answer: B**

Explanation: PROCESSING has ordinal 1, so only that constant is printed.

---

### Section 6: Enum constructors, instance variables and methods

**39. What is the output?**

```java
enum Level {
    LOW(10), MEDIUM(20), HIGH(30);

    int value;

    Level(int value) {
        this.value = value;
    }
}

public class Test {
    public static void main(String[] args) {
        System.out.println(Level.MEDIUM.value);
    }
}
```

A. 10

B. 20

C. 30

D. Compilation error

**Answer: B**

Explanation: MEDIUM passes 20 to the enum constructor, which initializes its instance variable.

---

**40. What is the output?**

```java
enum Size {
    SMALL(5), LARGE(10);

    int value;

    Size(int value) {
        this.value = value;
    }

    int getValue() {
        return value;
    }
}

public class Test {
    public static void main(String[] args) {
        System.out.println(Size.LARGE.getValue());
    }
}
```

A. 5

B. 10

C. LARGE

D. Compilation error

**Answer: B**

Explanation: LARGE stores 10, and `getValue()` returns that instance variable.

---

**41. What is the output?**

```java
enum TestEnum {
    A, B, C;

    TestEnum() {
        System.out.print("X ");
    }
}

public class Test {
    public static void main(String[] args) {
        System.out.print("Y ");
        TestEnum t = TestEnum.B;
    }
}
```

A. Y X

B. X X X Y

C. Y X X X

D. X Y

**Answer: C**

Explanation: Accessing the enum initializes the enum class and invokes the constructor once for each constant, printing three X values after Y.

---

**42. What is the output?**

```java
enum Employee {
    A(100), B(200), C(300);

    private int salary;

    Employee(int salary) {
        this.salary = salary;
    }

    public int getSalary() {
        return salary;
    }
}

public class Test {
    public static void main(String[] args) {
        Employee e = Employee.C;
        System.out.println(e.getSalary() / 100);
    }
}
```

A. 1

B. 2

C. 3

D. Compilation error

**Answer: C**

Explanation: C stores salary 300, and 300 / 100 evaluates to 3.

---

**43. What is the output?**

```java
enum Operation {
    ADD(10), SUBTRACT(5);

    int value;

    Operation(int value) {
        this.value = value;
    }

    int calculate(int x) {
        return x + value;
    }
}

public class Test {
    public static void main(String[] args) {
        System.out.println(Operation.SUBTRACT.calculate(20));
    }
}
```

A. 15

B. 20

C. 25

D. 5

**Answer: C**

Explanation: SUBTRACT stores 5, but the method performs addition, so 20 + 5 = 25.

---

**44. What happens in this code?**

```java
enum Status {
    ON, OFF;

    Status() {
        System.out.println("Constructor");
    }
}

public class Test {
    public static void main(String[] args) {
        Status s = Status.ON;
        Status t = Status.OFF;
    }
}
```

A. Constructor prints once.

B. Constructor prints twice.

C. Constructor prints three times.

D. Compilation error.

**Answer: B**

Explanation: Each enum constant has its own instance, so the constructor executes once for ON and once for OFF during enum initialization.

---

### Section 7: Enum with additional variables - tricky mixed questions

**45. What is the output?**

```java
enum Product {
    PEN(10), BOOK(50), BAG(100);

    int price;

    Product(int price) {
        this.price = price;
    }
}

public class Test {
    public static void main(String[] args) {
        int total = 0;

        for (Product p : Product.values()) {
            total += p.price;
        }

        System.out.println(total);
    }
}
```

A. 100

B. 150

C. 160

D. 200

**Answer: C**

Explanation: The total is 10 + 50 + 100 = 160.

---

**46. What is the output?**

```java
enum Vehicle {
    CAR(4), BIKE(2), TRUCK(6);

    int wheels;

    Vehicle(int wheels) {
        this.wheels = wheels;
    }
}

public class Test {
    public static void main(String[] args) {
        Vehicle v = Vehicle.TRUCK;

        if (v.wheels > 4) {
            System.out.println(v.ordinal());
        } else {
            System.out.println(v.wheels);
        }
    }
}
```

A. 2

B. 4

C. 6

D. Compilation error

**Answer: A**

Explanation: TRUCK has 6 wheels, so the if block prints its ordinal, which is 2.

---

**47. What is the output?**

```java
enum Month {
    JAN(31), FEB(28), MAR(31);

    int days;

    Month(int days) {
        this.days = days;
    }
}

public class Test {
    public static void main(String[] args) {
        Month m = Month.FEB;

        switch (m) {
            case JAN:
                System.out.println(1);
                break;
            case FEB:
                System.out.println(m.days);
                break;
            case MAR:
                System.out.println(3);
                break;
        }
    }
}
```

A. 1

B. 28

C. 31

D. Compilation error

**Answer: B**

Explanation: The FEB case executes and accesses its instance variable `days`, which contains 28.

---

**48. What is the output?**

```java
enum Grade {
    A(90), B(75), C(60);

    int marks;

    Grade(int marks) {
        this.marks = marks;
    }
}

public class Test {
    public static void main(String[] args) {
        int count = 0;

        for (Grade g : Grade.values()) {
            if (g.marks >= 75) {
                count += g.ordinal();
            }
        }

        System.out.println(count);
    }
}
```

A. 0

B. 1

C. 2

D. 3

**Answer: B**

Explanation: A contributes ordinal 0 and B contributes ordinal 1; C fails the condition, giving a total of 1.

---

**49. What is the output?**

```java
enum Account {
    SAVINGS(1000), CURRENT(2000);

    int balance;

    Account(int balance) {
        this.balance = balance;
    }
}

public class Test {
    public static void main(String[] args) {
        Account a = Account.SAVINGS;
        Account b = Account.CURRENT;

        a.balance += 500;

        System.out.println(a.balance + b.balance);
    }
}
```

A. 3000

B. 3500

C. 2500

D. 1500

**Answer: B**

Explanation: SAVINGS becomes 1500, CURRENT remains 2000, and their sum is 3500.

---

**50. What is the output?**

```java
enum Status {
    NEW(1), PROCESSING(2), COMPLETED(3);

    int code;

    Status(int code) {
        this.code = code;
    }
}

public class Test {
    public static void main(String[] args) {
        int result = 0;

        for (Status s : Status.values()) {
            if (s.ordinal() < s.code) {
                result += s.code;
            }
        }

        System.out.println(result);
    }
}
```

A. 3

B. 5

C. 6

D. 0

**Answer: C**

Explanation: All three constants satisfy the condition, so the result is 1 + 2 + 3 = 6.

---

## Important exam revision points

| Concept | Remember |
| --- | --- |
| `values()` | Returns all enum constants in declaration order |
| `ordinal()` | Zero-based position |
| `valueOf()` | Converts exact constant name to enum |
| `==` | Preferred enum comparison |
| `switch` | Use unqualified enum constants in case labels |
| `for` | Traverse using `for (Type t : Type.values())` |
| Constructor | Cannot be public or protected |
| Instance variable | Each enum constant has its own field values |
| Enum initialization | Each constant's constructor executes once |
| `break` | Prevents switch fall-through |
| `continue` | Skips current loop iteration |

**One tricky distinction to remember:** `ordinal()` is the declaration position, not the custom value stored in an enum variable. For example, `HIGH(100)` can have `ordinal() == 2` and `value == 100`.

### ChatGPT

# Java Generics with List, Set and Map of Custom Classes - 30 Advanced MCQs

**Infosys assessment preparation | Code-based | Moderate to Advanced**

These questions focus specifically on collections containing custom class objects:

- `List<Employee>`, `Set<Employee>`, `Map<Integer, Employee>`
- `List<List<Employee>>`
- `Map<String, List<Employee>>`
- `List<Map<String, Employee>>`
- `Set<List<Employee>>`
- `Map<Employee, List<String>>`
- `equals()` and `hashCode()` behaviour
- Duplicate objects, references, sorting, nulls and nested collections

Assume required imports from `java.util.*` wherever necessary.

---

### Q1. List of custom objects - duplicate values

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

        list.add(new Employee(101));
        list.add(new Employee(101));
        list.add(new Employee(102));

        System.out.println(list.size());
    }
}
```

A) 2
B) 3
C) Compilation error
D) Runtime exception

**Answer: B) 3**

Explanation: `ArrayList` permits duplicate objects, and without overriding `equals()`, these are separate object instances anyway.

---

### Q2. List - comparing custom objects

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

        Employee e1 = new Employee(10);
        Employee e2 = new Employee(10);

        list.add(e1);

        System.out.println(list.contains(e2));
    }
}
```

A) true
B) false
C) Compilation error
D) NullPointerException

**Answer: B) false**

Explanation: `contains()` uses `equals()`, and the default `Object.equals()` compares object references.

---

### Q3. List - overriding equals()

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    public boolean equals(Object obj) {
        Employee e = (Employee) obj;
        return this.id == e.id;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        list.add(new Employee(10));

        System.out.println(list.contains(new Employee(10)));
    }
}
```

A) true
B) false
C) Compilation error
D) ClassCastException

**Answer: A) true**

Explanation: Overriding `equals()` to compare IDs makes two different Employee instances equal according to the list's `contains()` method.

---

### Q4. Set - custom objects without equals() and hashCode()

```java
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Student> set = new HashSet<>();

        set.add(new Student(1));
        set.add(new Student(1));
        set.add(new Student(2));

        System.out.println(set.size());
    }
}
```

A) 2
B) 3
C) 1
D) Compilation error

**Answer: B) 3**

Explanation: `HashSet` uses `hashCode()` and `equals()`, which by default identify separate object instances as different.

---

### Q5. Set - overriding equals() and hashCode()

```java
class Student {
    int id;

    Student(int id) {
        this.id = id;
    }

    public boolean equals(Object obj) {
        Student s = (Student) obj;
        return id == s.id;
    }

    public int hashCode() {
        return id;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Student> set = new HashSet<>();

        set.add(new Student(1));
        set.add(new Student(1));
        set.add(new Student(2));

        System.out.println(set.size());
    }
}
```

A) 1
B) 2
C) 3
D) Compilation error

**Answer: B) 2**

Explanation: Objects with equal IDs have equal hash codes and are treated as duplicates by `HashSet`.

---

### Q6. Map - duplicate keys with custom values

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
        map.put(1, new Employee("Sam"));

        System.out.println(map.size());
        System.out.println(map.get(1).name);
    }
}
```

A) 2, Ram
B) 1, Sam
C) 2, Sam
D) 1, Ram

**Answer: B) 1, Sam**

Explanation: A map cannot contain duplicate keys, so the second `put()` replaces the first value.

---

### Q7. Map - duplicate custom objects as keys

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Employee, String> map = new HashMap<>();

        map.put(new Employee(1), "A");
        map.put(new Employee(1), "B");

        System.out.println(map.size());
    }
}
```

A) 1
B) 2
C) 0
D) Compilation error

**Answer: B) 2**

Explanation: Without overriding `equals()` and `hashCode()`, the two Employee instances are distinct map keys.

---

### Q8. Map - custom key with equals() and hashCode()

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    public boolean equals(Object obj) {
        Employee e = (Employee) obj;
        return id == e.id;
    }

    public int hashCode() {
        return id;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Employee, String> map = new HashMap<>();

        map.put(new Employee(1), "A");
        map.put(new Employee(1), "B");

        System.out.println(map.size());
        System.out.println(map.get(new Employee(1)));
    }
}
```

A) 2, A
B) 1, B
C) 1, A
D) 2, B

**Answer: B) 1, B**

Explanation: Both keys are equal and have the same hash code, so the second insertion replaces the first value.

---

### Q9. List of Lists - nested collection size

```java
public class Main {
    public static void main(String[] args) {
        List<List<Integer>> list = new ArrayList<>();

        list.add(Arrays.asList(10, 20));
        list.add(Arrays.asList(30, 40, 50));

        System.out.println(list.size());
        System.out.println(list.get(1).size());
    }
}
```

A) 5, 3
B) 2, 3
C) 2, 2
D) 3, 2

**Answer: B) 2, 3**

Explanation: The outer list contains two inner lists, and the second inner list contains three elements.

---

### Q10. List of Lists - accessing elements

```java
public class Main {
    public static void main(String[] args) {
        List<List<String>> list = new ArrayList<>();

        list.add(Arrays.asList("A", "B"));
        list.add(Arrays.asList("C", "D"));

        System.out.println(list.get(1).get(0));
    }
}
```

A) A
B) B
C) C
D) D

**Answer: C) C**

Explanation: `get(1)` accesses the second inner list, and `get(0)` accesses its first element.

---

### Q11. Map of Lists - adding elements

```java
public class Main {
    public static void main(String[] args) {
        Map<String, List<Integer>> map = new HashMap<>();

        map.put("A", new ArrayList<>());
        map.get("A").add(10);
        map.get("A").add(20);

        System.out.println(map.get("A").size());
    }
}
```

A) 0
B) 1
C) 2
D) Compilation error

**Answer: C) 2**

Explanation: `map.get("A")` returns the stored list reference, so adding elements modifies the list inside the map.

---

### Q12. Map of Lists - missing key

```java
public class Main {
    public static void main(String[] args) {
        Map<String, List<Integer>> map = new HashMap<>();

        System.out.println(map.get("Java").size());
    }
}
```

A) 0
B) null
C) NullPointerException
D) Compilation error

**Answer: C) NullPointerException**

Explanation: `get()` returns `null` for a missing key, and calling `size()` on null throws an exception.

---

### Q13. Map of Lists - getOrDefault()

```java
public class Main {
    public static void main(String[] args) {
        Map<String, List<Integer>> map = new HashMap<>();

        List<Integer> list =
            map.getOrDefault("A", new ArrayList<>());

        list.add(100);

        System.out.println(map.containsKey("A"));
    }
}
```

A) true
B) false
C) Compilation error
D) NullPointerException

**Answer: B) false**

Explanation: `getOrDefault()` returns the default list when the key is missing but does not insert that list into the map.

---

### Q14. Map of Lists - computeIfAbsent()

```java
public class Main {
    public static void main(String[] args) {
        Map<String, List<Integer>> map = new HashMap<>();

        map.computeIfAbsent("A", k -> new ArrayList<>())
           .add(100);

        System.out.println(map.get("A"));
    }
}
```

A) null
B) $$
C) $100$
D) Compilation error

**Answer: C) $100$**

Explanation: `computeIfAbsent()` creates and stores a list for the missing key before returning it.

---

### Q15. List of Maps - accessing nested values

```java
public class Main {
    public static void main(String[] args) {
        List<Map<String, Integer>> list = new ArrayList<>();

        Map<String, Integer> map = new HashMap<>();
        map.put("Age", 25);

        list.add(map);

        System.out.println(list.get(0).get("Age"));
    }
}
```

A) 0
B) 25
C) null
D) Compilation error

**Answer: B) 25**

Explanation: The first list element is a map, and retrieving its `"Age"` key returns 25.

---

### Q16. Set of Lists - duplicate list contents

```java
public class Main {
    public static void main(String[] args) {
        Set<List<Integer>> set = new HashSet<>();

        set.add(Arrays.asList(1, 2));
        set.add(Arrays.asList(1, 2));
        set.add(Arrays.asList(2, 1));

        System.out.println(set.size());
    }
}
```

A) 1
B) 2
C) 3
D) Compilation error

**Answer: B) 2**

Explanation: Lists implement content-based `equals()` and `hashCode()`, but list element order matters.

---

### Q17. List of Sets - duplicate elements inside inner sets

```java
public class Main {
    public static void main(String[] args) {
        List<Set<Integer>> list = new ArrayList<>();

        Set<Integer> s1 = new HashSet<>();
        s1.add(10);
        s1.add(10);
        s1.add(20);

        list.add(s1);

        System.out.println(list.get(0).size());
    }
}
```

A) 1
B) 2
C) 3
D) Compilation error

**Answer: B) 2**

Explanation: The inner `HashSet` removes duplicate integer values before being stored in the outer list.

---

### Q18. Map of custom objects - updating object fields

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

        Employee e = new Employee("Ram");
        map.put(1, e);

        e.name = "Sam";

        System.out.println(map.get(1).name);
    }
}
```

A) Ram
B) Sam
C) null
D) Compilation error

**Answer: B) Sam**

Explanation: The map stores the Employee reference, so changing the object's field is visible through the map.

---

### Q19. List of custom objects - reference modification

```java
class Employee {
    String name;

    Employee(String name) {
        this.name = name;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        Employee e = new Employee("Ram");
        list.add(e);

        e = new Employee("Sam");

        System.out.println(list.get(0).name);
    }
}
```

A) Ram
B) Sam
C) null
D) Compilation error

**Answer: A) Ram**

Explanation: Reassigning `e` changes the local reference, not the reference already stored in the list.

---

### Q20. List - remove custom object

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    public boolean equals(Object obj) {
        Employee e = (Employee) obj;
        return id == e.id;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        list.add(new Employee(1));
        list.add(new Employee(2));

        list.remove(new Employee(1));

        System.out.println(list.size());
    }
}
```

A) 0
B) 1
C) 2
D) Compilation error

**Answer: B) 1**

Explanation: `remove(Object)` uses `equals()` to find the matching element, so the Employee with ID 1 is removed.

---

### Q21. Map - containsValue() with custom objects

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    public boolean equals(Object obj) {
        Employee e = (Employee) obj;
        return id == e.id;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Integer, Employee> map = new HashMap<>();

        map.put(1, new Employee(100));

        System.out.println(
            map.containsValue(new Employee(100))
        );
    }
}
```

A) true
B) false
C) Compilation error
D) NullPointerException

**Answer: A) true**

Explanation: `containsValue()` uses `equals()` to compare the supplied object with stored values.

---

### Q22. Set - mutable custom object as element

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    public int hashCode() {
        return id;
    }

    public boolean equals(Object obj) {
        Employee e = (Employee) obj;
        return id == e.id;
    }
}

public class Main {
    public static void main(String[] args) {
        Set<Employee> set = new HashSet<>();

        Employee e = new Employee(10);
        set.add(e);

        e.id = 20;

        System.out.println(set.contains(e));
    }
}
```

A) true
B) false
C) Compilation error
D) NullPointerException

**Answer: B) false**

Explanation: Changing a field used by `hashCode()` after insertion can make the object unreachable in its original hash bucket.

---

### Q23. Map - mutable custom key

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    public int hashCode() {
        return id;
    }

    public boolean equals(Object obj) {
        Employee e = (Employee) obj;
        return id == e.id;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Employee, String> map = new HashMap<>();

        Employee e = new Employee(10);
        map.put(e, "Java");

        e.id = 20;

        System.out.println(map.get(e));
    }
}
```

A) Java
B) null
C) Compilation error
D) Runtime exception

**Answer: B) null**

Explanation: The key's hash code changes after insertion, so lookup searches a different bucket from the one where the entry was stored.

---

### Q24. List - sorting custom objects

```java
class Employee implements Comparable<Employee> {
    int salary;

    Employee(int salary) {
        this.salary = salary;
    }

    public int compareTo(Employee e) {
        return this.salary - e.salary;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        list.add(new Employee(5000));
        list.add(new Employee(2000));
        list.add(new Employee(3000));

        Collections.sort(list);

        System.out.println(list.get(0).salary);
    }
}
```

A) 5000
B) 2000
C) 3000
D) Compilation error

**Answer: B) 2000**

Explanation: `Collections.sort()` uses the natural ordering defined by `Comparable`, sorting salaries in ascending order.

---

### Q25. List - Comparator with custom objects

```java
class Employee {
    int salary;

    Employee(int salary) {
        this.salary = salary;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        list.add(new Employee(5000));
        list.add(new Employee(2000));
        list.add(new Employee(3000));

        list.sort((a, b) -> b.salary - a.salary);

        System.out.println(list.get(0).salary);
    }
}
```

A) 2000
B) 3000
C) 5000
D) Compilation error

**Answer: C) 5000**

Explanation: The comparator compares `b.salary` with `a.salary`, producing descending salary order.

---

### Q26. Map of Lists - replacing an existing list

```java
public class Main {
    public static void main(String[] args) {
        Map<String, List<Integer>> map = new HashMap<>();

        map.put("A", new ArrayList<>(Arrays.asList(1, 2)));
        map.put("A", new ArrayList<>(Arrays.asList(3, 4)));

        System.out.println(map.get("A"));
    }
}
```

A) $1, 2$
B) $3, 4$
C) $1, 2, 3, 4$
D) Compilation error

**Answer: B) $3, 4$**

Explanation: `put()` replaces the previous list reference associated with the same key rather than merging the lists.

---

### Q27. List of custom objects - removeIf()

```java
class Employee {
    int salary;

    Employee(int salary) {
        this.salary = salary;
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>();

        list.add(new Employee(1000));
        list.add(new Employee(3000));
        list.add(new Employee(5000));

        list.removeIf(e -> e.salary < 3000);

        System.out.println(list.size());
    }
}
```

A) 1
B) 2
C) 3
D) Compilation error

**Answer: B) 2**

Explanation: `removeIf()` removes the Employee whose salary is below 3000, leaving two objects.

---

### Q28. Map of custom objects - entrySet traversal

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
        map.put(2, new Employee("Sam"));

        for (Map.Entry<Integer, Employee> entry : map.entrySet()) {
            System.out.print(entry.getKey() + " ");
            System.out.print(entry.getValue().name + " ");
        }
    }
}
```

Which statement is correct?

A) Always prints `1 Ram 2 Sam`
B) Always prints `2 Sam 1 Ram`
C) Both orders are possible
D) Compilation error

**Answer: C) Both orders are possible**

Explanation: `HashMap` does not guarantee iteration order, so the key-value pairs may appear in either order.

---

### Q29. Map of Lists - shallow copy behaviour

```java
public class Main {
    public static void main(String[] args) {
        Map<String, List<Integer>> map1 = new HashMap<>();

        List<Integer> list = new ArrayList<>();
        list.add(10);

        map1.put("A", list);

        Map<String, List<Integer>> map2 =
            new HashMap<>(map1);

        map2.get("A").add(20);

        System.out.println(map1.get("A"));
    }
}
```

A) $10$
B) $20$
C) $10, 20$
D) Compilation error

**Answer: C) $10, 20$**

Explanation: The map constructor creates a shallow copy, so both maps refer to the same inner list.

---

### Q30. Advanced - Map of Lists with custom Employee objects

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
        Map<String, List<Employee>> map = new HashMap<>();

        List<Employee> employees = new ArrayList<>();

        employees.add(new Employee(1, "Ram"));
        employees.add(new Employee(2, "Sam"));
        employees.add(new Employee(3, "Raj"));

        map.put("IT", employees);

        map.get("IT").removeIf(e -> e.id == 2);

        for (Employee e : map.get("IT")) {
            System.out.print(e.name + " ");
        }
    }
}
```

A) Ram Sam Raj
B) Ram Raj
C) Sam Raj
D) Compilation error

**Answer: B) Ram Raj**

Explanation: `removeIf()` removes the Employee with ID 2 from the actual list stored under the `"IT"` key.

---

## Important edge cases to remember for Infosys

| Concept | Important behaviour |
| --- | --- |
| `List<Employee>` | Allows duplicates |
| `Set<Employee>` | Uses `equals()` and `hashCode()` |
| `Map<Integer, Employee>` | Duplicate keys replace previous values |
| `Map<Employee, String>` | Custom keys need correct `equals()` and `hashCode()` |
| `List<List<Employee>>` | `get(i).get(j)` accesses nested elements |
| `Map<String, List<Employee>>` | `get(key).add()` modifies the stored list |
| `getOrDefault()` | Does not automatically insert the default value |
| `computeIfAbsent()` | Creates and stores a value when key is absent |
| Mutable HashSet element | Changing hash-related fields can break lookup |
| Mutable HashMap key | Changing hash-related fields can break retrieval |
| `new HashMap<>(map)` | Shallow copy |
| `Collections.sort()` | Requires `Comparable` or a supplied `Comparator` |
| `contains()` / `remove(Object)` | Use `equals()` for matching |

**Most important exam trap:** Whenever a custom class is stored in `HashSet` or used as a `HashMap` key, check whether `equals()` and `hashCode()` are overridden consistently. Also distinguish changing an object's fields from reassigning the reference stored in a collection.

### ChatGPT

# Spring IoC Container - 30 Code-Based MCQs

**Infosys assessment preparation | Beginner to Advanced | Output and configuration-based questions**

These questions cover all three major ways of configuring and using the Spring IoC container:

1. Java-based configuration using `@Configuration` and `@Bean`.
2. Component scanning using `@Component`, `@Service`, `@Repository`, and `@Controller`, including `@Value`.
3. Creating and using the IoC container with `ApplicationContext` and retrieving beans using `getBean()`.

Also covered: multiple beans, bean names, dependency injection, constructor injection, CRUD service structure, incorrect configurations and output prediction.

## First understand the three approaches

### 1. Java-based configuration: `@Configuration` and `@Bean`

Use this approach when you want to explicitly tell Spring which objects it should create and manage.

- `@Configuration`: Marks a Java class as a source of bean definitions.
- `@Bean`: Tells Spring to register the object returned by a method as a bean.
- Method name becomes the default bean name.

Example:

```java
import org.springframework.context.annotation.*;

class Engine {
    void start() {
        System.out.println("Engine started");
    }
}

class Car {
    private Engine engine;

    Car(Engine engine) {
        this.engine = engine;
    }

    void drive() {
        engine.start();
        System.out.println("Car running");
    }
}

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

public class Main {
    public static void main(String[] args) {
        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        Car car = context.getBean(Car.class);
        car.drive();
    }
}
```

Output:

```text
Engine started
Car running
```

**What happens internally?**

1. `AnnotationConfigApplicationContext` loads `AppConfig`.
2. Spring identifies the `@Bean` methods.
3. Spring creates and manages the `Engine` and `Car` beans.
4. The `Car` bean receives the `Engine` dependency.
5. `getBean(Car.class)` retrieves the managed Car object.

You can define multiple beans inside one configuration class. Each `@Bean` method creates a separate bean definition.

### 2. Component scanning: `@Component`, `@Service`, `@Repository`, `@Controller`

Use this approach when you want Spring to automatically discover your classes and register them as beans.

| Annotation | Purpose |
| --- | --- |
| `@Component` | General-purpose Spring-managed bean |
| `@Service` | Service/business logic layer |
| `@Repository` | Database access layer |
| `@Controller` | Spring MVC web controller |

All four are specializations of `@Component`.

Example:

```java
import org.springframework.stereotype.*;
import org.springframework.beans.factory.annotation.Value;

@Component
class Engine {
    void start() {
        System.out.println("Engine started");
    }
}

@Service
class CarService {

    private final Engine engine;

    CarService(Engine engine) {
        this.engine = engine;
    }

    void drive() {
        engine.start();
        System.out.println("Car running");
    }
}

@Repository
class CarRepository {
    void save() {
        System.out.println("Car saved");
    }
}

@Controller
class CarController {
    void show() {
        System.out.println("Car controller");
    }
}
```

Configuration and execution:

```java
@Configuration
@ComponentScan(basePackages = "com.example")
class AppConfig {
}
```

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

CarService service = context.getBean(CarService.class);
service.drive();
```

Spring discovers the annotated classes, registers them as beans, and injects the `Engine` dependency into `CarService`.

**Important:** Put the classes in the package covered by `@ComponentScan`. The example assumes all classes are under `com.example`.

### 3. `ApplicationContext` and `getBean()`

`ApplicationContext` is the Spring IoC container. It creates, configures, manages and supplies beans.

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);
```

Retrieve a bean by type:

```java
CarService service = context.getBean(CarService.class);
```

Retrieve a bean by name:

```java
CarService service =
    (CarService) context.getBean("carService");
```

With `@Bean`, the default bean name is the method name. With stereotype annotations, the default bean name is generally the class name starting with a lowercase letter.

### 4. `@Value` - injecting values

```java
@Component
class Employee {

    @Value("101")
    private int id;

    @Value("Rahul")
    private String name;

    void display() {
        System.out.println(id + " " + name);
    }
}
```

Spring injects the specified values into the fields when creating the bean.

You can also inject properties:

```java
@Value("${employee.name}")
private String name;
```

This requires the property to be available in the Spring Environment, such as through `application.properties`.

---

# Part 1: `@Configuration` and `@Bean` - 10 MCQs

### Q1. Identify the correct configuration

Which configuration correctly registers an `Engine` object as a Spring bean?

```java
class Engine {
}

class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }
}
```

A) Correct configuration; Spring automatically detects `@Bean` in every Java class.

B) Incorrect; the configuration class needs `@Configuration` or another supported registration mechanism.

C) Incorrect; `@Bean` can only be used on interfaces.

D) Correct only if Engine implements Serializable.

**Answer: B**

Explanation: `@Configuration` marks the class as a Java configuration source, allowing Spring to process its `@Bean` methods.

### Q2. Multiple beans in one configuration class

```java
@Configuration
class AppConfig {

    @Bean
    public String first() {
        return "Java";
    }

    @Bean
    public Integer second() {
        return 100;
    }
}
```

How many beans are registered by these methods?

A) 0
B) 1
C) 2
D) Compilation error

**Answer: C) 2**

Explanation: Every `@Bean` method registers its returned object as a separate Spring bean.

### Q3. Default bean name

```java
@Configuration
class AppConfig {

    @Bean
    public String programmingLanguage() {
        return "Java";
    }
}
```

What is the default bean name?

A) String
B) programmingLanguage
C) AppConfig
D) Java

**Answer: B) programmingLanguage**

Explanation: The default bean name of an `@Bean` method is its method name.

### Q4. Custom bean name using `@Bean`

```java
@Configuration
class AppConfig {

    @Bean(name = "myEngine")
    public Engine engine() {
        return new Engine();
    }
}
```

Which statement retrieves the bean correctly?

A) `context.getBean("engine")`
B) `context.getBean("myEngine")`
C) `context.getBean("Engine")`
D) `context.getBean("myengine")`

**Answer: B**

Explanation: The explicitly specified name `myEngine` becomes the bean name.

### Q5. Calling one `@Bean` method from another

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

Assuming `Car` accepts an `Engine` through its constructor, what happens in standard full `@Configuration` processing?

A) Two Engine beans are always created.

B) One Engine bean is created and injected into Car.

C) Compilation error.

D) Spring cannot call one `@Bean` method from another.

**Answer: B**

Explanation: In a full `@Configuration` class, Spring intercepts the `@Bean` method call and returns the managed singleton bean.

### Q6. Missing `@Bean`

```java
@Configuration
class AppConfig {

    public Engine engine() {
        return new Engine();
    }
}
```

Is `engine()` automatically registered as a bean?

A) Yes
B) No
C) Only if it is public
D) Only if Engine is an interface

**Answer: B) No**

Explanation: A normal method is not registered as a bean merely because it is inside a `@Configuration` class.

### Q7. Singleton scope

```java
@Configuration
class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }
}
```

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

Engine e1 = context.getBean(Engine.class);
Engine e2 = context.getBean(Engine.class);

System.out.println(e1 == e2);
```

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: Spring beans use singleton scope by default, so both retrievals return the same instance.

### Q8. Incorrect return type

```java
@Configuration
class AppConfig {

    @Bean
    public Engine engine() {
        return null;
    }
}
```

What happens when Spring processes this bean definition?

A) Spring registers a normal Engine bean containing null.

B) Spring registers a String bean.

C) Bean creation fails because the factory method returns null.

D) Compilation error.

**Answer: C**

Explanation: A `@Bean` factory method must return a bean instance; returning null causes bean creation to fail.

### Q9. Constructor dependency injection through `@Bean`

```java
class Engine {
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
    Engine engine() {
        return new Engine();
    }

    @Bean
    Car car(Engine engine) {
        return new Car(engine);
    }
}
```

Is this configuration correct?

A) Yes
B) No, `@Bean` methods cannot accept parameters
C) No, Engine must be static
D) No, Car must have a default constructor

**Answer: A) Yes**

Explanation: Spring automatically resolves method parameters against registered beans and injects the Engine dependency.

### Q10. Multiple beans of the same type

```java
@Configuration
class AppConfig {

    @Bean
    public Engine petrolEngine() {
        return new Engine();
    }

    @Bean
    public Engine dieselEngine() {
        return new Engine();
    }
}
```

What happens when executing this?

```java
Engine e = context.getBean(Engine.class);
```

A) Returns petrolEngine
B) Returns dieselEngine
C) Throws `NoUniqueBeanDefinitionException`
D) Returns null

**Answer: C**

Explanation: Two beans of type Engine exist, so retrieval by type is ambiguous unless a primary bean or qualifier is specified.

---

# Part 2: `@Component`, `@Service`, `@Repository`, `@Controller` and `@Value` - 10 MCQs

### Q11. Component scanning

```java
@Component
class Employee {
}

@Configuration
@ComponentScan(basePackages = "com.example")
class AppConfig {
}
```

Assume Employee is inside `com.example`. What happens?

A) Employee is registered as a Spring bean.

B) Employee is not registered because it needs `@Bean`.

C) Compilation error.

D) Employee must extend ApplicationContext.

**Answer: A**

Explanation: `@ComponentScan` discovers classes annotated with `@Component` and its specializations.

### Q12. `@Service` annotation

```java
@Service
class EmployeeService {

    void display() {
        System.out.println("Service executed");
    }
}
```

What is the purpose of `@Service`?

A) Creates a database table.

B) Identifies the class as a service-layer Spring bean.

C) Makes the class a REST API automatically.

D) Replaces the Java constructor.

**Answer: B**

Explanation: `@Service` is a specialization of `@Component`, commonly used for business logic classes.

### Q13. `@Repository` annotation

```java
@Repository
class EmployeeRepository {

    void save() {
        System.out.println("Saved");
    }
}
```

Which statement is correct?

A) It identifies a repository/data-access bean.

B) It automatically creates an Employee table in every database.

C) It is used only for REST controllers.

D) It cannot be detected by component scanning.

**Answer: A**

Explanation: `@Repository` identifies data-access components and can participate in Spring's persistence exception translation.

### Q14. `@Controller` annotation

```java
@Controller
class EmployeeController {

    public String home() {
        return "home";
    }
}
```

What is the primary purpose of `@Controller`?

A) Database connectivity.

B) Spring MVC web request handling.

C) Creating entity tables.

D) Defining application properties.

**Answer: B**

Explanation: `@Controller` identifies a Spring MVC controller that handles web requests.

### Q15. Default bean name

```java
@Service
class EmployeeService {
}
```

What is the default bean name?

A) EmployeeService
B) employeeservice
C) employeeService
D) service

**Answer: C) employeeService**

Explanation: The default component bean name is the class name with its first character converted to lowercase.

### Q16. Custom bean name using `@Component`

```java
@Component("myEmployee")
class Employee {
}
```

Which statement retrieves the bean by name?

A) `context.getBean("Employee")`
B) `context.getBean("myEmployee")`
C) `context.getBean("component")`
D) `context.getBean("employee")`

**Answer: B**

Explanation: The value supplied to `@Component` becomes the bean name.

### Q17. `@Value` injection

```java
@Component
class Employee {

    @Value("5000")
    private int salary;

    void display() {
        System.out.println(salary);
    }
}
```

What is the output?

A) 0
B) 5000
C) "5000"
D) Compilation error

**Answer: B) 5000**

Explanation: `@Value` injects the supplied string value and Spring converts it to the target field type.

### Q18. Property placeholder

Assume `application.properties` contains:

```properties
employee.name=Rahul
```

Java class:

```java
@Component
class Employee {

    @Value("${employee.name}")
    private String name;

    void display() {
        System.out.println(name);
    }
}
```

What is printed when the property is correctly loaded into the Spring Environment?

A) employee.name
B) $
C) Rahul
D) null

**Answer: C) Rahul**

Explanation: Spring resolves `${employee.name}` using the property sources available in its Environment.

### Q19. Dependency injection between stereotype beans

```java
@Component
class Engine {
    void start() {
        System.out.println("Started");
    }
}

@Service
class CarService {

    private Engine engine;

    CarService(Engine engine) {
        this.engine = engine;
    }

    void drive() {
        engine.start();
    }
}
```

Assume both classes are discovered by component scanning. What happens?

A) CarService receives the Engine bean through constructor injection.

B) Compilation error because `@Autowired` is missing.

C) Engine is created but not injected.

D) Spring cannot inject objects through constructors.

**Answer: A**

Explanation: When a bean has a single constructor, Spring automatically uses it for constructor injection without requiring `@Autowired`.

### Q20. Missing component scanning

```java
@Component
class Employee {
}

@Configuration
class AppConfig {
}
```

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

Employee e = context.getBean(Employee.class);
```

What happens, assuming no other registration mechanism is present?

A) Employee is retrieved successfully.

B) `NoSuchBeanDefinitionException` occurs.

C) Null is returned.

D) Compilation error.

**Answer: B**

Explanation: `@Component` alone does not register the class unless Spring discovers it through scanning or another registration mechanism.

---

# Part 3: ApplicationContext and getBean() - 5 MCQs

### Q21. Creating an IoC container

```java
@Configuration
class AppConfig {

    @Bean
    public String message() {
        return "Hello Spring";
    }
}

public class Main {
    public static void main(String[] args) {

        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        System.out.println(context.getBean("message"));
    }
}
```

What is the output?

A) message
B) Hello Spring
C) null
D) Compilation error

**Answer: B) Hello Spring**

Explanation: `AnnotationConfigApplicationContext` loads the configuration, and `getBean("message")` retrieves the String bean.

### Q22. Retrieving a bean by type

```java
@Configuration
class AppConfig {

    @Bean
    public Employee employee() {
        return new Employee();
    }
}

ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

Employee e = context.getBean(Employee.class);
```

Is this valid?

A) Yes
B) No, only bean names are accepted
C) No, Employee must implement an interface
D) Compilation error

**Answer: A) Yes**

Explanation: `getBean(Class<T>)` retrieves a bean by type when exactly one matching bean exists.

### Q23. Wrong bean name

```java
@Configuration
class AppConfig {

    @Bean
    public Employee employee() {
        return new Employee();
    }
}
```

```java
Employee e = (Employee) context.getBean("student");
```

What happens if no bean named `student` exists?

A) Returns null
B) Returns Employee
C) `NoSuchBeanDefinitionException`
D) Compilation error

**Answer: C**

Explanation: Retrieving a nonexistent bean by name results in `NoSuchBeanDefinitionException`.

### Q24. `getBean()` with incorrect type

```java
@Configuration
class AppConfig {

    @Bean
    public Employee employee() {
        return new Employee();
    }
}
```

```java
String s = context.getBean("employee", String.class);
```

What happens?

A) Returns null
B) Returns Employee as String
C) Throws `BeanNotOfRequiredTypeException`
D) Compilation error

**Answer: C**

Explanation: The named bean exists, but its actual type is not compatible with the requested String type.

### Q25. Singleton bean retrieval

```java
@Component
class Employee {
}

@Configuration
@ComponentScan(basePackages = "com.example")
class AppConfig {
}
```

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

Employee e1 = context.getBean(Employee.class);
Employee e2 = context.getBean(Employee.class);

System.out.println(e1 == e2);
```

Assume Employee is discovered by scanning.

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: The default scope of a Spring bean is singleton, so repeated retrieval returns the same object.

---

# Part 4: End-to-end CRUD architecture and configuration - 5 MCQs

These questions use a simple Employee CRUD application structure:

**Typical request flow**

**EmployeeController**

Receives requests

**EmployeeService**

Business logic

**EmployeeRepository**

Database operations

**Database**

### Q26. Correct dependency injection in CRUD application

```java
@Repository
class EmployeeRepository {
    void save() {
        System.out.println("Employee saved");
    }
}

@Service
class EmployeeService {

    private EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    void addEmployee() {
        repository.save();
    }
}
```

Assuming both classes are discovered by component scanning, what is printed?

```java
EmployeeService service =
    context.getBean(EmployeeService.class);

service.addEmployee();
```

A) EmployeeService
B) Employee saved
C) null
D) Compilation error

**Answer: B) Employee saved**

Explanation: Spring injects the repository into the service through its constructor, and the service calls the repository's save method.

### Q27. Incorrect CRUD configuration

```java
@Repository
class EmployeeRepository {
}

@Service
class EmployeeService {
}

@Configuration
class AppConfig {
}
```

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

EmployeeService service =
    context.getBean(EmployeeService.class);
```

Assume there is no component scanning or explicit bean registration. What happens?

A) EmployeeService is created automatically.

B) EmployeeRepository is created automatically.

C) `NoSuchBeanDefinitionException` occurs.

D) Compilation error.

**Answer: C**

Explanation: Stereotype annotations require component scanning or another bean-registration mechanism to make the classes available in the container.

### Q28. CRUD - update operation through service

```java
@Repository
class EmployeeRepository {

    void update(int id) {
        System.out.println("Updated employee " + id);
    }
}

@Service
class EmployeeService {

    private EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    void updateEmployee(int id) {
        repository.update(id);
    }
}
```

What is printed?

```java
EmployeeService service =
    context.getBean(EmployeeService.class);

service.updateEmployee(101);
```

A) Updated employee 101
B) Updated employee 0
C) EmployeeService
D) Compilation error

**Answer: A) Updated employee 101**

Explanation: The service passes the supplied employee ID to the repository's update method.

### Q29. Multiple bean definitions of the same type in CRUD

```java
@Configuration
class AppConfig {

    @Bean
    public EmployeeRepository repo1() {
        return new EmployeeRepository();
    }

    @Bean
    public EmployeeRepository repo2() {
        return new EmployeeRepository();
    }
}

@Service
class EmployeeService {

    EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

What happens when Spring tries to create EmployeeService?

A) Automatically injects repo1.

B) Automatically injects repo2.

C) Dependency ambiguity occurs.

D) Both repositories are merged into one.

**Answer: C**

Explanation: Two EmployeeRepository beans match the constructor parameter, so Spring needs `@Qualifier` or `@Primary` to resolve the ambiguity.

### Q30. Complete Java-based CRUD bean configuration

```java
class EmployeeRepository {
    void save() {
        System.out.println("Saved");
    }
}

class EmployeeService {

    private EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    void add() {
        repository.save();
    }
}

@Configuration
class AppConfig {

    @Bean
    public EmployeeRepository employeeRepository() {
        return new EmployeeRepository();
    }

    @Bean
    public EmployeeService employeeService(
            EmployeeRepository repository) {
        return new EmployeeService(repository);
    }
}
```

```java
public class Main {
    public static void main(String[] args) {

        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        EmployeeService service =
            context.getBean(EmployeeService.class);

        service.add();
    }
}
```

What is the output?

A) null
B) Saved
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: B) Saved**

Explanation: Spring creates both beans, resolves the repository dependency, injects it into the service, and executes the CRUD operation.

---

## Final revision - what to remember for the assessment

| Topic | Key point |
| --- | --- |
| `@Configuration` | Declares a Java configuration class |
| `@Bean` | Registers the returned object as a bean |
| Multiple `@Bean` methods | Multiple beans can be registered in one class |
| `@Component` | General-purpose component |
| `@Service` | Business logic |
| `@Repository` | Database access |
| `@Controller` | MVC request handling |
| `@Value` | Injects literal or property values |
| `@ComponentScan` | Discovers stereotype-annotated classes |
| `ApplicationContext` | Spring IoC container |
| `getBean(Class.class)` | Retrieves bean by type |
| `getBean("name")` | Retrieves bean by name |
| Default scope | Singleton |
| Multiple beans of same type | Use `@Qualifier` or `@Primary` |
| Constructor injection | Spring automatically injects constructor dependencies when unambiguous |

**One important distinction:** `@Bean` is generally used on methods inside configuration classes, while `@Component`, `@Service`, `@Repository` and `@Controller` are placed directly on classes. Both approaches register objects with the same Spring IoC container.

### ChatGPT

# Spring IoC Container - 30 More Advanced Code-Based MCQs

(Infosys preparation) (Set 2)

**Topics covered:**

- `@Configuration` and `@Bean`
- Multiple beans and bean naming
- `@Primary` and `@Qualifier`
- `@Component`, `@Service`, `@Repository`, `@Controller`
- `@Value` and property injection
- Constructor and setter injection
- `ApplicationContext` and `getBean()`
- Bean scopes and dependency resolution
- CRUD service-repository architecture
- Output prediction and incorrect configuration identification

Answers and one-line explanations are provided immediately after each question.

## Section 1 - Java-based configuration: `@Configuration` and `@Bean`

### Q1. Bean method with custom name

```java
@Configuration
class AppConfig {

    @Bean("myEmployee")
    public Employee employee() {
        return new Employee();
    }
}
```

Which statement is correct?

A) `context.getBean("employee")` is the only valid retrieval.

B) `context.getBean("myEmployee")` retrieves the bean.

C) The bean name is Employee.

D) No bean is registered.

**Answer: B**

Explanation: The explicit name supplied to `@Bean` becomes the bean's registered name.

### Q2. Multiple bean names

```java
@Configuration
class AppConfig {

    @Bean({"emp", "employee"})
    public Employee employee() {
        return new Employee();
    }
}
```

How many bean instances are registered by this definition?

A) 0
B) 1
C) 2
D) Compilation error

**Answer: B) 1**

Explanation: Multiple names are aliases for the same bean definition, not separate bean instances.

### Q3. Bean method dependency

```java
class Address {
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
```

Is this configuration correct?

A) Yes
B) No, parameters are not allowed in `@Bean` methods.
C) No, Address must have `@Component`.
D) No, Employee must implement an interface.

**Answer: A**

Explanation: Spring resolves the `Address` parameter from the registered beans and injects it into the Employee bean.

### Q4. Bean scope - prototype

```java
@Configuration
class AppConfig {

    @Bean
    @Scope("prototype")
    public Employee employee() {
        return new Employee();
    }
}
```

```java
Employee e1 = context.getBean(Employee.class);
Employee e2 = context.getBean(Employee.class);

System.out.println(e1 == e2);
```

A) true
B) false
C) Compilation error
D) NullPointerException

**Answer: B) false**

Explanation: Prototype scope creates a new bean instance for each retrieval from the container.

### Q5. Default bean scope

```java
@Configuration
class AppConfig {

    @Bean
    public Employee employee() {
        return new Employee();
    }
}
```

What is the default scope?

A) Prototype
B) Request
C) Singleton
D) Session

**Answer: C) Singleton**

Explanation: Spring creates one shared bean instance per bean definition per container by default.

### Q6. Incorrect `@Bean` placement

```java
class Employee {

    @Bean
    public Employee employee() {
        return new Employee();
    }
}
```

What is the correct statement?

A) This is the normal way to register beans.

B) `@Bean` is normally declared on methods in a configuration or component class processed by Spring.

C) `@Bean` must be placed on constructors.

D) Compilation error because `@Bean` cannot be used on methods.

**Answer: B**

Explanation: `@Bean` is a method-level annotation, and Spring must process the declaring class to register the method's return value.

### Q7. `@Bean` initialization

```java
class Employee {

    Employee() {
        System.out.println("Constructor");
    }
}

@Configuration
class AppConfig {

    @Bean
    Employee employee() {
        System.out.println("Bean method");
        return new Employee();
    }
}
```

Assuming normal singleton initialization, what is printed when the context is created?

A)

```text
Bean method
Constructor
```

B)

```text
Constructor
Bean method
```

C)

```text
Bean method
```

D) Nothing

**Answer: A**

Explanation: Spring invokes the factory method, which prints first and then constructs the Employee object.

### Q8. `@Primary` with multiple beans

```java
@Configuration
class AppConfig {

    @Bean
    @Primary
    public Employee employee1() {
        return new Employee();
    }

    @Bean
    public Employee employee2() {
        return new Employee();
    }
}
```

```java
Employee e = context.getBean(Employee.class);
```

What happens?

A) NoUniqueBeanDefinitionException

B) employee1 is returned.

C) employee2 is returned.

D) Both objects are returned.

**Answer: B**

Explanation: `@Primary` gives employee1 preference when Spring resolves a single dependency by type.

### Q9. `@Qualifier` usage

```java
@Configuration
class AppConfig {

    @Bean
    public Employee employee1() {
        return new Employee();
    }

    @Bean
    public Employee employee2() {
        return new Employee();
    }

    @Bean
    public EmployeeService service(
        @Qualifier("employee2") Employee employee) {
        return new EmployeeService(employee);
    }
}
```

Which Employee bean is injected?

A) employee1
B) employee2
C) Both
D) Neither

**Answer: B**

Explanation: `@Qualifier` specifies which matching bean should be injected.

### Q10. Bean retrieval by name and type

```java
@Configuration
class AppConfig {

    @Bean
    public Employee employee() {
        return new Employee();
    }
}
```

Which statement is valid?

A) `context.getBean(Employee.class)`

B) `context.getBean("employee")`

C) Both A and B

D) Neither A nor B

**Answer: C**

Explanation: Spring supports retrieving beans using either their registered name or their Java type.

---

## Section 2 - Component annotations and dependency injection

### Q11. `@ComponentScan` package

```java
@Component
class Employee {
}

@Configuration
@ComponentScan("com.demo.service")
class AppConfig {
}
```

Assume Employee is in package `com.demo.entity`, and there is no other scanning configuration. What happens?

A) Employee is automatically detected.

B) Employee is not detected.

C) Compilation error.

D) Employee is registered because it has `@Component`.

**Answer: B**

Explanation: Component scanning only discovers components in the specified package and its subpackages.

### Q12. `@Service` with constructor injection

```java
@Component
class Repository {
}

@Service
class EmployeeService {

    Repository repository;

    EmployeeService(Repository repository) {
        this.repository = repository;
    }
}
```

Assume both classes are discovered by component scanning. Is `@Autowired` mandatory on the constructor?

A) Yes
B) No
C) Only for interfaces
D) Only for abstract classes

**Answer: B**

Explanation: Spring automatically uses a class's single constructor for dependency injection.

### Q13. Setter injection

```java
@Component
class EmployeeRepository {
}

@Service
class EmployeeService {

    EmployeeRepository repository;

    @Autowired
    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

Which injection method is used?

A) Constructor injection
B) Setter injection
C) Field injection
D) No injection

**Answer: B**

Explanation: `@Autowired` on a setter method tells Spring to inject the dependency through that method.

### Q14. Field injection

```java
@Component
class EmployeeRepository {
}

@Service
class EmployeeService {

    @Autowired
    private EmployeeRepository repository;
}
```

Which statement is correct?

A) Field injection is performed by Spring.

B) Compilation error.

C) Repository must be static.

D) EmployeeService cannot be a bean.

**Answer: A**

Explanation: Spring can inject a matching bean directly into an annotated field through reflection.

### Q15. `@Value` with default value

Assume the property `employee.city` is not configured.

```java
@Component
class Employee {

    @Value("${employee.city:Chennai}")
    private String city;

    void display() {
        System.out.println(city);
    }
}
```

What is printed?

A) null
B) employee.city
C) Chennai
D) Exception

**Answer: C) Chennai**

Explanation: The value after the colon is used as the default when the property is unavailable.

### Q16. `@Value` with numeric conversion

```java
@Component
class Employee {

    @Value("25")
    private int age;

    void display() {
        System.out.println(age + 5);
    }
}
```

Output?

A) 255
B) 30
C) 25
D) Compilation error

**Answer: B) 30**

Explanation: Spring converts the supplied value into an integer before injecting it.

### Q17. Stereotype annotation identification

Which annotation is most appropriate for a class that performs database operations?

A) `@Controller`
B) `@Service`
C) `@Repository`
D) `@Configuration`

**Answer: C**

Explanation: `@Repository` identifies persistence and data-access components.

### Q18. `@Controller` and `@ResponseBody`

```java
@Controller
class EmployeeController {

    @ResponseBody
    @GetMapping("/employee")
    public String getEmployee() {
        return "Rahul";
    }
}
```

What does this method return to the HTTP response body?

A) A view named Rahul
B) The text Rahul
C) An Employee object
D) Compilation error

**Answer: B**

Explanation: `@ResponseBody` writes the returned value directly to the HTTP response body instead of treating it as a view name.

### Q19. Component bean naming

```java
@Service("staffService")
class EmployeeService {
}
```

Which bean name is registered?

A) employeeService
B) EmployeeService
C) staffService
D) service

**Answer: C**

Explanation: The explicit value supplied to `@Service` overrides the default component bean name.

### Q20. Dependency not found

```java
@Service
class EmployeeService {

    @Autowired
    EmployeeRepository repository;
}
```

Assume EmployeeRepository is not registered as a Spring bean. What happens when Spring creates EmployeeService?

A) Repository is automatically created.

B) Repository becomes null.

C) Bean creation fails because the dependency cannot be resolved.

D) Compilation error.

**Answer: C**

Explanation: Required autowired dependencies must be available in the Spring container or bean creation fails.

---

## Section 3 - ApplicationContext and bean lifecycle

### Q21. Registering configuration classes

```java
@Configuration
class AppConfig {

    @Bean
    public Employee employee() {
        return new Employee();
    }
}

public class Main {
    public static void main(String[] args) {

        AnnotationConfigApplicationContext context =
            new AnnotationConfigApplicationContext();

        context.register(AppConfig.class);
        context.refresh();

        System.out.println(
            context.getBean(Employee.class) != null
        );

        context.close();
    }
}
```

Output?

A) false
B) true
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: B) true**

Explanation: `register()` registers the configuration class, and `refresh()` initializes the container and its bean definitions.

### Q22. Bean existence check

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

System.out.println(context.containsBean("employee"));
```

Assume AppConfig declares an `@Bean` method named `employee`. Output?

A) true
B) false
C) null
D) Compilation error

**Answer: A) true**

Explanation: `containsBean()` checks whether a bean with the specified name exists in the container.

### Q23. Retrieve bean by name and cast

```java
@Configuration
class AppConfig {

    @Bean
    public Employee employee() {
        return new Employee();
    }
}
```

```java
Employee e = (Employee) context.getBean("employee");
System.out.println(e.getClass().getSimpleName());
```

Assuming Employee is the returned class, output?

A) employee
B) Employee
C) AppConfig
D) Object

**Answer: B) Employee**

Explanation: The bean is retrieved by its name and the runtime object's simple class name is Employee.

### Q24. Singleton shared between dependencies

```java
@Configuration
class AppConfig {

    @Bean
    public EmployeeRepository repository() {
        return new EmployeeRepository();
    }

    @Bean
    public EmployeeService service(EmployeeRepository repository) {
        return new EmployeeService(repository);
    }
}
```

```java
EmployeeRepository r1 =
    context.getBean(EmployeeRepository.class);

EmployeeService s =
    context.getBean(EmployeeService.class);
```

Assume EmployeeService exposes its injected repository through `getRepository()`. What does this print?

```java
System.out.println(r1 == s.getRepository());
```

A) true
B) false
C) Compilation error
D) null

**Answer: A) true**

Explanation: The repository is a singleton bean, so the directly retrieved instance and injected instance are the same object.

### Q25. Closing the context

```java
AnnotationConfigApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

context.close();
```

What does `close()` do?

A) Deletes Java source files.

B) Shuts down the application context and releases managed resources.

C) Deletes database records.

D) Removes all Java classes from memory immediately.

**Answer: B**

Explanation: Closing the context triggers bean destruction callbacks and releases container-managed resources.

---

## Section 4 - End-to-end CRUD and configuration

### Q26. Correct repository-service dependency

```java
@Repository
class EmployeeRepository {

    void delete(int id) {
        System.out.println("Deleted " + id);
    }
}

@Service
class EmployeeService {

    private final EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    void deleteEmployee(int id) {
        repository.delete(id);
    }
}
```

Assume both classes are scanned correctly. What is printed?

```java
EmployeeService service =
    context.getBean(EmployeeService.class);

service.deleteEmployee(101);
```

A) Deleted 101
B) Deleted 0
C) null
D) Compilation error

**Answer: A) Deleted 101**

Explanation: The service receives the repository through constructor injection and delegates the delete operation.

### Q27. CRUD - missing repository bean

```java
@Service
class EmployeeService {

    private final EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

EmployeeRepository has no Spring stereotype annotation and is not declared using `@Bean`. What happens?

A) Spring automatically creates it.

B) EmployeeService is created with null.

C) EmployeeService creation fails because its dependency is missing.

D) Compilation error.

**Answer: C**

Explanation: A constructor dependency must be registered in the container unless it is otherwise provided through configuration.

### Q28. Multiple repository implementations

```java
interface EmployeeRepository {
    void save();
}

@Repository("mysqlRepo")
class MySQLRepository implements EmployeeRepository {
    public void save() {
        System.out.println("MySQL");
    }
}

@Repository("oracleRepo")
class OracleRepository implements EmployeeRepository {
    public void save() {
        System.out.println("Oracle");
    }
}

@Service
class EmployeeService {

    EmployeeRepository repository;

    EmployeeService(
        @Qualifier("oracleRepo") EmployeeRepository repository) {
        this.repository = repository;
    }

    void saveEmployee() {
        repository.save();
    }
}
```

What is printed when `saveEmployee()` executes?

A) MySQL
B) Oracle
C) Both
D) NoUniqueBeanDefinitionException

**Answer: B) Oracle**

Explanation: `@Qualifier("oracleRepo")` selects the OracleRepository implementation for injection.

### Q29. CRUD - `@Bean` and `@Component` together

```java
@Repository
class EmployeeRepository {
}

@Configuration
@ComponentScan(basePackages = "com.example")
class AppConfig {

    @Bean
    public EmployeeRepository employeeRepository() {
        return new EmployeeRepository();
    }
}
```

Assume EmployeeRepository is in the scanned package. What is the likely result?

A) Exactly one repository bean is guaranteed.

B) Two repository bean definitions are registered.

C) Compilation error.

D) Repository is ignored because it has both annotations.

**Answer: B**

Explanation: Component scanning and the explicit `@Bean` method each register a bean, producing two beans of the same type with different names.

### Q30. Complete configuration - output prediction

```java
@Repository
class EmployeeRepository {

    void save() {
        System.out.println("Repository save");
    }
}

@Service
class EmployeeService {

    private final EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    void add() {
        System.out.println("Service add");
        repository.save();
    }
}

@Configuration
@ComponentScan(basePackages = "com.example")
class AppConfig {
}
```

Assume all classes are under `com.example`.

```java
public class Main {

    public static void main(String[] args) {

        ApplicationContext context =
            new AnnotationConfigApplicationContext(AppConfig.class);

        EmployeeService service =
            context.getBean(EmployeeService.class);

        service.add();
    }
}
```

What is the output?

A)

```text
Repository save
Service add
```

B)

```text
Service add
Repository save
```

C)

```text
Service add
```

D) NoSuchBeanDefinitionException

**Answer: B**

Explanation: The service prints first, then calls the injected repository's save method.

---

## Important exam traps from this set

| Situation | Correct behaviour |
| --- | --- |
| `@Bean` with multiple names | One bean with aliases |
| `@Primary` | Preferred bean during type-based injection |
| `@Qualifier` | Selects a specific bean |
| `@Scope("prototype")` | New object for each retrieval |
| `@Value("${key:default}")` | Uses default if property is missing |
| Single constructor | `@Autowired` is optional |
| Missing required dependency | Bean creation fails |
| `context.refresh()` | Initializes registered configuration |
| `context.close()` | Shuts down the context |
| `@ComponentScan` | Scans specified package and subpackages |
| `@Bean` plus `@Component` | Can register two separate bean definitions |

**Remember for Infosys:** Pay special attention to the difference between `@Primary` and `@Qualifier`, bean name versus bean type retrieval, and component scanning versus explicit `@Bean` registration. These are particularly useful for configuration-based output questions.

### ChatGPT

# Spring `@Autowired` - 30 Code-Based MCQs

**Infosys assessment preparation | Beginner to Advanced | Output + Configuration + CRUD**

These questions focus on why autowiring is required when one Spring bean depends on another, and how Spring injects dependencies using:

1. Field/property injection.
2. Setter injection.
3. Constructor injection.
4. Dependency injection in Controller → Service → Repository.
5. `@Qualifier`, `@Primary`, multiple beans and missing dependencies.
6. Output prediction and identifying incorrect configurations.

## First understand: Why do we need `@Autowired`?

Consider an Employee CRUD application.

Without dependency injection, you might write:

```java
class EmployeeService {

    EmployeeRepository repository = new EmployeeRepository();

    void save() {
        repository.save();
    }
}
```

Here, `EmployeeService` itself creates the repository object using `new`.

Problems:

- The service is tightly coupled to the repository implementation.
- Spring does not manage that manually created object.
- Replacing the repository implementation becomes difficult.
- Testing and configuration become harder.

With Spring dependency injection:

```java
@Repository
class EmployeeRepository {

    void save() {
        System.out.println("Employee saved");
    }
}

@Service
class EmployeeService {

    @Autowired
    private EmployeeRepository repository;

    void save() {
        repository.save();
    }
}
```

Now Spring creates and manages both beans and injects the repository into the service.

**Important:** Autowiring is the process of automatically resolving and injecting a dependency from the Spring IoC container. `@Autowired` is one way to request this injection.

## Three types of autowiring

**1. Field injection**

```java
@Autowired
private EmployeeRepository repository;
```

Spring injects the dependency directly into the field.

---

**2. Setter injection**

```java
@Autowired
public void setRepository(EmployeeRepository repository) {
    this.repository = repository;
}
```

Spring calls the setter method and supplies the dependency.

---

**3. Constructor injection**

```java
@Autowired
public EmployeeService(EmployeeRepository repository) {
    this.repository = repository;
}
```

Spring supplies the dependency while creating the object.

**Which is preferred?** Constructor injection is generally recommended for mandatory dependencies because it makes dependencies explicit and allows fields to be `final`.

---

# Section 1 - Field / Property Injection (10 MCQs)

### Q1. Basic field injection

```java
@Repository
class EmployeeRepository {
    void save() {
        System.out.println("Saved");
    }
}

@Service
class EmployeeService {

    @Autowired
    private EmployeeRepository repository;

    void addEmployee() {
        repository.save();
    }
}
```

Assume both classes are discovered through component scanning. What is the output?

A) null
B) Saved
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: B) Saved**

Explanation: Spring injects the EmployeeRepository bean into the EmployeeService field.

### Q2. Missing `@Autowired`

```java
@Repository
class EmployeeRepository {
}

@Service
class EmployeeService {

    private EmployeeRepository repository;

    void display() {
        System.out.println(repository == null);
    }
}
```

What is the output if `display()` is called?

A) true
B) false
C) Compilation error
D) Spring automatically injects the repository.

**Answer: A) true**

Explanation: A normal field is not automatically injected just because its type is a Spring bean; no injection annotation or other configuration is present.

### Q3. Field injection with `@Autowired`

```java
@Component
class Address {
}

@Component
class Employee {

    @Autowired
    private Address address;

    void display() {
        System.out.println(address != null);
    }
}
```

What is printed?

A) true
B) false
C) null
D) Compilation error

**Answer: A) true**

Explanation: Spring finds the Address bean and injects it into the Employee field.

### Q4. Multiple beans of the same type

```java
interface EmployeeRepository {
}

@Repository("mysql")
class MySQLRepository implements EmployeeRepository {
}

@Repository("oracle")
class OracleRepository implements EmployeeRepository {
}

@Service
class EmployeeService {

    @Autowired
    private EmployeeRepository repository;
}
```

What happens when Spring creates EmployeeService?

A) MySQLRepository is always selected.

B) OracleRepository is always selected.

C) NoUniqueBeanDefinitionException occurs.

D) Both repositories are automatically injected into the field.

**Answer: C**

Explanation: Two beans match the same dependency type, so Spring cannot decide which one to inject.

### Q5. Field injection using `@Qualifier`

```java
interface EmployeeRepository {
    void save();
}

@Repository("mysql")
class MySQLRepository implements EmployeeRepository {
    public void save() {
        System.out.println("MySQL");
    }
}

@Repository("oracle")
class OracleRepository implements EmployeeRepository {
    public void save() {
        System.out.println("Oracle");
    }
}

@Service
class EmployeeService {

    @Autowired
    @Qualifier("oracle")
    private EmployeeRepository repository;

    void save() {
        repository.save();
    }
}
```

What is printed?

A) MySQL
B) Oracle
C) Both
D) Compilation error

**Answer: B) Oracle**

Explanation: `@Qualifier("oracle")` selects the OracleRepository bean among the matching implementations.

### Q6. Field injection with `@Primary`

```java
interface PaymentRepository {
}

@Repository
@Primary
class MySQLRepository implements PaymentRepository {
}

@Repository
class OracleRepository implements PaymentRepository {
}

@Service
class PaymentService {

    @Autowired
    private PaymentRepository repository;
}
```

Which bean is injected?

A) MySQLRepository
B) OracleRepository
C) Both
D) NoUniqueBeanDefinitionException

**Answer: A) MySQLRepository**

Explanation: `@Primary` gives MySQLRepository preference when multiple beans match the dependency.

### Q7. Private field injection

```java
@Component
class EmployeeRepository {
}

@Service
class EmployeeService {

    @Autowired
    private EmployeeRepository repository;
}
```

Is field injection into a private field supported?

A) Yes
B) No
C) Only if the field is public
D) Only if the field is static

**Answer: A) Yes**

Explanation: Spring uses reflection to inject dependencies into private fields.

### Q8. Static field injection

```java
@Component
class EmployeeRepository {
}

@Service
class EmployeeService {

    @Autowired
    private static EmployeeRepository repository;
}
```

Is this a valid way to inject the dependency?

A) Yes, always
B) No, Spring does not support normal `@Autowired` injection into static fields.
C) Only if Repository is public
D) Only with `@Primary`

**Answer: B**

Explanation: `@Autowired` injection targets bean instance members, not static fields.

### Q9. Field injection with a missing bean

```java
@Service
class EmployeeService {

    @Autowired
    private EmployeeRepository repository;
}
```

Assume EmployeeRepository is neither registered as a bean nor discovered by component scanning. What happens?

A) Spring creates it automatically.

B) The repository is injected as null.

C) Bean creation fails due to an unsatisfied dependency.

D) Compilation error.

**Answer: C**

Explanation: Required autowired dependencies must be available in the container.

### Q10. Optional field injection

```java
@Service
class EmployeeService {

    @Autowired(required = false)
    private EmployeeRepository repository;

    void display() {
        System.out.println(repository == null);
    }
}
```

Assume no EmployeeRepository bean exists. What is printed?

A) true
B) false
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: A) true**

Explanation: `required=false` makes the field injection optional, so the field remains null when no matching bean exists.

---

# Section 2 - Setter Injection (10 MCQs)

### Q11. Basic setter injection

```java
@Repository
class EmployeeRepository {
    void save() {
        System.out.println("Repository saved");
    }
}

@Service
class EmployeeService {

    private EmployeeRepository repository;

    @Autowired
    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }

    void add() {
        repository.save();
    }
}
```

What is the output?

A) null
B) Repository saved
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: B) Repository saved**

Explanation: Spring invokes the annotated setter and injects the repository bean.

### Q12. Setter without `@Autowired`

```java
@Repository
class EmployeeRepository {
}

@Service
class EmployeeService {

    private EmployeeRepository repository;

    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }

    void display() {
        System.out.println(repository == null);
    }
}
```

What is printed?

A) true
B) false
C) Compilation error
D) Repository object

**Answer: A) true**

Explanation: Spring does not automatically call an ordinary setter unless injection is configured.

### Q13. Setter injection execution order

```java
@Component
class Address {
}

@Service
class EmployeeService {

    private Address address;

    EmployeeService() {
        System.out.println("Constructor");
    }

    @Autowired
    public void setAddress(Address address) {
        this.address = address;
        System.out.println("Setter");
    }
}
```

Assuming normal singleton initialization, what is printed during bean creation?

A)

```text
Setter
Constructor
```

B)

```text
Constructor
Setter
```

C)

```text
Constructor
```

D) Compilation error

**Answer: B**

Explanation: Spring first constructs the object and then invokes its autowired setter.

### Q14. Setter injection with multiple dependencies

```java
@Component
class Address {
}

@Component
class Department {
}

@Service
class EmployeeService {

    private Address address;
    private Department department;

    @Autowired
    public void setDependencies(
            Address address,
            Department department) {

        this.address = address;
        this.department = department;
    }
}
```

Is this configuration valid?

A) Yes
B) No, setter can accept only one argument.
C) No, setters cannot use `@Autowired`.
D) No, both parameters must be Strings.

**Answer: A) Yes**

Explanation: An autowired method can accept multiple parameters, and Spring resolves each dependency.

### Q15. Setter injection with `@Qualifier`

```java
interface Repository {
    void display();
}

@Repository("first")
class FirstRepository implements Repository {
    public void display() {
        System.out.println("First");
    }
}

@Repository("second")
class SecondRepository implements Repository {
    public void display() {
        System.out.println("Second");
    }
}

@Service
class EmployeeService {

    private Repository repository;

    @Autowired
    public void setRepository(
        @Qualifier("second") Repository repository) {

        this.repository = repository;
    }

    void display() {
        repository.display();
    }
}
```

What is printed?

A) First
B) Second
C) Both
D) NoUniqueBeanDefinitionException

**Answer: B) Second**

Explanation: The qualifier on the setter parameter selects the second repository implementation.

### Q16. Setter injection with `required=false`

```java
@Service
class EmployeeService {

    private EmployeeRepository repository;

    @Autowired(required = false)
    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }

    void display() {
        System.out.println(repository == null);
    }
}
```

Assume no repository bean exists. Output?

A) true
B) false
C) Compilation error
D) Runtime exception

**Answer: A) true**

Explanation: With `required=false`, Spring skips the setter injection if no matching bean is available.

### Q17. Setter injection - multiple calls

```java
@Service
class EmployeeService {

    private String name;

    @Autowired
    public void setName(@Value("Rahul") String name) {
        this.name = name;
    }

    void display() {
        System.out.println(name);
    }
}
```

Is the configuration valid?

A) Yes
B) No, `@Value` cannot be used on method parameters.
C) No, setter methods cannot use `@Autowired`.
D) No, String cannot be injected.

**Answer: A) Yes**

Explanation: `@Value` can supply a literal value to a method parameter that Spring injects through the setter.

### Q18. Setter injection versus field injection

```java
@Service
class EmployeeService {

    private EmployeeRepository repository;

    @Autowired
    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }

    @Autowired
    private EmployeeRepository anotherRepository;
}
```

Assume one EmployeeRepository bean exists. What is the result?

A) Only setter injection happens.

B) Only field injection happens.

C) Both members receive the same singleton repository bean.

D) Compilation error.

**Answer: C**

Explanation: Spring can inject the same bean through both the annotated setter and the annotated field.

### Q19. Setter injection with final field

```java
@Service
class EmployeeService {

    @Autowired
    private final EmployeeRepository repository;
}
```

What is the issue?

A) Correct field injection.

B) Java compilation error because the final field is not initialized.

C) Spring automatically assigns the field.

D) Only works with `@Primary`.

**Answer: B**

Explanation: A blank final instance field must be initialized by a constructor or initializer, so this code fails Java compilation.

### Q20. Setter injection in CRUD

```java
@Repository
class EmployeeRepository {

    void delete(int id) {
        System.out.println("Deleted " + id);
    }
}

@Service
class EmployeeService {

    private EmployeeRepository repository;

    @Autowired
    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }

    void deleteEmployee(int id) {
        repository.delete(id);
    }
}
```

What is printed when this executes?

```java
service.deleteEmployee(105);
```

A) Deleted 0
B) Deleted 105
C) null
D) Compilation error

**Answer: B) Deleted 105**

Explanation: The service delegates the delete operation to the repository injected through its setter.

---

# Section 3 - Constructor Injection (10 MCQs)

### Q21. Basic constructor injection

```java
@Repository
class EmployeeRepository {
    void save() {
        System.out.println("Saved");
    }
}

@Service
class EmployeeService {

    private final EmployeeRepository repository;

    @Autowired
    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    void add() {
        repository.save();
    }
}
```

What is printed?

A) Saved
B) null
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: A) Saved**

Explanation: Spring injects the repository while constructing EmployeeService.

### Q22. Is `@Autowired` required on a single constructor?

```java
@Repository
class EmployeeRepository {
}

@Service
class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

Assuming the classes are scanned, is this valid?

A) Yes
B) No, `@Autowired` is mandatory.
C) No, final fields cannot be injected.
D) No, constructors cannot accept beans.

**Answer: A) Yes**

Explanation: Spring automatically uses the sole constructor for dependency injection even without `@Autowired`.

### Q23. Constructor injection with multiple constructors

```java
@Service
class EmployeeService {

    EmployeeService() {
        System.out.println("Default");
    }

    EmployeeService(EmployeeRepository repository) {
        System.out.println("Repository");
    }
}
```

What is the safest correct statement?

A) Spring always chooses the parameterized constructor.

B) Spring always chooses the default constructor.

C) Without an autowiring indication, Spring does not automatically select the parameterized constructor as the injection constructor.

D) Compilation error.

**Answer: C**

Explanation: When multiple constructors exist, annotate the intended injection constructor with `@Autowired` (or otherwise configure construction appropriately).

### Q24. Constructor injection with `@Qualifier`

```java
interface Repository {
    void save();
}

@Repository("mysql")
class MySQLRepository implements Repository {
    public void save() {
        System.out.println("MySQL");
    }
}

@Repository("oracle")
class OracleRepository implements Repository {
    public void save() {
        System.out.println("Oracle");
    }
}

@Service
class EmployeeService {

    private final Repository repository;

    public EmployeeService(
        @Qualifier("mysql") Repository repository) {

        this.repository = repository;
    }

    void save() {
        repository.save();
    }
}
```

What is printed?

A) MySQL
B) Oracle
C) Both
D) NoUniqueBeanDefinitionException

**Answer: A) MySQL**

Explanation: The qualifier selects MySQLRepository for constructor injection.

### Q25. Constructor injection with multiple dependencies

```java
@Component
class Address {
}

@Component
class Department {
}

@Service
class EmployeeService {

    private final Address address;
    private final Department department;

    EmployeeService(Address address, Department department) {
        this.address = address;
        this.department = department;
    }
}
```

Is this valid?

A) Yes
B) No, constructor can have only one dependency.
C) No, `@Autowired` is compulsory.
D) No, dependencies must be injected through setters.

**Answer: A) Yes**

Explanation: Spring resolves all constructor parameters from the container and injects the corresponding beans.

### Q26. Missing constructor dependency

```java
@Service
class EmployeeService {

    EmployeeService(EmployeeRepository repository) {
    }
}
```

EmployeeRepository is not registered as a bean. What happens?

A) EmployeeService is created with null.

B) Spring creates EmployeeRepository automatically.

C) EmployeeService creation fails.

D) Compilation error.

**Answer: C**

Explanation: Constructor injection requires Spring to resolve the mandatory repository dependency before creating the service.

### Q27. Constructor injection and final fields

```java
@Service
class EmployeeService {

    private final EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

Why is this a good design?

A) The dependency can be changed at any time.

B) The dependency is mandatory and cannot be reassigned after construction.

C) It disables the IoC container.

D) It creates a new repository for every method call.

**Answer: B**

Explanation: Constructor injection supports immutable dependency references and makes mandatory dependencies explicit.

### Q28. Constructor execution order

```java
@Component
class EmployeeRepository {

    EmployeeRepository() {
        System.out.println("Repository created");
    }
}

@Service
class EmployeeService {

    EmployeeService(EmployeeRepository repository) {
        System.out.println("Service created");
    }
}
```

Assuming normal eager singleton creation and no other dependencies, which order is correct?

A)

```text
Service created
Repository created
```

B)

```text
Repository created
Service created
```

C)

```text
Service created
```

D)

```text
Repository created
```

**Answer: B**

Explanation: Spring creates the required repository dependency before completing the EmployeeService construction.

### Q29. Constructor injection and circular dependency

```java
@Service
class EmployeeService {

    EmployeeService(EmployeeController controller) {
    }
}

@Controller
class EmployeeController {

    EmployeeController(EmployeeService service) {
    }
}
```

What is the likely result?

A) Both beans are created successfully.

B) Circular dependency error during bean creation.

C) EmployeeService is created twice.

D) Compilation error.

**Answer: B**

Explanation: Each constructor requires the other bean to be created first, creating an unresolvable constructor dependency cycle.

### Q30. Complete CRUD - constructor injection across three layers

```java
@Repository
class EmployeeRepository {

    void save() {
        System.out.println("Repository: Save employee");
    }
}

@Service
class EmployeeService {

    private final EmployeeRepository repository;

    EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    void addEmployee() {
        System.out.println("Service: Add employee");
        repository.save();
    }
}

@Controller
class EmployeeController {

    private final EmployeeService service;

    EmployeeController(EmployeeService service) {
        this.service = service;
    }

    void create() {
        System.out.println("Controller: Create employee");
        service.addEmployee();
    }
}
```

Assume all three classes are discovered by component scanning.

```java
EmployeeController controller =
    context.getBean(EmployeeController.class);

controller.create();
```

What is the output?

A)

```text
Repository: Save employee
Service: Add employee
Controller: Create employee
```

B)

```text
Controller: Create employee
Service: Add employee
Repository: Save employee
```

C)

```text
Service: Add employee
Controller: Create employee
Repository: Save employee
```

D) NoSuchBeanDefinitionException

**Answer: B**

Explanation: Execution flows from Controller to Service to Repository, with Spring injecting each layer's dependency through its constructor.

---

## Final comparison - three injection methods

| Feature | Field | Setter | Constructor |
| --- | --- | --- | --- |
| Injection location | Field | Setter method | Constructor |
| `@Autowired` | Required normally | Required normally | Optional for single constructor |
| `final` dependency | Not suitable | Not suitable | Supported |
| Mandatory dependency | Less explicit | Can be optional | Clearly enforced |
| Circular dependency | May sometimes be resolved | May sometimes be resolved | Constructor cycle fails |
| Recommended usage | Generally avoid | Optional dependencies | Mandatory dependencies |

## Most important points to memorize

1. Spring injects dependencies from the IoC container, not by automatically creating arbitrary objects using `new`.
2. A class must be registered as a bean using component scanning, `@Bean`, or another registration mechanism.
3. `@Autowired` works by type by default.
4. Multiple matching beans require `@Qualifier` or `@Primary` for a single-valued dependency.
5. A single constructor does not need `@Autowired`.
6. Constructor injection is generally preferred for mandatory dependencies.
7. Setter injection is useful when a dependency is optional or needs to be changed through a setter.
8. Field injection works with private fields but is harder to unit-test and does not support constructor-enforced immutability.
9. Missing required dependencies cause Spring bean creation failures.
10. In CRUD architecture, Controller depends on Service, and Service depends on Repository.

### ChatGPT

# Spring Autowiring - 30 More Code-Based MCQs (Set 2)

**Infosys assessment preparation:** These questions cover field, setter and constructor injection, `@Qualifier`, `@Primary`, bean scopes, dependency resolution, circular dependencies and CRUD service-layer scenarios.

### Q1. What will be the output?

```java
@Repository
class EmployeeRepository {
    void save() {
        System.out.println("Employee saved");
    }
}

@Service
class EmployeeService {
    @Autowired
    EmployeeRepository repository;

    void addEmployee() {
        repository.save();
    }
}
```

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

EmployeeService service = context.getBean(EmployeeService.class);
service.addEmployee();
```

Assume component scanning is configured correctly.

A) Compilation error
B) NullPointerException
C) Employee saved
D) NoSuchBeanDefinitionException

**Answer: C) Employee saved**

Explanation: Spring injects the `EmployeeRepository` bean into the service field.

---

### Q2. What happens when the following code executes?

```java
@Service
class ProductService {

    @Autowired
    ProductRepository repository;

    ProductService() {
        repository.save();
    }
}
```

A) Product saved
B) NullPointerException
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: B) NullPointerException**

Explanation: Field injection happens after object construction, so the repository is still null inside the constructor.

---

### Q3. What will be the output?

```java
@Repository
class UserRepository {
    void display() {
        System.out.println("User Repository");
    }
}

@Service
class UserService {

    private UserRepository repository;

    @Autowired
    public UserService(UserRepository repository) {
        this.repository = repository;
        System.out.println("Constructor called");
    }

    void execute() {
        repository.display();
    }
}
```

A)

```text
Constructor called
User Repository
```

B)

```text
User Repository
Constructor called
```

C) NullPointerException
D) Compilation error

**Answer: A**

Explanation: Spring resolves the constructor dependency before executing the service method.

---

### Q4. What happens here?

```java
@Repository
class OrderRepository {
}

@Service
class OrderService {

    @Autowired
    private OrderRepository repository;

    @Autowired
    public void setRepository(OrderRepository repository) {
        this.repository = repository;
    }
}
```

A) Two different repository beans are created
B) Same repository bean is injected through both injection points
C) Compilation error
D) Bean creation always fails

**Answer: B**

Explanation: Both injection points resolve the same singleton repository bean by default.

---

### Q5. What happens if two beans implement the same interface?

```java
interface PaymentRepository {
    void pay();
}

@Repository
class CashRepository implements PaymentRepository {
    public void pay() {}
}

@Repository
class CardRepository implements PaymentRepository {
    public void pay() {}
}

@Service
class PaymentService {

    @Autowired
    PaymentRepository repository;
}
```

A) CashRepository is selected automatically
B) CardRepository is selected automatically
C) NoUniqueBeanDefinitionException
D) NoSuchBeanDefinitionException

**Answer: C**

Explanation: Spring finds two candidates and cannot decide which implementation to inject.

---

### Q6. What will be injected?

```java
interface Notification {
    void send();
}

@Component
@Primary
class EmailNotification implements Notification {
    public void send() {
        System.out.println("Email");
    }
}

@Component
class SMSNotification implements Notification {
    public void send() {
        System.out.println("SMS");
    }
}

@Service
class NotificationService {

    @Autowired
    Notification notification;

    void notifyUser() {
        notification.send();
    }
}
```

A) SMS
B) Email
C) Both
D) Exception

**Answer: B) Email**

Explanation: `@Primary` makes `EmailNotification` the preferred candidate when resolving this dependency.

---

### Q7. What will be the output?

```java
@Component("mysql")
class MySQLRepository {
    void connect() {
        System.out.println("MySQL connected");
    }
}

@Component("oracle")
class OracleRepository {
    void connect() {
        System.out.println("Oracle connected");
    }
}

@Service
class DatabaseService {

    @Autowired
    @Qualifier("oracle")
    OracleRepository repository;

    void execute() {
        repository.connect();
    }
}
```

A) MySQL connected
B) Oracle connected
C) NoUniqueBeanDefinitionException
D) NullPointerException

**Answer: B) Oracle connected**

Explanation: `@Qualifier("oracle")` identifies the bean named `oracle`.

---

### Q8. What is the result?

```java
@Component
class AddressRepository {
}

@Service
class AddressService {

    private AddressRepository repository;

    @Autowired
    public void setRepository(AddressRepository repository) {
        this.repository = repository;
    }
}
```

A) Dependency is injected
B) Dependency remains null
C) Compilation error
D) NoSuchBeanDefinitionException

**Answer: A**

Explanation: Spring supports setter injection when the setter method is annotated with `@Autowired`.

---

### Q9. What happens?

```java
@Service
class EmployeeService {

    private final EmployeeRepository repository;

    @Autowired
    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

A) Compilation error
B) Constructor injection works
C) Final fields cannot be injected
D) Repository remains null

**Answer: B**

Explanation: Constructor injection supports `final` fields because the dependency is assigned during object construction.

---

### Q10. What happens if the required dependency is missing?

```java
@Service
class EmployeeService {

    @Autowired
    EmployeeRepository repository;
}
```

Assume no `EmployeeRepository` bean exists.

A) Repository is automatically created
B) Repository becomes null
C) Bean creation fails
D) Spring ignores the annotation

**Answer: C**

Explanation: Required autowiring is enabled by default, so a missing dependency causes bean creation failure.

---

## Setter and constructor injection

### Q11. What will be printed?

```java
@Repository
class BookRepository {
    void save() {
        System.out.println("Saving book");
    }
}

@Service
class BookService {

    private BookRepository repository;

    @Autowired
    public void setRepository(BookRepository repository) {
        this.repository = repository;
        System.out.println("Setter executed");
    }

    void addBook() {
        repository.save();
    }
}
```

A)

```text
Saving book
Setter executed
```

B)

```text
Setter executed
Saving book
```

C) NullPointerException
D) Compilation error

**Answer: B**

Explanation: Spring invokes the autowired setter during bean initialization before the application calls `addBook()`.

---

### Q12. What will happen?

```java
@Service
class CustomerService {

    private CustomerRepository repository;

    public CustomerService(CustomerRepository repository) {
        this.repository = repository;
    }
}
```

Assume `CustomerService` has exactly one constructor and the repository is a Spring bean.

A) Constructor injection works
B) NoSuchBeanDefinitionException
C) Compilation error
D) Autowired annotation is mandatory

**Answer: A**

Explanation: Since Spring Framework 4.3, `@Autowired` is not required on a class's only constructor.

---

### Q13. What is the issue?

```java
@Service
class AccountService {

    private AccountRepository repository;

    public AccountService() {
    }

    public AccountService(AccountRepository repository) {
        this.repository = repository;
    }
}
```

Assume both constructors are present and neither is annotated.

A) Spring always selects the parameterized constructor
B) Spring automatically injects both constructors
C) Spring does not automatically select the parameterized constructor for injection
D) Compilation error

**Answer: C**

Explanation: With multiple constructors, do not assume Spring will choose the parameterized constructor; explicitly configure the injection constructor.

---

### Q14. What will be printed?

```java
@Repository
class StudentRepository {
    void display() {
        System.out.println("Student repository");
    }
}

@Service
class StudentService {

    private StudentRepository repository;

    @Autowired
    public StudentService(StudentRepository repository) {
        this.repository = repository;
        System.out.println("Service created");
    }
}
```

A) Student repository
B) Service created
C) Both messages
D) Compilation error

**Answer: B**

Explanation: Only the constructor's print statement executes because `display()` is never called.

---

### Q15. What is the output?

```java
@Repository
class EmployeeRepository {
    void delete() {
        System.out.println("Employee deleted");
    }
}

@Service
class EmployeeService {

    private EmployeeRepository repository;

    @Autowired
    public void inject(EmployeeRepository repository) {
        this.repository = repository;
    }

    void deleteEmployee() {
        repository.delete();
    }
}
```

A) Employee deleted
B) NullPointerException
C) Compilation error
D) BeanNotOfRequiredTypeException

**Answer: A**

Explanation: Spring injects the repository through the annotated method before the service method is called.

---

### Q16. Which statement is correct?

```java
@Service
class ProductService {

    @Autowired(required = false)
    ProductRepository repository;

    void execute() {
        if (repository != null) {
            System.out.println("Repository available");
        } else {
            System.out.println("Repository unavailable");
        }
    }
}
```

Assume `ProductRepository` is not registered as a bean.

A) Bean creation necessarily fails
B) Repository remains null
C) Compilation error
D) Spring creates the repository automatically

**Answer: B**

Explanation: `required=false` makes this field injection optional, so the missing dependency does not cause a required-dependency failure.

---

### Q17. What will happen?

```java
@Component
class Engine {
}

@Component
class Car {

    private Engine engine;

    @Autowired
    public void setEngine(Engine engine) {
        this.engine = engine;
    }

    void start() {
        System.out.println(engine != null);
    }
}
```

A) false
B) true
C) NullPointerException
D) Compilation error

**Answer: B) true**

Explanation: Spring injects the `Engine` bean through the setter before `start()` is invoked.

---

### Q18. Which injection type is best suited for a mandatory dependency?

A) Field injection
B) Constructor injection
C) Static injection
D) No injection

**Answer: B**

Explanation: Constructor injection makes mandatory dependencies explicit and allows them to be stored in final fields.

---

### Q19. What is the output?

```java
@Repository
class CartRepository {
    void save() {
        System.out.println("Cart saved");
    }
}

@Service
class CartService {

    private CartRepository repository;

    @Autowired
    public CartService(CartRepository repository) {
        this.repository = repository;
    }

    public void add() {
        repository.save();
    }
}
```

A) Cart saved
B) NullPointerException
C) Compilation error
D) NoUniqueBeanDefinitionException

**Answer: A**

Explanation: The repository is passed through the service constructor by Spring.

---

### Q20. What happens when a constructor dependency is missing?

```java
@Service
class InvoiceService {

    private final InvoiceRepository repository;

    public InvoiceService(InvoiceRepository repository) {
        this.repository = repository;
    }
}
```

Assume there is no `InvoiceRepository` bean.

A) Service is created with null
B) Spring creates an empty repository
C) Service bean creation fails
D) Compilation error

**Answer: C**

Explanation: Constructor injection requires Spring to resolve the dependency before creating the service bean.

---

## CRUD and layered architecture

### Q21. What will be the output?

```java
@Repository
class EmployeeRepository {

    void update(int id) {
        System.out.println("Updated employee " + id);
    }
}

@Service
class EmployeeService {

    @Autowired
    EmployeeRepository repository;

    void updateEmployee(int id) {
        repository.update(id);
    }
}
```

```java
service.updateEmployee(101);
```

A) Updated employee 101
B) Updated employee 0
C) NullPointerException
D) Compilation error

**Answer: A**

Explanation: The service delegates the update operation to its injected repository.

---

### Q22. Identify the injection type.

```java
@Service
class EmployeeService {

    private EmployeeRepository repository;

    @Autowired
    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }
}
```

A) Field injection
B) Setter injection
C) Constructor injection
D) Manual injection

**Answer: C**

Explanation: The dependency is supplied through the class constructor.

---

### Q23. What will be the output?

```java
@Repository
class EmployeeRepository {

    void findById(int id) {
        System.out.println("Finding employee " + id);
    }
}

@Service
class EmployeeService {

    private EmployeeRepository repository;

    @Autowired
    public void setRepository(EmployeeRepository repository) {
        this.repository = repository;
    }

    void getEmployee(int id) {
        repository.findById(id);
    }
}
```

```java
service.getEmployee(25);
```

A) Finding employee 25
B) Finding employee 0
C) NullPointerException
D) Compilation error

**Answer: A**

Explanation: The service uses its setter-injected repository to perform the read operation.

---

### Q24. What is the purpose of this design?

```java
@RestController
class EmployeeController {

    @Autowired
    EmployeeService service;

    @PostMapping("/employees")
    public String addEmployee() {
        service.addEmployee();
        return "Added";
    }
}

@Service
class EmployeeService {

    @Autowired
    EmployeeRepository repository;

    void addEmployee() {
        repository.save();
    }
}

@Repository
class EmployeeRepository {

    void save() {
        System.out.println("Saved to database");
    }
}
```

A) Controller directly creates repository
B) Controller depends on service, service depends on repository
C) Repository depends on controller
D) All classes are independent

**Answer: B**

Explanation: Dependency injection connects the controller, service and repository layers without manually creating their dependencies.

---

### Q25. What will be printed?

```java
@Repository
class EmployeeRepository {
    void delete(int id) {
        System.out.println("Deleted " + id);
    }
}

@Service
class EmployeeService {

    private final EmployeeRepository repository;

    public EmployeeService(EmployeeRepository repository) {
        this.repository = repository;
    }

    void remove(int id) {
        repository.delete(id);
    }
}
```

```java
service.remove(200);
```

A) Deleted 200
B) Deleted 0
C) NullPointerException
D) Compilation error

**Answer: A**

Explanation: Constructor injection provides the repository, and the service delegates deletion to it.

---

### Q26. What happens in this scenario?

```java
@Service
class EmployeeService {

    @Autowired
    EmployeeRepository repository;
}

@Repository
class EmployeeRepository {
}
```

Assume component scanning includes both classes.

A) Both are registered as beans
B) Only EmployeeService is registered
C) Only EmployeeRepository is registered
D) Neither is registered

**Answer: A**

Explanation: Component scanning detects both stereotype-annotated classes and registers them as Spring beans.

---

### Q27. What happens when two service beans depend on the same singleton repository?

```java
@Repository
class EmployeeRepository {
}

@Service
class EmployeeServiceA {

    @Autowired
    EmployeeRepository repository;
}

@Service
class EmployeeServiceB {

    @Autowired
    EmployeeRepository repository;
}
```

A) Two repository instances are always created
B) Both services receive the same singleton repository instance
C) Repository is not injected
D) Application fails

**Answer: B**

Explanation: Spring beans use singleton scope by default, so both services receive the same repository bean.

---

### Q28. What happens if the repository uses prototype scope?

```java
@Repository
@Scope("prototype")
class EmployeeRepository {
}

@Service
class EmployeeService {

    @Autowired
    EmployeeRepository repository;
}
```

A) A new repository instance is created every time the service method is called
B) A prototype repository is obtained when the service is created and injected
C) Repository injection is disabled
D) Compilation error

**Answer: B**

Explanation: Prototype dependencies injected into a singleton are resolved when the singleton is created; ordinary method calls do not automatically obtain new instances.

---

### Q29. What is the problem with this code?

```java
@Service
class EmployeeService {

    @Autowired
    DepartmentService departmentService;
}

@Service
class DepartmentService {

    @Autowired
    EmployeeService employeeService;
}
```

A) Both beans are always created successfully
B) Circular dependency exists
C) Compilation error
D) NoSuchBeanDefinitionException because services cannot depend on services

**Answer: B**

Explanation: Each service requires the other, creating a circular dependency that Spring cannot resolve through constructor injection and that may also fail with field or setter injection depending on configuration and proxying.

---

### Q30. What will be the output?

```java
@Repository
class StudentRepository {

    void save() {
        System.out.println("Repository: Save student");
    }
}

@Service
class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    void register() {
        System.out.println("Service: Register student");
        repository.save();
    }
}

@RestController
class StudentController {

    @Autowired
    StudentService service;

    @PostMapping("/students")
    public void addStudent() {
        System.out.println("Controller: Add student");
        service.register();
    }
}
```

When `/students` is invoked, what is printed?

A)

```text
Repository: Save student
Service: Register student
Controller: Add student
```

B)

```text
Controller: Add student
Service: Register student
Repository: Save student
```

C)

```text
Service: Register student
Controller: Add student
Repository: Save student
```

D) NullPointerException

**Answer: B**

Explanation: The controller calls the service, which then calls the repository, following the standard layered architecture.

---

## Quick revision: injection concepts

| Injection type | Where `@Autowired` is placed | Main point |
| --- | --- | --- |
| Field | Instance variable | Simple, but difficult to unit test without Spring |
| Setter | Setter method | Useful for optional or changeable dependencies |
| Constructor | Constructor | Best for mandatory dependencies |

**Important assessment points:**

1. `@Autowired` is not required on a single constructor.
2. `@Qualifier` selects a particular bean among multiple candidates.
3. `@Primary` establishes a preferred candidate.
4. Default bean scope is singleton.
5. Prototype dependencies injected into singleton beans are not recreated on every method call.
6. Field injection occurs after object construction.
7. Constructor injection supports `final` fields.
8. Circular dependencies are especially problematic with constructor injection.

### ChatGPT

# Spring ORM vs Spring Data JPA - 30 Code-Based MCQs

**Infosys assessment preparation**

### Q1. Which statement correctly differentiates Spring ORM and Spring Data JPA?

A) Spring ORM is a database, whereas Spring Data JPA is an ORM framework.

B) Spring ORM integrates ORM technologies such as Hibernate with Spring, whereas Spring Data JPA simplifies repository implementation using interfaces.

C) Both are JDBC drivers.

D) Spring Data JPA does not support CRUD operations.

**Answer: B**

---

### Q2. Consider the following Spring ORM repository implementation:

```java
@Repository
public class EmployeeRepository {

    @Autowired
    private SessionFactory sessionFactory;

    public void save(Employee employee) {
        Session session = sessionFactory.getCurrentSession();
        session.persist(employee);
    }
}
```

Which object is used to perform database operations?

A) EntityManager
B) Session
C) JdbcTemplate
D) JpaRepository

**Answer: B**

---

### Q3. Consider the following Spring Data JPA repository:

```java
@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Integer> {
}
```

Which CRUD method is inherited?

A) save()
B) persist()
C) create()
D) insert()

**Answer: A**

---

### Q4. Which method is commonly used to retrieve an employee by ID using Spring Data JPA?

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Integer> {
}
```

A) findById(101)
B) getByPrimaryKey(101)
C) selectById(101)
D) retrieve(101)

**Answer: A**

---

### Q5. What is the return type of `findById()` in Spring Data JPA?

```java
Optional<Employee> employee =
    repository.findById(101);
```

A) Employee
B) List

### ChatGPT

# Spring ORM vs Spring Data JPA - 30 More Code-Based MCQs (Set 2)

**Infosys assessment preparation | CRUD operations | Hibernate | EntityManager | JpaRepository | JPQL | Transactions**

### Q1. What is the output?

```java
@Repository
class EmployeeRepository {

    @PersistenceContext
    EntityManager em;

    public void save(Employee employee) {
        em.persist(employee);
        System.out.println("Employee persisted");
    }
}
```

A) Employee updated
B) Employee persisted
C) Employee deleted
D) Compilation error

**Answer: B**

### Q2. What does `SessionFactory` represent in Spring ORM with Hibernate?

```java
@Autowired
SessionFactory sessionFactory;

public void save(Employee employee) {
    Session session = sessionFactory.openSession();
    session.save(employee);
}
```

A) Factory used to create Hibernate Session objects
B) Factory used to create Spring Controllers
C) JPA repository interface
D) Database table

**Answer: A**

### Q3. Which method is used to retrieve an entity using Hibernate Session?

```java
Session session = sessionFactory.getCurrentSession();

Employee employee = session.________(Employee.class, 10);
```

A) findAll
B) get
C) save
D) deleteAll

**Answer: B**

### Q4. What is the result?

```java
@Repository
interface EmployeeRepository
        extends CrudRepository<Employee, Integer> {
}
```

Which method is available?

A) save(employee)
B) persist(employee)
C) openSession()
D) createQuery()

**Answer: A**

### Q5. What is the return type of `findAll()` in `JpaRepository`?

```java
List<Employee> employees = repository.findAll();
```

A) Employee
B) Optional

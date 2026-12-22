> https://chatgpt.com/c/6ac66d51-37b8-83e8-82b0-c664fafbe581

# Explain Java Regex Basics

### User

explain me regular expression java from basic to advanced only using matches no regex library functions

### ChatGPT

Absolutely. We’ll learn **Java Regular Expressions from basic → advanced**, but with one strict rule:

> **We will use only `String.matches(regex)` for testing.**  
> No `Pattern`, `Matcher`, `find()`, `replaceAll()`, `split()`, etc.

The goal is to understand the **regex itself**, not memorize random patterns.

---

# 1. What is a Regular Expression?

A **regular expression (regex)** is a pattern used to describe what a string should look like.

For example:

```java
String s = "12345";

System.out.println(s.matches("[0-9]+"));
```

Output:

```text
true
```

`[0-9]+` means:

- `[0-9]` → any digit from 0 to 9
- `+` → one or more times

So:

```text
12345 → matches
123a5 → doesn't match
abc   → doesn't match
```

---

# 2. Important: `matches()` checks the WHOLE string

This is extremely important.

```java
"12345".matches("[0-9]+")
```

`true`

But:

```java
"abc123".matches("[0-9]+")
```

`false`

Because the **entire string** must satisfy the regex.

Think of:

```java
string.matches(regex)
```

as:

> "Does this entire string follow this pattern?"

You don't need `^` and `$` just to force whole-string matching when using `String.matches()`.

---

# 3. Basic Regex Symbols

Start with these:

| Regex | Meaning |
| --- | --- |
| `a` | exactly `a` |
| `[abc]` | a, b, or c |
| `[^abc]` | anything except a, b, c |
| `[a-z]` | lowercase a-z |
| `[A-Z]` | uppercase A-Z |
| `[0-9]` | digit |
| `.` | any character |
| `\d` | digit |
| `\D` | non-digit |
| `\s` | whitespace |
| `\S` | non-whitespace |
| `\w` | word character |
| `\W` | non-word character |

Let's go one by one.

---

# 4. Literal Characters

```java
System.out.println("cat".matches("cat"));
```

Output:

```text
true
```

The regex:

```text
cat
```

means exactly:

```text
c → a → t
```

Therefore:

```java
"cat".matches("cat")      // true
"cats".matches("cat")     // false
"Cat".matches("cat")      // false
"dog".matches("cat")      // false
```

Regex is **case-sensitive**.

---

# 5. Character Class `[ ]`

Suppose you want:

> One character which can be `a`, `b`, or `c`.

Use:

```regex
[abc]
```

Example:

```java
System.out.println("a".matches("[abc]"));
System.out.println("b".matches("[abc]"));
System.out.println("d".matches("[abc]"));
```

Output:

```text
true
true
false
```

### Important

```regex
[abc]
```

means:

> ONE character from a/b/c

It does NOT mean `"abc"`.

So:

```java
"abc".matches("[abc]")
```

is:

```text
false
```

because `[abc]` represents only **one character**.

---

# 6. Character Ranges

Instead of writing:

```regex
[abcdefghijklmnopqrstuvwxyz]
```

we can write:

```regex
[a-z]
```

Example:

```java
System.out.println("a".matches("[a-z]"));
System.out.println("m".matches("[a-z]"));
System.out.println("Z".matches("[a-z]"));
```

Output:

```text
true
true
false
```

Similarly:

```regex
[A-Z]
```

uppercase.

```regex
[0-9]
```

digits.

You can combine them:

```regex
[a-zA-Z0-9]
```

means:

> lowercase OR uppercase OR digit.

Example:

```java
"7".matches("[a-zA-Z0-9]")   // true
"A".matches("[a-zA-Z0-9]")   // true
"z".matches("[a-zA-Z0-9]")   // true
"@".matches("[a-zA-Z0-9]")   // false
```

---

# 7. Negated Character Class `[^ ]`

`^` inside `[ ]` means **NOT**.

```regex
[^0-9]
```

means:

> Any character that is NOT a digit.

Example:

```java
System.out.println("a".matches("[^0-9]"));
System.out.println("7".matches("[^0-9]"));
```

Output:

```text
true
false
```

Another example:

```regex
[^aeiou]
```

means:

> Any character except a, e, i, o, u.

---

# 8. Dot `.`

`.` means:

> Any single character.

Example:

```java
System.out.println("a".matches("."));
System.out.println("7".matches("."));
System.out.println("@".matches("."));
```

All are:

```text
true
```

But:

```java
"ab".matches(".")
```

is:

```text
false
```

because `.` represents only **one character**.

---

# 9. Predefined Character Classes

Java regex provides shortcuts.

## `\d`

Digit:

```regex
\d
```

Equivalent to approximately:

```regex
[0-9]
```

Example:

```java
"5".matches("\\d")
```

Notice something VERY important.

In Java:

```java
"\\d"
```

is required.

Why?

Because Java itself uses `\` as an escape character.

So there are two levels:

```text
Java string:
"\\d"

Regex received:
\d
```

---

# 10. Java Escape vs Regex Escape

This is one of the most important things to understand.

Suppose regex is:

```regex
\d+
```

In Java:

```java
"\\d+"
```

Example:

```java
System.out.println("12345".matches("\\d+"));
```

Output:

```text
true
```

Similarly:

| Regex | Java String |
| --- | --- |
| `\d` | `"\\d"` |
| `\D` | `"\\D"` |
| `\s` | `"\\s"` |
| `\S` | `"\\S"` |
| `\w` | `"\\w"` |
| `\W` | `"\\W"` |

Remember:

> **What you write in Java is not always exactly what the regex engine receives.**

---

# 11. `\D`

`\D` means:

> NOT a digit.

```java
"a".matches("\\D")    // true
"5".matches("\\D")    // false
```

---

# 12. `\s`

Whitespace.

Examples:

```java
" ".matches("\\s")
"\t".matches("\\s")
```

can match whitespace characters.

---

# 13. `\S`

Non-whitespace.

```java
"a".matches("\\S")    // true
" ".matches("\\S")    // false
```

---

# 14. `\w`

Word character.

In Java regex, this generally represents:

```text
[a-zA-Z_0-9]
```

Example:

```java
"a".matches("\\w")   // true
"7".matches("\\w")   // true
"_".matches("\\w")   // true
"@".matches("\\w")   // false
```

---

# 15. `\W`

NOT a word character.

```java
"@".matches("\\W")   // true
"a".matches("\\W")   // false
```

---

# 16. Quantifiers

Now we get to the most important part.

Quantifiers tell regex:

> **How many times can the previous pattern occur?**

Main quantifiers:

| Quantifier | Meaning |
| --- | --- |
| `*` | 0 or more |
| `+` | 1 or more |
| `?` | 0 or 1 |
| `{n}` | exactly n |
| `{n,}` | at least n |
| `{n,m}` | between n and m |

---

# 17. `*` - Zero or More

```regex
a*
```

Means:

> zero or more `a`s.

Therefore:

```text
""
"a"
"aa"
"aaa"
"aaaa"
```

all match.

Example:

```java
"".matches("a*")       // true
"a".matches("a*")      // true
"aaaa".matches("a*")   // true
"b".matches("a*")      // false
```

---

# 18. `+` - One or More

```regex
a+
```

Means:

> at least one `a`.

```java
"a".matches("a+")       // true
"aaa".matches("a+")     // true
"".matches("a+")        // false
"b".matches("a+")       // false
```

This is commonly used for numbers:

```java
"12345".matches("\\d+")
```

---

# 19. `?` - Zero or One

```regex
a?
```

Means:

> `a` may occur zero or one time.

Therefore:

```text
""     → true
"a"    → true
"aa"   → false
```

---

# 20. `{n}`

Exactly `n` occurrences.

```regex
\d{5}
```

means:

> exactly 5 digits.

```java
"12345".matches("\\d{5}")   // true
"123".matches("\\d{5}")     // false
"123456".matches("\\d{5}")  // false
```

---

# 21. `{n,}`

At least `n`.

```regex
\d{5,}
```

means:

> 5 or more digits.

```java
"12345".matches("\\d{5,}")       // true
"123456789".matches("\\d{5,}")   // true
"1234".matches("\\d{5,}")        // false
```

---

# 22. `{n,m}`

Between `n` and `m`.

```regex
\d{3,5}
```

means:

> 3 to 5 digits.

```java
"123".matches("\\d{3,5}")       // true
"1234".matches("\\d{3,5}")      // true
"12345".matches("\\d{3,5}")     // true
"12".matches("\\d{3,5}")        // false
"123456".matches("\\d{3,5}")    // false
```

---

# 23. Combining Character Classes + Quantifiers

Now things become useful.

### Only lowercase letters

```regex
[a-z]+
```

Java:

```java
"hello".matches("[a-z]+")
```

### Only uppercase letters

```java
"HELLO".matches("[A-Z]+")
```

### Only letters

```java
"Hello".matches("[a-zA-Z]+")
```

### Only numbers

```java
"123456".matches("\\d+")
```

### Exactly 10 digits

```java
"9876543210".matches("\\d{10}")
```

---

# 24. Multiple Parts

Suppose you want:

> 3 letters followed by 4 digits.

Regex:

```regex
[A-Za-z]{3}\d{4}
```

Java:

```java
"ABC1234".matches("[A-Za-z]{3}\\d{4}")
```

Break it down:

```text
[A-Za-z]   → letter
{3}        → exactly 3

\d         → digit
{4}        → exactly 4
```

So:

```text
ABC1234
^^^
letters

    ^^^^
    digits
```

---

# 25. Concatenation

When regex parts are placed next to each other, they must occur in sequence.

```regex
abc\d+
```

means:

```text
abc
+
one or more digits
```

Examples:

```java
"abc123".matches("abc\\d+")   // true
"abc1".matches("abc\\d+")     // true
"123abc".matches("abc\\d+")   // false
"abc".matches("abc\\d+")      // false
```

---

# 26. OR - `|`

`|` means **OR**.

```regex
cat|dog
```

means:

> cat OR dog.

```java
"cat".matches("cat|dog")   // true
"dog".matches("cat|dog")   // true
"cow".matches("cat|dog")   // false
```

---

# 27. Grouping `( )`

Parentheses create a group.

Suppose:

```regex
(cat|dog)
```

means:

> either cat or dog.

Now:

```regex
(cat|dog)+
```

means:

> one or more occurrences of `cat` or `dog`.

Examples:

```java
"cat".matches("(cat|dog)+")       // true
"dog".matches("(cat|dog)+")       // true
"catdog".matches("(cat|dog)+")    // true
"dogcat".matches("(cat|dog)+")    // true
"catcat".matches("(cat|dog)+")    // true
```

---

# 28. Why Grouping Is Important

Compare:

```regex
cat+
```

This means:

```text
ca + ttt...
```

because `+` applies only to `t`.

But:

```regex
(cat)+
```

means:

```text
cat
cat
cat
...
```

So:

```java
"catcat".matches("cat+")      // false
"catcat".matches("(cat)+")    // true
```

This is a very important regex concept:

> **A quantifier applies to the immediately preceding element/group.**

---

# 29. Optional Parts

Suppose a number may optionally start with `+`.

```regex
\+?\d+
```

Java:

```java
"12345".matches("\\+?\\d+")
```

true.

And:

```java
"+12345".matches("\\+?\\d+")
```

true.

Why?

```text
\+?     → optional +
\d+     → one or more digits
```

---

# 30. Special Characters

Some characters have special meanings:

```text
. * + ? ^ $ ( ) [ ] { } |
```

If you want to match them literally, you generally need to escape them.

For example, literal dot:

```regex
\.
```

Java:

```java
".".matches("\\.")
```

Output:

```text
true
```

Without escaping:

```java
".".matches(".")
```

also returns true, but for a different reason: `.` means any character.

---

# 31. Matching a Decimal Number

Suppose:

> one or more digits, followed optionally by `.`, followed by one or more digits.

A simple pattern:

```regex
\d+(\.\d+)?
```

Java:

```java
System.out.println("123".matches("\\d+(\\.\\d+)?"));
System.out.println("123.45".matches("\\d+(\\.\\d+)?"));
System.out.println("123.".matches("\\d+(\\.\\d+)?"));
```

Output:

```text
true
true
false
```

Breakdown:

```text
\d+
```

one or more digits.

Then:

```text
(\.\d+)?
```

optional decimal portion.

Inside:

```text
\.
```

literal dot.

```text
\d+
```

one or more digits.

---

# 32. Character Classes vs Groups

This is extremely important.

### Character class

```regex
[abc]
```

means:

> one character: a OR b OR c.

### Group

```regex
(abc)
```

means:

> the sequence `abc`.

Compare:

```java
"a".matches("[abc]")       // true
"abc".matches("[abc]")     // false
```

while:

```java
"abc".matches("(abc)")     // true
"a".matches("(abc)")       // false
```

---

# 33. Anchors `^` and `$`

Normally with:

```java
String.matches()
```

the entire string must match anyway.

But you should understand anchors because they're fundamental regex concepts.

```regex
^
```

means beginning.

```regex
$
```

means end.

Example:

```regex
^abc$
```

means:

> string starts with abc and ends after abc.

With `matches()`, this is generally redundant:

```java
"abc".matches("^abc$")
```

because:

```java
"abc".matches("abc")
```

already checks the whole string.

---

# 34. Negative Character Classes vs Negative Lookahead

These are VERY different.

### Negative character class

```regex
[^0-9]
```

means:

> current character is not a digit.

### Negative lookahead

```regex
(?!...)
```

means:

> the upcoming characters must NOT match the specified pattern.

Lookaheads are an advanced topic.

---

# 35. Lookahead

Suppose we want:

> Password must contain at least one digit.

We can use:

```regex
(?=.*\d).*
```

But let's understand it rather than memorize it.

```text
(?=...)
```

is a **positive lookahead**.

It checks something without consuming it.

For example:

```regex
(?=.*\d)
```

means:

> Somewhere ahead, there must be a digit.

Then:

```regex
.*
```

allows the rest of the characters.

So:

```java
"abc1".matches("(?=.*\\d).*")
```

returns:

```text
true
```

while:

```java
"abcd".matches("(?=.*\\d).*")
```

returns:

```text
false
```

---

# 36. Password Validation

Now we can combine concepts.

Suppose password requirements are:

- minimum 8 characters
- at least one digit
- at least one uppercase letter
- at least one lowercase letter

Regex:

```regex
(?=.*[A-Z])(?=.*[a-z])(?=.*\d).{8,}
```

Java:

```java
String password = "Hello123";

System.out.println(
    password.matches("(?=.*[A-Z])(?=.*[a-z])(?=.*\\d).{8,}")
);
```

Output:

```text
true
```

Breakdown:

```text
(?=.*[A-Z])
```

at least one uppercase.

```text
(?=.*[a-z])
```

at least one lowercase.

```text
(?=.*\d)
```

at least one digit.

```text
.{8,}
```

at least 8 characters.

---

# 37. Adding Special Character

Requirement:

> At least one special character.

We can add:

```regex
(?=.*[^a-zA-Z0-9])
```

So:

```java
String regex =
    "(?=.*[A-Z])" +
    "(?=.*[a-z])" +
    "(?=.*\\d)" +
    "(?=.*[^a-zA-Z0-9])" +
    ".{8,}";

System.out.println("Hello@123".matches(regex));
```

---

# 38. Negative Lookahead

Suppose:

> String must NOT contain `abc`.

We can use:

```regex
(?!.*abc).*
```

Java:

```java
"hello".matches("(?!.*abc).*")
```

true.

But:

```java
"helloabc".matches("(?!.*abc).*")
```

false.

Breakdown:

```text
(?!.*abc)
```

means:

> It must NOT be possible to find `abc`.

---

# 39. Positive Lookahead vs Negative Lookahead

| Regex | Meaning |
| --- | --- |
| `(?=...)` | must contain/match |
| `(?!...)` | must NOT contain/match |

Example:

```regex
(?=.*\d)
```

At least one digit.

```regex
(?!.*\d)
```

No digit.

---

# 40. Multiple Conditions

Suppose:

> Username must:
> 
> - contain only letters and digits
> - be 5-12 characters
> - contain at least one digit

Regex:

```regex
(?=.*\d)[A-Za-z0-9]{5,12}
```

Java:

```java
System.out.println(
    "Sai123".matches("(?=.*\\d)[A-Za-z0-9]{5,12}")
);
```

---

# 41. Email - Basic Regex

A simple educational email regex:

```regex
[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}
```

Java:

```java
String email =
    "sai123@gmail.com";

System.out.println(
    email.matches("[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}")
);
```

Breakdown:

```text
[A-Za-z0-9._%+-]+
```

username.

```text
@
```

literal @.

```text
[A-Za-z0-9.-]+
```

domain.

```text
\.
```

literal dot.

```text
[A-Za-z]{2,}
```

TLD with at least 2 letters.

This is a **practical simplified validator**, not a complete formal RFC email grammar.

---

# 42. Indian Mobile Number

Basic 10-digit Indian mobile number beginning with 6-9:

```regex
[6-9]\d{9}
```

Java:

```java
System.out.println(
    "9876543210".matches("[6-9]\\d{9}")
);
```

Breakdown:

```text
[6-9]
```

first digit 6, 7, 8, or 9.

```text
\d{9}
```

remaining 9 digits.

Total:

```text
1 + 9 = 10 digits
```

---

# 43. PIN Code

Indian PIN code:

```regex
[1-9]\d{5}
```

Java:

```java
"600001".matches("[1-9]\\d{5}")
```

true.

Why not:

```regex
\d{6}
```

?

Because this would allow:

```text
000001
```

while an Indian PIN code doesn't start with zero.

---

# 44. Date Pattern

For a simple `DD-MM-YYYY` structure:

```regex
\d{2}-\d{2}-\d{4}
```

Java:

```java
"07-10-2026".matches("\\d{2}-\\d{2}-\\d{4}")
```

true.

But notice:

```text
99-99-9999
```

also matches.

Why?

Because our regex checks **format**, not whether the date is actually valid.

Regex is not always the right tool for semantic validation.

---

# 45. Restricting Date Day

A more restrictive day:

```regex
(0[1-9]|[12]\d|3[01])
```

means:

```text
01-09
10-29
30-31
```

Month:

```regex
(0[1-9]|1[0-2])
```

Then:

```regex
(0[1-9]|[12]\d|3[01])-(0[1-9]|1[0-2])-\d{4}
```

Java:

```java
String regex =
    "(0[1-9]|[12]\\d|3[01])-(0[1-9]|1[0-2])-\\d{4}";

System.out.println(
    "07-10-2026".matches(regex)
);
```

This still doesn't account for month lengths/leap years perfectly. For actual date validation, use Java's date/time API rather than trying to make regex do everything.

---

# 46. Greedy Quantifiers

This is an advanced concept.

Quantifiers such as:

```text
*
+
?
{n,m}
```

are generally **greedy**.

They try to consume as much as possible while still allowing the overall regex to match.

For example:

```regex
a.*
```

means:

```text
a
+
zero or more characters
```

When using `matches()`, the entire string still needs to be matched.

---

# 47. Lazy Quantifiers

You can make a quantifier lazy:

```text
*?
+?
??
{n,m}?
```

For example:

```regex
a.*?b
```

means:

> Start with `a`, consume as little as possible until `b`.

However, **lazy vs greedy becomes much more important with `Matcher.find()` and substring extraction**.

Since we're restricting ourselves to `matches()`, you mainly need to understand the concept rather than rely on it heavily.

---

# 48. Backreferences - Advanced

Regex can remember a previously captured group.

Example:

```regex
([a-z]+)\1
```

Conceptually:

```text
([a-z]+)
```

captures some letters.

```text
\1
```

means:

> Match the exact same text captured by group 1 again.

This is an advanced regex feature.

However, Java string escaping becomes important again.

For example, regex:

```regex
([a-z]+)\1
```

needs a Java representation along the lines of:

```java
"([a-z]+)\\1"
```

But be careful: because `[a-z]+` is greedy, understanding exactly how the engine partitions the text is important.

---

# 49. Non-Capturing Groups

Normally:

```regex
(abc)
```

is a capturing group.

You can create a non-capturing group:

```regex
(?:abc)
```

It groups the expression without creating a capture group.

For example:

```regex
(?:cat|dog)+
```

means:

> one or more `cat` or `dog`.

For simple `matches()` validation, capturing isn't necessary unless you're using backreferences or a `Matcher`.

---

# 50. Atomic Groups - Very Advanced

Java regex also supports atomic grouping:

```regex
(?>...)
```

An atomic group tells the regex engine not to backtrack inside that group after it has matched.

This is mainly relevant for:

- performance
- controlling catastrophic backtracking
- advanced regex engine behavior

You probably won't need this for normal Java training/exam questions.

---

# 51. The Most Important Regex Building Blocks

You can solve a huge number of problems with these:

### Character classes

```text
[a-z]
[A-Z]
[0-9]
[a-zA-Z]
[a-zA-Z0-9]
[^0-9]
```

### Shortcuts

```text
\d
\D
\s
\S
\w
\W
```

### Quantifiers

```text
*
+
?
{n}
{n,}
{n,m}
```

### Structure

```text
abc
(abc)
(?:abc)
a|b
```

### Special

```text
.
\.
\+
\?
```

### Lookarounds

```text
(?=...)
(?!...)
```

### Anchors

```text
^
$
```

---

# 52. How to Build a Regex - The Method

Don't try to memorize complete regexes.

Instead, break the requirement into pieces.

Suppose question:

> Validate a username containing 6-12 alphanumeric characters and at least one digit.

### Step 1 - allowed characters

```regex
[A-Za-z0-9]
```

### Step 2 - length

```regex
[A-Za-z0-9]{6,12}
```

### Step 3 - must contain digit

```regex
(?=.*\d)
```

### Step 4 - combine

```regex
(?=.*\d)[A-Za-z0-9]{6,12}
```

### Step 5 - convert to Java

```java
username.matches("(?=.*\\d)[A-Za-z0-9]{6,12}")
```

That's the correct way to learn regex.

---

# 53. Regex Difficulty Roadmap

I recommend learning in this exact order:

### Level 1 - Foundation

```text
literal characters
[abc]
[a-z]
[A-Z]
[0-9]
[^abc]
.
```

### Level 2 - Shortcuts

```text
\d
\D
\s
\S
\w
\W
```

### Level 3 - Quantifiers

```text
*
+
?
{n}
{n,}
{n,m}
```

### Level 4 - Combining

```text
abc\d+
[A-Z]\d{3}
```

### Level 5 - OR and groups

```text
|
()
```

### Level 6 - Escaping

```text
\.
\+
\?
\\
```

And especially:

```java
"\\d"
```

vs

```text
\d
```

### Level 7 - Anchors

```text
^
$
```

### Level 8 - Lookahead

```text
(?=...)
(?!...)
```

### Level 9 - Advanced

```text
(?:...)
\1
greedy/lazy
atomic groups
```

---

# 54. Quick Cheat Sheet

| Requirement | Regex | Java |
| --- | --- | --- |
| One digit | `\d` | `"\\d"` |
| One letter | `[A-Za-z]` | `"[A-Za-z]"` |
| Only digits | `\d+` | `"\\d+"` |
| Exactly 5 digits | `\d{5}` | `"\\d{5}"` |
| 5+ digits | `\d{5,}` | `"\\d{5,}"` |
| 5-10 digits | `\d{5,10}` | `"\\d{5,10}"` |
| Only lowercase | `[a-z]+` | `"[a-z]+"` |
| Only uppercase | `[A-Z]+` | `"[A-Z]+"` |
| Alphanumeric | `[A-Za-z0-9]+` | `"[A-Za-z0-9]+"` |
| Optional `+` | `\+?` | `"\\+?"` |
| Decimal | `\d+(\.\d+)?` | `"\\d+(\\.\\d+)?"` |
| OR | `cat\|dog` | `"cat | dog"` |
| At least one digit | `(?=.*\d)` | `"(?=.*\\d)"` |
| No digit | `(?!.*\d)` | `"(?!.*\\d)"` |

---

## The one rule I want you to remember

When using Java:

```java
str.matches("REGEX")
```

always think in **two layers**:

```text
             Java String
                  ↓
        "\\d{3}-\\d{4}"
                  ↓
             Regex Engine
                  ↓
           \d{3}-\d{4}
```

So when you see:

```java
"123-4567".matches("\\d{3}-\\d{4}")
```

read the regex as:

```text
\d{3} - \d{4}
```

not as the literal Java characters `\\d`.

If you master **character classes → quantifiers → grouping → alternation → escaping → lookaheads**, you can solve most Java regex questions using only `matches()`.

### User

Give regex based questions for practice from foundation all topics cover to moderate advanced

### ChatGPT

Absolutely. Here is a **progressive Java Regex practice set**, starting from absolute foundation and going up to **moderate-advanced**, while following your rule:

> **Use only `String.matches(regex)`**  
> Do **not** use `Pattern`, `Matcher`, `find()`, `replaceAll()`, `split()`, etc.

Try solving each yourself before checking the answers.

---

# Java Regex Practice - Foundation → Advanced

## Level 1 - Literal Characters

### Q1

Write a regex that matches exactly:

```text
hello
```

Should match:

```text
hello
```

Should NOT match:

```text
Hello
hello123
hello world
```

---

### Q2

Write a regex that matches exactly:

```text
Java
```

Test:

```text
Java
java
JAVA
Java8
```

---

### Q3

Write a regex that matches exactly one character:

```text
a
b
c
```

but nothing else.

---

# Level 2 - Character Classes

### Q4

Match exactly one lowercase letter.

Examples:

```text
a     → true
m     → true
z     → true
A     → false
7     → false
```

---

### Q5

Match exactly one uppercase letter.

---

### Q6

Match exactly one digit.

---

### Q7

Match exactly one character that is **not a digit**.

---

### Q8

Match exactly one vowel:

```text
a e i o u
```

Only lowercase vowels.

---

### Q9

Match exactly one character that is **not a vowel**.

---

### Q10

Match exactly one hexadecimal character:

```text
0-9
a-f
A-F
```

Examples:

```text
A → true
c → true
9 → true
G → false
z → false
```

---

# Level 3 - Character Classes + Quantifiers

### Q11

Match a string containing **only lowercase letters**.

Examples:

```text
hello       true
java        true
hello123    false
Hello       false
```

---

### Q12

Match a string containing **only uppercase letters**.

---

### Q13

Match a string containing **only digits**.

---

### Q14

Match a string containing **only letters**, uppercase or lowercase.

---

### Q15

Match a string containing **only letters and digits**.

Examples:

```text
Java123     true
abc         true
123         true
abc@123     false
```

---

### Q16

Match exactly **5 digits**.

---

### Q17

Match exactly **8 digits**.

---

### Q18

Match **at least 5 digits**.

---

### Q19

Match between **5 and 10 digits**.

---

### Q20

Match a string containing between **3 and 8 lowercase letters**.

---

# Level 4 - `*`, `+`, `?`

### Q21

Match zero or more `a`s.

Valid:

```text
""
"a"
"aa"
"aaaa"
```

---

### Q22

Match one or more `a`s.

---

### Q23

Match zero or one `a`.

Valid:

```text
""
"a"
```

Invalid:

```text
"aa"
```

---

### Q24

Match one or more digits, optionally followed by `a`.

Examples:

```text
123       true
123a      true
7         true
7a        true
123ab     false
```

---

### Q25

Match an optional `+` followed by one or more digits.

Examples:

```text
123       true
+123      true
+9876     true
-123      false
++123     false
```

---

# Level 5 - Concatenation

### Q26

Match exactly:

```text
ABC
```

followed by exactly 3 digits.

Examples:

```text
ABC123    true
ABC999    true
ABC12     false
abc123    false
XYZ123    false
```

---

### Q27

Match:

> 2 uppercase letters followed by 4 digits.

Examples:

```text
AB1234    true
XY9876    true
A1234     false
ABC1234   false
```

---

### Q28

Match:

> 3 lowercase letters followed by 2 digits followed by 2 uppercase letters.

Example:

```text
abc12XY
```

---

### Q29

Match:

> one uppercase letter + one lowercase letter + three digits.

Example:

```text
Ab123
```

---

### Q30

Match:

> exactly 4 digits, a hyphen, exactly 4 digits.

Examples:

```text
1234-5678    true
123-5678     false
12345678     false
1234_5678    false
```

---

# Level 6 - Dot `.`

### Q31

Match exactly any **one character**.

---

### Q32

Match exactly **three characters**, regardless of what they are.

Examples:

```text
abc    true
123    true
@#$    true
ab     false
abcd   false
```

---

### Q33

Match:

> `A` + any 3 characters + `Z`

Example:

```text
A123Z
A@#$Z
```

---

# Level 7 - Escaping Special Characters

### Q34

Match exactly:

```text
.
```

Remember: `.` normally has a special regex meaning.

---

### Q35

Match exactly:

```text
+
```

---

### Q36

Match exactly:

```text
?
```

---

### Q37

Match:

> digits followed by a literal `.` followed by digits.

Examples:

```text
123.45    true
10.5      true
123       false
123.      false
```

---

### Q38

Match exactly:

```text
192.168.1.1
```

Don't worry about validating whether each IP octet is mathematically valid yet.

---

# Level 8 - Alternation `|`

### Q39

Match either:

```text
cat
dog
```

---

### Q40

Match either:

```text
yes
no
```

---

### Q41

Match either:

```text
red
green
blue
```

---

### Q42

Match:

> `cat` OR `dog`, followed by exactly 2 digits.

Examples:

```text
cat12     true
dog99     true
cat1      false
cow12     false
```

---

# Level 9 - Groups `( )`

### Q43

Match:

> `ab` repeated exactly 3 times.

Expected:

```text
ababab
```

---

### Q44

Match:

> `cat` repeated one or more times.

Examples:

```text
cat
catcat
catcatcat
```

---

### Q45

Match:

> either `cat` or `dog`, repeated one or more times.

Examples:

```text
cat
dog
catdog
dogcat
catcatdog
```

---

### Q46

What's the difference between these two?

```regex
cat+
```

and

```regex
(cat)+
```

Test them against:

```text
cat
catt
catcat
cattt
```

---

# Level 10 - `\d`, `\D`, `\s`, `\S`, `\w`, `\W`

### Q47

Match a string containing only digits using `\d`.

---

### Q48

Match a string containing only non-digits using `\D`.

---

### Q49

Match exactly one whitespace character using `\s`.

---

### Q50

Match a string containing only non-whitespace characters using `\S`.

---

### Q51

Match a string containing only word characters using `\w`.

---

### Q52

Match a string containing only non-word characters using `\W`.

---

### Q53

What will these return?

```java
System.out.println("abc123".matches("\\w+"));
System.out.println("abc_123".matches("\\w+"));
System.out.println("abc@123".matches("\\w+"));
System.out.println("123".matches("\\w+"));
```

---

# Level 11 - Moderate Combination

### Q54

Validate a username:

Requirements:

- 5-12 characters
- only letters and digits

Examples:

```text
Sai123       true
abcde        true
abc123456789 true
ab12         false
abc@123      false
```

---

### Q55

Validate a username:

Requirements:

- 5-12 characters
- only letters/digits
- must contain at least one digit

Examples:

```text
Sai123       true
abcdef       false
abc123       true
ab@123       false
```

**Hint:** You will need a lookahead.

---

### Q56

Validate a number:

> Optional `+` or `-`, followed by one or more digits.

Examples:

```text
123
+123
-123
+98765
```

---

### Q57

Validate a positive integer.

Requirements:

- digits only
- cannot start with zero

Examples:

```text
1       true
123     true
9999    true
0123    false
0       false
```

---

### Q58

Validate a 6-digit Indian PIN code that cannot start with zero.

---

### Q59

Validate a 10-digit Indian mobile number beginning with `6`, `7`, `8`, or `9`.

Examples:

```text
9876543210    true
8123456789    true
5123456789    false
987654321     false
```

---

# Level 12 - Decimal Numbers

### Q60

Match a positive integer OR decimal number.

Valid:

```text
10
10.5
123.456
0.5
```

Invalid:

```text
10.
.5
10.5.6
abc
```

---

### Q61

Match a number with:

> 1-3 digits before decimal and exactly 2 digits after decimal.

Examples:

```text
1.25
10.50
999.99
```

Invalid:

```text
1000.00
1.2
1.234
```

---

### Q62

Match a positive number with an optional decimal portion.

Examples:

```text
100
100.5
100.50
```

---

# Level 13 - Dates

### Q63

Validate the **format**:

```text
DD-MM-YYYY
```

Examples:

```text
08-10-2026
25-12-2025
01-01-2000
```

---

### Q64

Improve Q63 so that:

- day = `01-31`
- month = `01-12`
- year = exactly 4 digits

Don't worry about February/month-specific day validation.

---

# Level 14 - Email

### Q65

Create a basic email validator.

Requirements:

```text
username@domain.extension
```

Username can contain:

- letters
- digits
- `.`
- `_`
- `%`
- `+`
- `-`

Domain can contain letters, digits, `.`, `-`.

Extension must contain at least 2 letters.

Examples:

```text
sai@gmail.com
abc123@yahoo.in
john.doe+test@gmail.com
```

---

# Level 15 - Passwords

### Q66

Validate a password:

- minimum 8 characters
- at least one uppercase
- at least one lowercase
- at least one digit

---

### Q67

Extend Q66:

- minimum 8 characters
- at least one uppercase
- at least one lowercase
- at least one digit
- at least one special character

---

### Q68

Create a password validator where:

- length = 8-16
- uppercase required
- lowercase required
- digit required
- special character required
- spaces NOT allowed

---

# Level 16 - Lookahead Practice

Now don't just copy patterns. Understand the logic.

### Q69

Match a string that:

> contains at least one digit.

The string can contain anything else.

Examples:

```text
abc1       true
hello9     true
123        true
abcdef     false
```

---

### Q70

Match a string that:

> contains at least one uppercase letter.

---

### Q71

Match a string that:

> contains at least one lowercase letter AND at least one digit.

---

### Q72

Match a string that:

> contains at least one uppercase AND one lowercase AND one digit.

---

### Q73

Match a string that:

> does NOT contain any digit.

---

### Q74

Match a string that:

> does NOT contain the substring `"abc"`.

Examples:

```text
hello       true
abcdef      false
xyzabcxyz   false
ab          true
```

---

# Level 17 - Combined Validation

### Q75 - Username

Create a regex satisfying ALL:

- length 6-15
- only letters, digits and `_`
- must contain at least one letter
- must contain at least one digit
- cannot contain spaces

---

### Q76 - Strong Password

Requirements:

- 8-20 characters
- uppercase
- lowercase
- digit
- special character
- no whitespace

---

### Q77 - Employee ID

Format:

```text
EMP + 4 digits
```

Examples:

```text
EMP1234    true
EMP0001    true
emp1234    false
EMP123     false
```

---

### Q78 - Product ID

Format:

```text
2 uppercase letters
-
4 digits
-
2 uppercase letters
```

Example:

```text
AB-1234-CD
```

---

### Q79 - Invoice Number

Format:

```text
INV-YYYY-6DIGITS
```

Example:

```text
INV-2026-123456
```

---

# Level 18 - Moderate Advanced

### Q80 - Indian Mobile With Optional Country Code

Accept:

```text
9876543210
+919876543210
919876543210
```

But the actual mobile number must begin with `6-9`.

---

### Q81 - Hexadecimal Color

Validate:

```text
#FFFFFF
#000000
#A1B2C3
```

Requirements:

- starts with `#`
- exactly 6 hexadecimal characters

---

### Q82 - Hex Color Short Form

Accept either:

```text
#FFFFFF
#FFF
```

but not:

```text
FFFFFF
#FFFF
#FFFFFFFF
```

---

### Q83 - Time

Validate:

```text
HH:MM
```

where:

```text
HH = 00-23
MM = 00-59
```

Examples:

```text
09:30     true
23:59     true
00:00     true
24:00     false
12:60     false
```

---

### Q84 - 12-Hour Time

Validate:

```text
HH:MM AM
HH:MM PM
```

Examples:

```text
09:30 AM
12:45 PM
11:59 PM
```

Invalid:

```text
13:30 PM
12:60 PM
```

---

# Level 19 - Advanced Logic

### Q85

Validate a string that:

- contains only letters
- has 5-15 characters
- contains at least one uppercase
- contains at least one lowercase

---

### Q86

Validate a string that:

- contains only letters and digits
- length 8-15
- starts with a letter
- ends with a digit

Example:

```text
Sai12345
```

---

### Q87

Validate:

> starts with uppercase letter → followed by 2-5 lowercase letters → followed by exactly 3 digits.

Examples:

```text
Sai123
Java123
Hello123
```

---

### Q88

Validate a string where:

> the first character and last character must be the same.

Examples:

```text
aba
abcda
12321
```

This introduces **backreferences**.

---

### Q89

Validate a string where:

> the same word occurs twice consecutively.

Examples:

```text
hellohello
abcabc
testtest
```

Hint:

```text
()
\1
```

---

# Level 20 - Challenge Problems

### Q90 - Strong Username

Requirements:

- 8-15 characters
- only letters, digits, `_`
- must start with a letter
- must contain at least one digit
- must contain at least one `_`
- no spaces

---

### Q91 - Strong Password

Requirements:

- 10-20 characters
- uppercase required
- lowercase required
- digit required
- special character required
- no spaces
- must NOT contain `"password"`

---

### Q92 - URL

Create a basic regex for:

```text
https://example.com
http://example.com
https://www.example.com
```

Requirements:

- `http` or `https`
- `://`
- optional `www.`
- domain
- `.`
- extension

Don't try to create a complete RFC URL parser.

---

### Q93 - File Name

Validate filenames with:

- letters/digits
- optional `_`
- optional `-`
- exactly one `.`
- extension = `jpg`, `png`, or `pdf`

Examples:

```text
photo.jpg
my-file.png
report_2026.pdf
```

Invalid:

```text
photo.exe
photo.jpg.png
photo.
.jpg
```

---

### Q94 - Version Number

Validate:

```text
1.0
1.2
10.15
1.2.3
10.20.300
```

Requirements:

> one or more digits separated by dots, with 2 or 3 numeric sections.

---

### Q95 - Final Challenge

Create one regex for a password satisfying **all**:

- 8-20 characters
- uppercase
- lowercase
- digit
- special character
- no whitespace
- must not contain `"password"`
- must not contain `"1234"`

Use only:

```java
password.matches(regex)
```

No other regex API.

---

# ⭐ Recommended Practice Order

Don't attempt all 95 randomly.

Do them in this order:

```text
Q1-10       Foundation
Q11-20      Quantifiers
Q21-30      Combining patterns
Q31-38      Dot + escaping
Q39-46      OR + groups
Q47-53      \d \D \s \S \w \W
Q54-64      Moderate validation
Q65-68      Passwords
Q69-74      Lookaheads
Q75-84      Moderate-advanced
Q85-89      Advanced concepts
Q90-95      Challenges
```

### One important rule while practicing

For every question, write **three things**:

```java
String regex = "YOUR_REGEX";

System.out.println("test1".matches(regex));
System.out.println("test2".matches(regex));
System.out.println("test3".matches(regex));
```

And beside your regex, write its **English meaning**.

For example:

```java
String regex = "(?=.*\\d)[A-Za-z0-9]{6,12}";
```

Don't just memorize it. Translate it:

```text
(?=.*\d)          → at least one digit
[A-Za-z0-9]       → only letters/digits
{6,12}            → length 6 to 12
```

That approach will make regex much easier to solve in Java exams and coding problems.

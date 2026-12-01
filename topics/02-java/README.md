# Java and Coding Questions

## Core Java

### Explain OOP with automation examples.
Encapsulation keeps driver/locator details behind page-object methods; abstraction exposes actions such as `login()` without exposing interaction details; inheritance can share focused base behavior; polymorphism lets a common browser or service interface have multiple implementations. Prefer composition over deep inheritance so framework components remain independently testable.

### What is the difference between `ArrayList` and `LinkedHashSet`?
`ArrayList` is an ordered, index-based list that permits duplicates. `LinkedHashSet` preserves insertion order and enforces uniqueness, with generally constant-time membership checks. Choose based on whether duplicates and positional access are required.

### Compare `List`, `Set`, and `Map`.
`List` is ordered and permits duplicates; `Set` models unique values; `Map` stores key-value pairs with unique keys. Examples include storing table rows in a `List`, unique tags in a `Set`, and test configuration or counts in a `Map`.

### Compare `HashMap`, `LinkedHashMap`, `TreeMap`, and `Hashtable`.
`HashMap` offers expected constant-time lookup and no ordering guarantee; `LinkedHashMap` preserves insertion/access order; `TreeMap` sorts keys and typically has logarithmic operations. `Hashtable` is a legacy synchronized map; prefer `ConcurrentHashMap` for concurrent access. `HashMap` permits one null key and null values; `TreeMap` with natural ordering and `ConcurrentHashMap` reject null keys.

### Compare `HashSet`, `LinkedHashSet`, and `TreeSet`.
`HashSet` stores unique elements without ordering guarantees; `LinkedHashSet` preserves insertion order; `TreeSet` keeps elements sorted and requires a compatible comparator/natural ordering. Choose based on ordering and lookup needs, and avoid mutable fields that affect equality/hash code while an object is in a hash-based collection.

### `HashMap` versus `ConcurrentHashMap`?
`HashMap` is not safe for concurrent mutation without external coordination. `ConcurrentHashMap` supports concurrent access with thread-safe operations, disallows null keys/values, and provides atomic methods such as `computeIfAbsent`; it is not a substitute for making a multi-step business operation atomic.

### Compare `ArrayList` and `LinkedList`. Is `LinkedList` always better for insertion?
No. `ArrayList` is usually the better default because it has compact storage, fast indexed access, and good iteration performance. `LinkedList` has cheap insertion/removal only when the node position is already known; locating that position is still linear, and node overhead can be substantial.

### What is a POJO?
A Plain Old Java Object is an ordinary Java class not tied to a special framework base class. It is often used for request/response models or test data; keep it simple and give fields appropriate accessors/constructors.

### What is a method return type? What if it returns a collection?
The return type declares the value (or `void`) a method produces. For a collection, declare an interface such as `List<User>` rather than a concrete implementation when possible; this communicates the contract and permits implementation changes.

### Can a local variable in one method be used by another method?
Local variables are scoped to their method and cannot be accessed directly elsewhere. Pass the value as a parameter or return it; use an instance field only when it represents object state, with appropriate visibility and thread-safety.

### What does `Map.put()` return? How do you keep multiple values?
`Map.put(key, value)` returns the previous value for that key, or `null` if there was no mapping (which can be ambiguous if null values are allowed). Use a collection such as `List<T>` or an array as the value type when a key maps to multiple items; use `computeIfAbsent` to initialize it safely.

### How do you store a complete table in Java?
Represent each row as a typed object (or a map when the schema is genuinely dynamic) and store rows in a `List<Row>`. Preserve headers/column types and assert row count and key values instead of treating the entire table as one unstructured string.

### Explain `==` versus `equals()`, and why strings are immutable.
For object references, `==` tests identity; `equals()` tests logical equality when implemented by the class. String immutability means operations create a new value rather than changing the existing object, helping safe sharing, hashing, and use as map keys. A reference is not a memory address exposed for pointer arithmetic.

String objects (including interned literals) reside on the heap; a local reference is typically in a stack frame, while a field reference is part of its containing object. Exact JVM memory layout is an implementation detail. If avoiding `String` for mutable text, use `StringBuilder` for single-threaded construction or a `char[]` when the use case requires explicit control; neither is automatically more secure.

### Compare `StringBuilder` and `StringBuffer`.
Both are mutable character sequences. `StringBuilder` is typically faster for single-threaded construction; `StringBuffer` synchronizes its methods but synchronization alone does not make a larger compound operation atomic.

### Explain `final`, `finally`, and `finalize`.
`final` restricts reassignment, overriding, or inheritance depending on use. `finally` is a cleanup block (though try-with-resources is preferable for closeable resources). `finalize()` is deprecated and unreliable; do not use it for cleanup.

### How do you handle `NullPointerException`?
Prevent invalid nulls at boundaries: validate inputs, use clear non-null contracts, initialize required state, and use `Optional` only for values that are legitimately absent. Avoid catching NPE as normal control flow; make failures actionable and include context without leaking secrets.

### What does `Optional` do?
`Optional<T>` makes possible absence explicit in an API and supports operations such as `map`, `orElseGet`, and `orElseThrow`. It is most useful as a return type; avoid using it for every field or parameter.

### What are constructors? Can they be static or private?
A constructor initializes a new instance and has the class name with no return type. Constructors cannot be static; a private constructor can enforce controlled construction, such as a utility class or factory/singleton pattern. A copy constructor is a user-defined constructor that initializes from another instance.

### How do constructors call each other?
Use `this(...)` to delegate to another constructor in the same class, and `super(...)` to call a superclass constructor; either must be the first statement. A constructor can create another class with `new OtherType(...)`, but cannot directly invoke a constructor on an already-existing object.

### Can static methods be overloaded or overridden?
Static methods can be overloaded by signature. They are hidden, not overridden, in a subclass; selection is based on the compile-time reference type. Instance methods can be overridden.

In a framework, overloads can provide convenient variants (for example, a wait helper with a default or custom timeout); overriding can specialize behavior behind a base contract. Prefer composition and explicit interfaces when it keeps behavior clearer.

### Can a constructor be private? Can a class be private?
A top-level class can only be `public` or package-private; a nested class can be private. A private constructor prevents construction from outside that class, while factories or static members may still control creation.

### Can a class have a `public static final` variable?
Yes. It is commonly used for a constant; make it immutable where possible. `final` on a reference prevents reassignment but does not make the referenced object immutable.

### Can a private class be declared?
A top-level class cannot be private; it can be package-private or public. A nested class can be private to hide implementation details.

To prevent subclassing, declare a class `final`; to prevent callers outside the class from constructing it, use a private constructor. These are separate constraints, and a factory may still expose controlled instances.

### Instance variables versus local variables and default values?
Fields receive defaults (`0` for numeric primitives, `false` for boolean, `'\u0000'` for char, and `null` for references). Local variables have no default and must be definitely assigned before use.

### Interfaces and abstract classes; can Java do multiple inheritance?
An interface defines a contract and can have abstract, default, static, and private methods; an abstract class can hold instance state and constructors. A class can extend only one class but implement multiple interfaces. An abstract class can implement an interface and leave methods abstract; an interface cannot extend a class, but can extend multiple interfaces. If a concrete class implements interfaces with abstract methods, it must implement all required methods or remain abstract.

### What is an interface useful for in a test framework?
It lets tests depend on behavior rather than a specific implementation—for example, a `BrowserFactory` or `ApiClient` contract can have environment-specific implementations. Use an interface where interchangeability provides value, not just to add indirection.

### What is garbage collection?
The JVM reclaims heap objects that are no longer reachable; application code should not rely on exact collection timing. Common collectors include Serial, Parallel, G1, and low-latency options such as ZGC or Shenandoah on supported JDKs. They trade throughput, pause time, and memory use; choose defaults first, then tune based on measured workloads and the actual JDK.

### What is a thread? Why use multithreading?
A thread is an execution path within a process. Parallel work can improve throughput or reduce latency for independent tasks, but shared mutable state creates race conditions and synchronization overhead. In test automation, isolate WebDriver, test data, and reporting state per test/thread.

### What is the difference between checked and unchecked exceptions?
Checked exceptions must be declared or handled at compile time; unchecked exceptions derive from `RuntimeException` and are not subject to that requirement. Catch an exception only when you can handle it meaningfully or add context; preserve the cause rather than swallowing it.

### `notify()` versus `notifyAll()`?
Both must be called while holding the object's monitor. `notify()` wakes one waiting thread; `notifyAll()` wakes all waiters, which then compete to reacquire the monitor. Wait in a loop that checks the condition because wake-ups do not guarantee the condition is true.

### What do `volatile` and `transient` mean?
`volatile` provides visibility and ordering guarantees for a variable between threads, but does not make compound operations such as increment atomic. `transient` excludes a field from default Java serialization; use it only when that serialization mechanism applies.

### What are Java 8 features and functional interfaces?
Java 8 introduced lambdas, method references, streams, `Optional`, default interface methods, and the `java.time` API. A functional interface has one abstract method; examples include `Predicate<T>`, `Function<T,R>`, `Consumer<T>`, and `Supplier<T>`.

### What is the Stream API?
Streams express data transformations as a pipeline such as filter-map-collect; they do not themselves store data. Example: `names.stream().filter(n -> n.startsWith("A")).map(String::toUpperCase).toList()` (for Java 16+); on Java 8 use `collect(Collectors.toList())`. Avoid side effects in stream operations.

### `Comparable` versus `Comparator`?
`Comparable` defines a type's natural ordering via `compareTo`; `Comparator` defines an external or alternative ordering. Chain comparators for multi-field sorting, for example `Comparator.comparing(User::getTeam).thenComparing(User::getName)`.

## Coding patterns

Examples are Java snippets intended for interview discussion; mention input assumptions and complexity as you explain them.

### Find duplicate integers in an array.
```java
static Set<Integer> duplicates(int[] values) {
    Set<Integer> seen = new HashSet<>();
    Set<Integer> duplicates = new LinkedHashSet<>();
    for (int value : values) {
        if (!seen.add(value)) duplicates.add(value);
    }
    return duplicates;
}
```
Expected time is O(n), with O(n) additional space. The result contains each repeated value once, in the order its repetition is first found.

### Check whether a string is a palindrome.
```java
static boolean isPalindrome(String value) {
    if (value == null) return false;
    for (int left = 0, right = value.length() - 1; left < right; left++, right--) {
        if (value.charAt(left) != value.charAt(right)) return false;
    }
    return true;
}
```
This checks exact characters and case. If the requirement ignores spaces, punctuation, or case, normalize according to that stated rule first.

### Check whether two strings are anagrams.
This version compares exact Unicode code points; normalize case/whitespace first only if the requirement says to ignore them.
```java
static boolean areAnagrams(String left, String right) {
    if (left == null || right == null) return false;
    int[] a = left.codePoints().sorted().toArray();
    int[] b = right.codePoints().sorted().toArray();
    return Arrays.equals(a, b);
}
```
Sorting costs O(n log n); a frequency map can reduce expected time to O(n).

### Return the first non-repeating integer; return `-1` if none.
```java
static int firstUnique(int[] values) {
    Map<Integer, Integer> counts = new LinkedHashMap<>();
    for (int value : values) counts.merge(value, 1, Integer::sum);
    for (Map.Entry<Integer, Integer> entry : counts.entrySet())
        if (entry.getValue() == 1) return entry.getKey();
    return -1;
}
```
Expected time and space are O(n). For first non-repeating character, apply the same count-then-scan approach to characters or Unicode code points, preserving input order.

```java
static OptionalInt firstUniqueCodePoint(String value) {
    Map<Integer, Integer> counts = new LinkedHashMap<>();
    value.codePoints().forEach(cp -> counts.merge(cp, 1, Integer::sum));
    return counts.entrySet().stream()
        .filter(entry -> entry.getValue() == 1)
        .mapToInt(Map.Entry::getKey)
        .findFirst();
}
```

### Count character frequency with streams.
```java
Map<Character, Long> counts = text.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(),
        LinkedHashMap::new, Collectors.counting()));
```
This example is suitable for UTF-16 `char` data; use `codePoints()` when supplementary Unicode characters must be treated as one character.

### Find two indices whose values sum to a target.
```java
static int[] twoSum(int[] values, int target) {
    Map<Integer, Integer> indexByValue = new HashMap<>();
    for (int i = 0; i < values.length; i++) {
        int complement = target - values[i];
        if (indexByValue.containsKey(complement))
            return new int[] { indexByValue.get(complement), i };
        indexByValue.putIfAbsent(values[i], i);
    }
    return new int[0];
}
```
For `{6, 8, 11, 6, 7, 18}` and target `17`, one valid result is indices `[1, 4]`. Expected O(n) time and space.

### Find the missing number from values 1 through 100.
If exactly one distinct number is missing and all others occur once, compare the expected sum `100 * 101 / 2` with the actual sum using `long` to avoid overflow. Validate the assumptions; for duplicates or multiple missing values, use a frequency set/count instead.

### Rotate `[1, 2, 3, 4, 5]` right by 3.
The result is `[3, 4, 5, 1, 2]`. This in-place reversal algorithm is O(n) time and O(1) extra space:
```java
static void rotateRight(int[] values, int k) {
    if (values.length == 0) return;
    k = Math.floorMod(k, values.length);
    reverse(values, 0, values.length - 1);
    reverse(values, 0, k - 1);
    reverse(values, k, values.length - 1);
}

static void reverse(int[] values, int left, int right) {
    while (left < right) {
        int temp = values[left];
        values[left++] = values[right];
        values[right--] = temp;
    }
}
```

### Count ways to climb three stairs, taking one or two steps.
The recurrence is `ways(n) = ways(n-1) + ways(n-2)`, with `ways(0)=1` and `ways(1)=1`; therefore `ways(3)=3` (`1+1+1`, `1+2`, `2+1`). Clarify allowed step sizes because changing them changes the answer.
```java
static long waysToClimb(int n) {
    if (n < 0) return 0;
    long twoBack = 1, oneBack = 1;
    for (int step = 2; step <= n; step++) {
        long current = oneBack + twoBack;
        twoBack = oneBack;
        oneBack = current;
    }
    return oneBack;
}
```

### Sort a map whose key set contains `null`.
`TreeMap` natural ordering cannot compare a null key. Sort entries with a comparator that explicitly orders nulls, then collect into a `LinkedHashMap`; alternatively define a domain-specific order. First confirm whether null keys are permitted by the map implementation and required in the output.
```java
List<Map.Entry<Integer, String>> entries = new ArrayList<>(source.entrySet());
entries.sort(Map.Entry.comparingByKey(
    Comparator.nullsFirst(Comparator.naturalOrder())));
Map<Integer, String> sorted = new LinkedHashMap<>();
for (Map.Entry<Integer, String> entry : entries)
    sorted.put(entry.getKey(), entry.getValue());
```

### Maximum profit with a budget and one buy/sell opportunity per index.
Treat each index as an independent item: cost is `present[i]`, value/profit is `future[i] - present[i]`; ignore non-positive profits. Use 0/1 knapsack so each index is chosen at most once. For the supplied arrays and budget 10, choose indices 0, 3, and 4: spend 10, receive 16, profit 6. Explain that this assumes no transaction costs or cross-index constraints.
```java
static int maxProfit(int[] present, int[] future, int budget) {
    if (present.length != future.length || budget < 0)
        throw new IllegalArgumentException("Invalid input");
    int[] best = new int[budget + 1];
    for (int i = 0; i < present.length; i++) {
        int cost = present[i];
        int profit = future[i] - cost;
        if (cost < 0) throw new IllegalArgumentException("Negative cost");
        if (profit <= 0 || cost > budget) continue;
        for (int remaining = budget; remaining >= cost; remaining--)
            best[remaining] = Math.max(best[remaining],
                best[remaining - cost] + profit);
    }
    return best[budget];
}
```
Time is O(number of indices × budget); space is O(budget).

### Remove non-alphabetic characters.
```java
String lettersOnly = input.replaceAll("[^\\p{IsAlphabetic}]", "");
```
If spaces should be retained, change the rule to allow whitespace. Regex behavior and Unicode support depend on the input requirements.

### Reverse a string without `reverse()`.
For full Unicode code-point correctness, reverse code points rather than UTF-16 code units:
```java
static String reverseString(String value) {
    int[] points = value.codePoints().toArray();
    for (int left = 0, right = points.length - 1; left < right; left++, right--) {
        int temp = points[left];
        points[left] = points[right];
        points[right] = temp;
    }
    return new String(points, 0, points.length);
}
```
This uses O(n) time and O(n) space.

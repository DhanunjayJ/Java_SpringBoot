# Core Java — Detailed Study Book Index

Java 21 · Spring Boot · SDE-1 / Java backend interview preparation

> **Purpose:** A searchable, chapter-by-chapter contents index for the expanded Core Java PDFs. Use this as the GitHub repository README to locate a concept, code example, interview question or revision section without opening every PDF.

**Collection:** 10 expanded books · 722 PDF pages · 125 chapters/lessons.

## How to use this index

- Use the book links and chapter tables to locate a topic. Page numbers refer to the actual PDF page (cover = page 1), not printed book chapters.
- `Ctrl+F` / `Cmd+F` can find exact terms such as `HashMap`, `happens-before`, `PECS`, `ThreadLocal`, `flatMap`, `PreparedStatement` or `serialVersionUID`.
- Expand the revision details and interview-question sections below chapters on GitHub. The PDF files contain the full explanations, diagrams, code and answers; this README is the navigation index, not a replacement for them.
- The index is based on the ten actual expanded-edition PDFs. Earlier condensed multithreading PDFs are deliberately excluded. Section headings, example labels and notebook summaries are extracted from the books. Unnamed inline examples, diagram labels, some unlabelled exercises or table questions, and every line of prose are not separately enumerated. Cross-topic shortcuts below are editorial navigation aids.

## Book catalog

| No. | Study book | Pages | Chapters / lessons | PDF |
|:---:|---|---:|---:|---|
| 01 | [Java Fundamentals and JVM](#book-01) | 71 | 14 | [Open PDF](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) |
| 02 | [Object-Oriented Programming](#book-02) | 61 | 12 | [Open PDF](Java_OOP_Expanded_Study_Book.pdf) |
| 03 | [Generics](#book-03) | 51 | 13 | [Open PDF](Java_Generics_Expanded_Study_Book.pdf) |
| 04 | [Collections Framework](#book-04) | 96 | 15 | [Open PDF](Java_Collections_Framework_Expanded_Study_Book.pdf) |
| 05 | [Multithreading and Concurrency — Volume 1](#book-05) | 81 | 10 | [Open PDF](Java_Multithreading_Lessons_01-10_Expanded.pdf) |
| 06 | [Multithreading and Concurrency — Volume 2](#book-06) | 85 | 10 | [Open PDF](Java_Multithreading_Lessons_11-20_Expanded.pdf) |
| 07 | [Exception Handling](#book-07) | 55 | 10 | [Open PDF](Java_Exception_Handling_Expanded_Study_Book.pdf) |
| 08 | [Java 8 and Later Features](#book-08) | 91 | 18 | [Open PDF](Java_8_and_Later_Features_Expanded_Study_Book.pdf) |
| 09 | [Java I/O and Serialization](#book-09) | 61 | 11 | [Open PDF](Java_IO_and_Serialization_Expanded_Study_Book.pdf) |
| 10 | [Other Important Interview Topics](#book-10) | 70 | 12 | [Open PDF](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) |
| | **Total** | **722** | **125** | |

## Quick concept locator

| Concept / interview area | Where to look |
|---|---|
| Java execution, JDK/JRE/JVM, class loading, JIT | Book 01: [Chapter 02](#book-01-chapter-02), [Chapter 03](#book-01-chapter-03), [Chapter 04](#book-01-chapter-04), [Chapter 05](#book-01-chapter-05), [Chapter 08](#book-01-chapter-08) |
| Heap, stack, Metaspace, GC and JVM memory errors | Book 01: [Chapter 06](#book-01-chapter-06), [Chapter 07](#book-01-chapter-07); Book 10: [Chapter 09](#book-10-chapter-09), [Chapter 10](#book-10-chapter-10), [Chapter 11](#book-10-chapter-11) |
| String pool, String immutability, wrappers and static | Book 01: [Chapter 09](#book-01-chapter-09), [Chapter 10](#book-01-chapter-10), [Chapter 11](#book-01-chapter-11), [Chapter 13](#book-01-chapter-13) |
| OOP pillars, constructors, dispatch, abstract classes and interfaces | Book 02: [Chapter 02](#book-02-chapter-02), [Chapter 03](#book-02-chapter-03), [Chapter 04](#book-02-chapter-04), [Chapter 05](#book-02-chapter-05), [Chapter 06](#book-02-chapter-06), [Chapter 07](#book-02-chapter-07), [Chapter 08](#book-02-chapter-08) |
| Object equality, hashing, immutability and copying | Book 01: [Chapter 12](#book-01-chapter-12); Book 02: [Chapter 04](#book-02-chapter-04), [Chapter 09](#book-02-chapter-09); Book 04: [Chapter 07](#book-04-chapter-07); Book 10: [Chapter 01](#book-10-chapter-01), [Chapter 02](#book-10-chapter-02), [Chapter 03](#book-10-chapter-03) |
| Generics, bounds, invariance, wildcards, PECS and erasure | Book 03: [Lesson 21.4](#book-03-chapter-04), [Lesson 21.5](#book-03-chapter-05), [Lesson 21.6](#book-03-chapter-06), [Lesson 21.7](#book-03-chapter-07), [Lesson 21.8](#book-03-chapter-08), [Lesson 21.9](#book-03-chapter-09), [Lesson 21.10](#book-03-chapter-10), [Lesson 21.11](#book-03-chapter-11) |
| Lists, sets, queues, heaps and map selection | Book 04: [Chapter 01](#book-04-chapter-01), [Chapter 02](#book-04-chapter-02), [Chapter 03](#book-04-chapter-03), [Chapter 04](#book-04-chapter-04), [Chapter 05](#book-04-chapter-05), [Chapter 06](#book-04-chapter-06), [Chapter 15](#book-04-chapter-15) |
| HashMap, LinkedHashMap, LRU, TreeMap | Book 04: [Chapter 07](#book-04-chapter-07), [Chapter 08](#book-04-chapter-08), [Chapter 09](#book-04-chapter-09) |
| Comparator, sorting, iteration and Spliterator | Book 04: [Chapter 10](#book-04-chapter-10), [Chapter 11](#book-04-chapter-11); Book 08: [Chapter 09](#book-08-chapter-09) |
| Concurrent collections, BlockingQueue and producer-consumer | Book 04: [Chapter 12](#book-04-chapter-12), [Chapter 13](#book-04-chapter-13); Book 06: [Lesson 11](#book-06-chapter-01), [Lesson 15](#book-06-chapter-05) |
| Thread creation, lifecycle, interruption and scheduling | Book 05: [Lesson 01](#book-05-chapter-01), [Lesson 02](#book-05-chapter-02), [Lesson 03](#book-05-chapter-03), [Lesson 04](#book-05-chapter-04), [Lesson 05](#book-05-chapter-05) |
| Race conditions, synchronization, JMM, volatile, atomic variables and locks | Book 05: [Lesson 06](#book-05-chapter-06), [Lesson 07](#book-05-chapter-07), [Lesson 08](#book-05-chapter-08), [Lesson 09](#book-05-chapter-09), [Lesson 10](#book-05-chapter-10) |
| Deadlock, thread pools, futures and async composition | Book 06: [Lesson 12](#book-06-chapter-02), [Lesson 13](#book-06-chapter-03), [Lesson 14](#book-06-chapter-04), [Lesson 20](#book-06-chapter-10) |
| Semaphore, latch, barrier, ForkJoinPool and virtual threads | Book 06: [Lesson 16](#book-06-chapter-06), [Lesson 17](#book-06-chapter-07), [Lesson 18](#book-06-chapter-08) |
| ThreadLocal, context propagation and backend concurrency | Book 06: [Lesson 19](#book-06-chapter-09), [Lesson 20](#book-06-chapter-10); Book 10: [Chapter 09](#book-10-chapter-09) |
| Exceptions, try-with-resources and suppressed exceptions | Book 07: [Chapter 01](#book-07-chapter-01), [Chapter 02](#book-07-chapter-02), [Chapter 03](#book-07-chapter-03), [Chapter 04](#book-07-chapter-04), [Chapter 05](#book-07-chapter-05), [Chapter 06](#book-07-chapter-06), [Chapter 07](#book-07-chapter-07) |
| Spring Boot error handling and reliable backend failures | Book 07: [Chapter 08](#book-07-chapter-08), [Chapter 09](#book-07-chapter-09) |
| Lambda, functional interfaces, method references | Book 08: [Chapter 01](#book-08-chapter-01), [Chapter 02](#book-08-chapter-02), [Chapter 03](#book-08-chapter-03), [Chapter 04](#book-08-chapter-04) |
| Streams, filter, map, flatMap, reduce, collectors and Optional | Book 08: [Chapter 05](#book-08-chapter-05), [Chapter 06](#book-08-chapter-06), [Chapter 07](#book-08-chapter-07), [Chapter 08](#book-08-chapter-08), [Chapter 09](#book-08-chapter-09), [Chapter 10](#book-08-chapter-10) |
| Java 9+ interfaces, collection factories, var, modules, JShell, records, switch, sealed classes | Book 08: [Chapter 11](#book-08-chapter-11), [Chapter 13](#book-08-chapter-13), [Chapter 14](#book-08-chapter-14), [Chapter 15](#book-08-chapter-15), [Chapter 16](#book-08-chapter-16), [Chapter 17](#book-08-chapter-17) |
| Date and Time API | Book 08: [Chapter 12](#book-08-chapter-12) |
| File handling, byte/character streams, buffering, Path and Files | Book 09: [Chapter 01](#book-09-chapter-01), [Chapter 02](#book-09-chapter-02), [Chapter 03](#book-09-chapter-03), [Chapter 04](#book-09-chapter-04), [Chapter 05](#book-09-chapter-05), [Chapter 09](#book-09-chapter-09), [Chapter 10](#book-09-chapter-10) |
| Serializable, deserialization, transient, compatibility and security | Book 09: [Chapter 06](#book-09-chapter-06), [Chapter 07](#book-09-chapter-07), [Chapter 08](#book-09-chapter-08) |
| Reflection, annotations and JDBC | Book 10: [Chapter 05](#book-10-chapter-05), [Chapter 06](#book-10-chapter-06), [Chapter 07](#book-10-chapter-07), [Chapter 08](#book-10-chapter-08) |

## Detailed contents

---

<a name="book-01"></a>
## 01. Java Fundamentals and JVM

**PDF:** [Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · **Pages:** 71 · **Chapters/lessons:** 14

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Chapter 01 | [Java fundamentals and platform independence](#book-01-chapter-01) | 3–7 |
| Chapter 02 | [JDK, JRE, JVM and execution flow](#book-01-chapter-02) | 8–12 |
| Chapter 03 | [JVM architecture: the big picture](#book-01-chapter-03) | 13–15 |
| Chapter 04 | [Class loaders and class identity](#book-01-chapter-04) | 16–20 |
| Chapter 05 | [Loading, linking and initialization](#book-01-chapter-05) | 21–26 |
| Chapter 06 | [JVM runtime data areas](#book-01-chapter-06) | 27–32 |
| Chapter 07 | [Garbage collection and memory management](#book-01-chapter-07) | 33–38 |
| Chapter 08 | [Execution engine, interpreter, JIT and JNI](#book-01-chapter-08) | 39–42 |
| Chapter 09 | [Wrapper classes, boxing and unboxing](#book-01-chapter-09) | 43–46 |
| Chapter 10 | [String, String pool and immutability](#book-01-chapter-10) | 47–51 |
| Chapter 11 | [StringBuilder and StringBuffer](#book-01-chapter-11) | 52–55 |
| Chapter 12 | [Object class, equals, hashCode and toString](#book-01-chapter-12) | 56–60 |
| Chapter 13 | [The static keyword and class-level behavior](#book-01-chapter-13) | 61–65 |
| Chapter 14 | [Practical revision and interview preparation](#book-01-chapter-14) | 66–71 |

<a name="book-01-chapter-01"></a>
### Chapter 01 — Java fundamentals and platform independence

**PDF pages:** pp. 3–7 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Java features • Portability • Primitive and reference values • Language guarantees

**Detailed topics and study sections**

- 1. What exactly is Java? — p. 3
- 2. Features you should be able to explain — p. 4
- 3. Primitive values and reference values — p. 4
- 4. Default values, local variables and pass-by-value — p. 5
- 5. Numeric conversion and overflow: essential supporting revision — p. 6
- 6. Interview questions — p. 6
  - Practice — p. 7
- Notebook notes — p. 7

**Named Java examples** (code is inside the PDF):

- `ValuesDemo.java` — p. 5
- `DefaultValues.java` — p. 5
- `PassByValue.java` — p. 6
- `NumericDemo.java` — p. 6

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Java language + Java platform; compiler and runtime perform different work. — p. 7
- Bytecode is portable; JVM binaries are platform-specific. — p. 7
- Java is statically typed, garbage-collected and supports concurrent execution. — p. 7
- Primitive/reference describe kinds of values, not physical memory location. — p. 7
- Fields get defaults; local variables require definite assignment. Java passes values. — p. 7

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Why is Java platform-independent? — p. 6
- Is Java compiled or interpreted? — p. 6
- Is Java completely object-oriented? — p. 7
- Is Java pass-by-reference? — p. 7
- Does platform independence mean a Java 21 class runs on Java 17? — p. 7

</details>

<a name="book-01-chapter-02"></a>
### Chapter 02 — JDK, JRE, JVM and execution flow

**PDF pages:** pp. 8–12 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Development tools • Runtime images • javac and java • Class files and bytecode

**Detailed topics and study sections**

- 1. Why three terms? — p. 8
- 2. Do we install JRE separately today? — p. 8
- 3. Step-by-step: javac Main.java and java Main — p. 9
- 4. What is actually inside a class file? — p. 10
- 5. Reading bytecode instead of memorizing it — p. 10
- 6. Classpath and package names — p. 11
- 7. Common failures in order of execution — p. 11
- 8. Backend relevance — p. 11
- Notebook notes — p. 12

**Named Java examples** (code is inside the PDF):

- `Main.java` — p. 9
- `BytecodeMath.java` — p. 10

<details>
<summary>Concept checklist — notebook revision notes</summary>

- JDK = development tools plus runtime; JRE = runtime environment; JVM = execution machine. — p. 12
- javac compiles .java into .class; java launches runtime and invokes entry point. — p. 12
- Class files contain version, constant pool, fields, methods and attributes. — p. 12
- Java 21 major version 65; target version and API compatibility matter. — p. 12
- javap -c shows bytecode; javap -v shows class-file details. — p. 12

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Is JRE part of JDK? — p. 12
- Can we execute Java bytecode without javac installed? — p. 12
- Does javac run static blocks? — p. 12
- Why is main static? — p. 12
- What is javap? — p. 12

</details>

<a name="book-01-chapter-03"></a>
### Chapter 03 — JVM architecture: the big picture

**PDF pages:** pp. 13–15 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Class loader subsystem • Runtime data areas • Execution engine • JNI and native libraries

**Detailed topics and study sections**

- 1. What happens inside the JVM? — p. 13
- 2. What responsibility belongs to each subsystem? — p. 14
- 3. One event through the architecture — p. 14
- 4. Specification versus implementation — p. 15
- 5. What is outside the JVM? — p. 15
- Notebook notes — p. 15

**Named Java examples** (code is inside the PDF):

- `ArchitectureFlow.java` — p. 14

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Class loader subsystem makes definitions available and JVM links/initializes them. — p. 15
- Runtime areas hold data; interpreter/JIT execute instructions; GC manages heap reclamation. — p. 15
- JNI bridges native code. Host OS and CPU are outside the JVM. — p. 15
- Architecture diagram is conceptual; components interact throughout runtime. — p. 15

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- Does the class loader execute bytecode? — p. 15
- Is GC part of the execution engine? — p. 15
- Is Metaspace defined by the JVM specification? — p. 15

</details>

<a name="book-01-chapter-04"></a>
### Chapter 04 — Class loaders and class identity

**PDF pages:** pp. 16–20 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Bootstrap • Platform • Application • Parent delegation • Dynamic loading

**Detailed topics and study sections**

- 1. Why do we need a class loader? — p. 16
- 2. The three built-in loaders in modern Java — p. 16
- 3. How parent delegation works — p. 17
- 4. Class identity includes the defining loader — p. 18
- 5. Loading without initialization — p. 19
- 6. Class loaders in backend projects — p. 20
- 7. Interview questions and errors — p. 20
- Notebook notes — p. 20

**Named Java examples** (code is inside the PDF):

- `LoaderDemo.java` — p. 17
- `LoaderIdentity.java` — p. 19
- `LoadOnly.java` — p. 19

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Class loader finds bytes and defines class; loading does not necessarily initialize. — p. 20
- Bootstrap loads core classes; platform loads selected platform modules; application loads ordinary app classes. — p. 20
- Default delegation: already loaded -&gt; parent -&gt; own findClass. — p. 20
- Class identity = binary name + defining loader. — p. 20
- Class.forName(name,false,loader) requests no initialization. — p. 20

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What is a class loader? — p. 20
- What are the three built-in loaders? — p. 20
- Why does String.class.getClassLoader() return null? — p. 20
- What is parent delegation? — p. 20
- ClassNotFoundException vs NoClassDefFoundError? — p. 20
- Can the same class be loaded twice? — p. 20

</details>

<a name="book-01-chapter-05"></a>
### Chapter 05 — Loading, linking and initialization

**PDF pages:** pp. 21–26 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Verification • Preparation • Resolution • Symbolic references • Static initialization

**Detailed topics and study sections**

- 1. The three phases in one picture — p. 21
- 2. Loading: what is stored? — p. 21
- 3. Verification: is the class file valid? — p. 21
- 4. Preparation: allocate and initialize class-level defaults — p. 22
- 5. Resolution: convert symbolic references into runtime references — p. 23
- 6. Initialization: execute static actions in order — p. 24
- 7. Which operations trigger initialization? — p. 25
- 8. What if initialization fails? — p. 26
- 9. Interview revision: javac versus JVM phases — p. 26
- Notebook notes — p. 26

**Named Java examples** (code is inside the PDF):

- `PreparationDemo.java` — p. 22
- `SymbolicDemo.java` — p. 23
- `StaticOrder.java` — p. 24
- `InitTriggers.java` — p. 25
- `InitFailure.java` — p. 26

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Loading obtains class definition; linking verifies, prepares and resolves; initialization executes static actions. — p. 26
- VerifyError means invalid verification constraints; ClassFormatError means malformed structure. — p. 26
- Preparation sets defaults; explicit static assignments happen during initialization, with special constant handling. — p. 26
- Symbolic reference = name + descriptor; resolution connects it to runtime metadata, not copied source. — p. 26
- Resolution may be lazy; active use normally triggers initialization. — p. 26
- Class initialization is coordinated and normally happens once per class definition. — p. 26

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What does linking do? — p. 26
- Is resolution always completed before initialization? — p. 26
- What does initialization do? — p. 26
- Does import load classes? — p. 26
- Can a class be loaded but not initialized? — p. 26
- Can two threads execute the same class initializer concurrently? — p. 26

</details>

<a name="book-01-chapter-06"></a>
### Chapter 06 — JVM runtime data areas

**PDF pages:** pp. 27–32 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Heap • Java stacks and frames • Method area / Metaspace • PC register • Native stacks

**Detailed topics and study sections**

- 1. Why do we need different runtime data areas? — p. 27
- 2. Heap: the home of managed objects — p. 27
- 3. Java stack and stack frames — p. 28
- 4. Method area, runtime constant pool and Metaspace — p. 30
- 5. PC register and native method stack — p. 30
- 6. StackOverflowError versus OutOfMemoryError — p. 30
- 7. Practical JVM memory flags — p. 31
- 8. Interview questions — p. 32
- Notebook notes — p. 32

**Named Java examples** (code is inside the PDF):

- `HeapDemo.java` — p. 28
- `FrameDemo.java` — p. 29
- `RecursionDemo.java` — p. 30

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Shared: heap and method area. Per thread: Java stack, PC, native stack. — p. 32
- Each invocation has a conceptual frame with locals, operand stack and runtime constant-pool reference. — p. 32
- Class metadata uses Metaspace in HotSpot Java 21; String objects and Class mirrors are heap objects. — p. 32
- StackOverflowError usually means excessive depth; OOM has multiple memory/resource causes. — p. 32
- Heap size is not total JVM process memory. — p. 32

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Heap vs stack? — p. 32
- Where are local references and objects stored? — p. 32
- Where do static variables live? — p. 32
- Is method area the same as Metaspace? — p. 32
- Is JVM memory architecture the same as JMM? — p. 32

</details>

<a name="book-01-chapter-07"></a>
### Chapter 07 — Garbage collection and memory management

**PDF pages:** pp. 33–38 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Reachability • GC roots • Young/old generations • G1 and other collectors • Diagnostics

**Detailed topics and study sections**

- 1. Why Java needs garbage collection — p. 33
- 2. Reachability and GC roots — p. 33
- 3. Common ways objects become eligible — p. 34
- 4. Basic collection algorithms — p. 34
- 5. Generational collection: why young objects are treated differently — p. 34
- 6. Collector options in HotSpot Java 21 — p. 35
- 7. Strong, soft, weak and phantom references — p. 36
- 8. System.gc(), finalization and resource cleanup — p. 36
- 9. Backend memory leaks and troubleshooting — p. 37
- 10. Interview questions — p. 38
- Notebook notes — p. 38

**Named Java examples** (code is inside the PDF):

- `WeakDemo.java` — p. 36
- `ResourceDemo.java` — p. 36

<details>
<summary>Concept checklist — notebook revision notes</summary>

- GC reclaims unreachable objects, not objects that are merely no longer useful. — p. 38
- Tracing from roots collects unreachable cycles; nulling one reference is not enough if others remain. — p. 38
- Young generation exploits short-lived objects; survivors may promote to old. — p. 38
- G1 is region-based; collector choice depends on latency/throughput/memory goals. — p. 38
- System.gc() is not deterministic. Close resources explicitly. — p. 38
- Use GC logs, histograms and heap dumps carefully; retained paths explain leaks. — p. 38

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- When is an object eligible for garbage collection? — p. 38
- Can GC collect cyclic references? — p. 38
- Does setting an object reference to null immediately free memory? — p. 38
- What are young and old generations? — p. 38
- What is stop-the-world? — p. 38
- Can Java have memory leaks? — p. 38
- Which GC should you choose? — p. 38

</details>

<a name="book-01-chapter-08"></a>
### Chapter 08 — Execution engine, interpreter, JIT and JNI

**PDF pages:** pp. 39–42 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Bytecode execution • Hot methods • Optimization • Native methods and runtime boundaries

**Detailed topics and study sections**

- 1. Why not interpret everything forever? — p. 39
- 2. Example: a frequently executed validation operation — p. 40
- 3. Common JIT optimizations: conceptual level — p. 40
- 4. Native methods and JNI — p. 41
- 5. Practical backend examples — p. 41
- 6. Startup versus steady-state performance — p. 41
- Notebook notes — p. 42

**Named Java examples** (code is inside the PDF):

- `HotMethod.java` — p. 40

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Interpreter starts executing bytecode; JIT optimizes selected hot code to machine code. — p. 42
- HotSpot tiered compilation commonly uses C1/C2; exact thresholds are not interview essentials. — p. 42
- Inlining, escape analysis and scalar replacement explain why physical execution differs from diagrams. — p. 42
- JNI connects Java and native code; native dependencies reduce portability. — p. 42
- Measure warmup and realistic load; avoid naive one-run microbenchmarks. — p. 42

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What is the interpreter? — p. 42
- What does the JIT do? — p. 42
- What is JIT warmup? — p. 42
- Does JIT change Java semantics? — p. 42
- What is JNI? — p. 42

</details>

<a name="book-01-chapter-09"></a>
### Chapter 09 — Wrapper classes, boxing and unboxing

**PDF pages:** pp. 43–46 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Primitive wrappers • valueOf • Cache • Null unboxing • Numeric parsing and backend DTOs

**Detailed topics and study sections**

- 1. Why do we need wrapper classes? — p. 43
- 2. Boxing and unboxing — p. 43
- 3. Wrapper caching and identity traps — p. 44
- 4. Null unboxing and arithmetic — p. 45
- 5. parseInt, valueOf, compare and conversion — p. 45
- 6. Backend DTOs: int or Integer? — p. 46
- 7. Interview questions — p. 46
- Notebook notes — p. 46

**Named Java examples** (code is inside the PDF):

- `BoxingDemo.java` — p. 43
- `WrapperCache.java` — p. 44
- `UnboxingNull.java` — p. 45
- `ParsingDemo.java` — p. 45

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Eight wrappers represent primitives as immutable objects; List&lt;Integer&gt; is legal, List&lt;int&gt; is not. — p. 46
- Boxing via valueOf; unboxing via xxxValue methods. — p. 46
- Integer cache guarantees -128..127; outside range identity is not guaranteed. — p. 46
- Use value equality; watch null unboxing and different wrapper types. — p. 46
- parseInt returns int; valueOf returns Integer. — p. 46
- Nullable DTO fields can use wrappers; validate before calculations. — p. 46

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Why are wrapper classes needed? — p. 46
- What is autoboxing? — p. 46
- Why does Integer 127 == Integer 127 often return true? — p. 46
- Why is comparing wrappers with == dangerous? — p. 46
- Can unboxing throw NullPointerException? — p. 46
- Are wrappers mutable? — p. 46

</details>

<a name="book-01-chapter-10"></a>
### Chapter 10 — String, String pool and immutability

**PDF pages:** pp. 47–51 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Identity vs equality • Interning • Compact strings • Concatenation • Practical API usage

**Detailed topics and study sections**

- 1. Why String is special — p. 47
- 2. What is the String pool? — p. 47
- 3. How many objects are created by new String("Java")? — p. 48
- 4. Compile-time concatenation versus runtime concatenation — p. 48
- 5. Why Strings are immutable — p. 49
- 6. How String is implemented in modern OpenJDK — p. 49
- 7. Unicode, length and character indexing — p. 49
- 8. String methods and common pitfalls — p. 50
- 9. Backend use: validation and equality — p. 50
- 10. Interview questions — p. 51
- Notebook notes — p. 51

**Named Java examples** (code is inside the PDF):

- `StringImmutable.java` — p. 47
- `StringPoolDemo.java` — p. 47
- `ConcatDemo.java` — p. 48
- `UnicodeDemo.java` — p. 49
- `StringMethods.java` — p. 50

<details>
<summary>Concept checklist — notebook revision notes</summary>

- String is final and immutable; reassigning reference is not mutation. — p. 51
- Literals and compile-time constant expressions are interned; runtime concatenation differs. — p. 51
- new String creates distinct identity; equals checks contents; intern returns canonical reference. — p. 51
- Java 21 OpenJDK compact strings use byte[] and coder (implementation detail). — p. 51
- length counts UTF-16 code units, not necessarily code points or visible characters. — p. 51
- Use null-safe content equality, explicit charsets and appropriate locale rules. — p. 51

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- Is String mutable? — p. 51
- Why is String final? — p. 51
- Where is the String pool? — p. 51
- Difference between == and equals? — p. 51
- What does intern() return? — p. 51
- Does substring share the original char array? — p. 51
- What are compact strings? — p. 51

</details>

<a name="book-01-chapter-11"></a>
### Chapter 11 — StringBuilder and StringBuffer

**PDF pages:** pp. 52–55 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Mutable character sequences • Capacity and growth • Concatenation • Thread safety

**Detailed topics and study sections**

- 1. Why do we need a mutable string representation? — p. 52
- 2. Internal storage, length and capacity — p. 52
- 3. String concatenation: when the builder matters — p. 54
- 4. StringBuilder vs StringBuffer — p. 54
- 5. Practical API choices — p. 55
- Notebook notes — p. 55

**Named Java examples** (code is inside the PDF):

- `BuilderDemo.java` — p. 52
- `CapacityDemo.java` — p. 53
- `BuildReport.java` — p. 54
- `BuilderEquality.java` — p. 55

<details>
<summary>Concept checklist — notebook revision notes</summary>

- String immutable; StringBuilder and StringBuffer mutable. — p. 55
- Builder uses reusable storage; capacity grows as needed; repeated appends are amortized efficient. — p. 55
- Use StringBuilder for local text construction; StringBuffer synchronizes individual methods. — p. 55
- toString returns an immutable snapshot. Builders use identity equals. — p. 55
- Modern + concatenation may use invokedynamic; avoid repetitive + inside growing loops. — p. 55

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Why is StringBuilder faster for many appends? — p. 55
- What is the default StringBuilder capacity? — p. 55
- What is difference between length and capacity? — p. 55
- Is StringBuffer always safe for compound operations? — p. 55
- Does Java always translate + to StringBuilder? — p. 55

</details>

<a name="book-01-chapter-12"></a>
### Chapter 12 — Object class, equals, hashCode and toString

**PDF pages:** pp. 56–60 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Root class • Logical equality • Hash contract • Debugging and safe domain identity

**Detailed topics and study sections**

- 1. Object is the root of the class hierarchy — p. 56
- 2. Default toString and object identity — p. 56
- 3. Why override equals and hashCode together? — p. 57
- 4. Equality and hashCode contracts — p. 58
- 5. Mutable keys break lookup assumptions — p. 59
- 6. toString in real backend applications — p. 59
- 7. Other Object methods: working knowledge — p. 59
- Notebook notes — p. 60

**Named Java examples** (code is inside the PDF):

- `ObjectDemo.java` — p. 56
- `EqualityDemo.java` — p. 57
- `MutableKey.java` — p. 59

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Object is root of ordinary class hierarchy; primitives are not Objects. — p. 60
- Default equals = identity; default toString = class name + @ + hex hash. — p. 60
- Override equals(Object) and hashCode consistently. Equal implies equal hash; converse false. — p. 60
- Use immutable equality-relevant map keys. — p. 60
- toString for diagnostics, not secrets or stable serialization. — p. 60

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Why override hashCode when overriding equals? — p. 60
- Can two unequal objects have equal hash codes? — p. 60
- Is hashCode a memory address? — p. 60
- What if I override equals(MyClass)? — p. 60
- What is the difference between identity and logical equality? — p. 60

</details>

<a name="book-01-chapter-13"></a>
### Chapter 13 — The static keyword and class-level behavior

**PDF pages:** pp. 61–65 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Static fields • Methods • Blocks • Nested classes • Overloading and hiding

**Detailed topics and study sections**

- 1. What does static actually mean? — p. 61
- 2. Static variables and constants — p. 62
- 3. Static methods: where they are used — p. 62
- 4. Static initialization blocks — p. 62
- 5. Static nested classes versus inner classes — p. 63
- 6. Static method overloading versus hiding — p. 64
- 7. Static synchronization and Spring Boot design — p. 65
- Notebook notes — p. 65

**Named Java examples** (code is inside the PDF):

- `StaticFields.java` — p. 61
- `StaticUtility.java` — p. 62
- `StaticBlock.java` — p. 63
- `NestedDemo.java` — p. 63
- `StaticHiding.java` — p. 64

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Static field belongs to class definition; instance field belongs to object. — p. 65
- Static method has no this; utility/factory methods are common uses. — p. 65
- Static block runs during class initialization; instance blocks run per construction. — p. 65
- Static nested class needs no enclosing instance; inner class has one. — p. 65
- Static methods overload and hide, not override. Class-qualified calls clarify binding. — p. 65
- static final reference is not automatically immutable; static shared data is not automatically thread-safe. — p. 65

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- What is static in Java? — p. 65
- Can static methods be overloaded? — p. 65
- Can static methods be overridden? — p. 65
- Can static methods access nonstatic members? — p. 65
- When does a static block execute? — p. 65
- Is static final always immutable? — p. 65
- What does static synchronized lock? — p. 65

</details>

<a name="book-01-chapter-14"></a>
### Chapter 14 — Practical revision and interview preparation

**PDF pages:** pp. 66–71 · [Open book](Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf) · [Back to chapter table](#book-01)

**Core concepts:** Output prediction • JVM troubleshooting • Interview flashcards • Final notebook checklist

**Detailed topics and study sections**

- 1. Trace a program end to end — p. 66
- 2. Predict the output before reading the answer — p. 66
  - 01. Compile-time constant — p. 66
  - 02. Boxed static final — p. 66
  - 03. Field versus local — p. 67
  - 04. Static initialization order — p. 67
  - 05. Class loader — p. 67
  - 06. String identity — p. 67
  - 07. Constant folding — p. 67
  - 08. Wrapper comparison — p. 67
  - 09. Null unboxing — p. 67
  - 10. Builder snapshot — p. 67
  - 11. Default equality — p. 67
  - 12. Final reference — p. 68
  - 13. Static method hiding — p. 68
  - 14. Reachability — p. 68
- 3. Diagnose a backend JVM problem — p. 68
- 4. Final interview questions — p. 68
- 5. Final notebook cheat sheet — p. 70
- 6. Mastery checklist and depth boundaries — p. 71
- 7. Standard references for further reading — p. 71

**Named Java examples** (code is inside the PDF):

- `FullFlow.java` — p. 66

<details>
<summary>Indexed interview questions (41) — answers in PDF</summary>

- 01. What makes Java platform-independent? — p. 68
- 02. What are JDK, JRE and JVM? — p. 68
- 03. What does javac do? — p. 68
- 04. What happens when java Main runs? — p. 68
- 05. Why is bytecode not machine code? — p. 68
- 06. What is the constant pool? — p. 69
- 07. Main JVM subsystems? — p. 69
- 08. What is a class loader? — p. 69
- 10. What is parent delegation? — p. 69
- 11. What determines class identity? — p. 69
- 12. Class lifecycle phases? — p. 69
- 13. What is verification? — p. 69
- 14. What happens in preparation? — p. 69
- 15. Symbolic reference resolution? — p. 69
- 16. When does a static initializer run? — p. 69
- 17. Does reading static final int always initialize class? — p. 69
- 18. What if class initialization fails? — p. 69
- 19. Heap vs stack? — p. 69
- 20. What is in a stack frame? — p. 69
- 21. Method area vs Metaspace? — p. 69
- 22. Runtime constant pool vs String pool? — p. 69
- 23. What is the PC register? — p. 69
- 24. What are GC roots? — p. 69
- 25. Can unreachable cycles be collected? — p. 69
- 26. Young-generation hypothesis? — p. 69
- 27. Can Java leak memory? — p. 69
- 28. Does System.gc guarantee collection? — p. 69
- 29. What is JIT? — p. 69
- 30. Why warm up benchmarks? — p. 69
- 31. What is JNI? — p. 69
- 32. Why wrappers? — p. 69
- 33. Why does Integer identity sometimes match? — p. 69
- 34. What is null unboxing? — p. 69
- 35. Why String immutability? — p. 69
- 36. What is intern? — p. 70
- 37. String vs Builder vs Buffer? — p. 70
- 38. What does Object.toString return? — p. 70
- 39. equals/hashCode contract? — p. 70
- 40. Can static methods override? — p. 70
- 41. Is static final mutable? — p. 70
- 42. Are Spring singleton beans thread-safe? — p. 70

</details>

[Back to book catalog](#book-catalog)


---

<a name="book-02"></a>
## 02. Object-Oriented Programming

**PDF:** [Java_OOP_Expanded_Study_Book.pdf](Java_OOP_Expanded_Study_Book.pdf) · **Pages:** 61 · **Chapters/lessons:** 12

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Chapter 01 | [Classes, objects and references](#book-02-chapter-01) | 3–6 |
| Chapter 02 | [Constructors and initialization](#book-02-chapter-02) | 7–10 |
| Chapter 03 | [this, super and access modifiers](#book-02-chapter-03) | 11–14 |
| Chapter 04 | [Encapsulation and immutability](#book-02-chapter-04) | 15–19 |
| Chapter 05 | [Inheritance and IS-A relationships](#book-02-chapter-05) | 20–23 |
| Chapter 06 | [Polymorphism and method overloading](#book-02-chapter-06) | 24–26 |
| Chapter 07 | [Overriding and runtime dispatch](#book-02-chapter-07) | 27–31 |
| Chapter 08 | [Abstraction, abstract classes and interfaces](#book-02-chapter-08) | 32–38 |
| Chapter 09 | [Object class, equality and hashing](#book-02-chapter-09) | 39–43 |
| Chapter 10 | [Object relationships and UML](#book-02-chapter-10) | 44–48 |
| Chapter 11 | [Composition over inheritance and backend design](#book-02-chapter-11) | 49–53 |
| Chapter 12 | [Practical OOP design and interview revision](#book-02-chapter-12) | 54–61 |

<a name="book-02-chapter-01"></a>
### Chapter 01 — Classes, objects and references

**PDF pages:** pp. 3–6 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** State • Behavior • Identity • Object creation and reference semantics

**Detailed topics and study sections**

- 1. Why object-oriented programming? — p. 3
- 2. What happens during object creation? — p. 4
- 3. Reference assignment does not copy an object — p. 5
- 4. Static and instance members — p. 5
- 5. Backend relevance and common mistakes — p. 6
  - Practice — p. 6
- Notebook notes — p. 6

**Named Java examples** (code is inside the PDF):

- `CarDemo.java` — p. 3
- `AliasDemo.java` — p. 5
- `InstanceDemo.java` — p. 6

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Class = type declaration; object = instance; reference = value pointing to object or null. — p. 6
- Each instance has its own instance fields. Static members belong to the class definition. — p. 6
- new allocates and initializes an instance, then returns a reference. — p. 6
- Java passes reference values by value; aliases are not copies. — p. 6
- Keep Spring service beans stateless unless shared mutable state is deliberately protected. — p. 6

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Why is a class not an object? — p. 6
- Does new always invoke a constructor? — p. 6
- Can two references point to one object? — p. 6
- Is Java pass-by-reference? — p. 6
- What happens when a reference becomes null? — p. 6

</details>

<a name="book-02-chapter-02"></a>
### Chapter 02 — Constructors and initialization

**PDF pages:** pp. 7–10 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Default constructors • Overloading • Chaining • Initialization order

**Detailed topics and study sections**

- 1. Why do constructors exist? — p. 7
- 2. Constructor chaining in Java 21 — p. 7
- 3. Exact initialization order: predict the output — p. 8
- 4. Avoid calling overridable methods from constructors — p. 9
- 5. Constructors in Spring Boot — p. 10
- 6. Interview questions — p. 10
  - Practice — p. 10
- Notebook notes — p. 10

**Named Java examples** (code is inside the PDF):

- `ConstructorDemo.java` — p. 7
- `InitOrder.java` — p. 8
- `ConstructorDispatch.java` — p. 9

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Constructor: class name, no return type, initializes an instance. — p. 10
- Default constructor appears only when no constructor is declared. — p. 10
- In Java 21, this(...) or super(...) must be first in a constructor. — p. 10
- Superclass construction precedes subclass instance initialization. — p. 10
- Do not call overridable methods or expose this during construction. — p. 10
- Prefer constructor injection for required Spring collaborators. — p. 10

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Can a constructor be private? — p. 10
- Can a constructor be static, final or abstract? — p. 10
- What is the difference between overloading and chaining? — p. 10
- What if a superclass only has a parameterized constructor? — p. 10
- Can an abstract class have a constructor? — p. 10

</details>

<a name="book-02-chapter-03"></a>
### Chapter 03 — this, super and access modifiers

**PDF pages:** pp. 11–14 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Receiver references • Member selection • Visibility and packages

**Detailed topics and study sections**

- 1. Understanding this — p. 11
- 2. Understanding super — p. 11
- 3. Java access modifiers — p. 12
- 4. The protected cross-package trap — p. 13
- 5. final, static and private: distinct meanings — p. 13
- 6. Backend design and interview questions — p. 13
  - Practice — p. 14
- Notebook notes — p. 14

**Named Java examples** (code is inside the PDF):

- `ThisDemo.java` — p. 11
- `SuperDemo.java` — p. 12

<details>
<summary>Concept checklist — notebook revision notes</summary>

- this = current object; super = superclass member/constructor selection. — p. 14
- this(...) and super(...) are constructor calls, not arbitrary methods. — p. 14
- private, package-private, protected, public express access boundaries. — p. 14
- Cross-package protected access is restricted to the subclass context and appropriate receiver type. — p. 14
- Field hiding and static method hiding are not runtime overriding. — p. 14

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Is this available inside a static method? — p. 13
- Does super create another object? — p. 13
- Are fields polymorphic? — p. 13
- Can private superclass fields exist in a subclass instance? — p. 13

</details>

<a name="book-02-chapter-04"></a>
### Chapter 04 — Encapsulation and immutability

**PDF pages:** pp. 15–19 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Protecting invariants • Defensive copies • API design

**Detailed topics and study sections**

- 1. Encapsulation is more than getters and setters — p. 15
- 2. Data hiding versus encapsulation — p. 16
- 3. Representation exposure: a subtle bug — p. 17
- 4. Designing an immutable Java class — p. 18
- 5. Spring Boot and interview questions — p. 18
  - Practice — p. 19
- Notebook notes — p. 19

**Named Java examples** (code is inside the PDF):

- `AccountDemo.java` — p. 16
- `CopyDemo.java` — p. 17
- `ImmutableDemo.java` — p. 18

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Encapsulation protects object rules using a controlled API. — p. 19
- private alone is not sufficient; avoid unrestricted setters and mutable representation leaks. — p. 19
- final reference is not the same as immutable object. — p. 19
- Defensive copies protect ownership; collection copies are usually shallow. — p. 19
- Prefer immutable DTOs/value objects when appropriate, but respect persistence framework needs. — p. 19

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Does private make an object thread-safe? — p. 18
- Is a class with getters and setters automatically well encapsulated? — p. 18
- What is the difference between immutable and unmodifiable? — p. 19
- Can an immutable class have a mutable field type? — p. 19
- What is an invariant? — p. 19

</details>

<a name="book-02-chapter-05"></a>
### Chapter 05 — Inheritance and IS-A relationships

**PDF pages:** pp. 20–23 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** extends • Superclass state • Substitution • Hierarchy limitations

**Detailed topics and study sections**

- 1. Why inheritance exists — p. 20
- 2. What is inherited and what is not? — p. 21
- 3. Upcasting and downcasting — p. 21
- 4. Types of inheritance and the diamond problem — p. 22
- 5. Inheritance is not always the right choice — p. 22
- 6. Backend example — p. 23
  - Practice — p. 23
- Notebook notes — p. 23

**Named Java examples** (code is inside the PDF):

- `AnimalDemo.java` — p. 20
- `CastingDemo.java` — p. 21

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Inheritance expresses IS-A and allows specialization of a compatible contract. — p. 23
- One direct superclass, multiple interfaces. — p. 23
- Constructors are not inherited; superclass construction runs first. — p. 23
- Upcast is implicit; unsafe downcast can throw ClassCastException. — p. 23
- Prefer subtype substitutability rather than inheritance solely to reuse code. — p. 23

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Does Java support multiple inheritance? — p. 23
- Can a subclass override a private or final method? — p. 23
- Why call super(...) in a constructor? — p. 23
- What is upcasting? — p. 23
- When should you avoid inheritance? — p. 23

</details>

<a name="book-02-chapter-06"></a>
### Chapter 06 — Polymorphism and method overloading

**PDF pages:** pp. 24–26 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Compile-time selection • Conversion rules • Ambiguous calls

**Detailed topics and study sections**

- 1. Two distinct meanings of polymorphism — p. 24
- 2. Method overloading from scratch — p. 24
- 3. How the compiler chooses an overload — p. 25
- 4. Ambiguity and null — p. 25
- 5. The reference type determines overload selection — p. 26
- 6. API design and interview questions — p. 26
  - Practice — p. 26
- Notebook notes — p. 26

**Named Java examples** (code is inside the PDF):

- `OverloadDemo.java` — p. 24
- `ConversionDemo.java` — p. 25
- `StaticTypeDemo.java` — p. 26

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Overloading = same method name, distinct parameter signatures. — p. 26
- Return type, parameter name and throws clause alone cannot create overloads. — p. 26
- Resolution: strict fixed arity, loose fixed arity, then variable arity; most specific applicable method wins. — p. 26
- Compile-time expression types determine overload selection. — p. 26
- Ambiguous overloads fail to compile; static and constructors can be overloaded. — p. 26

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Can static methods be overloaded? — p. 26
- Can methods be overloaded by return type alone? — p. 26
- Which is preferred: widening or boxing? — p. 26
- What happens with null and unrelated overloads? — p. 26
- Is the runtime argument class used to select an overload? — p. 26

</details>

<a name="book-02-chapter-07"></a>
### Chapter 07 — Overriding and runtime dispatch

**PDF pages:** pp. 27–31 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Covariant returns • Static hiding • Bytecode mental model

**Detailed topics and study sections**

- 1. What happens when a method is overridden? — p. 27
- 2. Rules for overriding — p. 28
- 3. Static method hiding versus overriding — p. 29
- 4. Overloading and overriding together — p. 29
- 5. Essential JVM internals — p. 30
- 6. Practical use and interview questions — p. 31
  - Practice — p. 31
- Notebook notes — p. 31

**Named Java examples** (code is inside the PDF):

- `DispatchDemo.java` — p. 27
- `CovariantDemo.java` — p. 28
- `HidingDemo.java` — p. 29
- `CombinedDispatch.java` — p. 29
- `BytecodeDemo.java` — p. 30

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Overriding changes implementation of an inherited instance method. — p. 31
- Reference type selects visible overloads; runtime receiver selects the virtual implementation. — p. 31
- Covariant return, non-reduced access, no broader checked exceptions. — p. 31
- Static methods and fields are hidden, not overridden. — p. 31
- Know invokevirtual, invokeinterface, invokestatic and invokespecial at a conceptual level. — p. 31

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What is dynamic method dispatch? — p. 31
- Can we override a static method? — p. 31
- Can overriding reduce public visibility to protected? — p. 31
- Can we override a method and throw Exception when the parent throws IOException? — p. 31
- What is a covariant return type? — p. 31
- What is the difference between super.show() and this.show()? — p. 31

</details>

<a name="book-02-chapter-08"></a>
### Chapter 08 — Abstraction, abstract classes and interfaces

**PDF pages:** pp. 32–38 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Contracts • Default methods • Interface conflict resolution

**Detailed topics and study sections**

- 1. What is abstraction? — p. 32
- 2. Abstract classes — p. 33
- 3. Interfaces — p. 34
- 4. Modern interface features: Java 8 and Java 9 — p. 34
- 5. Resolving default method conflicts — p. 35
- 6. Abstract class versus interface — p. 36
- 7. Spring Boot application — p. 37
  - Practice — p. 37
- Notebook notes — p. 38

**Named Java examples** (code is inside the PDF):

- `VehicleDemo.java` — p. 33
- `SenderDemo.java` — p. 34
- `ModernInterfaceDemo.java` — p. 35
- `DefaultConflictDemo.java` — p. 36

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Abstraction exposes a contract, not irrelevant implementation details. — p. 38
- Abstract classes may hold state, constructors and both abstract/concrete methods. — p. 38
- Interfaces express contracts and support multiple implementation inheritance of defaults with conflict rules. — p. 38
- Java 8: default/static interface methods; Java 9: private helpers. — p. 38
- Class concrete implementation wins over compatible interface defaults; unrelated default conflicts require an override. — p. 38
- In Spring, depend on meaningful contracts and inject implementations. — p. 38

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Can an abstract class have a constructor and concrete methods? — p. 37
- Can an abstract class have no abstract methods? — p. 37
- Can an interface have a constructor or instance field? — p. 37
- Why did Java introduce default methods? — p. 37
- Can an interface method be private? — p. 37
- What if two interfaces declare the same default method? — p. 37

</details>

<a name="book-02-chapter-09"></a>
### Chapter 09 — Object class, equality and hashing

**PDF pages:** pp. 39–43 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Identity • equals() / hashCode() • toString() • Records

**Detailed topics and study sections**

- 1. Why Object matters in OOP — p. 39
- 2. Identity versus logical equality — p. 39
- 3. Implementing equals and hashCode correctly — p. 40
- 4. Mutable map keys: a real problem — p. 41
- 5. Equality across inheritance and records — p. 42
- 6. toString() and production logging — p. 42
  - Practice — p. 42
- Notebook notes — p. 43

**Named Java examples** (code is inside the PDF):

- `EqualityDemo.java` — p. 39
- `ValueEquality.java` — p. 40
- `MutableKeyDemo.java` — p. 41
- `RecordDemo.java` — p. 42

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Reference == compares identity; equals compares according to the type contract. — p. 43
- equals: reflexive, symmetric, transitive, consistent, non-null never equals null. — p. 43
- Equal objects must have equal hashCode; collisions are allowed. — p. 43
- Avoid mutable equality-relevant map keys. — p. 43
- Records generate value-like methods but remain shallowly immutable. — p. 43

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Can unequal objects have equal hash codes? — p. 42
- What if you override equals but not hashCode? — p. 42
- Can hashCode change? — p. 42
- What does Object.toString() return? — p. 42
- Why prefer immutable keys? — p. 42

</details>

<a name="book-02-chapter-10"></a>
### Chapter 10 — Object relationships and UML

**PDF pages:** pp. 44–48 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Association • Aggregation • Composition • Dependency • IS-A / HAS-A

**Detailed topics and study sections**

- 1. Objects collaborate rather than stand alone — p. 44
- 2. Association: a structural connection — p. 44
- 3. Aggregation: a whole with independently existing parts — p. 45
- 4. Composition: strong ownership — p. 46
- 5. Compare the relationships — p. 46
- 6. Dependency, generalization and realization — p. 47
  - Practice — p. 47
- Notebook notes — p. 48

**Named Java examples** (code is inside the PDF):

- `AssociationDemo.java` — p. 44
- `AggregationDemo.java` — p. 45
- `CompositionDemo.java` — p. 46

<details>
<summary>Concept checklist — notebook revision notes</summary>

- IS-A: inheritance or interface-based subtyping. HAS-A: collaboration or ownership. — p. 48
- Association is a structural link; aggregation is a weak whole-part relationship; composition is strong ownership. — p. 48
- UML hollow diamond = aggregation; filled diamond = composition; diamond at whole end. — p. 48
- Multiplicity describes allowed counts, not a specific Java data structure. — p. 48
- Object ownership semantics and GC/persistence lifecycle are separate. — p. 48

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- What is the difference between aggregation and composition? — p. 47
- Does Java have an aggregation or composition keyword? — p. 47
- Does a composite part immediately disappear from heap when the whole is deleted? — p. 47
- What is the difference between association and dependency? — p. 47

</details>

<a name="book-02-chapter-11"></a>
### Chapter 11 — Composition over inheritance and backend design

**PDF pages:** pp. 49–53 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Delegation • Strategy • Dependency injection • Coupling and cohesion

**Detailed topics and study sections**

- 1. Why prefer composition for changing behavior? — p. 49
- 2. Decorator: adding behavior without changing the original — p. 50
- 3. Inheritance versus composition — p. 51
- 4. Coupling and cohesion — p. 51
- 5. Dependency inversion, injection and inversion of control — p. 51
- 6. SOLID: supporting interview awareness — p. 52
  - Practice — p. 53
- Notebook notes — p. 53

**Named Java examples** (code is inside the PDF):

- `StrategyDemo.java` — p. 50
- `DecoratorDemo.java` — p. 50

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Prefer delegation for independently varying behavior. — p. 53
- Strategy swaps algorithms; Decorator adds behavior around a contract. — p. 53
- High cohesion: focused responsibility. Low coupling: minimal dependence on implementation details. — p. 53
- Dependency inversion is a principle; constructor injection is a technique. — p. 53
- SOLID guides design, not the number of classes. — p. 53

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Why is composition often preferred to inheritance? — p. 52
- Strategy vs Decorator? — p. 52
- Dependency inversion vs injection? — p. 52
- What are low coupling and high cohesion? — p. 52

</details>

<a name="book-02-chapter-12"></a>
### Chapter 12 — Practical OOP design and interview revision

**PDF pages:** pp. 54–61 · [Open book](Java_OOP_Expanded_Study_Book.pdf) · [Back to chapter table](#book-02)

**Core concepts:** Mini project • Output prediction • Interview bank • Mastery checklist

**Detailed topics and study sections**

- 1. Design a mortgage application workflow — p. 54
- 2. Explain the design choices — p. 56
- 3. How the same idea looks in Spring Boot — p. 56
- 4. Output prediction and compilation drills — p. 56
  - 01. Reference aliasing — p. 56
  - 02. Constructor chain — p. 57
  - 03. Overload resolution — p. 57
  - 04. Ambiguous null — p. 57
  - 05. Runtime polymorphism — p. 57
  - 06. Static hiding — p. 57
  - 07. Field hiding — p. 57
  - 08. Covariant return — p. 57
  - 09. Access reduction — p. 57
  - 10. Immutable reference — p. 57
  - 11. Object equality — p. 57
  - 12. Interface conflict — p. 58
- 5. Frequently asked interview questions — p. 58
- 6. Final notebook cheat sheet — p. 60
- 7. Mastery checklist — p. 61
- 8. Standard references for deeper reading — p. 61

**Named Java examples** (code is inside the PDF):

- `MortgageDesignDemo.java` — p. 55

<details>
<summary>Indexed interview questions (40) — answers in PDF</summary>

- 01. Four pillars of OOP? — p. 58
- 02. Class versus object? — p. 58
- 03. Is Java pass-by-reference? — p. 58
- 04. What happens during new? — p. 58
- 05. Default constructor? — p. 58
- 06. Can constructors be overloaded or overridden? — p. 58
- 07. this vs super? — p. 58
- 08. Constructor chaining in Java 21? — p. 58
- 09. Initialization order? — p. 58
- 10. Why avoid virtual calls in constructors? — p. 58
- 11. What is encapsulation? — p. 58
- 12. Does private mean thread-safe? — p. 58
- 13. How to design an immutable class? — p. 58
- 14. What is inheritance? — p. 58
- 15. Does Java support multiple class inheritance? — p. 58
- 16. Upcasting vs downcasting? — p. 58
- 17. Overloading vs overriding? — p. 58
- 18. Can return type alone overload a method? — p. 58
- 19. Can static methods be overridden? — p. 58
- 20. Can private methods be overridden? — p. 58
- 21. Can final methods be overridden? — p. 58
- 22. Covariant return? — p. 58
- 23. Broader checked exceptions in override? — p. 58
- 24. Dynamic dispatch? — p. 58
- 25. How does JVM invoke virtual methods? — p. 58
- 26. What is abstraction? — p. 58
- 27. Abstract class vs interface? — p. 59
- 28. Can abstract classes have constructors? — p. 59
- 29. Can an abstract class contain no abstract methods? — p. 59
- 30. Java 8 and 9 interface features? — p. 59
- 31. Default-method conflicts? — p. 59
- 32. == versus equals? — p. 59
- 33. equals/hashCode contract? — p. 59
- 34. Association, aggregation, composition? — p. 59
- 35. IS-A vs HAS-A? — p. 59
- 36. Why composition over inheritance? — p. 59
- 37. Dependency injection? — p. 59
- 38. How does Spring use polymorphism? — p. 59
- 39. Is a Spring singleton automatically thread-safe? — p. 59
- 40. How to test an API-calling service? — p. 59

</details>

[Back to book catalog](#book-catalog)


---

<a name="book-03"></a>
## 03. Generics

**PDF:** [Java_Generics_Expanded_Study_Book.pdf](Java_Generics_Expanded_Study_Book.pdf) · **Pages:** 51 · **Chapters/lessons:** 13

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Lesson 21.1 | [Why Generics exist](#book-03-chapter-01) | 3–5 |
| Lesson 21.2 | [Generic classes and interfaces](#book-03-chapter-02) | 6–8 |
| Lesson 21.3 | [Generic methods, constructors and inference](#book-03-chapter-03) | 9–11 |
| Lesson 21.4 | [Bounded type parameters](#book-03-chapter-04) | 12–14 |
| Lesson 21.5 | [Generic inheritance and invariance](#book-03-chapter-05) | 15–17 |
| Lesson 21.6 | [Wildcards and wildcard capture](#book-03-chapter-06) | 18–22 |
| Lesson 21.7 | [PECS and flexible API design](#book-03-chapter-07) | 23–27 |
| Lesson 21.8 | [Type erasure and compiler internals](#book-03-chapter-08) | 28–31 |
| Lesson 21.9 | [Bridge methods and erased polymorphism](#book-03-chapter-09) | 32–34 |
| Lesson 21.10 | [Raw types, unchecked operations and heap pollution](#book-03-chapter-10) | 35–38 |
| Lesson 21.11 | [Generic restrictions and generic arrays](#book-03-chapter-11) | 39–42 |
| Lesson 21.12 | [Generics in Collections and Spring Boot](#book-03-chapter-12) | 43–46 |
| Lesson 21.13 | [Practical interview problems and revision](#book-03-chapter-13) | 47–51 |

<a name="book-03-chapter-01"></a>
### Lesson 21.1 — Why Generics exist

**PDF pages:** pp. 3–5 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Object references • Compile-time checking • Parameterized types

**Detailed topics and study sections**

- 1. Start with the problem, not the syntax — p. 3
- 2. The same design with a type parameter — p. 3
- 3. Raw collections versus parameterized collections — p. 4
- 4. Vocabulary and mental model — p. 5
  - Practice — p. 5
- Notebook notes — p. 5

**Named Java examples** (code is inside the PDF):

- `RawVsTyped.java` — p. 4

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Generics were introduced in Java 5. — p. 5
- T is a type parameter; String is a type argument. — p. 5
- Parameterized types prevent many wrong insertions at compile time. — p. 5
- Raw types weaken the checks; avoid them in new code. — p. 5

</details>

<details>
<summary>Indexed interview questions (2) — answers in PDF</summary>

- Why were generics introduced? — p. 5
- Do generics prevent every ClassCastException? — p. 5

</details>

<a name="book-03-chapter-02"></a>
### Lesson 21.2 — Generic classes and interfaces

**PDF pages:** pp. 6–8 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Type parameters • Multiple arguments • Generic inheritance • Reusable contracts

**Detailed topics and study sections**

- 1. Building a generic class from scratch — p. 6
- 2. Naming conventions and multiple type parameters — p. 6
- 3. Generic interfaces — p. 7
- 4. Inheritance and substituting type arguments — p. 8
- 5. Static members and class type variables — p. 8
  - Practice — p. 8
- Notebook notes — p. 8

**Named Java examples** (code is inside the PDF):

- `BoxDemo.java` — p. 6
- `PairDemo.java` — p. 7
- `RepositoryDemo.java` — p. 7

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use class-level parameters when multiple operations share one type contract. — p. 8
- Multiple arguments express independent types; a generic interface can be fixed or forwarded by its implementation. — p. 8
- Static members cannot use an enclosing class type variable directly. — p. 8
- Parameterized types accept reference types, not primitives. — p. 8

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- Can a class have more than one type parameter? — p. 8
- Can a generic interface be implemented by a non-generic class? — p. 8
- Can a generic class have ordinary non-generic methods? — p. 8

</details>

<a name="book-03-chapter-03"></a>
### Lesson 21.3 — Generic methods, constructors and inference

**PDF pages:** pp. 9–11 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Method-level type variables • Diamond • Target typing • Explicit witnesses

**Detailed topics and study sections**

- 1. What makes a method generic? — p. 9
- 2. Class-level T versus method-level T — p. 9
- 3. Generic constructors — p. 10
- 4. How type inference works at a conceptual level — p. 10
- 5. Type parameters can express relationships — p. 11
  - Practice — p. 11
- Notebook notes — p. 11

**Named Java examples** (code is inside the PDF):

- `GenericMethodDemo.java` — p. 9
- `ConstructorDemo.java` — p. 10

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Generic method syntax: &lt;T&gt; before the return type. — p. 11
- Method type variables are independent of class type variables. — p. 11
- Generic constructors can exist in non-generic classes. — p. 11
- Diamond and target typing reduce repetition; var does not mean dynamic typing. — p. 11

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- What is the syntax for a generic method? — p. 11
- Can the return type alone define a generic method? — p. 11
- When does type inference happen? — p. 11

</details>

<a name="book-03-chapter-04"></a>
### Lesson 21.4 — Bounded type parameters

**PDF pages:** pp. 12–14 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Upper bounds • Multiple bounds • Comparable • Compile-time contracts

**Detailed topics and study sections**

- 1. Why do we need bounds? — p. 12
- 2. Bounded generic classes — p. 13
- 3. Multiple bounds and intersection types — p. 13
- 4. A more flexible Comparable bound — p. 14
- 5. Type parameters versus ordinary supertype parameters — p. 14
  - Practice — p. 14
- Notebook notes — p. 14

**Named Java examples** (code is inside the PDF):

- `NumberDemo.java` — p. 12
- `BoundedMax.java` — p. 13

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Bounds constrain legal type arguments and expose guaranteed methods. — p. 14
- Syntax: &lt;T extends Number&gt;; multiple bounds: &lt;T extends Number &amp; Comparable&lt;T&gt;&gt;. — p. 14
- Only one class bound is permitted, and it must be first. — p. 14
- Use an ordinary superclass parameter if a generic relationship is unnecessary. — p. 14

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- Can a type parameter have a lower bound, such as &lt;T super Integer&gt;? — p. 14
- Does extends in a bound require a class? — p. 14
- What is the default bound of T? — p. 14

</details>

<a name="book-03-chapter-05"></a>
### Lesson 21.5 — Generic inheritance and invariance

**PDF pages:** pp. 15–17 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Subtyping • Mutable containers • Arrays versus generic collections

**Detailed topics and study sections**

- 1. The most important misconception — p. 15
- 2. Understand the two dimensions of inheritance — p. 15
- 3. Why arrays behave differently — p. 16
- 4. Designing a flexible method without breaking type safety — p. 16
  - Practice — p. 17
- Notebook notes — p. 17

**Named Java examples** (code is inside the PDF):

- `ArrayCovariance.java` — p. 16

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Generic types are invariant: Integer &lt;: Number does not imply List&lt;Integer&gt; &lt;: List&lt;Number&gt;. — p. 17
- ArrayList&lt;Integer&gt; &lt;: List&lt;Integer&gt; &lt;: Collection&lt;Integer&gt; is valid. — p. 17
- Reference arrays are covariant and perform runtime store checks. — p. 17
- Use wildcards to express safe flexibility at method boundaries. — p. 17

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- Is List&lt;String&gt; a subtype of List&lt;Object&gt;? — p. 16
- Is ArrayList&lt;String&gt; a subtype of List&lt;String&gt;? — p. 17
- Why is array covariance dangerous? — p. 17

</details>

<a name="book-03-chapter-06"></a>
### Lesson 21.6 — Wildcards and wildcard capture

**PDF pages:** pp. 18–22 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Unknown element types • Upper and lower bounds • Read/write guarantees

**Detailed topics and study sections**

- 1. Unbounded wildcard: List&lt;?&gt; — p. 18
- 2. List&lt;?&gt; versus List&lt;Object&gt; versus raw List — p. 18
- 3. Upper-bounded wildcard: ? extends Number — p. 18
- 4. Lower-bounded wildcard: ? super Integer — p. 19
- 5. The wildcard read/write matrix — p. 20
- 6. Wildcard capture: why set(get()) may fail — p. 21
- Interview review and practice — p. 22
  - Practice — p. 22
  - Additional prediction — null and mutation — p. 22
- Notebook notes — p. 22

**Named Java examples** (code is inside the PDF):

- `WildcardSum.java` — p. 19
- `WildcardSink.java` — p. 20
- `CaptureDemo.java` — p. 21

<details>
<summary>Concept checklist — notebook revision notes</summary>

- ? means unknown reference type. — p. 22
- ? extends T: read as T, no arbitrary non-null insertion. — p. 22
- ? super T: insert T or its subtypes, read as Object. — p. 22
- Wildcard restrictions are compile-time guarantees, not immutability. — p. 22
- A generic helper can capture a wildcard without unsafe casts. — p. 22

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Does List&lt;? — p. 22
- Can you add to List&lt;? — p. 22
- Can you read from List&lt;? — p. 22
- What is wildcard capture? — p. 22

</details>

<a name="book-03-chapter-07"></a>
### Lesson 21.7 — PECS and flexible API design

**PDF pages:** pp. 23–27 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Producer Extends, Consumer Super • Copy • Comparable • Functional interfaces

**Detailed topics and study sections**

- 1. Understand the rule through a real operation — p. 23
- 2. Derive the signature of a copy operation — p. 23
- 3. Compare with Collections.copy — p. 24
- 4. When not to use a wildcard — p. 24
- 5. PECS in Comparator, Consumer and Function — p. 25
- 6. Comparable with a super bound — p. 26
- Interview review and practice — p. 27
  - Practice — p. 27
  - Additional prediction — which direction is valid? — p. 27
- Notebook notes — p. 27

**Named Java examples** (code is inside the PDF):

- `PecsCopy.java` — p. 24
- `FlexibleFunction.java` — p. 25
- `ComparableDemo.java` — p. 26

<details>
<summary>Concept checklist — notebook revision notes</summary>

- PECS: producer extends, consumer super. — p. 27
- Use &lt;T&gt; to connect types across multiple parameters and return values. — p. 27
- Standard library copy, Comparator, Function and Consumer signatures use this principle. — p. 27
- A wildcard is not needed when an exact type relationship is the requirement. — p. 27

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- What is PECS? — p. 27
- What if an API reads and writes the same exact type? — p. 27
- Should every generic return type use a wildcard? — p. 27

</details>

<a name="book-03-chapter-08"></a>
### Lesson 21.8 — Type erasure and compiler internals

**PDF pages:** pp. 28–31 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Source types • Erased signatures • Inserted casts • Runtime metadata

**Detailed topics and study sections**

- 1. Why type erasure exists — p. 28
- 2. What an erased generic class looks like — p. 28
- 3. Inspect the real bytecode — p. 29
- 4. Erasure with bounds — p. 29
- 5. Is all generic information lost at runtime? — p. 30
- 6. Reifiable and non-reifiable types — p. 30
  - Practice — p. 31
- Notebook notes — p. 31

**Named Java examples** (code is inside the PDF):

- `ErasureDemo.java` — p. 29
- `ReflectionDemo.java` — p. 30

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Type checks happen at compile time; erased descriptors are used at runtime. — p. 31
- Unbounded T -&gt; Object; bounded T -&gt; erasure of leftmost bound. — p. 31
- Compiler inserts checkcast when the source requires a more specific reference type. — p. 31
- Signature metadata may preserve declared generic information for reflection. — p. 31
- List&lt;String&gt; and List&lt;Integer&gt; share the same runtime class. — p. 31

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- What is type erasure? — p. 31
- Why do Box&lt;String&gt; and Box&lt;Integer&gt; have the same runtime class? — p. 31
- Can reflection access generic information? — p. 31

</details>

<a name="book-03-chapter-09"></a>
### Lesson 21.9 — Bridge methods and erased polymorphism

**PDF pages:** pp. 32–34 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Overriding • Synthetic methods • javap • Name clashes

**Detailed topics and study sections**

- 1. Why bridge methods are necessary — p. 32
- 2. The compiler-generated bridge — p. 32
- 3. Verify with javap — p. 33
- 4. Bridges for return types and Comparable — p. 33
- 5. Erasure and method name clashes — p. 34
  - Practice — p. 34
- Notebook notes — p. 34

**Named Java examples** (code is inside the PDF):

- `BridgeDemo.java` — p. 33

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Erasure can cause parent and child runtime descriptors to differ. — p. 34
- javac generates bridges to preserve dynamic dispatch. — p. 34
- Bridge methods may be synthetic, may insert casts, and are visible through javap. — p. 34
- Do not overload solely by type arguments; erased signatures clash. — p. 34

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- What is a bridge method? — p. 34
- Does a bridge method perform casting? — p. 34
- Why can List&lt;String&gt; and List&lt;Integer&gt; not distinguish overloaded methods? — p. 34

</details>

<a name="book-03-chapter-10"></a>
### Lesson 21.10 — Raw types, unchecked operations and heap pollution

**PDF pages:** pp. 35–38 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Legacy compatibility • Runtime failure • Varargs • Safe boundaries

**Detailed topics and study sections**

- 1. Why raw types are still allowed — p. 35
- 2. Unchecked casts are not generic runtime validation — p. 36
- 3. Safely handle a legacy or untyped input — p. 36
- 4. Generic varargs and heap pollution — p. 37
- 5. What @SafeVarargs actually means — p. 37
- 6. Warnings and suppressions — p. 38
  - Practice — p. 38
- Notebook notes — p. 38

**Named Java examples** (code is inside the PDF):

- `HeapPollutionDemo.java` — p. 36
- `CheckedBoundary.java` — p. 36
- `VarargsPollution.java` — p. 37

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Raw types preserve legacy compatibility but weaken compile-time guarantees. — p. 38
- Unchecked casts do not validate erased type arguments. — p. 38
- Heap pollution can surface far from the offending operation. — p. 38
- Generic varargs can be unsafe because they combine arrays and erasure. — p. 38
- Validate untyped inputs at the boundary; suppress warnings only with a documented invariant. — p. 38

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- What is heap pollution? — p. 38
- Why can an unchecked cast succeed and fail later? — p. 38
- Does @SafeVarargs prevent heap pollution? — p. 38

</details>

<a name="book-03-chapter-11"></a>
### Lesson 21.11 — Generic restrictions and generic arrays

**PDF pages:** pp. 39–42 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Primitives • Construction • Runtime tests • Arrays • Exceptions

**Detailed topics and study sections**

- 1. Why primitives cannot be type arguments in Java 21 — p. 39
- 2. Why new T() is not allowed — p. 39
- 3. Why new T[] and new List&lt;String&gt;[] are not allowed — p. 40
- 4. Safer alternatives for generic storage — p. 40
- 5. How ArrayList stores generic values — p. 41
- 6. Generic exceptions and overloads — p. 41
- 7. Restriction table for interviews — p. 42
  - Practice — p. 42
- Notebook notes — p. 42

**Named Java examples** (code is inside the PDF):

- `FactoryDemo.java` — p. 39
- `GenericStorage.java` — p. 40

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use wrapper types for primitives in Java 21. — p. 42
- Type parameters do not provide constructors or reified component types. — p. 42
- List&lt;T&gt;, Supplier&lt;T&gt; and typed array factories avoid most restrictions. — p. 42
- Arrays and generic collections differ in runtime type checking. — p. 42
- Know the reasons for restrictions rather than memorizing only the list. — p. 42

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- Why are generic arrays restricted? — p. 42
- How can you construct T without new T()? — p. 42
- Can you use a generic method in a non-generic class? — p. 42

</details>

<a name="book-03-chapter-12"></a>
### Lesson 21.12 — Generics in Collections and Spring Boot

**PDF pages:** pp. 43–46 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Typed repositories • API envelopes • Mapping • Runtime type tokens

**Detailed topics and study sections**

- 1. Recognize the generic contracts you already use — p. 43
- 2. Generic API response envelopes — p. 43
- 3. Spring Data repositories — p. 44
- 4. Reusable mapper and validator contracts — p. 44
- 5. Typed downstream API deserialization — p. 44
- 6. Generic methods in Spring dependency resolution — p. 45
- 7. Practical choices: when should I introduce a generic abstraction? — p. 45
- Interview review and practice — p. 46
  - Additional backend exercise — typed validation — p. 46
- Notebook notes — p. 46

**Named Java examples** (code is inside the PDF):

- `ApiResponseDemo.java` — p. 43

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use generic wrappers and interfaces for meaningful reusable type contracts. — p. 46
- Spring Data repositories preserve entity and ID types. — p. 46
- Raw Class tokens cannot describe nested generic types; use a suitable Type token. — p. 46
- Generics do not solve business validation, security, transactions or concurrency. — p. 46

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- Where are generics used in Spring Boot? — p. 46
- Why use ParameterizedTypeReference? — p. 46
- Does using a generic repository make it thread-safe? — p. 46

</details>

<a name="book-03-chapter-13"></a>
### Lesson 21.13 — Practical interview problems and revision

**PDF pages:** pp. 47–51 · [Open book](Java_Generics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-03)

**Core concepts:** Coding practice • Compilation puzzles • Interview Q&amp;A • Notebook cheat sheet

**Detailed topics and study sections**

- 1. Must-practice problems — p. 47
  - Problem 1 — generic maximum — p. 47
  - Problem 2 — copy values safely — p. 47
  - Problem 3 — reusable typed result transformation — p. 47
  - Problem 4 — swap two unknown elements — p. 48
  - Problem 5 — repair an untyped API boundary — p. 48
- 2. Compile or fail? — p. 48
- 3. Interview answer bank — p. 49
- 4. Final notebook cheat sheet — p. 50
- 5. Mastery checklist and study priority — p. 51
- 6. Reference points for deeper verification — p. 51

**Named Java examples** (code is inside the PDF):

- `TransformDemo.java` — p. 47

<details>
<summary>Indexed interview questions (24) — answers in PDF</summary>

- 01. Why did Java introduce generics? — p. 49
- 02. What is the difference between a type parameter and a type argument? — p. 49
- 03. What is the difference between a generic class and a generic method? — p. 49
- 04. Can constructors be generic? — p. 49
- 05. What is a bounded type parameter? — p. 49
- 06. Can a type variable extend multiple classes? — p. 49
- 07. Why is List&lt;Integer&gt; not a List&lt;Number&gt;? — p. 49
- 08. What is List&lt;? — p. 49
- 09. What is the difference between ? — p. 49
- 11. Is ? — p. 49
- 12. Why do some wildcard operations need a generic helper? — p. 49
- 13. What is type erasure? — p. 49
- 14. Do generics always erase to Object? — p. 49
- 15. Is all generic information removed? — p. 49
- 16. Why are bridge methods generated? — p. 49
- 17. What is a raw type? — p. 49
- 18. What is heap pollution? — p. 49
- 19. Why does generic array creation fail? — p. 50
- 20. What does @SafeVarargs guarantee? — p. 50
- 21. Why is new T() illegal? — p. 50
- 22. Why can two overloaded methods with List&lt;String&gt; and List&lt;Integer&gt; not coexist? — p. 50
- 23. How does Spring Data use generics? — p. 50
- 24. Why use ParameterizedTypeReference in Spring? — p. 50
- 25. Do generics make a class thread-safe? — p. 50

</details>

[Back to book catalog](#book-catalog)


---

<a name="book-04"></a>
## 04. Collections Framework

**PDF:** [Java_Collections_Framework_Expanded_Study_Book.pdf](Java_Collections_Framework_Expanded_Study_Book.pdf) · **Pages:** 96 · **Chapters/lessons:** 15

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Chapter 01 | [Collections foundations and hierarchy](#book-04-chapter-01) | 3–7 |
| Chapter 02 | [ArrayList in depth](#book-04-chapter-02) | 8–13 |
| Chapter 03 | [LinkedList, Vector and Stack](#book-04-chapter-03) | 14–17 |
| Chapter 04 | [HashSet and LinkedHashSet](#book-04-chapter-04) | 18–23 |
| Chapter 05 | [TreeSet and sorted navigation](#book-04-chapter-05) | 24–28 |
| Chapter 06 | [Queue, Deque, ArrayDeque and PriorityQueue](#book-04-chapter-06) | 29–34 |
| Chapter 07 | [HashMap in depth](#book-04-chapter-07) | 35–47 |
| Chapter 08 | [LinkedHashMap and LRU caching](#book-04-chapter-08) | 48–51 |
| Chapter 09 | [TreeMap and navigable maps](#book-04-chapter-09) | 52–55 |
| Chapter 10 | [Comparable, Comparator and sorting](#book-04-chapter-10) | 56–60 |
| Chapter 11 | [Iterator, ListIterator and Spliterator](#book-04-chapter-11) | 61–67 |
| Chapter 12 | [ConcurrentHashMap and concurrent collections](#book-04-chapter-12) | 68–73 |
| Chapter 13 | [BlockingQueue and producer-consumer](#book-04-chapter-13) | 74–78 |
| Chapter 14 | [Collections utilities, views and immutability](#book-04-chapter-14) | 79–85 |
| Chapter 15 | [Collection selection and interview revision](#book-04-chapter-15) | 86–96 |

<a name="book-04-chapter-01"></a>
### Chapter 01 — Collections foundations and hierarchy

**PDF pages:** pp. 3–7 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Interfaces versus implementations • Iterable • Collection • Map • Java 21 sequenced collections

**Detailed topics and study sections**

- 1. Why do we need the Collections Framework? — p. 3
- 2. What is the contract of each abstraction? — p. 4
- 3. Program to interfaces — p. 5
- 4. Collection methods and optional operations — p. 5
- 5. Java 21: sequenced collections — p. 6
- 6. How to read complexity correctly — p. 6
- 7. Backend collection choices — p. 7
  - Practice — p. 7
- Interview questions and answers — p. 7
- Notebook notes — p. 7

**Named Java examples** (code is inside the PDF):

- `MapViewsIntro.java` — p. 4
- `CollectionOperations.java` — p. 5
- `SequencedDemo.java` — p. 6

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Interface = behavioral contract; implementation = storage and algorithm. — p. 7
- List: order + duplicates. Set: uniqueness. Map: unique keys. Queue: processing order. — p. 7
- Map views are often backed. Iterable enables enhanced for. — p. 7
- Java 21 adds sequenced interfaces; reversed() may be a view. — p. 7
- Complexities must state average/amortized/worst-case assumptions. — p. 7

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Collection vs Collections? — p. 7
- Why is Map separate? — p. 7
- Are all queues FIFO? — p. 7
- Is a List always modifiable? — p. 7

</details>

<a name="book-04-chapter-02"></a>
### Chapter 02 — ArrayList in depth

**PDF pages:** pp. 8–13 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Dynamic arrays • Capacity growth • Shifting • Backed sublists • Interview traps

**Detailed topics and study sections**

- 1. What is ArrayList? — p. 8
- 2. How add() works internally — p. 8
- 3. Indexed access, insertion and deletion — p. 9
- 4. Size, capacity and memory management — p. 10
- 5. The remove overload problem — p. 10
- 6. Backed subList views and shallow copies — p. 11
- 7. Iteration and bulk operations — p. 11
- 8. Complexity and practical decision — p. 12
  - Practice — p. 12
- Interview questions and answers — p. 13
- Notebook notes — p. 13

**Named Java examples** (code is inside the PDF):

- `ArrayListEdit.java` — p. 9
- `ArrayListCapacity.java` — p. 10
- `RemoveOverload.java` — p. 10
- `SubListView.java` — p. 11
- `ArrayListFilter.java` — p. 11

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Object[] elementData + int size; capacity and size are distinct. — p. 13
- Append amortized O(1), indexed access O(1), middle insertion/deletion O(n). — p. 13
- Growth copies references; default allocation is lazy. — p. 13
- remove(int) versus remove(Object) is an overload trap. — p. 13
- subList is backed; copy is structurally independent but shallow. — p. 13
- Use ArrayList as default List for most ordinary backend workloads. — p. 13

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What is the default capacity? — p. 13
- How does it grow? — p. 13
- Why is append amortized O(1)? — p. 13
- Does ArrayList store objects contiguously? — p. 13
- Does remove shrink capacity? — p. 13
- Is ArrayList thread-safe? — p. 13

</details>

<a name="book-04-chapter-03"></a>
### Chapter 03 — LinkedList, Vector and Stack

**PDF pages:** pp. 14–17 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Doubly linked nodes • Deque operations • Legacy synchronization • Modern alternatives

**Detailed topics and study sections**

- 1. LinkedList from scratch — p. 14
- 2. Why indexed insertion is not always O(1) — p. 14
- 3. Traversal cost and memory — p. 15
- 4. LinkedList as a Deque — p. 15
- 5. Vector and Stack: legacy collections — p. 15
- 6. Compare list implementations — p. 16
  - Practice — p. 17
- Interview questions and answers — p. 17
- Notebook notes — p. 17

**Named Java examples** (code is inside the PDF):

- `LinkedListIteratorInsert.java` — p. 14
- `LinkedDeque.java` — p. 15
- `StackVsDeque.java` — p. 16

<details>
<summary>Concept checklist — notebook revision notes</summary>

- LinkedList uses doubly linked nodes with item, prev, next. — p. 17
- End operations O(1); indexed access and insertion O(n) worst case. — p. 17
- Enhanced for avoids O(n²) indexed traversal. — p. 17
- Vector is legacy synchronized dynamic array; Stack extends Vector. — p. 17
- Prefer ArrayDeque for a local stack or FIFO queue. — p. 17

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Why does LinkedList have first and last? — p. 17
- Why can ArrayList be faster despite shifting? — p. 17
- Is Vector fully safe for compound actions? — p. 17
- Why use Deque rather than Stack? — p. 17

</details>

<a name="book-04-chapter-04"></a>
### Chapter 04 — HashSet and LinkedHashSet

**PDF pages:** pp. 18–23 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Uniqueness • HashMap backing • Equality and collisions • Insertion order

**Detailed topics and study sections**

- 1. What is a Set? — p. 18
- 2. Internal implementation of HashSet — p. 18
- 3. Hashing and equality: two different jobs — p. 19
- 4. Why is HashSet not ordered? — p. 20
- 5. LinkedHashSet internals — p. 20
- 6. Deduplication and set algebra — p. 21
- 7. Backend example: duplicate request validation — p. 22
- 8. Complexity and implementation choice — p. 22
  - Practice — p. 22
- Interview questions and answers — p. 23
- Notebook notes — p. 23

**Named Java examples** (code is inside the PDF):

- `SetBasics.java` — p. 18
- `SetCollision.java` — p. 19
- `LinkedSetOrder.java` — p. 20
- `LinkedSet21.java` — p. 21
- `SetAlgebra.java` — p. 21
- `DuplicateApplicants.java` — p. 22

<details>
<summary>Concept checklist — notebook revision notes</summary>

- HashSet is backed by HashMap&lt;E,Object&gt;; shared PRESENT dummy value. — p. 23
- Hash narrows search; equals establishes logical equality. — p. 23
- HashSet iteration is unordered by contract; permits one null. — p. 23
- LinkedHashSet adds an independent doubly linked order chain, not slower linear membership lookup. — p. 23
- Use HashSet for membership; LinkedHashSet for ordered deduplication. — p. 23

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Why does HashSet use a HashMap? — p. 23
- What is PRESENT? — p. 23
- How does LinkedHashSet preserve order? — p. 23
- Does LinkedHashSet lookup traverse the linked list? — p. 23
- Is Set.of equivalent to HashSet? — p. 23

</details>

<a name="book-04-chapter-05"></a>
### Chapter 05 — TreeSet and sorted navigation

**PDF pages:** pp. 24–28 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Natural order • Comparator equality • Red-black tree • NavigableSet • Range views

**Detailed topics and study sections**

- 1. When hashing is not enough — p. 24
- 2. Internal backing: TreeMap — p. 24
- 3. What a rotation changes — p. 25
- 4. The most important trap: comparison zero defines uniqueness — p. 25
- 5. NavigableSet methods and backed views — p. 26
- 6. Complexity and practical choice — p. 27
  - Practice — p. 27
- Interview questions and answers — p. 28
- Notebook notes — p. 28

**Named Java examples** (code is inside the PDF):

- `TreeSetNavigation.java` — p. 24
- `TreeSetIdentity.java` — p. 25
- `TreeSetTieBreaker.java` — p. 26
- `TreeSetRange.java` — p. 27

<details>
<summary>Concept checklist — notebook revision notes</summary>

- TreeSet = TreeMap keys + PRESENT dummy value. — p. 28
- Comparison zero defines uniqueness; tie-break when needed. — p. 28
- Red-black rotations and recoloring keep height O(log n). — p. 28
- lower/higher exclude equality; floor/ceiling include it. — p. 28
- Range methods return backed views; validate mutable-key and null behavior. — p. 28

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What is TreeSet backed by? — p. 28
- Why O(log n)? — p. 28
- Does TreeSet use equals to decide duplicates? — p. 28
- Can TreeSet contain null? — p. 28
- Is subSet a copy? — p. 28

</details>

<a name="book-04-chapter-06"></a>
### Chapter 06 — Queue, Deque, ArrayDeque and PriorityQueue

**PDF pages:** pp. 29–34 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** FIFO versus priority • Circular array • Heap internals • Stack and top-K problems

**Detailed topics and study sections**

- 1. Queue interface: not every queue is FIFO — p. 29
- 2. Deque: both ends are accessible — p. 29
- 3. ArrayDeque: how the circular array works — p. 30
- 4. A practical stack problem: balanced brackets — p. 31
- 5. PriorityQueue: a binary heap, not a sorted list — p. 31
- 6. offer(): sift up — p. 31
- 7. poll(): sift down — p. 32
- 8. Max-heap and custom priority — p. 33
- 9. Top K: maintain a heap of size K — p. 33
- 10. Complexity and backend use cases — p. 34
  - Practice — p. 34
- Interview questions and answers — p. 34
- Notebook notes — p. 34

**Named Java examples** (code is inside the PDF):

- `QueueMethods.java` — p. 29
- `BalancedBrackets.java` — p. 31
- `HeapOrder.java` — p. 32
- `TaskPriority.java` — p. 33
- `TopKLargest.java` — p. 33

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Queue pairs: add/offer, remove/poll, element/peek. — p. 34
- Deque supports both ends; use ArrayDeque instead of Stack for local stacks. — p. 34
- ArrayDeque uses head/tail and circular array; no nulls. — p. 34
- PriorityQueue is a binary heap; peek O(1), offer/poll O(log n) with amortized growth. — p. 34
- PriorityQueue iteration is not sorted; duplicates allowed; tie order unspecified. — p. 34
- Top K uses a heap capped at K. — p. 34

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What is offer versus add? — p. 34
- Why is ArrayDeque efficient at the front? — p. 34
- What is the heap property? — p. 34
- Why does PriorityQueue.peek take O(1)? — p. 34
- Can you find arbitrary elements in O(log n) in a heap? — p. 34
- Does a priority queue preserve FIFO for ties? — p. 34

</details>

<a name="book-04-chapter-07"></a>
### Chapter 07 — HashMap in depth

**PDF pages:** pp. 35–47 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Hash spreading • Buckets • put/get • Collisions • Tree bins • Resizing • Key contracts

**Detailed topics and study sections**

- 1. What problem does HashMap solve? — p. 35
- 2. Internal structure: bucket array and Node — p. 35
- 3. Hash computation: key to hash to bucket — p. 36
- 4. Full put() execution path — p. 37
- 5. A worked collision example — p. 38
- 6. Full get() execution path — p. 39
- 7. Load factor, threshold and resize — p. 40
- 8. Efficient redistribution when capacity doubles — p. 40
- 9. Treeification: linked chains versus red-black trees — p. 41
- 10. equals() and hashCode(): contract and good keys — p. 42
- 11. Mutable key hazard: why the same object can become unfindable — p. 43
- 12. Essential Map operations beyond put/get — p. 43
- 13. Map views, iteration and structural modification — p. 45
- 14. HashMap, Hashtable and concurrent maps — p. 45
- 15. Complexity summary — p. 46
  - Practice — p. 46
- Interview questions and answers — p. 47
- Notebook notes — p. 47

**Named Java examples** (code is inside the PDF):

- `HashMapBasic.java` — p. 35
- `HashSpread.java` — p. 37
- `MapCollisions.java` — p. 38
- `NullMappings.java` — p. 39
- `HashMapFactory.java` — p. 40
- `RecordMapKeys.java` — p. 42
- `MutableMapKey.java` — p. 43
- `MapFrequency.java` — p. 44
- `MapGrouping.java` — p. 44
- `BackedMapViews.java` — p. 45

<details>
<summary>Concept checklist — notebook revision notes</summary>

- OpenJDK HashMap: Node[] table, size, threshold, loadFactor, modCount. — p. 47
- hash = h ^ (h &gt;&gt;&gt; 16); index = (n-1) &amp; hash. — p. 47
- Default first allocation 16, default load factor .75, threshold usually 12. — p. 47
- put checks full hash plus equals; updates existing key or adds node. — p. 47
- Resize doubles capacity and splits by oldCap hash bit. — p. 47
- Threshold constants 8 / 6 / 64: understand their roles, not oversimplified conversion rules. — p. 47
- Null allowed; iteration unspecified; no concurrent safety. — p. 47
- Use immutable keys and compute/merge where suitable. — p. 47

</details>

<details>
<summary>Indexed interview questions (9) — answers in PDF</summary>

- How does HashMap put work internally? — p. 47
- Why is capacity a power of two? — p. 47
- What is the default load factor? — p. 47
- What triggers treeification? — p. 47
- Do equal hashes imply equal keys? — p. 47
- Can you use mutable objects as keys? — p. 47
- Why is get sometimes ambiguous? — p. 47
- Why is iteration not simply O(n)? — p. 47
- Is HashMap worst-case always O(log n) after Java 8? — p. 47

</details>

<a name="book-04-chapter-08"></a>
### Chapter 08 — LinkedHashMap and LRU caching

**PDF pages:** pp. 48–51 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Hash lookup plus order links • Insertion/access order • Bounded cache • Java 21 order views

**Detailed topics and study sections**

- 1. Why LinkedHashMap exists — p. 48
- 2. Access-order mode — p. 48
- 3. LRU cache from scratch — p. 49
- 4. Java 21 SequencedMap operations — p. 50
- 5. Practical backend selection — p. 51
  - Practice — p. 51
- Interview questions and answers — p. 51
- Notebook notes — p. 51

**Named Java examples** (code is inside the PDF):

- `InsertionOrderedMap.java` — p. 48
- `AccessOrderedMap.java` — p. 49
- `LruCacheDemo.java` — p. 49
- `SequencedMapDemo.java` — p. 50

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Insertion order by default; accessOrder=true for recency. — p. 51
- before/after links separate from bucket next. — p. 51
- Expected O(1) ordinary hash operations; O(size) iteration. — p. 51
- LRU removes least recently accessed entry using removeEldestEntry. — p. 51
- Cache example is local, size-bounded and not thread-safe. — p. 51

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- How does LinkedHashMap differ internally from HashMap? — p. 51
- Does LinkedHashMap lookup take O(n) because it is linked? — p. 51
- What is access order? — p. 51
- Why can a get cause ConcurrentModificationException in access-order mode? — p. 51
- How do you build LRU? — p. 51

</details>

<a name="book-04-chapter-09"></a>
### Chapter 09 — TreeMap and navigable maps

**PDF pages:** pp. 52–55 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Red-black search tree • Comparison-based keys • Range and nearest-key queries

**Detailed topics and study sections**

- 1. Why use TreeMap instead of HashMap? — p. 52
- 2. Internal entry structure and search — p. 52
- 3. Comparison zero and key replacement — p. 53
- 4. SortedMap and NavigableMap operations — p. 53
- 5. TreeMap versus HashMap versus LinkedHashMap — p. 54
  - Practice — p. 55
- Interview questions and answers — p. 55
- Notebook notes — p. 55

**Named Java examples** (code is inside the PDF):

- `ThresholdRules.java` — p. 52
- `TreeMapComparison.java` — p. 53
- `TreeMapViews.java` — p. 54

<details>
<summary>Concept checklist — notebook revision notes</summary>

- TreeMap = red-black tree, O(log n) core operations. — p. 55
- Comparison order determines equivalence and navigation. — p. 55
- lower/higher strict; floor/ceiling inclusive. — p. 55
- Range views are live. Navigation entry snapshots are not ordinary mutable entry-set entries. — p. 55
- Use for sorted key queries, not just point lookups. — p. 55

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- How does TreeMap maintain sorted keys? — p. 55
- Why is get O(log n)? — p. 55
- What happens if compare returns 0? — p. 55
- Can TreeMap have null values? — p. 55
- Is a subMap backed? — p. 55

</details>

<a name="book-04-chapter-10"></a>
### Chapter 10 — Comparable, Comparator and sorting

**PDF pages:** pp. 56–60 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Natural and custom order • Comparator contracts • Stable sorting • TimSort • Practical multi-field sorting

**Detailed topics and study sections**

- 1. Why do we need a comparison contract? — p. 56
- 2. Comparator composition and lambdas — p. 57
- 3. The comparator contract — p. 57
- 4. Null ordering — p. 58
- 5. How Java sorts lists and arrays — p. 59
- 6. Sorting map entries by value — p. 60
- 7. Parallel sorting and backend decisions — p. 60
  - Practice — p. 60
- Interview questions and answers — p. 60
- Notebook notes — p. 60

**Named Java examples** (code is inside the PDF):

- `NaturalOrder.java` — p. 56
- `MultiFieldSort.java` — p. 57
- `ComparatorReverse.java` — p. 57
- `ComparatorOverflow.java` — p. 58
- `NullSort.java` — p. 58
- `StableSorting.java` — p. 59
- `SortMapValues.java` — p. 60

<details>
<summary>Concept checklist — notebook revision notes</summary>

- compare sign matters, not exact magnitude. — p. 60
- Natural order: Comparable; custom: Comparator. — p. 60
- comparingInt, thenComparing, reversed, nullsFirst/nullsLast. — p. 60
- Stable object sorts retain tie order; heap poll tie order is unspecified. — p. 60
- Sort entries to order map by values; TreeMap orders keys. — p. 60

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Comparable vs Comparator? — p. 60
- Why avoid subtraction in compare? — p. 60
- What is stable sorting? — p. 60
- What is TimSort? — p. 60
- Do sorting ties remove duplicates? — p. 60

</details>

<a name="book-04-chapter-11"></a>
### Chapter 11 — Iterator, ListIterator and Spliterator

**PDF pages:** pp. 61–67 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Cursor mechanics • Fail-fast checks • Safe mutation • Snapshot and weak consistency • Splitting

**Detailed topics and study sections**

- 1. Why do we need iterators? — p. 61
- 2. ArrayList iterator internals — p. 61
- 3. Structural modification and fail-fast behavior — p. 62
- 4. Safe removal and replacement — p. 63
- 5. ListIterator: bidirectional traversal and edits — p. 63
- 6. Spliterator: traversal that can split work — p. 64
- 7. Fail-fast, snapshot and weakly consistent iterators — p. 66
- 8. Compare traversal APIs and backend use — p. 66
  - Practice — p. 67
- Interview questions and answers — p. 67
- Notebook notes — p. 67

**Named Java examples** (code is inside the PDF):

- `IteratorRemoval.java` — p. 62
- `FailFastDemo.java` — p. 62
- `BestEffortIterator.java` — p. 63
- `SafeCollectionEdit.java` — p. 63
- `ListIteratorEdit.java` — p. 64
- `SpliteratorDemo.java` — p. 64
- `SnapshotIterator.java` — p. 66

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Iterable supplies iterator; enhanced for uses it. — p. 67
- Fail-fast checks are best-effort; structural changes can invalidate traversal. — p. 67
- Use Iterator.remove, ListIterator edits or removeIf rather than unsafe direct edits. — p. 67
- Spliterator: tryAdvance, trySplit, estimateSize, characteristics. — p. 67
- Snapshot = fixed structure; weak consistency = live traversal without global snapshot. — p. 67

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What are cursor, lastRet and expectedModCount? — p. 67
- Why does iterator.remove adjust cursor? — p. 67
- Is ConcurrentModificationException necessarily multithreaded? — p. 67
- Iterator versus ListIterator? — p. 67
- What is trySplit? — p. 67
- What is fail-safe? — p. 67

</details>

<a name="book-04-chapter-12"></a>
### Chapter 12 — ConcurrentHashMap and concurrent collections

**PDF pages:** pp. 68–73 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Fine-grained update coordination • Atomic map methods • Snapshot lists • Synchronized wrappers

**Detailed topics and study sections**

- 1. Why ordinary collections are not enough — p. 68
- 2. ConcurrentHashMap API contracts — p. 68
- 3. OpenJDK 21 internal architecture — p. 68
- 4. Why concurrent individual calls do not imply atomic compound actions — p. 69
- 5. Concurrent map values and compound invariants — p. 70
- 6. CopyOnWriteArrayList internals — p. 71
- 7. Synchronized collection wrappers — p. 72
- 8. Other concurrent collection choices — p. 72
- 9. Backend usage and limits — p. 73
  - Practice — p. 73
- Interview questions and answers — p. 73
- Notebook notes — p. 73

**Named Java examples** (code is inside the PDF):

- `ConcurrentFrequency.java` — p. 69
- `LongAdderCounts.java` — p. 70
- `ImmutableGroupUpdates.java` — p. 70
- `CopyOnWriteChanges.java` — p. 71
- `SynchronizedWrapper.java` — p. 72

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use confinement first; use concurrency tools only for shared mutable state. — p. 73
- CHM modern internals: CAS empty bins, fine-grained occupied-bin updates, cooperative resize. — p. 73
- merge/compute avoid per-key read-modify-write races; mutable values still need protection. — p. 73
- COW list publishes replacement arrays; iterators capture structural snapshots. — p. 73
- Synchronized wrappers require the wrapper monitor for traversal and compound operations. — p. 73
- Local concurrent maps do not provide distributed consistency or durable state. — p. 73

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Does modern ConcurrentHashMap use 16 segment locks? — p. 73
- Why does it prohibit null? — p. 73
- Is get always lock-free? — p. 73
- Are computeIfAbsent and merge atomic? — p. 73
- Why use CopyOnWriteArrayList? — p. 73
- Are synchronized wrappers enough for iteration? — p. 73

</details>

<a name="book-04-chapter-13"></a>
### Chapter 13 — BlockingQueue and producer-consumer

**PDF pages:** pp. 74–78 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Blocking methods • Bounded buffers • Internal locks • Backpressure • Backend integration

**Detailed topics and study sections**

- 1. Why a BlockingQueue? — p. 74
- 2. ArrayBlockingQueue internal model — p. 74
- 3. LinkedBlockingQueue and SynchronousQueue — p. 75
- 4. Complete producer-consumer example — p. 75
- 5. Backpressure and task admission — p. 76
- 6. ThreadPoolExecutor and BlockingQueue — p. 76
- 7. Spring Boot and a mortgage integration boundary — p. 77
  - Practice — p. 77
- Interview questions and answers — p. 78
- Notebook notes — p. 78

**Named Java examples** (code is inside the PDF):

- `BlockingProducerConsumer.java` — p. 75
- `BoundedOffer.java` — p. 76
- `QueueCapacity.java` — p. 77

<details>
<summary>Concept checklist — notebook revision notes</summary>

- put/take block; offer/poll can be immediate or timed. — p. 78
- ArrayBlockingQueue bounded circular array, lock + two Conditions. — p. 78
- LinkedBlockingQueue linked nodes, separate put/take coordination, explicitly bound if appropriate. — p. 78
- SynchronousQueue zero storage. — p. 78
- Queue capacity is not worker throughput; choose admission and shutdown policy. — p. 78
- BlockingQueue is local memory, not a persistent message broker. — p. 78

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Why use BlockingQueue rather than synchronized manual Queue? — p. 78
- How does ArrayBlockingQueue coordinate threads? — p. 78
- What is special about SynchronousQueue? — p. 78
- Why avoid an unbounded queue for overload? — p. 78
- Does BlockingQueue ensure durable delivery? — p. 78

</details>

<a name="book-04-chapter-14"></a>
### Chapter 14 — Collections utilities, views and immutability

**PDF pages:** pp. 79–85 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Collections algorithms • Factory methods • Fixed-size versus unmodifiable • Defensive copies • Generics recap

**Detailed topics and study sections**

- 1. Collection versus Collections versus Arrays — p. 79
- 2. Arrays.asList: fixed-size backed list — p. 80
- 3. Unmodifiable view versus immutable snapshot — p. 80
- 4. Java 9+ factories and Java 10+ copyOf — p. 82
- 5. Shallow immutability and defensive copying — p. 83
- 6. Generic API design recap — p. 84
- 7. Small Streams API bridge — p. 84
  - Practice — p. 84
- Interview questions and answers — p. 85
- Notebook notes — p. 85

**Named Java examples** (code is inside the PDF):

- `CollectionUtils.java` — p. 79
- `ArraysAsListView.java` — p. 80
- `PrimitiveArrayTrap.java` — p. 80
- `UnmodifiableVsCopy.java` — p. 81
- `FactoryBehavior.java` — p. 82
- `ShallowCopy.java` — p. 83
- `DefensiveRecord.java` — p. 83
- `StreamCollectionResult.java` — p. 84

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Collection interface vs Collections utility vs Arrays utility. — p. 85
- binarySearch requires sorted input; missing result = -(insertion point)-1. — p. 85
- Arrays.asList fixed-size and backed; primitive arrays become one element. — p. 85
- Unmodifiable view sees source updates; copyOf captures structural contents. — p. 85
- Factory collections reject null; Set.of and Map.of reject duplicate inputs as documented. — p. 85
- Prefer explicit ownership, defensive copies and immutable element types. — p. 85

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What does Arrays.asList return? — p. 85
- Does final List mean immutable? — p. 85
- What is the difference between unmodifiableList and List.copyOf? — p. 85
- Does List.copyOf deep-copy elements? — p. 85
- Which method creates a mutable stream result with guaranteed ArrayList type? — p. 85

</details>

<a name="book-04-chapter-15"></a>
### Chapter 15 — Collection selection and interview revision

**PDF pages:** pp. 86–96 · [Open book](Java_Collections_Framework_Expanded_Study_Book.pdf) · [Back to chapter table](#book-04)

**Core concepts:** Complexity cheat sheet • Backend mini-project • Coding exercises • Output predictions • Mastery checklist

**Detailed topics and study sections**

- 1. Choose a collection by requirement, not familiarity — p. 86
- 2. Master complexity table — p. 86
- 3. Ordering, duplicates and null support — p. 87
- 4. Integrated backend coding lab: applicant intake — p. 88
- 5. Must-practice coding tasks — p. 90
- 6. Output prediction and debugging drills — p. 90
  - 01. Removing an Integer — p. 90
  - 02. Duplicate put — p. 91
  - 03. Explicit null value — p. 91
  - 04. Sorted-set duplicates — p. 91
  - 05. Heap traversal — p. 91
  - 06. Fixed-size list — p. 91
  - 07. Unmodifiable view — p. 91
  - 08. Snapshot iterator — p. 91
  - 09. HashMap structural replacement — p. 91
  - 10. Atomicity trap — p. 91
  - 11. Map is not Iterable — p. 92
  - 12. Invariant generic types — p. 92
  - 13. Comparator subtraction — p. 92
  - 14. Range view — p. 92
  - 15. HashSet order — p. 92
  - 16. Map grouping — p. 92
- 7. Final interview question bank — p. 92
- 8. Mastery checklist and depth boundaries — p. 95
- 9. Reference links — p. 95

**Named Java examples** (code is inside the PDF):

- `ApplicantIntakeLab.java` — p. 89

<details>
<summary>Indexed interview questions (55) — answers in PDF</summary>

- 01. Collection vs Collections vs Map? — p. 92
- 02. What is Iterable? — p. 92
- 03. Why use interface references? — p. 92
- 04. Why is ArrayList append amortized O(1)? — p. 92
- 05. What is default ArrayList capacity? — p. 92
- 06. Why can LinkedList insertion by index be O(n)? — p. 92
- 07. ArrayList vs LinkedList for sequential reads? — p. 92
- 08. Why prefer Deque to Stack? — p. 93
- 09. Vector vs ArrayList? — p. 93
- 10. How does HashSet work? — p. 93
- 11. What is the difference between HashSet and LinkedHashSet? — p. 93
- 12. How does TreeSet recognize duplicates? — p. 93
- 13. Why is TreeMap logarithmic? — p. 93
- 14. What are the red-black invariants for? — p. 93
- 15. lower vs floor? — p. 93
- 16. What does a range view do? — p. 93
- 17. How does ArrayDeque avoid shifting? — p. 93
- 18. PriorityQueue vs TreeSet? — p. 93
- 19. What is heap sift-up? — p. 93
- 20. What is heap sift-down? — p. 93
- 21. How does HashMap calculate bucket index? — p. 93
- 22. Why is HashMap capacity a power of two? — p. 93
- 23. What is load factor? — p. 93
- 24. Does HashMap always resize after 12 mappings? — p. 93
- 25. What does a HashMap Node store? — p. 93
- 26. What is a hash collision? — p. 93
- 27. What are treeification constants? — p. 93
- 28. Is HashMap worst-case always logarithmic? — p. 93
- 29. Why use immutable keys? — p. 93
- 30. Do equal hash codes imply equals? — p. 93
- 31. Does resize recompute user hashCode for all keys? — p. 93
- 32. Can HashMap store null? — p. 93
- 33. What is getOrDefault for null mapping? — p. 93
- 34. Why prefer entrySet when you need key and value? — p. 94
- 35. What is LinkedHashMap access order? — p. 94
- 36. How would you implement LRU? — p. 94
- 37. Comparable vs Comparator? — p. 94
- 38. What is stable sorting? — p. 94
- 39. Why is comparator subtraction dangerous? — p. 94
- 40. What is a fail-fast iterator? — p. 94
- 41. Why does Iterator.remove work? — p. 94
- 42. Iterator vs ListIterator vs Spliterator? — p. 94
- 43. ConcurrentHashMap vs Hashtable? — p. 94
- 44. How does modern CHM coordinate updates? — p. 94
- 45. Are CHM compound sequences atomic? — p. 94
- 46. Why choose CopyOnWriteArrayList? — p. 94
- 47. What does weak consistency mean? — p. 94
- 48. What is BlockingQueue? — p. 94
- 49. SynchronousQueue capacity? — p. 94
- 50. How does synchronizedList protect iteration? — p. 94
- 51. Arrays.asList vs List.of? — p. 94
- 52. unmodifiableList vs copyOf? — p. 94
- 53. How to retain sorted map order in a read-only snapshot? — p. 94
- 54. What are Java 21 sequenced collections? — p. 94
- 55. Does a local collection guarantee distributed idempotency? — p. 94

</details>

[Back to book catalog](#book-catalog)


---

<a name="book-05"></a>
## 05. Multithreading and Concurrency — Volume 1

**PDF:** [Java_Multithreading_Lessons_01-10_Expanded.pdf](Java_Multithreading_Lessons_01-10_Expanded.pdf) · **Pages:** 81 · **Chapters/lessons:** 10

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Lesson 01 | [Multithreading fundamentals](#book-05-chapter-01) | 3–9 |
| Lesson 02 | [Creating threads in Java](#book-05-chapter-02) | 10–16 |
| Lesson 03 | [Thread lifecycle and states](#book-05-chapter-03) | 17–22 |
| Lesson 04 | [Thread control methods](#book-05-chapter-04) | 23–29 |
| Lesson 05 | [Thread scheduling and context switching](#book-05-chapter-05) | 30–34 |
| Lesson 06 | [Race conditions and thread safety](#book-05-chapter-06) | 35–42 |
| Lesson 07 | [Synchronization and intrinsic locks](#book-05-chapter-07) | 43–51 |
| Lesson 08 | [Java Memory Model and happens-before](#book-05-chapter-08) | 52–62 |
| Lesson 09 | [Volatile and atomic variables](#book-05-chapter-09) | 63–72 |
| Lesson 10 | [ReentrantLock and Lock APIs](#book-05-chapter-10) | 73–81 |

<a name="book-05-chapter-01"></a>
### Lesson 01 — Multithreading fundamentals

**PDF pages:** pp. 3–9 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 1.1 Start from a running program — p. 3
- 1.2 What is shared and what is private? — p. 4
  - Common misunderstanding: are all local variables thread-safe? — p. 4
- 1.3 Concurrency versus parallelism — p. 5
- 1.4 Your first multithreaded program — p. 5
- 1.5 CPU-bound versus I/O-bound tasks — p. 6
  - Throughput is not the same as latency — p. 7
- 1.6 Platform threads and virtual threads: first awareness — p. 7
- 1.7 How backend requests use threads — p. 8
- 1.8 Common mistakes and interview focus — p. 9
  - Quick check — p. 9
  - Notebook notes — Lesson 1 — p. 9

**Named Java examples** (code is inside the PDF):

- `FirstThreads.java` — p. 6

**Named diagrams:**

- Figure 1.1 • One JVM process, two application threads — p. 4
- Figure 1.2 • Three execution patterns (illustrative time slices) — p. 5
- Figure 1.3 • Example backend request: 1,000 ms total — p. 7
- Figure 1.4 • Platform versus virtual thread mapping — p. 8

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Process = resource container; thread = execution path. Threads share heap and process resources but have independent execution stacks. Concurrency is overlapping progress; parallelism is simultaneous execution. CPU-heavy tasks benefit from bounded parallelism; I/O-heavy tasks benefit from overlapping waits. Platform threads map to OS threads; virtual threads share carriers. A singleton Spring bean is shared, so prefer stateless request processing. — p. 9

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Is Java multithreading always parallel? — p. 9
- Why not use a separate process for each task? — p. 9
- Are local variables always safe? — p. 9
- Is multithreading always faster? — p. 9
- What does a thread share with other threads? — p. 9
- Does a Spring singleton serialize requests? — p. 9

</details>

<a name="book-05-chapter-02"></a>
### Lesson 02 — Creating threads in Java

**PDF pages:** pp. 10–16 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 2.1 Separate the task from the worker — p. 10
- 2.2 Extending Thread — p. 10
- 2.3 Implementing Runnable — p. 11
- 2.4 start() versus run(): understand the execution flow — p. 11
  - Can we call run before start? — p. 12
- 2.5 Callable: tasks that return results — p. 12
- 2.6 FutureTask: bridge between Callable and Thread — p. 13
- 2.7 ExecutorService: avoid manual thread management — p. 14
  - execute() versus submit(): early awareness — p. 14
- 2.8 Daemon threads, naming and uncaught exceptions — p. 14
  - Handling an uncaught exception — p. 15
- 2.9 Backend engineering: what to actually use — p. 15
- 2.10 Interview revision and practice — p. 16
  - Notebook notes — Lesson 2 — p. 16

**Named Java examples** (code is inside the PDF):

- `StartVsRun.java` — p. 12
- `CallableDemo.java` — p. 13
- `BasicExecutorDemo.java` — p. 14
- `ThreadFailureDemo.java` — p. 15

**Named diagrams:**

- Figure 2.1 • Task versus execution mechanism — p. 10
- Figure 2.2 • Direct invocation and a new execution path — p. 12
- Figure 2.3 • Result-producing task lifecycle — p. 13

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Thread describes an execution path. Runnable.run returns void; Callable.call returns a typed result and can throw checked exceptions. start schedules a new execution path; run is a normal call. A Thread can start only once. FutureTask bridges Callable and Runnable/Future. ExecutorService manages task execution and lifecycle. Daemon threads do not keep the JVM alive. Task failures must be observed through handlers or Futures, as appropriate. — p. 16

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- Can we start the same Thread twice? — p. 16
- Why prefer Runnable? — p. 16
- How do you return a value from a thread? — p. 16
- Is Callable asynchronous by itself? — p. 16
- What if a thread throws an uncaught exception? — p. 16
- What is a daemon thread? — p. 16
- Can a Runnable object be shared? — p. 16

</details>

<a name="book-05-chapter-03"></a>
### Lesson 03 — Thread lifecycle and states

**PDF pages:** pp. 17–22 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 3.1 What does a thread state represent? — p. 17
- 3.2 NEW, RUNNABLE and TERMINATED — p. 18
- 3.3 BLOCKED: waiting for an intrinsic lock — p. 18
  - Reproduce monitor contention — p. 18
- 3.4 WAITING and TIMED_WAITING — p. 19
  - Monitor entry versus the wait set — p. 20
- 3.5 Java state versus OS scheduling state — p. 20
- 3.6 Practical debugging with thread dumps — p. 21
- 3.7 Interview and notebook revision — p. 21
  - Notebook notes — Lesson 3 — p. 22

**Named Java examples** (code is inside the PDF):

- `StateBasics.java` — p. 18
- `BlockedStateDemo.java` — p. 19
- `SleepingStateDemo.java` — p. 20

**Named diagrams:**

- Figure 3.1 • Java thread lifecycle — p. 17
- Figure 3.2 • Lock contention — p. 18
- Figure 3.3 • A monitor’s two kinds of waiting — p. 20

<details>
<summary>Concept checklist — notebook revision notes</summary>

- States: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED. BLOCKED specifically means intrinsic monitor contention. RUNNABLE is not proof of active CPU execution. wait releases its monitor; notify does not transfer ownership. Thread state snapshots are for diagnostics, not synchronization. Use jstack or jcmd with stack traces and lock ownership to investigate contention. — p. 22

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Is RUNNING a Java state? — p. 21
- Is a sleeping thread BLOCKED? — p. 22
- What is the difference between BLOCKED and WAITING? — p. 22
- What happens after notify? — p. 22
- Can a terminated Thread restart? — p. 22
- Is a WAITING thread always a bug? — p. 22

</details>

<a name="book-05-chapter-04"></a>
### Lesson 04 — Thread control methods

**PDF pages:** pp. 23–29 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 4.1 Why thread control matters — p. 23
- 4.2 Thread.sleep(): pause, not coordination — p. 23
  - Difference between sleep and wait — p. 24
- 4.3 join(): wait for a worker to finish — p. 24
  - Timed join — p. 25
- 4.4 interrupt(): Java’s cooperative cancellation protocol — p. 25
  - Example: interrupting a sleeping worker — p. 26
  - isInterrupted() versus Thread.interrupted() — p. 26
- 4.5 Cancellation in computational and blocking code — p. 27
  - Does interrupt break synchronized lock acquisition? — p. 27
- 4.6 Future cancellation and executor shutdown — p. 27
  - Thread.yield() and unsafe legacy methods — p. 28
- 4.7 Backend scenario: a slow banking call — p. 28
- 4.8 Interview questions and practice — p. 28
  - Notebook notes — Lesson 4 — p. 29

**Named Java examples** (code is inside the PDF):

- `JoinVisibilityDemo.java` — p. 24
- `InterruptDemo.java` — p. 26

**Named diagrams:**

- Figure 4.1 • Sleeping while holding a monitor — p. 24
- Figure 4.2 • Start both tasks, then join — p. 25
- Figure 4.3 • Two interruption paths — p. 25

<details>
<summary>Concept checklist — notebook revision notes</summary>

- sleep pauses current thread without releasing locks; join waits for termination and establishes happens-before; timed join does not cancel. interrupt is cooperative. isInterrupted reads without clearing; Thread.interrupted reads and clears current thread status. Propagate InterruptedException or restore the flag when appropriate. Ordinary monitor acquisition is not interruptible. Future cancellation and shutdownNow are attempts, not guaranteed force stops. yield is only a hint. — p. 29

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- Does sleep release locks? — p. 28
- What does join guarantee? — p. 28
- Does timed join stop the target thread? — p. 28
- Does interrupt immediately terminate a thread? — p. 28
- Why restore interruption? — p. 28
- Can interrupt cancel a monitor acquisition? — p. 28
- Does yield guarantee execution of another worker? — p. 28

</details>

<a name="book-05-chapter-05"></a>
### Lesson 05 — Thread scheduling and context switching

**PDF pages:** pp. 30–34 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 5.1 Who decides which thread runs? — p. 30
- 5.2 How a context switch works — p. 30
  - Context switches are not synchronization — p. 31
- 5.3 Thread priority and yield — p. 31
- 5.4 Too many threads: a worked CPU example — p. 31
- 5.5 Thread pool sizing for I/O workloads — p. 32
  - Worked example — p. 32
- 5.6 Experiment: sequential and concurrent waiting tasks — p. 33
- 5.7 Virtual thread scheduling: essential distinction — p. 33
- 5.8 Diagnose scheduling and contention in a service — p. 34
- 5.9 Interview and revision — p. 34
  - Notebook notes — Lesson 5 — p. 34

**Named Java examples** (code is inside the PDF):

- `SchedulingDemo.java` — p. 33

**Named diagrams:**

- Figure 5.1 • Simplified context switch from A to B — p. 30
- Figure 5.2 • Four CPUs, eight equal CPU-bound tasks (idealized) — p. 32

<details>
<summary>Concept checklist — notebook revision notes</summary>

- OS schedules platform threads. Context switch saves/restores execution state; it is not a heap copy or guaranteed cache flush. RUNNABLE includes ready and running. Priority and yield do not guarantee ordering. CPU-heavy tasks: start near processor count. Blocking I/O: Ncpu × Ucpu × (1 + W/C) is a heuristic only. Respect downstream resources and load-test. Virtual threads share carriers; CPU still limits parallelism. — p. 34

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Who schedules platform threads? — p. 34
- What is a context switch? — p. 34
- Does switching copy the whole stack? — p. 34
- Does high priority guarantee first execution? — p. 34
- Why can too many threads reduce throughput? — p. 34
- How would you size an I/O executor? — p. 34

</details>

<a name="book-05-chapter-06"></a>
### Lesson 06 — Race conditions and thread safety

**PDF pages:** pp. 35–42 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 6.1 What makes code thread-safe? — p. 35
- 6.2 Why count++ is not atomic — p. 35
  - Deterministic lost-update demonstration — p. 36
- 6.3 Three central properties: atomicity, visibility, ordering — p. 37
  - Atomicity problem — p. 37
  - Visibility problem — p. 38
  - Ordering problem — p. 38
- 6.4 Solution 1: synchronize the complete operation — p. 38
- 6.5 Solution 2: use an atomic variable — p. 39
- 6.6 Why volatile is not a counter fix — p. 40
- 6.7 Thread safety by design: do not share unnecessarily — p. 40
- 6.8 Concurrent collections and compound actions — p. 41
- 6.9 Real backend scenario: inventory and banking state — p. 41
- 6.10 Interview questions and practice — p. 42
  - Notebook notes — Lesson 6 — p. 42

**Named Java examples** (code is inside the PDF):

- `LostUpdateDemo.java` — p. 37
- `SafeCounterDemo.java` — p. 39

**Named diagrams:**

- Figure 6.1 • One lost update — p. 36
- Figure 6.2 • Two JVMs and one shared database — p. 41

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Race condition = correctness depends on timing. Data race = unordered conflicting accesses. count++ is read-modify-write, not atomic. Atomicity, visibility and ordering are separate. synchronized protects whole critical sections; atomic variables support single-state atomic updates; volatile does not fix increments. Prefer stateless services, immutable snapshots and thread confinement. Concurrent collections do not automatically make compound operations atomic. JVM locks do not protect distributed database invariants. — p. 42

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- Can a race happen on a single CPU? — p. 42
- Does join fix lost updates? — p. 42
- What is a data race? — p. 42
- Is a volatile counter thread-safe? — p. 42
- Is an immutable record automatically deeply immutable? — p. 42
- Why use ConcurrentHashMap.merge? — p. 42
- Does synchronized prevent races across service instances? — p. 42

</details>

<a name="book-05-chapter-07"></a>
### Lesson 07 — Synchronization and intrinsic locks

**PDF pages:** pp. 43–51 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 7.1 What is synchronization? — p. 43
- 7.2 Synchronized methods versus synchronized blocks — p. 44
  - Common mistake: create a new lock on every invocation — p. 44
- 7.3 Static synchronized methods — p. 45
  - Verify that different monitors can be acquired together — p. 46
- 7.4 Reentrant intrinsic locks — p. 46
- 7.5 What happens internally in the JVM? — p. 47
  - HotSpot implementation: enough for interviews — p. 48
- 7.6 Mutual exclusion AND visibility — p. 48
  - What if only the writer synchronizes? — p. 49
- 7.7 wait() releases its target monitor; sleep() does not — p. 49
- 7.8 Exceptions, nested locking and deadlock — p. 49
- 7.9 Backend example: stateless versus protected state — p. 50
- 7.10 Interview revision — p. 50
  - Notebook notes — Lesson 7 — p. 51

**Named Java examples** (code is inside the PDF):

- `MonitorIdentityDemo.java` — p. 46
- `ReentrancyDemo.java` — p. 47

**Named diagrams:**

- Figure 7.1 • Only one owner of the same monitor at a time — p. 43
- Figure 7.2 • Three distinct monitor identities — p. 45
- Figure 7.3 • Reentrant monitor depth — p. 47
- Figure 7.4 • Conceptual monitor acquisition (not exact HotSpot source) — p. 48

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Every object can be used as an intrinsic monitor. Instance synchronized uses this; static synchronized uses the Class object. Lock identity is essential. Intrinsic locks are reentrant. Monitor release happens-before subsequent acquisition of the same monitor. monitorenter/monitorexit for blocks, ACC_SYNCHRONIZED for methods. The JVM may use fast paths and contended monitor structures. Exception exit releases the lock but does not roll back state. Keep the whole invariant under one consistent policy. — p. 51

</details>

<details>
<summary>Indexed interview questions (9) — answers in PDF</summary>

- What does synchronized guarantee? — p. 50
- What lock does an instance method use? — p. 50
- What lock does a static method use? — p. 50
- Can two synchronized methods on different objects execute at once? — p. 50
- Is synchronized reentrant? — p. 51
- How does the JVM represent synchronized blocks? — p. 51
- Does an exception release the monitor? — p. 51
- Does wait release every lock? — p. 51
- Is synchronized always slow? — p. 51

</details>

<a name="book-05-chapter-08"></a>
### Lesson 08 — Java Memory Model and happens-before

**PDF pages:** pp. 52–62 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 8.1 What is the Java Memory Model, really? — p. 52
- 8.2 Start with a simple visibility example — p. 52
- 8.3 Happens-before from scratch — p. 53
  - Essential rules for Java interviews — p. 53
- 8.4 Understand synchronized with two possible schedules — p. 54
  - Schedule A: the writer acquires the lock first — p. 54
  - Schedule B: the reader acquires the lock first — p. 55
  - Schedule C: only the writer uses synchronized — p. 55
- 8.5 Volatile publication: a flag can publish other data — p. 55
  - Runnable publication example — p. 56
- 8.6 Thread start and join as publication boundaries — p. 57
- 8.7 Sequential consistency and data-race freedom — p. 57
  - Classic store-buffering example — p. 57
- 8.8 Acquire, release and barriers: what to know, what to skip — p. 58
- 8.9 Safe publication and final field guarantees — p. 58
- 8.10 Thread-safe lazy singleton: why volatile matters — p. 59
- 8.11 Practical backend pattern: immutable configuration snapshots — p. 60
- 8.12 Interview revision and reasoning exercises — p. 61
  - Apply the rules rather than memorize the answers — p. 62
  - Notebook notes — Lesson 8 — p. 62

**Named Java examples** (code is inside the PDF):

- `PublicationDemo.java` — p. 56
- `StartJoinDemo.java` — p. 57

**Named diagrams:**

- Figure 8.1 • Specification versus implementation — p. 52
- Figure 8.2 • Writer first: the happens-before chain — p. 54
- Figure 8.3 • Reader first: synchronization still works correctly — p. 55
- Figure 8.4 • Volatile flag publishes ordinary data — p. 56
- Figure 8.5 • Start and join provide both handoff directions — p. 57

<details>
<summary>Concept checklist — notebook revision notes</summary>

- JMM = specification of permitted memory observations. Happens-before is formal ordering, not clock order. Rules: program order, monitor unlock→lock, volatile write→read, start→worker, thread termination→join, transitivity. Both sides must participate in synchronization. Locks do not guarantee writer-first scheduling. Volatile flags can publish prior writes. DRF-SC supports interleaving-based reasoning for correctly synchronized programs. Safely publish immutable objects, avoid this escape, and remember final fields are not deep immutability. DCL requires volatile; holder/enum is often simpler. — p. 62

</details>

<details>
<summary>Indexed interview questions (9) — answers in PDF</summary>

- Is the JMM a region of JVM memory? — p. 61
- Is happens-before just wall-clock ordering? — p. 61
- Can a synchronized reader see the initial value? — p. 61
- Is synchronizing only the writer sufficient? — p. 61
- Can volatile publish other non-volatile fields? — p. 61
- Do start and join establish visibility? — p. 61
- What is DRF-SC? — p. 61
- Why is volatile needed in double-checked locking? — p. 61
- Does final make a list immutable? — p. 61

</details>

<a name="book-05-chapter-09"></a>
### Lesson 09 — Volatile and atomic variables

**PDF pages:** pp. 63–72 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 9.1 Why do we need volatile? — p. 63
  - Runnable stop-flag demonstration — p. 64
- 9.2 What volatile guarantees — and what it does not — p. 64
  - What happens internally? — p. 65
- 9.3 CAS from scratch — p. 65
  - Implement increment with a CAS loop — p. 66
- 9.4 AtomicInteger and the atomic package — p. 67
  - Atomic does not mean every combination of calls is atomic — p. 67
- 9.5 AtomicBoolean, AtomicLong and AtomicReference — p. 68
  - AtomicReference with an immutable state object — p. 68
- 9.6 The ABA problem — p. 69
- 9.7 LongAdder: scaling a statistics counter — p. 70
- 9.8 Backend decision guide — p. 71
- 9.9 Interview revision and practice — p. 72
  - Notebook notes — Lesson 9 — p. 72

**Named Java examples** (code is inside the PDF):

- `VolatileStopDemo.java` — p. 64
- `CasCounterDemo.java` — p. 66
- `AtomicStateDemo.java` — p. 69
- `LongAdderDemo.java` — p. 71

**Named diagrams:**

- Figure 9.1 • Atomic compare-and-set on a value of 10 — p. 65
- Figure 9.2 • CAS retry prevents one lost update — p. 66
- Figure 9.3 • ABA: the current reference is the same, but history differs — p. 69
- Figure 9.4 • One hot counter versus striped updates — p. 70

<details>
<summary>Concept checklist — notebook revision notes</summary>

- volatile: visibility, ordering, atomic individual reads/writes, not mutual exclusion or compound atomicity. CAS compares expected value and atomically updates on match. AtomicInteger/Long/ Boolean/Reference support different atomic states. AtomicReference uses identity; update functions may retry and must avoid side effects. ABA is a history problem; version stamps can detect changes. LongAdder stripes updates and sum is not a concurrent atomic snapshot. Use local atomics for local state, not distributed transactions. — p. 72

</details>

<details>
<summary>Indexed interview questions (9) — answers in PDF</summary>

- What is volatile? — p. 72
- Does volatile make count++ atomic? — p. 72
- What is CAS? — p. 72
- Is CAS always faster than a lock? — p. 72
- AtomicInteger vs volatile int? — p. 72
- Does AtomicReference.compareAndSet use equals? — p. 72
- What is ABA? — p. 72
- Why must updateAndGet functions be side-effect-free? — p. 72
- LongAdder vs AtomicLong? — p. 72

</details>

<a name="book-05-chapter-10"></a>
### Lesson 10 — ReentrantLock and Lock APIs

**PDF pages:** pp. 73–81 · [Open book](Java_Multithreading_Lessons_01-10_Expanded.pdf) · [Back to chapter table](#book-05)

**Detailed topics and study sections**

- 10.1 Why another lock when synchronized already exists? — p. 73
- 10.2 Basic implementation and the finally rule — p. 74
- 10.3 Reentrancy and lock ownership — p. 75
- 10.4 Acquisition methods: choose by requirement — p. 76
  - Timed lock acquisition — p. 76
  - Interruptible acquisition — p. 76
- 10.5 Fair versus unfair locks — p. 77
- 10.6 Essential AQS internals — p. 77
- 10.7 ReadWriteLock: many readers or one writer — p. 77
- 10.8 Condition and StampedLock: awareness — p. 78
- 10.9 Backend example: skip overlapping configuration refreshes — p. 79
- 10.10 Interview revision and mastery check — p. 80
  - Notebook notes — Lesson 10 — p. 80
- Volume 1 — Revision map before continuing — p. 80

**Named Java examples** (code is inside the PDF):

- `ExplicitLockDemo.java` — p. 74
- `HoldCountDemo.java` — p. 75

**Named diagrams:**

- Figure 10.1 • ReentrantLock hold count — p. 75
- Figure 10.2 • ReentrantLock acquisition using AQS (conceptual) — p. 77
- Figure 10.3 • Shared read versus exclusive write — p. 78

<details>
<summary>Concept checklist — notebook revision notes</summary>

- ReentrantLock: explicit reentrant lock, unlock in finally after success. lock waits; tryLock is immediate; timed tryLock and lockInterruptibly support cancellable waiting. AQS uses atomic state, owner tracking for exclusive locks, waiting queues and park/unpark. Fairness is optional and untimed tryLock may barge. ReadWriteLock allows concurrent readers; Condition supports distinct wait queues. Prefer synchronized for simple locking. Skip full AQS source and advanced StampedLock internals. — p. 80

</details>

<details>
<summary>Indexed interview questions (8) — answers in PDF</summary>

- Why use ReentrantLock? — p. 80
- Is it always better than synchronized? — p. 80
- Why unlock in finally? — p. 80
- What is reentrancy? — p. 80
- What is AQS? — p. 80
- Does fair lock guarantee strict execution order? — p. 80
- What is ReadWriteLock? — p. 80
- Does timed tryLock limit task duration? — p. 80

</details>

[Back to book catalog](#book-catalog)


---

<a name="book-06"></a>
## 06. Multithreading and Concurrency — Volume 2

**PDF:** [Java_Multithreading_Lessons_11-20_Expanded.pdf](Java_Multithreading_Lessons_11-20_Expanded.pdf) · **Pages:** 85 · **Chapters/lessons:** 10

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Lesson 11 | [wait(), notify() and notifyAll()](#book-06-chapter-01) | 3–8 |
| Lesson 12 | [Deadlock, livelock and starvation](#book-06-chapter-02) | 9–14 |
| Lesson 13 | [ExecutorService and Thread Pools](#book-06-chapter-03) | 15–22 |
| Lesson 14 | [Callable, Future and CompletableFuture](#book-06-chapter-04) | 23–30 |
| Lesson 15 | [Concurrent Collections and BlockingQueue](#book-06-chapter-05) | 31–37 |
| Lesson 16 | [Semaphore, CountDownLatch and CyclicBarrier](#book-06-chapter-06) | 38–44 |
| Lesson 17 | [ForkJoinPool and Parallel Streams](#book-06-chapter-07) | 45–49 |
| Lesson 18 | [Virtual Threads in Java 21](#book-06-chapter-08) | 50–57 |
| Lesson 19 | [ThreadLocal and Backend Concurrency Patterns](#book-06-chapter-09) | 58–69 |
| Lesson 20 | [Practical Multithreading Problems and Interview Revision](#book-06-chapter-10) | 70–85 |

<a name="book-06-chapter-01"></a>
### Lesson 11 — wait(), notify() and notifyAll()

**PDF pages:** pp. 3–8 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 11.1 Why threads need to communicate — p. 3
- 11.2 Internal working: wait set versus monitor contenders — p. 4
  - Example: one producer and one consumer — p. 4
  - Why use while instead of if? — p. 5
  - Lost notification example — p. 5
- 11.3 Full coding example: bounded buffer — p. 5
- 11.4 sleep() versus wait() — p. 7
- 11.5 Backend application and engineering choices — p. 7
- 11.6 Interview questions — p. 8
  - Notebook notes • Lesson 11 — p. 8

**Named Java examples** (code is inside the PDF):

- `BufferDemo.java` — p. 6

**Named diagrams:**

- Figure 11.1 • A thread waits for a condition, not just for a lock — p. 4

<details>
<summary>Concept checklist — notebook revision notes</summary>

- wait releases the target monitor; notify selects one arbitrary waiter; notifyAll signals all. The notifier retains the lock. Always test predicates under the same lock and use while. Reacquisition gives visibility. Restore interrupt status or propagate InterruptedException. Prefer BlockingQueue in real local producer-consumer systems. — p. 8

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- Q1. Why are wait and notify methods in Object? — p. 8
- Q2. Does notify release the lock immediately? — p. 8
- Q3. What happens if wait is called outside synchronized? — p. 8
- Q4. What is the difference between wait and sleep? — p. 8
- Q5. Why should wait be inside a while loop? — p. 8
- Q6. Can a thread hold two monitors and call wait on one? — p. 8
- Q7. What would you use in a real producer-consumer application? — p. 8

</details>

<a name="book-06-chapter-02"></a>
### Lesson 12 — Deadlock, livelock and starvation

**PDF pages:** pp. 9–14 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 12.1 Safety versus liveness — p. 9
  - Reproduce the problem — p. 10
- 12.2 Four necessary conditions (Coffman conditions) — p. 10
- 12.3 Prevent deadlock by consistent lock ordering — p. 11
  - Practical bank transfer example — p. 11
  - Alternative: timed lock acquisition — p. 12
- 12.4 Detecting deadlocks in a running application — p. 12
- 12.5 Livelock and starvation — p. 13
  - Executor starvation deadlock — p. 13
- 12.6 Interview questions — p. 14
  - Notebook notes • Lesson 12 — p. 14

**Named Java examples** (code is inside the PDF):

- `DeadlockDemo.java` — p. 10

**Named diagrams:**

- Figure 12.1 • Circular lock dependency — p. 9
- Figure 12.2 • Deadlock versus livelock — p. 13

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Deadlock = circular wait, livelock = active retries without progress, starvation = repeatedly denied resources. Acquire multiple locks in consistent order. Use tryLock with finally and bounded retries if appropriate. Read thread dumps for monitor ownership and executor dependencies. JVM locks are local to one process. — p. 14

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- Q1. Can synchronized cause deadlock? — p. 14
- Q2. What are the four conditions? — p. 14
- Q3. Can the JVM automatically resolve a deadlock? — p. 14
- Q4. Does sleep release a monitor? — p. 14
- Q5. Does a fair lock guarantee zero starvation in all cases? — p. 14
- Q6. Why might a thread dump show no Java-level deadlock when a service hangs? — p. 14
- Q7. Is increasing pool size a complete solution to starvation deadlock? — p. 14

</details>

<a name="book-06-chapter-03"></a>
### Lesson 13 — ExecutorService and Thread Pools

**PDF pages:** pp. 15–22 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 13.1 Why do we use thread pools? — p. 15
- 13.2 ThreadPoolExecutor: seven constructor parameters — p. 16
  - Submission algorithm: core → queue → max → reject — p. 17
- 13.3 Essential internal working — p. 17
- 13.4 Common executor types and queues — p. 18
  - Scheduled tasks — p. 18
- 13.5 Rejection policies and backpressure — p. 19
- 13.6 How many threads should a pool have? — p. 19
- 13.7 Graceful shutdown and starvation — p. 19
- 13.8 Spring Boot: configuring an @Async executor — p. 20
- 13.9 Interview questions — p. 21
  - Notebook notes • Lesson 13 — p. 22

**Named Java examples** (code is inside the PDF):

- `PoolDemo.java` — p. 15

**Named diagrams:**

- Figure 13.1 • Tasks and workers are separate — p. 15
- Figure 13.2 • ThreadPoolExecutor admission flow — p. 17

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Core → queue → max → reject. Fixed pools have unbounded queues by default; cached pools can grow excessively. Use a bounded queue and an explicit rejection strategy. Size workers for workload and downstream capacity. Do not wait for children queued behind their parents. Shut down executors gracefully. In Spring, use a managed named executor and proxy-based async calls. — p. 22

</details>

<details>
<summary>Indexed interview questions (9) — answers in PDF</summary>

- Q1. Why use a pool? — p. 21
- Q2. execute versus submit? — p. 21
- Q3. When does a pool create extra workers above core size? — p. 21
- Q4. Why can an unbounded queue be dangerous? — p. 21
- Q5. Is maximumPoolSize useful with an unbounded queue? — p. 21
- Q6. What is CallerRunsPolicy? — p. 21
- Q7. Can shutdownNow guarantee that a task stops? — p. 21
- Q8. How do you size a pool? — p. 21
- Q9. Why is @Async self-invocation problematic? — p. 21

</details>

<a name="book-06-chapter-04"></a>
### Lesson 14 — Callable, Future and CompletableFuture

**PDF pages:** pp. 23–30 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 14.1 Runnable versus Callable — p. 23
- 14.2 Future and FutureTask — p. 23
  - Future limitation: blocking and manual coordination — p. 24
- 14.3 CompletableFuture: composition, not necessarily nonblocking I/O — p. 25
  - Starting a task — p. 25
- 14.4 Transformation and dependent stages — p. 25
  - thenCompose: dependent asynchronous operations — p. 26
  - thenCombine: independent operations — p. 26
  - allOf and anyOf — p. 26
- 14.5 Exception handling — p. 27
- 14.6 get(), join(), timeouts and cancellation — p. 27
- 14.7 Essential internal working — p. 28
- 14.8 Practical Spring Boot example: aggregate independent banking APIs — p. 28
- 14.9 Interview questions — p. 29
  - Notebook notes • Lesson 14 — p. 30

**Named diagrams:**

- Figure 14.1 • From Callable to Future result — p. 24
- Figure 14.2 • Composition patterns — p. 26

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Runnable = void; Callable = result + checked exception. FutureTask wraps computation and stores result. Future.get blocks. CompletableFuture adds stages. supplyAsync returns value; runAsync returns Void. thenApply transforms; thenCompose chains dependent futures; thenCombine combines independent results; allOf waits for all; anyOf first completion. Use explicit executors for blocking I/O. Timeouts are not automatic cancellation. Keep transaction and MDC propagation in mind. — p. 30

</details>

<details>
<summary>Indexed interview questions (10) — answers in PDF</summary>

- Q1. Runnable vs Callable? — p. 29
- Q2. FutureTask vs Future? — p. 29
- Q3. Why CompletableFuture? — p. 30
- Q4. thenApply vs thenCompose? — p. 30
- Q5. thenCombine vs allOf? — p. 30
- Q6. Which thread executes thenApply? — p. 30
- Q7. What is the default executor for async stages? — p. 30
- Q8. Does orTimeout cancel the network call? — p. 30
- Q9. exceptionally vs handle? — p. 30
- Q10. Can CompletableFuture cause deadlock? — p. 30

</details>

<a name="book-06-chapter-05"></a>
### Lesson 15 — Concurrent Collections and BlockingQueue

**PDF pages:** pp. 31–37 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 15.1 Why ordinary collections are not enough — p. 31
  - Brief revision: ConcurrentHashMap — p. 31
  - Brief revision: CopyOnWriteArrayList — p. 32
- 15.2 BlockingQueue from scratch — p. 32
  - Four forms of queue operations — p. 32
- 15.3 ArrayBlockingQueue internals — p. 32
- 15.4 LinkedBlockingQueue and SynchronousQueue — p. 33
- 15.5 Full producer-consumer example — p. 35
  - Memory visibility guarantee — p. 35
- 15.6 Backpressure and backend application — p. 35
- 15.7 Interview questions — p. 36
  - Notebook notes • Lesson 15 — p. 37

**Named Java examples** (code is inside the PDF):

- `QueueDemo.java` — p. 35

**Named diagrams:**

- Figure 15.1 • Bounded buffer, capacity three — p. 32
- Figure 15.2 • Circular queue and two conditions — p. 33

<details>
<summary>Concept checklist — notebook revision notes</summary>

- CHM: CAS plus bin-level synchronization, atomic per-key methods, no nulls. COWAL: snapshot iterators, O(n) writes. BlockingQueue: put/take wait, offer/poll return special values or use timed overloads. ArrayBlockingQueue: fixed circular array, one lock, two Conditions. LinkedBlockingQueue: linked nodes, optional bound, separate put/take locks. SynchronousQueue: zero storage. Bound queues, handle overload and choose durable messaging for durable tasks. — p. 37

</details>

<details>
<summary>Indexed interview questions (10) — answers in PDF</summary>

- Q1. Why not use a normal HashMap with concurrent writes? — p. 36
- Q2. Are compound operations on ConcurrentHashMap automatically atomic? — p. 36
- Q3. Why CopyOnWriteArrayList for read-heavy workloads? — p. 36
- Q4. How does BlockingQueue differ from Queue? — p. 36
- Q5. put vs offer? — p. 36
- Q6. ArrayBlockingQueue vs LinkedBlockingQueue? — p. 36
- Q7. What is SynchronousQueue? — p. 36
- Q8. How does a bounded queue implement backpressure? — p. 36
- Q9. Why should task objects be immutable? — p. 37
- Q10. Can BlockingQueue replace SQS? — p. 37

</details>

<a name="book-06-chapter-06"></a>
### Lesson 16 — Semaphore, CountDownLatch and CyclicBarrier

**PDF pages:** pp. 38–44 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 16.1 Semaphore: limiting concurrent access — p. 38
  - Essential AQS internals — p. 39
- 16.2 Backend: protect a downstream API — p. 39
- 16.3 CountDownLatch: wait until events occur — p. 40
  - Testing concurrent code with two latches — p. 41
- 16.4 CyclicBarrier: meet at every phase — p. 41
- 16.5 Comparison and brief Phaser overview — p. 43
  - Memory consistency — p. 43
- 16.6 Interview questions — p. 43
  - Notebook notes • Lesson 16 — p. 44

**Named Java examples** (code is inside the PDF):

- `SemaphoreDemo.java` — p. 38
- `LatchDemo.java` — p. 40
- `BarrierDemo.java` — p. 42

**Named diagrams:**

- Figure 16.1 • Semaphore with two permits — p. 38
- Figure 16.2 • One-time completion signal — p. 40
- Figure 16.3 • Three workers, two processing phases — p. 42

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Semaphore: acquire/release permits, use finally after successful acquire, no owner, limit concurrency not rate. Latch: countDown/await zero, one-shot, not success tracking. Barrier: fixed participants await each other, reusable, broken on failed rendezvous. Phaser: flexible participants and phases. AQS shared state underlies Semaphore and CountDownLatch; skip detailed queue internals. — p. 44

</details>

<details>
<summary>Indexed interview questions (10) — answers in PDF</summary>

- Q1. Semaphore vs ReentrantLock? — p. 43
- Q2. Why release in finally? — p. 43
- Q3. Can release increase permits beyond the initial number? — p. 43
- Q4. Does Semaphore limit requests per second? — p. 43
- Q5. Can CountDownLatch be reused? — p. 43
- Q6. Does countDown block? — p. 43
- Q7. Does latch reaching zero prove all tasks succeeded? — p. 43
- Q8. CountDownLatch vs CyclicBarrier? — p. 43
- Q9. What happens when one barrier participant is interrupted while waiting? — p. 43
- Q10. When use Phaser? — p. 43

</details>

<a name="book-06-chapter-07"></a>
### Lesson 17 — ForkJoinPool and Parallel Streams

**PDF pages:** pp. 45–49 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 17.1 What is fork/join? — p. 45
- 17.2 Work stealing: essential internals — p. 45
- 17.3 Full Java example: recursive sum — p. 46
- 17.4 The common pool and parallel streams — p. 47
  - Common mistake: shared mutable output — p. 47
- 17.5 When is parallelism worth it? — p. 48
- 17.6 Interview questions — p. 48
  - Notebook notes • Lesson 17 — p. 49

**Named Java examples** (code is inside the PDF):

- `ForkJoinDemo.java` — p. 46

**Named diagrams:**

- Figure 17.1 • Recursive decomposition of array sum — p. 45
- Figure 17.2 • An idle worker steals work — p. 46

<details>
<summary>Concept checklist — notebook revision notes</summary>

- ForkJoinPool = CPU-oriented divide-and-conquer executor with work stealing. RecursiveTask returns result, RecursiveAction does not. fork schedules, join obtains result. Common pool shared with default CF async methods. Parallel streams split with Spliterator, use associative reductions, avoid shared mutation and blocking I/O. Benchmark before enabling parallelism. — p. 49

</details>

<details>
<summary>Indexed interview questions (8) — answers in PDF</summary>

- Q1. What is fork/join? — p. 48
- Q2. What is work stealing? — p. 48
- Q3. RecursiveTask vs RecursiveAction? — p. 48
- Q4. Does fork create a thread? — p. 48
- Q5. Why prefer left.fork(), right.compute(), left.join()? — p. 48
- Q6. Are parallel streams always faster? — p. 48
- Q7. What is dangerous about blocking HTTP in a parallel stream? — p. 48
- Q8. Is forEach ordered? — p. 48

</details>

<a name="book-06-chapter-08"></a>
### Lesson 18 — Virtual Threads in Java 21

**PDF pages:** pp. 50–57 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 18.1 Why do we need virtual threads? — p. 50
- 18.2 What are virtual threads? — p. 50
- 18.3 Carrier threads, mounting and unmounting — p. 51
- 18.4 Virtual thread executors — p. 52
- 18.5 Pinning in Java 21 — p. 53
- 18.6 Do not pool virtual threads to limit resources — p. 54
- 18.7 Spring Boot integration — p. 55
- 18.8 Virtual threads vs CompletableFuture vs reactive programming — p. 56
- 18.9 Interview questions — p. 56
  - Notebook notes • Lesson 18 — p. 57

**Named Java examples** (code is inside the PDF):

- `VirtualThreadDemo.java` — p. 53

**Named diagrams:**

- Figure 18.1 • Example one-second request — p. 50
- Figure 18.2 • Platform vs virtual mapping — p. 51
- Figure 18.3 • Blocking HTTP request with one carrier — p. 52
- Figure 18.4 • Normal waiting versus pinned waiting — p. 54
- Figure 18.5 • Resource limits independent of thread count — p. 54
- Figure 18.6 • Spring MVC request processing — p. 55

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Java 21 virtual threads: JEP 444, Project Loom, M:N mapping, carrier, mount/unmount, continuation. Dedicated scheduler. Use Thread.startVirtualThread or Executors.newVirtualThreadPerTaskExecutor. Blocking synchronized/native operations can pin in Java 21; JDK 24 changes monitor pinning. Prefer per-task virtual threads and semaphore-based resource limits. Spring Boot 3.2+: spring.threads.virtual.enabled=true. Improve throughput for blocking I/O, not CPU speed. Virtual threads are daemon threads. — p. 57

</details>

<details>
<summary>Indexed interview questions (10) — answers in PDF</summary>

- Q1. What are virtual threads? — p. 56
- Q2. What is Project Loom? — p. 56
- Q3. What is a carrier thread? — p. 56
- Q4. What are mounting and unmounting? — p. 56
- Q5. Do virtual threads make tasks faster? — p. 56
- Q6. What is pinning in Java 21? — p. 56
- Q7. Should virtual threads be pooled? — p. 56
- Q8. Are they good for CPU-intensive work? — p. 57
- Q9. Do they use the common ForkJoinPool? — p. 57
- Q10. Do they eliminate synchronization requirements? — p. 57

</details>

<a name="book-06-chapter-09"></a>
### Lesson 19 — ThreadLocal and Backend Concurrency Patterns

**PDF pages:** pp. 58–69 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 19.1 What is ThreadLocal? — p. 58
- 19.2 Practical Java example — p. 59
- 19.3 How ThreadLocal works internally — p. 59
- 19.4 Weak references and memory retention — p. 60
- 19.5 Thread pool reuse: the security risk — p. 61
- 19.6 InheritableThreadLocal — p. 62
- 19.7 ThreadLocal in real Spring Boot applications — p. 63
  - Spring Security: SecurityContextHolder — p. 63
  - MDC: Mapped Diagnostic Context — p. 63
  - Imperative transaction context — p. 64
- 19.8 @Async and safe context propagation — p. 65
- 19.9 ThreadLocal and virtual threads — p. 67
- 19.10 Choosing ThreadLocal appropriately — p. 68
- 19.11 Interview questions — p. 68
  - Notebook notes • Lesson 19 — p. 69

**Named Java examples** (code is inside the PDF):

- `ThreadLocalDemo.java` — p. 59
- `ReuseDemo.java` — p. 62
- `MdcTaskDecorator.java` — p. 66

**Named diagrams:**

- Figure 19.1 • Shared state versus thread-local state — p. 58
- Figure 19.2 • The map belongs to the Thread, not the ThreadLocal — p. 60
- Figure 19.3 • Stale ThreadLocalMap entry — p. 61
- Figure 19.4 • Same worker, different requests — p. 61
- Figure 19.5 • Thread-bound context in imperative Spring MVC — p. 63
- Figure 19.6 • A transaction is associated with the current thread — p. 65
- Figure 19.7 • Capture, install, execute, restore — p. 66
- Figure 19.8 • Virtual thread context survives carrier changes — p. 67

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Each Thread has a ThreadLocalMap, with weak keys and strong values; open addressing and linear probing. Use remove in finally for request scopes. Pool reuse can expose previous users and retain memory. InheritableThreadLocal copies at thread creation, not submission. SecurityContextHolder, MDC and TransactionSynchronizationManager use thread-bound context in imperative applications. TaskDecorator captures/restores MDC; security wrappers propagate authentication; transactions need independent boundaries. Virtual threads retain their own context across carrier changes. Prefer explicit business parameters. — p. 69

</details>

<details>
<summary>Indexed interview questions (11) — answers in PDF</summary>

- Q1. What is ThreadLocal? — p. 68
- Q2. Where are values stored? — p. 68
- Q3. Why are keys weak? — p. 68
- Q4. How can values leak? — p. 68
- Q5. Why use remove in finally? — p. 68
- Q6. Why is thread pool reuse important? — p. 68
- Q7. ThreadLocal vs InheritableThreadLocal? — p. 68
- Q8. Does @Async automatically propagate ThreadLocal context? — p. 68
- Q9. Where is ThreadLocal used in Spring? — p. 68
- Q10. Does an async method join the caller’s transaction? — p. 68
- Q11. Does a virtual thread lose ThreadLocal when it unmounts? — p. 68

</details>

<a name="book-06-chapter-10"></a>
### Lesson 20 — Practical Multithreading Problems and Interview Revision

**PDF pages:** pp. 70–85 · [Open book](Java_Multithreading_Lessons_11-20_Expanded.pdf) · [Back to chapter table](#book-06)

**Detailed topics and study sections**

- 20.1 Must-practice coding problems — p. 70
  - Problem 1: Thread-safe counter — p. 70
  - Problem 2: Print odd and even numbers using two threads — p. 71
  - Problems 3 and 4: Producer-consumer, manual and BlockingQueue — p. 72
  - Problem 5: Thread-safe singleton — p. 73
  - Problem 6: Deadlock prevention — p. 74
  - Problem 7: Executor starvation — p. 75
  - Problem 8: Combine independent API calls — p. 75
  - Problem 9: Limit downstream concurrency — p. 76
  - Problem 10: Thread-safe inventory update — p. 76
- 20.2 Output prediction: try before reading the answers — p. 76
  - Answer key — p. 77
- 20.3 ThreadPoolExecutor interview exercise — p. 77
- 20.4 Spring Boot concurrency scenarios — p. 78
  - Backend decision-making test — p. 79
- 20.5 Forty essential interview flashcards — p. 79
  - Thread fundamentals (1–6) — p. 79
  - Thread safety and Java Memory Model (7–14) — p. 80
  - Locks and coordination (15–20) — p. 80
  - Executors and asynchronous programming (21–28) — p. 80
  - Concurrent collections and synchronizers (29–33) — p. 81
  - Modern Java and backend concurrency (34–40) — p. 81
- 20.6 Must-practice versus optional problems — p. 81
- 20.7 Final multithreading revision cheat sheet — p. 82
  - Fundamentals and memory model — p. 82
  - Locks and executors — p. 83
  - Concurrent collections, synchronizers and modern Java — p. 83
  - Spring Boot and backend engineering — p. 84
- 20.8 Final mastery checklist — p. 84
- 20.9 What to do after completing the course — p. 85
  - Course completion • 20 of 20 lessons covered — p. 85

**Named Java examples** (code is inside the PDF):

- `CounterPractice.java` — p. 71
- `OddEvenPractice.java` — p. 72
- `ProducerConsumerPractice.java` — p. 73

**Named diagrams:**

- Figure 20.1 • Alternating monitor predicates — p. 72
- Figure 20.2 • Latency model for two independent API calls — p. 75

[Back to book catalog](#book-catalog)


---

<a name="book-07"></a>
## 07. Exception Handling

**PDF:** [Java_Exception_Handling_Expanded_Study_Book.pdf](Java_Exception_Handling_Expanded_Study_Book.pdf) · **Pages:** 55 · **Chapters/lessons:** 10

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Chapter 01 | [Exceptions and the Throwable hierarchy](#book-07-chapter-01) | 3–7 |
| Chapter 02 | [Checked and unchecked exceptions](#book-07-chapter-02) | 8–11 |
| Chapter 03 | [try, catch, finally and multi-catch](#book-07-chapter-03) | 12–16 |
| Chapter 04 | [throw, throws and exception propagation](#book-07-chapter-04) | 17–21 |
| Chapter 05 | [Custom exceptions and exception chaining](#book-07-chapter-05) | 22–26 |
| Chapter 06 | [Try-with-resources and reliable cleanup](#book-07-chapter-06) | 27–31 |
| Chapter 07 | [Suppressed exceptions in depth](#book-07-chapter-07) | 32–36 |
| Chapter 08 | [Spring Boot exception handling](#book-07-chapter-08) | 37–41 |
| Chapter 09 | [Reliable backend failure handling](#book-07-chapter-09) | 42–47 |
| Chapter 10 | [Practical exercises and interview revision](#book-07-chapter-10) | 48–55 |

<a name="book-07-chapter-01"></a>
### Chapter 01 — Exceptions and the Throwable hierarchy

**PDF pages:** pp. 3–7 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Why exceptions exist • Exception objects • Error versus Exception • Common failures

**Detailed topics and study sections**

- 1. What is an exception? — p. 3
- 2. Java exception hierarchy — p. 4
- 3. What does an exception object contain? — p. 5
- 4. Common failure types and their meanings — p. 6
- 5. Exceptions versus ordinary results — p. 7
- Interview focus — p. 7
- Notebook notes — p. 7

**Named Java examples** (code is inside the PDF):

- `FirstException.java` — p. 3
- `ThrowableDetails.java` — p. 5
- `CommonFailures.java` — p. 6

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Throwable carries type, message, cause, stack trace and suppressed exceptions. — p. 7
- Error and RuntimeException branches are unchecked. — p. 7
- A thrown exception skips remaining statements on the normal path. — p. 7
- Choose exceptions according to the method contract; avoid using them for routine branching. — p. 7

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- What is the root of the exception hierarchy? — p. 7
- Can an Error be caught? — p. 7
- What is the difference between an exception and an error? — p. 7
- Can checked exceptions occur at runtime? — p. 7

</details>

<a name="book-07-chapter-02"></a>
### Chapter 02 — Checked and unchecked exceptions

**PDF pages:** pp. 8–11 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Catch-or-declare rule • Compile-time analysis • API contracts • Common interview traps

**Detailed topics and study sections**

- 1. What exactly is being checked? — p. 8
- 2. Unchecked exceptions — p. 9
- 3. Why the difference matters for API design — p. 10
- 4. Catch reachability and compile errors — p. 10
  - Checked exceptions and lambdas — p. 10
- 5. Practical contract decisions — p. 11
  - Practice — p. 11
  - Practice — p. 11
- Interview focus — p. 11
- Notebook notes — p. 11

**Named Java examples** (code is inside the PDF):

- `CheckedHandling.java` — p. 8
- `UncheckedContract.java` — p. 9
- `CallableFailure.java` — p. 10

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Checked means catch or declare; unchecked means no such compiler obligation. — p. 11
- RuntimeException and Error are unchecked, not inherently harmless. — p. 11
- The declaration at the call site determines compile-time obligations. — p. 11
- Use meaningful API contracts; preserve causes when translating failures. — p. 11

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- Are checked exceptions detected at compile time? — p. 11
- Can unchecked exceptions be declared in throws? — p. 11
- Why does Spring use unchecked DataAccessException? — p. 11

</details>

<a name="book-07-chapter-03"></a>
### Chapter 03 — try, catch, finally and multi-catch

**PDF pages:** pp. 12–16 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Control flow • Handler matching • Finally behavior • Tricky return cases

**Detailed topics and study sections**

- 1. How a try/catch statement executes — p. 12
- 2. Multi-catch versus multiple catch blocks — p. 12
- 3. Why finally exists — p. 13
- 4. Return statements inside try and finally — p. 14
- 5. When finally masks the original exception — p. 15
- 6. Does finally always execute? — p. 15
- 7. Nested try blocks and catch failures — p. 16
- Interview focus — p. 16
- Notebook notes — p. 16

**Named Java examples** (code is inside the PDF):

- `CatchOrder.java` — p. 12
- `MultiCatchDemo.java` — p. 13
- `FinallyPaths.java` — p. 13
- `FinallyReturn.java` — p. 14
- `FinallyMasks.java` — p. 15
- `NestedHandlers.java` — p. 16

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Catch handlers are matched top to bottom by assignable type. — p. 16
- Put subclasses before superclasses; multi-catch cannot contain related alternatives. — p. 16
- Finally runs before normal or abrupt completion, except when control never reaches it. — p. 16
- A return or throw from finally can replace a pending return or throwable. — p. 16
- Use finally for non-AutoCloseable cleanup such as unlock() and ThreadLocal.remove(). — p. 16

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Can try appear without catch? — p. 16
- Can multiple catch blocks execute for one throw? — p. 16
- Can finally override a return? — p. 16
- What is the advantage of multi-catch? — p. 16

</details>

<a name="book-07-chapter-04"></a>
### Chapter 04 — throw, throws and exception propagation

**PDF pages:** pp. 17–21 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Explicit throws • Stack unwinding • JVM exception tables • Overriding rules

**Detailed topics and study sections**

- 1. throw versus throws — p. 17
- 2. Propagation through the call stack — p. 18
- 3. What the JVM does: a bytecode-level view — p. 19
- 4. Rethrowing versus wrapping — p. 20
- 5. Checked exception rules in overriding — p. 20
  - Advanced awareness: precise rethrow — p. 21
- Interview focus — p. 21
- Notebook notes — p. 21

**Named Java examples** (code is inside the PDF):

- `ThrowVsThrows.java` — p. 17
- `StackUnwinding.java` — p. 18
- `BytecodeCatch.java` — p. 19
- `RethrowTrace.java` — p. 20
- `OverrideThrows.java` — p. 20

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Throw creates abrupt completion; throws documents and constrains checked API contracts. — p. 21
- Stack unwinding exits frames until a matching handler is found. — p. 21
- A catch handler does not resume execution at the failed instruction. — p. 21
- Exception table controls runtime dispatch; Exceptions attribute records declarations. — p. 21
- Rethrow preserves the throwable; wrap with a cause when translating abstractions. — p. 21

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- What happens if an exception is not handled? — p. 21
- Does throws throw an exception? — p. 21
- What does the JVM exception table store? — p. 21
- Can an overriding method declare a new checked exception? — p. 21

</details>

<a name="book-07-chapter-05"></a>
### Chapter 05 — Custom exceptions and exception chaining

**PDF pages:** pp. 22–26 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Domain contracts • Constructors • Cause preservation • Layered error handling

**Detailed topics and study sections**

- 1. Why create a custom exception? — p. 22
- 2. Custom checked exception — p. 23
- 3. Exception chaining: keep the original cause — p. 23
- 4. What should the custom exception contain? — p. 25
- 5. Where should we catch exceptions? — p. 25
  - When not to wrap — p. 25
- Interview focus — p. 26
- Notebook notes — p. 26

**Named Java examples** (code is inside the PDF):

- `CustomExceptionDemo.java` — p. 22
- `CheckedImportException.java` — p. 23
- `ExceptionChaining.java` — p. 24

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use meaningful domain types instead of one generic Exception everywhere. — p. 26
- Choose checked or unchecked based on the method’s failure contract. — p. 26
- Call super(message, cause) when translating a lower-level failure. — p. 26
- Catch at the layer that can recover, translate or report meaningfully. — p. 26
- Keep internal exception objects separate from public API error bodies. — p. 26

</details>

<details>
<summary>Indexed interview questions (3) — answers in PDF</summary>

- How do you create a custom checked exception? — p. 26
- Why pass the original exception as a cause? — p. 26
- What is the difference between a cause and a suppressed exception? — p. 26

</details>

<a name="book-07-chapter-06"></a>
### Chapter 06 — Try-with-resources and reliable cleanup

**PDF pages:** pp. 27–31 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** AutoCloseable • Reverse closing order • Java 9 syntax • Resource initialization

**Detailed topics and study sections**

- 1. Why garbage collection is not enough — p. 27
- 2. How to use try-with-resources — p. 27
- 3. AutoCloseable versus Closeable — p. 28
- 4. Failure while initializing a resource — p. 29
- 5. Java 9 enhancement: existing effectively final resources — p. 30
- 6. JDBC example and ownership — p. 30
  - Other cleanup patterns — p. 30
- Interview focus — p. 31
- Notebook notes — p. 31

**Named Java examples** (code is inside the PDF):

- `ReadWithResources.java` — p. 27
- `ResourceLifecycle.java` — p. 28
- `ResourceInitFailure.java` — p. 29
- `ExistingResource.java` — p. 30

<details>
<summary>Concept checklist — notebook revision notes</summary>

- GC does not guarantee timely external resource cleanup. — p. 31
- Try-with-resources (Java 7) closes AutoCloseable resources automatically. — p. 31
- Initialization is left to right; closing is reverse order. — p. 31
- Java 9 allows existing final or effectively final variables. — p. 31
- Do not close resources owned by a framework or another caller. — p. 31

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Which resources can be used in try-with-resources? — p. 31
- How are multiple resources closed? — p. 31
- Can try-with-resources have no catch or finally? — p. 31
- What if resource B fails during initialization? — p. 31

</details>

<a name="book-07-chapter-07"></a>
### Chapter 07 — Suppressed exceptions in depth

**PDF pages:** pp. 32–36 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Primary failure • Closing failures • Cause versus suppression • Compiler translation

**Detailed topics and study sections**

- 1. The problem: two failures in one operation — p. 32
- 2. What if the body succeeds? — p. 33
- 3. What the compiler conceptually generates — p. 34
  - Edge cases worth recognizing — p. 34
- 4. Cause and suppression are different relationships — p. 35
- 5. Why this matters in backend engineering — p. 35
  - Practice — p. 35
  - Practice — p. 36
- Interview focus — p. 36
- Notebook notes — p. 36

**Named Java examples** (code is inside the PDF):

- `SuppressionDemo.java` — p. 32
- `CloseFailureOnly.java` — p. 33
- `CauseAndSuppression.java` — p. 35

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Try-with-resources preserves the primary failure and attaches closing failures. — p. 36
- Inspect getSuppressed() as well as getCause(). — p. 36
- Closing occurs in reverse order and can change an otherwise successful outcome. — p. 36
- Do not discard stack traces by logging only the exception message. — p. 36

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- What is a suppressed exception? — p. 36
- What if both try and close throw? — p. 36
- What if only close throws? — p. 36
- Does ordinary finally automatically suppress its failure? — p. 36

</details>

<a name="book-07-chapter-08"></a>
### Chapter 08 — Spring Boot exception handling

**PDF pages:** pp. 37–41 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Spring MVC • @ExceptionHandler • @RestControllerAdvice • Validation • HTTP error contracts

**Detailed topics and study sections**

- 1. Why handle exceptions at the HTTP boundary? — p. 37
- 2. Local versus global handling — p. 38
- 3. Designing a consistent error response — p. 38
- 4. Choosing HTTP status codes deliberately — p. 39
- 5. Validation failures — p. 40
- 6. Unexpected errors and logging — p. 40
- 7. How to test exception mapping — p. 41
- Interview focus — p. 41
- Notebook notes — p. 41

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Translate internal Java exceptions into explicit HTTP error contracts. — p. 41
- Prefer centralized advice and meaningful domain types. — p. 41
- ProblemDetail supplies standard problem fields plus extension properties. — p. 41
- Handle validation, authentication, authorization and unexpected errors at appropriate boundaries. — p. 41
- Test status and response fields, not just Java exception types. — p. 41

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- What is @RestControllerAdvice? — p. 41
- What is @ExceptionHandler? — p. 41
- Should we expose the Java exception message to API clients? — p. 41
- Does MVC advice catch every exception anywhere in the application? — p. 41

</details>

<a name="book-07-chapter-09"></a>
### Chapter 09 — Reliable backend failure handling

**PDF pages:** pp. 42–47 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Transactions • Interrupts • Futures • Retry • Exception handling best practices

**Detailed topics and study sections**

- 1. Exceptions do not automatically undo side effects — p. 42
- 2. Spring @Transactional and rollback rules — p. 42
  - Why not catch every exception in a transaction? — p. 43
- 3. InterruptedException and cooperative cancellation — p. 43
- 4. Exception handling across thread boundaries — p. 44
- 5. CompletableFuture failure handling — p. 45
- 6. Retry is not exception handling by itself — p. 46
- 7. Common anti-patterns and corrections — p. 46
- Interview focus — p. 47
- Notebook notes — p. 47

**Named Java examples** (code is inside the PDF):

- `SideEffectDemo.java` — p. 42
- `InterruptHandling.java` — p. 44
- `AsyncFailures.java` — p. 44
- `FutureRecovery.java` — p. 45

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Handle exceptions at the appropriate ownership boundary. — p. 47
- Preserve causes, report failures honestly and avoid swallowing interrupts. — p. 47
- Spring transaction rollback rules depend on the proxy boundary and configuration. — p. 47
- Future failures must be observed; async operations require explicit error handling. — p. 47
- Retry only bounded, safe, classified operations; consider idempotency and timeouts. — p. 47

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Does throwing an exception undo previous changes? — p. 47
- What is the default Spring rollback rule? — p. 47
- Can a try/catch around Thread.start() handle the child’s failure? — p. 47
- What should you do when catching InterruptedException? — p. 47

</details>

<a name="book-07-chapter-10"></a>
### Chapter 10 — Practical exercises and interview revision

**PDF pages:** pp. 48–55 · [Open book](Java_Exception_Handling_Expanded_Study_Book.pdf) · [Back to chapter table](#book-07)

**Core concepts:** Integrated backend lab • Output prediction • Compilation traps • Cheat sheet

**Detailed topics and study sections**

- 1. End-to-end practice: applicant lookup — p. 48
  - Extend this lab independently — p. 49
- 2. Output prediction drills — p. 49
  - Drill 1 — Statements after throw — p. 49
  - Drill 2 — First matching catch — p. 50
  - Drill 3 — Finally with pending return — p. 50
  - Drill 4 — Finally replaces exception — p. 50
  - Drill 5 — Throw from catch — p. 50
  - Drill 6 — Rethrow and cause — p. 50
  - Drill 7 — Resource order — p. 50
  - Drill 8 — Suppressed failure — p. 51
  - Drill 9 — Runtime null throw — p. 51
  - Drill 10 — CompletableFuture recovery — p. 51
- 3. Compilation questions — p. 51
- 4. Frequently asked interview questions — p. 51
- 5. Final notebook cheat sheet — p. 54
- 6. Mastery checklist and depth boundaries — p. 55
- 7. Standard references for further reading — p. 55

**Named Java examples** (code is inside the PDF):

- `ApplicantLookupLab.java` — p. 48

<details>
<summary>Indexed interview questions (40) — answers in PDF</summary>

- 01. What is an exception? — p. 52
- 02. What is Throwable? — p. 52
- 03. Exception vs Error? — p. 52
- 04. Checked vs unchecked? — p. 52
- 05. Are runtime exceptions always programming errors? — p. 52
- 06. What is exception propagation? — p. 52
- 07. What is stack unwinding? — p. 52
- 08. What happens when no handler is found? — p. 52
- 09. What is throw vs throws? — p. 52
- 10. Can you declare multiple exceptions? — p. 52
- 11. Can you throw null? — p. 52
- 12. What is the JVM exception table? — p. 52
- 13. What happens if an exception is caught? — p. 52
- 14. Can multiple catch handlers handle the same throw in one try? — p. 52
- 15. Why put specific catches first? — p. 52
- 16. What is multi-catch? — p. 52
- 17. Does finally always execute? — p. 52
- 18. Can finally change the returned value? — p. 52
- 19. Can try exist without catch? — p. 52
- 20. What happens if finally throws? — p. 52
- 21. Can overriding methods throw broader checked exceptions? — p. 52
- 22. Can methods be overloaded only by throws? — p. 52
- 23. How to define a custom exception? — p. 52
- 24. Why preserve the cause? — p. 52
- 25. What is try-with-resources? — p. 52
- 26. AutoCloseable vs Closeable? — p. 53
- 27. What is the resource closing order? — p. 53
- 28. What if body and close both throw? — p. 53
- 29. What if body succeeds but close fails? — p. 53
- 30. What is getSuppressed()? — p. 53
- 31. What changed in Java 9 for resources? — p. 53
- 32. Can garbage collection replace close()? — p. 53
- 33. What is @RestControllerAdvice? — p. 53
- 34. How should unexpected backend errors be exposed? — p. 53
- 35. What are Spring rollback defaults? — p. 53
- 36. What if a transactional method swallows an exception? — p. 53
- 37. How do Future failures reach callers? — p. 53
- 38. What should you do with InterruptedException? — p. 53
- 39. Does throwing an exception undo external API calls? — p. 53
- 40. When should a failure be retried? — p. 53

</details>

[Back to book catalog](#book-catalog)


---

<a name="book-08"></a>
## 08. Java 8 and Later Features

**PDF:** [Java_8_and_Later_Features_Expanded_Study_Book.pdf](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · **Pages:** 91 · **Chapters/lessons:** 18

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Chapter 01 | [Lambda expressions](#book-08-chapter-01) | 3–7 |
| Chapter 02 | [Functional interfaces](#book-08-chapter-02) | 8–10 |
| Chapter 03 | [Predicate, Function, Consumer and Supplier](#book-08-chapter-03) | 11–15 |
| Chapter 04 | [Method references](#book-08-chapter-04) | 16–19 |
| Chapter 05 | [Stream API and pipeline internals](#book-08-chapter-05) | 20–24 |
| Chapter 06 | [Stream transformations and matching](#book-08-chapter-06) | 25–29 |
| Chapter 07 | [Reduction and numeric streams](#book-08-chapter-07) | 30–34 |
| Chapter 08 | [Collectors and grouping in depth](#book-08-chapter-08) | 35–41 |
| Chapter 09 | [Sorting, iteration and parallel streams](#book-08-chapter-09) | 42–45 |
| Chapter 10 | [Optional and absence handling](#book-08-chapter-10) | 46–50 |
| Chapter 11 | [Modern interface methods](#book-08-chapter-11) | 51–54 |
| Chapter 12 | [Date and Time API (java.time)](#book-08-chapter-12) | 55–59 |
| Chapter 13 | [Collection factories and local var](#book-08-chapter-13) | 60–63 |
| Chapter 14 | [Module System and JShell](#book-08-chapter-14) | 64–67 |
| Chapter 15 | [Records: concise data carriers](#book-08-chapter-15) | 68–72 |
| Chapter 16 | [Switch expressions and text blocks](#book-08-chapter-16) | 73–76 |
| Chapter 17 | [Sealed classes and modern pattern matching](#book-08-chapter-17) | 77–80 |
| Chapter 18 | [Practical backend exercise and interview revision](#book-08-chapter-18) | 81–91 |

<a name="book-08-chapter-01"></a>
### Chapter 01 — Lambda expressions

**PDF pages:** pp. 3–7 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Java 8 • Behavior as data • Target typing • Captured variables • JVM implementation

**Detailed topics and study sections**

- 1. Why were lambdas introduced? — p. 3
- 2. Syntax and forms — p. 4
- 3. Target typing and inference — p. 4
- 4. Capturing variables and effectively final — p. 5
- 5. Lambda versus anonymous class — p. 6
- 6. How lambdas work internally — p. 6
- Interview questions and answers — p. 7
- Notebook notes — p. 7

**Named Java examples** (code is inside the PDF):

- `LambdaBasics.java` — p. 4
- `TargetTyping.java` — p. 5
- `CaptureDemo.java` — p. 5
- `ThisBinding.java` — p. 6

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Syntax: (parameters) -&gt; expression or block. — p. 7
- A target functional interface is required; bare var with lambda has no target type. — p. 7
- Captured local variables must be final/effectively final; referenced objects can be mutable. — p. 7
- Know invokedynamic and LambdaMetafactory conceptually; skip internal linkage details. — p. 7

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- What is a lambda expression? — p. 7
- Why must captured locals be effectively final? — p. 7
- Does a lambda create a thread? — p. 7
- What is the difference between lambda this and anonymous-class this? — p. 7

</details>

<a name="book-08-chapter-02"></a>
### Chapter 02 — Functional interfaces

**PDF pages:** pp. 8–10 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** SAM contract • @FunctionalInterface • Custom interfaces • Checked exceptions

**Detailed topics and study sections**

- 1. What makes an interface functional? — p. 8
- 2. Built-in versus custom interfaces — p. 9
- 3. Checked exceptions in lambdas — p. 9
- 4. Interface-based behavior injection — p. 10
- Interview questions and answers — p. 10
- Notebook notes — p. 10

**Named Java examples** (code is inside the PDF):

- `CustomValidator.java` — p. 8
- `CheckedLambda.java` — p. 9
- `ValidationPolicy.java` — p. 10

<details>
<summary>Concept checklist — notebook revision notes</summary>

- SAM = single abstract method contract. — p. 10
- Functional interfaces can inherit compatible abstract declarations. — p. 10
- Checked-exception compatibility follows the target type. — p. 10
- Use custom interfaces for meaningful domain contracts, not needless duplication. — p. 10

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Can a functional interface contain multiple methods? — p. 10
- Is @FunctionalInterface mandatory? — p. 10
- Can a lambda throw checked exceptions? — p. 10
- Why prefer standard functional interfaces? — p. 10

</details>

<a name="book-08-chapter-03"></a>
### Chapter 03 — Predicate, Function, Consumer and Supplier

**PDF pages:** pp. 11–15 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** java.util.function • Composition • Bi-functions • Primitive specialization

**Detailed topics and study sections**

- 1. Four essential building blocks — p. 11
- 2. Predicate: express and combine conditions — p. 11
- 3. Function: transform and compose — p. 12
- 4. Consumer: perform an action — p. 13
- 5. Supplier: delay value construction — p. 13
- 6. Variants and primitive specialization — p. 14
- 7. Choosing the interface in backend code — p. 14
- Interview questions and answers — p. 15
- Notebook notes — p. 15

**Named Java examples** (code is inside the PDF):

- `Predicates.java` — p. 11
- `PredicateShortCircuit.java` — p. 12
- `FunctionComposition.java` — p. 12
- `Consumers.java` — p. 13
- `Suppliers.java` — p. 13
- `FunctionalVariants.java` — p. 14

<details>
<summary>Concept checklist — notebook revision notes</summary>

- test / apply / accept / get are the essential method names. — p. 15
- Predicate.and/or short-circuit; negate reverses the result. — p. 15
- Function composition order matters. — p. 15
- Consumers are side-effecting actions; suppliers defer construction. — p. 15
- Bi variants accept two inputs; primitive variants can avoid boxing. — p. 15

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Predicate vs Function? — p. 15
- compose vs andThen? — p. 15
- Does Supplier.get always return the same object? — p. 15
- Why use primitive functional interfaces? — p. 15

</details>

<a name="book-08-chapter-04"></a>
### Chapter 04 — Method references

**PDF pages:** pp. 16–19 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Static • Bound instance • Unbound instance • Constructor references • Overload resolution

**Detailed topics and study sections**

- 1. What is a method reference? — p. 16
- 2. Static and bound instance references — p. 16
- 3. Unbound instance references — p. 17
- 4. Constructors and array references — p. 18
- 5. Subtle difference: null bound receiver — p. 18
- 6. Practical mapping style — p. 19
- Interview questions and answers — p. 19
- Notebook notes — p. 19

**Named Java examples** (code is inside the PDF):

- `StaticBoundRefs.java` — p. 16
- `UnboundRefs.java` — p. 17
- `ConstructorRefs.java` — p. 18
- `BoundNull.java` — p. 18

<details>
<summary>Concept checklist — notebook revision notes</summary>

- :: supplies behavior; it does not normally invoke it immediately. — p. 19
- Bound receiver: object::method; unbound receiver: Type::method. — p. 19
- Target typing determines overload and argument mapping. — p. 19
- Prefer the clearest form, not necessarily the shortest. — p. 19

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- What are the four main forms? — p. 19
- What does String::length mean? — p. 19
- Is a method reference executed immediately? — p. 19
- Can method references resolve overloaded methods? — p. 19

</details>

<a name="book-08-chapter-05"></a>
### Chapter 05 — Stream API and pipeline internals

**PDF pages:** pp. 20–24 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Source • Intermediate operations • Terminal operations • Laziness • Single-use streams

**Detailed topics and study sections**

- 1. Why streams? — p. 20
- 2. Creating streams — p. 21
- 3. Intermediate versus terminal operations — p. 21
- 4. Essential implementation: Spliterator and sinks — p. 22
- 5. Stream consumption and resource management — p. 23
- 6. Non-interference and statelessness — p. 23
- Interview questions and answers — p. 24
- Notebook notes — p. 24

**Named Java examples** (code is inside the PDF):

- `StreamSources.java` — p. 21
- `LazyStream.java` — p. 22
- `SingleUseStream.java` — p. 23
- `FileStream.java` — p. 23

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Source -&gt; intermediate stages -&gt; terminal operation. — p. 24
- Intermediate operations are lazy; terminal operations trigger evaluation. — p. 24
- Short-circuiting may stop traversal early. — p. 24
- Streams are single-use. Close I/O-backed streams. — p. 24
- Avoid source mutation and side effects in intermediate operations. — p. 24

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Collection vs Stream? — p. 24
- When are intermediate operations executed? — p. 24
- Why can a stream not be reused? — p. 24
- What is Spliterator? — p. 24
- Do streams always allocate intermediate lists? — p. 24

</details>

<a name="book-08-chapter-06"></a>
### Chapter 06 — Stream transformations and matching

**PDF pages:** pp. 25–29 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** filter • map • flatMap • distinct • skip • limit • find and match operations

**Detailed topics and study sections**

- 1. filter: select existing elements — p. 25
- 2. map: one element to one result — p. 25
- 3. flatMap: one element to zero or more results — p. 26
- 4. Distinct, limit and skip — p. 27
- 5. Java 9: takeWhile, dropWhile and ofNullable — p. 28
- 6. Finding and matching — p. 28
- 7. Order of pipeline operations — p. 29
- Interview questions and answers — p. 29
- Notebook notes — p. 29

**Named Java examples** (code is inside the PDF):

- `FilterApplicants.java` — p. 25
- `MapTransform.java` — p. 26
- `FlatMapDocuments.java` — p. 27
- `DistinctAndPage.java` — p. 27
- `PrefixOperations.java` — p. 28
- `FindAndMatch.java` — p. 28

<details>
<summary>Concept checklist — notebook revision notes</summary>

- filter takes Predicate; map takes Function; flatMap takes a Function returning a stream. — p. 29
- distinct and sorted are stateful; limit and find/match can short-circuit. — p. 29
- Pipeline stage ordering changes results. — p. 29
- Do database-scale filtering and pagination in the database when appropriate. — p. 29

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- map vs flatMap? — p. 29
- Does filter remove elements from the source? — p. 29
- What is the difference between filter and takeWhile? — p. 29
- Why does allMatch return true for an empty stream? — p. 29

</details>

<a name="book-08-chapter-07"></a>
### Chapter 07 — Reduction and numeric streams

**PDF pages:** pp. 30–34 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** reduce • Identity • Associativity • Accumulator and combiner • Primitive streams

**Detailed topics and study sections**

- 1. What is reduction? — p. 30
- 2. reduce overloads — p. 31
- 3. Associativity, not just commutativity — p. 31
- 4. Three-argument reduction — p. 32
- 5. Primitive streams and numeric summary — p. 32
- 6. Financial calculations: BigDecimal — p. 33
- 7. reduce versus collect — p. 33
- Interview questions and answers — p. 34
- Notebook notes — p. 34

**Named Java examples** (code is inside the PDF):

- `Reductions.java` — p. 31
- `NonAssociative.java` — p. 31
- `ThreeArgReduce.java` — p. 32
- `PrimitiveStatistics.java` — p. 33
- `MoneyReduction.java` — p. 33

<details>
<summary>Concept checklist — notebook revision notes</summary>

- reduce combines values; collect builds containers. — p. 34
- Identity must be neutral and operation associative. — p. 34
- Do not assume a sequential grouping in parallel reduction. — p. 34
- Use primitive streams for primitive statistics; use BigDecimal where exact decimal money arithmetic is required. — p. 34

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What is the identity in reduce? — p. 34
- Why does reduce require associativity? — p. 34
- What is the role of the third argument? — p. 34
- Why prefer mapToInt().sum()? — p. 34
- Why not mutate a reduce identity? — p. 34

</details>

<a name="book-08-chapter-08"></a>
### Chapter 08 — Collectors and grouping in depth

**PDF pages:** pp. 35–41 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** toList • toSet • toMap • groupingBy • partitioningBy • downstream collectors

**Detailed topics and study sections**

- 1. How collect works — p. 35
- 2. List and set collectors — p. 36
- 3. toMap and duplicate keys — p. 37
- 4. groupingBy: one-to-many classification — p. 37
- 5. Downstream collectors — p. 39
- 6. partitioningBy: exactly two categories — p. 40
- 7. Write a collector using three functions — p. 40
- 8. Interview-oriented selection — p. 41
- Interview questions and answers — p. 41
- Notebook notes — p. 41

**Named Java examples** (code is inside the PDF):

- `CollectLists.java` — p. 36
- `StreamListContract.java` — p. 36
- `ToMapDuplicates.java` — p. 37
- `GroupApplications.java` — p. 38
- `GroupStatistics.java` — p. 39
- `PartitionAndJoin.java` — p. 40
- `MutableReduction.java` — p. 40

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Collector = supplier + accumulator + combiner + finisher + characteristics. — p. 41
- Use toMap for unique mappings; groupingBy for repeated classifications. — p. 41
- Define duplicate handling and map ordering explicitly. — p. 41
- Downstream collectors avoid unnecessary intermediate lists. — p. 41
- Never assume a collector result is mutable or thread-safe unless the contract says so. — p. 41

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Why does toMap throw for duplicate keys? — p. 41
- groupingBy vs partitioningBy? — p. 41
- toList collector vs Stream.toList? — p. 41
- Can a parallel collect safely use ArrayList? — p. 41
- What is a downstream collector? — p. 41

</details>

<a name="book-08-chapter-09"></a>
### Chapter 09 — Sorting, iteration and parallel streams

**PDF pages:** pp. 42–45 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Comparator chains • forEach vs forEachOrdered • peek • Work stealing and side effects

**Detailed topics and study sections**

- 1. Sorting streams — p. 42
- 2. forEach vs forEachOrdered — p. 43
- 3. peek is not a guaranteed business action — p. 43
- 4. Parallel streams and essential internals — p. 44
- 5. Shared mutable state: a classic bug — p. 45
- 6. Backend decision: parallel streams or another mechanism? — p. 45
- Interview questions and answers — p. 45
- Notebook notes — p. 45

**Named Java examples** (code is inside the PDF):

- `SortApplicants.java` — p. 42
- `NullSorting.java` — p. 42
- `OrderedIteration.java` — p. 43
- `PeekElision.java` — p. 43
- `ParallelSafe.java` — p. 44

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use Comparator.comparingInt and thenComparing instead of subtraction. — p. 45
- Prefer collect for constructing results; forEach for intentional actions. — p. 45
- Do not depend on peek side effects. — p. 45
- Parallel streams use splitting and fork/join; avoid shared mutable state and blocking I/O by default. — p. 45

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Does sorted mutate the original list? — p. 45
- What is stable sorting? — p. 45
- forEach vs forEachOrdered? — p. 45
- Why can peek print nothing? — p. 45
- Are parallel streams always faster? — p. 45

</details>

<a name="book-08-chapter-10"></a>
### Chapter 10 — Optional and absence handling

**PDF pages:** pp. 46–50 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** of / ofNullable / empty • map and flatMap • Lazy fallbacks • Repository results

**Detailed topics and study sections**

- 1. Why Optional? — p. 46
- 2. Creating Optional values — p. 46
- 3. orElse versus orElseGet: important interview question — p. 47
- 4. Transforming Optional with map, filter and flatMap — p. 48
- 5. Handling presence and absence — p. 49
- 6. Practical Spring Data usage — p. 49
- 7. Optional best practices — p. 50
- Interview questions and answers — p. 50
- Notebook notes — p. 50

**Named Java examples** (code is inside the PDF):

- `OptionalCreation.java` — p. 47
- `OptionalFallback.java` — p. 47
- `OptionalTransform.java` — p. 48
- `OptionalAlternatives.java` — p. 49

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Optional contains a non-null value or is empty. — p. 50
- Avoid unsafe get; use a meaningful fallback or domain exception. — p. 50
- Use lazy suppliers for expensive fallbacks. — p. 50
- Optional.map handles null result as empty; flatMap requires a non-null Optional result. — p. 50
- Return empty collections for no rows; distinguish absence from system failure. — p. 50

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- of vs ofNullable? — p. 50
- orElse vs orElseGet? — p. 50
- map vs flatMap in Optional? — p. 50
- Why not return null from an Optional-returning method? — p. 50
- Does Optional replace all exceptions? — p. 50

</details>

<a name="book-08-chapter-11"></a>
### Chapter 11 — Modern interface methods

**PDF pages:** pp. 51–54 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Java 8 default and static methods • Java 9 private methods • Conflict resolution

**Detailed topics and study sections**

- 1. Why default methods were introduced — p. 51
- 2. Resolving multiple inherited default methods — p. 51
- 3. Static interface methods — p. 52
- 4. Java 9: private interface methods — p. 53
- 5. Interface versus abstract class — p. 53
- Interview questions and answers — p. 54
- Notebook notes — p. 54

**Named Java examples** (code is inside the PDF):

- `DefaultInterface.java` — p. 51
- `DefaultConflict.java` — p. 52
- `InterfaceStatic.java` — p. 52
- `PrivateInterface.java` — p. 53

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Java 8: default and static interface methods. — p. 54
- Java 9: private instance and static interface helpers. — p. 54
- Class method wins; more specific interface wins; unrelated conflict requires override. — p. 54
- Default methods cannot provide instance fields or constructors. — p. 54

</details>

<details>
<summary>Indexed interview questions (4) — answers in PDF</summary>

- Can a functional interface have a default method? — p. 54
- How are unrelated conflicting defaults resolved? — p. 54
- Are static interface methods inherited by implementations? — p. 54
- Why did Java 9 introduce private interface methods? — p. 54

</details>

<a name="book-08-chapter-12"></a>
### Chapter 12 — Date and Time API (java.time)

**PDF pages:** pp. 55–59 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Java 8 • Instant • LocalDate / LocalDateTime • ZonedDateTime • Duration / Period • Clock

**Detailed topics and study sections**

- 1. Why java.time? — p. 55
- 2. Creating and manipulating local dates — p. 55
- 3. From local time to global time — p. 56
- 4. Duration versus Period and daylight saving — p. 57
- 5. Formatting and parsing — p. 57
- 6. Comparing and measuring time — p. 58
- 7. Inject Clock for testable backend logic — p. 58
- 8. Interoperability and persistence — p. 59
- Interview questions and answers — p. 59
- Notebook notes — p. 59

**Named Java examples** (code is inside the PDF):

- `LocalDateDemo.java` — p. 55
- `ZoneConversion.java` — p. 56
- `DaylightSavings.java` — p. 57
- `DateFormatting.java` — p. 57
- `TimeComparison.java` — p. 58
- `ClockDemo.java` — p. 58
- `LegacyTime.java` — p. 59

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use LocalDate for dates and Instant for event timestamps. — p. 59
- ZoneId carries rules; offset is a specific UTC difference. — p. 59
- java.time values are immutable; arithmetic returns new values. — p. 59
- Use strict parsing for validation and explicit zones for conversions. — p. 59
- Calendar arithmetic differs from elapsed time across daylight-saving transitions. — p. 59

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- LocalDateTime vs Instant? — p. 59
- Duration vs Period? — p. 59
- Is DateTimeFormatter thread-safe? — p. 59
- Why inject Clock? — p. 59
- Why avoid YYYY for calendar dates? — p. 59

</details>

<a name="book-08-chapter-13"></a>
### Chapter 13 — Collection factories and local var

**PDF pages:** pp. 60–63 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Java 9 factory methods • Java 10 copyOf and var • Unmodifiable versus immutable

**Detailed topics and study sections**

- 1. Before and after Java 9 collection factories — p. 60
- 2. Views, copies and shallow immutability — p. 61
- 3. var: local variable type inference (Java 10) — p. 61
- 4. Important var pitfalls — p. 62
- Interview questions and answers — p. 63
- Notebook notes — p. 63

**Named Java examples** (code is inside the PDF):

- `FactoryContracts.java` — p. 60
- `ReadOnlyViews.java` — p. 61
- `VarInference.java` — p. 62
- `VarGeneric.java` — p. 62

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Java 9: List.of, Set.of, Map.of, Map.ofEntries. — p. 63
- Java 10: copyOf and local variable type inference. — p. 63
- Set/Map factory order is unspecified; factories reject null. — p. 63
- Unmodifiable does not mean deeply immutable. — p. 63
- var needs a usable initializer; it can obscure generic inference. — p. 63

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- List.of vs Arrays.asList? — p. 63
- Can Map.of contain duplicate keys? — p. 63
- Does List.copyOf deep-copy its elements? — p. 63
- Is var dynamic typing? — p. 63
- Can var declare a lambda directly? — p. 63

</details>

<a name="book-08-chapter-14"></a>
### Chapter 14 — Module System and JShell

**PDF pages:** pp. 64–67 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Java 9 • JPMS • module-info.java • exports, requires and opens • Interactive experimentation

**Detailed topics and study sections**

- 1. Why Java modules? — p. 64
- 2. Module descriptor — p. 64
- 3. Minimal multi-module example — p. 65
- 4. Classpath versus module path — p. 66
- 5. JShell: REPL for Java — p. 66
- Interview questions and answers — p. 67
- Notebook notes — p. 67

<details>
<summary>Concept checklist — notebook revision notes</summary>

- module-info.java declares a module. — p. 67
- requires = readability; exports = normal public API access; opens = reflective access. — p. 67
- Classpath and module path serve different models. — p. 67
- Know JPMS conceptually; advanced migration is optional. — p. 67
- JShell is useful for trying snippets quickly. — p. 67

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What problem does JPMS solve? — p. 67
- exports vs opens? — p. 67
- Are packages and modules the same? — p. 67
- Must every Spring Boot project use JPMS? — p. 67
- What is JShell? — p. 67

</details>

<a name="book-08-chapter-15"></a>
### Chapter 15 — Records: concise data carriers

**PDF pages:** pp. 68–72 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Java 16 • Canonical and compact constructors • Generated members • Shallow immutability

**Detailed topics and study sections**

- 1. Why records? — p. 68
- 2. Validation using compact constructors — p. 69
- 3. Records are only shallowly immutable — p. 70
- 4. What can records declare? — p. 70
- 5. Backend use: DTOs and projections — p. 71
- 6. Record versus class versus Lombok — p. 71
- Interview questions and answers — p. 72
- Notebook notes — p. 72

**Named Java examples** (code is inside the PDF):

- `RecordBasics.java` — p. 68
- `RecordValidation.java` — p. 69
- `RecordMutability.java` — p. 70
- `RecordBehavior.java` — p. 71

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Finalized in Java 16. — p. 72
- Generated component accessors, constructor, equals, hashCode and toString. — p. 72
- Use compact constructors to validate and normalize. — p. 72
- Defensive copies are required for mutable component data. — p. 72
- Excellent DTO choice; not a universal replacement for ordinary classes. — p. 72

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Are records immutable? — p. 72
- Can a record extend another class? — p. 72
- What is a compact constructor? — p. 72
- Are records suitable for JPA entities? — p. 72
- Do records compare by reference? — p. 72

</details>

<a name="book-08-chapter-16"></a>
### Chapter 16 — Switch expressions and text blocks

**PDF pages:** pp. 73–76 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Java 14 switch expressions • yield • Arrow labels • Java 15 multiline strings

**Detailed topics and study sections**

- 1. Traditional switch statement — p. 73
- 2. Switch expressions (finalized Java 14) — p. 73
- 3. Multi-statement branches and yield — p. 74
- 4. Common switch pitfalls — p. 74
- 5. Text blocks (finalized Java 15) — p. 74
- 6. Safe backend use — p. 75
- Interview questions and answers — p. 76
- Notebook notes — p. 76

**Named Java examples** (code is inside the PDF):

- `SwitchExpression.java` — p. 73
- `SwitchYield.java` — p. 74
- `TextBlockDemo.java` — p. 75
- `TextBlockWhitespace.java` — p. 75

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Switch expressions finalized in Java 14; use arrows and yield for value-producing branches. — p. 76
- Switch expressions must be exhaustive. — p. 76
- Text blocks finalized in Java 15; they normalize line endings and strip incidental indentation. — p. 76
- Text blocks are not templates or automatic escaping. — p. 76

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What is a switch expression? — p. 76
- What is yield used for? — p. 76
- Do arrow cases fall through? — p. 76
- Are text blocks a different string type? — p. 76
- Can text blocks prevent injection? — p. 76

</details>

<a name="book-08-chapter-17"></a>
### Chapter 17 — Sealed classes and modern pattern matching

**PDF pages:** pp. 77–80 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Java 17 sealed hierarchies • permits • final / sealed / non-sealed • Java 21 pattern switch

**Detailed topics and study sections**

- 1. Why sealed classes? — p. 77
- 2. final, sealed and non-sealed — p. 77
- 3. Pattern matching for instanceof (Java 16) — p. 78
- 4. Java 21: pattern matching for switch — p. 79
- 5. Guards and record patterns (Java 21) — p. 79
- 6. Design tradeoffs — p. 80
- Interview questions and answers — p. 80
- Notebook notes — p. 80

**Named Java examples** (code is inside the PDF):

- `SealedPolicies.java` — p. 78
- `InstanceofPattern.java` — p. 78
- `DecisionSwitch.java` — p. 79
- `ModernPatterns.java` — p. 79

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Sealed classes finalized in Java 17; permits restricts direct subtypes. — p. 80
- Named-module permitted subtypes share a module; unnamed-module subtypes share a package. — p. 80
- Java 16 instanceof patterns eliminate redundant casts. — p. 80
- Java 21 pattern switch and record patterns support type-based exhaustive dispatch. — p. 80
- Use sealing for closed domains, not for deliberately open extension points. — p. 80

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What is a sealed class? — p. 80
- Which modifiers can a direct permitted subclass use? — p. 80
- Can a sealed hierarchy have further unrestricted subclasses? — p. 80
- When was pattern matching for switch finalized? — p. 80
- How does sealing help switch expressions? — p. 80

</details>

<a name="book-08-chapter-18"></a>
### Chapter 18 — Practical backend exercise and interview revision

**PDF pages:** pp. 81–91 · [Open book](Java_8_and_Later_Features_Expanded_Study_Book.pdf) · [Back to chapter table](#book-08)

**Core concepts:** Integrated application reporting • Version matrix • Output prediction • Interview answers • Mastery checklist

**Detailed topics and study sections**

- 1. Integrated coding exercise: application reporting — p. 81
- 2. Walk through the solution — p. 83
- 3. Suggested unit test cases — p. 84
- 4. Java version matrix — p. 84
- 5. Output prediction and compilation exercises — p. 85
  - 01. Lambda target type — p. 85
  - 02. Captured local — p. 85
  - 03. Function composition — p. 85
  - 04. Lazy pipeline — p. 85
  - 05. Stage order — p. 85
  - 06. flatMap — p. 85
  - 07. Short circuit — p. 85
  - 08. Reduction identity — p. 85
  - 09. Duplicate keys — p. 85
  - 10. Collectors vs immutable lists — p. 86
  - 11. Optional eager fallback — p. 86
  - 12. Optional map null — p. 86
  - 13. Interface defaults — p. 86
  - 14. Date arithmetic — p. 86
  - 15. Local inference — p. 86
  - 16. Collection factories — p. 86
  - 17. Record shallow immutability — p. 86
  - 18. Arrow switch — p. 86
  - 19. Sealed hierarchy — p. 86
  - 20. Modern pattern guard — p. 87
- 6. Frequently asked interview questions — p. 87
- 7. Final cheat sheet — p. 89
- 8. Mastery checklist and study boundaries — p. 90
- 9. Primary reference links — p. 90

**Named Java examples** (code is inside the PDF):

- `ApplicationReport.java` — p. 82

<details>
<summary>Indexed interview questions (60) — answers in PDF</summary>

- 01. What problem do lambdas solve? — p. 87
- 02. What is a functional interface? — p. 87
- 03. What does effectively final mean? — p. 87
- 04. Do lambdas have their own this? — p. 87
- 05. How does javac generally translate lambdas? — p. 87
- 06. Predicate vs Function vs Consumer vs Supplier? — p. 87
- 07. What is Predicate.and? — p. 87
- 08. Function.compose vs andThen? — p. 87
- 09. What is a method reference? — p. 87
- 10. What is the unbound receiver in String::length? — p. 87
- 11. Stream vs Collection? — p. 87
- 12. What is lazy evaluation? — p. 87
- 13. Intermediate vs terminal operations? — p. 87
- 14. Can a stream be reused? — p. 87
- 15. What are stateless vs stateful stream operations? — p. 87
- 16. map vs flatMap? — p. 87
- 17. What does filter do? — p. 87
- 18. findFirst vs findAny? — p. 87
- 19. anyMatch vs allMatch on empty streams? — p. 87
- 20. Why is peek unsuitable for essential side effects? — p. 87
- 21. What is reduce? — p. 87
- 22. Why must the identity be neutral? — p. 87
- 23. Why does subtraction not suit parallel reduce? — p. 88
- 24. What does the combiner do? — p. 88
- 25. reduce vs collect? — p. 88
- 26. Why use primitive streams? — p. 88
- 27. How do you collect duplicates into a map? — p. 88
- 28. groupingBy vs partitioningBy? — p. 88
- 29. What is a downstream collector? — p. 88
- 30. Collectors.toList vs Stream.toList? — p. 88
- 31. How do you sort by score descending and ID ascending? — p. 88
- 32. forEach vs forEachOrdered? — p. 88
- 33. Are parallel streams always faster? — p. 88
- 34. Why avoid blocking I/O in common-pool streams? — p. 88
- 35. What is Optional? — p. 88
- 36. Optional.of vs ofNullable? — p. 88
- 37. orElse vs orElseGet? — p. 88
- 38. Optional.map vs flatMap? — p. 88
- 39. What problem do default interface methods solve? — p. 88
- 40. How are default conflicts resolved? — p. 88
- 41. Can implementing classes inherit static interface methods? — p. 88
- 42. Why private interface methods? — p. 88
- 43. Instant vs LocalDateTime? — p. 88
- 44. Duration vs Period? — p. 88
- 45. Why inject Clock? — p. 88
- 46. List.of vs Arrays.asList? — p. 88
- 47. Does copyOf deep-copy elements? — p. 88
- 48. What is var? — p. 88
- 49. What does JPMS add? — p. 88
- 50. exports vs opens? — p. 88
- 51. What is JShell? — p. 88
- 52. What are records? — p. 88
- 53. Are records deeply immutable? — p. 88
- 54. What is a compact record constructor? — p. 88
- 55. What is a switch expression? — p. 88
- 56. What is yield? — p. 89
- 57. Are text blocks interpolated? — p. 89
- 58. What is a sealed hierarchy? — p. 89
- 59. What does non-sealed mean? — p. 89
- 60. What Java 21 feature pairs well with sealed types? — p. 89

</details>

[Back to book catalog](#book-catalog)


---

<a name="book-09"></a>
## 09. Java I/O and Serialization

**PDF:** [Java_IO_and_Serialization_Expanded_Study_Book.pdf](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · **Pages:** 61 · **Chapters/lessons:** 11

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Chapter 01 | [File handling and the I/O mental model](#book-09-chapter-01) | 3–6 |
| Chapter 02 | [Byte streams vs character streams](#book-09-chapter-02) | 7–10 |
| Chapter 03 | [FileInputStream and FileOutputStream](#book-09-chapter-03) | 11–14 |
| Chapter 04 | [FileReader, FileWriter and character encoding](#book-09-chapter-04) | 15–18 |
| Chapter 05 | [BufferedReader, BufferedWriter and buffering](#book-09-chapter-05) | 19–23 |
| Chapter 06 | [Serialization and the Serializable interface](#book-09-chapter-06) | 24–28 |
| Chapter 07 | [Deserialization, compatibility and security](#book-09-chapter-07) | 29–35 |
| Chapter 08 | [The transient keyword](#book-09-chapter-08) | 36–40 |
| Chapter 09 | [NIO basics: Path and filesystem navigation](#book-09-chapter-09) | 41–45 |
| Chapter 10 | [Files: modern file I/O and filesystem operations](#book-09-chapter-10) | 46–52 |
| Chapter 11 | [Backend I/O patterns and practical interview revision](#book-09-chapter-11) | 53–61 |

<a name="book-09-chapter-01"></a>
### Chapter 01 — File handling and the I/O mental model

**PDF pages:** pp. 3–6 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** File systems • File metadata • Relative and absolute paths • Resource ownership

**Detailed topics and study sections**

- 1. Why does a Java application need I/O? — p. 3
- 2. File vs stream: an important distinction — p. 3
- 3. Relative and absolute paths — p. 4
- 4. What happens when we open a file? — p. 5
- 5. Resource lifecycle and failures — p. 5
- 6. Practical backend decision — p. 5
- Interview questions and answers — p. 6
- Notebook notes — p. 6

**Named Java examples** (code is inside the PDF):

- `FileMetadata.java` — p. 4

<details>
<summary>Concept checklist — notebook revision notes</summary>

- I/O = data movement across the program boundary. — p. 6
- File is pathname metadata, not an open stream. — p. 6
- Use try-with-resources for owned streams. — p. 6
- Relative paths depend on the execution environment. — p. 6
- Handle actual filesystem exceptions rather than assuming pre-checks guarantee success. — p. 6

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Does new File("a.txt") create a file? — p. 6
- File vs FileInputStream? — p. 6
- Why not rely on garbage collection for file cleanup? — p. 6
- Can exists() guarantee a subsequent read? — p. 6
- Why use Path instead of File in new code? — p. 6

</details>

<a name="book-09-chapter-02"></a>
### Chapter 02 — Byte streams vs character streams

**PDF pages:** pp. 7–10 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** InputStream • OutputStream • Reader • Writer • EOF and partial reads

**Detailed topics and study sections**

- 1. The two stream families — p. 7
- 2. Why does read() return int instead of byte? — p. 8
- 3. Reading chunks: why the returned count matters — p. 8
- 4. Core stream methods and contracts — p. 9
- 5. Blocking and memory use — p. 10
- Interview questions and answers — p. 10
- Notebook notes — p. 10

**Named Java examples** (code is inside the PDF):

- `ByteEof.java` — p. 8
- `PartialRead.java` — p. 8
- `StreamHelpers.java` — p. 10

<details>
<summary>Concept checklist — notebook revision notes</summary>

- java.io stream families are not Java 8 collection Streams. — p. 10
- Read until -1, and write only the valid range. — p. 10
- Text can require multiple bytes per character. — p. 10
- Use readAllBytes only for bounded inputs. — p. 10
- Blocking I/O does not imply busy waiting. — p. 10

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Byte stream vs character stream? — p. 10
- Why is read() an int? — p. 10
- Can read(buffer) return fewer bytes than requested? — p. 10
- Can available() be used to determine EOF? — p. 10
- Does transferTo close streams? — p. 10

</details>

<a name="book-09-chapter-03"></a>
### Chapter 03 — FileInputStream and FileOutputStream

**PDF pages:** pp. 11–14 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** Binary I/O • Copying • Append versus truncate • In-memory byte streams • Data streams

**Detailed topics and study sections**

- 1. FileInputStream — p. 11
- 2. FileOutputStream and file modes — p. 11
- 3. Copying a binary file correctly — p. 12
  - A shorter alternative — p. 13
- 4. ByteArrayInputStream and ByteArrayOutputStream — p. 13
- 5. DataInputStream and DataOutputStream — p. 13
- Interview questions and answers — p. 14
- Notebook notes — p. 14

**Named Java examples** (code is inside the PDF):

- `BinaryFileModes.java` — p. 11
- `BinaryCopy.java` — p. 12
- `MemoryBytes.java` — p. 13
- `DataFormat.java` — p. 14

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use byte streams for binary preservation. — p. 14
- FileOutputStream default mode truncates; append flag is explicit. — p. 14
- Respect resource ownership and valid byte counts. — p. 14
- Use Data streams when reading and writing a known primitive binary format. — p. 14
- transferTo and Files.copy simplify ordinary copying. — p. 14

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What happens when a FileOutputStream opens an existing file? — p. 14
- Why write(buffer, 0, n)? — p. 14
- When is ByteArrayOutputStream useful? — p. 14
- Data streams vs object streams? — p. 14
- What is the complexity of a buffered file copy? — p. 14

</details>

<a name="book-09-chapter-04"></a>
### Chapter 04 — FileReader, FileWriter and character encoding

**PDF pages:** pp. 15–18 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** Unicode • Charset • InputStreamReader • OutputStreamWriter • Encoding correctness

**Detailed topics and study sections**

- 1. Why character streams exist — p. 15
- 2. Understanding byte length and character length — p. 15
- 3. FileReader and FileWriter — p. 16
- 4. Bridging an arbitrary byte stream to a reader — p. 17
- 5. What if the bytes are not valid UTF-8? — p. 17
- 6. Append and line endings — p. 18
- Interview questions and answers — p. 18
- Notebook notes — p. 18

**Named Java examples** (code is inside the PDF):

- `Utf8Length.java` — p. 15
- `TextFileRoundTrip.java` — p. 16
- `EncodingBridge.java` — p. 17
- `StrictUtf8.java` — p. 18

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Reader/Writer are for text; byte streams are for exact bytes. — p. 18
- UTF-8 encoding and Java char values are different representations. — p. 18
- Use explicit StandardCharsets.UTF_8 for known UTF-8 data. — p. 18
- InputStreamReader and OutputStreamWriter bridge the two families. — p. 18
- Use a reporting decoder when malformed text must be rejected. — p. 18

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- FileReader vs FileInputStream? — p. 18
- InputStreamReader vs FileReader? — p. 18
- Why specify UTF-8 explicitly? — p. 18
- Is String.length() the byte count? — p. 18
- Can a reader read ahead? — p. 18

</details>

<a name="book-09-chapter-05"></a>
### Chapter 05 — BufferedReader, BufferedWriter and buffering

**PDF pages:** pp. 19–23 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** Decorator pattern • Buffer refill and drain • Lines • flush vs close • Performance

**Detailed topics and study sections**

- 1. Why do we need buffering? — p. 19
- 2. How input buffering works internally — p. 19
- 3. An experiment: count underlying read operations — p. 20
- 4. BufferedReader.readLine() — p. 20
- 5. BufferedWriter and flush() — p. 21
- 6. flush is not the same as durable storage — p. 22
- 7. Practical example: transform a report line by line — p. 22
- 8. mark/reset, lines and wrapper ownership — p. 23
- Interview questions and answers — p. 23
- Notebook notes — p. 23

**Named Java examples** (code is inside the PDF):

- `BufferReadCount.java` — p. 20
- `ReadLines.java` — p. 21
- `FlushDemo.java` — p. 21
- `BufferedReport.java` — p. 22
- `MarkReset.java` — p. 23

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Buffered streams wrap underlying streams using the decorator pattern. — p. 23
- Internal buffer is refilled/drained as needed. — p. 23
- readLine removes terminators; empty line is different from null. — p. 23
- flush delivers buffered data, not necessarily durable data. — p. 23
- Close the outermost owned wrapper using try-with-resources. — p. 23

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Why does buffering help? — p. 23
- What does readLine return at EOF? — p. 23
- Does flush close a stream? — p. 23
- Does flush guarantee physical disk durability? — p. 23
- BufferedReader vs Scanner? — p. 23
- What happens when a BufferedWriter closes? — p. 23

</details>

<a name="book-09-chapter-06"></a>
### Chapter 06 — Serialization and the Serializable interface

**PDF pages:** pp. 24–28 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** ObjectOutputStream • ObjectInputStream • Object state • Object graphs • Marker interfaces

**Detailed topics and study sections**

- 1. What is serialization? — p. 24
- 2. Serializable is a marker interface — p. 24
- 3. Complete example: write and read an object — p. 25
- 4. How ObjectOutputStream represents data — p. 25
- 5. Serialization follows the object graph — p. 26
- 6. Identity and cyclic references — p. 27
- Interview questions and answers — p. 28
- Notebook notes — p. 28

**Named Java examples** (code is inside the PDF):

- `ApplicantSerialization.java` — p. 25
- `SerializationHeader.java` — p. 26
- `NonSerializableField.java` — p. 27
- `GraphIdentity.java` — p. 27

<details>
<summary>Concept checklist — notebook revision notes</summary>

- ObjectOutputStream writes objects; ObjectInputStream reconstructs them. — p. 28
- Serializable is a marker interface and is inherited. — p. 28
- Default object serialization follows eligible object references. — p. 28
- Serialization is not encryption or a universal interchange format. — p. 28
- Use only trusted serialized input; security is covered next. — p. 28

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What is serialization? — p. 28
- Why is Serializable a marker interface? — p. 28
- Does implementing Serializable guarantee every instance can be written? — p. 28
- Does serialization save class methods or original memory addresses? — p. 28
- How are shared references represented? — p. 28

</details>

<a name="book-09-chapter-07"></a>
### Chapter 07 — Deserialization, compatibility and security

**PDF pages:** pp. 29–35 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** serialVersionUID • Constructors • Object handles • Custom hooks • Input filtering

**Detailed topics and study sections**

- 1. What happens during deserialization? — p. 29
- 2. serialVersionUID: version compatibility — p. 29
  - Worked example: version evolution — p. 30
- 3. Do constructors execute during deserialization? — p. 30
  - Special cases: records, enums and Externalizable — p. 31
- 4. Repeated writes and object stream caching — p. 31
- 5. Custom writeObject and readObject — p. 32
- 6. Native deserialization security — p. 33
- Interview questions and answers — p. 35
- Notebook notes — p. 35

**Named Java examples** (code is inside the PDF):

- `UidLookup.java` — p. 30
- `ConstructorRestore.java` — p. 31
- `RepeatedWrite.java` — p. 32
- `ValidatedRestore.java` — p. 33
- `FilteredRestore.java` — p. 34

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Declare serialVersionUID for intentionally serializable classes. — p. 35
- Compatibility is broader than UID equality; test schema changes. — p. 35
- Normal constructor invariants may not run on deserialization. — p. 35
- Repeated writes share stream handles until reset. — p. 35
- ObjectInputFilter restricts classes and graph limits; it is defense in depth. — p. 35
- Avoid native deserialization of untrusted payloads. — p. 35

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What is serialVersionUID? — p. 35
- What if it differs between writer and reader? — p. 35
- Do Serializable constructors run on readObject? — p. 35
- Why can repeated writeObject calls ignore later changes? — p. 35
- What is readObject customization used for? — p. 35
- Why is native deserialization risky? — p. 35

</details>

<a name="book-09-chapter-08"></a>
### Chapter 08 — The transient keyword

**PDF pages:** pp. 36–40 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** Default field exclusion • Static fields • Derived state • Security limitations

**Detailed topics and study sections**

- 1. Why transient exists — p. 36
- 2. What values do transient fields receive? — p. 36
- 3. Restoring derived state safely — p. 37
- 4. transient is not a security boundary — p. 38
- 5. transient vs volatile vs static vs final — p. 39
- Interview questions and answers — p. 40
- Notebook notes — p. 40

**Named Java examples** (code is inside the PDF):

- `TransientFields.java` — p. 37
- `DerivedState.java` — p. 38
- `ExplicitTransientWrite.java` — p. 39

<details>
<summary>Concept checklist — notebook revision notes</summary>

- transient affects default native serialization field selection. — p. 40
- Ordinary deserialization does not execute serializable-class field initializers. — p. 40
- static fields remain class-level state. — p. 40
- Reconstruct derived fields intentionally. — p. 40
- Do not use transient as your only way of protecting sensitive data. — p. 40

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- What is transient? — p. 40
- What is the default value of a transient String after ordinary deserialization? — p. 40
- Are static fields serialized? — p. 40
- Can transient fields ever be written? — p. 40
- Does transient provide thread safety or secrecy? — p. 40

</details>

<a name="book-09-chapter-09"></a>
### Chapter 09 — NIO basics: Path and filesystem navigation

**PDF pages:** pp. 41–45 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** java.nio.file • Path operations • Normalization • Symbolic links • Portability

**Detailed topics and study sections**

- 1. What is NIO? — p. 41
- 2. Path is a location representation — p. 41
- 3. resolve, relativize and normalize — p. 42
- 4. A path is not necessarily a safe child path — p. 43
- 5. File attributes and links — p. 43
- 6. Channels and buffers: working knowledge only — p. 44
- Interview questions and answers — p. 45
- Notebook notes — p. 45

**Named Java examples** (code is inside the PDF):

- `PathParts.java` — p. 41
- `PathOperations.java` — p. 42
- `LexicalContainment.java` — p. 43
- `FileAttributes.java` — p. 44
- `BufferState.java` — p. 44

<details>
<summary>Concept checklist — notebook revision notes</summary>

- NIO.2 introduced Path and Files in Java 7. — p. 45
- Path.of does not open a file. — p. 45
- resolve joins; relativize computes a relative path; normalize removes redundant names lexically. — p. 45
- toRealPath accesses the filesystem. — p. 45
- Lexical containment alone is not complete path security. — p. 45
- Know ByteBuffer position, limit and capacity at a basic level. — p. 45

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Is all NIO nonblocking? — p. 45
- Path vs Files? — p. 45
- Does normalize resolve symbolic links? — p. 45
- What is toRealPath? — p. 45
- What does ByteBuffer.flip do? — p. 45

</details>

<a name="book-09-chapter-10"></a>
### Chapter 10 — Files: modern file I/O and filesystem operations

**PDF pages:** pp. 46–52 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** Read/write APIs • Open options • Directory traversal • Atomic replacement • Large file handling

**Detailed topics and study sections**

- 1. Choose the operation according to input size — p. 46
- 2. Read and write text and bytes — p. 46
- 3. Stream processing with Files.lines — p. 47
- 4. Creating, copying, moving and deleting paths — p. 48
- 5. Directory traversal — p. 48
- 6. Safe replacement: prepare, then publish — p. 49
- 7. A bounded file-processing helper — p. 51
- Interview questions and answers — p. 52
- Notebook notes — p. 52

**Named Java examples** (code is inside the PDF):

- `FilesText.java` — p. 46
- `FilesLines.java` — p. 47
- `DirectoryTraversal.java` — p. 49
- `AtomicPublish.java` — p. 50
- `BoundedCopy.java` — p. 51

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Prefer Path and Files in modern file code. — p. 52
- Use whole-file methods only for bounded inputs. — p. 52
- Close streams from Files.lines, list and walk. — p. 52
- Choose explicit write options and handle errors. — p. 52
- Prepare temporary output before publishing important files. — p. 52
- Bound memory, bytes and runtime separately. — p. 52

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Files.readString vs Files.lines? — p. 52
- What is CREATE_NEW? — p. 52
- Files.list vs Files.walk? — p. 52
- What is ATOMIC_MOVE? — p. 52
- Why use a temporary file before replacement? — p. 52
- How do you limit input size safely? — p. 52

</details>

<a name="book-09-chapter-11"></a>
### Chapter 11 — Backend I/O patterns and practical interview revision

**PDF pages:** pp. 53–61 · [Open book](Java_IO_and_Serialization_Expanded_Study_Book.pdf) · [Back to chapter table](#book-09)

**Core concepts:** Spring Boot • Streaming uploads • Format selection • Coding exercises • Final cheat sheet

**Detailed topics and study sections**

- 1. Where these concepts appear in real backend work — p. 53
- 2. Java serialization versus JSON serialization — p. 53
- 3. Illustrative Spring Boot upload service — p. 54
- 4. Integrated practical exercise: mortgage application status report — p. 55
- 5. Must-practice coding problems — p. 57
- 6. Output prediction and debugging exercises — p. 57
  - Exercise 1. What is printed? — p. 57
  - Exercise 2. Find the copy bug. — p. 57
  - Exercise 3. Does a blank line stop the loop? — p. 57
  - Exercise 4. Predict the lengths. — p. 57
  - Exercise 5. What happens to the existing file? — p. 58
  - Exercise 6. Is this safe for a 5 GB upload? — p. 58
  - Exercise 7. What does the restored field contain? — p. 58
  - Exercise 8. Does this guarantee serialization succeeds? — p. 58
  - Exercise 9. Is the file closed automatically? — p. 58
  - Exercise 10. Does normalize prove the file exists? — p. 58
  - Exercise 11. Is this equivalent to encryption? — p. 58
  - Exercise 12. What if the serialized class changes UID? — p. 58
- 7. Final interview questions and answers — p. 58
- 8. Final revision cheat sheet — p. 60
- 9. Mastery checklist and recommended depth — p. 61
- 10. Primary reference links — p. 61

**Named Java examples** (code is inside the PDF):

- `MortgageReportExercise.java` — p. 56

<details>
<summary>Indexed interview questions (36) — answers in PDF</summary>

- 1. What is Java I/O? — p. 58
- 2. What are the four abstract base classes? — p. 58
- 3. Byte vs character streams? — p. 58
- 4. Why does read return int? — p. 58
- 5. What if read(byte[]) returns fewer bytes? — p. 59
- 6. Is available a file size method? — p. 59
- 7. What is File? — p. 59
- 8. How do you append to a file? — p. 59
- 9. Why use buffering? — p. 59
- 10. BufferedReader versus FileReader? — p. 59
- 11. EOF in readLine? — p. 59
- 12. What does flush do? — p. 59
- 13. Why specify a charset? — p. 59
- 14. What is InputStreamReader? — p. 59
- 15. What is try-with-resources? — p. 59
- 16. What is serialization? — p. 59
- 17. Is Serializable a marker interface? — p. 59
- 18. What is NotSerializableException? — p. 59
- 19. What is serialVersionUID? — p. 59
- 20. Are static fields serialized? — p. 59
- 21. What does transient mean? — p. 59
- 22. Are constructors called during deserialization? — p. 59
- 23. How are cycles serialized? — p. 59
- 24. Why call ObjectOutputStream.reset? — p. 59
- 25. Serializable versus Externalizable? — p. 59
- 26. Why avoid untrusted native deserialization? — p. 59
- 27. What are Path and Files? — p. 59
- 28. NIO always nonblocking? — p. 59
- 29. normalize vs toRealPath? — p. 59
- 30. When use Files.readAllBytes? — p. 59
- 31. Must Files.lines be closed? — p. 59
- 32. list vs walk? — p. 59
- 33. What does CREATE_NEW guarantee? — p. 60
- 34. How do you publish a complete file safely? — p. 60
- 35. Does a JSON DTO need Serializable? — p. 60
- 36. How should a service handle a large file upload? — p. 60

</details>

[Back to book catalog](#book-catalog)


---

<a name="book-10"></a>
## 10. Other Important Interview Topics

**PDF:** [Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · **Pages:** 70 · **Chapters/lessons:** 12

| Chapter / lesson | Topic | PDF pages |
|---|---|---:|
| Chapter 01 | [Object class methods and object identity](#book-10-chapter-01) | 3–7 |
| Chapter 02 | [Immutable classes and safe object design](#book-10-chapter-02) | 8–12 |
| Chapter 03 | [Shallow copy versus deep copy](#book-10-chapter-03) | 13–17 |
| Chapter 04 | [Nested, inner, local and anonymous classes](#book-10-chapter-04) | 18–22 |
| Chapter 05 | [Reflection API in depth](#book-10-chapter-05) | 23–29 |
| Chapter 06 | [Annotations and metadata-driven behavior](#book-10-chapter-06) | 30–35 |
| Chapter 07 | [JDBC fundamentals and database access](#book-10-chapter-07) | 36–41 |
| Chapter 08 | [JDBC transactions, pooling and backend patterns](#book-10-chapter-08) | 42–47 |
| Chapter 09 | [Memory leaks in Java](#book-10-chapter-09) | 48–53 |
| Chapter 10 | [StackOverflowError versus OutOfMemoryError](#book-10-chapter-10) | 54–57 |
| Chapter 11 | [Garbage collection best practices](#book-10-chapter-11) | 58–62 |
| Chapter 12 | [Practical exercises and final interview revision](#book-10-chapter-12) | 63–70 |

<a name="book-10-chapter-01"></a>
### Chapter 01 — Object class methods and object identity

**PDF pages:** pp. 3–7 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. Why Object is the root of the class hierarchy — p. 3
- 2. getClass(): declared type versus runtime type — p. 3
  - Class identity and class loaders — p. 4
- 3. clone() and the Cloneable contract — p. 4
- 4. wait(), notify() and notifyAll(): monitor recap — p. 5
  - Practical decision — p. 7
- Interview questions and answers — p. 7
- Notebook notes — p. 7

**Named Java examples** (code is inside the PDF):

- `RuntimeTypeDemo.java` — p. 4
- `ClassKindsDemo.java` — p. 4
- `ObjectCloneDemo.java` — p. 5
- `CloneFailureDemo.java` — p. 5
- `MonitorSignalDemo.java` — p. 6

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Object is the root class; getClass returns runtime type metadata. — p. 7
- Object.clone copies fields shallowly; arrays support clone directly. — p. 7
- Cloneable is not a public cloning API by itself. — p. 7
- wait/notify require ownership of the same monitor. — p. 7
- wait releases only the target monitor; notification is not immediate lock transfer. — p. 7
- Prefer explicit copy constructors and high-level concurrency utilities. — p. 7

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Why is getClass() final? — p. 7
- getClass() versus instanceof? — p. 7
- Why is Cloneable called a marker? — p. 7
- Does clone() invoke constructors? — p. 7
- Does notifyAll() immediately release the lock? — p. 7
- Why use while with wait()? — p. 7

</details>

<a name="book-10-chapter-02"></a>
### Chapter 02 — Immutable classes and safe object design

**PDF pages:** pp. 8–12 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. What does immutable mean? — p. 8
- 2. Rules for designing a genuinely immutable class — p. 8
- 3. Worked example: immutable mortgage application snapshot — p. 8
- 4. Unmodifiable views are not necessarily immutable — p. 10
- 5. Records: concise value objects, shallow immutability — p. 10
- 6. Why immutability matters for concurrency — p. 11
- 7. Real backend decisions and common pitfalls — p. 12
- Interview questions and answers — p. 12
- Notebook notes — p. 12

**Named Java examples** (code is inside the PDF):

- `FinalReferenceDemo.java` — p. 8
- `ImmutableSnapshotDemo.java` — p. 8
- `ViewVsSnapshotDemo.java` — p. 10
- `MutableElementDemo.java` — p. 10
- `RecordSnapshotDemo.java` — p. 11
- `ConfigSnapshotDemo.java` — p. 11

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Immutable = no observable state change after construction. — p. 12
- Use private final fields, validation and defensive copies. — p. 12
- Final references and records are not deep immutability guarantees. — p. 12
- Unmodifiable views can reflect backing changes. — p. 12
- Use immutable snapshots and proper publication for shared configuration. — p. 12

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Why is String immutable? — p. 12
- final vs immutable? — p. 12
- How do you return a mutable field safely? — p. 12
- List.copyOf vs unmodifiableList? — p. 12
- Are immutable objects thread-safe? — p. 12

</details>

<a name="book-10-chapter-03"></a>
### Chapter 03 — Shallow copy versus deep copy

**PDF pages:** pp. 13–17 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. Assignment is not copying an object — p. 13
- 2. Shallow copy: new outer object, same nested objects — p. 13
- 3. Deep copy: independent owned mutable state — p. 14
- 4. Arrays and collections — p. 15
- 5. Deep copying a graph: cycles and shared references — p. 16
- 6. Choosing a copying strategy — p. 17
  - Backend scenario: caching a mutable response — p. 17
- Interview questions and answers — p. 17
- Notebook notes — p. 17

**Named Java examples** (code is inside the PDF):

- `AliasDemo.java` — p. 13
- `ShallowCopyDemo.java` — p. 13
- `DeepCopyDemo.java` — p. 14
- `ArrayCopyDemo.java` — p. 15
- `ListCopyDemo.java` — p. 15
- `GraphCopyDemo.java` — p. 16

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Assignment copies reference values, not objects. — p. 17
- Shallow copy creates a new outer container; nested references remain shared. — p. 17
- Deep copy duplicates owned mutable components. — p. 17
- Arrays/collections are shallow by default. — p. 17
- Track identity for cyclic graphs; avoid copying services/resources. — p. 17

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Shallow copy vs deep copy? — p. 17
- Does new ArrayList&lt;&gt;(oldList) deep-copy elements? — p. 17
- How do you deep-copy cyclic graphs? — p. 17
- Should immutable objects be cloned? — p. 17
- Is clone always preferred? — p. 17

</details>

<a name="book-10-chapter-04"></a>
### Chapter 04 — Nested, inner, local and anonymous classes

**PDF pages:** pp. 18–22 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. Why define a class inside another class? — p. 18
- 2. Static nested classes — p. 18
- 3. Non-static member inner classes — p. 18
- 4. Local classes and effectively final capture — p. 19
- 5. Anonymous classes — p. 20
- 6. Anonymous class versus lambda — p. 20
- 7. Practical backend example: builder as a static nested class — p. 21
- Interview questions and answers — p. 22
- Notebook notes — p. 22

**Named Java examples** (code is inside the PDF):

- `StaticNestedDemo.java` — p. 18
- `MemberInnerDemo.java` — p. 19
- `LocalClassDemo.java` — p. 19
- `AnonymousClassDemo.java` — p. 20
- `ThisBindingDemo.java` — p. 20
- `BuilderDemo.java` — p. 21

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Use static nested helpers when no enclosing instance is needed. — p. 22
- Member inner instances use outer.new Inner(). — p. 22
- Local and anonymous classes can capture effectively final variables. — p. 22
- Anonymous classes have their own this; lambdas do not. — p. 22
- Avoid accidental enclosing-object retention in long-lived callbacks. — p. 22

</details>

<details>
<summary>Indexed interview questions (5) — answers in PDF</summary>

- Static nested versus inner class? — p. 22
- Why can an inner class retain memory? — p. 22
- Why effectively final capture? — p. 22
- Anonymous class vs lambda this? — p. 22
- Can inner classes declare static members in Java 21? — p. 22

</details>

<a name="book-10-chapter-05"></a>
### Chapter 05 — Reflection API in depth

**PDF pages:** pp. 23–29 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. What problem does reflection solve? — p. 23
- 2. Obtaining Class objects — p. 23
- 3. Discovering methods, fields and constructors — p. 24
- 4. Reflective construction and invocation — p. 25
- 5. Exceptions: distinguish lookup, access and target failures — p. 26
- 6. Access control and Java modules — p. 26
- 7. Generic type metadata and type erasure — p. 27
- 8. How reflection is implemented: essential internals — p. 27
- 9. Spring Boot, JDK proxies and reflection — p. 27
- 10. When to avoid reflection — p. 28
- Interview questions and answers — p. 29
- Notebook notes — p. 29

**Named Java examples** (code is inside the PDF):

- `ClassInitializationDemo.java` — p. 24
- `ReflectionLookupDemo.java` — p. 24
- `ReflectionInvokeDemo.java` — p. 25
- `ReflectiveDispatchDemo.java` — p. 25
- `ReflectionFailureDemo.java` — p. 26
- `PrivateFieldDemo.java` — p. 26
- `GenericReflectionDemo.java` — p. 27
- `ProxyDemo.java` — p. 27

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Class&lt;?&gt; is the entry point for metadata. — p. 29
- Constructor.newInstance, Method.invoke, Field.get/set. — p. 29
- getDeclared* excludes inherited members; accessibility is a separate question. — p. 29
- Handle ReflectiveOperationException and unwrap target failures. — p. 29
- JDK 18+ core reflection uses method handles internally. — p. 29
- Use explicit typed code for ordinary application logic. — p. 29

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- What is reflection? — p. 29
- getMethod vs getDeclaredMethod? — p. 29
- Class.forName vs class literal? — p. 29
- What is InvocationTargetException? — p. 29
- Can reflection always access private members? — p. 29
- Can reflection recover generic types? — p. 29
- Why does Spring need reflection? — p. 29

</details>

<a name="book-10-chapter-06"></a>
### Chapter 06 — Annotations and metadata-driven behavior

**PDF pages:** pp. 30–35 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. What are annotations? — p. 30
- 2. Creating a custom annotation — p. 30
- 3. Retention policies: how long metadata survives — p. 31
- 4. Targets and other meta-annotations — p. 32
- 5. @Inherited: important restrictions — p. 32
- 6. Repeatable annotations — p. 33
- 7. A small annotation-driven validation engine — p. 33
- 8. Compile-time annotation processing versus runtime reflection — p. 34
- 9. Spring Boot annotations: from metadata to behavior — p. 34
- Interview questions and answers — p. 35
- Notebook notes — p. 35

**Named Java examples** (code is inside the PDF):

- `AnnotationBasicsDemo.java` — p. 30
- `RetentionDemo.java` — p. 31
- `InheritedAnnotationDemo.java` — p. 32
- `RepeatableDemo.java` — p. 33
- `AnnotationValidatorDemo.java` — p. 33

<details>
<summary>Concept checklist — notebook revision notes</summary>

- Declare annotations using @interface. — p. 35
- Retention: SOURCE, CLASS (default), RUNTIME. — p. 35
- Target restricts valid uses; @Repeatable allows repeated values. — p. 35
- Annotation elements have restricted types. — p. 35
- Annotations do not execute themselves; processors/frameworks interpret them. — p. 35
- Spring proxy calls and self-invocation matter. — p. 35

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What is an annotation? — p. 35
- What is default retention? — p. 35
- Why do runtime annotations need RUNTIME retention? — p. 35
- Does @Inherited work on method overrides? — p. 35
- Annotation processing vs reflection? — p. 35
- Does @Transactional work on a manually constructed object? — p. 35

</details>

<a name="book-10-chapter-07"></a>
### Chapter 07 — JDBC fundamentals and database access

**PDF pages:** pp. 36–41 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. What is JDBC and why do we need it? — p. 36
- 2. Essential JDBC interfaces and classes — p. 37
- 3. Connecting to a database — p. 37
  - How to run the JDBC exercises — p. 37
- 4. Statement versus PreparedStatement — p. 38
- 5. Full example: create, insert, select and read results — p. 38
- 6. executeQuery(), executeUpdate() and execute() — p. 39
- 7. ResultSet, cursor movement and SQL NULL — p. 39
- 8. Resource ownership and efficient reads — p. 40
- 9. SQLException and failure diagnosis — p. 40
- Interview questions and answers — p. 41
- Notebook notes — p. 41

**Named Java examples** (code is inside the PDF):

- `JdbcQueryDemo.java` — p. 38
- `JdbcNullDemo.java` — p. 40

<details>
<summary>Concept checklist — notebook revision notes</summary>

- JDBC API + driver + database; SQL dialects still vary. — p. 41
- Connection -&gt; PreparedStatement -&gt; ResultSet; close in reverse order. — p. 41
- Bind parameters; never concatenate untrusted values. — p. 41
- executeQuery returns rows; executeUpdate returns count; execute indicates result type. — p. 41
- SQL NULL needs explicit handling for primitive getters. — p. 41
- Use DataSource, bounded result reading and sanitized error translation. — p. 41

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- What is JDBC? — p. 41
- Why use PreparedStatement? — p. 41
- Is PreparedStatement always faster? — p. 41
- What are parameter and column index bases? — p. 41
- What does ResultSet.next do? — p. 41
- How do you distinguish SQL NULL from zero? — p. 41
- When do JDBC resources close? — p. 41

</details>

<a name="book-10-chapter-08"></a>
### Chapter 08 — JDBC transactions, pooling and backend patterns

**PDF pages:** pp. 42–47 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. Why transactions are necessary — p. 42
- 2. Auto-commit versus explicit transaction boundaries — p. 42
- 3. Isolation levels and concurrency anomalies — p. 43
  - Atomic conditional updates — p. 44
- 4. Batch operations — p. 44
- 5. DataSource and connection pooling — p. 45
  - Pool sizing and downstream bottlenecks — p. 46
- 6. Plain JDBC repository versus JdbcTemplate and JPA — p. 46
- 7. Transactions in Spring Boot: important interview scenario — p. 47
- Interview questions and answers — p. 47
- Notebook notes — p. 47

**Named Java examples** (code is inside the PDF):

- `JdbcTransactionDemo.java` — p. 42
- `JdbcBatchDemo.java` — p. 44

<details>
<summary>Concept checklist — notebook revision notes</summary>

- ACID: atomicity, consistency, isolation, durability. — p. 47
- Transaction: disable auto-commit, execute, commit/rollback explicitly. — p. 47
- Use database atomic operations for cross-instance shared state. — p. 47
- Batch counts may be partial; transaction controls atomicity. — p. 47
- Pool size is database capacity, not HTTP thread count. — p. 47
- Use DataSource and transaction-aware Spring data access; never share session resources casually. — p. 47

</details>

<details>
<summary>Indexed interview questions (8) — answers in PDF</summary>

- What is auto-commit? — p. 47
- How do you group multiple statements? — p. 47
- Is a batch automatically atomic? — p. 47
- What is a connection pool? — p. 47
- Does closing a pooled connection close the physical socket? — p. 47
- Is Connection thread-safe for arbitrary shared transactions? — p. 47
- Why is JdbcTemplate useful? — p. 47
- Does @Async inherit the caller transaction? — p. 47

</details>

<a name="book-10-chapter-09"></a>
### Chapter 09 — Memory leaks in Java

**PDF pages:** pp. 48–53 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. Can Java have memory leaks despite garbage collection? — p. 48
- 2. GC roots and reference chains — p. 48
- 3. Common leak pattern: unbounded collections and caches — p. 49
- 4. Listeners, callbacks and enclosing instances — p. 50
- 5. ThreadLocal leaks and cross-request context leakage — p. 50
- 6. Other retention and resource problems — p. 51
- 7. Strong, soft, weak and phantom references — p. 52
- 8. Diagnosing a suspected heap leak — p. 52
  - Diagnostic commands (Java 21 HotSpot) — p. 52
- Interview questions and answers — p. 53
- Notebook notes — p. 53

**Named Java examples** (code is inside the PDF):

- `UnboundedRetentionDemo.java` — p. 49
- `BoundedCacheDemo.java` — p. 49
- `ListenerLifecycleDemo.java` — p. 50
- `ThreadLocalRetentionDemo.java` — p. 51

<details>
<summary>Concept checklist — notebook revision notes</summary>

- GC works on reachability, not business usefulness. — p. 53
- Bound collections, caches, queues and retries. — p. 53
- Unregister listeners and remove ThreadLocal context in finally. — p. 53
- Close native/database resources deterministically. — p. 53
- Heap histogram -&gt; dump -&gt; dominator/GC-root analysis. — p. 53
- Distinguish high allocation rate, stable live set and genuine retention. — p. 53

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- Can GC prevent all Java memory leaks? — p. 53
- What is the difference between shallow and retained size? — p. 53
- Why is a static unbounded cache risky? — p. 53
- Why does ThreadLocal leak with a pool? — p. 53
- Are object cycles always leaks? — p. 53
- How would you investigate growing heap usage? — p. 53

</details>

<a name="book-10-chapter-10"></a>
### Chapter 10 — StackOverflowError versus OutOfMemoryError

**PDF pages:** pp. 54–57 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. Recall the JVM memory model — p. 54
- 2. StackOverflowError — p. 54
- 3. OutOfMemoryError — p. 55
- 4. Compare the two errors — p. 56
- 5. Important JVM flags and what they do — p. 56
  - Inspecting native memory — p. 56
- 6. Backend case study: choosing the correct response — p. 57
- Interview questions and answers — p. 57
- Notebook notes — p. 57

**Named Java examples** (code is inside the PDF):

- `IterativeTraversalDemo.java` — p. 55

<details>
<summary>Concept checklist — notebook revision notes</summary>

- StackOverflowError: investigate call depth and cycles. — p. 57
- OutOfMemoryError: read the actual message and identify the resource. — p. 57
- Both extend VirtualMachineError. — p. 57
- Heap size is only part of process memory. — p. 57
- Fix root causes before blindly increasing memory flags. — p. 57

</details>

<details>
<summary>Indexed interview questions (6) — answers in PDF</summary>

- What causes StackOverflowError? — p. 57
- Does OutOfMemoryError always mean heap exhaustion? — p. 57
- What is -Xmx? — p. 57
- What is -Xss? — p. 57
- Should you catch Error to continue normal processing? — p. 57
- Why can a container die without a Java OOM? — p. 57

</details>

<a name="book-10-chapter-11"></a>
### Chapter 11 — Garbage collection best practices

**PDF pages:** pp. 58–62 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. What does garbage collection actually do? — p. 58
- 2. Generational hypothesis and common collection techniques — p. 58
- 3. Common HotSpot collectors in Java 21 — p. 59
- 4. Allocation rate, live set and pause time — p. 59
- 5. Practical coding best practices — p. 59
  - Example: streaming a report instead of collecting every line — p. 60
- 6. GC logs and monitoring — p. 60
  - Spring Boot observability — p. 61
- 7. A sensible tuning workflow — p. 61
- 8. Interview-level depth versus optional specialization — p. 61
- Interview questions and answers — p. 62
- Notebook notes — p. 62

**Named Java examples** (code is inside the PDF):

- `StreamingReportDemo.java` — p. 60

<details>
<summary>Concept checklist — notebook revision notes</summary>

- GC reclaims unreachable heap objects; no guarantee of immediate collection. — p. 62
- Young/old organization and algorithms are collector-dependent. — p. 62
- Monitor allocation, live set, pauses, throughput and native usage. — p. 62
- Bound retention and process large data incrementally. — p. 62
- Tune only after measurement; leave memory headroom in containers. — p. 62

</details>

<details>
<summary>Indexed interview questions (7) — answers in PDF</summary>

- What makes an object eligible for GC? — p. 62
- Does System.gc guarantee immediate collection? — p. 62
- What is a stop-the-world pause? — p. 62
- What is the generational hypothesis? — p. 62
- What is the difference between allocation pressure and a leak? — p. 62
- How should you choose a collector? — p. 62
- Can GC release a JDBC connection deterministically? — p. 62

</details>

<a name="book-10-chapter-12"></a>
### Chapter 12 — Practical exercises and final interview revision

**PDF pages:** pp. 63–70 · [Open book](Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf) · [Back to chapter table](#book-10)

**Detailed topics and study sections**

- 1. Integrated case study: mortgage applicant repository — p. 63
  - How the concepts connect in a Spring Boot implementation — p. 64
- 2. Must-practice exercises — p. 64
  - Design an immutable Document class with a mutable byte[] payload. — p. 64
  - Copy an Applicant with a mutable Address and immutable String id. — p. 64
  - Implement a graph copy preserving cycles and shared nodes. — p. 65
  - Create a runtime @Required annotation and validate fields. — p. 65
  - Invoke an overloaded method by reflection. — p. 65
  - Implement JDBC lookup by ID without leaking resources. — p. 65
  - Implement an atomic stock decrement. — p. 65
  - Identify an unbounded retention bug in a singleton cache. — p. 65
- 3. Output prediction and debugging drills — p. 65
  - Final reference — p. 65
  - View versus snapshot — p. 65
  - Shallow multidimensional array copy — p. 65
  - Runtime type — p. 65
  - Capturing a variable — p. 65
  - Method lookup — p. 66
  - Annotation retention — p. 66
  - JDBC parameter position — p. 66
  - SQL NULL — p. 66
  - ThreadLocal cleanup — p. 66
  - Monitor ownership — p. 66
  - GC request — p. 66
- 4. Final interview questions and answers — p. 66
- 5. Final revision cheat sheet — p. 69
- 6. Mastery checklist and interview priorities — p. 70
- 7. Primary reference links — p. 70

**Named Java examples** (code is inside the PDF):

- `ApplicantRepositoryDemo.java` — p. 63

<details>
<summary>Indexed interview questions (50) — answers in PDF</summary>

- 1. What does getClass() return? — p. 66
- 2. What is the difference between getClass and instanceof? — p. 66
- 3. Why must equals and hashCode agree? — p. 66
- 4. What does Object.clone do by default? — p. 66
- 5. Is Cloneable an interface containing clone()? — p. 66
- 6. Why do wait and notify belong to Object? — p. 66
- 7. Does wait release all locks? — p. 67
- 8. What is immutability? — p. 67
- 9. Does final make an object immutable? — p. 67
- 10. How do you make a class immutable? — p. 67
- 11. Are records deeply immutable? — p. 67
- 12. Unmodifiable view versus immutable snapshot? — p. 67
- 13. Shallow versus deep copy? — p. 67
- 14. Is cloning an array deep? — p. 67
- 15. Why track identity while deep-copying a graph? — p. 67
- 16. Static nested versus member inner class? — p. 67
- 17. What is effectively final? — p. 67
- 18. How does this differ in lambdas and anonymous classes? — p. 67
- 19. What is reflection? — p. 67
- 20. How do you obtain a Class? — p. 67
- 21. Does a class literal initialize a class? — p. 67
- 22. getMethods vs getDeclaredMethods? — p. 67
- 23. What is InvocationTargetException? — p. 67
- 24. Can reflection bypass all access restrictions? — p. 67
- 25. How is core reflection implemented in Java 21? — p. 67
- 26. What is an annotation? — p. 67
- 27. What is the default retention? — p. 67
- 28. What does @Target do? — p. 67
- 29. Does @Inherited inherit interface annotations? — p. 67
- 30. What is annotation processing? — p. 67
- 31. What is JDBC? — p. 67
- 32. Statement versus PreparedStatement? — p. 67
- 33. What does executeUpdate return? — p. 67
- 34. Why must ResultSet.next be called? — p. 67
- 35. What is a DataSource? — p. 67
- 36. What is auto-commit? — p. 67
- 37. How do you roll back a transaction? — p. 67
- 38. Is a JDBC batch atomic by default? — p. 67
- 39. Why use a connection pool? — p. 68
- 40. Can Java leak memory with GC? — p. 68
- 41. Do unreachable reference cycles leak? — p. 68
- 42. Why are unbounded caches dangerous? — p. 68
- 43. Why use ThreadLocal.remove? — p. 68
- 44. StackOverflowError versus OutOfMemoryError? — p. 68
- 45. Is heap size the entire process memory? — p. 68
- 46. What is a heap dump used for? — p. 68
- 47. Is a high allocation rate proof of a leak? — p. 68
- 48. Does System.gc guarantee collection? — p. 68
- 49. What is the difference between Serial, Parallel and concurrent collectors? — p. 68
- 50. How do you tune GC? — p. 68

</details>

[Back to book catalog](#book-catalog)


---

## Revision progress

Use the checkboxes in a local copy of this README to track your progress. A checked book means you have revised it, not just downloaded it.

- [ ] [Book 01 — Java Fundamentals and JVM](#book-01)
- [ ] [Book 02 — Object-Oriented Programming](#book-02)
- [ ] [Book 03 — Generics](#book-03)
- [ ] [Book 04 — Collections Framework](#book-04)
- [ ] [Book 05 — Multithreading and Concurrency — Volume 1](#book-05)
- [ ] [Book 06 — Multithreading and Concurrency — Volume 2](#book-06)
- [ ] [Book 07 — Exception Handling](#book-07)
- [ ] [Book 08 — Java 8 and Later Features](#book-08)
- [ ] [Book 09 — Java I/O and Serialization](#book-09)
- [ ] [Book 10 — Other Important Interview Topics](#book-10)

## Repository layout

```text
core-java/
├── README.md
├── Java_Fundamentals_and_JVM_Expanded_Study_Book.pdf
├── Java_OOP_Expanded_Study_Book.pdf
├── Java_Generics_Expanded_Study_Book.pdf
├── Java_Collections_Framework_Expanded_Study_Book.pdf
├── Java_Multithreading_Lessons_01-10_Expanded.pdf
├── Java_Multithreading_Lessons_11-20_Expanded.pdf
├── Java_Exception_Handling_Expanded_Study_Book.pdf
├── Java_8_and_Later_Features_Expanded_Study_Book.pdf
├── Java_IO_and_Serialization_Expanded_Study_Book.pdf
└── Java_Other_Important_Interview_Topics_Expanded_Study_Book.pdf
```

The PDF links above assume this layout. Commit the PDFs and README together so readers can follow the index directly.

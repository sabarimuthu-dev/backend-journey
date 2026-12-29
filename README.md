# Backend Journey

My Java practice code, organised week by week, as I work towards becoming a backend Java developer. Each class is a small example of one concept that you can read and run on its own.

- **Started:** April 2026
- **Goal:** Backend Java Developer
- **Background:** Core Java, EDI domain experience
- **Learning next:** Spring Boot, REST APIs, JPA, PostgreSQL, Docker, Kubernetes
- **Expected job ready:** October 2026

## What's inside

All the code is in [`backend-journey/src`](backend-journey/src).

### Week 1: Java revision

A small console app to create, find and list users.

| File | What it shows |
| --- | --- |
| [`MainApp`](backend-journey/src/week1_java_revision/MainApp.java) | Console menu with `Scanner` and `switch` |
| [`User`](backend-journey/src/week1_java_revision/User.java) | Model class with an enum, `equals` and `hashCode` |
| [`UserRepository`](backend-journey/src/week1_java_revision/UserRepository.java) | In-memory storage with `Map`, `List` and `Optional` |
| [`UserService`](backend-journey/src/week1_java_revision/UserService.java) | Duplicate email check and sorting with `TreeSet` |
| [`DuplicateException`](backend-journey/src/week1_java_revision/DuplicateException.java), [`UserNotFoundException`](backend-journey/src/week1_java_revision/UserNotFoundException.java) | Custom exceptions |

### Week 2: Method references and streams

| File | What it shows |
| --- | --- |
| [`StreamsStart`](backend-journey/src/week2_method_refrence_and_streams/StreamsStart.java) | Different ways to create a stream |
| [`StreamOperations`](backend-journey/src/week2_method_refrence_and_streams/StreamOperations.java) | `filter`, `map` and `peek`, with earlier experiments kept as comments |
| [`MethodRefereneceExanple`](backend-journey/src/week2_method_refrence_and_streams/MethodRefereneceExanple.java) | Passing a method with `::` |
| [`CustomFilter`](backend-journey/src/week2_method_refrence_and_streams/CustomFilter.java) | Filtering palindromes with a recursive method |
| [`ConvertArrListToHashMap`](backend-journey/src/week2_method_refrence_and_streams/ConvertArrListToHashMap.java) | List to `HashMap` with `Collectors.toMap` |
| [`ParallelStream`](backend-journey/src/week2_method_refrence_and_streams/ParallelStream.java) | Parallel streams and which thread runs each item |
| [`SpliteratorCheck`](backend-journey/src/week2_method_refrence_and_streams/SpliteratorCheck.java) | Turning an `Iterable` into a stream |

### Week 3: Comparable and Comparator

| File | What it shows |
| --- | --- |
| [`Movie`](backend-journey/src/week3_comparator_comparable/Movie.java) | Natural ordering by year with `Comparable` |
| [`CustomNameFilter`](backend-journey/src/week3_comparator_comparable/CustomNameFilter.java), [`CustomRatingFilter`](backend-journey/src/week3_comparator_comparable/CustomRatingFilter.java) | Sorting by name and rating with `Comparator` classes |
| [`Filter`](backend-journey/src/week3_comparator_comparable/Filter.java) | Runs all three sorts |
| [`ComparatorHelper`](backend-journey/src/week3_comparator_lambda/ComparatorHelper.java), [`Student`](backend-journey/src/week3_comparator_lambda/Student.java) | The shorter way: `Comparator.comparing`, `thenComparingInt` and `reversed` |

### Week 4: Optional

| File | What it shows |
| --- | --- |
| [`OptionalLearn`](backend-journey/src/week_4_Package_DateTime/OptionalLearn.java) | `ofNullable`, `of`, `empty`, `ifPresentOrElse`, `orElseGet` and `filter` |

## How to run

You need JDK 17 or newer.

**In IntelliJ IDEA:** open the project, open any class with a `main` method and click the green Run arrow.

**In a terminal on macOS or Linux:**

```bash
git clone https://github.com/sabarimuthu-dev/backend-journey.git
cd backend-journey/backend-journey
javac -d build $(find src -name "*.java")
java -cp build week3_comparator_comparable.Filter
```

To run another example, replace the last part with its package and class name, such as `week1_java_revision.MainApp`.

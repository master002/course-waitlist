# Course Waitlist — AI-Assisted Engineering Assessment

Enrollment, drop and FIFO waitlist promotion for **one course offering**. No starter
project was provided, so this follows the brief's fallback: an in-memory **Java 17** service
plus a small command-line tool. No framework and no database. The only dependency is
JUnit 5, used for the tests.

## Layout

```
pom.xml
src/main/java/com/coursewaitlist/
  WaitlistService.java   enroll / drop / FIFO promotion (the core of the slice)
  LearnerDirectory.java  in-memory learner store (completed courses)
  CourseOffering.java    offering id, capacity, prerequisites (validated)
  Learner.java, Outcome.java, Result.java, Snapshot.java   domain types
  Cli.java               line-oriented command-line tool
src/test/java/com/coursewaitlist/
  WaitlistServiceTest.java  AC1–AC5 behaviour + randomized invariant test
  ConcurrencyTest.java      multi-threaded tests, each repeated 25× (AC6)
  CliTest.java              end-to-end run of examples/scenario.txt
  TestSupport.java          fixtures + invariant checker
examples/scenario.txt       scripted demo
docs/
  DESIGN.md       design specification
  AI_USAGE.md     AI prompt & use record with verification evidence
  LIMITATIONS.md  limitations and follow-up risks
```

## Setup

Requires **JDK 17+** and **Maven 3.8+** (`java -version`, `mvn -version`). Run every command
below from this folder (`cd course-waitlist` first if you're at the root of the parent
repository).

## Run the tests

```bash
mvn test
```

Expected result: `Tests run: 142, Failures: 0, Errors: 0` and `BUILD SUCCESS`.
The 142 is 42 unit and parameterized test runs plus 4 concurrency tests × 25 repetitions.

```bash
mvn test -Dtest=ConcurrencyTest        # concurrency tests only
mvn test -Dtest=WaitlistServiceTest*   # behaviour tests only
```

## Run the CLI

```bash
mvn package -DskipTests

# scripted demo
java -jar target/course-waitlist.jar --capacity 2 --prereq CS101 < examples/scenario.txt

# interactive (type commands, Ctrl+D / Ctrl+Z to exit)
java -jar target/course-waitlist.jar --capacity 2 --prereq CS101
learner alice CS101
enroll alice
status
```

Commands: `learner <id> [completed_course ...]`, `enroll <id>`, `drop <id>`, `status`, `help`.

## Policy in one paragraph

A learner is eligible if they have completed every prerequisite course. Ineligible learners
are rejected at enroll time and never waitlisted. When a seat opens, the oldest waitlisted
learner is re-checked. If they are no longer eligible, they are **skipped and removed** from
the waitlist, and the next learner is tried. Duplicate enrolls and repeated drops return
`ALREADY_*` / `NOT_REGISTERED` and change nothing. Full rationale is in
[`docs/DESIGN.md`](docs/DESIGN.md).

## Acceptance criteria → tests

| AC | Covered by |
|---|---|
| 1 Enroll with capacity + prereq | `WaitlistServiceTest.AvailableCapacity` |
| 2 Full → waitlist once; no duplicates | `WaitlistServiceTest.FullCapacityAndDuplicates` |
| 3 Drop promotes earliest eligible | `WaitlistServiceTest.FifoPromotion` |
| 4 Ineligible not enrolled/promoted; skip policy | `WaitlistServiceTest.PrerequisitesAndSkipPolicy` |
| 5 Invalid / duplicate drops leave state intact | `WaitlistServiceTest.InvalidAndRepeated` |
| 6 Concurrency | `ConcurrencyTest` |
| 7 AI use record | [`docs/AI_USAGE.md`](docs/AI_USAGE.md) |

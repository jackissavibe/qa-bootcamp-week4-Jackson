# QA Bootcamp, Week 4: Java starter

A small Maven project for Monday and Tuesday of Week 4. You read it, change it and run it. You don't write a Java project from scratch.

## What is in it

| Path | What it is |
| --- | --- |
| `src/main/java/.../validator` | The profile validator you wrote in TypeScript (Week 2) and Python (Week 3), now in Java |
| `src/test/java/.../validator` | Four JUnit tests for it (Monday) |
| `src/test/java/.../api` | Three REST Assured tests for the Toolshop API (Tuesday) |
| `pom.xml` | The Maven file: dependencies and versions |

## Run the tests

Use the Maven wrapper, so you don't have to install Maven. On a Mac or Linux:

```bash
./mvnw test -Dtest=ProfileValidatorTest
```

On Windows:

```bash
mvnw.cmd test -Dtest=ProfileValidatorTest
```

Expected: `Tests run: 4, Failures: 0, Errors: 0`. The first run downloads Maven and the libraries, so it takes a few minutes and needs internet.

To run the Toolshop API tests on Tuesday, use `-Dtest=ToolshopApiTest`. Without `-Dtest`, every test runs.

## Java version

JDK 17 or newer. JDK 21 is recommended. Check with `java -version`.

## Can't install Java?

Open this repo on GitHub, choose Code, then Codespaces, then Create codespace. The `.devcontainer` folder sets up Java and Maven for you. Codespaces has a monthly free allowance, so use it only if a local install fails.

QA Bootcamp – Week 4: Java Profile Validator

Overview

This project focuses on implementing and testing a profile validator in Java as part of the QA Bootcamp Week 4 activities.

The task builds on the profile validator previously implemented in TypeScript and Python, applying the same validation concepts using Java and JUnit 5.

Objectives

Implement Java methods for validating user notification settings.

Handle missing and null values safely.

Write unit tests using JUnit 5.

Understand expected and actual test results.

Run automated tests using Maven.

Demonstrate that tests can detect incorrect expectations.

Technologies Used

Java

Maven

JUnit 5

Git and GitHub

Implementation

The ProfileValidator class contains two methods:

1. isNotified(User user)

Checks whether a user's notifications are enabled.

Condition

Return value

Notifications are enabled

true

Notifications are disabled

false

User or settings are missing

false

Notifications value is missing

false

2. notificationLabel(User user)

Returns a readable label representing the user's notification setting.

Condition

Return value

Notifications are enabled

"on"

Notifications are disabled

"off"

Settings are missing

"not set"

Notifications value is missing

"not set"

Both methods check for missing values before accessing the notifications setting to avoid a NullPointerException.

Unit Tests

Automated tests are written in ProfileValidatorTest.java using JUnit 5.

The tests cover:

isNotified():

Returns true when notifications are enabled.

Returns false when settings are missing.

Returns false when notifications are missing.

Returns false when notifications are disabled.

notificationLabel():

Returns "on" when notifications are enabled.

Returns "off" when notifications are disabled.

Returns "not set" when notifications are missing.

The tests use assertTrue(), assertFalse(), and assertEquals(expected, actual) to verify the expected behaviour.

Running the Tests

The project uses Maven to execute the automated tests.

From the project root, run:

.\mvnw.cmd test

Test Results

The complete test suite was executed successfully.

Test class

Tests

Failures

ProfileValidatorTest

7

0

ToolshopApiTest

3

0

Total

10

0

Final execution result:

Tests run: 10, Failures: 0, Errors: 0, Skipped: 0

BUILD SUCCESS

Test Failure Demonstration

To verify that the tests could detect incorrect expectations, the expected value in the returnsOnWhenNotificationsAreOn() test was deliberately changed from "on" to "off".

The test failed with:

expected: <off> but was: <on>

This demonstrated that JUnit correctly identifies mismatches between expected and actual results.

The original expected value was restored to "on", and the complete test suite passed again.
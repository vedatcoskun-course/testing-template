# Software Testing and Quality Assurance — Final Exam Study Text

Istanbul Atlas University · Fall 2026 · Prof. Dr. Vedat COŞKUN

**Source:** this text is based on the **ISTQB® Certified Tester Foundation Level (CTFL) Syllabus, version 4.0.1**
(© International Software Testing Qualifications Board, istqb.org). The section numbers, definitions and topics are
taken from the syllabus; the explanations, examples and exercises were written for this course.

**Date, time and room of the exam:** announced in a separate issue.
This text replaces the topic list in the notice of 20 December.

## How to use this text

The final exam has two parts. You have 50 minutes and write your answers on the exam sheet.

- **Part 1: the topics in this text (sections 1–7).** Short cases from real software. You name the concepts, explain
  them in your own words, and apply a test technique to the case.
- **Part 2: your own project.** Questions about the testing tool that you built this term. If you have no project,
  you answer about the testing tool that you would build. Be ready to explain any part of your project in your own
  words, with the terms of this course and with the real numbers of your repository; your repository, your final
  report and your final video are your notes for this part.

**Do not memorize this text; understand the topics.** The exam questions are new cases, not sentences from this text.
This text explains the topics of the course, but it is not the only material. Where a topic is still not clear to
you, you are responsible for studying it from other material: first the ISTQB Certified Tester Foundation Level
(CTFL) Syllabus v4.0.1 (free on istqb.org), then any good book or source. The section numbers in this text (for
example 1.2.3) are the section numbers of the CTFL syllabus.

Every section ends with a **Check yourself** question. Answer it on paper, without AI, before you read on. If you
are not sure about your answer, bring it to the lecture or ask it in an issue.

---

## 1. Fundamentals of testing

### 1.1 What is testing?

Software is part of almost everything we use, and software that does not work correctly can cost money, time,
health or safety. **Software testing** evaluates the quality of software work products (the **test objects**) and
finds defects, so that the risk of a failure in operation becomes smaller.

Testing is more than running the program:

- **Dynamic testing** executes the software and observes what it does.
- **Static testing** does not execute the software. It examines work products such as requirements, designs and code,
  through reviews (people) and static analysis (tools). See section 3.

Testing also has two directions:

- **Verification**: does the system meet its *specified requirements*? ("Did we build the system right?")
- **Validation**: does the system meet the *needs of its users and other stakeholders*? ("Did we build the right
  system?")

A system can pass verification and still fail validation: it does exactly what the specification says, but the
specification itself does not describe what the users need.

#### 1.1.1 Test objectives

The objectives of testing depend on the context, but typical objectives are:

- evaluating work products such as requirements, user stories, designs and code;
- causing failures and finding defects;
- reaching the required **coverage** of a test object;
- reducing the risk of inadequate software quality;
- verifying that the specified requirements are met, including contractual, legal and regulatory requirements;
- giving stakeholders information so that they can make decisions (for example: "can we release?");
- building confidence in the quality of the test object;
- validating that the test object is complete and works as the stakeholders expect.

Note that "proving that the software has no defects" is **not** an objective: testing cannot prove that (see
principle 1 in 1.3).

#### 1.1.2 Testing and debugging

Testing and debugging are different activities, usually done by different people.

- **Testing** shows that something is wrong: dynamic testing causes a **failure**, static testing finds a **defect**
  directly.
- **Debugging** finds and removes the cause: the developer reproduces the failure, diagnoses it (finds the defect and
  its root cause) and fixes the code.

After the fix, testing starts again: **confirmation testing** checks that the defect is really fixed, and
**regression testing** checks that the fix did not break anything else (see 2.2.3).

The full cycle looks like this:

| Step | Who | What happens |
|---|---|---|
| 1 | Developer | makes an **error** (a mistake) |
| 2 | — | the error puts a **defect** into the code |
| 3 | Tester | runs a test case; the actual result differs from the expected result: a **failure** |
| 4 | Tester | analyses the failure and writes a **defect report** |
| 5 | Developer | reproduces the failure, finds the defect and its **root cause** (debugging) |
| 6 | Developer | fixes the code |
| 7 | Tester | runs the same test again: **confirmation testing** |
| 8 | Tester | runs related tests: **regression testing** |
| 9 | Team | closes the defect report |

If the test in step 7 or 8 still fails, the tester reports it and the cycle goes back to step 5.

**Check yourself 1.** A tester sees that the "Export to PDF" button produces an empty file. Is the tester doing testing
or debugging when she writes this down with the steps to reproduce it? And the developer, when he finds that a
variable was never filled?

### 1.2 Why is testing necessary?

Testing finds defects early and cheaply, before users find them. It contributes to the success of a project by giving
information about quality and risk. Testing and **quality assurance (QA)** are related but different: QA is
*process*-oriented (it improves the way the software is built, so that fewer defects are made), testing is
*product*-oriented (it checks the work products and finds defects in them).

#### 1.2.3 Errors, defects, failures and root causes

These four words are the base of the whole course. Learn the difference well.

| Term | Meaning | Where it is |
|---|---|---|
| **Error** (mistake) | a human action that produces a wrong result | in a person's head |
| **Defect** (fault, bug) | an imperfection in a work product | in the code, a requirement, a design, a test script, a build file |
| **Failure** | the system does something wrong (or does not do what it should), and someone can observe it | in the behaviour of the running system |
| **Root cause** | the basic reason why the error was made | in the situation: time pressure, an unclear requirement, missing training, tiredness |

The chain is: **error → defect → failure**.

Example: a requirement says the discount is applied *before* tax. The developer misreads it (error) and writes code that
applies the discount *after* tax (defect). A customer pays a slightly wrong amount (failure). The requirement was
written in an unclear sentence (root cause).

Important details:

- A defect does not always cause a failure. Some defects cause a failure every time the code is executed, some only in
  special situations, and some never.
- Not every failure comes from a defect in the software. Environmental conditions, such as radiation or
  electromagnetic fields, can also cause failures in hardware or firmware.
- A defect that is not found early (for example in a requirement) can produce more defects later, in the design and
  the code built on it.
- **Root cause analysis** looks for the basic reason. Removing the root cause (for example, rewriting unclear
  requirements) prevents similar defects in the future.

**Check yourself 2.** A mobile app crashes when the user's name contains an apostrophe ("O'Brien"). Write one possible
error, the defect, the failure and a root cause.

### 1.3 The seven testing principles

| # | Principle | What it means | Example |
|---|---|---|---|
| 1 | **Testing shows the presence, not the absence, of defects** | Tests can show that defects exist, but cannot prove that there are none. Testing only reduces the probability that defects remain. | 500 tests pass; the system can still contain defects that none of them reaches. |
| 2 | **Exhaustive testing is impossible** | Testing all combinations of inputs is not possible, except in trivial cases. Use test techniques, prioritization and risk-based testing instead. | A form with 10 fields of 20 characters each has more combinations than any team can run. |
| 3 | **Early testing saves time and money** | A defect removed early (in a requirement or a design) does not cause later defects and is cheaper to fix. This is called **shift left** (2.1.5). | Fixing a wrong sentence in a requirement costs minutes; fixing the released code built on it can cost weeks. |
| 4 | **Defects cluster together** | A small number of components usually contain most of the defects. | Most of the defects of an online shop are in the payment module; test it more. |
| 5 | **Tests wear out** | If the same tests are repeated many times, they find fewer and fewer new defects. Tests and test data must be changed and new tests written. Repeating the same tests is still useful for regression testing. | A test suite that has passed for a year will not find the defects of the new feature. |
| 6 | **Testing is context dependent** | There is no single correct way of testing. Testing is done differently in different contexts. | A medical device and a game app are tested very differently. |
| 7 | **Absence-of-defects fallacy** | It is a mistake (a fallacy) to think that verification alone makes a system successful. Even if all specified requirements are tested and all found defects are fixed, the system can still fail to meet the users' needs. Validation is needed too. | A booking system without defects that nobody can use, because it needs 14 clicks to book a room. |

**Check yourself 3.** A manager says: "We ran all 2,000 tests and none failed, so the release has no defects." Which
two principles does this sentence ignore?

### 1.4 Test activities, testware and test roles

#### 1.4.1 Test activities and tasks

A test process has the following activities. They are often done in iterations and can overlap.

- **Test planning**: define the test objectives and choose the approach that reaches them within the constraints
  (time, budget, people). See 5.1.
- **Test monitoring and test control**: monitoring compares the actual progress with the plan; control takes actions
  when something changes (for example: change priorities when a new risk appears, update the schedule when the test
  environment is late).
- **Test analysis**: study the **test basis** (the requirements, specifications, user stories or other documents that
  the tests are derived from) and decide **what to test**: identify testable features, define and prioritize **test
  conditions**, and find defects in the test basis itself (for example, an ambiguous requirement).
- **Test design**: turn the test conditions into **test cases** (**how to test**), identify the coverage items, define
  test data requirements and design the test environment. Test techniques (section 4) are used here.
- **Test implementation**: create the testware needed for execution: test data, test procedures, automated test
  scripts, test suites, and the test environment.
- **Test execution**: run the tests, **compare the actual results with the expected results**, log the results,
  analyse anomalies and report defects (5.5).
- **Test completion**: at a milestone (a release, the end of an iteration), archive useful testware, shut down the
  test environment, record lessons learned and write a test completion report.

Each test case therefore has three parts that you must always be able to name: the **input** (and preconditions), the
**expected result**, and the **actual result** observed when the test runs. A test **passes** when the actual result
matches the expected result.

#### 1.4.4 Traceability between the test basis and testware

**Traceability** links each element of the test basis (for example a requirement or a risk) to the testware for it
(test conditions, test cases), to the test results and to the defects found.

Why it matters:

- it shows **coverage**: which requirements have tests and which have none;
- it shows the **impact of a change**: if requirement R7 changes, we know which tests to update and re-run;
- it makes test reports understandable for stakeholders ("requirements R1–R12 passed, R13 failed");
- it helps audits and IT governance.

Coverage criteria are most useful when they are defined in the test basis, so that they can be measured.

#### Expected results and the test oracle

A **test oracle** is the source of the expected result of a test, the thing that tells us what the correct answer
is. Without a correct expected result, a test cannot reveal a failure.

- Expected results must come from the **test basis**: a requirement, a specification, a business rule, a standard, or a
  value that you calculated independently (by hand or with a separate, trusted method).
- If the expected result is taken from the **current code** (for example, by running the code and copying its output
  into the test), the test only confirms what the code does, **including its defects**. Such a test passes even when
  the code is wrong.
- This is a real danger with tests that a tool writes by reading the code, including **tests written by AI tools**:
  they can be many, they can all pass, and they can reach high coverage, but they still miss a wrong rule, because their
  expected results came from the code and not from the test basis.
- **Coverage is not correctness.** Coverage tells you how much of the code (or of the test basis) was exercised by
  the tests; it does not tell you whether the results were checked correctly (principle 1).
- Therefore an AI-written test is a **draft**: the tester checks each expected result against the test basis, and does
  not rely on the tool too much (6.2).

**Check yourself 4.** Requirement R5 said "a user can borrow at most 3 books". After a meeting it is changed to 5
books. How does traceability help you, and what do you change in the testware?

#### 1.4.5 Roles in testing

- The **test management role** is responsible for the test process, the test team and the leadership of testing:
  mainly test planning, monitoring, control and completion. In Agile teams some of these tasks are done by the team.
- The **testing role** is responsible for the engineering side of testing: mainly test analysis, design,
  implementation and execution.

One person can have both roles, depending on the context.

### 1.5 Skills and good practices

#### 1.5.2 Whole team approach

In the whole team approach, **everyone in the team is responsible for quality**, and any team member with the
necessary skills can do any task. Testers work closely with business representatives (for example, to write
acceptance tests) and with developers (for example, to agree on the test strategy and test automation). This improves
communication and lets the team use all of its skills. In some contexts, such as safety-critical systems, a high level
of test independence may be needed instead.

#### 1.5.3 Independence of testing

Independence means that the person who tests a work product is not the person who created it. Authors tend to
overlook their own mistakes, because they share the same assumptions (cognitive bias). Levels of independence, from
low to high: the author tests; a colleague in the same team tests; a tester outside the team tests; a tester outside
the organization tests.

- **Benefit:** independent testers see different defects, because they have different backgrounds and assumptions,
  and they can question the assumptions of the author.
- **Drawbacks:** independent testers can be isolated from the team; communication can become weaker; developers may
  feel less responsible for quality; testers can be seen as a bottleneck.

The best result usually comes from a mix: developers test their own components, and independent testers test at
higher levels.

---

## 2. Testing throughout the software development lifecycle

### 2.1.5 Shift left

**Shift left** means testing earlier in the software development lifecycle (SDLC), following principle 3. Examples:

- reviewing the specification from a testing point of view, to find ambiguities, gaps and contradictions;
- writing test cases before the code is written;
- continuous integration (CI) and continuous delivery (CD), which run automated component tests on every change and
  give fast feedback;
- static analysis of the code before dynamic testing, or as part of the automated pipeline;
- non-functional testing (for example performance) already at the component level, where possible.

Shift left can cost more effort and training early in the project, but it is expected to save more effort later. The
stakeholders must agree to it.

### 2.2 Test levels and test types

#### 2.2.1 Test levels

| Level | Focus | Typically done by |
|---|---|---|
| **Component (unit) testing** | one component in isolation | developers, in their development environment |
| **Component integration testing** | the interfaces and interactions between components (strategies: bottom-up, top-down, big-bang) | developers or testers |
| **System testing** | the behaviour and capabilities of the whole system, end-to-end tasks, and non-functional quality characteristics | an independent test team, against the system specification |
| **System integration testing** | the interfaces between the system and external systems (for example a payment service) | testers, in an environment like the operational one |
| **Acceptance testing** | validation: is the system ready to be deployed and does it meet the users' business needs? Forms: user acceptance testing (UAT), operational acceptance testing, contractual and regulatory acceptance testing, alpha and beta testing | the intended users and other stakeholders |

#### 2.2.2 Test types

- **Functional testing** checks *what* the system does: functional completeness, correctness and appropriateness.
  Example: "a registered user can reset the password".
- **Non-functional testing** checks *how well* the system behaves. ISO/IEC 25010 lists the quality characteristics:
  performance efficiency, compatibility, usability, reliability, security, maintainability and portability. Example:
  "the search page answers within 2 seconds with 500 users". Non-functional defects found late can be very expensive,
  so non-functional testing should start early where possible. It may need a special environment (for example a
  usability lab).
- **Black-box testing** is *specification-based*: tests are derived from documents outside the test object (the
  requirements), and check the behaviour against the specification. Techniques: section 4.2.
- **White-box testing** is *structure-based*: tests are derived from the implementation (code, architecture, data
  flows), and aim to cover that structure. Techniques: section 4.3.

Test types can be used at every test level: for example, functional and non-functional testing at component level and
at system level.

#### 2.2.3 Confirmation testing and regression testing

Software changes all the time: new features are added and defects are fixed. After every change, two kinds of testing
are needed:

| | Confirmation testing (re-testing) | Regression testing |
|---|---|---|
| Question | Is the original defect really fixed? | Did the change break anything that worked before? |
| What is run | the tests that failed because of the defect (and possibly new tests for the changed code) | tests of the parts that the change could affect: the same component, other components, connected systems, even the environment |
| How often | once per fix | after every change; the suite grows with each release |
| Automation | sometimes | a **strong candidate for automation**, started early, and run in CI |

**Impact analysis** helps decide which parts of the system the change could affect, so which regression tests to run.
Both kinds of testing are needed at all test levels where changes are made. Running only confirmation testing after a
fix is a common mistake: the defect is gone, but a side effect of the fix reaches the users.

**Check yourself 5.** A developer changes the date format in the invoice module from DD.MM.YYYY to YYYY-MM-DD. Which
tests check the change itself, and which parts of the system would you re-test, and why?

---

## 3. Static testing

### 3.1 Static testing basics

Static testing examines work products **without executing** them. It includes:

- **reviews** by people: informal reviews, walkthroughs, technical reviews and inspections (from less to more formal);
- **static analysis** by tools: for example, finding unreachable code, undefined variables, security vulnerabilities
  or violations of coding standards.

Almost any work product can be statically tested: requirements, user stories, acceptance criteria, architecture and
design documents, source code, test cases and test scripts, contracts, user manuals. Static testing supports
verification (conformance to the specification) and validation (fitness for use, for example when stakeholders review
the requirements and acceptance criteria).

#### 3.1.2 Value of static testing

- It finds defects **early**, even before any code exists (shift left).
- It finds defects that dynamic testing cannot find, for example unreachable code, design patterns that were not
  implemented as desired, and defects in non-executable work products such as a requirement document.
- It builds a **shared understanding** among stakeholders from the start of the project and improves communication.
- Reviews cost effort, but the total cost of a project is usually lower, because fewer defects must be fixed later.

#### 3.1.3 Static testing versus dynamic testing

| Static testing | Dynamic testing |
|---|---|
| finds **defects directly** | causes **failures**; the defects are found later by analysis (debugging) |
| can examine non-executable work products (documents) | needs executable work products (running code) |
| can find defects on code paths that are rarely executed or hard to reach | finds only defects on the paths that the tests execute |
| measures characteristics that do not depend on execution, such as maintainability | measures characteristics that depend on execution, such as performance |

They complement each other: each finds defects that the other one misses. Defects that static testing finds more
easily include: requirement defects (ambiguities, contradictions, omissions), design defects (inefficient structure,
poor modularization), coding defects (undefined variables, unreachable or duplicate code), deviations from standards,
wrong interface specifications, security vulnerabilities, and gaps in the coverage of the test basis (for example, an
acceptance criterion without a test).

**Check yourself 6.** Name one defect that a code review can find but a test run cannot, and one failure that a test run
can find but a code review cannot.

---

## 4. Test techniques

Test techniques help the tester decide **what to test** (analysis) and **how to test** (design). They give a
systematic way to create a small but effective set of test cases, and they define **coverage items**, so that coverage
can be measured.

- **Black-box techniques** (4.2) are based on the specification, without looking at the code.
- **White-box techniques** (4.3) are based on the internal structure, mainly the code.
- **Experience-based techniques** (error guessing, exploratory testing, checklist-based testing) use the knowledge and
  experience of the tester. Read about them in the CTFL syllabus, section 4.4.

### 4.2 Black-box test techniques

#### 4.2.1 Equivalence partitioning (EP)

EP divides the data into **partitions** (equivalence classes). All values in one partition are expected to be
processed **in the same way** by the test object. Therefore, if one value of a partition finds a defect, any other
value of that partition should find it too, and **one test per partition** is enough.

- Partitions can be made for inputs, but also for outputs, configuration values, internal values, time values and
  interface parameters.
- **Valid partitions** contain values that the test object should accept; **invalid partitions** contain values that
  it should reject.
- Partitions must **not overlap** and must **not be empty**.
- **Coverage items:** the partitions. **Coverage** = partitions exercised by at least one test ÷ all identified
  partitions (valid and invalid), as a percentage.

Example (input partitions): a parking garage charges by the hour and accepts a parking time of 1 to 24 hours.

| Partition | Values | Valid? | Example test value |
|---|---|---|---|
| P1 | less than 1 hour (0 or negative) | invalid | 0 |
| P2 | 1–24 hours | valid | 5 |
| P3 | more than 24 hours | invalid | 30 |

Three tests (0, 5, 30) give 100% EP coverage.

Example (output partitions): an interest calculator returns a negative value as an error, zero as "no interest", and a
positive value as interest. One test for each output (negative, zero, positive) covers the three output partitions.

When there are several inputs, each input has its own partitions. The simplest criterion, **Each Choice coverage**,
needs every partition of every input to be used at least once; it does not test combinations.

#### 4.2.2 Boundary value analysis (BVA)

BVA tests the **boundaries** of partitions, because developers often make errors exactly there: a boundary is placed
one step too high or too low, or forgotten. BVA can only be used for **ordered** partitions (numbers, dates, lengths).
The smallest and the largest value of a partition are its **boundary values**.

- **2-value BVA:** for each boundary value, test the boundary value and its **closest neighbour in the adjacent
  partition**.
- **3-value BVA:** for each boundary value, test the boundary value and **both of its neighbours**. It is more thorough
  and finds some defects that 2-value BVA misses.
- **Coverage** = boundary values (coverage items) exercised ÷ all identified coverage items, as a percentage.

Example: the parking garage again (valid range 1–24 hours, whole hours).

| | Lower boundary (1) | Upper boundary (24) | All test values |
|---|---|---|---|
| 2-value BVA | 0, 1 | 24, 25 | 0, 1, 24, 25 |
| 3-value BVA | 0, 1, 2 | 23, 24, 25 | 0, 1, 2, 23, 24, 25 |

Read the requirement carefully: words such as "at least", "more than", "up to", "below", "from … to …" decide on which
side a boundary value lies. A boundary that is placed on the wrong side (for example, `<` written instead of `<=`) is
found by a test **exactly on the boundary**.

EP and BVA are used together: EP finds the partitions, BVA tests their edges.

**Check yourself 7.** A password must be 8 to 16 characters long. Write the partitions for the length, and the 2-value and
3-value BVA test values for the boundaries of the valid partition. How many tests give 100% EP coverage?

#### 4.2.3 Decision table testing

Decision tables are used when the result depends on a **combination of conditions**, as in business rules.

- The **conditions** (inputs) and the **actions** (outputs) are the rows.
- Each **column** is a **rule**: one combination of condition values and its actions. Each column becomes a test case.
- Values are written as T/F (true/false), or with more values when a condition has more than two. A dash (–) means
  "does not matter"; such columns can be merged (a *collapsed* decision table).
- Columns that are impossible (infeasible) are removed.
- **Coverage items:** the columns (feasible rules). **Coverage** = exercised columns ÷ all feasible columns.

Example: a library lends a laptop only to registered students who have no overdue items; staff can always borrow.

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| **Condition:** user is staff | T | F | F | F |
| **Condition:** registered student | – | T | T | F |
| **Condition:** has overdue items | – | F | T | – |
| **Action:** lend the laptop | yes | yes | no | no |

Four tests (one for each rule) give 100% coverage. The strength of the technique is that it is systematic: it shows
combinations that would otherwise be forgotten, and it shows gaps and contradictions in the rules themselves.

#### 4.2.4 State transition testing

Some systems behave differently depending on their **state** and on the **events** that happen (for example a
turnstile, an order, a user account). Such behaviour is modelled with:

- a **state transition diagram**: states as circles, transitions as arrows labelled with the event (and the action);
- a **state transition table**: for each state and each event, the next state and the action. The table also shows
  the **invalid transitions** (events that are not allowed in a state), which the diagram does not show.

Example: a turnstile.

| Current state | Event | Next state | Action |
|---|---|---|---|
| Locked | coin | Unlocked | unlock |
| Locked | push | Locked | none |
| Unlocked | coin | Unlocked | none (return the coin) |
| Unlocked | push | Locked | lock |

A test case is a sequence of events, starting from a known state, with the expected states and actions. Coverage
criteria:

- **All states coverage:** every state is visited.
- **Valid transitions coverage** (0-switch coverage): every valid transition is exercised. It is the most common
  criterion and includes all states coverage.
- **All transitions coverage:** every valid transition is exercised, and every invalid transition is tried (and must be
  rejected correctly). It is the most thorough.

**Check yourself 8.** An online order can be *Created*, *Paid*, *Shipped* or *Cancelled*. A created order can be paid or
cancelled; a paid order can be shipped or cancelled; a shipped order cannot change. Write the state transition table,
and one invalid transition that a test should try.

#### Summary of the black-box techniques

| Technique | Coverage items | Best for |
|---|---|---|
| Equivalence partitioning | partitions | inputs or outputs with groups of values treated the same way |
| Boundary value analysis | boundary values (and neighbours) | ordered ranges where off-by-one errors are likely |
| Decision table testing | columns (rules) | combinations of conditions, business rules |
| State transition testing | states, transitions | systems whose behaviour depends on their state and on events |

### 4.3 White-box test techniques

White-box techniques derive tests from the code. This course covers the two most common ones.

#### 4.3.1 Statement testing and statement coverage

- **Coverage items:** the executable statements.
- **Statement coverage** = statements exercised by the tests ÷ all executable statements, as a percentage.
- 100% statement coverage means that every statement was executed at least once, so a defect in any statement had a
  chance to cause a failure.
- It is not enough: executing a statement does not always reveal its defect (for example, a division by zero fails
  only when the divisor is zero), and 100% statement coverage does not mean that every decision outcome was tested.

#### 4.3.2 Branch testing and branch coverage

- A **branch** is a transfer of control between two nodes of the control flow graph: unconditional (straight-line
  code) or conditional (an outcome of a decision, for example the true and the false outcome of an `if`).
- **Coverage items:** the branches.
- **Branch coverage** = branches exercised ÷ all branches, as a percentage.
- **Branch coverage subsumes statement coverage:** any test set with 100% branch coverage also has 100% statement
  coverage, but not the other way round.
- Even 100% branch coverage does not find every defect; some defects need a specific path through several decisions.

Example:

```python
def delivery_fee(weight_kg):
    fee = 10
    if weight_kg > 5:
        fee = fee + 5
    return fee
```

One test with `weight_kg = 7` executes every statement: **100% statement coverage**. But the `if` has two outcomes,
true and false, and only the true outcome was exercised: branch coverage is **not** 100%. A second test with
`weight_kg = 3` exercises the false outcome too. Only then is a defect on the false side (for example, a wrong fee for
light parcels) given a chance to be found.

#### 4.3.3 The value of white-box testing

- **Strength:** the whole implementation is taken into account, so defects can be found even when the specification
  is vague, outdated or incomplete. White-box techniques can also be used in static testing (for example, a dry run
  of the code).
- **Weakness:** if a requirement was never implemented, there is no code for it, and white-box testing cannot find
  this **defect of omission**. Black-box testing is needed for that.
- Black-box testing alone gives no measure of code coverage. White-box coverage gives an **objective** measure and
  shows where more tests are needed.

**Check yourself 9.** A test suite has 100% statement coverage and 100% branch coverage of a function, and all tests
pass. Give two reasons why the function can still contain a defect.

---

## 5. Managing the test activities

### 5.1.3 Entry criteria and exit criteria

- **Entry criteria** are the preconditions for starting an activity. Examples: people, tools, environments, test data,
  budget and time are available; the test basis and the test cases are available; the test object has a minimum
  quality (for example, all smoke tests pass). Starting without them makes the activity harder, slower, more
  expensive and riskier.
- **Exit criteria** say when an activity is finished. Examples: measures of thoroughness (coverage reached, number of
  unresolved defects, defect density, number of failed tests) and completion criteria (planned tests executed, static
  testing done, all defects reported, regression tests automated).
- Running out of time or budget can be an accepted exit criterion only if the stakeholders have reviewed and accepted
  the risk of releasing without more testing.
- In Agile development, entry criteria are called the **Definition of Ready** and exit criteria the **Definition of
  Done**.

### 5.1.5 Test case prioritization

Test cases are put in an order of execution. Common strategies:

- **Risk-based:** tests for the most important risks run first.
- **Coverage-based:** tests that reach the most coverage (for example statement coverage) run first.
- **Requirements-based:** tests for the most important requirements run first.

A lower-priority test may still run first if a higher-priority test depends on it, or if the resources for the
higher-priority test are not available.

### 5.2 Risk management

- A **risk** is a possible event or situation that would have a negative effect if it happens.
- A risk has two factors: its **likelihood** (how probable it is) and its **impact** (how much harm it does). Together
  they give the **risk level**: the higher the level, the more important it is to treat the risk.
- **Project risks** concern the project (delays, people, tools, suppliers); **product risks** concern the quality of
  the product (a function that does not work, poor performance, a security hole).
- Risk management has two main activities: **risk analysis** (identify the risks and assess them) and **risk control**
  (mitigate the risks and monitor them).
- **Risk-based testing** selects, prioritizes and manages the test activities according to risk analysis and risk
  control: more and earlier testing where the risk is higher.

**Check yourself 10.** In an online banking app, rate the likelihood and the impact of (a) a typo on the help page and
(b) a wrong balance after a transfer. Which one do you test first, and why?

### 5.5 Defect management

An established defect management process is essential, because finding defects is a main objective of testing. What
is reported is first an **anomaly**: after analysis it may turn out to be a real defect, or something else, for
example a **false positive** or a change request. The workflow takes each anomaly from discovery to closure: log it,
analyse and classify it, decide what to do (fix it, defer it, or keep the behaviour), and close the report. Defects
found by static testing are handled in a similar way.

A **defect report** has three goals: give the developers enough information to resolve the problem, give a way to
track the quality of the work product, and give ideas to improve the development and test process. A defect report
from dynamic testing usually contains:

- a unique identifier and a short title (summary);
- the date, the organization and the author;
- the test object and the test environment;
- the context (the test case, the test activity, the SDLC phase);
- a description that allows reproduction: the steps, logs, screenshots, recordings;
- **the expected results and the actual results**;
- the **severity** (the degree of impact) and the **priority** (how urgently it must be fixed);
- the status (open, deferred, duplicate, closed, rejected…) and references (for example, to the test case).

Severity and priority are different: a spelling mistake in the company name on the home page has low severity but
high priority; a crash in a rarely used admin report has high severity but may have lower priority.

#### False positives and false negatives

| | What happens | Typical causes | Consequence |
|---|---|---|---|
| **False positive** (false alarm) | a test reports a failure, but the test object is correct | a wrong expected result; a tolerance that is too tight; timing problems; wrong test data; a different test environment | time is wasted, and people stop trusting the tests |
| **False negative** | a test passes, but the test object has a defect | a weak or wrong expected result; missing test cases; expected results taken from the code (see the test oracle in 1.4) | the defect reaches the users |

When a false positive is found: analyse the anomaly, correct the **test** (not the test object), and close the report
as "not a defect". To learn how many defects the tests really find, the tests themselves can be checked, for example
by **planting known defects** in a copy of the test object and counting how many of them the tests detect.

**Check yourself 11.** A performance test fails every night at 02:00, but never during the day. The developers find
nothing wrong in the code. What could this be, and what would you check?

---

## 6. Test tools: benefits and risks of test automation (6.2)

**Benefits** of test automation:

- time saved on repetitive work: regression tests, re-entering test data, comparing expected and actual results,
  checking coding standards;
- fewer simple human errors, thanks to consistency and repeatability;
- more objective assessment (for example coverage), and measures that are too complex for humans;
- easier access to test information for management and reporting;
- shorter execution times: earlier defect detection, faster feedback, faster time to market;
- more time for testers to design new, deeper and more effective tests.

**Risks** of test automation:

- unrealistic expectations about what a tool can do;
- inaccurate estimates of the time, cost and effort to introduce a tool and to maintain the test scripts;
- using a tool where manual testing is more appropriate;
- **relying on a tool too much, and ignoring the need for human critical thinking**;
- dependency on a tool vendor, or on an open-source project that may be abandoned;
- a tool that does not fit the development platform, or does not meet regulatory or safety requirements.

The same benefits and risks apply to AI tools that write or run tests: they save time, but their output must be
checked against the test basis by a person (see the test oracle in 1.4).

**Check yourself 12.** A team automated 300 tests through the user interface. After every redesign of the screens, half of
them fail, although the application works. What kind of result is this, which risks of test automation does it show,
and what would you change?

---

## 7. Topics to read in the CTFL syllabus

These topics were mentioned in the course but are not explained in this text. Know what each one is, and be able to
explain it in one or two sentences, using the CTFL syllabus:

- 2.1.3 TDD, ATDD and BDD; 2.1.4 DevOps and continuous integration; 2.3 maintenance testing;
- 3.2 the review process, review roles and review types (informal review, walkthrough, technical review, inspection);
- 4.4 experience-based techniques (error guessing, exploratory testing, checklist-based testing);
- 4.5 collaboration-based approaches (user stories, acceptance criteria, ATDD);
- 5.1 the test plan, the test pyramid and the testing quadrants; 5.3 test monitoring, metrics and test reports;
  5.4 configuration management;
- 6.1 kinds of test tools.

---

Source: ISTQB® Certified Tester Foundation Level Syllabus v4.0.1, © International Software Testing Qualifications
Board (ISTQB®). ISTQB® is a registered trademark of the International Software Testing Qualifications Board.

© 2026 Prof. Dr. Vedat COŞKUN for the explanations, examples and exercises. This document is course material of
Software Testing and Quality Assurance (Istanbul Atlas University, Fall 2026), given to the enrolled students for use
in the course only. It may
not be copied, shared or published without written permission. You may give it to your AI assistant for your work in
this course. This notice covers this document, not the work that you make.

---
title: Test Design
parent: Test Analyst involvement
nav_order: 2
---

## Test Design

How should we test it?

During test design, the Test Analyst transforms **test conditions into test cases and other testware.**

> Test conditions → Test cases → Test data + Environment requirements

The way test design is performed and the required level of detail depend on the project context.

- Required coverage
- Product risks
- Test basis
- SDLC
- Test level
- Tester knowledge & experience
- Product complexity
- Available time
- Budget & tools

Depending on the context, the Test Analyst may design **high-level** or **low-level** test cases.

### High-level Test Case

Describes what should be tested without specifying every concrete input or execution step.

**Example**

Verify that a registered user can reset their password.

### Low-level Test Case

Provides concrete information such as preconditions, inputs, actions and expected results so that the test can be reproduced.

**Example**

Request a password reset for a registered account, open a valid reset link, enter a valid new password and verify that the old password is no longer accepted.

**Level of detail**

Experienced testers may work effectively with less detailed test cases. More detailed testware may be needed when reproducibility, traceability or support for less experienced testers is important.

The Test Analyst also identifies the required **test data** and **test environment requirements.**

Time, budget, available skills and tools may constrain test design. The goal is not to create as many test cases as possible, but to achieve appropriate coverage of the objectives and risks.

**Remember**

**Test design answers HOW to test.** Test conditions are transformed into test cases, test data requirements and environment requirements.

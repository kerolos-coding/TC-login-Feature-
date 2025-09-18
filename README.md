# Login Feature - Requirements and Test Design

This README documents the login feature requirements, input partitioning, boundary values (BVA), equivalence partitioning (EP), and the test matrix that yields the planned test cases.

---

## 🔑 Requirements

* **Username**

  * Must be at least **5 characters** long.
  * The **first character must be an uppercase letter**.

* **Password**

  * Length must be between **8 and 12 characters** (inclusive).
  * Must contain at least:

    * **1 Uppercase letter (1UP)**
    * **1 Special character (1SP)**
    * **1 Number (1NO)**
  * Example: `P@ssw0rd`

* **Error message**

  * If credentials are incorrect, the system should show:

    > `Incorrect user name & Password`

---

## ✅ Partitioning & Values

### Username

* **Valid partition**: Length ≥ 5 **and** first character uppercase.
* **Invalid partitions**:

  * Length < 5.
  * First character lowercase.

### Password

* **Boundary Value Analysis (BVA)**

  * 7 characters — **Invalid** (below minimum)
  * 8 characters — **Valid** (minimum)
  * Between 9 and 11 characters — **Valid**
  * 12 characters — **Valid** (maximum)
  * 13 characters — **Invalid** (above maximum)

* **Equivalence Partitioning (EP)**

  * **Valid partition**: Contains **1UP + 1SP + 1NO** and length within \[8,12].
  * **Invalid partitions**: Missing any one of the three required character-types (missing uppercase, missing special, or missing number), or outside length bounds.

---

## 🧪 Test Matrix (Design Overview)

Using a combination of username partitions and password partitions (including BVA and EP), the test matrix was prepared as follows:

* **Valid Username + Valid Passwords**: 1 username × 3 valid password variants = **3 test cases**.
* **Invalid Username (2 variants) × 6 Password Variants (decision coverage)**: 2 × 6 = **12 test cases**.
* **Invalid Passwords (5 variants) with 1 valid username**: 1 × 5 = **5 test cases**.

**Total (core)**: 3 + 12 + 5 = **20 test cases**.

Additionally, **Exploratory / Experience-based** test cases were added to cover realistic and security-related scenarios such as empty fields, SQL injection attempts, leading/trailing spaces, Caps Lock mistakes, extremely long usernames, and Unicode/special characters. These add **6 more** test cases, bringing the file to a total of **26 test cases**.

---

## Notes & Recommendations

* The expected error message for all negative tests should be the single unified message: `Incorrect user name & Password`.
* Consider adding the following columns to the test case spreadsheet for test execution: `Actual Result`, `Status (Pass/Fail)`, and `Comments`.
* For automation, a subset of high-priority test cases (positive logins, boundary password lengths, and common negative cases) can be converted to Selenium or Playwright scripts.

---

## Summary

This document outlines the requirements and the test design approach used to produce the planned test cases for the login feature. The partitions, BVA, and decision coverage strategy ensure thorough coverage of both functional and common edge-case scenarios.

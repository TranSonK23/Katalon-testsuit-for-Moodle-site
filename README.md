# Katalon Testsuit for Moodle Site

A Katalon Studio automated testing project for validating the **Post/Reply Forum** functionality in a Moodle demo website.

This repository contains multiple black-box testing techniques implemented as Katalon Recorder test suites, along with a testcase template document for manual test documentation and reporting.

---

## Repository Structure

```text
Katalon-testsuit-for-Moodle-site/
│
├── BVA_PostReplyForum.krecorder
├── DT_PostReplyForum.krecorder
├── ECP_PostReplyForum.krecorder
├── TC_PostReplyForum.krecorder
├── Testcase-template.xlsx
```

### Files Description

| File                           | Description                                                        |
| ------------------------------ | ------------------------------------------------------------------ |
| `BVA_PostReplyForum.krecorder` | Boundary Value Analysis test cases for forum post/reply validation |
| `DT_PostReplyForum.krecorder`  | Decision Table testing scenarios                                   |
| `ECP_PostReplyForum.krecorder` | Equivalence Class Partitioning test cases                          |
| `TC_PostReplyForum.krecorder`  | General test case execution flow                                   |
| `Testcase-template.xlsx`       | Template for writing and documenting software test cases           |

---

## Testing Scope

The test suites focus on validating Moodle forum functionalities, including:

* Creating forum posts
* Replying to forum discussions
* Input validation
* Error handling
* User interaction behavior

---

## Testing Techniques Used

### 1. Boundary Value Analysis (BVA)

Used to verify system behavior at input boundaries.

Examples:

* Minimum character limits
* Maximum character limits
* Empty input validation

---

### 2. Equivalence Class Partitioning (ECP)

Groups input data into valid and invalid partitions to reduce redundant test cases.

Examples:

* Valid post content
* Invalid empty replies
* Unsupported input formats

---

### 3. Decision Table Testing (DT)

Used to validate combinations of conditions and expected system actions.

Examples:

* Valid/invalid reply content


---

## Requirements

Before running the test suites, ensure the following are installed:

* [Katalon Studio]
* Google Chrome or another supported browser
* Katalon Recorder extension (if using `.krecorder` files)
* Access to the Moodle demo website

---

## How to Run

### Using Katalon Recorder

1. Install the Katalon Recorder browser extension
2. Clone this repository:

```bash
git clone https://github.com/TranSonK23/Katalon-testsuit-for-Moodle-site.git
```

3. Open Katalon Recorder
4. Import the `.krecorder` file
5. Configure the target Moodle URL
6. Run the test suite

---

## Example Test Objectives

* Verify forum post submission succeeds with valid input
* Verify error messages appear for empty replies
* Validate character limit restrictions
* Ensure unauthorized users cannot post/reply
* Validate system response consistency

---

## Educational Purpose

This repository is intended for:

* Software Testing coursework
* QA practice
* Demonstrating black-box testing techniques
* Learning Katalon automation basics

---

## Author

Developed by TranSonK23.

GitHub Repository:

[Katalon-testsuit-for-Moodle-site](https://github.com/TranSonK23/Katalon-testsuit-for-Moodle-site?utm_source=chatgpt.com)

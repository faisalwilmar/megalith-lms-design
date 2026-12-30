# LMS PRD: Overview

| Item | Value |
|---|---|
| Version | 1.1 |
| Status | Final |
| Date | 30 December 2026 |
| Source product | Frappe Learning, <https://docs.frappe.io/learning> |
| Coverage | All 40 sidebar pages read. 25 are older copies (see `03-nfr-and-decisions.md`, section 7). |
| Writing style | Based on ASD-STE100 |

## 1. Purpose

This document gives the requirements for a new Learning Management System (LMS).
The new LMS must give the functions of Frappe Learning.
The team will build it with a different technology stack.
The unique business functions are in `04-assessment-scoring.md`.

## 2. Goals

1. Give all user functions of the source product.
2. Keep the design open for business-specific functions.
3. Make examination scoring of English essays easier. This is the first priority.
4. Support a university with approximately 20,000 active students.
5. Stay stable during examinations.

## 3. Out of scope for this version

- Data migration from Frappe Learning.
- Functions that only belong to Frappe Cloud (billing, marketplace, domains).
- The installation methods of the source product (Frappe Cloud, install script, Bench).
- The Frappe Desk administration interface. The new LMS must supply the necessary administration screens in its portal.

## 4. Terms

| Term | Definition |
|---|---|
| Course | A set of learning material. It contains chapters. |
| Chapter | A group of lessons. |
| Lesson | One unit of content in a chapter. |
| Batch | A group of students who take one or more courses on one schedule. |
| Program | A list of courses that makes a learning path. |
| Enrollment | The record that connects a student to a course, batch, or program. |
| Assessment | A quiz, an assignment, or a programming exercise. |
| Quiz | A set of questions with its settings. It can be standalone. |
| Attempt | One try of a student at a quiz. |
| Teacher | A user with the Course Creator or Evaluator role. |
| Staff | A teacher or Moderator who has permission for the item. |
| Submission | One answer set that a student sends for an assessment. |
| SCORM | A standard package format for course content. |
| Subject, maker, assessor | See `04-assessment-scoring.md`, section 2. |
| Evaluation | A one-to-one session in which an evaluator examines the work of a student. |

## 5. Users and roles

A user can have more than one role.
Each new user gets the Student role automatically.

| Role | Main work |
|---|---|
| Guest | Sees the course and batch lists, if guest access is on. |
| Student | Learns, does assessments, books evaluations, gets certificates. |
| Course Creator | Makes courses, assessments, and programs. |
| Evaluator | Manages batches, gives grades, does evaluations. |
| Moderator | Manages the full portal. |
| System Administrator | Manages system settings and integrations. |

### 5.1 Permission summary

| Action | Student | Course Creator | Evaluator | Moderator |
|---|---|---|---|---|
| Browse published content | Yes | Yes | Yes | Yes |
| Create a course | No | Yes | No | Yes |
| Edit a course | No | Own courses | No | All |
| Publish a course | No | No | No | Yes |
| Create a batch | No | No | Yes | Yes |
| Manage a batch | No | As instructor or course evaluator | As instructor or course evaluator | All |
| Schedule a live class | No | As batch instructor | As batch instructor | All |
| Enroll students in a course | No | As course instructor | As course instructor | All |
| Create a quiz, assignment, or exercise | No | Yes | Yes | Yes |
| Create a program | No | Yes | No | Yes |
| Score manual answers | No | By assessor policy | By assessor policy | Only in their subject |
| Finalize, publish, and hide a quiz | No | As maker | As maker | As maker |
| Release quiz results | No | As maker | As maker | As maker |
| Give extra time | No | As maker | As maker | All |
| Assign answers manually | No | No | No | Yes |
| Manage users and settings | No | No | No | Yes |

Note: Assessor permission comes from the assessor policy and the subject of the teacher. See file 04.

## 6. Documents

| File | Content |
|---|---|
| `01-overview.md` | Purpose, terms, and roles |
| `02-functional-requirements.md` | Functions of the source product, with changes |
| `03-nfr-and-decisions.md` | Quality requirements, decisions, phase plan, and source coverage |
| `04-assessment-scoring.md` | Unique business functions |
| `05-development-and-release-plan.md` | Increments, releases, gates, and success measures |

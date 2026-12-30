# LMS PRD: Functional Requirements

Each requirement uses "must".
Where this file and `04-assessment-scoring.md` do not agree, file 04 has priority.

- ‡ The section uses at least one older stored copy of a source page. The current product can be different.

## 1. Accounts and users (USR)

| ID | Requirement |
|---|---|
| USR-01 | A visitor must be able to make an account. |
| USR-02 | A Moderator must be able to disable self sign-up. |
| USR-03 | The sign-up page must show custom consent text, if the Moderator adds it. |
| USR-04 | The system must ask for a user category at sign-up, if this option is on. |
| USR-05 | A Moderator must be able to add a user. The first name and email are mandatory. |
| USR-06 | Optional user fields are: last name, username, phone, mobile number, location, and biography. |
| USR-07 | The system must send a welcome email with a link to set the password. |
| USR-08 | A Moderator must be able to add and remove roles. |
| USR-09 | A Moderator must be able to search users by name or email, and filter them by role. |
| USR-10 | A Moderator must be able to delete a user permanently, after a confirmation. A user with score history can only be disabled (TRC-05). |
| USR-11 | A user must not be able to delete their own account or the main administrator account. |
| USR-12 | Each user must have a public profile. The profile can have a cover image. |
| USR-13 | A user must be able to select their language in the profile. |
| USR-14 | A user must be able to select light, dark, or system color mode. |

## 2. Portal and settings (SET) ‡

| ID | Requirement |
|---|---|
| SET-01 | A Moderator must be able to turn guest access on or off. |
| SET-02 | A Moderator must be able to set the brand name, logo, and favicon. |
| SET-03 | A Moderator must be able to show or hide each sidebar link. |
| SET-04 | A Moderator must be able to add custom pages to the sidebar. |
| SET-05 | The system must show a "Contact Us" link, if a contact email or URL exists. |
| SET-06 | A Moderator must be able to set the default search description and share image. |
| SET-07 | The System Administrator must be able to set the system language and time zone. |
| SET-08 | The text direction must be Auto, Left to Right, or Right to Left. |
| SET-09 | Use the language of the user. If none is selected, use the system language. Guests see the system language. |
| SET-10 | A Moderator must be able to create, rename, and delete categories. |
| SET-11 | Users must be able to filter course and batch lists by category. |
| SET-12 | The portal must work on a phone, and users must be able to install it as an app. A Moderator can disable installation. |
| SET-13 | The portal must show a setup checklist to Moderators. |
| SET-14 | A Moderator must be able to remove the sample data. |
| SET-15 | The portal must have a keyboard command menu (Ctrl+K or Cmd+K). |
| SET-16 | Each settings panel must have its own URL. |
| SET-17 | The system must warn the user before it discards unsaved changes. |
| SET-18 | The administrator must be able to change the portal base path. The source default is `/lms`, set in a server file. |
| SET-19 | Auto text direction must use right to left for Arabic, Persian, Hebrew, and Pashto. |
| SET-20 | Translate the portal buttons, labels, and messages. Course content stays in the language of the author. |
| SET-21 | On a phone, show a bottom tab bar: Home, Courses, Batches, Programs, and You. Hide disabled links. |
| SET-22 | Settings and the command menu are not available on a phone. |
| SET-23 | The installed phone app must use the brand name and a square logo. |
| SET-24 | Authors must be able to change between instructor view and student view. |
| SET-25 | The portal must supply a help center. |
| SET-26 | A new installation must have a setup wizard that collects country, name, email, and password. It creates the administrator account. |

## 3. Courses (CRS) ‡

| ID | Requirement |
|---|---|
| CRS-01 | A Course Creator or Moderator must be able to create a course. |
| CRS-02 | Mandatory fields are: title, short introduction, description, instructors, and card color. |
| CRS-03 | Optional fields are: category, tags, image, preview video, related courses, publish date, and search metadata. |
| CRS-04 | A course can have the flags Published, Upcoming, and Featured. |
| CRS-05 | Only a Moderator must be able to publish a course. |
| CRS-06 | A course must have a setting that permits or prevents self-enrollment. |
| CRS-07 | A course can force students to complete lessons in sequence. |
| CRS-08 | A course can give a completion certificate. |
| CRS-09 | A course can be paid, or can have a paid certificate. Both need an amount and a currency. |
| CRS-10 | A paid certificate also needs an evaluator and a time zone. |
| CRS-11 | A course must have these views: Overview, Dashboard, Content editor, and Settings. |
| CRS-12 | The author must be able to add, edit, and delete courses, chapters, and lessons, after a confirmation. |
| CRS-13 | The author must be able to see a lesson as a student sees it. |
| CRS-14 | Later phase: the author must be able to upload a SCORM ZIP file as a chapter. This chapter cannot contain lessons. |
| CRS-15 | Users must be able to import course metadata from Excel, CSV, or Google Sheets. |
| CRS-16 | The import must supply templates (all fields, mandatory fields, custom fields). |
| CRS-17 | The import must let users map columns, review data, and see the result for each row. |
| CRS-18 | Course instructors and Moderators must be able to export a course to a ZIP file. |
| CRS-19 | Users copy a course by export and import. |
| CRS-20 | Students must be able to rate and review a course. |
| CRS-21 | Moderators and Course Creators must be able to import a course ZIP file. |
| CRS-22 | A course can have a preview video (YouTube link). Guests can watch it on the course page before enrollment. |

Export and import rules:

- The ZIP file holds course details, settings, chapters, lessons, assessments, uploaded files, the thumbnail, instructors, and the evaluator.
- It does not hold SCORM packages, enrollments, progress, reviews, or certificates.
- The imported course keeps the published state of the original.
- If an assessment already exists on the site, both courses use the same one.
- An import by a Moderator creates missing instructor accounts. An import by a Course Creator does not.

## 4. Lesson content (LSN) ‡

| ID | Requirement |
|---|---|
| LSN-01 | The lesson editor must support formatted text and content blocks. |
| LSN-02 | Uploaded images must support JPG, JPEG, and PNG. |
| LSN-03 | Uploaded video must support MP4 and MOV. |
| LSN-04 | Uploaded audio must support MP3, WAV, OGG, M4A, and AAC. The player must have a speed control. |
| LSN-05 | The system must show PDF files in the lesson. |
| LSN-06 | Only users who can open the lesson must be able to get its uploaded files. |
| LSN-07 | A pasted link must change into an embedded block for the sources below. |
| LSN-08 | An uploaded video can contain quizzes inside the video. |
| LSN-09 | A lesson can contain a quiz, an assignment, or a programming exercise. |
| LSN-10 | The editor must have heading blocks and a code block that does not run the code. |
| LSN-11 | An author can let guests see a lesson as a preview. |
| LSN-12 | A lesson can have instructor notes. Students must not see them. |
| LSN-13 | The quiz block must show question count, time limit, pass mark, and attempts. |
| LSN-14 | An author must be able to create a quiz from the lesson editor. |
| LSN-15 | An author must be able to filter the assignment list by course. |
| LSN-16 | The editor must open its block menu with a + button or the / key. |
| LSN-17 | Google Docs, Sheets, and Slides embeds use the sharing permissions of Google. Slides keep their navigation controls. |

Sources for LSN-07:

- Video: YouTube, Vimeo, Bunny Stream, Cloudflare Stream, Aparat.
- Documents: Google Drive, Docs, Sheets, and Slides.
- Code: CodeSandbox, CodePen, GitHub Gist. The shared item must be public.
- Media: direct image links, Cloudflare Images, direct audio links.

## 5. Enrollment and progress

### 5.1 Enrollment (ENR)

| ID | Requirement |
|---|---|
| ENR-01 | A student must be able to enroll in a course that permits self-enrollment. |
| ENR-02 | Moderators and course instructors must be able to enroll students in a course. |
| ENR-03 | Staff with batch permission must be able to enroll students in a batch. |
| ENR-04 | Staff must be able to enroll up to 50 users in one operation, by search or by a pasted email list. |
| ENR-05 | Only existing users can be enrolled. Do not show users who are already enrolled. |
| ENR-06 | If some enrollments fail, show the reason and keep those students in the dialog. |
| ENR-07 | Do not exceed the seat count of a batch. |
| ENR-08 | Staff must be able to remove one or more students. |
| ENR-09 | Enrollment in a batch must enroll the student in all courses of the batch. |
| ENR-10 | For paid items, staff must be able to record a payment during enrollment. This option is on by default. |
| ENR-11 | The payment record needs amount, currency, and billing address. Source and phone are optional. |
| ENR-12 | Staff must be able to apply details to all students, or to selected students. |
| ENR-13 | Staff must be able to link an existing payment. |
| ENR-14 | Staff must be able to add a paid certificate to a new or existing student of a free course. |
| ENR-15 | Staff must be able to enroll students directly in a standalone quiz, up to 50 in one operation. |

### 5.2 Progress (PRG) ‡

| ID | Requirement |
|---|---|
| PRG-04 | A text or image lesson must complete after a set time. The default is 30 seconds. |
| PRG-05 | A video lesson must complete when the student watches the video to the end. |
| PRG-06 | A Cloudflare Stream lesson must complete on time, because the source cannot track this video. |
| PRG-07 | A Moderator must be able to prevent video skips. |
| PRG-08 | A Moderator must be able to set which items a student must complete or pass. |
| PRG-09 | If the setting requires it, a lesson with a quiz must complete only when the student passes. |
| PRG-10 | If the setting requires it, a lesson with an assignment must complete only after a submission. |
| PRG-11 | If the setting requires it, a lesson with an exercise must complete only when the code passes. |
| PRG-12 | Course progress = completed lessons / total lessons, as a percentage. |
| PRG-13 | Program progress = the average progress of its courses. |
| PRG-14 | The system must track progress only for enrolled users. |
| PRG-15 | Program completion can give a program certificate. Verify this function on the live source. |

## 6. Batches (BAT)

### 6.1 Create and configure

| ID | Requirement |
|---|---|
| BAT-01 | A Moderator or Evaluator must be able to create a batch. |
| BAT-02 | Batch fields: title, description, details, category, medium (online or offline), instructors, preview video. |
| BAT-03 | A batch must have start and end dates, session start and end times, and a time zone. |
| BAT-04 | The end date must not be before the start date. The end time must be after the start time. |
| BAT-05 | A batch can have a seat count. The value 0 means no limit. |
| BAT-06 | The seat count must not be less than the number of enrolled students. |
| BAT-07 | Instructors must have the Course Creator or Evaluator role. |
| BAT-08 | Only batch instructors and Moderators can change the instructor list. |
| BAT-09 | A batch can permit self-enrollment. |
| BAT-10 | A batch can be paid, with an amount and a currency. |
| BAT-11 | A batch can give certificates. |
| BAT-12 | A batch can use evaluations. The evaluation end date must not be before the batch end date. |
| BAT-13 | A batch can have its own confirmation email template. |
| BAT-14 | A batch must have meta description, keywords, and share image. |
| BAT-15 | Staff must be able to import many batches from a data file. |
| BAT-16 | Save settings automatically. Show an indicator while changes are not saved. |

### 6.2 Content, publication, and deletion

| ID | Requirement |
|---|---|
| BAT-20 | Staff must be able to add courses. Each course can have its own evaluator. |
| BAT-21 | A Course Creator can add only courses that they teach. |
| BAT-22 | Staff must be able to add quizzes, assignments, and programming exercises. |
| BAT-23 | A new batch is not published. Staff must be able to publish and unpublish it. |
| BAT-24 | Staff must be able to delete a batch. Delete its related records, but keep issued certificates. |
| BAT-25 | A batch with a payment record must not be deleted. |

### 6.3 Batch page and student experience

| ID | Requirement |
|---|---|
| BAT-30 | Tabs: Overview, Dashboard, Classes, Announcements, Discussions, and Settings (staff only). |
| BAT-31 | Users who are not enrolled see only the overview and the enrollment card. |
| BAT-32 | List published batches that have not started as "Upcoming". Show "Enrolled" to students. |
| BAT-33 | The card must show dates, time, time zone, and remaining seats or "Sold Out". |
| BAT-34 | Show "Register Now" for paid batches, "Enroll Now" for self-enrollment, or a contact message. |
| BAT-35 | Close student enrollment when the batch starts. Staff can still enroll students. |
| BAT-36 | Send a confirmation email on enrollment, and a reminder one day before the start. |
| BAT-37 | Staff must be able to send announcements (subject, reply-to, text) and see the history. |
| BAT-38 | A batch must have one discussion board for questions and replies. |
| BAT-39 | Students must see course progress, assessment status or score, and upcoming evaluations. |
| BAT-40 | Students must be able to rate content, instructors, and value, and add a comment. |

## 7. Live classes (LIV) ‡

| ID | Requirement |
|---|---|
| LIV-01 | Staff must be able to schedule a live class for a batch with Zoom or Google Meet. |
| LIV-02 | The system must send a calendar invite to all batch students. |
| LIV-03 | The batch page must list the next classes and let students join. |
| LIV-04 | Zoom classes must support automatic recording, if the Zoom account permits it. |
| LIV-05 | The system must record attendance for Zoom classes. |
| LIV-06 | Administrators must be able to connect more than one Zoom account. |
| LIV-07 | Each batch must have a conferencing provider and account. |
| LIV-08 | Only batch instructors and Moderators can schedule a live class. |

## 8. Programs (PGM) ‡

| ID | Requirement |
|---|---|
| PGM-01 | A user with permission must be able to create a program and add courses. |
| PGM-02 | A program can force students to complete courses in sequence. |
| PGM-03 | Students must be able to self-enroll in a published program. |
| PGM-04 | Instructors must be able to enroll students in a private program. |
| PGM-05 | Students must see the course sequence and their progress. |
| PGM-06 | Instructors must see a progress summary for each program. |

## 9. Quizzes (QZ)

### 9.1 Settings ‡

| ID | Requirement |
|---|---|
| QZ-01 | A quiz must have a unique name and a passing percentage. |
| QZ-02 | A quiz can limit attempts. The value 0 means no limit. |
| QZ-03 | A quiz must have an exam duration of more than 0 minutes. |
| QZ-04 | A quiz can show answers after each question, during the attempt. The default is off. |
| QZ-05 | A quiz can show the history of earlier attempts. Show scores only after release. |
| QZ-06 | A quiz can put questions in random order. |
| QZ-07 | With random order, a quiz can show only a set number of questions. |
| QZ-08 | A quiz can give a penalty for a wrong answer to an automatic question (WGT-07). |

### 9.1a Exam time window

| ID | Requirement |
|---|---|
| QZ-50 | A quiz must have an open time and a close time, with date, time, and time zone. |
| QZ-51 | The close time must be after the open time. |
| QZ-52 | Students can start an attempt only between the open time and the close time. |
| QZ-53 | The attempt ends at the earlier of: start time + duration, or the close time. |
| QZ-54 | Before the start, warn the student if the time to the close time is less than the duration. |
| QZ-55 | Use the server time for all checks. The clock of the student device must have no effect. |
| QZ-56 | The countdown continues when the student closes the page or loses the network. |
| QZ-57 | At the end time, the server must submit the saved answers, although the student is offline. |
| QZ-58 | Warn the teacher if the duration is longer than the time window. |
| QZ-59 | Staff must be able to give extra time to one student. A reason is mandatory. |
| QZ-60 | Extra time can end after the close time. It applies only to that student. |
| QZ-61 | Keep a history record: who, when, minutes, and reason. |
| QZ-62 | Staff can open an attempt again if the system submitted it at the end time. Keep the saved answers. |
| QZ-63 | If proctoring is on, the PRC rules about leaving the page apply. |

Example: the quiz closes at 10:00 and the duration is 60 minutes.
A student who starts at 09:30 has 30 minutes.

### 9.1b Automatic display

These rules apply to automatic questions.

| ID | Requirement |
|---|---|
| QZ-70 | Each quiz must have the setting "Show score automatically": on or off. The default is off. |
| QZ-71 | Each quiz must have the setting "Show correct answers automatically": on or off. The default is off. |
| QZ-72 | The two settings are independent. They operate when the student submits. |
| QZ-73 | If the quiz also has manual questions, show only the automatic part and mark it "Not final". |
| QZ-74 | If "Show correct answers" is off, the maker can select to show them at release. |
| QZ-75 | If answers show while the quiz is open, warn the maker that students can share them. |

### 9.2 Question types and scores

| ID | Type | Score rule |
|---|---|---|
| QZ-10 | Single choice | 100% for the correct option. |
| QZ-11 | Multiple choice | 100% only for all correct options and no wrong option. |
| QZ-12 | Short text input | 100% if the answer is more than 85% similar to an accepted answer. |
| QZ-13 | Open-ended (formatted text and images) | A teacher gives a score. See `04-assessment-scoring.md`. |

- QZ-14: An author must be able to give an explanation for each choice option.
- QZ-15: The total score must not be less than zero.
- The score rules give the answer percentage. Question weights give the final score (WGT).

### 9.3 Student flow

| ID | Requirement |
|---|---|
| QZ-20 | Before the start, show the open time, close time, duration, question count, pass mark, remaining attempts, and rules. |
| QZ-21 | Show the question number, weight, and countdown. |
| QZ-22 | Change the countdown to amber at 25% of time, and to red at 10%. |
| QZ-23 | If answers are hidden, let students move freely and mark questions for review. |
| QZ-24 | Before submission, show the count of answered and unanswered questions. |
| QZ-25 | If answers show, let students check one question at a time, without a return to earlier questions. |
| QZ-26 | Submit automatically when the time ends. |
| QZ-27 | A page close or refresh must not submit the quiz. The student can continue while time remains. A quiz setting can turn on submission at page close. The default is off. |
| QZ-28 | Show pass or fail, score, and correct, wrong, and unanswered counts as QZ-70 or release permits. Show remaining attempts. |
| QZ-29 | Send a notification to the student when the results are released. |
| QZ-30 | Users must be able to open a quiz from a lesson or from a direct link. |
| QZ-31 | A quiz can be standalone, without a course or a subject. |
| QZ-32 | Only enrolled students can start a standalone quiz. |
| QZ-33 | A quiz has a status: draft, finalized, published, or hidden. See QST in file 04. |

### 9.4 Review and grades

| ID | Requirement |
|---|---|
| QZ-40 | Save each attempt as a submission. |
| QZ-41 | Staff must be able to filter submissions by quiz, student, or course. Staff can delete only a submission without a manual score. |
| QZ-42 | Eligible teachers must be able to score open-ended answers. See ASR and WGT in file 04. |
| QZ-43 | Staff must not be able to change automatic marks on this screen. |
| QZ-44 | A user must not be able to grade their own submission. |
| QZ-45 | After a grade change, calculate the score and lesson progress again. |
| QZ-46 | If a released result changes, notify the student. |
| QZ-47 | If the lesson also has a mandatory video, complete the lesson at the next visit of the student. |
| QZ-48 | For open-ended questions, tell the student that a teacher will give the score. |

## 10. Proctored quizzes (PRC)

| ID | Requirement |
|---|---|
| PRC-01 | A quiz can have proctoring, with a maximum violation count. The default is 3. |
| PRC-02 | The student can start only when the camera sees exactly one face. |
| PRC-03 | Face detection must operate on the student's device. |
| PRC-04 | A tab change or a minimized window must be a violation immediately. |
| PRC-05 | Loss of window focus for 10 seconds must be a violation. |
| PRC-06 | Check the camera every 2 seconds. No face, or more than one face, must first give a warning. |
| PRC-07 | If the camera problem continues for 10 seconds, record a violation. Repeat every 10 seconds. |
| PRC-08 | A disconnected camera must be a violation immediately. |
| PRC-09 | At the maximum count, submit the quiz and remove the retry button. |
| PRC-10 | If the student leaves the page, submit the quiz. Ask first for links inside the portal. |
| PRC-11 | Save a camera image for each event, to a maximum of 40 per attempt. |
| PRC-12 | Keep images private. Only the student and the reviewers can see them. |
| PRC-13 | Show the event log to the student and to the reviewers. |

## 11. Assignments (ASG) ‡

| ID | Requirement |
|---|---|
| ASG-01 | An assignment must have a title, a submission type, and a question. |
| ASG-02 | Submission types: PDF, image, document, URL, text, and audio recording. |
| ASG-03 | Staff must see all submissions for an assignment. |
| ASG-04 | Eligible teachers must be able to give a score and feedback with a scoring guide. See file 04. |
| ASG-05 | Users must be able to add assignments to courses and batches. |

## 12. Programming exercises (COD) ‡

| ID | Requirement |
|---|---|
| COD-01 | An exercise must have a title, language, problem statement, and test cases. |
| COD-02 | Each test case must have an input and an expected output. |
| COD-03 | Students must write and run code in the browser. |
| COD-04 | The system must grade the code automatically. |
| COD-05 | Instructors must see all submissions. |
| COD-06 | A Moderator must be able to set the address of the code execution server. |
| COD-07 | Run code in isolated containers and send the output to the browser as it occurs. |
| COD-08 | Support Python, Go, Rust, and JavaScript. These are the runtimes in the source engine guide. |

## 13. Evaluations (EVL)

| ID | Requirement |
|---|---|
| EVL-01 | Use evaluations for batches with evaluation on, and for free courses with a paid certificate. |
| EVL-02 | Only a user with the Evaluator role can be an evaluator. |
| EVL-03 | Evaluators must be able to set weekly time slots and time off. |
| EVL-04 | Evaluators must be able to connect a Google Calendar. |
| EVL-05 | Evaluators must see a weekly schedule. Moderators can see it too. |
| EVL-06 | Offer slots for the next 60 days, or to the batch evaluation end date if it is earlier. |
| EVL-07 | Do not offer booked, past, or time-off slots. |
| EVL-08 | A student can have only one open booking for each course. |
| EVL-09 | A student can cancel a booking until the day before it. |
| EVL-10 | Send an email to the student and evaluator. Add a meeting link if a calendar is connected. |
| EVL-11 | The evaluator must record a rating, a summary, and a status: Pending, In Progress, Pass, or Fail. |
| EVL-12 | After a Pass, the evaluator must be able to issue a certificate. |
| EVL-13 | Mark a booking as completed after its time. |

## 14. Certificates (CER) ‡

| ID | Requirement |
|---|---|
| CER-01 | Issue a certificate automatically on course completion, if this option is on. |
| CER-02 | Instructors must be able to issue a certificate manually. |
| CER-03 | Staff must be able to issue certificates for a full batch. |
| CER-04 | A certificate must have a template, issue date, optional expiry date, and published flag. |
| CER-05 | Administrators must be able to create custom templates. |
| CER-06 | Show published certificates on the profile, course page, and certifications page. |
| CER-07 | Send a certificate email from a selectable template. |

## 15. Payments (PAY) ‡

| ID | Requirement |
|---|---|
| PAY-01 | Users must be able to pay for a course, a batch, or a certificate. |
| PAY-02 | The source supports Razorpay, Stripe, PayPal, Braintree, GoCardless, M-Pesa, and Paytm. |
| PAY-03 | A Moderator must be able to set the default currency and payment gateway. |
| PAY-04 | The system can show a USD equivalent amount, with optional rounding. |
| PAY-05 | The system can apply GST for India. |
| PAY-06 | The system must send payment reminders, if this option is on. |
| PAY-07 | A Moderator must see all transactions. |
| PAY-08 | A Moderator must be able to create discount coupons. |

## 16. Badges (BDG) ‡

| ID | Requirement |
|---|---|
| BDG-01 | A badge must have a title, description, and image. |
| BDG-02 | Rules must start on a new record, on a value change, or by automatic assignment. |
| BDG-03 | Rules must support a condition, for example "quiz score is 100%". |
| BDG-04 | A badge can be given only one time. |
| BDG-05 | A Moderator must be able to give a badge manually and see all assignments. |

Note: The source uses internal record names and code-like conditions. The new LMS must use a simple rule form.

## 17. Job board (JOB) ‡

| ID | Requirement |
|---|---|
| JOB-01 | Users must be able to see job listings. |
| JOB-02 | Moderators must be able to post jobs. A setting can permit all users to post. |
| JOB-03 | Job fields: title, city, country, type, work mode, company name, email, website, logo, and description. |
| JOB-04 | Job types: Full Time, Part Time, Contract, Freelance. |
| JOB-05 | Work modes: Remote, On-site, Hybrid. |

## 18. Dashboards and reports (ANL)

| ID | Requirement |
|---|---|
| ANL-01 | Course dashboard: enrolled, active in 7 days, completion rate, and certified. |
| ANL-02 | Show the monthly change and recent trend for each course card. |
| ANL-03 | Show student progress, last activity, and payment status (paid courses). |
| ANL-04 | Staff must be able to view details, send a reminder, or remove a student. |
| ANL-05 | Show ratings, completion stages, completion for each lesson, and 12 weeks of activity. |
| ANL-06 | Batch dashboard: students, on track, at risk, and certified. |
| ANL-07 | "At risk" means low attendance, or no activity for 14 days or more. |
| ANL-08 | Show attendance for each live class, and student feedback. |
| ANL-09 | Export dashboards to Excel, PDF, or image, for a selected time range. |
| ANL-10 | Site statistics: courses, sign-ups, enrollments, completions, and certificates, with charts. |
| ANL-11 | Show video statistics. The source names this function but does not define it. Define it before development. |

## 19. Notifications and email (NTF)

| ID | Requirement |
|---|---|
| NTF-01 | Send email and in-app notifications. |
| NTF-02 | Notify members of new courses and batches by email, in-app, or not at all. |
| NTF-03 | A Moderator must be able to add email accounts and select the default accounts. |
| NTF-04 | Account types: Gmail, Outlook.com, SendGrid, SparkPost, Yahoo, Yandex, and custom. |
| NTF-05 | A Moderator must be able to edit email templates (name, subject, content, optional HTML). |

## 20. Integrations (INT)

| ID | Integration | Use |
|---|---|---|
| INT-01 | Google Calendar and Google Meet | Live classes and evaluations. |
| INT-02 | Zoom | Live classes and attendance. |
| INT-03 | Payment gateways | Paid content. |
| INT-04 | Email providers | Messages. |
| INT-05 | Code execution server | Programming exercises. |
| INT-06 | Unsplash | Profile cover images. |
| INT-07 | Raven (chat) | Chat channels for batches, courses, paid students, or instructors. |

INT-07 rule: add members when they enroll, and remove them when they leave.
The source for this rule is the Frappe product page, not the documentation.

## 21. Gradebook (GRB)

| ID | Requirement |
|---|---|
| GRB-01 | A teacher must see the results of all students for each quiz that the teacher made. |
| GRB-02 | A Moderator must see the results of all quizzes. |
| GRB-03 | A student must see only their own results that are released or shown automatically. |
| GRB-04 | Show status (Pending, Scored, Released), final percentage, and pass or fail. Use the highest or latest attempt, as the quiz sets (REL-01). |
| GRB-05 | Staff must be able to filter by quiz, subject, and student, and export to a file. |

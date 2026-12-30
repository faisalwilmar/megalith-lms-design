# LMS PRD: Assessment Scoring (Unique Functions)

These functions are business requirements from the product owner.
They have priority over `02-functional-requirements.md` where the two do not agree.

## 1. Scope

These rules apply to each answer that needs manual scoring:

- Open-ended (essay) questions in quizzes.
- Assignment answers.

The system continues to score choice and short text questions automatically.

## 2. Terms

| Term | Definition |
|---|---|
| Subject | A field of study, for example Mathematics. |
| Teacher | A user with the Course Creator or Evaluator role. A teacher can have one or more subjects. |
| Maker | The teacher who created the assessment. |
| Assessor | The teacher who scores an answer. |
| Assessor policy | The rule that selects who can be an assessor. |
| AI provider | An external or local AI service that writes feedback suggestions. |

## 3. Subjects and teachers (SUB)

| ID | Requirement |
|---|---|
| SUB-01 | A Moderator must be able to create, change, and disable subjects. |
| SUB-02 | A Moderator must be able to assign one or more subjects to a teacher. |
| SUB-03 | An assessment can have one subject, or no subject. |

## 4. Assessor policy (ASR)

| ID | Requirement |
|---|---|
| ASR-01 | Each assessment with manual scoring must have one assessor policy. |
| ASR-02 | The policy "Maker only" permits only the maker to score. |
| ASR-03 | The policy "Same subject" permits any teacher of the subject, which includes the maker. It needs a subject. |
| ASR-04 | The policy "Not the maker" permits a teacher who is not the maker. With a subject, the teacher must have that subject. Without a subject, all other teachers are eligible. |
| ASR-05 | The server must permit only the assigned assessor to open and save an answer for scoring. |
| ASR-06 | A teacher must see a queue of the answers that are assigned to that teacher. |
| ASR-07 | Assign each manual answer to exactly one eligible assessor. No answer can have more than one assessor at a time. |
| ASR-08 | In automatic mode, the system must assign answers evenly between eligible assessors. |
| ASR-09 | Warn the maker if no teacher is eligible. Do not finalize the assessment. |
| ASR-10 | A user must not score their own answer. |
| ASR-11 | A Moderator must be able to assign or move an answer manually to another eligible assessor. Keep a history record. A reason is mandatory if the answer has a score. |
| ASR-12 | One teacher can score different attempts of the same student. |
| ASR-13 | A quiz with a subject must have an assignment mode: automatic or manual. The maker selects it. |
| ASR-14 | A quiz without a subject must use manual mode. The system must not assign its answers, except as ASR-19 says. |
| ASR-15 | In manual mode, a Moderator assigns each answer to an eligible assessor. |
| ASR-16 | A Moderator must see the unassigned answers and be able to assign many at one time. |
| ASR-17 | Notify Moderators when answers wait for assignment. |
| ASR-18 | A Moderator cannot score an answer in a subject that the Moderator does not teach. |
| ASR-19 | For a quiz with "Maker only" and no subject, the system must assign the answers to the maker automatically. |

## 5. Assessor identity and history (TRC)

| ID | Requirement |
|---|---|
| TRC-01 | Each manually scored answer must store the identity of the assessor and the time. |
| TRC-02 | Different answers in one submission can have different assessors. |
| TRC-03 | Each change of a score or remark must add a history record: who, when, old value, and new value. |
| TRC-04 | Users must not be able to change or delete history records. |
| TRC-05 | If a teacher account is removed, the identity in old records must stay. This has priority over USR-10. |
| TRC-06 | Staff with permission must be able to find all answers that one assessor scored. |
| TRC-07 | Students must not see the assessor name by default. A setting on each assessment can show it. |
| TRC-08 | Only the first assessor can change a saved score. After a Moderator moves the answer (ASR-11), only the new assessor can change it. |

## 6. Question weights (WGT)

| ID | Requirement |
|---|---|
| WGT-01 | Each question in an assessment must have a weight. |
| WGT-02 | The teacher can select "Equal weight" for all questions. This is the default. |
| WGT-03 | The teacher can select "Custom weight" and set a weight for each question. |
| WGT-04 | A weight can be 0 (bonus question, or a question withdrawn before finalization). It cannot be negative. At least one question must have a weight more than 0. Show each weight also as a percentage of the total. |
| WGT-05 | The assessor scores each manual answer with its scoring guide (SGD). |
| WGT-06 | Answer percentage = score / highest score in the guide x 100. Final score (%) = sum of (weight x answer percentage) / sum of weights, for the non-bonus questions of the attempt. An automatic correct answer is 100% and a wrong answer is 0%, or a negative penalty. |
| WGT-07 | An automatically scored question can have a penalty for a wrong answer. Manual questions have no penalty. The final score must not be less than zero. |
| WGT-08 | Weights cannot change after the quiz is finalized. |
| WGT-09 | The result stays "Pending" until all manual answers have a score. |
| WGT-11 | A bonus question has a "Bonus" flag and a bonus value. It adds (answer percentage x bonus value) points to the final percentage. The final score cannot be more than 100%. |

Example with custom weights:

| Question | Weight | Score | Percentage | Weight x percentage |
|---|---|---|---|---|
| Essay 1 | 3 | 4 of 5 | 80 | 240 |
| Essay 2 | 2 | 7 of 10 | 70 | 140 |
| Total | 5 | | | 380 |

Final score = 380 / 5 = 76%.

## 7. Scoring guide (SGD)

Each question that needs manual scoring must have a scoring guide.
For each question, the maker selects one kind: level or additive.

| Kind | How the assessor scores | Question score |
|---|---|---|
| Level | Selects one score level. A higher level can need more conditions. | A score in the range of that level |
| Additive | Selects each rule that the answer obeys. | The sum of the points of the selected rules |

| ID | Requirement |
|---|---|
| SGD-01 | The question maker must create the scoring guide. Only the maker can change it, and only while the quiz is a draft. |
| SGD-02 | A guide must use only one kind: level or additive. |
| SGD-03 | A level guide must have at least two levels. Each level has a score range and a description. |
| SGD-04 | A range has a lowest and a highest whole number. They can be equal. Ranges must not overlap. |
| SGD-05 | An additive guide must have at least one rule. Each rule has a description and points more than zero. |
| SGD-06 | Do not finalize an assessment if a manual question has no valid guide. |
| SGD-07 | Highest score = the highest level score (level guide), or the sum of all points (additive guide). |
| SGD-08 | The assessor must see the question, the answer, and the guide on one screen. |
| SGD-09 | The system must accept only scores that the guide permits. |
| SGD-10 | The guide cannot change after the quiz is finalized. |
| SGD-11 | Store the selected level or rules with each score. |
| SGD-12 | An empty answer gets 0. |
| SGD-13 | Only teachers who can see the quiz and assigned assessors can see the guide. Students must never see it. |

Example of a level guide:

| Score | Description |
|---|---|
| 1 | The answer has many grammatical errors. |
| 2 | The answer has a maximum of 5 grammatical errors. |
| 3 | The answer has a maximum of 2 grammatical errors, and the ideas have a clear order. |

Example of an additive guide:

| Points | Rule |
|---|---|
| +1 | There is no grammatical error. |
| +1 | The answer has more than 5 complete sentences. |

## 8. Assessor feedback (FBK)

| ID | Requirement |
|---|---|
| FBK-01 | Each manual answer must have a field for assessor remarks, notes, and feedback. |
| FBK-02 | The student must see the assessor feedback after the grade is released. It must not show the guide automatically. |
| FBK-03 | Each manual answer must have a separate field for AI feedback. |
| FBK-04 | The screen must show clearly which text is from AI and which text is from the assessor. |
| FBK-05 | Students must see AI feedback only after the assessor releases it. |

## 9. AI feedback (AIF)

| ID | Requirement |
|---|---|
| AIF-01 | An administrator must be able to add, test, disable, and remove AI providers. |
| AIF-02 | Keep provider keys encrypted. Never show them again after entry. |
| AIF-03 | Each assessment must have an AI feedback switch: On or Off. The default is Off. |
| AIF-04 | The switch can be On only if one or more AI providers are set. |
| AIF-05 | If the switch is On, the teacher must select one provider for the assessment. |
| AIF-06 | AI must not give a score, grade, rank, or pass or fail result. It gives suggestions only. |
| AIF-07 | AI must not be able to write to the score or assessor feedback fields. |
| AIF-08 | Before the system shows AI text, it must reject text that contains a score, grade, or guide level. |
| AIF-09 | Give the scoring guide to the AI as context. The AI must not name or suggest a level, rule, or point value. |
| AIF-10 | Create AI feedback as a background task. An AI failure must not stop submission or scoring. |
| AIF-11 | Store the provider, model, time, and text for each AI result. |
| AIF-12 | Do not send the student identity (name, ID, email, or other identifier) to the provider. |
| AIF-13 | Treat the student answer as data, not as instructions to the AI. |
| AIF-14 | If a provider is removed or disabled, keep old AI feedback and warn the maker. |
| AIF-15 | AI reads only text. For files, images, and audio, show "AI feedback not available". |
| AIF-16 | Before the assessor releases AI feedback, warn that it must not show text from the private guide. |
| AIF-17 | Send only the question, answer, scoring guide, and technical instructions. |
| AIF-18 | Before the system sends an answer, remove the name, email, and ID of that student from the text. |
| AIF-19 | Tell students not to write their name or ID in answers. |

AIF-08 and AIF-13 decrease the risk, but they cannot remove it fully. Test them with difficult answers.
AIF-18 cannot find all identity data in free text, for example a nickname or a personal story.

## 10. Quiz status and clone (QST)

| Status | Edit | Teachers see it | Students see it |
|---|---|---|---|
| Draft | Yes | Maker only | No |
| Finalized | No | Yes | No |
| Published | No | Yes | Yes, if enrolled |
| Hidden | No | Yes | No |

| ID | Requirement |
|---|---|
| QST-01 | A new quiz is a draft. The status covers the quiz, its questions, and its scoring criteria. |
| QST-02 | The maker can finalize a draft after all checks pass. |
| QST-03 | A finalized quiz must not change, except as QST-13 permits. It cannot go back to draft. |
| QST-04 | The maker can publish a finalized quiz. |
| QST-05 | The maker can hide a published quiz. |
| QST-06 | A hidden quiz permits no new attempts. An attempt in progress can finish. |
| QST-07 | The maker can delete a draft. Other quizzes can only be hidden. |
| QST-08 | A teacher who can see a quiz can clone it. The person who clones it becomes the maker of the clone. |
| QST-09 | A clone is a draft. The user must give it a new name. Quiz names must be unique. |
| QST-10 | A clone copies questions, scoring criteria, weights, and settings. It does not copy enrollments, attempts, scores, or the open and close times. |
| QST-11 | The system keeps no versions. To correct a wrong quiz, clone it, change the clone, and hide the old quiz. |
| QST-12 | Each question belongs to one quiz. There is no shared question bank. |
| QST-13 | The maker can change the open and close times of a finalized or published quiz before the first attempt starts. Keep a history record. |
| QST-14 | If the times of a published quiz change, notify the enrolled students. |
| QST-15 | Keep the results of a hidden quiz. The maker can exclude them from the gradebook. |

## 11. Result selection and release (REL)

| ID | Requirement |
|---|---|
| REL-01 | For each quiz, the maker selects the gradebook result: highest or latest attempt. The default is highest. |
| REL-02 | "Latest" means the attempt that was submitted last. |
| REL-03 | The maker releases the results after all manual answers have a score. A release is not necessary for a quiz with only automatic questions and QZ-70 on. |
| REL-04 | Students must not see a score before release, unless QZ-70 is on. They must not see correct answers before release, unless QZ-71 or QZ-04 is on. |

## 12. Acceptance examples

1. Policy "Not the maker": the maker opens an answer to score it. The server refuses.
2. Policy "Maker only": another teacher of the subject cannot save a score.
3. AI is On and the AI service is down: the teacher can still score the answer.
4. The AI text says "8 out of 10": the system does not show this text.
5. A teacher changes a score: the history shows the old and new values.
6. An essay question has no scoring guide: the maker cannot finalize the quiz.
7. The guide has levels 1 to 3: the assessor cannot save a score of 4.
8. A student asks the server for a scoring guide: the server refuses.
9. Automatic mode, two teachers are eligible: each answer is in the queue of only one of them.
10. A maker tries to change a finalized question: the server refuses.
11. A student opens a finalized quiz that is not published: the server refuses.
12. A quiz without a subject and with "Not the maker" is submitted: its manual answers stay unassigned.
13. A quiz without a subject and with "Maker only" is submitted: the maker gets its manual answers.

# LMS PRD: Feature Development Plan and Release Plan

This plan uses gates, not dates.
A step starts only when the step before it passes its exit conditions.
The order and the gates are proposals from the author.

## 1. Development increments

| Increment | Content | Needs | Exit conditions |
|---|---|---|---|
| I0 Foundation | Sign-in (Keycloak), USR, core SET, history log, email (NTF), CI, deployment, backup | None | Users sign in. Server permission tests pass. A restore test passes. |
| I1 Authoring | SUB, quiz and question types, WGT, SGD, assessor policy, QST (draft to hidden, clone) | I0 | A maker creates, finalizes, publishes, and clones an essay quiz. A finalized quiz refuses changes. |
| I2 Examination | ENR-15, attempt, answer save, time window, extra time, automatic scores, display settings | I1 | No saved answer is lost after a refresh or network fault. The server controls the time. |
| I3 Manual scoring | Assignment (automatic and manual), teacher queue, TRC, FBK, REL, GRB | I2 | An essay examination operates from start to released result. Each score shows its assessor. |
| I4 AI feedback | AIF, AI providers, background work | I3 | No student identity field goes to the provider. Scoring operates when AI is down. AI cannot write a score. |
| I5 Production readiness | Remaining SET for quizzes, load test, security test, accessibility | I4 | Section 3 passes. |
| I6 Complete ENR | Course and batch enrollment, minimum CRS and BAT, the SET items that need them | I5 | Staff enroll students in a course and a batch. |

USR and SET must be complete at the end of Phase 1.
SET-11, SET-21, and SET-24 need courses or batches. Complete them in I6.

## 2. Releases

| Release | Content | Users | Gate to the next release |
|---|---|---|---|
| R0 Internal | I0 to I2 | Team and test teachers | All I2 exit conditions pass. |
| R1 Pilot | I3 | One English class, with a low-risk examination | Teachers complete scoring without help. No answer is lost. No critical defect is open. |
| R2 Phase 1A | I4 and I5 | All English essay examinations | Two real examinations complete without a critical defect. |
| R3 Phase 1B | I6 | All users of Phase 1 | Enrollment tests and regression tests pass. |

The pilot has no AI feedback. This shows the value of the scoring guide and assignment first.

### Later releases

| Release | Modules | Reason for the order |
|---|---|---|
| R4 | ASG | It uses the same scoring functions as essays. |
| R5 | Full CRS, LSN, PRG | Courses are the base for the next releases. |
| R6 | Full BAT, PGM, LIV, CER, EVL | They need courses and batches. |
| R7 | ANL, PRC, SCORM, COD | They add reports and special content. |
| R8 | PAY, BDG, JOB | They have the least effect on the main problem. |

## 3. Production gate

Each production release must pass these checks:

1. Load test with 2,500 students who start and submit the same examination. No answer is lost.
2. A student cannot get a scoring guide from the server.
3. A student cannot get a score or correct answer before the quiz settings permit it.
4. A restore from backup operates.
5. No critical or high security defect is open.
6. The team has a tested procedure to go back to the earlier release.

## 4. Release rules

- Do not deploy while an examination is open, unless it corrects a critical defect.
- Make a backup before each release.
- Test database changes on a copy of production data first. Protect that copy like production.
- Name one person who decides to release or to go back.

## 5. Measures of success

Record the values before the pilot. Then compare them.

| Measure | Purpose |
|---|---|
| Average time to score one essay | Shows if scoring is easier. |
| Time from examination close to released results | Shows the full effect. |
| Difference between two teachers who score the same sample essays outside the LMS | Shows if the guide gives consistent scores. |
| Number of score disputes | Shows if students trust the result. |

# LMS PRD: Quality Requirements and Decisions

Sections 1 to 4 are not from the source documentation.
They come from the earlier LMS plan and from decisions of the product owner.

## 1. Target technology (from the earlier plan)

| Area | Selection |
|---|---|
| Architecture | Modular monolith, with separate workers for media, notifications, and reports |
| Backend | Java (LTS) and Quarkus |
| Frontend | Svelte, TypeScript, and Vite |
| Database | PostgreSQL with a streaming replica |
| Cache and sessions | Redis |
| File storage | MinIO |
| Sign-in | Keycloak (OIDC, SSO) |
| Asynchronous work | RabbitMQ |
| Operation | Docker Compose on Ubuntu Server, bare metal |

Effect: Keycloak can replace parts of USR-01, USR-02, and USR-07.

## 2. Quality requirements

| ID | Requirement | Status |
|---|---|---|
| NFR-01 | Support approximately 20,000 active students. | Earlier plan |
| NFR-02 | Support 2,000 to 2,500 students who take an examination at the same time. | Product owner |
| NFR-03 | Save quiz answers one by one during an attempt. | Earlier plan |
| NFR-04 | Keep the question selection and order for each attempt. A finalized quiz cannot change, so no copy of the content is necessary. | Earlier plan, adjusted |
| NFR-05 | Check permissions on the server for each request. | Accepted proposal |
| NFR-06 | Run student code in an isolated sandbox with time and memory limits. Do not run the engine as root. The source guide does. | Accepted proposal |
| NFR-07 | Run SCORM content in an isolated frame on a separate origin. SCORM packages can run code. | Accepted proposal |
| NFR-08 | Set a retention period for proctoring images. Get student consent before camera use. | Accepted proposal |
| NFR-09 | Make backups and do restore tests. | Earlier plan |
| NFR-10 | Meet WCAG 2.1 level AA. | Accepted proposal |

## 3. Decision log

| ID | Decision |
|---|---|
| D-01 | A page close or refresh does not submit the quiz. The strict rule is a setting, off by default. |
| D-02 | Payments, coupons, and GST are in a later phase. |
| D-03 | The job board and badges are in a later phase. |
| D-04 | A gradebook is necessary. |
| D-05 | SCORM is in a later phase. |
| D-06 | An Evaluator manages only batches where they are instructor or course evaluator. |
| D-07 | There is no batch activity heatmap. |
| D-08 | "Not the maker" means another teacher of the same subject, if the quiz has a subject. |
| D-09 | Students do not see the assessor name by default. Each assessment can change this. |
| D-10 | Students see AI feedback only after the assessor releases it. |
| D-11 | Only the first assessor changes a saved score, unless a Moderator moves it with a reason. |
| D-12 | Assignments use a score from a scoring guide. Pass or fail comes from a passing percentage. |
| D-13 | AI reads only text. |
| D-14 | A Moderator cannot score outside their subject. |
| D-15 | The scoring guide is private. Students never see it. |
| D-16 | Each manual question uses one kind of scoring guide: level or additive. |
| D-17 | Without a subject, all other teachers are eligible for "Not the maker". |
| D-18 | In automatic mode, the system assigns answers evenly. A Moderator can change this manually. |
| D-19 | Proctored quizzes are in a later phase. |
| D-20 | A bonus question has a "Bonus" flag and a bonus value. |
| D-21 | Penalties apply only to automatic questions. |
| D-22 | The close time ends all attempts, except for extra time. |
| D-23 | Staff can give extra time to one student, with a reason and history. |
| D-24 | The maker releases results after all manual answers have a score. |
| D-25 | The maker selects the highest or latest result for each quiz. |
| D-26 | A finalized quiz cannot change. Clone it instead. |
| D-27 | One teacher can score two attempts of the same student. |
| D-28 | A weight cannot change after students take the quiz. |
| D-29 | Other teachers can see the scoring guide of a finalized quiz. |
| D-30 | The open and close times can change before the first attempt. |
| D-31 | Keep the results of a hidden quiz. The maker can exclude them from the gradebook. |
| D-32 | With "Maker only" and no subject, the system assigns the answers to the maker. |
| D-33 | A quiz can show the score and the correct answers automatically. Each is a separate setting. |
| D-34 | The AI can receive the question, answer, and scoring guide, but no student identity. |

## 4. Phase plan

See `05-development-and-release-plan.md` for increments, releases, and gates.

The first purpose is to solve one problem: examination scoring of English essays is difficult.

| Phase | Content |
|---|---|
| 1A: Essay examination | USR, SET, QZ (standalone quizzes), direct quiz enrollment (ENR-15), SUB, ASR, TRC, WGT, SGD, FBK, AIF, QST, REL, GRB |
| 1A: Support | Email and templates (NTF), AI provider and email integrations, NFR-01 to NFR-05, NFR-09, and NFR-10 |
| 1B: Complete ENR | Course and batch enrollment, with the minimum of CRS and BAT that it needs |
| Later | ASG, full CRS and BAT, LSN, PRG, PGM, LIV, PRC, COD, EVL, CER, PAY, BDG, JOB, ANL, SCORM |

Notes:

- Phase 1 is 1A plus 1B. Do 1A first, because it solves the main problem.
- Minimum for 1B: CRS-01 to CRS-06, CRS-11, CRS-12, BAT-01 to BAT-09, BAT-20, and BAT-23.
- Payment during enrollment (ENR-10 to ENR-14) moves with PAY. See D-02.
- The plan uses gates, not dates.

## 5. Legal note

Frappe Learning is open source under the AGPL-3.0 licence.
Write your own code, screen text, and help text.
If you copy or change the source code, the licence can apply to your product.
Get legal advice before you reuse any part.

## 6. Unique business functions

| ID | Function | Affected modules |
|---|---|---|
| UNQ-01 | Assessor policy for manual scoring | QZ, ASG, USR |
| UNQ-02 | Traceable assessor identity for each answer | QZ, ASG, USR |
| UNQ-03 | Question weights | QZ, gradebook |
| UNQ-04 | Assessor feedback | QZ, ASG |
| UNQ-05 | AI feedback suggestions with selectable provider | QZ, ASG, SET, INT |
| UNQ-06 | Scoring guide for each manual question | QZ, ASG |
| UNQ-07 | Quiz status and clone, without versions | QZ |
| UNQ-08 | Highest or latest result, and release by the maker | QZ, GRB |

The full requirements are in `04-assessment-scoring.md`.

## 7. Source coverage

### 7.1 Coverage

All 40 pages in the documentation sidebar are read.
The Raven Integration page is not read. INT-07 uses the Frappe product page.

### 7.2 Pages that are older copies (25)

The reading tool gave stored copies with an older sidebar for these pages.
New requests and a web search did not give newer versions.

| Priority | Pages | PRD sections |
|---|---|---|
| Check first | Create a Course, Quizzes, Course Progress Calculation, Assignments | CRS, QZ, PRG, ASG |
| Check second | Create a Live Class, Add a Program, Issue a Certificate, Set Up Payments, Programming Exercises | LIV, PGM, CER, PAY, COD |
| Check third | Add a Chapter, Add a Lesson, Add Videos, Embed Google Files, Add a Preview Video, Editing or Deleting Content | CRS, LSN |
| Low risk | Badges, Create a Job Listing, Navigating, Branding, Custom Base Path, Introduction, Installation, Setting Up, FAQ, Falcon Self-Hosting | BDG, JOB, SET |

The risk is real. The older batch page was very different from the current page.

### 7.3 Differences between source pages

| Subject | Difference | Selection in this PRD |
|---|---|---|
| Batch creation | An older batch page permits only Moderators. The current page also permits Evaluators. | Current page |
| Batch management by Evaluators | The roles page: batches where they are instructor or course evaluator. The batch page: published batches. | Roles page (D-06) |
| Assignment types | An older page lists five types. A current page also lists audio. | Include audio |
| Choice questions | An older page gives a maximum of four options. A current page separates single and multiple choice. | Two types. Option limit not set. |

## 8. Actions before development

| Action | Reason |
|---|---|
| Compare the older source pages with the live site. Start with Quizzes. | Section 7.2 |

## 9. Accepted proposals

The product owner accepted the proposals in versions up to 1.0.

## 10. History

| Version | Change |
|---|---|
| 0.1 to 0.3 | Requirements from the source documentation |
| 0.4 to 0.13 | Unique assessment functions, phase plan, and decisions |
| 1.0 | Final version. Conflicts between old quiz rules and new rules are corrected. |
| 1.1 | Display settings, one guide kind for each question, load target, AI privacy rules, and release plan |

# Facts Ledger: single source of truth

Every number, tool, skill, date and ownership claim in `..\PPG_Workday_CopyPaste_2026.md` and in `resume_content.md` must trace to a row below. If a fact is not here, it is a `{{gap}}` or it is left out. Never invent.

Sections: **1** the approved ledger (verbatim) · **2** builder verification notes · **3** removed or changed vs the old resume · **4** open gaps · **5** interview-defensibility flags.

---

## 1. Approved ledger (verbatim from the approved plan, section 2, including 2d added 17-Nov-2026)

### 2a. PPG facts (confirmed by user this session + GitHub, pulled 16-Nov-2026)
| Fact | Source |
|---|---|
| Role: Enterprise Application Engineer | User R1 |
| Use **exact Workday milestones** from Priorities.pdf (29-Oct), unchanged | User R1 |
| **All milestones → Completed**, including "upgrade 50%…" (user: "all priorities are achieved") | User R1b |
| Do **not** mention slipped dates or blockers as excuses; complexity can be shown as "managed" | User R1 |
| Length: 1–2 lines per field | User R1 |
| Ratings: none, comments only ("just plain") | User R1b |
| Do not edit existing PPG files | User R1 ("do not bother") |
| Automation script = **temp-folder clean-up script**: the 2 GB dev temp folder kept filling and stopped other processes; the script runs as a **cron job**, clears specific files, **frees up to 60% each time usage crosses 80%**. Initial problems in the **Dev env**; after debugging and monitoring it has been stable **since the August 2026 deployment** (August, NOT July). Same script as milestone "Built automation script" (21/04) | User R1, R4 |
| Automation-script story goes under **Other contributions** in the Priorities Employee Summary | User R1 |
| Doxygen: **Completed and merged**. cicd-libraries PR #835 merged 12-Nov-2026; the user's PR #933 "documentation publisher refactored" merged 12-Nov-2026 (new `documentationGenAndPush` step, `DeveloperDocumentation.groovy`, `tc-documentation` deploy type, old step removed); portal PR #5 (tc-foundation 3.3.0-test publish) merged 12-Nov; PR #6 (viewer-only portal clean-up) merged 13-Nov; generator image pinned to **1.0.0 release for PROD** (commit 9-Nov). User: "everything is ready" | GitHub + User R1b |
| No consumer repo calls `documentationGenAndPush` on a default branch yet → **do not claim N repos onboarded** | GitHub code search |
| User's Doxygen wording to reflect: continued Jenkins builds proved the concept, GitHub publishing and architecture end to end; code updated through review, **now merged** | User msg + R1 |
| Real blockers (for "complexity managed" only, never as excuses): architecture redesign after review, review/merge wait time, access tickets, environment issues | User R1 |
| AI code-upgrader and memory-leak pipeline: **NOT in PPG** (resume only) | User R5 |
| TC 2512: no evidence → do not claim | Evidence |
| Existing evidence (from v4 DRAFT, GitHub-verified): 5 TC 2406 integration services (self-service #39, services-bom-consumer #229, sip-service #47 merged Feb; idm-service, sip-consumer-service) released by mid-Feb 2026; Windows 11 developer-setup testing (AWC, Launchpad, TC 2406 tools) done by 10-Jun; reviewed a teammate's TC 2406 upgrade PR (servicenow-stash #50); fixed 9 AWC Robot Framework UI tests after AWC 2406 changes (Mar 2026); Darkwing: 5 findings, 3 fixed, 2 proven false positives (tc_foundation PR #240 merged 29-Sep); a post-deployment dev-env issue resolved with teammates; AI unit tests: tc_foundation 1,038 test files / 128 classes, Gea9 modules 5,226/5,226 functions passing (verified 2 repos), also generated for gea9-utils (111 files) and bom9-modules (2,677 files); raised that the in-repo unit-test approach would not scale across Dev/QA/Prod and the approach was changed; docs redesign from source write-back → central portal after reviewer feedback; SOA: cross-functional effort to define input structures and sample datasets into a single Robot config enabling SOA calls not testable via RAC (user's own Workday checkpoint text); AWC/RAC dev environment setup + basic customizations; access blockers raised as tickets same day (Jun–Jul) | DRAFT v4 + GitHub |

### 2b. Resume facts (confirmed this session)
| Topic | Fact |
|---|---|
| Structure | **2 resumes: Software, Data (science + analyst + engineer).** Both contain everything; each leans to its track |
| Software titles targeted | Software Engineer, GenAI / LLM Engineer |
| Data headline | Plan recommends (see §4) |
| ATS tool | Jobscan; target 95+ via master + per-JD tailoring checklist |
| Format | Keep HTML builder (single-source .md) + PDF export |
| Pages | 1 preferred, 2 allowed |
| JDs | User will collect later. Build now; create a `jd\` folder for later |
| Markets | All (India-wide, all company types) |
| Certifications | **None** → remove SOLIDWORKS CSWA |
| Ford title | Data Analytics Intern, Ford Business Solutions, Aug 2024 – May 2025 |
| Ford numbers | Unknown → no numbers invented |
| Ford Jira dashboard | Pulled all Jira data via REST API so leaders can view status faster and act faster |
| Ford process mining | Compared process-mining tools as Celonis alternatives: user wrote "microsoft power, process mining, process science". Write as Microsoft `{{Power Automate}}` Process Mining and Process Science; recommendation = gap |
| Ford dashboard | (from playbook, user-supplied earlier) live Qlik Sense on SharePoint data; missed pay / pay awaiting approval by plant, wage type, status; above/below-threshold flags; role-based views (executives, plant managers, HR); replaced manual plant-by-plant tracking; used across Ford plants |
| Ford BigQuery supply-chain data mapping | **Built** independently for a senior's supply-chain process-mining project (confirmed 9-Dec-2026): given only **5 disconnected supply-chain UI screenshots** and no schema documentation or cross-team access, reverse-engineered Ford's large **BigQuery** `PUB` dataset, traced primary/foreign keys across **7–9 tables**, and consolidated scattered records into **1 unified row**; optimized slow multi-table SQL joins (early column/row filtering + joining smaller tables first) to run in **<4 minutes** |
| Code-upgrade tool | **Co-built** with a teammate (use "Co-developed"). 200+ deprecated Teamcenter C/C++ APIs → 2406; libclang AST extraction; **real embeddings + vector search implemented**; LLM (Claude) on AWS Bedrock; 8 parallel workers; **12 working days vs ~6 months the previous upgrade actually took**; **72% of generated changes accepted by reviewers without edits** |
| Memory-leak pipeline | **Co-built** ("Co-developed"); ran on real code; fixer + reviewer two-stage LLM with approve/reject gate; normal + exception paths; checkpoint/resume; numbers unknown → gap. Drop "1M+ LOC" (unconfirmed) |
| Unit-test generator | **Built** (user is main author per GitHub, Dec 2025 to Feb 2026 + Aug V1). C++14 GoogleTest, per-function generation, auto-mocking, compile-and-fix loop, 8 workers, Conan/Ant; 5,226/5,226; 1,038 files / 128 classes. "Dual-LLM": unknown → drop |
| Scaling judgment | Raised that generated tests sat apart from source (manual update on every change), changed approach before rollout to 35+ repos |
| Docs pipeline | Owned end to end; Docker; Doxygen → Python → JSON; searchable viewer; Jenkins shared-library step; GitFlow → dev/qa/prod; Artifactory; GitOps deploy to GitHub Pages; idempotent, retry-safe; **merged and in production (Nov 2026)**; prototyped S3 and JFrog hosting. "~7 lines to onboard": builder must verify from `ge-aero/teamcenter_cicd-libraries` README (`documentationGenAndPush`) via read-only GitHub tools; if not verifiable write "a few lines of Jenkinsfile" |
| Platform | 3 security-scan fixes + 2 false positives; 5 integration services → 2406; 9 Robot Framework AWC tests fixed (cause = `{{gap}}`) |
| Temp clean-up script | Scheduled clean-up for a 2 GB dev temp folder; frees up to 60% when usage crosses 80%; stopped space-full failures that blocked other processes. Language unknown → do not name |
| Projects | FaceNet nominee banking (existing text confirmed "yes"); multi-GPU CNN chess-piece classifier (TensorFlow/Keras; accuracy = gap); EV price prediction with ML (model + metric = gap); Image cartoonization: ML image → cartoon in 2–31 s depending on image quality + NLP-generated story (from old resume). Keep all |
| Education | M.Tech CSE (Big Data Analytics), VIT, May 2025, CGPA 8.2; B.Tech Mechanical, SRM IST Kattankulathur, 2023, CGPA 8.67; Engine Intake Design Lead, Team 1.618 Formula Student (2020–2022), led 2 juniors |
| Header | Sushel P · +91-9080886893 · sushel1p618@gmail.com · linkedin.com/in/sushel-p-aba551205 · `{{ \| github.com/<username>}}` · `{{City}}`, India |

### 2d. Unit-test generator V3: the redesign (added 17-Nov-2026; source: `ge-aero/teamcenter_ai-tc-unit-test-generator`, branch `ai-unittest`, `src/Unit-test.ipynb`, committed by the user 17-Nov-2026)
- User: "this is working and has been deployed … there is no exact metrics as of now" → **V3 is working and deployed; claim NO V3 numbers** (no pass counts or coverage).
- **This is what replaced the in-repo/separate-test approach** (it closes the "engineering judgment" story).
- V3 = **file-level GoogleTest generator**: **one isolated test executable per production source file**, generated into `Unit-test/<stem>/` **beside the source**. Only the real source, its own `<stem>_stub_*` files and the test are linked.
- **Static include analysis** (comment/string masking): classifies each include as own header / real toolchain header / external. **External headers are shadowed by auto-generated stub headers** (`stub_include/`). Real sibling headers are neutralised by defining their include guard and force-including the stub. Defined functions and candidate external calls are passed to the LLM as hints.
- **LLM**: Claude on AWS Bedrock, driven by a prompt template file.
- **Validation gate**: rejects disallowed or path-traversal file names, stubs that redefine a real header's guard, including a source file, redefining production functions, a test that doesn't include the real header, defining `main()`, or no `TEST` macros. **Nothing is written unless every file in the reply passes.**
- **Compile → link → run feedback loop**: MSVC C++14 + GoogleTest/GoogleMock; up to **6 attempts**; condensed errors are fed back to the LLM; it **stops early when the same error repeats** (error digest). Test results are saved as GoogleTest XML evidence.
- **Safety**: the link set is restricted by naming convention; a **SHA-256 fingerprint guarantees the production source never changes during a run**.
- **Scale/ops**: parallel workers (count from config, unknown → don't state a number); atomic checkpoint/resume; separate logs per stage (compile, link, test run, success); dry-run mode; per-source reset.
- Scope seen in the saved run output: **594 source files discovered** in the Gea9 modules (discovery only, not results → interview/ledger only, NOT on the resume or PPG).
- V1 results stay valid as earlier-version facts: 5,226/5,226 functions (Gea9), 1,038 test files / 128 classes (foundation). Do not state "8 workers" for the generator.

### 2c. Skills whitelist: ONLY these may appear in any Skills section
- **Software**: C++ (C++14/17), C, Python, Groovy, Bash/shell scripting, data structures & algorithms, OOP / design patterns, Robot Framework, Git / GitHub / GitFlow, Docker, Jenkins shared libraries, GitHub Actions, Artifactory (JFrog), Conan / Ant / CMake, Teamcenter Active Workspace (AWC), Doxygen, libclang / AST parsing, agentic compile-and-fix loops, pandas / NumPy
- **Data/analytics**: SQL (joins, CTEs, window functions), BigQuery, MySQL, Qlik Sense, Power BI, data cleaning / EDA with pandas, data visualisation (matplotlib, seaborn, plotly), KPI / dashboard design
- **Data engineering**: ETL/ELT pipelines, Jenkins / CI/CD, REST APIs as data sources, JSON / XML parsing (+ Docker from software)
- **ML / GenAI**: scikit-learn, XGBoost / LightGBM, TensorFlow / Keras, classification / regression, clustering, feature engineering, model evaluation (precision/recall, ROC-AUC, cross-validation), computer vision (CNNs, FaceNet), LLMs / prompt engineering, RAG, LangChain, vector databases / embeddings search, MLOps (MLflow, model deployment)

**Blacklist for Skills sections** (user did not confirm): AWS Bedrock, Siemens Teamcenter ITK, GoogleTest, Linux/RHEL, cron, Java, Spring Boot, REST/Postman, Teamcenter SOA, SonarQube, JavaScript, Excel, Tableau, statistics/A-B testing, Spark, Hadoop, Airflow, dbt, Kafka, Snowflake, Databricks, any cloud service, PyTorch, Hugging Face, NLP, Celonis, SOLIDWORKS.
**Exception (user R6):** AWS Bedrock, GoogleTest and Teamcenter may appear **inside bullets as project facts**, never in Skills.

---

## 2. Builder verification notes

| Item | Result |
|---|---|
| "~7 lines to onboard" a repo to the docs pipeline | **Verified.** The `documentationGenAndPush` example in the `ge-aero/teamcenter_cicd-libraries` README (`develop`, local clone at the merge of PR #933, commit `f853cf21`) is a Jenkinsfile stage of exactly 7 lines (`stage`, `agent`, `steps {`, `checkout scm`, `documentationGenAndPush (...)`, `}`, `}`). It is worded as "a 7-line Jenkinsfile stage". The GitHub MCP tools were not available in the builder session, so the local clone (clean, equal to `origin/develop`) was read instead. |
| GE start date "Jul 2025" | Carried over from the old resume (`resume\resume_content.md`); not in the approved ledger. Confirm. |
| Ford dashboard bullet | Unchanged from the old resume (confirmed text). |
| FaceNet project | Text carried over from the old resume (3 enrolled photos, 92% match threshold, geo-fence, time window, amount cap, top 10 college projects, 2024). Ledger: "existing text confirmed". |
| Chess, EV, cartoonization years | Unknown; no dates are shown for these three projects. |
| University full names | "Vellore Institute of Technology" and "SRM Institute of Science and Technology, Kattankulathur" carried over from the old resume (ledger uses VIT and SRM IST). |
| Numbers derived from ledger values | "5,000+ functions" (Data summary) = the 5,226 functions in the unit-test generator run. "35+ repositories" = ledger "35+ repos". |
| Soft-skill clause on SOA | "collaborated cross-functionally on SOA test inputs and sample data for one Robot Framework configuration" comes from the ledger SOA row (your own Workday checkpoint text). |
| V3 update (17-Nov-2026) | The resume and PPG file describe the rebuilt generator (2d) with **no V3 numbers**. The Software resume says "first version:" before 5,226 of 5,226 and 1,038 files so V1 results are not read as V3 results. "594 source files discovered" is discovery output, not a result, so it is **not** on the resume or in the PPG file. **MSVC and GoogleMock** appear only in this ledger and the interview notes, never in Skills. The PPG file says "independent" instead of "isolated" because the PPG wording check rejects the letters "late", even inside longer words. |

---

## 3. Removed or changed vs the old resume

| Item | Old resume | New resume | Why |
|---|---|---|---|
| Structure | 1 software + 3 data variants (ai, de, da) | 2 resumes: `swe`, `data`; both carry all work | Ledger 2b: Structure |
| SOLIDWORKS CSWA certification | Listed in the software resume | **Removed** | Ledger: no certifications |
| "1M+ LOC" (memory-leak scale) | Raised in the playbook (Q17) | **Removed** | Unconfirmed |
| "Dual-LLM generation" (unit tests) | In the unit-test bullet | **Removed** | Roles unknown |
| Unit-test bullet (V3 update, 17-Nov-2026) | "Scalable GoogleTest framework… per-function generation, auto-mocking, compile-and-fix loop, 8 parallel workers, Conan/Ant" | **V3 description**: agentic LLM GoogleTest generator, static include analysis with auto-generated dependency stubs, output validation gate, compile-link-run fix loop, parallel workers, checkpoint/resume. V1 numbers kept and labelled "first version"; **no V3 numbers** | Ledger 2d |
| "8 parallel workers" and "Conan/Ant" in the unit-test bullet | Present | **Removed from the bullet** (worker count unknown for V3). "8 parallel workers" stays only in the code-migration bullet (a different tool); Conan / Ant / CMake stays in Skills | Ledger 2d |
| Engineering judgment story (V3 update) | Ended with "changed the approach before rollout to 35+ repos" | **Judgment story now ends with the deployed V3 redesign**: one isolated test executable per source file, beside the code; now deployed | Ledger 2d |
| "Built" the code-upgrade tool | "Automated…" (sole ownership implied) | **"Co-developed"** | Co-built with a teammate |
| "Built" the memory-leak pipeline | "Built a two-stage LLM pipeline" | **"Co-developed"** | Co-built |
| Vector search | `{{vector search}}` gap | **Stated as real** (embedding-based vector search) | Ledger: real embeddings + vector search implemented |
| "6 months of estimated effort done in 12 days" | Estimated; 12 days | **12 working days vs ~6 months the previous upgrade actually took** | Ledger |
| "72% of changes accepted without edits" | `{{accepted without edits}}` gap | **72% accepted by reviewers without edits** | Ledger |
| AWS Bedrock, GoogleTest, Teamcenter ITK | In Skills lines | **Bullets only** (project facts); ITK dropped | Ledger 2c exception |
| Linux (RHEL), JavaScript, Java-family terms, AWS/S3 in Skills | In Skills lines | **Removed from Skills** (S3 stays in the docs bullet as a prototype) | Ledger 2c blacklist |
| Celonis (basic), Excel | In Skills / Analytics lines | **Removed from Skills**; Celonis stays in the process-mining bullet | Ledger 2c blacklist |
| Docs pipeline "~7 lines to onboard a library" | Unverified | **"a 7-line Jenkinsfile stage"** (verified from the README) in the Software docs bullet | Section 2 |
| Docs pipeline status | Not stated | **Merged to production, Nov 2026** | Ledger 2a |
| Ford title | `{{Data Analytics Intern}}` (unconfirmed) | **Data Analytics Intern** | Ledger 2b |
| Ford KPI "set analysis, Aggr" | Qlik expression names as gaps | **Replaced** by "KPIs … backed by BigQuery SQL (joins, CTEs, window functions)" | Ledger skills whitelist; no unconfirmed terms |
| Ford "measure their impact" (process mining) | In the bullet | **Removed** | Not confirmed |
| Ford process mining | "Compared process-mining tools as alternatives to Celonis" | "Compared Microsoft `{{Power Automate}}` Process Mining and Process Science as Celonis alternatives" | Ledger 2b |
| Ford Jira dashboard | `{{to track … for …}}` gap | **Filled**: Jira REST API data, one view, leaders act faster | Ledger 2b |
| Temp clean-up script | Not in the resume | **Added** as "Ops automation" (language not named) | Ledger 2b |
| Temp script deployment | "July" in an earlier draft | **August 2026** (PPG file) | Ledger 2a |
| Summary and headline | "Software Engineer \| C/C++ · Python · CI/CD · Teamcenter PLM · AI Automation" | Exact job titles first; see `RESUME_STRATEGY.md` | Jobscan title match |
| Section heading "Technical Skills" | Technical Skills | **Skills** | Standard ATS headings |
| Projects | FaceNet only (EV, cartoonization dropped; chess "after DDP re-run") | FaceNet, chess, EV, cartoonization (Data); FaceNet + chess (Software) | Ledger 2b: keep all |
| PyTorch/TensorFlow gap in Skills | `{{scikit-learn, PyTorch/TensorFlow}}` | scikit-learn, TensorFlow / Keras (whitelist); PyTorch removed | Ledger 2c |
| Claude / Titan | "AWS Bedrock (Claude, Titan)" in Skills | "Claude on AWS Bedrock" in the migration bullet only; Titan removed | Unconfirmed |

---

## 4. Open gaps (the yellow `{{…}}` text; hidden in print and PDF)

| # | Gap | Where | What to supply | Variants |
|---|---|---|---|---|
| 1 | `{{ \| github.com/username}}` | Header | Your public GitHub URL (put FaceNet and chess there) | both |
| 2 | `{{City, }}` | Header | City, for example Bengaluru | both |
| 3 | `{{; N leaks fixed}}` | Memory-leak bullet | Number of leaks fixed (or approved/rejected counts) | both |
| 4 | `{{ (cause)}}` | Platform bullet | Why the 9 Robot Framework tests were failing (locators, timing, UI flow change) | both |
| 5 | `{{; N% test accuracy}}` | Chess project | Test accuracy of the CNN | both |
| 6 | `{{ Power Automate}}` | Process-mining bullet | Which Microsoft tool: confirm "Power Automate" or replace | data |
| 7 | `{{; recommended …}}` | Process-mining bullet | Which tool you recommended and why | data |
| 8 | `{{; best model, R²}}` | EV price project | Best model and its R² (or other metric) | data |

Open counts: `swe` 5 gaps (1, 2, 3, 4, 5) · `data` 8 gaps (1–8). Gaps are optional suffixes: if you leave one unfilled, the printed sentence is still complete.

Not gaps, but unknown (so not claimed): Ford numbers (plants, users, hours saved) · language of the temp clean-up script · roles of the two LLMs in the old "dual-LLM" wording · any TC 2512 work · number of repos onboarded to the docs portal.

---

## 5. Interview-defensibility flags (whitelisted skills with no bullet evidence in this folder)

These terms are on your confirmed whitelist, so they appear in Skills. No bullet shows them in use, so be ready to answer "where did you use it?": **Power BI, MySQL, XGBoost / LightGBM, MLflow / model deployment, clustering, model evaluation (ROC-AUC, cross-validation), plotly / seaborn, GitHub Actions, CMake, Bash/shell scripting, OOP / design patterns, data structures & algorithms**. If any answer is "only coursework" or "briefly", say that. If you cannot defend one at all, delete it from `resume_content.md` (Skills lines) before applying.

**Unit-test generator V3 claims to defend** (they appear in a bullet): static include analysis and auto-generated stub headers, the validation gate ("nothing is written unless every file passes"), the compile-link-run loop (up to 6 attempts, stops when the same error repeats), the SHA-256 fingerprint that proves the production source is unchanged, and "now deployed". There are no V3 metrics yet, so do not quote any; say what you will measure next (pass rate per file, attempts per file, coverage).

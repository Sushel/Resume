# Resume strategy: 2 resumes (Software, Data), Jobscan 95+ target

Target: Software/GenAI and Data roles at major tech companies and startups. Use `FACTS_LEDGER.md` plus the confirmed chat answers below. Where they conflict, the confirmed chat answer takes precedence.

## Facts confirmed in chat

| Fact | Exact user words | Date | Ledger row updated or overridden |
|---|---|---|---|
| Owned the original BOM-sync triage agent; it narrowed the diagnosis using Kibana evidence. No comparable timing confirmed. | “That whole project is mine end to end”; “deep dive wrong about the original”; “this pin pointed the problem and gave solution , at least narrow it down” | 2026-11-28 | New project fact; overrides attribution in hackathon deep dive §0 and §6.1 |
| Migration scope was ~200 identified deprecated APIs; 15 working days. No acceptance rate claimed. | “keep it 15 working days”; “there were around 200 api's that was identified by us that needed updation used by ge”; “If unsure, I’ll use the ~200 API scope and 15 working days, without the percentage. yes this should be good acually” | 2026-11-28 | §2b Code-upgrade tool: scope, duration and acceptance wording |
| Prior upgrade took about six months; API updates were most of the effort, not the entire upgrade. | “Was ~6 months a comparable prior upgrade yes , actually will take upto a year but this api updation took majority of the time” | 2026-11-28 | §2b Code-upgrade tool: don't compare API work with the entire upgrade |
| Developers use the redesign; senior developers extend generated tests. Seven repos had tests added. Function/file counts are separate from adoption. | “the latest thing is being used by developers”; “add 7 main repos have a little unit test added”; “around 5000+ functionss and 700+ files combined”; “counts are separate” | 2026-11-28 | §2b Scaling judgment; §2d deployment; use the separate ledger-backed build result |
| Reported dev errors fell by 30% per user; comparison periods not supplied, so exclude the percentage. | “it  has reduced the errors produced in the dev by 30%”; “reported errors” | 2026-11-28 | §2d: observation, not a measured generator pass rate or coverage figure |
| Documentation is merged and live. Developers can trace dependencies and find existing functions without opening each file. Setup takes about 7 Jenkinsfile lines; no actual onboarding count stated unambiguously. | “The documentation is merged and is live”; “It is live currently”; “can know tht e dependencies easiloy”; “there is no redoing of exsiting fucntions wiht a different name”; “A repo onboards with about 7 lines of Jenkinsfile.” | 2026-11-28 | §2b Docs pipeline: live status, setup and developer benefit; no adoption number |
| Hosting approval and separating Jenkins publishing from deployment were the hard parts. | “architecture approval was the hardest and most time consuming part”; “creating and uploading is seperate jenkins and downloading and delivering to hosting repo is another jenkins agent” | 2026-11-28 | §2b Docs pipeline: architecture tradeoff |
| July 2026 cleanup deployment; full dev temp storage interrupted scheduled UI tests and required manual cleanup. | “July deployment”; “THe robot frame work auotmated testing scheduled was failing when temp folder was getting full this script with cronjob , helped to keep it consitent” | 2026-11-28 | §2b Temp clean-up script; overrides prior August wording |
| AWC 2406 moved from AngularJS to React, changing UI elements targeted by tests. | “this AWC changed AngularJS to ReactJS that created a lot of chanegs in UI and ui elements and components , hence the robot frame work was failing” | 2026-11-28 | §2b Platform; closes the Robot Framework cause gap |
| Five service updates in February; C++ findings are separate. No Spring Boot claim. | “you can remove springboot”; “everything was updated in feb 2026”; “yes yes both are seperate and independent” | 2026-11-28 | §2a Platform and §2b Platform |
| Grouped service calls by module and collected input parameters and sample data across teams. Configuration remains in build. | “then segrigating them to each and every seperate modeule”; “parameter that we extracted from the each bmide builds”; “gave us sample data that we can use to make the soa call” | 2026-11-28 | §2a Platform: service-call automation inputs |
| Ford dashboard reached 13 U.S. plants; role-based access and historical cases resolved a spreadsheet export constraint. | “13 plants specific for US”; “it was adopted by every plant managers executives”; “the amount of data able to be exported to excel was limited , leaving old cases out”; “the data and kpi's were limited by access and roles” | 2026-11-28 | §2b Ford numbers and dashboard |
| Jira reporting replaced a weekly pull for the user's manager and was separate from the BigQuery work. | “weekly manual status pull for project leads; separate from payroll SQL.my team manager used it” | 2026-11-28 | §2b Ford Jira dashboard |
| Compared Microsoft Power Automate Process Mining with Process Science; no adoption claimed. | “microsoft powerautomate process mining”; “microsoft was user friendly and we were able to integrate it with powerautomate tools as well” | 2026-11-28 | §2b Ford process mining: resolves tool name |
| Built face matching in a demo; 92% was a threshold. Top-10 SET selection for publication, not evidence of publication or deployment. | “built face matching; threshold only; demo prototype; selected, not deployed.”; “it was selected to be published as a paper and top 10 over in the SET” | 2026-11-28 | §2b Projects; §3 FaceNet project |
| Owned intake design; 20 mm restrictor; 20 m/s inlet and 35–37 m/s outlet in Ansys CFD, not physical measurements. | “I owned the intake system end to end”; “20 mm restrictor”; “the entry velocitygiven 20 m/s was increate to 35 - 37 m/s”; “measured in ansys cfd ,  inlet and outlet values” | 2026-11-28 | §2b Education: Formula Student scope and simulation result |

---

## 1. Can Data Analyst / BI + Data Engineer + Data Scientist / AI-ML be combined with about 1 year of experience?

**Yes, at this level, in one resume.** With about a year of experience, the evidence for all three roles is the same few projects. An analyst resume, an engineer resume and a scientist resume would repeat the same GE and Ford work. Only the emphasis changes.

What goes wrong with a combined resume, and the fix for each:

| Risk | Fix used here |
|---|---|
| The reader cannot tell who you are in the first 6 seconds | A 3-title headline (`Data Scientist \| Data Engineer \| Data Analyst`), with the **exact title from the job description moved first** for each application |
| Keywords spread thin, so no single title scores well | Grouped skills (ML, GenAI, Data Engineering & MLOps, Analytics & BI, Programming) and the track's top keywords appear at least twice (headline, skills, a bullet or the summary) |
| Looks like "knows a little of everything" | Every skill on the page is a confirmed skill; each has a bullet or a project behind it, or is flagged in `FACTS_LEDGER.md` section 5 |
| Generic fit for every JD | A 5-10 minute per-JD tailoring pass (section 6) |

## 2. "Can I have both in both resumes and lean each one?"

**Yes, and that is how these two resumes are built.** Both show the strongest shared work; lower-priority bullets can differ to keep each to one page.

| Lever | Software (`swe`) | Data (`data`) |
|---|---|---|
| Headline | `Software Engineer \| Generative AI Engineer \| C++ · Python · Jenkins · Docker` | `Data Engineer \| Data Scientist \| Data Analyst \| Python · SQL · BigQuery · ETL` |
| Summary | Migration delivery, developer adoption of tests, and restored test reliability | Reporting scope at Ford and production ETL at GE |
| Skills order | Languages, GenAI, CI/CD, then testing | Data engineering, analytics, then ML/GenAI |
| Bullet order and framing | GE opens with migration and test redesign; Ford opens with plant reporting | GE opens with documentation ETL and migration; Ford opens with plant reporting |
| Projects | FaceNet; Formula Student under Education | FaceNet; Formula Student under Education |

**Why two resumes and not more:** more variants mean more upkeep and a longer gap list, with no better score. A third "Data Analyst only" or "Data Engineer only" file would differ from `data` only in the order of its headline titles, which the per-JD step already does in under a minute.

## 3. The honest limit on 95+

Jobscan scores your resume against **one job description**. Its own guidance is to aim for a match rate of 75% or higher; 95+ is your target and it is reachable only when the JD's required skills overlap your confirmed skills. JDs that require skills you have not confirmed (for example Spark, Airflow, a cloud data service, Excel, Tableau, statistics or A/B testing) will cap lower, and this folder will not add them as keywords to push the number. Section 5 lists them as **learn before claim**.

---

## 4. Architecture and decisions

**Files:** `resume_content.md` is the single source (shared BLOCKs, two VARIANTs). `python build_resume.py` writes `resume.html`. Print or save as PDF from the browser.

**Section headings (exactly, for ATS):** Summary, Skills, Experience, Projects, Education. One column, no tables, no icons.

**Section order**
- Software (1 page): Header, Summary, Skills, Experience (GE, then Ford), Projects, Education.
- Data (1 page): Header, Summary, Skills, Experience (GE, then Ford), Projects, Education. Both variants must fit on one A4 page without shrinking margins or fonts.

**Headline decision:** Jobscan checks job-title match, and the title text must appear on the page. The Data headline lists three exact titles in one line. "Data & AI Engineer" was rejected because it is rarely an exact JD title. The GE job title stays **Enterprise Application Engineer** (truthful for background checks).

**Bullet rules:** bold lead-in, past-tense verb, what and how (stack), number or outcome; at most 2 to 3 printed lines. Acronyms are spelled out once (Machine Learning (ML), Large Language Model (LLM), Retrieval-Augmented Generation (RAG), Extract, Transform, Load (ETL), Abstract Syntax Tree (AST)). **Co-built work says "Co-developed"** (code migration, memory-leak pipeline). The unit-test generator and the docs pipeline say "Built" and "Owned".

### How each Jobscan factor is met

| Jobscan factor | How it is met |
|---|---|
| **Hard skills** (high impact in Jobscan's own description) | Confirmed-skills Skills section, grouped; track keywords repeated in headline, summary and bullets; per-JD pass adds true missing keywords |
| **Soft skills** (medium impact) | Natural use of *collaborated*, *cross-functional*, *stakeholders*, *communicated*, *reviewers* in bullets that already state those facts |
| **Job-title match** | Exact titles in the headline; reorder per JD |
| **Education match** | `M.Tech, Computer Science & Engineering (Big Data Analytics)` and `B.Tech, Mechanical Engineering` with CGPA and dates |
| **Section headings** | The five standard headings above |
| **Measurable results** | ~200 APIs in scope; 15 working days; tests added in 7 repos; 5,226 functions passing in a separate run; 9 UI tests restored; dashboard used across 13 U.S. plants |
| **Date format** | `Mon YYYY – Mon YYYY` or `Mon YYYY – Present` everywhere |
| **File type** | Save as PDF from the HTML; plain text layer (no images of text) |
| **Word count / length** | 1 page each; the status bar in `resume.html` shows fit as printed |
| **Contact and searchability** | Name, phone, email, LinkedIn in the header line; GitHub and city are optional gaps |

---

## 5. Keyword banks (research: web_search, 17-Nov-2026, India, 0-3 years)

✅ **Claimed**: on your confirmed whitelist (`FACTS_LEDGER.md` 2c), or a project fact that may appear in a bullet.
⛔ **Learn before claim**: asked for by JDs but not confirmed by you. Never add these to the resume until you have used them.

### Software Engineer
| ✅ Claimed | ⛔ Learn before claim |
|---|---|
| C++ (C++14/17), C, Python, Groovy, Bash/shell scripting | Java, Spring Boot |
| data structures & algorithms, OOP / design patterns | JavaScript / TypeScript, React |
| Git / GitHub / GitFlow, Docker, Jenkins, CI/CD, GitHub Actions | Kubernetes, microservices, system design |
| unit tests / automated testing (Robot Framework, GoogleTest in bullets) | TDD, SonarQube, Postman, GraphQL |
| SQL, JSON / XML parsing, REST APIs as data sources | Linux / Unix, multithreading, STL (C++ JDs ask for these) |
| memory-leak remediation in C/C++ (bullet), code review, cross-functional | AWS / Azure / GCP, Agile / Scrum (not in the ledger) |

Sources: [Asmorix, Software Engineer skills 2026](https://www.asmorix.com/skills-required-for-software-engineer/); [Hire22, Software Engineer JD India 2026](https://www.hire22.ai/hr-trendz/software-engineer-job-description); [Naukri, Infosys C++ 1-3 years](https://www.naukri.com/job-listings-201026010159).

### GenAI / LLM Engineer
| ✅ Claimed | ⛔ Learn before claim |
|---|---|
| LLMs / prompt engineering, RAG, LangChain | LlamaIndex, Hugging Face, transformers, PyTorch |
| vector databases / embeddings search | named vector stores (pgvector, Pinecone, FAISS, ChromaDB, Qdrant) |
| agentic compile-and-fix loops, two-stage fixer + reviewer LLM pipeline (bullets) | agent frameworks and MCP (LangGraph, OpenAI Agents SDK, Claude Agent SDK) |
| Claude on AWS Bedrock (bullet only), Python, Docker, Git, CI/CD | OpenAI / Azure OpenAI / Gemini APIs, FastAPI / Flask |
| model evaluation, MLOps (MLflow, model deployment) | LoRA / PEFT fine-tuning, LLM-as-judge evals, guardrails, LangSmith / Langfuse, vLLM / Ollama |
| SQL (basic), REST APIs as data sources, JSON | AWS / Azure / GCP |

Sources: [Koenig AI Academy, AI Engineer India 2026](https://academy.kspl.tech/skills/ai-engineer); [Cognizant, GenAI Engineer](https://careers.cognizant.com/emea-nl/banen/00070230691/genai-engineer-architect/); [LinkedIn, Associate AI Engineer (0-2 yrs)](https://in.linkedin.com/jobs/view/associate-ai-engineer-genai-agentic-ai-at-cremisoft-ai-4481050334); [LinkedIn, Generative AI Engineer (0-1 yr)](https://in.linkedin.com/jobs/view/generative-ai-engineer-at-evnek-4486348390).

### Data Scientist
| ✅ Claimed | ⛔ Learn before claim |
|---|---|
| Python, pandas / NumPy, scikit-learn | statistics, hypothesis testing, A/B testing, experiment design |
| XGBoost / LightGBM, TensorFlow / Keras | PyTorch, statsmodels |
| classification / regression, clustering, feature engineering | NLP as a skill (it appears only in a project bullet) |
| model evaluation (precision/recall, ROC-AUC, cross-validation) | Tableau, Spark, Snowflake, AWS / Azure / GCP |
| data visualisation (matplotlib, seaborn, plotly), Power BI | causal inference, deep-learning NLP |
| computer vision (CNNs, FaceNet), LLMs / RAG, MLflow, SQL (BigQuery, MySQL), Git | |

Sources: [Koenig AI Academy, Data Scientist India 2026](https://academy.kspl.tech/skills/data-scientist); [Simplilearn, Data Scientist roadmap India 2026](https://www.simplilearn.com/career-roadmap/data-scientist-india).

### Data Engineer
| ✅ Claimed | ⛔ Learn before claim |
|---|---|
| Python, SQL (joins, CTEs, window functions), BigQuery, MySQL | Apache Spark / PySpark |
| ETL/ELT pipelines (idempotent, retry-safe, batch), JSON / XML parsing | Airflow (or Dagster) orchestration |
| REST APIs as data sources, Docker, Jenkins / CI/CD, Git, GitOps | dbt, Kafka |
| MLOps (MLflow, model deployment) | Snowflake, Databricks / Delta Lake, AWS Glue / Redshift / S3 |
| Artifactory (JFrog), GitHub Actions | data modelling (for example SCD Type 2), governance, Hadoop |

Sources: [Guvi, Data Engineer roles 2026](https://www.guvi.in/blog/role-blog/data-engineer-roles/); [Koenig AI Academy, Data Engineer India 2026](https://academy.kspl.tech/skills/data-engineer).

### Data Analyst
| ✅ Claimed | ⛔ Learn before claim |
|---|---|
| SQL (joins, CTEs, window functions), BigQuery, MySQL | Excel (Power Query, pivot tables): **the most requested analyst tool; confirm it if you have it** |
| Power BI, Qlik Sense, KPI / dashboard design | Tableau, QlikView, Looker |
| Python (pandas, NumPy, matplotlib), data cleaning / EDA, data visualisation | statistics: distributions, hypothesis testing, A/B test basics |
| dashboards for stakeholders, reporting, process mining (bullet) | R, DPDP / data-governance awareness |

Sources: [Koenig AI Academy, Data Analyst India 2026](https://academy.kspl.tech/skills/data-analyst); [Hire22, Data Analyst JD India 2026](https://www.hire22.ai/hr-trendz/data-analyst-job-description).

**Caveat on sources:** several are skills guides built from many postings, not single JDs. Treat them as direction; the JD you paste into Jobscan is the final authority.

### Learn-before-claim shortlist (highest payoff first)
1. **Excel (confirm) and statistics / A/B testing**: open the most Data Analyst and Data Scientist JDs.
2. **Spark / PySpark, then Airflow**: gate most Data Engineer JDs.
3. **One cloud platform** (AWS, Azure or GCP data services): appears in nearly every Data Engineer and GenAI JD.
4. **PyTorch or Hugging Face, plus a named vector store** (for example FAISS or pgvector): lifts GenAI / LLM JDs.
5. **Linux, multithreading, STL**: lifts C++ Software Engineer JDs. Confirm first; you may already know some.

---

## 6. Per-JD tailoring checklist (10 minutes)

1. Save the JD as `jd\<track>_<company>_<role>.txt` (naming in `jd\README.md`).
2. Open `resume.html#swe` or `#data`; click **Copy text**; paste into Jobscan with the JD. Note the score.
3. **Move the JD's exact title first** in the headline line of that variant in `resume_content.md`.
4. For each missing hard skill ask: do I really have it? **Yes**: add it to the Summary or Skills (one of your confirmed terms, in the JD's wording) and, if possible, into a bullet. **No**: skip it and add it to the learn list.
5. Add at most 6-10 true keywords. Do not stack synonyms.
6. Move the most relevant GE bullet to the top of the GE section.
7. Fill any `{{gap}}` the JD cares about (for example accuracy, leak count).
8. Run `python build_resume.py`; both variants must say "Fits 1 page".
9. Print to PDF (see `README.md`), re-scan, and log the before and after score in `jd\README.md`.
10. Mirror the headline on LinkedIn for the track you apply to most.

---

## 7. Honesty rules

- Claim a skill only if you can answer three follow-up questions about it. Section 5 of `FACTS_LEDGER.md` lists whitelisted skills with no bullet evidence; be ready for them.
- Co-built work says **Co-developed**. Say plainly what you built and what a teammate built.
- Every number traces to `FACTS_LEDGER.md` or the chat table above. Keep confirmed approximations labeled. Never add unsupported numbers.
- No keyword stuffing, no hidden or white text, no pasting JD sentences.
- Do not name colleagues or internal people on the resume.
- Keep wording plain and specific. Avoid hype words and filler adjectives; the builder's content rules exclude them.
- Gaps stay yellow and hidden in print until you fill them with true facts.
- **LinkedIn alignment:** the headline, the GE title (Enterprise Application Engineer) and the dates must match the resume. Use the Software headline or the Data headline, not a mix.

---

## FAANG reviewer lens

First six seconds: target title → company and official role → first two bullets → most credible number. SWE opens with ~200 deprecated APIs in scope and a 15-working-day migration run, then shows judgment and adoption across 7 repos. Data opens with live publishing that exposed existing APIs and dependencies, then shows delivery speed; Ford adds reporting adoption across 13 plants. Evidence comes before stack names.

## 8. Interview defensibility map

Stories are numbered as in `..\resume\RESUME_PLAYBOOK.md` section 5 (that folder is not edited). **Deltas** are where the new wording differs from the playbook, so update your spoken version.

| Resume bullet | Story | Hiring signal | Deltas to learn |
|---|---|---|---|
| API migration | Story 2: retrieval and code rewrites | Deliver Results, Scope | Co-developed. ~200 was the identified scope, not a count of merged rewrites. 15 working days; no acceptance percentage or whole-upgrade speedup |
| Test redesign | Story 1 and §8.1: eliminate separate manual updates | Judgment, Earn Trust | Tests added in 7 repos. Do not equate that with full coverage or apply separate counts to those repos |
| Unit-test generation | Story 3: dependency isolation and compile feedback | Invent and Simplify | Passing-function count is from a separate run. Keep version names off the resume without conflating results |
| Documentation CI/CD / ETL | Story 4: separate artifact publishing from deployment | Ownership, Invent and Simplify | Merged and live. Explain why the searchable portal helps developers find dependencies and reuse APIs. No adoption count |
| BOM-sync triage | From Kibana event to evidence and likely cause | Ownership, Dive Deep | User confirmed ownership; no measured time savings or production rollout claim |
| Memory-leak remediation | Story 7: error paths and review gate | Dive Deep | Co-developed and ran on real code; fixed/merged count unknown |
| Security fixes | Story 5: trace real findings and false positives | Dive Deep | 3 fixes and 2 disproved; separate from integration service work |
| 2406 upgrades / UI tests | Story 6: release readiness and UI breakage | Deliver Results | 5 service updates in February; the AngularJS-to-React change broke UI tests. SOA inputs are separate and still in build |
| Dev test reliability | Full temp storage interrupted test runs | Ownership, Bias for Action | Stable since July 2026; no quantified uptime. Explain why raising the storage cap was not the chosen fix |
| Pay-discrepancy dashboard / SQL | Story 8: recover history Excel exports missed | Customer focus, Scope | 13 U.S. plants, role-based access, BigQuery and Qlik Sense. No time-saved figure |
| Jira reporting | Story 10: replace a weekly status pull | Invent and Simplify | Manager used it; separate from payroll SQL |
| Process mining | Story 9: compare fit, integration and cost | Judgment | Tool name resolved. No recommendation or adoption claim |
| FaceNet | Story 11: delegate withdrawal with safeguards | Judgment | 92% is a match threshold. Top-10 selection is not publication or deployment |
| Formula Student | Design an intake under a restrictor rule | Ownership, Dive Deep | CFD values are at different locations, not before/after or physical validation |

### 8.1 Unit-test generator V3 (the redesign that closes Story 1)

Source: facts ledger §2d and the chat table above. Deployed and used by developers. No redesigned-version pass rate, coverage rate or defensible percentage improvement is claimed.

**Situation.** The first version generated tests per function and kept them apart from the source. When rolled out to 35+ repositories, every code change would have needed a manual test update.

**What you did.** You raised it with evidence from the first 2 repos, then rebuilt the generator at the **file level**:
1. **One test executable per production source file**, written to `Unit-test/<stem>/` beside the code. The link set is only the real source, that file's own `<stem>_stub_*` files and the test.
2. **Static include analysis** (comments and strings masked) sorts each include into the file's own header, a real toolchain header, or an external header. External headers are replaced by **auto-generated stub headers**. A real header sitting next to the source is switched off by defining its include guard on the command line and force-including the stub instead.
3. **The LLM (Claude on AWS Bedrock)** receives the header, the source, the headers to stub, a list of external calls as hints, the current files, and the last error.
4. **Validation gate before anything is saved.** It rejects disallowed or path-traversal file names, stubs that redefine a real header's guard, including a source file, redefining production functions, a test that does not include the real header, defining `main()`, and files with no `TEST` macro. **If any file fails, nothing is written.**
5. **Compile, link, run loop:** MSVC C++14 with GoogleTest/GoogleMock, up to 6 attempts. A condensed error digest goes back to the LLM, and it **stops early if the same error repeats**. Results are saved as GoogleTest XML.
6. **Safety and operations:** a SHA-256 fingerprint proves the production source never changed during a run. It also has parallel workers, atomic checkpoint/resume, a separate log for each stage, a dry-run mode and a per-file reset.

**Result.** Tests now live with the code they cover. Each test executable builds and runs independently. Baseline tests were added in seven repositories; senior developers add cases the generator misses.

**60-second version.**
> "My first unit-test generator worked, with all 5,226 functions passing in one module, but the tests lived apart from the source, so every code change meant a manual test update. Across 35-plus repos that wouldn't hold, so I raised it and rebuilt it at the file level. Each source file now gets its own GoogleTest executable in a folder beside it. A static pass over the includes generates stub headers for every outside dependency, so the file compiles in isolation without a Teamcenter server. Claude writes the test and stubs, but nothing is saved until a validation gate passes every file: no redefining production functions, the real header must be included, no `main`. Then it compiles, links and runs, and feeds errors back for up to six attempts, stopping early if it stops making progress. A hash check proves the production source is never touched. It's deployed now, and I'm setting up the metrics."

**Questions to expect, and the answer to have ready**
| Question | Answer from the code |
|---|---|
| How do stubs isolate Teamcenter headers? | Includes not found in the toolchain are classed as external and shadowed by `stub_include/<same path>`, which is first on the include path. A real sibling header is turned off by defining its guard (`/D`) and force-including the stub (`/FI`). A header with no guard is reported as an isolation failure, not forced |
| Why validate before writing? | LLM output is untrusted. One bad file (for example a redefined production function) would break the link or hide a real bug. It is all or nothing, so the folder is never left half-updated |
| How does the loop avoid running forever? | Maximum 6 attempts, plus an early stop when the normalized error digest repeats (paths, hex and numbers stripped) |
| How do you know the source isn't modified? | A SHA-256 hash of the source before and after the run. If they differ, the run is marked failed |
| Why per file, not per function? | It matches how C/C++ compiles and links (one translation unit), keeps the tests beside the code, and lets each file pass or fail on its own |
| What will you measure next? | Pass rate per file, attempts per file, failure stage (compile, link or run), and code coverage |

Interview-only scope fact: the saved run discovered **594 source files** in one module. That is discovery, not results, so keep it off the resume.

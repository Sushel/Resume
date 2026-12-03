# Resume content: single source for resume.html

How this file works:
- **Shared blocks** (`<!-- BLOCK: name -->`) hold each bullet once. A variant line `@name` pulls the block in, so editing a block updates every resume that uses it.
- **Variants** (`<!-- VARIANT: id | Label -->`): `# Name`, header lines (line 1 = headline, others = contact), `## Section`, `### Title | Organisation | Date`, `- bullet`, `@block`.
- `**bold**`, `[text](url)` and `{{open gap}}` (yellow on screen, hidden in print/PDF) are supported. Write gaps as optional suffixes so the sentence stays valid when they are hidden, for example `batch runs{{; N leaks fixed}}.`
- Run `python build_resume.py` after editing, then open `resume.html#swe` or `resume.html#data`.
- **Two resumes:** `swe` (Software Engineer / GenAI-LLM Engineer) and `data` (Data Engineer / Analytics). Both carry the same facts; each leans to its track through headline, summary, skills and bullet order.
- Skills use only the whitelist (`FACTS_LEDGER.md`, 2c). Numbers trace to the ledger or confirmed answers in `RESUME_STRATEGY.md`. AWS Bedrock, GoogleTest and Teamcenter appear only inside bullets and summaries.
- Previous version: `resume_content.backup_2026-12-01.md`.
- Memory-free numbers come from PR #207 (merged through another branch): net change in free calls (`SAFE_SM_FREE`, `MEM_free`, `GEAE_free_char_array`) vs develop, whitespace ignored. Result: +3,548 net frees, 321 files, 22 modules, out of 705 C/C++ source files in the repo.

## Diagnostic map (how this version targets 2/2 on both checklists)

| Checklist category | Where the resume answers it |
|---|---|
| Positioning: problem solved, specialist, 5–7 s read | Headline names one specialty per track; summary line 1 states the problem solved (slow, risky legacy C/C++ work / manual reporting) |
| First impression: outcome summary, numbers, no generic opener, social proof | Summary opens with the brand line, carries 3 numbers, names GE Aerospace and Ford; credibility: production use, 13 plants, 7 repos, VIT SET top 10 |
| Achievements: "Achieved X by doing Y", action verbs, metrics | Every bullet starts with the result (Completed, Prevented, Replaced, Closed…), then how, then tools; key numbers bolded |
| Relevance: customised, transferable, irrelevant reduced, safe choice | Two variants with different order and trims; risk-reducing details kept (reviewer gate, read-only queries, disproved findings, stable since July 2026) |
| Structure & readability | One column, one page, no topic labels on work bullets, bold only on numbers |
| ATS & keywords | Full terms plus acronyms (RAG, AST, LLM, CI/CD, ETL); skills grouped and specific; tune 5–8 JD keywords per application |
| Personal brand: unique, curiosity, credibility | "Mechanical engineer turned software engineer"; Formula Student intake design; LLM tools with review gates; top-10 project |
| Interview signals (outcomes, business impact, risk reduction, narrative hooks) | Each bullet is a 60-second story opener with a result and a trade-off: see RESUME_PLAYBOOK stories |

<!-- BLOCK: contact -->
+91-9080886893 | sushel1p618@gmail.com | [linkedin.com/in/sushel-p-aba551205](https://www.linkedin.com/in/sushel-p-aba551205/) | Chennai, India (open to Bengaluru, Hyderabad)

<!-- BLOCK: ge_title -->
### Enterprise Application Engineer | GE Aerospace | Jul 2025 – Present

<!-- BLOCK: ge_migration -->
- Completed the Teamcenter 2406 migration of **~200 deprecated C/C++ APIs** in **15 working days** by co-developing a Retrieval-Augmented Generation (RAG) pipeline: mined deprecations from Siemens header macros, extracted each function with libclang Abstract Syntax Tree (AST) parsing, rewrote code with Claude on AWS Bedrock across 8 parallel workers, then re-scanned the code for any deprecated calls left.

<!-- BLOCK: ge_unittest -->
- Built an LLM GoogleTest generator whose first version **passed (not just compiled) 5,226 of 5,226 functions** in one module and produced **1,038 test files across 128 classes** in a shared library, using per-function generation, auto-generated C/C++ dependency stubs and a compile-and-fix loop.

<!-- BLOCK: ge_judgment -->
- Prevented a test rollout that would have added manual work to every code change: showed that detached generated tests had to be hand-updated with each source edit, rebuilt them to run beside the source, and seeded baseline tests that developers now extend in **7 repositories**.

<!-- BLOCK: ge_docs_swe -->
- Gave developers searchable, versioned C/C++ API documentation by owning an automated Doxygen pipeline end to end: a Dockerized Doxygen and Python generator plus a Groovy Jenkins shared-library step that maps GitFlow branches to dev/qa/prod, stores builds in Artifactory and deploys through GitOps to a GitHub Pages portal. Chose GitHub Pages after prototyping S3 and JFrog hosting.

<!-- BLOCK: ge_docs_data -->
- Made C/C++ APIs searchable by automating documentation from Doxygen code comments: a Dockerized pipeline parses Doxygen XML into versioned JSON with Python and publishes dev/qa/prod releases to a GitHub Pages portal through Jenkins, Artifactory and GitOps, with no change to each library's source.

<!-- BLOCK: ge_memleak -->
- Added **~3,500 missing memory frees** across **321 source files in 22 modules** of production Teamcenter C/C++ code by co-developing a two-stage LLM pipeline: one model proposed each fix on normal and error paths, a second reviewer model had to approve it before write-back, and checkpoint/resume kept long batch runs recoverable.

<!-- BLOCK: ge_remediation -->
- Narrowed Teamcenter BOM-sync failures to likely root causes with a LangChain Graph RAG agent that combines Kibana logs, read-only Oracle queries and Neo4j vector search, so triage starts from evidence instead of manual log digging.

<!-- BLOCK: ge_platform -->
- Closed **3 security-scan findings** in a shared Teamcenter C++ library and disproved **2 more** through code-path analysis, avoiding risky changes to stable production code.

<!-- BLOCK: ge_upgrade -->
- Upgraded **5 Teamcenter integration services** to 2406 and restored **9 Robot Framework UI tests** after Active Workspace moved from AngularJS to React, keeping regression checks reliable through the upgrade.

<!-- BLOCK: ge_soa -->
- Opened up service-level testing the rich client cannot run: mapped Active Workspace service calls by module, gathered parameters and sample data across teams, and wrote Python scripts that combine them into one test configuration (in build phase).

<!-- BLOCK: ge_ops -->
- Ended recurring storage-related UI test failures with a scheduled cleanup that frees up to **60% of a 2 GB temp volume** once usage passes 80%; **stable since July 2026**.

<!-- BLOCK: ford_title -->
### Data Analytics Intern | Ford Business Solutions | Aug 2024 – May 2025

<!-- BLOCK: ford_dashboard -->
- Replaced manual spreadsheet tracking of pay discrepancies across **13 U.S. plants** with a Qlik Sense dashboard that gives plant and HR leaders role-based views of current and historical cases, by plant, wage type and status.

<!-- BLOCK: ford_kpis_sql -->
- Removed spreadsheet export limits by joining and reconciling payroll sources in BigQuery SQL, so managers could track backlogs, resolution times and repeat cases in one place.

<!-- BLOCK: ford_jira -->
- Automated the team's weekly manual status report with a Jira REST API dashboard used by the team manager.

<!-- BLOCK: ford_mining -->
- Recommended Microsoft Power Automate Process Mining as a Celonis alternative after comparing it with Process Science on integration, cost and data limits; the team chose Process Science for cost.

<!-- BLOCK: facenet -->
- **FaceNet Nominee Withdrawal, selected in VIT SET's top 10 for publication:** Let someone who cannot reach a bank nominate a person to withdraw for them; the point-of-sale demo matched the nominee's live face against 3 enrolled photos (**92% match threshold**) and also enforced location, time-window and amount limits.

<!-- BLOCK: chess -->
- **Chess-Piece Image Classifier:** Trained a computer-vision CNN with TensorFlow/Keras across multiple GPUs{{; N% test accuracy}}.

<!-- BLOCK: ev -->
- **EV Price Prediction:** Predicted electric-vehicle prices using Machine Learning regression and feature engineering{{; best model, R²}}.

<!-- BLOCK: cartoon -->
- **Image Cartoonization:** Converted photos to cartoon-style images in 2–31 s by image quality; NLP generated a short story.

<!-- BLOCK: education -->
## Education
### M.Tech, Computer Science & Engineering (Big Data Analytics) | Vellore Institute of Technology, CGPA 8.2 | May 2025
### B.Tech, Mechanical Engineering | SRM Institute of Science and Technology, Kattankulathur, CGPA 8.67 | May 2023
- Led **2 juniors** on the Formula Student engine intake, designed around a 20 mm restrictor; Ansys CFD modeled 20 m/s at the inlet and 35–37 m/s at the outlet.
- Internships: CVRDE, DRDO (tilt-angle calculations for India's light tank, Jun–Jul 2022); Azeriri, IIT Madras Research Park incubatee (delta robot that inspects battery packs for defects, Jul–Aug 2022).

<!-- VARIANT: swe | Software Engineer -->
# Sushel P
Software Engineer | LLM Automation for Legacy C/C++ | C++ · Python · Jenkins · Docker
@contact

## Summary
Which part of your codebase has a “do not touch” sign on it? I’m the engineer who touches it, fixes it, then automates the fix. At GE Aerospace on Siemens Teamcenter PLM, I co-developed Large Language Model (LLM) pipelines that migrated **~200 deprecated APIs** in **15 working days** and added **~3,500 missing memory frees** across **22 modules** of production C/C++, with a reviewer on every change. Mechanical engineer by training. Hand me the next sign.

## Skills
- **Languages:** C++ (C++14/17), C, Python, Bash, Groovy, SQL
- **GenAI:** LLMs, RAG, LangChain, vector databases, embedding search, agentic compile-and-fix loops
- **CI/CD and testing:** Jenkins shared libraries, Docker, Git, Artifactory, CMake, Robot Framework, Doxygen, libclang

## Experience
@ge_title
@ge_migration
@ge_unittest
@ge_judgment
@ge_docs_swe
@ge_memleak
@ge_remediation
@ge_platform
@ge_upgrade
@ge_soa
@ge_ops
@ford_title
@ford_dashboard
@ford_jira

## Projects
@facenet

@education

<!-- VARIANT: data | Data Engineer / Analytics -->
# Sushel P
Data Engineer | Analytics Pipelines & BI | Python · SQL · BigQuery · Qlik Sense · ETL
@contact

## Summary
Which part of your data stack has a “do not touch” sign on it? I’m the engineer who touches it, fixes it, then automates the fix. At GE Aerospace I built a Dockerized Python and Jenkins pipeline that publishes versioned API documentation, and co-developed Python and Large Language Model (LLM) pipelines across **321 source files**. M.Tech in Big Data Analytics, with BigQuery SQL and Qlik Sense from Ford. Hand me the next sign.

## Skills
- **Data engineering:** Python, BigQuery, SQL (joins, CTEs, window functions), ETL/ELT pipelines, JSON/XML, Docker, Jenkins
- **Analytics and BI:** Qlik Sense, Power BI, pandas, NumPy, KPI design, data visualization
- **Machine learning:** scikit-learn, TensorFlow/Keras, classification, feature engineering, model evaluation, LLMs, RAG

## Experience
@ge_title
@ge_docs_data
@ge_remediation
@ge_migration
@ge_unittest
@ge_judgment
@ge_memleak
@ge_ops
@ford_title
@ford_dashboard
@ford_kpis_sql
@ford_jira
@ford_mining

## Projects
@facenet

@education

<!-- BLOCK: ai_migration -->
- Finished a platform upgrade on a tight timeline: migrated **~200 deprecated C/C++ APIs** to Teamcenter 2406 in **15 working days** with a co-developed Retrieval-Augmented Generation (RAG) pipeline that grounded every rewrite in the exact API signatures (libclang Abstract Syntax Tree parsing, Claude on AWS Bedrock, 8 parallel workers), then re-scanned for anything missed.

<!-- BLOCK: ai_memfree -->
- Made production code safer at scale: added **~3,500 missing memory frees** across **321 source files in 22 modules** with a co-developed two-stage LLM pipeline in which one model proposed each fix and a second reviewed it before any code changed; checkpoint/resume kept long runs recoverable.

<!-- BLOCK: ai_unittest -->
- Automated unit-test creation for legacy C++: built an LLM GoogleTest generator that feeds compiler errors back until tests build and run; its first version **passed (not just compiled) 5,226 of 5,226 functions** in one module and produced **1,038 test files across 128 classes**.

<!-- BLOCK: ai_triage -->
- Took the guesswork out of production incident triage: built a LangChain Graph RAG tool that narrows BOM-sync failures to likely root causes from Kibana logs, read-only Oracle queries and Neo4j vector search, with no write access to production data.

<!-- BLOCK: ai_stakeholders -->
- Turned scattered requirements from several teams into one plan: gathered parameters and sample data for Active Workspace service calls the rich client cannot test, and wrote Python scripts that build a single test configuration (in build phase).

<!-- VARIANT: ai | AI Engineer -->
# Sushel P
AI Engineer | Applied GenAI & LLM Systems | Python · RAG · LangChain · C++
@contact

## Summary
Which system at your company has a “do not touch” sign on it? I’m the engineer who touches it, fixes it, then automates the fix with Large Language Models (LLMs). At GE Aerospace I co-developed RAG and LLM pipelines with review gates on every output: **~200 deprecated APIs** migrated in **15 working days**, **~3,500 missing memory frees** added across **22 modules**, and unit tests generated for legacy C++. Hand me the next sign.

## Skills
- **Generative AI:** LLMs, RAG, LangChain, vector databases, embedding search, agentic compile-and-fix loops
- **Machine learning and data:** scikit-learn, TensorFlow/Keras, classification, model evaluation, pandas, SQL, BigQuery
- **Engineering:** Python, C++ (C++14/17), C, Docker, Jenkins shared libraries, Git, libclang

## Experience
@ge_title
@ai_migration
@ai_memfree
@ai_unittest
@ai_triage
@ge_judgment
@ai_stakeholders
@ge_docs_swe
@ford_title
@ford_dashboard
@ford_kpis_sql
@ford_mining

## Projects
@facenet

@education

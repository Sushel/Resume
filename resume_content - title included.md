# Resume content: single source for resume.html

How this file works:
- **Shared blocks** (`<!-- BLOCK: name -->`) hold each bullet once. A variant line `@name` pulls the block in, so editing a block updates every resume that uses it.
- **Variants** (`<!-- VARIANT: id | Label -->`): `# Name`, header lines (line 1 = headline, others = contact), `## Section`, `### Title | Organisation | Date`, `- bullet`, `@block`.
- `**bold**`, `[text](url)` and `{{open gap}}` (yellow on screen, hidden in print/PDF) are supported. Write gaps as optional suffixes so the sentence stays valid when they are hidden, for example `batch runs{{; N leaks fixed}}.`
- Run `python build_resume.py` after editing, then open `resume.html#swe` or `resume.html#data`.
- **Two resumes:** `swe` (Software Engineer / GenAI-LLM Engineer) and `data` (Data Scientist / Data Engineer / Data Analyst). Both carry all the work; each leans to its track through headline, summary, skills and bullet order.
- Skills use only the whitelist (`FACTS_LEDGER.md`, 2c). Numbers trace to the ledger or confirmed answers in `RESUME_STRATEGY.md`.

<!-- BLOCK: contact -->
+91-9080886893 | sushel1p618@gmail.com | [linkedin.com/in/sushel-p-aba551205](https://www.linkedin.com/in/sushel-p-aba551205/){{ | github.com/username}} | {{City, }}India

<!-- BLOCK: ge_title -->
### Enterprise Application Engineer | GE Aerospace | Jul 2025 – Present

<!-- BLOCK: ge_remediation -->
- **BOM-sync triage:** Built a LangChain Graph RAG agent that narrowed Teamcenter sync failures to likely causes using Kibana logs, read-only Oracle queries and Neo4j vector search.

<!-- BLOCK: ge_unittest -->
- **Unit-test generation:** Built a GoogleTest generator with C/C++ dependency stubs. A clean compile was only the first checkpoint: 5,226/5,226 functions passed in one module; 1,038 test files generated across 128 classes in a shared library.

<!-- BLOCK: ge_migration -->
- **API migration:** Ran a 15-working-day migration covering ~200 deprecated C/C++ APIs for Teamcenter 2406. Co-developed the pipeline using Retrieval-Augmented Generation (RAG) and libclang Abstract Syntax Tree (AST) extraction.

<!-- BLOCK: ge_docs_swe -->
- **Documentation publishing:** Shipped a Dockerized Doxygen and Python pipeline, splitting Jenkins publishing from GitOps deployment. API documentation got a search bar; setup takes about 7 Jenkinsfile lines.

<!-- BLOCK: ge_docs_data -->
- **Documentation ETL:** Shipped an Extract, Transform, Load (ETL) pipeline that turned Doxygen XML into versioned JSON in Python and published it through Jenkins and GitOps so developers could find APIs and trace dependencies.

<!-- BLOCK: ge_memleak -->
- **Memory-leak remediation:** Co-developed a pipeline run on production C/C++ code that proposed and reviewed fixes for missing cleanup on normal and error paths{{; N leaks fixed}}.

<!-- BLOCK: ge_judgment -->
- **Test rollout redesign:** Flagged that detached tests required manual updates with each code change. Rebuilt tests to run beside the source; developers now extend baseline tests added in 7 repositories.

<!-- BLOCK: ge_platform -->
- **Security findings closed:** Fixed 3 scan findings in a shared Teamcenter C++ library and disproved 2 more through code-path analysis.

<!-- BLOCK: ge_upgrade -->
- **Platform upgrade readiness:** Updated 5 Teamcenter integration services to 2406 and restored 9 Robot Framework UI tests after Active Workspace migrated from AngularJS to React.

<!-- BLOCK: ge_soa -->
- **Service test inputs:** Mapped calls by module and gathered parameters and sample data across teams for checks the rich client cannot run. Unified test configuration remains in build phase.

<!-- BLOCK: ge_ops -->
- **Dev test reliability:** Stopped storage-related UI test failures with a scheduled cleanup that frees up to 60% of a 2 GB temp volume above 80% usage; stable since July 2026.

<!-- BLOCK: ford_title -->
### Data Analytics Intern | Ford Business Solutions | Aug 2024 – May 2025

<!-- BLOCK: ford_dashboard -->
- **Pay-discrepancy dashboard:** Replaced manual spreadsheet tracking across 13 U.S. plants with a Qlik Sense dashboard that surfaced historical cases and gave plant and HR leaders role-based views.

<!-- BLOCK: ford_kpis_sql -->
- **Payroll data reconciliation:** Joined and reconciled sources in BigQuery SQL so managers could track backlogs, resolution times and repeat cases without spreadsheet export limits.

<!-- BLOCK: ford_jira -->
- **Jira status reporting:** Replaced the team's weekly manual status pull with a Jira REST API dashboard used by the team manager.

<!-- BLOCK: ford_mining -->
- **Process mining evaluation:** Compared Microsoft Power Automate Process Mining and Process Science on integration, cost and data limits to assess alternatives to Celonis{{; recommended …}}.

<!-- BLOCK: facenet -->
- **FaceNet withdrawal verification:** Built face matching for a delegated withdrawal demo selected in VIT SET's top 10 for publication. A face match was not the only check: the demo enforced location, time and amount limits.

<!-- BLOCK: chess -->
- **Chess-Piece Image Classifier:** Trained a computer-vision CNN with TensorFlow/Keras across multiple GPUs{{; N% test accuracy}}.

<!-- BLOCK: ev -->
- **EV Price Prediction:** Predicted electric-vehicle prices using Machine Learning regression and feature engineering{{; best model, R²}}.

<!-- BLOCK: cartoon -->
- **Image Cartoonization:** Converted photos to cartoon-style images in 2–31 s by image quality; NLP generated a short story.

<!-- BLOCK: education -->
## Education
### M.Tech, Computer Science & Engineering (Big Data Analytics) | Vellore Institute of Technology, CGPA 8.2 | May 2025
### B.Tech, Mechanical Engineering | SRM Institute of Science and Technology, Kattankulathur, CGPA 8.67 | 2023
- **Formula Student intake:** Led 2 juniors and designed around a 20 mm restrictor; Ansys CFD modeled 20 m/s at the inlet and 35–37 m/s at the outlet. Engine intake before API intake.

<!-- VARIANT: swe | Software Engineer -->
# Sushel P
Software Engineer | Generative AI Engineer | C++ · Python · Jenkins · Docker
@contact

## Summary
C++ and Python engineer who co-developed a 15-working-day API migration and rebuilt tests now used across 7 repositories. Built Large Language Model (LLM) tools for test generation and failure triage.

## Skills
- **Languages:** C++ (C++14/17), C, Python, Bash, Groovy, SQL
- **GenAI:** LLMs, RAG, LangChain, vector databases, embedding search, agentic compile-and-fix loops
- **CI/CD and testing:** Jenkins shared libraries, Docker, Git, Artifactory, CMake, Robot Framework, Doxygen, libclang

## Experience
@ge_title
@ge_migration
@ge_judgment
@ge_unittest
@ge_ops
@ge_docs_swe
@ge_remediation
@ge_memleak
@ge_platform
@ge_upgrade
@ge_soa
@ford_title
@ford_dashboard
@ford_jira

## Projects
@facenet

@education

<!-- VARIANT: data | Data (Scientist · Engineer · Analyst) -->
# Sushel P
Data Engineer | Data Scientist | Data Analyst | Python · SQL · BigQuery · ETL
@contact

## Summary
Built pay-discrepancy reporting used across 13 U.S. plants and a live data pipeline that made C/C++ APIs searchable. M.Tech in Big Data Analytics; built SQL, Python and Large Language Model (LLM) pipelines.

## Skills
- **Data engineering:** Python, BigQuery, SQL (joins, CTEs, window functions), ETL/ELT pipelines, JSON/XML, Docker, Jenkins
- **Analytics and BI:** Qlik Sense, Power BI, pandas, NumPy, KPI design, data visualization
- **Machine learning:** scikit-learn, TensorFlow/Keras, classification, feature engineering, model evaluation, LLMs, RAG

## Experience
@ge_title
@ge_docs_data
@ge_migration
@ge_judgment
@ge_unittest
@ge_remediation
@ge_memleak
@ge_ops
@ge_platform
@ge_upgrade
@ford_title
@ford_dashboard
@ford_kpis_sql
@ford_jira
@ford_mining

## Projects
@facenet

@education

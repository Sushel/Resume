# PLM ID (`ge-aero/teamcenter_plmid`): full project deep dive and interview prep

Source: <https://github.com/ge-aero/teamcenter_plmid>, cloned to [teamcenter_plmid](../../teamcenter_plmid/) (default branch `develop`).
Analysed on 2026-11-17: all 118 tracked files on `develop`, all 32 remote branches, all 790 commits.
Checked locally: **101/101 tests pass** (Python 3.11.13, 6.6 s). A local smoke run was also done; see section 15.

> This is a study file. It is **not** resume content, and nothing in `resume_content.md` was changed.
> It has no secrets, passwords, cipher blobs or e-mail addresses. Org content-exclusion policy blocks `nagios/config/*.cfg|*.env`, so they were not read. Their format comes from `nagios/README.md`.

---

## 0. Read this first: who wrote this repo (from git)

| Fact | Evidence |
|---|---|
| Your ID (270003853) or name does not appear in any commit, author, committer, PR merge or file, on any branch | `git log --all`, `git grep` across all remotes |
| The shipped app (`develop`) was written mostly by one engineer, Giri Prashanth (AEROAD\307005326): **148 of 211** non-merge commits and **~13.4k of ~14.8k surviving lines** (git blame, ~91%) | `git shortlog -sne --no-merges origin/develop`, `git blame` |
| Other `develop` contributors: Keerthy V (QA/Prod configs, Dev/Captain-America selector, TPM parsing; ~1k lines), Misty Sebastian (repo setup, CI workflows, releases), Gary Anderson + AEROAD/223080695 (SSO enablement, values), Kaushik Joshi (Darkwing) | same |
| The whole dashboard (Phase 1 + Phase 2, 5,171 lines) arrived in one commit `a8eaa26` on 2026-08-28, squashed from 24 commits written on 2026-08-27 on `feature/nagios-dashboard-openshift`. It carries a `Co-Authored-By: Claude Opus 4.6` trailer | `git show a8eaa26` |
| The `plm_aiops` lineage has the same git root as Ahmed Al-Zawawi's earlier PLM ID app (Aug 2025 to Mar 2026, ~400 commits). On 2026-06-27, AEROAD\570007219 **replaced** that app with an "MCP POC" multi-agent monitor (207 files deleted, 25 added). The current `plm_aiops` code is about 60% 570007219 and 40% 307005326 by git blame, with 0 lines from Ahmed. See section 24 | root commit `c7efac8`, commit `ce14542`, `git blame` |
| 13 distinct authors over the repo's lifetime | `git shortlog -sne --all` |

**Practical consequence:** the org repo's history is visible to any GE interviewer or reference. You can't claim "built 100% on my own" without it being disproved in about a minute. The defensible path is to learn the system as deeply as this document allows, and then describe **exactly what you personally did** (if you worked on it: e.g., deployed it, tested it, wrote configs, debugged SSO, onboarded an environment, extended a plugin). Section 18 has questions that test real understanding. They are useful whatever your role was.

---

## 1. Elevator pitch (what the product is)

**30 seconds:** PLM ID ("PLM Insight Dashboard") is an internal monitoring dashboard for GE Aerospace's Teamcenter PLM landscape. It reads live host and service health from Nagios XI. It groups hosts by Teamcenter role (web tier, pool managers, Solr, FMS, ECS, Oracle, dispatchers) and stores metrics in PostgreSQL for trends and availability heat-maps. It evaluates threshold alert rules with email runbook guidance, and it shows Teamcenter-specific KPIs: pool-manager warm/cold servers, RAC login/query time from TPM scenarios, JBoss JVM heap/threads, and AWC login/search time from Robot Framework runs. It is a FastAPI + jQuery app, containerised and deployed by Helm to OpenShift, with SSO through an oauth2-proxy sidecar, and promoted dev → qa → prod through Jenkins + GitOps.

**2 minutes:** add the custom Nagios plugins (JMX pool check in Java, JBoss heap via `jcmd`, TPM CSV reader in PowerShell). Add the config-driven regex grouping, the stale-tolerant TTL cache, the "sustained breach" alert semantics and the per-environment (Dev vs Captain America) scoping.

---

## 2. The problem it solves

- Teamcenter is a multi-tier system: JBoss web tier → pool manager (TcServer processes) → FMS/FSC file servers → Oracle DB → Solr/ZooKeeper search → Windows dispatchers → AWC (Active Workspace) web client. When users say "Teamcenter is slow", support has to check many hosts and services.
- Nagios XI already ran checks, but its UI is a flat list of hosts and services with no **Teamcenter-role view**, no **Teamcenter KPIs** (pool health, login time) and no **history/trends tailored to PLM support**. Alert-mail context was also limited.
- PLM ID adds:
  1. a role-grouped single pane of glass,
  2. Teamcenter-aware metrics that Nagios lacked (custom plugins),
  3. 90-day history: trends, availability %, heat-map,
  4. config-driven alert rules with recommended actions in the mail,
  5. SSO access controlled by Saviynt groups,
  6. one codebase serving dev/qa/prod through config only.
- Users: PLM support / admin team. Admins can change settings, alert rules, mute/snooze, and send test mail.

### Teamcenter and monitoring glossary (you must know these)

| Term | Meaning in this project |
|---|---|
| **RAC** | Rich Application Client (thick client). "RAC LOGIN/QUERY" KPIs come from TPM scenarios |
| **AWC** | Active Workspace Client (web UI). "AWC LOGIN/SEARCH" KPIs come from Robot Framework `output.xml` uploads |
| **Pool Manager / TMC** | Server pool of `tcserver` processes. **Warm** = started, DB connection established, waiting for a user; **assigned** = bound to a user session; **warming_up** = started, still initialising; **cold** = started but did not report back to the server manager within the configured time (Siemens default 5 min), i.e. stuck or failed. Few warm or many cold → users wait or get "No business server instances are available" at login. See section 21.3 |
| **Mgmt Console (TMC)** | Teamcenter Management Console that exposes the pool MBeans over **JMX** |
| **TPM** | Teamcenter Performance Monitor: a stress/scenario tool on the dispatcher that logs per-scenario timings (login, query, ops) to a CSV |
| **FMS / FSC / OFS** | File Management System; FSC = FMS Server Cache (server-side file process); OFS appears only as "Process OFS client" on prod FSC hosts, and its exact meaning isn't confirmed by the repo, so ask the team. See section 21.4 |
| **ECS** | The repo calls it "Enterprise cache server" (ports 5242 primary / 4243 secondary). It is a GE-side service with its own log and Java source, **not a standard Siemens component name I could verify**, so ask the team. Not AWS ECS (which the AIOps lineage also uses). See section 21.5 |
| **Dispatcher** | Windows translation/dispatch service hosts (`TCEDWDIS…`, `TCEPWDIS…`) |
| **NCPA** | Nagios Cross-Platform Agent on every monitored host (port **5693**); runs local plugins |
| **statusjson.cgi** | Nagios Core CGI that returns JSON host/service status. The dashboard's only data source |
| **perf_data** | Nagios plugin output after the pipe: `label=value[UOM];warn;crit;min;max` |
| **Captain America (CA)** | A separate Teamcenter environment on a single host (`tcedlent210`) monitored by the same DEV Nagios. Hence the Dev/CA selector |
| **devus / qa3 / evn** | Deployment instance names for dev / qa / prod |
| **Saviynt** | Identity governance tool; users request `APP_PLMID_Users` / `APP_PLMID_Admins` |
| **AppOn / PingFederate** | GE's OIDC app registration / IdP (`auth.sso.geaerospace.com`) |
| **Proteus** | GE's OpenShift (OCP) platform |

---

## 3. Architecture end to end

```
                          (TC hosts: JBoss, Pool Mgr, Solr, FMS, ECS, Oracle proxy, Windows dispatchers)
                                   │  NCPA agent :5693 runs local plugins:
                                   │  check_jboss.sh · check_tmc_pools.sh→CheckTMCPools.java (JMX)
                                   │  check_tpm_scenario.ps1 (reads TPM CSV) · check_winservice.ps1
                                   │  check_tcp_port.ps1 · check_service.sh · built-in cpu/mem/disk
                                   ▼
                         Nagios XI (per env)  ── stores latest state + perf_data
                                   │  HTTPS GET statusjson.cgi?query=hostlist|servicelist&details=true
                                   │  (basic auth from NAGIOS_API_KEY "user:pass"; verify_ssl per env)
                                   ▼
┌──────────────────────── OpenShift pod (namespace teamcenter) ───────────────────────────────┐
│  oauth2-proxy sidecar :4180  ──(X-Forwarded-User / X-Forwarded-Groups)──►  FastAPI :8080    │
│   OIDC with PingFederate                                                   (uvicorn)        │
│                                                                                              │
│  FastAPI app                                                                                 │
│   ├─ LIVE PATH:  /api/status,/api/host,/api/uptime,/api/tmc,/api/tpm,/api/jboss              │
│   │      StatusService ─► NagiosAdapter (httpx async) ─► TTLCache(20s, serve-stale-on-error) │
│   ├─ HISTORY PATH: APScheduler every poll_interval (30s)                                     │
│   │      CollectorService ─► parse perf_data ─► MetricSnapshot rows ─► AlertEngine           │
│   │      ─► AlertEvent rows ─► EmailNotifier (aiosmtplib, STARTTLS :587)                     │
│   │      daily retention job deletes > 90 days                                               │
│   ├─ /api/trends/*  (TrendService queries MetricSnapshot)                                    │
│   ├─ /api/alerts/*  (list, history, mute, snooze, delete override)                           │
│   ├─ /api/settings, /api/alert-rules, /api/notifications/test (admin)                        │
│   ├─ /api/perf/*    (Robot Framework output.xml upload → PerfTestRun/PerfKeywordTiming)      │
│   └─ /static + /    (jQuery SPA, Chart.js, SheetJS)                                          │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
          │ asyncpg + SSL                                    ▲ HTTPS (TLS edge route)
          ▼                                                  │
   Shared PostgreSQL (db tcplmid, schema PLMID)       Browser (PLM support users)
   (SQLite fallback for local dev)                    Robot Framework job (X-API-Key upload)
```

Key design idea: **PLM ID never talks to Teamcenter directly.** Nagios + NCPA plugins collect everything, and PLM ID reads and interprets Nagios. It also has an adapter abstraction (`BaseAdapter`) so CloudWatch or Kubernetes sources could be added later.

Two independent read paths:
1. **Live** (what is the state *now*): on request, cached for 20 s.
2. **Historical** (what happened): a background job snapshots metrics every poll interval into Postgres. Trends and alerts read only from the DB.

---

## 4. Tech stack and why each piece

| Layer | Choice | Why / what to say |
|---|---|---|
| API | **FastAPI 0.115** + **uvicorn** | async I/O (Nagios HTTP, DB, SMTP all awaitable), Pydantic validation, `Depends` for auth/env scoping, auto OpenAPI |
| HTTP client | **httpx.AsyncClient** (timeout 15 s, basic auth, `verify` flag) | non-blocking calls to Nagios; one shared client (connection pooling) closed on shutdown |
| Config | **pydantic / pydantic-settings** + **PyYAML** | env vars (`Settings`) for secrets, YAML (`AppConfig`) for non-secret per-environment rules |
| DB | **SQLAlchemy 2.0 async** + **asyncpg** (Postgres) / **aiosqlite** (local) | same ORM code for prod and laptop; `pool_pre_ping`, pool 10 + overflow 20 |
| Scheduling | **APScheduler AsyncIOScheduler** | runs in the same event loop as FastAPI. No Celery/Redis needed for a 30 s poll |
| Email | **aiosmtplib** | async SMTP with STARTTLS to the GE relay |
| XML | **defusedxml** | blocks XXE / billion-laughs on the upload endpoint |
| Frontend | jQuery 3.7, **Chart.js 4** (+ date-fns adapter, annotation plugin), **SheetJS xlsx** | no build step; static files served by FastAPI; simple for an ops team to maintain |
| Monitoring | Nagios XI + NCPA, custom plugins in Bash, Java (JMX), PowerShell | reuse existing enterprise monitoring instead of building collectors |
| Packaging | Docker `python:3.11-slim`, non-root user | small image, OpenShift-friendly |
| Deploy | Helm chart → OpenShift Route/Service/Deployment/ConfigMap/Secret; GitOps request via Jenkins shared library | standard GE `tc-cicd-shared-library` pattern |
| Quality | pytest + pytest-asyncio (101 tests), SonarQube, Darkwing scan, CodeQL/Dependabot fixes | |

---

## 5. Repository map: every file and why it is there

```
app/
  main.py               FastAPI app, lifespan startup/shutdown, live endpoints, env scoping dependency
  config.py             Settings (env vars/.env) + AppConfig (YAML) pydantic models, load_config()
  auth.py               User dataclass, header-based authz (groups from oauth2-proxy), require_admin
  db.py                 async engine/session factory, schema search_path, create_all, close
  models.py             API response models (HostStatus, ServiceStatus, GroupStatus, DashboardResponse…)
  models_db.py          ORM tables: metric_snapshots, alert_events, alert_overrides, settings,
                        perf_test_runs, perf_keyword_timings
  scheduler.py          APScheduler jobs: collection cycle (collect→evaluate→notify), retention cleanup
  adapters/base.py      BaseAdapter ABC (contract for any monitoring source)
  adapters/nagios.py    NagiosAdapter + perf parsers (pool, TPM, JBoss, RTA, generic)
  services/cache.py     TTLCache with get_even_if_stale()
  services/status_service.py  live dashboard aggregation, grouping, env filtering, TMC/TPM/JBoss summaries
  services/collector.py perf_data → normalized MetricSnapshot rows (+ availability, TPM, JBoss, pool)
  services/trend_service.py   history queries, availability %, heat-map grid, pool/TPM/JBoss series
  services/alert_engine.py    rule parsing + sustained-breach evaluation + firing/resolved state machine
  services/settings_service.py key/value overrides in DB
  services/awc_service.py     save/query Robot Framework perf runs, KPIs, categories, keyword trend
  notifiers/base.py, email.py BaseNotifier ABC; EmailNotifier with per-metric runbook guidance
  parsers/robot_xml_parser.py Robot Framework output.xml → tests/keywords/login/search/logout timings
  routes/trends.py, alerts.py, settings.py, awc_performance.py   APIRouters
static/  index.html, css/style.css, js/dashboard.js, trends.js, awc-performance.js, alerts.js, settings.js
tests/   14 test modules + fixtures/sample_awc_output.xml (101 tests)
migrations/001_initial_schema.sql, 002_awc_performance.sql   reference DDL for DBA (PLMID schema)
config/plmid-{dev,qa,prod}.yaml       full app config per env (group rules, alert rules, auth, email)
config/plmid-{devus,qa3,evn}.yaml     Spring-Cloud-Config-style encrypted secrets ({cipher}{key:…}) per profile
config/k8s/app-{devus-dev,qa3-qa,evn-prod}.yaml   Helm values per instance (incl. dashboard.config + secret placeholders)
helm/    Chart.yaml (plmid 1.0.0), values.yaml, templates/{deployment,service,route,configmap,secret,_helpers.tpl}
nagios/  setup.sh (register hosts/services via XI API), plugins/, scripts/ (nagios_sync.py, installers,
         fix-broken-services.sh, export_nagios_config.py, DASHBOARD-INTEGRATION.md), local-setup/ (docker lab),
         README.md (runbook), UPGRADE-MYSQL.md, config/ (host inventory per env; restricted)
docs/    plmid-architecture.drawio (+ Confluence md: endpoints, firewall/ports), appon-sso-registration.md
Dockerfile, .dockerignore, Jenkinsfile, deployments.yaml, project.properties, sonar-project.properties,
.github/workflows/scan-darkwing-portable.yml (manual security scan), build.yml (now EMPTY), CODEOWNERS
```

---

## 6. Backend deep dive

### 6.1 `app/main.py`: startup (lifespan) in order
1. `Settings()` reads env and `.env`: `NAGIOS_API_KEY`, `NAGIOS_BASE_URL`, `CONFIG_FILE`, `DATABASE_URL`, `DATABASE_PASSWORD`, `AUTH_DISABLED`, `UPLOAD_API_KEY`, `SMTP_PASSWORD`.
2. `load_config()` reads YAML from `CONFIG_FILE` (in the pod: `/app/config/plmid-config.yaml` from the ConfigMap) and sets the log level from config.
3. **Safety guard:** if `AUTH_DISABLED` and the environment name contains "prod" or "qa", it raises `RuntimeError`, so the pod refuses to start. This prevents shipping an open dashboard.
4. Builds one `NagiosAdapter` and a `StatusService([adapter])`.
5. DB URL: `Settings.get_database_url()` injects the password URL-encoded (`quote_plus`) into `postgresql+asyncpg://user@host/db`, or falls back to `sqlite+aiosqlite:///data/dashboard.db`. Then `init_db`.
6. Applies **DB overrides for alert rules** (`alert_rule.<name>.enabled|condition` from the `settings` table) on top of YAML. Admin UI changes survive restarts.
7. Builds `EmailNotifier`; the SMTP password comes from env (never YAML).
8. Starts APScheduler with `poll_interval` from config.
9. On shutdown: stops the scheduler, closes the httpx client, disposes the engine.

Endpoints in `main.py`: `/` (index.html), `/api/status`, `/api/host/{hostname}`, `/api/health` (no auth; Nagios connectivity check wrapped in a **2 s `asyncio.wait_for`** so probes don't time out), `/api/uptime`, `/api/tmc`, `/api/tpm`, `/api/jboss`.
`get_scoped_status_service(environment: Literal["ca","devus"] | None)` is a FastAPI dependency. It validates the query param and returns the env-specific `StatusService`.

### 6.2 `app/config.py`
- `GroupRule`: `name`, `port` (display only), `match` (regex on hostname), `primary_services` (regex on service names), `environment` ("all" or "ca"), `include_infra`, `exclude_infra_environments`.
- `AlertRuleConfig`: `metric_type`, optional `metric_name` (substring), `condition` like `"> 90"`, `duration` like `"15m"`, `severity`, `notify`, `enabled`.
- `AuthConfig`: admin/user **group IDs** (Saviynt group GUID-like IDs) and header names.
- Two-layer config: **secrets come from env vars** (K8s Secret), and **behaviour comes from YAML** (ConfigMap). `NAGIOS_BASE_URL` env overrides YAML.

### 6.3 `app/auth.py`: authorization model
- Authentication is done **outside** the app by the oauth2-proxy sidecar. The app only does **authorization** from forwarded headers:
  - `X-Forwarded-Groups` is split on commas. Empty → 403 "Request APP_PLMID_Users or APP_PLMID_Admins via Saviynt".
  - `is_admin = admin_group_id in groups`; access = admin or user group.
  - `X-Forwarded-User` → `sso_id` (used as `updated_by` / `created_by` audit fields).
- `AUTH_DISABLED=true` returns a fake local admin (dev only, blocked for qa/prod).
- **Why this is safe:** with `auth.enabled`, the K8s **Service targets port 4180 (proxy), not 8080**. External traffic must pass the proxy, which sets these headers from the validated OIDC session. (Mention the trust boundary in interviews; direct in-cluster calls to pod port 8080 bypass it, which a NetworkPolicy would close.)

### 6.4 `app/adapters/nagios.py`
- **URL normalisation**: accepts a full `…/statusjson.cgi` URL, `…/nagiosxi/api/v1`, `…/nagiosxi` (prod config) or a bare host, and always derives `…/nagios/cgi-bin/statusjson.cgi`. One adapter works for Nagios Core and XI installs.
- Auth: `NAGIOS_API_KEY` as `"user:password"` for basic auth, else `("nagiosadmin", key)`.
- **State bitmasks** (Nagios JSON CGI): host `2=up, 4=down, 8=unreachable`; service `2=ok, 4=warning, 8=unknown, 16=critical`. Pending is `1`.
- `get_host_statuses()` makes one call `query=hostlist&details=true` and maps to `HostStatus`: relative `last_check` ("45s ago"), `duration` since last state change, ack/downtime/flapping flags, and `response_ms` via `parse_rta` (ping `rta=` in ms or `time=` seconds × 1000).
- `get_all_services()` / `get_all_services_raw()` make **one bulk `servicelist` call** for all hosts instead of N per-host calls (N+1 avoidance).
- Parsers (regex over perf_data):
  - `parse_pool_perf`: `total/assigned/warm/warming_up/cold` (from the JMX plugin).
  - `parse_tpm_perf`: `login_time, execute_query_time, overall_time, sql_calls, sessions, sql_errors`. It falls back to plugin text, extracts `last_run` / `hours_ago`, and parses the **per-operation breakdown** `Ops: Login=21774ms findItemRevisions_C=437ms`.
  - `parse_jboss_perf`: heap_pct/used/total, metaspace, threads, uptime_hours, active_sessions, request/error counts, error_pct, max_processing_time.
- Errors are logged and return empty results (no exception propagation). See bug #1 in section 16 for the side effect.

### 6.5 `app/services/status_service.py`: the live dashboard brain
- **Caching:** `TTLCache(ttl=20s)`. `get_even_if_stale("dashboard")`: if fresh, return it. Otherwise fetch. If the fetch throws and an old value exists, return it with `stale=True` (the UI shows "Nagios unreachable — showing cached data"). This is the stale-while-error pattern.
- **Environment scoping** (`for_environment`): lazily creates and memoizes a deep-copied `StatusService` per env ("ca" → "Captain America", "devus" → "Teamcenter Dev"), each with its own cache. `_filter_hosts` keeps only `tcedlent210` for CA and excludes it for devus.
- **Grouping algorithm** (`_fetch_fresh_status`):
  1. Get all hosts and all services (bulk), then filter by env.
  2. If a host is down or unreachable, every non-critical service is forced to `critical` (operators expect that; commit `680b98c`).
  3. A host can match **multiple** group rules (regex `re.search`, case-insensitive). No match → "Other". Each group gets a deep copy of the host.
  4. If the rule has `primary_services`, keep only services matching it (flag `primary=True`). Also keep infra (CPU/Memory/Disk) services unless `include_infra: false` or the env is in `exclude_infra_environments`.
  5. Summary counts use **unique hosts** and **unique (host, service)** pairs, so multi-group membership doesn't double-count (commit `4e318d0`). Group-level service counts use primary services when present ("App Services OK").
  6. Groups are ordered by YAML rule order.
- `get_tmc_summary`: filters services matching `TMC-Pool|Mgmt-Console`, sums pool counts, computes utilisation % = assigned/total, and sets health = worst state. **It doesn't cache empty results**, so a Nagios blip isn't pinned for the TTL (commit `fbf33a1`).
- `get_tpm_summary`: `TPM-Health*` services → avg login/query/overall over scenarios.
- `get_jboss_summary`: `JBoss-*` services grouped per short host, merging perf metrics; instance state = worst.
- `get_uptime`: % of hosts up plus average ping RTA.

### 6.6 `app/services/collector.py`: turning Nagios text into time series
- **perf_data regex** handles the full Nagios grammar: quoted labels `'CPU Load'=73%`, unquoted labels `time=0.02s`, UOM, and `;warn;crit;min;max`. If a `max` exists and the unit isn't `%`, it **converts to a percentage** (value / max × 100).
- **Classification:** by service name first (`cpu|load`, `mem|ram|swap`, `disk|partition|…`, `TMC-Pool`, `TPM-Health`, `JBoss-`), then by metric label, else `custom`.
- **CPU fix (commit `7f4a042`):** NCPA reports one metric per core (`percent_0..percent_31`). Storing 32+ rows per host per cycle hit the 10k query limit within minutes and gave flat, noisy charts. The collector now **averages to one `cpu_avg`**.
- **Memory:** `used/total × 100`, or the single `%` metric → `memory_used`.
- **Service availability series:** for every non-infra service it stores `metric_type="service"` with value **100 (OK) / 50 (WARNING) / 0 (UNKNOWN or CRITICAL)**. Pending (`1`) is skipped. Availability % and the heat-map are computed from this.
- TPM: `metric_name = "<scenario>:<metric>"` (e.g. `TCEDWDIS150_bom_expand_XL:login_time`). JBoss: generic parsing is skipped and named metrics with units are stored. Pools: 5 counters.
- Group assignment for history prefers the rule whose `primary_services` matches the service (so a CA Solr metric lands in "Solr Servers (CA)"). Otherwise it uses the first matching rule, else "Other".

### 6.7 `app/services/trend_service.py`
- Host / group trends: filter by metric type and time window. For cpu and memory only "preferred" metric names are used (`cpu_avg`, `memory_used|percent`) so mixed series don't pollute charts. `limit 10000`.
- **Availability:** loads `service` snapshots (limit 200k) and applies the group's host regex + primary-service regex in Python. Overall availability = OK samples / all samples. Per service it gives availability %, sample count and current status. It also produces an hourly averaged trend.
- **Heat-map grid:** bucket size depends on range (≤1 d → 1 h, ≤7 d → 4 h, ≤30 d → 12 h, else 24 h). Each cell is `up` (all 100), `down` (all 0), `degraded` (mixed) or `none` (no data).
- Pool trends: latest values per host plus health with the **same thresholds as the Java plugin** (critical if cold ≥ 10 or warm < 5; warning if cold ≥ 5 or warm < 10).
- Env scoping is done in SQL: `lower(hostname) = 'tcedlent210' OR LIKE 'tcedlent210.%'` (CA) or its negation (devus).
- Note: the original Phase 2 design had **numpy linear-regression capacity projections**. This was removed on 2026-09-01 (`29ca394`). `numpy` is still in requirements and the README still mentions "linear projection" (stale).

### 6.8 `app/services/alert_engine.py`: alert semantics
- `parse_duration("15m"|"2h")` → seconds (default 900). `parse_condition("> 90")` → (`>`, 90.0); supports `> >= < <= == !=`.
- For each enabled rule, it selects snapshots of `metric_type` (and `metric_name` substring) in the **look-back window = duration**.
- **Fire only if ALL samples in the window breach.** This is a "sustained breach" debounce: one CPU spike won't page anyone, 15 minutes above 90% will.
- Grouping: `service` rules evaluate **per (host, service)** and the alert name is `"Service Down: <svc>"`. Other rules evaluate **per host** across all metrics of that type.
- **State machine** per (alert name, host): no firing alert + all breach → INSERT `firing`. Firing alert + not all breach → mark `resolved` with `resolved_at`. Otherwise nothing happens (no duplicate alerts).
- **Overrides:** an `AlertOverride` (mute/snooze; host-specific or global; optional expiry) suppresses evaluation.
- New firing events are returned to the scheduler, which calls the notifiers.

### 6.9 `app/notifiers/email.py`
- Strategy pattern (`BaseNotifier.send`), so Teams or ServiceNow notifiers could be added.
- Subjects: `[CRITICAL] High CPU - host`, or for services `[DOWN] <svc> on <host>`.
- Body includes value vs threshold and **runbook guidance per metric** (`METRIC_GUIDANCE`: cpu, memory, disk, jboss_heap_high, jboss_error_rate, tc_login_slow, tc_query_slow, pool_assigned_low), e.g. "Check TC Enterprise Tier (Pool Manager) health…".
- STARTTLS on 587 to `relay.mail.geaerospace.net`, with username from config and password from env. Returns `False` on failure (doesn't raise).

### 6.10 `app/scheduler.py`
- `scheduled_job`: opens a DB session → `CollectorService.collect()` → `AlertEngine.evaluate()` → notify → `commit`.
- `retention_cleanup` every 24 h deletes snapshots older than 90 days and expired overrides. It deletes **child keyword timings before parent perf runs** (fix for orphaned rows, commit `8e2a817`), then old runs.
- `reschedule_collection(seconds)` is called when an admin changes the interval.

### 6.11 Routes
- **alerts.py:** `GET /api/alerts` (filters state/severity, pagination `page`, `per_page ≤ 200`, total count), `GET /history` (host / date range, max 500), `POST /{id}/mute` (admin; optional `expires_at`), `POST /{id}/snooze` (admin; default 60 min), `DELETE /overrides/{id}`.
- **settings.py:** `GET /api/settings` (admin). `PUT /api/settings/{key}` has a **whitelist + bounds**: `collection_interval_seconds` 30–3600, `retention_days` 7–365, or `alert_rule.*`. Changing the interval reschedules the job live. `GET/PUT /api/alert-rules`, `POST /api/notifications/test`.
- **trends.py:** `/groups`, `/tpm`, `/pools`, `/availability`, `/jboss`, `/{hostname}`, `/group/{name}`. Range parsing uses `^(\d{1,4})([dh])$`; it was **bounded to fix a CodeQL ReDoS finding** (`e1affbf`).
- **awc_performance.py:** `POST /api/perf/upload` with **dual auth**: `X-API-Key` (compared with `secrets.compare_digest` → constant time, for pod-to-pod Robot Framework uploads) or an OIDC session header. Empty → 400. **> 50 MB → 413.** Bad XML → 400 (not 500). Also `GET /runs` (limit ≤ 500), `/keywords`, `/categories`, `/trend`, `/kpis` (health score = passed/total %).

### 6.12 `app/parsers/robot_xml_parser.py`
- `defusedxml.ElementTree.parse` → `generated` timestamp, suite name, total/passed/failed tests.
- Only **passed tests** and **passed, non-BuiltIn keywords** count toward timings (failed runs would skew timings).
- Keyword categories by substring: Login, Logout, Navigation, Data Creation, BOM Operations, Workflow, Validation, Search, Other.
- Login time is found by a **recursive search of nested keywords** ("login using basicauth|sso"). Search and logout come from top-level keywords. `AwcService.save_run` stores averages as `avg_login_time` / `avg_search_time`.

### 6.13 `app/db.py` and the data model
- On Postgres: `search_path = PLMID,public` via asyncpg `server_settings`. **Before `create_all` it rewrites every table's schema to `DATABASE_SCHEMA`**, because the `tcplmid` DB user only has rights on the `PLMID` schema (`8ec8a8b`).
- Tables: `metric_snapshots` (hostname, group, type, name, value, unit, collected_at; index host+type+time), `alert_events`, `alert_overrides`, `settings` (key/value/updated_by), `perf_test_runs`, `perf_keyword_timings` (FK run_id ON DELETE CASCADE in the SQL DDL).
- `BigInteger().with_variant(Integer(), "sqlite")`: BIGSERIAL in Postgres but INTEGER in SQLite, because SQLite only auto-increments `INTEGER PRIMARY KEY` (`c7336a3`).
- `migrations/*.sql` are reference DDL for the DBA; the app itself uses `create_all` (idempotent, no Alembic).

---

## 7. Frontend deep dive (`static/`)
- A single page with tabs (Status, Trends, Alerts, Settings [admin-only]) and an env selector (`Teamcenter Dev` / `Captain America`).
- `dashboard.js`:
  - `$.ajaxPrefilter` **appends `?environment=<env>` automatically** to every `/api/(status|uptime|tmc|tpm|jboss|host|trends|perf)` call. It tracks in-flight requests and **aborts them on env switch** (so no race where old-env data paints over the new env). The choice is persisted in `localStorage`.
  - Polls `/api/status` every 30 s. Shows the overall banner (NORMAL / WARNING / CRITICAL), a summary donut and two KPI rows.
  - KPI colour rules: uptime / services ≥ 99 green, ≥ 95 yellow, else red. RAC login > 30 s red, > 15 s yellow. RAC query > 10 s red, > 5 s yellow. TMC is red if cold ≥ 10% or warm < 10% of total.
  - Collapsible group panels with a per-group donut, host table, service badges (tooltip = plugin output) and ACK / DT badges. Clicking a host opens a slide-out detail panel (`/api/host/...`). Search box, state filter, **Excel export (SheetJS)**.
  - The global `ajaxError` handler shows the Saviynt access banner on 403. A cache-busting `?v=` is used on assets.
- `trends.js`: views for Infrastructure (cpu/memory/disk with threshold annotation lines), Management Console (pool cards plus a trend falling back to DB values when live is empty), TC Performance (per-scenario cards, **STALE** badge when the scenario hasn't run, SQL error count, per-op ms), JBoss JVM, and Availability (heat-map grid in local timezone). Ranges are 1 h / 24 h / 7 d / 30 d / 90 d.
- `awc-performance.js`: drag-drop `output.xml` upload, run selector, health badge, category cards, keyword table, and a per-keyword trend chart. It shows "No CA AWC test data" for CA because uploads aren't env-scoped.
- `alerts.js` lists active alerts and history, with mute/snooze. `settings.js` has the interval control, rule toggles and a test email button.

---

## 8. Nagios monitoring layer (`nagios/`)

### 8.1 Host inventory format (`config/<env>.cfg`, from README)
```
# hostname | ncpa-token | port:Name,port:Name | plugins
server1 | <token> | 8080:TC-Web,8082:Pool-Manager | tmc=<PoolId>,jboss=heap,jboss=threads
dispatcher | <token> | 443:HTTPS | tpm=<Scenario>,winsvc=<Windows Service Name>
```

### 8.2 `setup.sh` (runs on the Nagios XI server)
- Reads the XI API key from XI's own MySQL (`xi_users`) using the root password in `xi-sys.cfg`.
- Per host it registers the host (`check_host_ncpa`), CPU 80/90, Memory 80/90, Swap 60/80, and disk (NCPA path quirk: `/` is written as `|`, and `C:` / `D:` for Windows `WDIS` hosts). It adds TCP port checks **executed by NCPA on the target** (`check_tcp -H localhost`) and plugin services:
  - `tmc=` → `TMC-Pool-<id>`; `tpm=` → `TPM-Health-<scenario>` (interval 15 min, 30 h freshness); `winsvc=` → `WinSvc-<name>`; `jboss=<mode>` → `JBoss-<Mode>`.
- Ends with `applyconfig`. `--dry-run` previews. It is **idempotent** (re-running updates without duplicating).
- The **service names created here are exactly the regexes the dashboard keys on** (`TMC-Pool`, `TPM-Health`, `JBoss-`). This is the contract between the two halves.

### 8.3 Plugins (all follow Nagios conventions: exit 0/1/2/3 = OK/WARN/CRIT/UNKNOWN, output `TEXT | perfdata`)
| Plugin | How it works | Notable engineering |
|---|---|---|
| `CheckTMCPools.java` + `check_tmc_pools.sh` | JMX RMI to the pool manager on localhost. Finds the MBean by several `ObjectName` patterns, then falls back to scanning all MBeans. Reads "Number of (Assigned/Warm/Warming Up/Cold) Servers" | Thresholds cold ≥ 5/10, warm < 10/5. Uses Nagios **range notation `10:`** (alert when below). The JMX password is **AES-256-CBC (pbkdf2) encrypted** in `.jmx.pass` with the key in `.jmx.key` (chmod 600, owned by nagios) by `encrypt-password.sh`. Compiled with `javac --release 11` to avoid `UnsupportedClassVersionError` on the Java 11 target |
| `check_jboss.sh` | Finds the JBoss PID (`jboss.home.dir` / `standalone`). Modes: heap (`jcmd GC.heap_info`), threads (`/proc/PID/task` count), uptime (`/proc/PID` mtime), sessions and requests (`jboss-cli.sh` undertow attributes) | `jstat` fails on JDK 17, so it uses **`jcmd`**. `jcmd` must run as the JVM owner, so the script **re-execs itself via sudo** as that user (sudoers entry). NCPA may run it under `/bin/sh` (POSIX), so it **re-execs under bash** with an env-var guard. Thread thresholds 15k/20k are calibrated (TC JBoss ≈ 11k threads) |
| `check_tpm_scenario.ps1` | Runs on the Windows dispatcher. `Import-Csv` of TPM's own log, latest row for the scenario. Freshness vs hours threshold (only staleness → CRITICAL; SQL errors are informational). Emits login/query/overall seconds, sql_calls, sessions, sql_errors and the `Ops:` breakdown | Replaced `check_tpm_health.sh` (the old design queried a MySQL `tcstress` DB from the Nagios server, needed DB credentials and network access, and only gave averages). The new path has **no DB connection anywhere**. These plugins were reconstructed into the repo on 2026-09-18 because they had existed only on the server |
| `check_winservice.ps1` | `Get-Service` by name or display name | NCPA splits multi-word args, so the script **re-joins `$args`** |
| `check_tcp_port.ps1`, `check_service.sh` | Windows TCP port check; Linux process check (e.g. FTS indexer) | |

### 8.4 Scripts
- `nagios_sync.py`: **desired-state reconciliation**. It exports the live config (`objectjson.cgi`), parses `.cfg` as the source of truth plus extra server-side checks (FTS-Indexer, Solr, ZooKeeper, HTTP-AWC, HTTP-RAC, IIS, Oracle-DB via **NCPA proxy** on 1521), and computes missing and stale hosts and services. The default is a **dry run**. `--apply` adds or deletes through the XI REST API. Deletes need an API key.
- `fix-broken-services.sh`: one-off fixes (NCPA disk path notation, Windows quoting, FTS plugin, removing diagnostic and dead hosts).
- `UPGRADE-MYSQL.md`: MySQL 8.0 (EOL) → 8.4 LTS on the XI server for cyber compliance.
- `local-setup/`: a docker-compose lab (Nagios XI container, NCPA target, sample nginx/mysql) to develop plugins without touching real servers.

---

## 9. Deployment and DevOps

### 9.1 Container
`python:3.11-slim`, installs curl (debugging), copies `app/ static/ config/`, sets `ENV CONFIG_FILE` default, creates the **non-root `appuser`** and a writable `/app/data` (SQLite fallback), then runs `uvicorn app.main:app --host 0.0.0.0 --port 8080`.

### 9.2 Helm chart `plmid` (`helm/`)
- **Deployment:** pod `runAsUser 1000`; container `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `drop ALL` capabilities. `emptyDir` volumes for `/tmp` and `/app/data` because the root FS is read-only.
  - Probes on `/api/health`: **startup** (5 s × 24 = up to 2 min), liveness 30 s, readiness 10 s, timeout 20 s.
  - Env: `CONFIG_FILE`, `DATABASE_SCHEMA`, `DATABASE_URL`, and secrets via `secretKeyRef` (`NAGIOS_API_KEY`; `DATABASE_PASSWORD`, `SMTP_PASSWORD`, `UPLOAD_API_KEY` optional).
  - **oauth2-proxy v7.9.0 sidecar** (if `auth.enabled`): `--provider=oidc`, PingFederate issuer/login/redeem/profile URLs, groups claim `gevdsGroupIDmemberOf`, `--upstream=http://127.0.0.1:8080`, `--pass-user-headers`, `--reverse-proxy=true`, `--cookie-secure`, `--cookie-samesite=none`, `--skip-auth-route=/api/health`.
- **Service:** `targetPort` is **4180 when auth is enabled, else 8080**.
- **Route:** host `<release>.<domain>`, **TLS edge termination**, HTTP → HTTPS redirect, HAProxy timeout 60 s.
- **ConfigMap:** renders `plmid-config.yaml` from `dashboard.config` values (group rules, alert rules, auth, notifications).
- **Secret:** `stringData` (plain, not base64) from `dashboard.secrets` plus OIDC client/cookie secrets.
- `auth.enabled=false` auto-injects `AUTH_DISABLED=true` (`b189f1e`), so there's a single switch.

### 9.3 Secrets via config server
- `config/plmid-{devus,qa3,evn}.yaml` contain `'{cipher}{key:dev-key}…'` values (Spring Cloud Config encryption).
- `config/k8s/app-*.yaml` reference them as placeholders: `NAGIOS_API_KEY: ${nagios.api_key}`, `${database.password}`, `${notifications.email.password}`, `${plmid.upload.api.key}`, `${auth.client_secret}`, `${auth.cookie_secret}`. The GitOps tooling resolves and decrypts them at deploy time.
- Lesson from `0c019dc`: with `data:` (base64) the config-server round-trip corrupted values (`+` → space, `=` padding stripped). Switching to `stringData:` with plain values fixed it.

### 9.4 Pipeline
- **Jenkinsfile** (agent `rhel8`, `tc-cicd-shared-library`): notify → read `helm/Chart.yaml` name/version → checkout → `dockerBuild` → `helmPackageAndPush` (JFrog) → `helmRepoReindex` → `gitopsDeployRequest` with `deployments.yaml` → post success/failure notify.
- `deployments.yaml`: dev → instance `devus` (landing zone `govglobal`); qa → `qa3` (`govus`); prod → `evn` (`govus`), all `deployType: helm`.
- GitHub: `scan-darkwing-portable.yml` (manual security scan → SARIF), `sonar-project.properties`. `build.yml` used to run pytest + coverage + SonarQube but was **emptied on 2026-09-08**.
- Branching: GitFlow-ish (`feature/*`, `fix/*`, `hotfix/*`, `release/*`, `develop`, `master`); work lands on `develop` through PRs (#3 to #86 in this repo). No git tags.

### 9.5 Environments
| | Dev (devus) | QA (qa3) | Prod (evn) |
|---|---|---|---|
| OCP domain | apps.awsocp-east-dev… | apps.ocp-qa… | apps.ocp-prod… |
| Replicas | 1 | 1 | **2** |
| Nagios `verify_ssl` | false (self-signed) | true in k8s values | true |
| Resources | 100m/128Mi → 500m/256Mi | same | 100m/128Mi → 500m/**512Mi** |
| DB | shared Postgres `tc-postgres-primary.shared-postgres.svc` :5432, db `tcplmid`, `ssl=require`, schema `PLMID` |||

---

## 10. Security design summary (good interview material)
- SSO through an oauth2-proxy sidecar (OIDC/PingFederate), with group-based authZ from Saviynt groups and an admin vs user split.
- App-level guard: the pod refuses to start in qa/prod with auth disabled.
- Secrets live only in env/K8s Secrets, encrypted at rest in the config repo (`{cipher}`).
- Upload endpoint: API key with constant-time compare, size cap, defusedxml (XXE / billion laughs), 400 on bad input.
- Settings endpoint: key whitelist and numeric bounds.
- ReDoS-safe regex; parameterized logging to stop log injection (Sonar S5145); user-controlled hostname removed from logs.
- Container hardening: non-root user, read-only root FS, all capabilities dropped, no privilege escalation.
- Plugins: encrypted JMX password, validated table names / hours in `check_tpm_health.sh` (SQL-injection guard), and a sudoers entry scoped to a single script.
- jQuery loaded with SRI. (An incorrect SRI hash on Chart.js once broke the donuts; it was removed in `680b98c`.)

---

## 11. How it was built: timeline from git

### 11.1 Lineage A: "PLM ID Multi-Agent AIOps" (predecessor, not shipped on `develop`)
- **2025-08-25 → 2026-03**: Ahmed Al-Zawawi, ~400 commits. An earlier PLM ID app: a chatbot, syslog anomaly detection and clustering, ServiceNow ticket reports, pool-manager and Robot Framework dashboards, and email reports. This app is **not** in today's code.
- **2026-06-27**: 570007219's commit `ce14542` replaced it with the "MCP POC AWS dashboard and monitoring services" (multi-agent monitor plus Flask dashboard).
- **2026-06 → 09**: built out on `plm_aiops` by 307005326 (36 commits) and 570007219 (10 commits). `feature/consume-mcp-framework-packages` dates from 08-14 and `feature/tc-prod-log-analysis` (Sunil Vyawahare) from 08-20. Full breakdown in section 24.
- See section 12 for what it does.

### 11.2 Lineage B: the shipped Nagios dashboard (`develop`)
| Date (2026) | What happened (key commits) |
|---|---|
| 07-16 | Repo created: README, CODEOWNERS, Jenkinsfile, project.properties (Misty Sebastian) |
| 08-27 | On `feature/nagios-dashboard-openshift`, in one day, **Phase 1** (FastAPI + jQuery, uptime/RTA, search/filter, KPI cards, donuts, Excel export, regex grouping) and **Phase 2** (SQLAlchemy models, OIDC roles, settings service, collector, alert engine, notifiers, numpy trend projection, scheduler, routes, tabs/trends/alerts/settings UI, integration tests) |
| 08-28 | Squashed into `develop` as `a8eaa26` (Co-Authored-By Claude Opus 4.6). Same day: restructured to a Helm chart, SQLite fallback + perf_data regex fix, primary-service tagging, moved from `nagios-dashboard/` to the repo root, SMTP STARTTLS, ConfigMap/Secret pattern, PLMID schema, config-server secret placeholders, `stringData` fix, `ssl=require` |
| 08-31 | Tables created in `PLMID` schema; health-probe timeout fix; **`nagios/` monitoring setup added**; **oauth2-proxy sidecar**; availability heat-map; multi-group hosts; TMC/TPM monitoring |
| 09-01 | CPU per-core averaging; TPM per-scenario charts (**numpy projection removed**); CodeQL ReDoS fix; Dependabot fixes; SonarQube + Darkwing workflows |
| 09-03 | Nagios over HTTPS 443; Helm `default` bug (`false` treated as empty → verify_ssl forced true); **AWC performance feature**: schema → parser → service → routes → UI → XXE fix → API-key auth |
| 09-07/08 | DB monitoring via NCPA proxy, swap, Windows disks, `nagios_sync.py`; MySQL 8.4 guide; **JBoss plugin + JBoss dashboard**; tz-aware chart fix; Sonar fixes; pytest-asyncio upgrade; `build.yml` emptied |
| 09-09 | SSO/OIDC config + email runbook guidance; auth left disabled until AppOn redirect URIs were registered |
| 09-18/21 | TPM SQL errors + per-op breakdown; missing TPM/WinSvc plugins committed with an architecture write-up (Keerthy V) |
| 09-23 → 10-08 | Architecture diagram + Confluence doc (endpoints, firewall/ports), ATR (architecture review) feedback |
| 10-08 → 10-14 | **SSO enablement saga** (see 11.3) |
| 10-14 → 10-21 | QA and Prod dashboards configured from the real Nagios inventory, recipients, DB endpoints (Keerthy V) |
| 10-26/27 | **Dev vs Captain America selector** and CA group rules |
| 11-02 → 11-09 | verify_ssl tweaks, appVersion 1.2.0, `release/v1.2.0`, Helm defaults for config, secrets updates |
| 11-11 | **Rollback to PR #70 state** (`8659885`): the added Helm defaults let the chart render *empty* config when the config server couldn't read the repo, which produced a broken deployment. The fix made a failed config fetch **fail the render** instead (fail-fast over silent misconfig) |
| 11-12/13 | CODEOWNERS for teamcenter teams; Nagios SSL verification off for test |

### 11.3 Real debugging stories in the history (know these cold)
1. **Health probe killing pods** (`34cd0d6`): `/api/health` called Nagios with a 15 s httpx timeout, but the probe allowed 1 s. Fix: `asyncio.wait_for(…, 2.0)` and probe `timeoutSeconds: 20`.
2. **Charts full of noise** (`7f4a042`): per-core CPU rows (32+/host/cycle) exhausted the 10k row limit. Fix: average into `cpu_avg`.
3. **Helm `default` swallowing `false`** (`1c5ed37`): `verify_ssl: false | default true` rendered `true`, so SSL verification against self-signed Nagios failed.
4. **Secrets corrupted by base64** (`0c019dc`): moved to `stringData`.
5. **Permission denied creating tables** (`8ec8a8b`): the DB user only owned schema `PLMID`, so the schema is now set on all tables before `create_all`.
6. **oauth2-proxy CrashLoopBackOff** (`e259ac6`): missing `--oidc-issuer-url`; PingFederate sends no `email_verified` → `--insecure-oidc-allow-unverified-email`.
7. **Infinite redirect loop** (`1016c26`): TLS terminates at the Route, so the proxy saw HTTP. `--reverse-proxy=true` makes it trust `X-Forwarded-Proto`.
8. **CSRF cookie dropped on callback** (`4864aad`): cross-site redirect from PingFederate plus `SameSite=Lax`, fixed with `SameSite=None; Secure`.
9. **Wrong callback path** (`d1560be`): it's `/oauth2/callback`, not `/oauth2/idpresponse` (an ALB habit from the AIOps lineage), and the AppOn registration was updated.
10. **Transient Nagios failure pinned in cache** (`fbf33a1`): empty TMC/TPM results are no longer cached, and the UI falls back to DB trend data.
11. **XML bomb risk on upload** (`92c4001`): defusedxml plus size limits.

### 11.4 All 32 branches
| Branch | State vs `develop` (behind/ahead) | What it is |
|---|---|---|
| `develop` (default) | 0/0 | Shipped app |
| `master` | 277/0 | Only the 2026-07-16 initial commit (never updated) |
| `release/v1.0.0`, `release/v1.1.0` | 36/0, 30/0 | Release cuts (Oct 16, Oct 23) |
| `hotfix/v1.0.1` | 36/2 | QA3 API key update (unmerged) |
| `hotfix/qa-db-password-update` | 36/0 | merged |
| `fix/restore-pr70-state` | 5/0 | Rollback described above (merged as PR #84) |
| `feature/nagios-dashboard-openshift` | 278/437 | Original dashboard dev branch (on top of AIOps lineage); `nagios-dashboard/` folder, `docs_for_ingestion` |
| `feature/trends-and-alerts`, `feature/jboss-dashboard` | 221/1, 114/2 | Phase 2 / JBoss work (jboss has a README rewrite with AIOps roadmap, unmerged) |
| `feature/fix-auth-issue`, `feature/reduce-cpu-requests` | 60/0, 68/1 | SSO fixes; CPU request 100m → 50m (unmerged) |
| `feature/qa-plmid-dashboard`, `feature/prod-dashboard-groupings`, `feature/dev-summary-header`, `feature/dev-summary-layout` | merged | QA/Prod configs, UI header tweaks |
| `feature/CA_DEV_Tabs_PLMID`, `feature/plmid-ca-env-tabs-20261026`, `feature/devus-ca-dashboard-groups` | merged | Dev/CA selector |
| `feature/ca-cert-update-nagios` | 36/8 | CA cert work for Nagios (unmerged) |
| `feature/update-ssl-verification-qa`, `feature/update-ssl-false-test` | merged | verify_ssl toggles |
| `feature/update-appversion`, `feature/helm-require-dashboard-config`, `feature/update_values`, `feature/correct_values`, `feature/updates_for_QA` | mostly merged (`updates_for_QA` 6/1 unmerged) | Nov Helm/values/secrets work |
| `feature/update-codeowners` | merged | CODEOWNERS |
| `copilot/fix-code-for-review-comment` | 21/1 | Copilot agent "Initial plan" only |
| `plm_aiops` | 278/458 | AIOps lineage head |
| `feature/tc-prod-log-analysis` | 278/467 | AIOps + multi-source monitoring |
| `feature/consume-mcp-framework-packages` | 278/466 | AIOps + vendored MCP packages |

---

## 12. Predecessor: "PLM ID Multi-Agent AIOps Monitor" (`plm_aiops` lineage)
- **Architecture:** two containers on **AWS ECS**.
  1. `periodic_monitor.py`, a scheduled task running 3 or 4 agents:
     - **Health Rollup**: CPU/RAM/disk/process/log errors over **SSH**.
     - **Availability**: HTTP endpoint uptime and latency.
     - **Capacity**: storage trend → **time-to-full = remaining / daily growth**, plus FinOps recommendations.
     - **User Experience**: SLA and outliers from Robot Framework runs.
  2. A **Flask** dashboard API (`/api/latest`, `/api/history`, `/api/full-up`, `/api/ask`, perf routes).
- **AI:** deterministic thresholds decide status; **AWS Bedrock Claude Haiku 4.5** writes explanations and recommendations. The chat panel ("Ask AI") uses **Amazon Nova Micro** via the Bedrock Converse API (cheapest model; the task is summarising structured JSON). **RAG**: PDFs from S3 → chunk → **Titan embeddings** → similarity top-k → injected into prompts (`semantic_analyzer.py`, `pdf_docs_service.py`), plus SSH "context snapshots" of logs and config.
- **MCP servers:** `mcp_query_server.py` (tools `get_status_summary`, `get_run_history`, `search_docs`, `ask`) and `mcp_service_control_server.py` (`list_restartable_services`, `restart_services`, which **allowlists** service names and supports dry-run).
- **Storage:** PostgreSQL (JSONB payloads), optional DynamoDB, S3 for config and artifacts, Secrets Manager for the SSH key and DB password.
- **Auth:** ALB OIDC → `X-Amzn-Oidc-Data` claims decoded in the app (signature not verified in the app; it relies on the ALB boundary).
- **Email:** sent only on key service/endpoint **state transitions** (no spam every poll).
- **Deploy:** Dockerfiles, ECS task definitions, CloudFormation, `.bat` build/push scripts.
- `tc-prod-log-analysis` replaces SSH/RAG/MCP servers with **multi-source collectors** (CloudWatch, Nagios, OpenShift, connectivity, Mgmt Console, user-trace, log/time-series analyzers) and adds Gunicorn. `consume-mcp-framework-packages` vendors wheels `plm_mcp_sdk`, `plm_docs_mcp` and `plm_insights_mcp` with client wrappers.
- **Why the team pivoted** (inferred from the timeline, not stated in a commit): the `develop` app reuses Nagios (already approved and deployed) instead of SSH-ing into hosts from AWS, runs on the standard OpenShift + Helm + GitOps path, and has no LLM dependency. That makes it simpler to get through architecture review (ATR) and run in gov landing zones. The header subtitle still says "AI Powered Insight Dashboard", and the `feature/jboss-dashboard` README talks about an "AIOps roadmap".

---

## 13. Config cheat-sheet (Dev YAML)
- `nagios`: base_url (statusjson.cgi), `poll_interval: 30`, `cache_ttl: 20`, `verify_ssl: false`.
- Group rules (Dev):
  - TC Web Tier (JBoss) :8080 and TC Enterprise Tier (Pool) :8082 on `tcedlent*`, with infra hidden for CA.
  - CA-only: Infrastructure, Active Workspace :3000, FMS :4595, Solr :8983 and JBoss JVM on `tcedlent210`.
  - ECS :5242, FMS Master, Oracle :1521 on `tcedlent150`; Solr `tcedlslr*`; Dispatchers `TCEDWDIS*` :443.
- Prod groups:
  - Dispatchers (`TCEPWDIS10x`), ECS (`tceplecs10[01]`), Pool Managers (`tceplent10[0-7]`).
  - FSC/OFS: an explicit regex list of international site hosts (21 patterns, ~28 hosts).
  - Web Tier (`tceplweb10[0-2]`). All ports are 5693 (NCPA).
- Alert rules (Dev): High CPU > 90 (15 m, crit) · Disk > 80 (10 m, warn) · Memory > 95 (10 m, crit) · Service Down < 100 (5 m, crit) · JBoss Heap > 90 (5 m) · JBoss Error Rate > 5 % (5 m, warn) · TC Login Slow > 60 s (2 h, crit) · TC Query Slow > 60 s (2 h, warn) · Pool Assigned Low < 10 (5 m, crit). Prod adds `custom == 0` rules (TC Pool Down, FSC Unreachable, OCP Route Down).

---

## 14. Numbers cheat-sheet
- ~14.8k lines on `develop`, 118 files; app Python ≈ 2.9k lines; JS ≈ 1.85k; CSS ≈ 1.07k; tests ≈ 1.4k (101 tests).
- 790 commits across all branches (211 non-merge on `develop`), 32 branches, PRs up to #86, 13 authors.
- Poll 30 s · live cache 20 s · health check timeout 2 s · Nagios HTTP timeout 15 s · retention 90 d · upload max 50 MB · settings interval 30–3600 s · retention setting 7–365 d.
- 3 environments (devus/qa3/evn), prod 2 replicas; 6 DB tables; 31 HTTP routes (8 in `main.py`, 7 trends, 5 alerts, 5 settings/admin, 6 perf); 9 Dev alert rules; 12 Dev group rules.

---

## 15. Verified locally (2026-11-17)
- `python -m venv .venv` → `pip install -r requirements.txt` (use the JFrog index; the secondary Nexus index configured in pip was unreachable from this machine) → `pytest -q tests` → **101 passed, 1 warning (Pydantic class-based config deprecation), 6.58 s**.
- Smoke run: `AUTH_DISABLED=true`, `CONFIG_FILE=config/plmid-dev.yaml`, Nagios URL pointed at a dead local port, `uvicorn app.main:app`:
  - Startup logs "Authentication DISABLED", scheduler 30 s, "Monitoring 12 group rules".
  - `/api/health` → `{"status":"ok","environment":"Teamcenter Dev","nagios_reachable":false}`.
  - `/api/status` → empty groups with **`stale:false`** (see bug #1 in section 16).
  - `/api/alerts`, `/api/perf/kpis` → empty but valid. `/api/trends/groups?environment=ca` lists CA rules plus `environment: all` rules.
- How to run it yourself: same commands. Open `http://localhost:8080`; without a reachable Nagios the UI is empty but navigable.

---

## 16. Known issues, gaps and tech debt (the "what would you improve?" answers)
1. **Stale banner never triggers on a Nagios outage.** `NagiosAdapter` catches all exceptions and returns `{}`, so `StatusService._fetch_fresh_status` succeeds with zero hosts, caches it and returns `stale:false`. Fix: raise on transport errors (or return a sentinel) so the cache's serve-stale path runs.
2. **2 prod replicas = 2 schedulers.** Each pod collects and evaluates alerts, so metrics double-write and there are race-y duplicate alerts and emails. Fix: leader election / Postgres advisory lock, a separate CronJob/worker deployment, or `replicas: 1` for the worker.
3. **Mute/snooze doesn't work for service alerts.** Overrides are stored with `rule_name="Service Down: <svc>"`, but `_is_overridden` checks the base `rule.name` ("Service Down").
4. **Recovery emails are never sent.** Only new `firing` events are notified, even though the notifier has `RECOVERED` formatting. `event.notified = True` is set even when `send()` returns `False`.
5. **Admin threshold edit always writes `"> X"`**, which breaks "<" rules like Pool Assigned Low.
6. **`retention_days` setting is never used** (cleanup is hard-coded to 90 d). The persisted `collection_interval_seconds` is not re-read at startup (`get_collection_interval` is unused).
7. Non-service alert rules aggregate **all metrics of a type per host** (e.g. every disk mount, every `custom` metric). Prod `custom == 0` rules can therefore behave unexpectedly.
8. Alerts, AWC uploads and the availability grid aren't environment-scoped (CA vs Dev). The UI hides AWC for CA.
9. Hard-coded CA host `tcedlent210` in three places (status, collector, trends) instead of config.
10. **Plaintext OIDC client and cookie secrets in `helm/values.yaml` defaults.** They were removed on 10-12 (`c27ccef`) and re-added on 10-13 (`4618f24`), so they should be rotated and removed.
11. `build.yml` emptied, so there is no automated test/Sonar gate in GitHub Actions.
12. Schema managed by `create_all` with no migrations tool (Alembic). The SQL files can drift from the models.
13. README is stale (linear projection, `.env.example` path, old config names). `numpy` is unused.
14. `mute` passes `expires_at` as a raw string (no datetime parsing or validation); some routes take `body: dict` instead of Pydantic models.
15. If the Robot Framework job uploads through the Service while auth is on, it hits oauth2-proxy (only `/api/health` skips auth). Either call the pod port directly or add a skip-auth route for `/api/perf/upload` (API-key protected).
16. Unbounded per-host cache keys; no rate limiting; `per_page`/`limit` caps exist but `/history` is capped at 500 with no pagination.

---

## 17. Whiteboard version (draw this in 60 seconds)
`TC hosts (NCPA + plugins)` → `Nagios XI` → **statusjson.cgi** → `FastAPI pod` [`oauth2-proxy sidecar` in front] → two paths:
- `live: adapter → TTL cache → /api/status`
- `scheduler: collector → Postgres → alert engine → SMTP; trends API`

Plus `Robot Framework → /api/perf/upload → Postgres`. Deploy: `GitHub → Jenkins (docker, helm → JFrog) → GitOps → OpenShift (Route TLS edge → Service → pod)`.

---

## 18. Interview question bank (with model answers)

**Product and scope**
1. *What problem does PLM ID solve that Nagios didn't?* It gives a Teamcenter-role view (grouping), Teamcenter KPIs (pool warm/cold, RAC/AWC login and query, JBoss heap), 90-day history with availability % and heat-map, alerting with runbook guidance in mail, and SSO by Saviynt group, using one codebase for 3 environments.
2. *Why read from Nagios instead of hosts directly?* Nagios + NCPA was already deployed and firewall-approved on every host (5693). Reuse avoids new agents, SSH keys and network approvals. The adapter pattern keeps other sources possible.
3. *What is Captain America?* A separate TC environment on one host monitored by the Dev Nagios. The app scopes by hostname (`tcedlent210`) with `?environment=ca|devus`.

**Backend design**
4. *Walk through a `/api/status` request.* Browser (prefilter adds env) → Route (TLS edge) → Service → oauth2-proxy (session cookie / OIDC) → FastAPI `get_user` (groups header) → `get_scoped_status_service` → cache check → if stale, adapter makes 2 bulk calls (hostlist, servicelist) → env filter → down-host propagation → regex grouping with primary/infra filtering → de-duplicated summary → cache → JSON.
5. *Why both a cache and a DB?* The cache protects Nagios from N users × 30 s polling and keeps the UI snappy. The DB holds history for trends and alerts, independent of UI traffic.
6. *How do alerts avoid flapping?* They fire only when every sample in the rule's duration window breaches. They resolve when that no longer holds. There is at most one firing event per (alert, host), and overrides suppress evaluation.
7. *How is availability computed?* Each cycle stores 100/50/0 per non-infra service (pending skipped). Availability = OK samples / total samples. The heat-map buckets by range (1/4/12/24 h) and marks up, down, degraded or none.
8. *Why average CPU cores?* NCPA emits one metric per core. 32+ rows per host per cycle hit query limits and produced noisy charts, so one `cpu_avg` row is stored.
9. *Why async everywhere?* The work is I/O-bound (HTTP, Postgres, SMTP). APScheduler AsyncIO shares the event loop, so there are no threads and no extra infra.
10. *How does config override work?* YAML (ConfigMap) is the baseline. The DB `settings` table overrides rule enabled/condition at startup and when admins edit. Env vars override the Nagios URL and supply secrets.
11. *How did you make SQLite and Postgres both work?* Async SQLAlchemy URL switch, `BigInteger().with_variant(Integer(),"sqlite")`, and schema rewriting / search_path only for Postgres.
12. *How is the upload endpoint secured?* `X-API-Key` with `compare_digest` or an OIDC user header, 50 MB cap, defusedxml, 400 on parse errors.

**Nagios / plugins**
13. *How does the pool check work?* A Java JMX client to the pool manager MBean reads server counts. Thresholds use Nagios range notation. The password is AES-256 encrypted on disk and decrypted by the wrapper. It is compiled for Java 11.
14. *Why `jcmd` and not `jstat`?* `jstat` can't map the vmid on JDK 17. `jcmd` must run as the JVM owner, so the script re-execs via a scoped sudoers rule. It also re-execs under bash because NCPA may use POSIX sh.
15. *Why did TPM move from MySQL to CSV?* The old design needed DB credentials and network access from Nagios and only gave averages. Now NCPA on the dispatcher reads TPM's own CSV, with no DB in the path, plus per-op timings and SQL errors.
16. *How do you keep Nagios in sync with inventory?* `setup.sh` is idempotent registration from `.cfg`. `nagios_sync.py` exports live config, diffs it against desired state, and adds or deletes missing and stale items (dry run by default).

**Auth / platform**
17. *Explain the SSO flow.* User → Route → Service:4180 → oauth2-proxy redirects to PingFederate → `/oauth2/callback` → cookie (`Secure`, `SameSite=None`) → upstream 127.0.0.1:8080 with `X-Forwarded-User/Groups` (claim `gevdsGroupIDmemberOf`) → app maps the group IDs to admin/user.
18. *Name three SSO issues and fixes.* Missing issuer URL → CrashLoopBackOff. TLS edge → redirect loop → `--reverse-proxy`. SameSite=Lax dropped the CSRF cookie → `SameSite=None`. Also the wrong callback path.
19. *Why can't someone spoof `X-Forwarded-Groups`?* The Service only exposes the proxy port, and the proxy sets these headers itself. The residual risk is in-cluster direct pod access to 8080; a NetworkPolicy would close it.
20. *Describe the deployment.* Jenkins shared library: docker build → helm package/push to JFrog → reindex → GitOps deploy request per `deployments.yaml` (devus/qa3/evn). Helm renders Deployment (hardened, probes, sidecar), Service, Route, ConfigMap and Secret. Secrets come from the config server via `${…}` placeholders of `{cipher}` values.
21. *Why a startup probe?* DB init plus first imports can be slow; startup allows up to 2 min before liveness can kill the pod. `/api/health` is time-boxed to 2 s.
22. *What was the PR #84 rollback about?* Helm defaults let a failed config-server fetch render empty config and deploy a broken app. Removing the defaults makes the render fail fast.

**Testing / quality**
23. *How is it tested?* 101 pytest tests on in-memory SQLite. They cover unit parsers (perf_data, TPM, JBoss, Robot XML), alert engine state transitions, collector storage and grouping (incl. CA isolation), trend env scoping, routes and auth (403/admin), an AWC upload with a bad key, scheduler retention, the email notifier with monkeypatched SMTP, and an integration test of a full collect → alert cycle.
24. *What static analysis findings were fixed?* CodeQL ReDoS, Sonar S5145 log injection, S3504 `var` → `const`, and Dependabot CVEs.

**Trade-offs and improvements** (use section 16): stale bug, multi-replica scheduler, mute mismatch, recovery mails, Alembic, CI gate, env-scoped alerts/uploads, CA host in config, secret cleanup, NetworkPolicy, Prometheus `/metrics`, ServiceNow notifier, bring back forecasting (it existed in Phase 2 with numpy linear regression).

**Tough follow-ups to rehearse**
- "What happens when Nagios is down for 10 minutes?" (Live: empty, not stale (bug #1). History: no snapshots, so the alert look-back window has no data and nothing fires or resolves. Service Down won't fire because the absence of samples isn't treated as down.)
- "What if two admins snooze at once?" (Two override rows; either suppresses; delete is by id.)
- "Why is AWC not env-scoped?" (Upload has an `environment` param, but queries don't filter on it. The UI shows N/A for CA.)
- "How would you scale to 10 Nagios servers?" (Multiple adapters are already a list in `StatusService`. Add per-adapter config, namespace hostnames by source, run collection per adapter concurrently with `asyncio.gather`.)

---

## 19. If you add this to your resume later (not done here)
Only claim what you can show: commits, PRs, tickets, deployments you ran, or configs and plugins you wrote. If your involvement was operating, testing, onboarding or extending it, phrase it that way, e.g. "Worked on / contributed to PLM ID, a FastAPI + Nagios monitoring dashboard on OpenShift: <your concrete piece>". Saying "built end to end" contradicts the repo history above.

---

# Part 2: Concepts primer (Nagios, Teamcenter internals, skills)

Teamcenter facts marked *(Siemens)* were checked against Siemens documentation or knowledge-base pages on 2026-11-17. Anything specific to GE's setup comes from this repo. Where neither source confirms something, it says so.

## 20. Nagios XI end to end

### 20.1 What it is
- **Nagios Core**: an open-source (GPL) monitoring engine written in C. It **schedules checks, runs plugins, tracks state and sends notifications**. Its configuration is text "object" files: hosts, services, commands, contacts, time periods.
- **Nagios XI**: the commercial product (Nagios Enterprises) built **on top of Core**. It adds a web UI, configuration wizards, the Core Config Manager, a **REST API** (`/nagiosxi/api/v1/...`), reports and user management, and stores its own data in **MySQL/MariaDB**. That is why the repo reads the API key from `xi_users` and has a MySQL 8.0 → 8.4 upgrade guide.
- **NCPA** (Nagios Cross-Platform Agent): a small agent installed on every monitored host (Linux and Windows). It listens on **HTTPS port 5693**, authenticated with a token. It returns built-in metrics (CPU, memory, disk) and can **run local plugin scripts** from its `plugins/` folder.
- GE runs one Nagios XI server per environment (dev, qa, prod; see `docs/plmid-architecture-confluence.md`).

### 20.2 How one check works
1. **Config object** (created by `nagios/setup.sh`): host `tcedlent150`, service `CPU Usage`, command `check_ncpa!-t TOKEN -P 5693 -M cpu/percent -w 80 -c 90`, `check_interval 5` (min), `retry_interval 1`, `max_check_attempts 5`.
2. **Scheduler:** every `check_interval`, Core runs the command, here the `check_ncpa.py` plugin, on the Nagios server.
3. `check_ncpa.py` makes an HTTPS call to NCPA on the target. NCPA either reads the metric itself or runs a local plugin (e.g. `plugins/check_jboss.sh/heap/80/90`) and returns its output and exit code.
4. **Plugin contract** (the whole ecosystem rests on this):
   - Exit code `0` OK, `1` WARNING, `2` CRITICAL, `3` UNKNOWN.
   - Stdout: `STATUS - human text | perf_data`, where perf data is `label=value[unit];warn;crit;min;max`.
   - Any language works. This repo has plugins in Bash, Java and PowerShell.
5. **SOFT → HARD states:** the first non-OK result is a *SOFT* state and is rechecked every `retry_interval`. After `max_check_attempts` consecutive non-OK results it becomes *HARD*, and notifications fire. With this repo's settings (5 min / 1 min / 5 attempts), a real failure goes HARD about 4–5 minutes after the first failed check, so one-off blips are filtered out.
6. **Host checks** (`check_host_ncpa`): UP / DOWN / UNREACHABLE (unreachable = a parent device is down).
7. **Read APIs** (Core 4.x CGIs):
   - `statusjson.cgi`: current state. **PLM ID uses only this.**
   - `objectjson.cgi`: the configured objects. Used by `nagios_sync.py`.
   - `archivejson.cgi`: history.
   - XI's REST API is used to **create** hosts and services (`setup.sh`, `nagios_sync.py --apply`).
8. **Operator features:** acknowledgement ("we know, working on it"), scheduled downtime (planned maintenance, so no alerts), flapping detection. PLM ID shows these as ACK / DT badges.

### 20.3 Agentless vs agent checks, and why port checks go through NCPA
- **Agentless** (run from the Nagios server): ping, `check_http` (HTTP-AWC, HTTP-RAC), `check_tcp`.
- **Agent** (NCPA runs it on the host): CPU, memory, disk, local process and port checks, **JMX on localhost**, **files on disk** (the TPM CSV), Windows services.
- The firewall only opens **5693** from Nagios to each host. Instead of opening every application port (8080, 8983, 1521…) to the Nagios server, port checks run **inside the host** as `check_tcp -H localhost -p <port>` through NCPA (commit `b766eca`). Oracle RDS isn't reachable from Nagios at all, so it is checked through NCPA on `tcedlent150`, which acts as a proxy.

### 20.4 Why Nagios was the right base for PLM ID
1. **It already existed.** Nagios XI plus NCPA was installed on every Teamcenter host, approved by cyber and firewall teams, and run by the infra team. No new agents, ports or approvals were needed.
2. **Custom checks are cheap.** A plugin is just "print a line, return an exit code", so Teamcenter-specific checks (JMX pools, JBoss heap, TPM scenarios) took hours, not weeks.
3. **It already handles the hard monitoring plumbing:** scheduling, retries, SOFT/HARD state, downtime, acknowledgements.
4. **One JSON endpoint covers the whole estate:** PLM ID gets every host and every service in **two HTTP calls**.

### 20.5 What Nagios does badly, which is exactly why PLM ID exists
| Nagios gap | What PLM ID built |
|---|---|
| **Not a time-series database.** It keeps *current* state; perf-data graphs are add-ons and hard to query by API | `CollectorService` + `metric_snapshots` table (90-day history), trends, availability %, heat-map. **This is the most important "why" in the design** |
| Flat host/service lists with no notion of Teamcenter roles | Regex `group_rules` into TC Web Tier, Enterprise Tier, FMS, Solr… |
| No Teamcenter KPIs | Pool warm/assigned, RAC/AWC login and search, JBoss heap |
| Per-check thresholds only | Rules over parsed metrics with "sustained for N minutes" logic and runbook text in the email |
| Nagios user accounts | Saviynt-group SSO through oauth2-proxy |

### 20.6 "What if not Nagios?" (likely interview question)
| Alternative | How it would work | Pros | Cons for this team |
|---|---|---|---|
| **Prometheus + exporters + Grafana + Alertmanager** | node_exporter / windows_exporter on hosts, **jmx_exporter** for JBoss and pool MBeans; Prometheus pulls and stores time series; Grafana dashboards; Alertmanager | Real TSDB, PromQL, `for: 15m` alerts built in, history for free (no custom collector) | New exporter on every host plus firewall and cyber approvals; dashboards still need Teamcenter knowledge; ops team retraining |
| Zabbix / Checkmk / Icinga | Similar agent model | Built-in history and graphs | Platform migration |
| Datadog / Dynatrace / AppDynamics (SaaS APM) | SaaS agents | JVM and APM insight out of the box | Licence cost; data leaving the gov landing zone (govus), likely blocked |
| AWS CloudWatch | CloudWatch agent | Native for EC2 and RDS | Teamcenter-specific checks still custom (listed as a future adapter) |
| **Build our own collectors** (what the AIOps lineage did: SSH from AWS into hosts) | Run commands over SSH, analyse with an LLM | Full control | SSH keys to prod hosts, larger attack surface, re-inventing scheduling, retries and state; heavier review |

**One-line answer:** "We reused Nagios because the collection layer, agents, approvals and operations workflow already existed. The gap was presentation, Teamcenter semantics and history, so we built a thin read-only layer over it, with an adapter interface so CloudWatch or Prometheus can be plugged in later."

### 20.7 The contract between Nagios and PLM ID: service names
`setup.sh` creates service names, and PLM ID matches on them with regexes. If someone renames a service in Nagios, the dashboard silently loses it.

| Nagios service | Created by | PLM ID uses it for |
|---|---|---|
| `CPU Usage`, `Memory Usage`, `Swap Usage`, `Disk Usage /`, `C:`, `D:` | setup.sh standard checks | Infra trends; High CPU, Memory Critical and Disk Warning alerts |
| `TMC-Pool-<poolId>` | `tmc=` plugin | MGMT CONSOLE KPI, pool trends, Pool Assigned Low |
| `TPM-Health-<scenario>` | `tpm=` plugin | RAC LOGIN / RAC QUERY KPIs; TC Login Slow / TC Query Slow |
| `JBoss-Heap/Threads/Uptime/Sessions/Requests` | `jboss=` plugin | JBoss JVM view; JBoss Heap High / JBoss Error Rate |
| `TC-Web`, `Pool-Manager`, `Mgmt-Console`, `Solr`, `ZooKeeper`, `FMS`, `ECS-Primary`, `Oracle-DB`, `FTS-Indexer`, `HTTP-AWC`, `WinSvc-…` | port, process and server-side checks | Group membership (`primary_services`), availability %, Service Down alerts |

Worked example. Nagios returns this for `TMC-Pool-Pool_DEV`:
`OK - Pool_DEV: 33/83 assigned, 50 warm, 0 cold | total=83 assigned=33 warm=50;10:;5: warming_up=0 cold=0;5;10`
1. `parse_pool_perf` turns it into `{total:83, assigned:33, warm:50, warming_up:0, cold:0}`.
2. The dashboard KPI shows **"33 / 50 — assigned / warm · 83 total"**.
3. The collector stores 5 rows in `metric_snapshots`.
4. The `Pool Assigned Low (< 10)` rule checks the last 5 minutes of `assigned`.

---

## 21. Teamcenter components: what each is, why it's monitored, how

### 21.0 Big picture: Teamcenter's tiers
```
CLIENT TIER     RAC (Java desktop client)                AWC (browser)
                     │ HTTP(S)                               │ HTTPS → AWC gateway / microservices
WEB TIER        Teamcenter web-tier application (Java EE) running in JBoss/WildFly
                     │
ENTERPRISE TIER Server manager ("pool manager") ──► pool of tcserver processes (one per logged-in user)
                     │ SQL                      │ file tickets                │ search
RESOURCE TIER   Oracle DB (metadata)     FMS: FSC servers + volumes (file bytes)    Solr + ZooKeeper (index, fed by FTS indexer)
SIDE SERVICES   Dispatcher (Windows; file translation) · TPM (synthetic login/query scenarios) · ECS (GE "enterprise cache") · Mgmt Console
```

**Walk-through: a user logs in from AWC, searches, and opens a CAD file.**
1. Browser → AWC gateway → **web tier (JBoss)** over HTTPS.
2. The web tier asks the **server manager** for a server, which hands over a **warm tcserver**. That tcserver is now **assigned** to this user. *(Siemens)* If there is no warm server, the login fails with "No business server instances are available."
3. The tcserver authenticates and runs queries against **Oracle**. TPM's `login_time` and `execute_query_time` measure exactly this.
4. The search box goes to the **Solr** index. That is the "AWC SEARCH" KPI.
5. Opening a file: the tcserver issues a **file ticket**, and the client downloads the bytes from the nearest **FSC (FMS)**, not through the tcserver.
6. Later, the **Dispatcher** translates the CAD file (e.g. to JT or PDF).

Every hop in this chain is a host group on the dashboard. That is why the dashboard groups hosts by role.

### 21.1 JBoss / WildFly (web tier)
- **What it is:** a Java EE (Jakarta EE) **application server** from Red Hat. *JBoss EAP* is the supported product; *WildFly* is the community version. It runs as **one large JVM process**. Its HTTP engine is **Undertow**, and it has a management interface (`jboss-cli.sh`, port 9990).
- **Role in Teamcenter:** it hosts the Teamcenter **web-tier application** that every 4-tier client request passes through. If JBoss is down or stuck, **every user is affected**, even when the database and pools are healthy.
- **JVM concepts you must be able to explain:**
  - **Heap:** memory for Java objects, capped by `-Xmx`. The **garbage collector (GC)** frees unused objects.
    - A healthy heap is a **sawtooth** (it fills, GC runs, it drops).
    - A heap that **only climbs** means a leak.
    - Near 100%, GC pauses get long, requests slow down, and eventually you get `OutOfMemoryError` and a crash. Hence the alert **heap > 90% for 5 minutes**.
  - **Metaspace:** memory for class metadata, outside the heap.
  - **Threads:** each in-flight request uses a thread. In this environment about 11,000 threads is normal (repo calibration). A runaway count means stuck or leaking requests. Thresholds are 15k (warning) / 20k (critical).
  - **Uptime:** a sudden reset means it crashed or was restarted.
  - **Undertow stats:** active sessions, request count, error count and %, max processing time.
- **How it's collected** (`nagios/plugins/check_jboss.sh`, via NCPA):
  1. Find the JBoss PID.
  2. Heap: **`jcmd <pid> GC.heap_info`**. `jstat` doesn't work on JDK 17.
  3. Threads: count entries in `/proc/<pid>/task`.
  4. Uptime: the age of `/proc/<pid>`.
  5. Sessions and requests: `jboss-cli.sh` undertow attributes.
  6. `jcmd` must run as the JVM's owner, so the script re-runs itself through a sudoers rule scoped to that one script. It also re-runs under bash because NCPA may start it with POSIX `sh`.
- **On PLM ID:** the "TC Web Tier (JBoss)" group, the Trends → JBoss JVM view, and the JBoss Heap High / JBoss Error Rate alerts. The email includes guidance such as "check for memory leaks — increasing heap over time without recovery".

### 21.2 JMX (Java Management Extensions)
- **What it is:** the standard Java way to **look inside a running JVM**. Applications register **MBeans** (objects exposing *attributes* and *operations*) with the JVM's **MBeanServer**. Each MBean has an **ObjectName** like `domain:key=value,…`, for example `java.lang:type=Memory`.
- **Remote access** goes through a connector, usually RMI: `service:jmx:rmi:///jndi/rmi://localhost:<port>/jmxrmi`, optionally with a username and password. Common tools are JConsole, VisualVM and Prometheus' jmx_exporter.
- **Analogy:** JMX is to a Java process what a `/metrics` HTTP endpoint is to a web service: a built-in way to read its internal counters.
- **In this project:** the Teamcenter server manager (a Java process) publishes **pool statistics as MBean attributes**: "Number of Servers", "Number of Assigned Servers", "Number of Warm Servers", "Number of Warming Up Servers", "Number of Cold Servers". `CheckTMCPools.java`:
  1. connects to **localhost** JMX,
  2. finds the pool's MBean by trying several ObjectName patterns, and if none match, scanning all MBeans,
  3. reads the 5 counters,
  4. prints the Nagios line.
- **Why localhost:** the JMX port isn't opened through the firewall. NCPA runs the Java check on the same host.
- **Why an encrypted password file:** credentials in a Nagios command line would be visible in the UI and the process list. `encrypt-password.sh` stores the password AES-256 encrypted, with a key file readable only by the nagios user.

### 21.3 Server manager, pool manager, pool servers (enterprise tier)
- **tcserver:** the Teamcenter **business-logic server process** (native code). It is **stateful, one per logged-in user session**: it holds that user's session and talks to Oracle and FMS for them.
- **The problem:** starting a tcserver is slow (start the process, log in to the database, load metadata). Doing that at login would make every login take a long time.
- **The fix:** the **server manager**, which this repo calls the "pool manager". It keeps a **pool** of tcservers started in advance. The pool has an ID; that is the `<PoolId>` in `tmc=<PoolId>` and `TMC-Pool-<id>`.
- **Server states:**
  - **Warm** *(Siemens)*: started, database connection established, held ready for a user.
  - **Assigned:** in use by a user session.
  - **Warming up:** started, still initialising.
  - **Cold** *(Siemens)*: started but **did not report back to the server manager within the configured time (default 5 minutes)**, i.e. stuck or failed. Siemens' own server-manager monitoring alerts when cold servers exceed 10, which matches this repo's critical threshold.
- **Sizing parameters** *(Siemens)*:
  - `PROCESS_MAX`: hard cap on processes.
  - `PROCESS_TARGET`: desired total by time of day, e.g. `0700 40` means keep 40 from 07:00.
  - `PROCESS_WARM`: desired spare warm servers. If assigned + PROCESS_WARM exceeds the target, warm spares win.
  - Too low a target or warm count causes "No business server instances are available."
- **Management Console (TMC):** the admin UI and JMX surface for the server manager. The KPI card is labelled "MGMT CONSOLE".
- **Reading the numbers like an admin:**
  | Symptom | Meaning | Action |
  |---|---|---|
  | warm → 0 | new logins fail or wait | raise PROCESS_WARM/TARGET, check CPU and memory |
  | cold rising | servers fail to start (DB, licence, memory) | check tcserver logs; restart the pool manager if stuck |
  | assigned ≈ max | capacity exhausted | raise PROCESS_MAX or add hosts |
  | assigned drops suddenly | mass session loss (pool manager restart or crash) | the "Pool Assigned Low < 10" alert |
- **On PLM ID:**
  - Thresholds (Java plugin and trend health): cold ≥ 5 is warning, ≥ 10 critical; warm < 10 is warning, < 5 critical.
  - KPI shows "assigned / warm"; utilisation = assigned / total.
  - Email guidance includes "Restart Pool Manager if pools are stuck in cold/warming state".
  - In prod, the "TC Pool Managers" group (`tceplent10[0-7]`) watches the FSC process, open-files, clear-node-locks and mgmt-console processes on those hosts.

### 21.4 FMS (File Management System)
- **Why it is separate:** CAD files are huge. Metadata lives in Oracle; **file bytes live in FMS volumes** and never flow through the tcserver or JBoss.
- **Pieces** *(Siemens)*:
  - **Volume:** the disk or NAS location where files physically live.
  - **FSC (FMS Server Cache):** a Java server process. It reads and writes volume files and **caches** files from other sites, serving them over HTTP(S) on a TCP port.
  - **FCC (FMS Client Cache):** a cache on the user's machine.
  - **FMS master configuration** (`fmsmaster.xml`): defines FSC groups and which FSC is master, and maps client subnets to the nearest FSC.
  - **File tickets:** the tcserver gives the client a signed ticket; the client presents it to an FSC, which streams the bytes.
- **Multi-site:** FSCs at remote sites keep files close to users. That's the prod "FSC/OFS Servers" group of international site hosts.
- **What breaks:** login and search work, but **opening or saving files hangs or fails**. Prod's "Engineering volume" and "SDM volume" checks watch volume space and mounts.
- **On PLM ID:** the "FMS Master" group (port 4595 in dev config), the FSC/OFS group in prod, plus Service Down and Disk alerts.

### 21.5 ECS (unconfirmed, ask your team)
- **What the repo says:** "Enterprise cache server", primary port **5242**, secondary **4243**. Prod hosts are `tceplecs10[01]`, monitored with `Process ECS` and `Process check open files`. Open-file exhaustion is a classic cache-server failure. The AIOps lineage tailed its `ecs_log` and scanned its Java source.
- **What I could not confirm:** that this is a standard Siemens component name. It may be GE-specific.
- **Ask:** "What does ECS cache, who calls it, and what do users see when it's down?" Don't confuse it with **AWS ECS** (Elastic Container Service), which the AIOps lineage ran on.

### 21.6 The other components, briefly
- **Oracle DB** (RDS in dev): all metadata. If it's down, everything fails. Checked as TCP 1521 through the NCPA proxy.
- **Solr + ZooKeeper:**
  - Solr is the search index used by AWC search.
  - ZooKeeper coordinates the Solr cluster nodes.
  - The **FTS indexer** (`tcftsindexer`) feeds Teamcenter data into Solr.
  - If these break, AWC search fails or shows stale results.
- **Dispatcher** (Windows): the Scheduler, Module and Client services translate files (CAD → JT/PDF…). If it's down, the translation queue backs up. Checked with `WinSvc-…`, IIS/HTTPS and process checks.
- **TPM:** a **synthetic user** on the dispatcher that periodically logs in and runs operations, writing timings to a CSV. It feeds the RAC KPIs. If it hasn't run within 30 hours, the check goes CRITICAL ("STALE").
- **AWC:** the web client. It has an HTTP-AWC availability check, and Robot Framework UI tests feed login and search times.
- **Windchill:** PTC's PLM product. It appears in GE's monitoring inventory as an integration; it is not part of Teamcenter.

### 21.7 Master table: component → what users feel → check → dashboard
| Component | If it breaks, users feel | Nagios check(s) | PLM ID view / alert |
|---|---|---|---|
| JBoss web tier | everything slow or unreachable | TC-Web port, Process JBoss, JBoss-Heap/Threads/Sessions/Requests | TC Web Tier group, JBoss JVM view, JBoss Heap High / Error Rate |
| Server manager / pool | logins fail or wait | Pool-Manager port, TMC-Pool-&lt;id&gt;, Mgmt-Console, process checks | TC Enterprise Tier group, MGMT CONSOLE KPI, pool trends, Pool Assigned Low |
| tcserver + DB performance | slow login or query | TPM-Health-&lt;scenario&gt; | RAC LOGIN/QUERY KPIs, TC Login/Query Slow |
| Oracle | everything fails | Oracle-DB TCP via NCPA proxy | Database group, Service Down |
| FMS / FSC | can't open or save files | FMS port, Process FSC, volume checks | FMS Master / FSC groups, Disk alerts |
| Solr / ZooKeeper / FTS | AWC search broken or stale | Solr, ZooKeeper ports, FTS-Indexer | Solr Servers group |
| AWC | web UI down or slow | HTTP-AWC, Active-Workspace | AWC KPIs (Robot uploads), CA Active Workspace group |
| Dispatcher | translations queue up | WinSvc-*, Dispatcher services, HTTPS/IIS | Dispatchers group |
| ECS | (ask the team) | ECS-Primary/Secondary, Process ECS, open files | ECS group |
| Host OS | anything on that host | CPU, Memory, Swap, Disk | Infrastructure trends, High CPU / Memory / Disk |

---

## 22. "Pick the easiest part so I can say I contributed"
I won't pick a piece for you to claim. None of it is yours, and section 0 shows who wrote each part. At GE, the first follow-up ("which PR?", "why did you do it that way?", or a teammate's reference) exposes it. That costs far more than leaving the line off.

Two honest routes that get you the same outcome:

**A. Make a real contribution now** through a normal PR, with your lead's OK. These are verified bugs from section 16, smallest first:
| # | Fix | Size | Why it's a good first PR |
|---|---|---|---|
| 1 | `app/scheduler.py` `run_collection_cycle`: set `event.notified = True` only when `await notifier.send(event)` returns `True` (today it is set even when sending failed) | 2 lines + 1 test | Trivial and easy to review |
| 2 | **Mute/snooze doesn't work for service alerts:** `AlertOverride.rule_name` is stored as `"Service Down: <svc>"`, but `AlertEngine._is_overridden` checks the base `rule.name`. Pass the full `alert_name` and match either name | ~5 lines + 1 test | **User-visible** (Alerts tab), and a clean story: "muting a service-down alert didn't stop it" |
| 3 | `routes/settings.py` `update_alert_rule`: keep the rule's operator (`parse_condition(rule.condition)[0]`) instead of always writing `>`. This breaks `< 10` rules | 3 lines + 1 test | Only reachable through the API (the UI sends only `enabled`) |
| 4 | **Stale banner never shows when Nagios is down:** let the adapter raise on transport errors so `StatusService` serves the cached data with `stale=True` | ~20 lines + tests | Biggest impact, and it touches the cache design, so it makes the best interview story |
| 5 | Remove unused `numpy`, fix the stale README | trivial | Low value |

After it merges you can truthfully say, for example: *"Fixed alert-suppression and notification-tracking bugs in PLM ID (FastAPI/SQLAlchemy), with tests."* Describe only what you did.

**B. Build your own version from scratch** as a personal project, using no GE code, hostnames or data (fake Nagios JSON instead). For example: *a mini monitoring dashboard with FastAPI + httpx + SQLite + APScheduler + Chart.js and sustained-breach alerting.* That one you **can** honestly call "built end to end". It's also the fastest way to actually learn the skills in section 23.

---

## 23. The skills in this stack: what they are and how hard

### 23.1 FastAPI: "is it just API calling?" No.
Two different things are going on:
- **Calling an API (client side):** your code sends HTTP requests to someone else's server and reads the reply. In this repo that is `httpx.AsyncClient` inside `NagiosAdapter`, calling Nagios. Libraries for this are `requests` and `httpx`. This is the easy part.
- **FastAPI (server side):** a Python **web framework for building** APIs. You define endpoints that *other* programs call. Here, the browser and Robot Framework call FastAPI's `/api/status`, `/api/perf/upload`, and so on.

**PLM ID does both:** it is an API *server* (FastAPI) that internally acts as an API *client* (httpx → Nagios).

**Is it a real skill?** Yes. It's a standard backend skill and very common in Python backend, ML-serving and GenAI roles, because LLM apps are usually served with FastAPI.

**How hard is it?**
- From hello-world to simple create/read/update/delete endpoints: **1–2 days** if you know Python.
- To be interview-ready on what this repo uses: about **2–3 weeks of building**. The topics:
  1. Path, query and body parameters with type hints, which give automatic validation and docs at `/docs`.
  2. **Pydantic** models for request and response schemas (`response_model`).
  3. **`Depends` dependency injection.** This repo uses it for `get_user` (auth), `get_async_session` (DB) and `get_scoped_status_service` (environment).
  4. **async/await and the event loop.** Why everything here is `async` (httpx, asyncpg, aiosmtplib), and why you must never call blocking code (`requests`, `time.sleep`) inside an async endpoint.
  5. **Lifespan** startup and shutdown: creating the HTTP client, DB pool and scheduler, then closing them.
  6. `HTTPException` and status codes. This repo returns 400, 401, 403, 404, 413 and 503.
  7. `APIRouter` to split modules; `StaticFiles` to serve the frontend.
  8. File uploads (`UploadFile`), headers (`Header`), API keys, OAuth/OIDC behind a proxy.
  9. Testing with pytest + httpx `AsyncClient` / `TestClient`, and overriding dependencies in tests.
  10. Running it: uvicorn, workers, behind a reverse proxy, in Docker.
- **Typical interview questions:**
  - `async def` vs `def` endpoints.
  - How `Depends` works.
  - How FastAPI validates input.
  - How you'd add auth.
  - How you handle a slow downstream service (timeouts and caching, like the 2 s health timeout and 20 s cache here).
  - FastAPI vs Flask vs Django.

### 23.2 jQuery
- **What it is:** a JavaScript library from 2006 that made browser scripting easier:
  - `$('#id')` selects elements.
  - `.text()`, `.html()`, `.addClass()` change the page.
  - `.on('click', …)` handles events.
  - `$.ajax` / `$.getJSON` make HTTP calls.
- **Status today:** considered legacy. Plain JavaScript (`querySelector`, `fetch`) or frameworks (React, Vue, Angular) replaced it, but it's still common in internal tools because there's no build step.
- **Difficulty:** easy. A few days if you know basic HTML, CSS and JavaScript.
- **Patterns used in this repo:**
  - Building table rows dynamically.
  - `$.ajaxPrefilter` to append `?environment=` to every API call.
  - A global `ajaxError` handler that shows the access-denied banner on 403.
  - `setInterval` polling every 30 s.
  - Aborting in-flight requests when the user switches environment.
- **Resume value:** low to medium. List "JavaScript (jQuery, Chart.js)" only if you can build a page with it yourself.

### 23.3 The rest of the stack
| Skill | What it is | Effort to be interview-ready | Where in this repo |
|---|---|---|---|
| Python asyncio | Concurrency for I/O-bound work | Medium | all of `app/` |
| Pydantic / pydantic-settings | Data validation, config from env | Easy | `config.py`, `models.py` |
| SQLAlchemy 2.0 (async) | ORM / SQL toolkit | Medium | `db.py`, `models_db.py`, services |
| PostgreSQL basics | Schemas, indexes, roles | Easy–Medium (you already know SQL) | `migrations/` |
| APScheduler | In-process job scheduler | Easy | `scheduler.py` |
| Chart.js | Canvas charts | Easy | `static/js` |
| pytest + pytest-asyncio | Testing | Easy–Medium | `tests/` |
| Docker | Container images | Medium | `Dockerfile` |
| Helm + Kubernetes/OpenShift | Packaging and running containers | Medium–Hard | `helm/`, `config/k8s` |
| OAuth2/OIDC + oauth2-proxy | SSO | Medium–Hard (mostly concepts) | Helm deployment, `auth.py` |
| Jenkins shared library + GitOps | CI/CD | Medium (your resume already lists Jenkins shared libraries) | `Jenkinsfile`, `deployments.yaml` |
| Nagios + plugin writing | Monitoring | Plugins easy; operations medium | `nagios/` |
| Bash / PowerShell | Scripting | Medium | `nagios/plugins` |
| Java JMX | JVM management API | Medium | `CheckTMCPools.java` |

### 23.4 A two-week plan to own these skills yourself (route B)
- **Week 1:**
  - Write a tiny "fake Nagios" FastAPI app that serves `statusjson`-style JSON with random states.
  - Write the main FastAPI app that **calls** it with httpx (so you build both a server and a client).
  - Add regex grouping, a TTL cache with a stale fallback (get bug #1 right), and Pydantic response models.
  - Test with pytest.
- **Week 2:**
  - Add an APScheduler collector writing to SQLite with SQLAlchemy async.
  - Add an alert engine with sustained-breach logic and SOFT/HARD-like states, sending email to a local test SMTP server (`python -m aiosmtpd -n`).
  - Add a Chart.js page and a Dockerfile.
  - Optional: a Helm chart on kind or minikube.
- **Rule:** write it from your own understanding. Don't copy GE code, configs or hostnames.

---

# Part 3: Contributor 570007219, AI-assisted development, and how AI is used in the product

Analysed 2026-11-17 on all branches. `plm_aiops` is checked out locally at [teamcenter_plmid_plm_aiops](../../teamcenter_plmid_plm_aiops/) (tip `c990f62`, 2026-09-09).

## 24. Everything done by AEROAD\570007219

### 24.1 Summary
- Identity in git: `AEROAD\570007219 <570007219@geaerospace.com>`. No display name appears anywhere in the repo.
- **10 commits**, 2026-06-27 → 2026-09-09. All are on `plm_aiops`; the first 6 are also inherited by `feature/tc-prod-log-analysis` and `feature/consume-mcp-framework-packages`.
- **Zero commits on `develop`.** They did not work on the shipped Nagios/FastAPI dashboard.
- In `plm_aiops`'s current code, git blame credits **~16.3k of ~27k lines (~60%)** to them, with ~10.7k (~40%) to 307005326. That 16.3k includes ~4.2k lines of docs and ~8.8k from the 06-27 import commit.
- **Caveat on the import:** the first commit is an import (README says `cd mcp-poc-prod-aws`), so that code was probably developed in another repo first. Git can't show who wrote it there; blame just credits whoever committed it.
- Commit messages are terse and untyped ("latest_code", "comitting_single SSH"). Most commits are large batches. That makes it hard to review what changed and why. It contrasts with 307005326's small Conventional-Commit messages ("feat: …", "fix: …").
- No AI co-author trailers on any of their commits. See 25.3 for what that does and doesn't prove.

### 24.2 Commit by commit
| Date | Commit | Message | Size | What it actually did |
|---|---|---|---|---|
| 06-27 | `ce14542` | initial commit for MCP POC AWS dashboard and monitoring services | +8,808 / −47,599, 235 files | Deleted Ahmed's earlier app (207 files: chatbot, syslog/ServiceNow guides, email samples, configs). Added the **multi-agent monitor** (see the list below) |
| 07-07 | `e67bc7c` | setting the AI Context | +1,354 / −14,776, 24 files | Added the **"AI context" layer**: `context_snapshot_service`, `context_enrichment_service`, `pdf_docs_service` and `local_docs_service`. Wired them into the MCP query server, Ask endpoint and orchestrators. Removed mock history JSONs |
| 07-14 | `671ce2b` | latest_code | +4,897 / −778, 55 files | See below |
| 07-22 | `64448e6` | CFT deployment | +1,063, 10 files | See below |
| 07-27 | `643f2b3` | single SSH | +1,485 / −444, 28 files | Hardened single-host SSH (`ssh_manager`). Extended `perf_store` (+198) and the UX orchestrator AI extraction. Large dashboard service/JS changes, deploy `.bat` scripts, ECS task defs. Tests: perf store, performance API, UX AI extraction |
| 08-04 | `724f4e8` | multi-server-ssh | +357 / −39, 8 files | See below |
| 08-13 | `404d2c0` | QMS1 and QMS2 configuration | +576 / −46, 10 files | Onboarded two new environments (**QMS1, QMS2** configs, ~200 lines each). Updated deploy script, health log mapping and collector |
| 09-07 | `9822699` | PLMID AIOPS with AWC Usability | +4,856 / −155, 20 files | See below |
| 09-09 | `fd3910f` | commiting with AWC. | +9, 1 file | Data file `user_experience_signals.json` |
| 09-09 | `c990f62` | commiting the latest updates | 1 line | Docstring edit that introduced a typo ("Health Health Rollup Orchestrator") |

What `ce14542` added:
- `agent_framework`
- the health, availability and capacity orchestrators
- `orchestrator_utils` (Claude caller)
- `semantic_analyzer` (RAG)
- `ssh_manager` / `ssh_signal_collector`
- `dynamodb_store`, `sqlite_store`, `s3_uploader`, `email_notifier`, `config_loader`
- `periodic_monitor`, `dashboard_service`
- **`mcp_service_control_server`**
- Dockerfiles

What `671ce2b` changed:
- Added **`postgresql_store.py` (982 lines)**, moving storage from DynamoDB to PostgreSQL, plus `schema_agent_runs.sql` and table-creation scripts.
- Big changes to `dashboard_service.py` (+635) and `dashboard.js`.
- Health log → service mapping (`health_rollup` +327).
- Capacity AI extraction changes.
- Context snapshot rework (+306); `ssh_signal_collector` +216.
- New tests (dashboard, SSH collector, context snapshot, health log mapping, capacity AI extraction).
- About 10 ad-hoc debug/inspection scripts.
- Rewrote the AI agent's task briefs (`.superpowers/…`, `docs/superpowers/…`) from "dynamodb_store" to "postgresql_store".

What `64448e6` added:
- **AWS deployment:** CloudFormation `plmid-existing-ecs-schedule.yaml` (EventBridge rule runs the monitor Fargate task every `MonitorIntervalMinutes`; default 120, 60 for CA) and `plmid-task-def-ca.yaml`.
- Parameters JSON, `deploy-full-stack.sh`, `deploy/Dockerfile(.dashboard)`, `deploy/Jenkinsfile`, `DEPLOYMENT_GUIDE.md`.
- **CA** and **dev** environment configs.

What `724f4e8` added:
- **Multi-server SSH:** `ssh_targets` in config, `create_ssh_client_pool` / `close_ssh_client_pool`, per-target SSH settings merged with defaults.
- Services and log paths mapped to the right host (`_resolve_log_ssh_client`); log lines tagged with their host.
- So one monitor run can collect from several Teamcenter servers.

What `9822699` added:
- **AWC usability:** `/api/usability-trend` (Robot Framework pass-rate graph).
- User Experience status added to the monitor's **email subject and body** (`build_key_service_notification`, `build_monitor_email_subject`).
- Postgres changes and monitor tests (+80).
- **~4.2k lines of docs in one commit:** `ARCHITECTURE` 804, `COMPONENTS` 899, `DEPLOYMENT` 896, `API_REFERENCE` 946, `INDEX` 402, `ENVIRONMENT_ONBOARDING` 227.

### 24.3 Their main areas of ownership (current `plm_aiops` code, by blame)
| Area | Files (their lines / total) |
|---|---|
| **AI root-cause analysis prompt + log pipeline** | `health_rollup_orchestrator.py` 957/966, `orchestrator_utils.py` 456/551 (incl. the original `call_claude`) |
| **RAG engine** (PDF chunking, Titan embeddings, cosine search, **Java source-code retrieval**) | `semantic_analyzer.py` 355/364, `pdf_docs_service.py` 232/404 |
| **AI context layer** (SSH snapshots of logs/configs/signals into Postgres, enrichment) | `context_snapshot_service.py` 367/367, `context_enrichment_service.py` 158/158, `local_docs_service.py` 135/135 |
| **Capacity / availability agents** | `capacity_orchestrator.py` 682/715, `availability_orchestrator.py` 413/435 |
| **Persistence** | `postgresql_store.py` 989/1070, `dynamodb_store.py` 491/496, `run_data_utils.py`, migrations |
| **SSH collection** (single → multi-server) | `ssh_signal_collector.py` 556/556, `ssh_manager.py` 477/501 |
| **Monitor + dashboard backend** | `periodic_monitor.py` 661/733, `dashboard_service.py` 1241/1977, `email_notifier.py` 284/311, `s3_uploader.py` |
| **MCP service-restart server** (write-capable) | `mcp_service_control_server.py` 147/148 |
| **AWS deployment + environments** | CloudFormation, ECS task defs, deploy scripts; CA / dev / QMS1 / QMS2 configs |
| **Docs** | `docs/*.md` (~4.2k lines), `config/CONFIG.md`, `deploy/DEPLOYMENT_GUIDE.md` |

**Not theirs** (307005326):
- the **Ask-AI chat agent** (`query_context_builder.py` 750/896, the `/api/ask` endpoint, the switch to **Nova Micro**),
- the **read-only MCP query server** (`mcp_query_server.py` 368/413),
- Saviynt/OIDC auth, the multi-environment registry (`config_registry.py`),
- the Robot Framework parser, `perf_store` (212/389), the UX orchestrator (365/456),
- the AI-agent planning docs, most tests, and the whole shipped `develop` dashboard.

---

## 25. AI-assisted development: how the code itself was written

### 25.1 Evidence in git (all branches)
| Evidence | Count | Who / when |
|---|---|---|
| `Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>` | **178 commits** | 177 by AEROAD\307005326 (2026-07-14 → 10-14), 1 by Sunil Vyawahare |
| `Co-Authored-By: Claude Opus 5.5` | 4 | 307005326, 2026-11-06 → 11-11 (incl. the PR #84 rollback) |
| `Co-authored-by: Copilot Autofix powered by AI` | 2 | Gary Anderson, 10-21 and 11-09 ("Potential fix for pull request finding …") |
| `copilot-swe-agent[bot]` | 1 | Branch `copilot/fix-code-for-review-comment`, "Initial plan" only (never merged) |
| **On `develop`** | **147 of 211 non-merge commits (~70%) are Claude co-authored** | incl. the foundational `a8eaa26` (the entire 5,171-line dashboard) |
| `.superpowers/sdd/…` + `docs/superpowers/{specs,plans}/…` (AI agent planning files) | 13 + 4 files on `plm_aiops` (more on the two AIOps feature branches) | Added by 307005326 (07-01 "chat agent", "Nova model"; 07-22 multi-env; 08-05 MCP refactor) |
| AI trailers by 570007219 | **0** | — |

### 25.2 The workflow used: Claude Code + the "superpowers" plugin
This is a structured, AI-agent development process. The files in the repo show each stage:
1. **Brainstorm → design spec** (`docs/superpowers/specs/2026-07-01-mcp-query-assistant-design.md`): goals, architecture, constraints.
2. **Implementation plan** (`docs/superpowers/plans/2026-07-01-mcp-query-assistant.md`, 1,800 lines). It starts with *"For agentic workers: REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development"*, then lists tasks.
   - Each task gives files, interfaces consumed and produced, and **test-first steps** with checkboxes.
   - It sets global constraints: read-only tools, SSH allowlist, Claude Haiku 4.5 via Bedrock, ~8K token context cap, 10 questions/min, 500-char questions.
3. **Subagent-driven development:**
   - for each task, a **brief** (`.superpowers/sdd/briefs/task-N-brief.md`) is handed to a sub-agent with the exact interfaces, requirements, prompts and test cases;
   - the sub-agent implements it and writes a **report** (`task-N-report.md`);
   - a **progress ledger** (`.superpowers/sdd/progress.md`) tracks status against a base commit.
4. Then code review, fix commits, and merge. The commit bodies are detailed "why" explanations in Conventional-Commit format, which is typical of Claude Code.

Features built this way, per the plan files:
- the MCP Query Assistant / Ask-AI chat (07-01),
- the multi-environment dashboard (07-22),
- "merge monitor dashboard" and "PLM docs integration" (08-05, on the feature branches).

### 25.3 What this means
- **Most of the shipped app was written by one engineer (307005326) working with Claude Code.** That explains the speed: the full Phase 1 + 2 dashboard (24 commits, ~5k lines) was written in one day on 2026-08-27.
- **Trailers undercount AI use.** 307005326 added AI planning files on 07-01, but trailers only start on 07-14.
- **No trailer doesn't prove no AI.** 570007219's 09-07 docs drop (6 files, ~4.2k lines in one commit, emoji section headers, "Last Updated" banners, role-based navigation tables) *looks* like typical AI-generated documentation, but nothing in git proves it. Don't state it as fact.
- **For interviews:** AI-assisted development is normal now. The honest skill is directing it: writing specs and plans, reviewing output, testing, and fixing what the AI got wrong. The SSO-fix commits (section 11.3) show that real-world debugging was still needed.

---

## 26. How AI is used inside the product

**The shipped app (`develop`) makes no AI or LLM calls at all.** There's no Bedrock, OpenAI or LangChain code in `app/` or `static/`, despite the header subtitle "AI Powered Insight Dashboard". All the AI is in the `plm_aiops` lineage.

### 26.1 AI touchpoints in `plm_aiops`
| # | Feature | Model / API | Trigger | Main author |
|---|---|---|---|---|
| 1 | **Health root-cause analysis (RCA)** | Claude Haiku 4.5 (`us.anthropic.claude-haiku-4-5…`) via Bedrock `invoke_model`, Anthropic Messages format | every monitor run (ECS schedule, default 120 min) | 570007219 |
| 2 | **Availability triage** summary | same Claude | every run | 570007219 |
| 3 | **Capacity / FinOps** summary | same Claude | every run | 570007219 |
| 4 | **User-experience** analysis (Robot Framework timings vs baseline) | same Claude | every run | 307005326 (plus 570007219 extraction work) |
| 5 | **RAG over Siemens PDFs** (Teamcenter server/system admin guides) | Amazon **Titan Text Embeddings v1** (`amazon.titan-embed-text-v1`), cosine similarity in numpy | inside 1 and 7 | 570007219 |
| 6 | **Code-aware context**: Java source of the ECS service, pulled by matching identifiers found in log lines | regex extraction (no model) | inside 1 | 570007219 |
| 7 | **"Ask AI" chat panel** (`POST /env/<slug>/api/ask`) | **Amazon Nova Micro** (`amazon.nova-micro-v1:0`) via Bedrock **Converse API**, temperature 0, 4,000 max tokens | user question | 307005326 (chat, Nova); 570007219 (enrichment layer) |
| 8 | **MCP query server**: tools `get_status_summary`, `get_run_history`, `search_docs`, `ask` for AI clients | FastMCP (stdio/SSE) → Bedrock | an external AI assistant calls it | 307005326 |
| 9 | **MCP service-control server**: `list_restartable_services`, `restart_services(services, dry_run)` | FastMCP → SSH | an external AI assistant calls it | 570007219 |

Settings (from `config/teamcenter_multi_agent.yaml`):
- Agents: `temperature 0.05`, `max_tokens 15000` (health forces ≥ 20000), connect timeout 60 s, read timeout 600 s.
- Chat: `max_context_tokens 12000`, `rate_limit_per_minute 10`.

### 26.2 Health RCA pipeline, step by step (core AI feature, 570007219)
1. **Collect signals over SSH:** disk, CPU, RAM, service processes and service logs. Multi-server since `724f4e8`.
2. **Deterministic status first.** Thresholds (disk, CPU, RAM, log-error and service-down) produce `overall_status` and "drivers" without any AI. **The LLM never decides whether something is down. It only explains.**
3. **Clean up the logs:**
   - `filter_valuable_logs` drops noise (e.g. "TcServer … assigned to", "re-authenticated", pool count lines);
   - dedupe and trim;
   - `explain_log_findings` adds a short "why this line matters" for up to 12 lines;
   - the log window is turned into a timeframe label.
4. **Retrieve documentation (RAG):** the query is the drivers plus the top log lines. It is embedded with Titan, compared by cosine similarity against cached PDF chunk embeddings, and the **top 2 chunks** are kept, each ≤ 5,000 chars. Results are cached for 24 h.
5. **Retrieve source code:** if error keywords are present, identifiers from the log lines are matched against **ECS Java source** (from S3 or local disk) with regexes for `class Name {…}` and methods. This gives the model the code behind the error.
6. **Build the prompt** in labelled sections: role ("system health expert performing root cause analysis") → output rules → status and active drivers → signals JSON → config context (thresholds, service commands, log paths) → logs → log explanations → documentation → source code.
   - If the prompt is too long, a **budget** applies: logs ~50%, docs ~20%, config ~15%, code gets the rest.
7. **Output contract the prompt enforces:**
   - a markdown table with 3–5 rows: `Component | Main Issue | Frequency | Time Frame | Fix | Other Notes`;
   - Time Frame must be a real `YYYY-MM-DD HH:MM:SS UTC` timestamp, not "recent";
   - Fix must start with a verb (Clean, Rotate, Restart…);
   - then 3–5 recommendations, each prefixed 🔴 CRITICAL / 🟡 HIGH / 🟢 MEDIUM / ⚪ LOW;
   - explicit instructions not to exaggerate urgency, and to correlate error lines with surrounding context.
8. **Call Claude** through `call_claude`: Bedrock `invoke_model`, `anthropic_version: bedrock-2023-05-31`, 3 attempts with exponential backoff (1 s, 2 s).
9. **Post-process and verify:**
   - `enforce_timeframe_in_markdown_tables` overwrites vague timeframes with the real log window;
   - `extract_recommendations` and `extract_first_markdown_table` parse the output into structured fields (`root_cause`, `recommendations`, `table`, `log_summary`);
   - the result is stored in Postgres and shown on the dashboard;
   - email goes out only when a key service or endpoint **changes state**.

### 26.3 The other agents
- **Capacity / FinOps:**
  - Python computes `days_to_full = (size − used) / growth_per_day` and threshold recommendations (< 30 days or < 90 days).
  - Claude only writes **one "Current State" sentence (≤ 180 chars) and exactly 3 action bullets (≤ 90 chars, verb first)**.
  - If the model returns no bullets, `build_fallback_capacity_recommendations` generates them deterministically.
- **Availability:** HTTP, ping and TCP checks decide status. Claude writes a triage summary ("availability and incident triage agent … user impact, triage routing").
- **User experience:** compares Robot Framework keyword timings against baselines and SLAs. Claude writes the degraded-operations summary.

### 26.4 RAG details (570007219's `semantic_analyzer` + `pdf_docs_service`)
- **Chunking:** PyPDF2 text extraction, **1,000-char chunks with 300-char overlap**.
- **Embedding:** Titan (1,536-dim vectors), 8 parallel threads.
- **Storage:** embeddings and chunks are pickled locally or in **S3 with a manifest**. Only changed PDFs are re-indexed. `scripts/index_pdf_docs.py` builds the index offline.
- **Retrieval:** brute-force cosine similarity in numpy, top-k. There is no vector database, which is fine at this scale (two admin PDFs).
- **Limits:**
  - fixed-size character chunking splits mid-sentence and mid-table;
  - pickle files are a security risk if the bucket can be written by others;
  - no relevance threshold, so top-k is always injected even when nothing is relevant.

### 26.5 The Ask-AI chat pipeline (307005326's chat + 570007219's enrichment)
1. **Gatekeeping:** `@require_role("viewer")` (Saviynt group via the ALB OIDC header), **10 questions per minute per IP**, ≤ 500 chars, scope `latest | history | all`.
2. **`classify_question`:** keyword tagging, no AI. Tags: service, capacity, error, config, general.
3. **`assemble_context`:**
   - latest agent runs from Postgres;
   - history: up to 5 runs over a window **inferred from the question** ("last week" → 7 d, "yesterday" → 48 h, "last N hours" → N h, "right now" → 2 h, default 24 h);
   - PDF search for config questions;
   - **live SSH** only if the question says "current", "right now" or "live", and every command must pass `validate_readonly_command` (allowlist plus blocked patterns).
4. **`build_enriched_context`** (570007219) adds:
   - the latest **context snapshot** (last 500 lines of each service log, service config files, live signals, collected over SSH during monitor runs and stored in Postgres with 7-day retention);
   - top 3 PDF chunks;
   - "local docs" from S3.
5. Context is capped at about `max_context_tokens × 4` characters, then sent with the **read-only system prompt**: "You NEVER execute commands or make changes… frame as 'you should run…'… do not reveal credentials… cite which data source informed your answer".
6. Bedrock **Converse API** (model-agnostic, so Nova, Claude or Llama can be swapped by config) → answer plus `sources_used`. On failure it degrades to "AI analysis temporarily unavailable".
- **Why Nova Micro** (README): cheapest Bedrock model, low latency, and the task is just summarising already-structured JSON. Heavier multi-step analysis stays on Claude Haiku.

### 26.6 MCP (Model Context Protocol) servers
- **What MCP is:** an open protocol for exposing "tools" that AI assistants (e.g. Claude Desktop, VS Code Copilot agents) can call. Here it's built with `FastMCP`, over stdio or SSE.
- **Query server** (307005326): 4 read-only tools with clamped limits and allowed agent names. An AI assistant can ask "what's the status of CA?" and get grounded data.
- **Service-control server** (570007219): `restart_services` runs **restart commands from config over SSH**.
  - Guardrails: an allowlist of service names, a `dry_run` mode, and refusal of unknown names.
  - Risk: anyone who can edit the config or reach the MCP server can make an AI restart production services. The 07-01 plan said the read-only query server would *replace* it, but it is still in `plm_aiops`.

### 26.7 Design principles worth stating in an interview
- **Deterministic facts, AI explanation.** Status and thresholds are computed in code; the LLM writes the narrative. Model errors can't create false outages.
- **Ground the model:** live signals, logs, config, vendor docs (RAG) and source code. It must cite sources and use real timestamps.
- **Constrain the output format** (table schema, verb-first fixes, priority tags, length limits), then **parse and verify** it in code, with deterministic fallbacks.
- **Pick the model by task:** Claude Haiku for multi-step root-cause analysis, Nova Micro for cheap chat, Titan for embeddings, all switchable by config.
- **Guardrails:** read-only prompt, SSH command allowlist, rate limits, input length limits, token budgets, retries with backoff.

### 26.8 Weaknesses / risks (what a sharp interviewer will ask)
- **Logs and configs go to an LLM.** That needs redaction of secrets, hostnames and user IDs. The prompt asks the model not to reveal credentials, but nothing filters the input before it's sent.
- Raw `cat` of log directories over SSH, with paths built by string formatting from config.
- **Pickle** deserialisation of cached embeddings.
- The **service-restart MCP tool** is write access for an AI.
- The read-only SSH validator is a heuristic, not a sandbox.
- **No evaluation harness** to check that AI recommendations are correct. Tests only check parsing and extraction.
- Rate limiting is per process and per IP.
- OIDC claims are decoded without verifying the signature (it relies on the ALB).

### 26.9 How this connects to the shipped app
The team kept the **AI-free**, Nagios-based `develop` app as the production path (OpenShift/Helm/GitOps). The AIOps AI features stayed on separate branches (`plm_aiops`, `tc-prod-log-analysis`, `consume-mcp-framework-packages`) running on AWS ECS. The repo doesn't say why. Section 12 lists likely reasons: architecture-review friction, SSH-to-prod risk, the gov landing zones, and the extra LLM dependency.

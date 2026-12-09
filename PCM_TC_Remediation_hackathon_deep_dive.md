# PCM → Teamcenter, end to end: the production integration, your Spring Boot 3 work, and the PCM–TC Remediation hackathon

**What this file is:** one ordered study guide. It starts from zero (what a parts list is) and walks the **real production workflow** step by step:
- PCM → Kafka → `services-bom-consumer` → `services-bom` → Teamcenter → validation → Kibana;
- **your own merged work** (the Spring Boot 3 migration);
- the **hackathon AI agent** built on top of all this, and the **AI stack** it uses;
- **interview scrutiny rounds** written by five separate "interviewer" agents.

**Conventions used throughout:**
- 🧒 **Simple example**: how you'd explain it to a 15-year-old.
- 🛠️ **Tech example**: what it looks like in the real system or code.
- 📄 **Code**: real code from the repos, shortened with `…` (file and line given).
- ✅ verified in code · ⚠️ caution / risk · ❓ unconfirmed (ask the team).

**Sources:**
- Repos, all read on `develop`: `ge-aero-sandbox/2026_Hackathon_PCM_TC_Remediation`, `ge-aero/teamcenter_services-bom-consumer`, `ge-aero/teamcenter_services-bom`, `ge-aero/teamcenter_bom9-bmide`, `ge-aero/teamcenter_bom9-modules`, `ge-aero/teamcenter_tc_foundation`, `ge-aero/teamcenter_plm-gateway`, `ge-aero/teamcenter_pcm9-bmide`, `ge-aero/teamcenter_bom9-extractor`.
- Local clones: [2026_Hackathon_PCM_TC_Remediation](../../2026_Hackathon_PCM_TC_Remediation/), [BOM9/](../../BOM9/), [teamcenter_pcm9-bmide](../../teamcenter_pcm9-bmide/).
- Analysed 2026-11-17/18. Reorganised into this learning order on 2026-11-18.

> This is a **study file, not resume content**. Nothing in `resume_content.md` or the other resume files was changed.
> Passwords, hostnames, e-mail addresses, account ids, real part numbers, tcIds and user ids from the repos are deliberately left out. All ids in examples are invented.

---

## How to use this file

| Part | You'll learn | Read time |
|---|---|---|
| **0. Who built what** | Exactly which parts are yours and which aren't (read first; it shapes every answer) | 3 min |
| **1. The world** | BOM, Teamcenter, BOM9, PCM, BPP, ECN, markup, the fields on a BOM line, and the cast of systems | 25 min |
| **2. The workflow, step by step** | The production chain in order, with the real code at each step, a worked example, failure handling, and where the data lives in Oracle | 45 min |
| **3. Your contribution** | Your 9 commits: the Spring Boot 2 → 3 migration, before/after code, why each change, risks, how to tell it | 20 min |
| **4. The hackathon agent** | What it does, how it's built (4 layers), its data files, how AI built it, trade-offs, gaps | 40 min |
| **5. The AI stack from zero** | LLMs, embeddings, vector search, RAG, Graph RAG, structured output, LangChain, LangGraph, Bedrock | 25 min |
| **6. Interview preparation** | Honest framing, a quick-fire drill, then 5 scrutiny rounds (PLM domain, integration architect, AI engineer, bar raiser, live code reading) | as long as you need |
| **Appendix** | One glossary, open questions to confirm, where everything is on disk | reference |

**Suggested order:**
1. Read Parts 0–2 once, slowly.
2. Then Part 3 until you can tell it without notes.
3. Then Parts 4–5.
4. Then do Part 6 out loud.

---

# Part 0. Who built what (read this first)

| Thing | Who built it | Evidence |
|---|---|---|
| **The production integration**: `services-bom-consumer`, `services-bom`, BOM9 (C++), `tc-foundation`, `plm-gateway`, PCM9 | GE Teamcenter / BOM teams, 2019 → 2026 (25 authors in the consumer, 31 in services-bom) | `git log` in each repo |
| **The Spring Boot 2 → 3 migration of `services-bom-consumer`** (plus CI updates and the Teamcenter 2406 deployment profiles) | **You** (AEROAD\270003853): 8 commits + 1 merge, 7 Jan – 5 Feb 2026, branch `feature/2406`, merged by a teammate via **PR #229** (with 2 small teammate fixes). Released in **v2.0.0**, a **team release** that also contains teammates' follow-ups (Micrometer tracing, k8s/datasource config) | `git log --author=270003853` in `teamcenter_services-bom-consumer` (Part 3) |
| **The PCM–TC Remediation hackathon agent** | Another GE engineer, the hackathon author: all 10 commits, an individual "AI SummerSlam 2026" entry, built with Claude Code over 4 days (07-20 → 07-23-2026) | `git shortlog`, the slide deck, the daily logs |

**What that means for interviews:**
- **Part 3 is yours.** Own it fully: what you changed, why, what broke, what you'd do next.
- **Part 2 is the system you worked on.** Explain it confidently as "the integration I worked on / supported". Don't say you designed it.
- **Part 4 is a colleague's project you studied in depth.** You can explain, defend and critique it ("its design chose X; I'd change Y"). **Don't claim you built it.** It has a named author, a slide deck and a demo, and anyone at GE can check. Part 6.1 has safe wording.

---

# Part 1. The world: the basics you need first

## 1.1 A parts list (BOM)

🧒 **Simple example:** a LEGO set comes with a booklet listing every brick: "4 × red 2x4 brick, page 3, step 7". A jet engine has a booklet too, with thousands of parts, organised into sub-assemblies (fan, compressor, turbine…), each with its own list. That booklet is the **BOM**, the Bill of Materials. Each row is a **BOM line**.

🛠️ **Tech example:**
- In Teamcenter a BOM line is an **occurrence** (`PSOccurrence`): "this child part is used in this parent assembly, this many times, with these notes".
- Occurrences live under a **BOM view revision** of the parent assembly.
- Joined in SQL, the chain is `PITEM → PPSBOMVIEW → PPSBOMVIEWREVISION → PPSOCCURRENCE`.

| Term | Meaning |
|---|---|
| **Assembly** | A part made of other parts; it has its own BOM |
| **BOM line** | One row: child part + quantity + extra data (drawing sheet/zone, notes) |
| **EBOM** | **Engineering** BOM: how design engineering defines the product |
| **MBOM** | **Manufacturing** BOM: how the factory builds it (re-grouped by build steps and plants) |
| **MBA** | **Model Based Assembly** (expanded in a BOM9 LOV) |
| **Precise vs imprecise BOM** | Imprecise: the line points to a part (*Item*), so "use the latest revision". Precise: the line points to an exact *revision*. ⚠️ SQL that only follows one path silently loses the other kind of line |

## 1.2 Teamcenter: the official library

🧒 **Simple example:** Teamcenter is the school library's master catalogue. It's the **one official copy** of every engine's parts list. Factories build from it. You don't scribble in it; changes go through an approval process.

🛠️ **Tech example:** Siemens **Teamcenter** is a PLM (Product Lifecycle Management) system.

| Piece | What it is |
|---|---|
| **Tiers** | Client → web tier → **server pool** (many `tcserver` processes, managed by a *pool manager*) → **Oracle database**. GE's DB schema is called **INFODBA** |
| **APIs** | **SOA** (service-oriented API that external Java/.NET/C++ clients call over HTTP) and **ITK** (the C/C++ API used *inside* the server for customisations) |
| **BMIDE** | Business Modeler IDE, where the **data model** is defined: **business types** (e.g. `ItemRevision`), **properties**, **LOVs** (lists of allowed values), **GRM rules** (which objects may be related to which), **note types** (text notes on BOM lines), **runtime types** (computed on the fly, not stored) |
| **Templates** | A bundle of data-model extensions. Each custom template uses a short prefix ending in a digit: `GEA9`, `BOM9`, `PCM9`, `BGA9`… |
| **PUID** | Every stored object's unique id: **14 characters**, stored in `VARCHAR2(15)` columns. One object is split across several tables that share the same PUID |
| **Workflow (EPM)** | Approval processes made of *handlers* (C++ functions) |
| **Discriminator** | The name of an SOA client session; it pins a client to one server process in the pool |

## 1.3 BOM9: GE's add-on for engine parts lists

🧒 **Simple example:** Teamcenter is the library. **BOM9** is GE's custom set of shelves, forms and rules added to it, built specially for jet-engine parts lists and the way GE changes them.

🛠️ **Tech example:** BOM9 is GE Aerospace's Teamcenter solution for **engine BOMs and their change process** (install feature "GE Engineering BOM"; Teamcenter 2406, with branches preparing for 2512).
- ❓ The meaning of "BOM9" itself isn't stated. The "9" follows the custom-prefix convention.

| Layer | Repo | What's inside |
|---|---|---|
| Data model | `bom9-bmide` → `bmide/extensions/*.xml` | `default.xml` (engine model, change transaction, BOM-line extension, multi-sheet zone, MBA), `mbom.xml`, `ddd.xml` (design-delta), `ew.xml` (engineering change objects), `hnc.xml`, `wnb.xml`, `lovs.xml`. ❓ HNC / WNB / EW aren't expanded |
| Server code | `bom9-bmide` → `bmide/src/server` | **SOA services** (incl. `BOM9SoaPcmServices`, the one PCM uses) and ~100 **workflow handlers** (e.g. `BOM9_BOM_CreateKafkaEvent`, `BOM9_ECN_ComputeFeedbackForFinalizeMarkup`, `BOM9_ECN_PromoteAssemblyToChecked`) |
| Business logic | `bom9-modules` | `ServicesManager` (routes PCM operations), `ChangeManager` (applies markups, incorporates ECNs), EBOM/MBOM managers, design-delta, model checks |
| Shared C++ library | `tc-foundation` | ITK++ wrappers (`Item`, `BomLine`, `BomWindow`…), `BomMarkup`, `ChangeNotice`, **`KafkaManager`** (posts to the Kafka Proxy), REST/OAuth helpers |
| Java transformations | `plm-gateway` | Converts and validates BOM and change data (XML/JSON/CSV/Excel) over a canonical model. **Holds `BPPChangesComparator`**, which writes the "mismatch" messages. Teamcenter's C++ calls it as a command line (`PlmGateway::invokeCommandChain`, run with `system()`; the command template sits in preference `BOM9_PlmGateway_JavaCommandLine`) |
| Delivery | all | Conan packages, Jenkins (Windows + RHEL8), Sonar scans, installed with Teamcenter's TEM installer |

**Key BOM9 objects:**
- `BOM9ChangeTransaction`: one PCM request plus its stored response. Used for **retries and idempotency**.
- `BOM9ChangeAction`: one line change: action, type, state, **SIN**, from-line, to-line, impacted assembly, stock disposition (`NONE / RESTRICT / REWORK / TERMINATE`).
- `BOM9BomLineExtension`: extra data on a line (source, approval status, order quantity). It links to its occurrence by storing the occurrence's UID **as a plain string** (`bom9PSOccurrenceUID`), not through an `R…U` reference.
- `BOM9PSMultiSheetZone`: a line's **zone, sheet and quantity** per drawing sheet (multi-value lists).
- `BOM9EngineModelRevision`, and `BOM9EBOM` / `BOM9MBOM` / `BOM9MBA` (structure contexts).
- Markup on lines uses Teamcenter's own `Fnd0Markup` / `Fnd0MarkupChange`. BOM9 adds `BOM9MarkupID`, and tags lines that belong to a change with a **"BPP" variant condition**.

## 1.4 PCM, BPP, ECN, markup, CID/ACID

🧒 **Simple example:** engineers don't write in the library's official book. They write changes in pencil in a **draft notebook (PCM)**.
- Each change needs a numbered **assignment slip (BPP)**: "#4521: this bracket keeps cracking; replace it".
- The red-pen edits for that slip are the **markup**: add this line, change that one, remove this one.
- The library opens a matching **change folder (ECN)** for slip #4521 and files everything about it there.

🛠️ **Tech example:**

| Concept | What the code proves | Where ✅ |
|---|---|---|
| **PCM** = a separate system where parts-list changes are authored | Change data carries `source: "PCM"`; `services-bom` fetches "PCM markups" from PCM's REST API; the README says "Teamcenter Services for PCM". ❓ **The acronym isn't expanded anywhere** | `ServicesManager.cxx`, `PCMService.java`, README |
| **BPP** = the change project / package id | In Teamcenter each BPP id resolves to an **ECN revision** (`ChangeNoticeRevision::findByBpp`). The PCM9 template models a BPP as a **Schedule Manager** project with tollgates TG0/1/3/6/9 and review-board (PCB) workflows. BOM9 says the BPP **authorises release and incorporation** of a change. ❓ Expansion unconfirmed | `ServicesManager.cxx`, `teamcenter_pcm9-bmide`, `bom9-bmide default.xml` |
| **ECN** | The Teamcenter change object (Change Notice) for the BPP. ✅ Class **`TCM9ECN` / `TCM9ECNRevision`**; the BPP id is property **`tcm9_bppNumber`** (`PTCM9ECN.PTCM9_BPPNUMBER`); the markup state is **`tcm9_bppMarkupState`**. Markup datasets, impacted assemblies and engines attach to it | `bom9_change/ChangeNotice.h`, `ChangeNoticeRevision.h` |
| **Markup** | The list of proposed line changes (ADD / CHANGE / DELETE) per impacted assembly | event JSON, `ChangeManager::applyPcmMarkup` |
| **CID / ACID** | **ACID** = a *supplement* change to a regular CID; its ECN revision's parent is the main ECN; a BPP id starting with `A` is treated as an ACID. Lines carry **cut-in / cut-off CID** (which change adds or removes them). The hackathon slide says incidents "block **CID issuance**". ❓ Expansion unconfirmed | `executeProcessMarkup`, `BPPChangesComparator`, BOM9 schema |
| **Markup states** | Open → Partial → Checked → Final (on the ECN revision) | `computeFeedbackForFinalizeMarkup` |

**❓ Questions to ask the team** (never guess these in an interview; say "I'd confirm the expansion"):
1. What do **PCM**, **BPP**, **CID / ACID**, **SIN**, **PPF**, **DECC** stand for?
2. Is today's PCM system related to the PCM9 Teamcenter template ("GE Aviation – PCM")?
3. What exactly is the "DTE" service that `services-bom` calls to fetch PCM's markups?

## 1.5 The fields on a BOM-line change (what you'll see in the logs)

🧒 **Simple example:** every row in the booklet has a **name tag** that never changes (SIN). When a row is changed, the library doesn't rub it out. It **crosses out the old row and writes a new one underneath**, so the new row gets a **new sticker** (tcId). To know two versions of a row are "the same row", compare name tags, not stickers.

| Field | Meaning (✅ from code and data) |
|---|---|
| `bppRef` | The change project id (the BPP). It's the `objectContext` of SOA requests and the key to find the ECN |
| `acid` | Supplement change id, if any (empty in the sample) |
| `transactionId` | Id of **one** line change / request (1,028 distinct in the sample, one per line change). Stored in `BOM9ChangeTransaction`. **Not the BPP id** |
| `partRef` | On a `lineChangeList` entry: the **assembly** the changes belong to. On a line: the part placed on that line |
| `actionType` | `ADD` (only a *to* line), `CHANGE` (both *from* and *to*), `DELETE` (only *from*) |
| `from` / `to` | The line before and after the change |
| `tcId` | Teamcenter's id for the BOM line: the **occurrence PUID** (14 chars of `[A-Za-z0-9_$]`). It differed from→to on all 635 CHANGE lines, while the part number changed on only 335. **Why** ✅: a CHANGE **creates a new line** (a copy of the old one). The old line gets the change's variant condition `CID=false` and the new one `CID=true` (`ModifyLineChangeCommand.cxx:95–126`) |
| `sin` / `sinRef` | Line identifier within the assembly. **Never changed from→to (0/635), so it's the stable line key.** On EBOM lines BOM9 reads it from the occurrence name `bl_occurrence_name` (`EBomLine.h:27`); it's also stored on `BOM9ChangeAction.bom9Sin`. ❓ Expansion unconfirmed |
| `partNumber`, `nomenMini` | Part id (`PITEM.PITEM_ID`); short description |
| `zone`, `sheet`, `quantity` | Where on the drawing the part appears and how many. A flattened `BOM9PSMultiSheetZone`: zone count = sheet count on every line; per-zone quantities add up to the total. Quantity can be `ALT`/`AR` (text!) |
| `ppf` | Design-engineering-related line attribute (values like `WORD_WORD`; proxy values `PPF_PENDING`, `PPF_NOT_REQUIRED`, `PPF_NOT_IDENTIFIED`). Stored as BOM-line note `BOM9EC_PPF`. ❓ Expansion unconfirmed |
| `status` / `intendedStatus` | Line release status, LOV `BOM9EC_Status`: Preliminary → Checked → RTM (Released to Manufacture) → RTA (Released to Assembly) → EBOM → Locked / Obsolete / MBA |
| `deImpact` | Design-engineering impact flag on an assembly. ❓ DE / DECC appear to mean "design engineering" / "DE-controlled" |
| `user`, `timestamp`, `active` | Who made the line change and when; whether it's active |
| `process {status, content}` | `Success`/`Fail` plus a message, at **BPP**, **assembly** and **line** level |

## 1.6 The cast of systems (who's who in the workflow)

🧒 **Simple example: the post office.**
- **PCM** writes letters.
- **Kafka** is the mailbox.
- The **Kafka Proxy** is the mailbox's front window: you can only post and collect letters through it.
- **`services-bom-consumer`** is the mail carrier, who keeps a notebook of every letter delivered.
- **`services-bom`** is the receptionist at the Teamcenter office.
- The **connection-pool service** hands out visitor badges.
- **Teamcenter** is the office that does the work.
- **plm-gateway** is the clerk who compares two copies of a document line by line.
- **Kibana** is the diary where PCM writes down every reply it gets.

| System | Role | Tech |
|---|---|---|
| **PCM** | Authors changes; publishes events; exposes a REST API with its markups; logs replies to Kibana | external system ❓ |
| **Kafka** | Event backbone. Topics: `events.plm.bpp.ebom.changes` (from PCM), `events.plm.bpp.changes.processed` (ECN events), `events.plm.bpp.ebom.changes.processed` (Teamcenter's outbound events + replies) | enterprise Kafka |
| **Kafka Proxy** | HTTP front door to Kafka: read by group/topic/partition/offset; post messages (returns **201**) | REST |
| **`services-bom-consumer`** | Polls Kafka via the proxy, de-duplicates, records state in Oracle, forwards to `services-bom`, replies to PCM, e-mails, retries | Spring Boot 3, Oracle, OpenShift |
| **`services-bom`** | REST front door to Teamcenter: pooled SOA login → `processPcmRequest`; runs **validate-partslist** | Spring Boot, Teamcenter SOA client 2406, plm-gateway |
| **Connection-pool service** | Reserves and releases Teamcenter sessions (discriminators) | REST |
| **Teamcenter + BOM9** | Applies and finalizes markups; runs the check workflow; publishes `finalize-markup` | C++ (ITK), SOA, workflows |
| **plm-gateway** | Format conversions; **`BPPChangesComparator`** (PCM vs TC) | Java library / CLI |
| **Oracle** | Teamcenter's DB (`INFODBA`), and the consumer's own tables (`TC_INTEGRATION_MGMT`) | Oracle |
| **Kibana** | Where PCM logs each reply (Event Data + Event Response). **This is what support engineers read**, and what the hackathon parses | Elastic stack |

---

# Part 2. The workflow, step by step (production)

## 2.0 The whole picture

🧒 **Story version.**
1. An engineer finishes red-penning slip #4521 in the draft notebook (PCM) and drops a letter in the mailbox: "please **apply** these edits".
2. The mail carrier (consumer) picks it up, writes it in their notebook, and hands it to the receptionist (`services-bom`).
3. The receptionist gets a visitor badge (pooled session), walks into the library office (Teamcenter), and the office applies the edits to a draft copy.
4. Later the engineer posts "please **finalize** slip #4521". The office runs its checklist (workflow), then posts its own letter back to the mailbox: "finalize done".
5. The mail carrier sees that letter and asks the receptionist to **compare** the notebook's version with the library's version, line by line.
6. The comparison result goes back to the engineer, who files it in the diary (Kibana).
7. If the two versions disagree, the diary shows **"mismatch"** lines. That's what support engineers, and the hackathon agent, have to explain.

🛠️ **Tech version** (every arrow ✅ verified in code):
```
 PCM ──publishes──► Kafka  events.plm.bpp.ebom.changes        (apply-markup, finalize-markup, create-group-same-as, acid-created)
                    Kafka  events.plm.bpp.changes.processed   (ecn-approved, ecn-canceled, ecn-rejected, ecn-issue-cancel-requested)
                                 │  read over HTTP through the Kafka Proxy (no Kafka client library)
                                 ▼
 services-bom-consumer  (one pod per topic partition; polls every 1 s)                         [STEP 2]
   • record the event in Oracle (TC_INTEGRATION_MGMT); skip it if its eventId was already processed
   • POST /api/app/tc/v1/ebom/event/{bypass} ─────────────►  services-bom                     [STEP 3]
                                                             • reserve a Teamcenter session (connection-pool service → discriminator)
                                                             • SOA login → BomService.processPcmRequest(opCode, objectContext = bppId)
                                                                    └──► Teamcenter BOM9 C++                               [STEP 4/5]
                                                             • release the session (finally)
   • reply to PCM via the Kafka Proxy ◄────────────────────  EventServiceResponse
   • e-mail / optional ticket / retry scheduler

 Teamcenter finalize workflow ──POST via Kafka Proxy──► events.plm.bpp.ebom.changes.processed (finalize-markup, source "Teamcenter")  [STEP 5]
                                 ▼
 services-bom-consumer ("processed" pod) ──► services-bom: finalize-markup on the processed topic = VALIDATE-PARTSLIST              [STEP 6]
    1. GET PCM's markups for the BPP (PCM REST API, OAuth)
    2. processPcmRequest opCode 200 → Teamcenter's BPP impacted lines
    3. PlmGateway.validateBppChanges(bppId, pcm, tc) → BPPChangesComparator → per-line Success/Fail + messages
 ◄── consumer publishes {"type":"validate-partslist", …} to PCM ──► PCM logs it to Kibana                                           [STEP 7]
```

---

## Step 1. PCM publishes an event

🧒 **Simple example:** every letter PCM posts uses the same envelope: an id, what kind of letter it is, who sent it, when, and the contents folded inside.

🛠️ **Tech example:** a CloudEvents-style envelope; `data` is a JSON **string** with the markup. An invented example:
```json
{
  "id": "1700000000000#jdoe#1234567",
  "schemaVersion": "1.0",
  "eventType": "apply-markup",
  "source": "PCM",
  "time": "1700000000000",
  "dataContentType": "application/json",
  "data": "{\"bppRef\":\"1234567\",\"source\":\"PCM\",\"partRef\":[\"ASSY-100\"],\"acid\":null,\"lineChangeList\":[{\"partRef\":\"ASSY-100\",\"lineChange\":[{\"actionType\":\"CHANGE\",\"transactionId\":\"9f1c…\",\"sinRef\":\"S0042\",\"from\":{\"partNumber\":\"BOLT-A\",\"tcId\":\"<occ-uid-1>\",\"sin\":\"S0042\",\"quantity\":\"4\",\"zone\":\"B3\",\"sheet\":\"2\"},\"to\":{\"partNumber\":\"BOLT-B\",\"tcId\":\"<occ-uid-2>\",\"sin\":\"S0042\",\"quantity\":\"4\",\"zone\":\"B3\",\"sheet\":\"2\"}}]}]}"
}
```

| Topic | Who writes | Event types |
|---|---|---|
| `events.plm.bpp.ebom.changes` | PCM | `apply-markup`, `finalize-markup`, `create-group-same-as`, `acid-created` |
| `events.plm.bpp.changes.processed` | PCM / change side | `ecn-approved`, `ecn-canceled`, `ecn-rejected`, `ecn-issue-cancel-requested`, `ecn-issued` |
| `events.plm.bpp.ebom.changes.processed` | **Teamcenter** (outbound) **and the consumer** (replies to PCM) | `finalize-markup` (from TC), `apply-markup` (seen here → de-markup), replies such as `validate-partslist` |

The **event `id`** format `<epochMillis>#<userId>#<bppId>` is used everywhere: by PCM, by Teamcenter's outbound events, and by `services-bom`'s validation reply.

---

## Step 2. `services-bom-consumer` picks it up

🧒 **Simple example:** the mail carrier checks the mailbox **every second**. They keep a **bookmark** saying which letter is next, and a **notebook** of every letter already delivered. A letter that's already in the notebook isn't delivered twice.

🛠️ **Tech example:**
- There's **no Kafka client library**. The service calls the **Kafka Proxy REST API** with an explicit (group, topic, partition, offset).
- So it keeps its **own offsets in Oracle**, in table `EVENT_CONSUMER`.
- **One pod per partition:**

  | Topic | dev / qa pods | prod pods |
  |---|---|---|
  | `events.plm.bpp.ebom.changes` | 3 | 5 |
  | `events.plm.bpp.changes.processed` | 1 | 1 |
  | `events.plm.bpp.ebom.changes.processed` | 1 | 1 |

  The Spring profile chooses the topic and partition, e.g. `events-plm-bpp-ebom-changes,partition-zero`.

📄 **Code**: the poll loop (`schedulers/BomConsumerScheduler.java:23`):
```java
@Scheduled(fixedDelay = 1000)                 // 1 s after the previous run finishes
public void scheduleBomConsumer() {
    if (bomConSvcProps.isConsumerActive() && consumerSchedulerStatus) {   // switchable via POST /admin/status/{bool}
        bomConsumer.startBomConsumer(bomConSvcProps.getGroup(), bomConSvcProps.getTopic(),
                bomConSvcProps.getPartition(), bomConSvcProps.getMaximumRecord(),
                bomConSvcProps.getMaxPollTimeoutValue(), TransactionType.NEW);
    } …
}
```

📄 **Code**: one pass (`consumers/KafkaBomConsumer.java` ~95–160, trimmed):
```java
transaction  = getTransaction(group, topic, partition, consumer.getOffset(), transType); // offset from EVENT_CONSUMER
kafkaMessage = getConsumerMessage(transReqInfo, maxRecords, timeout);   // GET via Kafka Proxy
kafkaBomMessage = getBomMessage(transReqInfo);                          // parse envelope {id, eventType, source, data}
consumerTran = getConsumerTransaction(transReqInfo);                    // EVENT_CONSUMER_TRANSACTION row (if any)
validTransaction = commonOpr.isValidTransaction(kafkaMessage, kafkaBomMessage);   // event type configured for this topic?
EventIdResponse eventIdResponse = commonOpr.validateEventId(kafkaBomMessage, transaction, consumer, consumerTran);

if (eventIdResponse.isProcessMessage() && validTransaction) {
    startConsumerTransaction(transReqInfo, IN_PROCESS_STATUS, "");       // write IN_PROCESS rows
    startBomDataTransaction(transReqInfo, "", IN_PROCESS_STATUS, "");
    processTransaction(transReqInfo, true);                              // → services-bom, publish, commit, mail
} else {
    logger.info("The message is already processed/No message exists/An invalid transaction for BOM Consumer");
    commit(true, transReqInfo, null);                                    // move the bookmark on
}
```

✅ **apply-markup is split per assembly.**
- `CommonOperations.java:440–455` turns one apply-markup event into **one request per `lineChangeList` entry** (per impacted assembly), each with id **`<eventId>#<partRef>`**.
- That id becomes the Teamcenter `transactionId` and the `EVENT_BOM_DATA.TC_TRANSACTION_ID` (`KafkaBomConsumer.java:439`).
- So each assembly succeeds, fails and retries **independently**.

🧒 One letter that covers 10 different shelves is split into 10 separate job slips, so a jam at one shelf doesn't hold up the other nine.

**Its Oracle tables** (schema `TC_INTEGRATION_MGMT`):

| Table | One row per | Key columns |
|---|---|---|
| `EVENT_CONSUMER` | (group, topic, partition) | `OFFSET`: the bookmark |
| `EVENT_CONSUMER_TRANSACTION` | Kafka message | `EVENT_ID`, `TOPIC`, `PARTITION`, `OFFSET`, `SOURCE`, `EVENT_TYPE`, `RETRY_COUNT`, `STATUS`, `MESSAGE`, dates |
| `EVENT_BOM_DATA` | BPP / assembly result | `BPP_NUMBER`, `TC_TRANSACTION_ID`, `STATUS`, `MESSAGE` (≤3,000 chars), FK to the transaction row |

---

## Step 3. `services-bom` routes it and logs into Teamcenter

🧒 **Simple example:** the receptionist reads the letter type, picks the right desk, **borrows a visitor badge**, walks in, gets the job done, and **always returns the badge**, even if something went wrong.

🛠️ **Tech example:** `POST /api/app/tc/v1/ebom/event/{bypass}` → `EventOperation.processEvent`.

📄 **Code** (`soa/operations/EventOperation.java:79–140`, trimmed):
```java
public EventServiceResponse processEvent(EventServiceRequest request, boolean bypass) throws BomServiceException {
    Transaction transaction = request.getTransaction();
    String eventType = request.getEventType();
    try {
        reserveResponse = connectionPoolService.reserveConnection();          // POST → pool service, get a discriminator
        eventDescriminator = reserveResponse.getDiscriminator();
        session = new EventOperationSession(bomSvcProps.getTcUrl());          // SOA connection to the TC web tier
        bomSvc = BomService.getService(session.getConnection());              // generated BOM9 SOA client
        loginToTC(session, eventDescriminator);                               // service account + discriminator

        switch (eventType) {
            case APPLY_MARKUP:
                if (transaction.getTopic().equalsIgnoreCase(BOM_IN_TOPIC)) response = applyMarkupOp.applyMarkup(request, bomSvc);
                else /* BOM_OUT_TOPIC: propagate to DE */                    response = dEMarkupOp.applyMarkup(request, bomSvc);
                break;
            case FINALIZE_MARKUP:
                if (transaction.getTopic().equalsIgnoreCase(BOM_IN_TOPIC)) response = finalizeMarkupOp.finalizeMarkup(request, bomSvc);
                else /* TC's own finalize event */                           response = validatePartsListOp.validatePartList(request, bomSvc, bypass);
                break;
            case CREATE_GROUP_SAMEAS: …   case ACID_CREATED: …   case ECN_APPROVED: …   case ECN_ISSUED: …
            case ECN_CANCELED: case ECN_REJECTED: case ECN_CANCEL_ISSUE: response = ecnCancelOp.cancelPartsList(request, bomSvc); break;
            default: throw new BomServiceException("EventType not found");
        }
    } finally {
        if (eventDescriminator != null) connectionPoolService.releaseConnection(eventDescriminator);   // DELETE → pool
    }
    return response;
}
```
**Why this matters:**
- The **same event type means different things on different topics**. `finalize-markup` **from PCM** means "finalize". `finalize-markup` **from Teamcenter** (the processed topic) means "now validate PCM vs TC".
- The `finally` guarantees a pooled session is released even when Teamcenter throws.

**Event → opCode table** (`services-bom` `application.yml`):

| Event | opCode | Event | opCode |
|---|---|---|---|
| `feature-groups-list` | 10 | `ecn-approved` | 60 |
| `live-parts-list` | 20 | `acid-created` | 70 |
| `apply-markup` (from PCM) | **30** | `ecn-canceled` / `ecn-rejected` | 80 |
| `apply-markup` (processed topic → apply-de-markup) | 35 | `ecn-issue-cancel-requested` | 90 |
| `finalize-markup` (from PCM) | **40** | `ecn-issued` → `mbom-eco-incorporation` | 100 |
| `create-group-same-as` | 50 | `validate-partslist` (fetch TC side) | **200** |
| `get-transactions` | -1 | | |

Teamcenter's own table (`bom9_pcm/TEST_PCM.cxx`) also lists 200 `get-bpp-impacted-lines`, 210 `get-bpp-changes`, 300 `engine-model-sync`, and 500–555 `ew-*`.

**Other `services-bom` endpoints:**
- `GET /livePartsList?assembly=`
- `GET /featureGroupsList?feature=`
- `POST /getTransactions` (an HTML report)
- **`GET /validate-partslist?bppId=`**: runs the PCM-vs-TC comparison on demand

---

## Step 4. Inside Teamcenter: `processPcmRequest` and apply-markup

🧒 **Simple example:** before redoing a job, the office checks its logbook: "did we already finish job #9f1c successfully?" If yes, it **doesn't do it again**. It just re-sends the old answer. That way a lost reply never causes a double change.

🛠️ **Tech example:** the BOM9 SOA operation in C++ is **idempotent for apply-markup (opCode 30)**, keyed by `transactionId`.
- ✅ For apply-markup, `services-bom` sets the SOA `transactionId` to the **request id** (`ApplyMarkupOperation.java:42`: `serviceRequest.transactionId = request.getId()`). Because the consumer splits per assembly, that's **`<eventId>#<partRef>`**, **not** the per-line `transactionId` inside the markup.
- So a redelivered or re-processed event hits the same stored `BOM9ChangeTransaction` for that assembly.
- If that earlier attempt failed, a retry **re-runs the stored request** (`bom1811impl.cxx:99–123`).

📄 **Code** (`bom9-bmide` `bmide/src/server/BOM9SoaPcmServices/bom1811impl.cxx:51–123`, trimmed):
```cpp
BomImpl::ServiceResponse BomImpl::processPcmRequest(const ServiceRequest& request) {
    string transactionId = request.transactionId;
    int opCode = request.operationCode;  string objectContext = request.objectContext;  string opData = request.data;
    bool isExistingTransaction = false, hasExistingSuccessResponse = false;

    if (opCode == 30) {                                   // apply-markup: look for an earlier attempt
        transaction = Transaction::find(transactionId);
        isExistingTransaction = transaction.get() != NULL;
        if (!isExistingTransaction) {
            if (opData.empty()) THROW("Unable to retry this transaction as there is no transaction found …");
        } else {
            tcResponse = transaction->getResponse();
            hasExistingSuccessResponse = tcResponse.get() != NULL && tcResponse->getReturnCode() == 0;
        }
    }
    if (!isExistingTransaction) {                         // new: build request, create BOM9ChangeTransaction
        bom9::ServiceRequestPtr bomRequest = bom9::ServiceRequest::create(opCode, opName);
        bomRequest->setData(requestTree, isJson);  bomRequest->setObjectContext(objectContext);   // bppId
        transaction = bom9::Transaction::create(transactionId, bomRequest);
    }
    /* Don't re-process if a previous successful response exists
       ("previous iteration has failed to send feedback to PCM due to service down") */
    if (!hasExistingSuccessResponse) {
        ServicesManager::processTransaction(transaction);  // → routes by opCode to processMarkup / finalizeMarkup / …
        tcResponse = transaction->getResponse();
    }
    response.returnCode = tcResponse->getReturnCode();  response.returnMessage = tcResponse->getReturnMessage(); …
}
```

**What apply-markup does** (`bom9-modules` `ServicesManager::executeProcessMarkup`, `ServicesManager.cxx:978–1075`):
1. **Find the ECN by BPP id.** With an ACID, find the ACID's ECN revision, then its parent.
2. Detach old markup datasets, then **save the incoming markup as a dataset** on the ECN revision.
3. Find or create the `<bppId>-TRADESTUDY` module and relate it to the ECN.
4. **Add the impacted assemblies** (from `partRef`), find the engines each one is used in, add the trade-study module to those **digital engines**, and add the engines to the ECN's references.
5. If the markup state is empty, set it to **Open**.
6. `changeManager->applyPcmMarkup()` applies the line changes.

📄 **Code** (trimmed):
```cpp
string acidId = markupData->getACID();
if (!acidId.empty()) { ChangeNoticeRevisionPtr acidEcnRev = ChangeNoticeRevision::findByBpp(acidId);
                       ecnRev = acidEcnRev->getParent(); changeManager = MAKE_SHARED<ChangeManager>(ecnRev, acidEcnRev); }
else                 { ecnRev = ChangeNoticeRevision::findByBpp(bppId); changeManager = MAKE_SHARED<ChangeManager>(ecnRev); }
if (markupData->getSource().compare("TC") == 0) changeManager->isClosedSite = true;   // closed-site markups come from TC
ecnRev->detachAllMarkupDatasets();
markupDataset = ecnRev->saveMarkupData(markupData);                                    // Step 2
… tradeStudyModuleRev = ecnRev->createTradeStudyModule();                               // Step 3  (<bppId>-TRADESTUDY)
vector<bom9::PartRevisionPtr> newAddedAssys = changeManager->addImpactedAssemblies(partIds);   // Step 4
… ChangeManager::addModuleToDigitalEngine(tradeStudyModuleRev, uniqueEngineRevs);      // (with access bypass on/off)
if (ecnRev->getMarkupState().empty()) ecnRev->setMarkupState(CommonUtils::MARKUP_STATE_OPEN());   // Step 5
changeManager->applyPcmMarkup();                                                        // Step 6
```

**How a single CHANGE line is applied** ✅ (`bom9_change/ModifyLineChangeCommand.cxx:95–126`):

🧒 The library never rubs out a row. It writes a **new row** marked "valid from change #4521" and marks the **old row** "valid until change #4521". Both stay in the book, and the change number decides which one you see.

🛠️ The BOM uses **variant conditions** as change switches:
```cpp
// Create a new Line copying from the existing line
… new EBomLine( … );                                        isNewLineCreated = true;
ecn->addConfigurationForChange(outputLine, true);           // new "to" line:  CID1=true
ecn->addConfigurationForChange(fromLine,  false);           // old "from" line: CID1=false
if (acidEcn) { acidEcn->addConfigurationForChange(outputLine, true, true);  outputLine->setAcidOccurrenceType(); }  // ACID1=true
```
This explains three things you'll see later:
- **tcId always changes** on a CHANGE, because it's a new occurrence.
- **SIN stays the same**, because it's copied over.
- The comparator message *"From Line is not marked with BPP variant Condition (BPP=false)"* means the old line is missing its `…=false` switch.

---

## Step 5. Finalize-markup: the workflow, and Teamcenter publishes its event

🧒 **Simple example:** "finalize" is the teacher's checklist. "Has every affected assembly been **checked**?" If any isn't, the answer is **Fail**, listing which ones. When the checklist finishes, the office posts a letter back to the mailbox.

🛠️ **Tech example:** `ServicesManager::finalizeMarkup` only **starts a workflow** and replies at once. The workflow's handlers do the real check, then publish the outbound Kafka event.

📄 **Code** (`ServicesManager.cxx:1164–1195`, trimmed):
```cpp
ServiceResponsePtr ServicesManager::finalizeMarkup(ServiceRequestPtr request) {
    string bppId = request->getObjectContext();
    string templatePrefName = "BOM9_PCM_CheckECNTemplate";            // workflow template name lives in a TC preference
    ecnRevision = ChangeNoticeRevision::findByBpp(bppId);             // Step 1: find ECN by BPP
    triggerWorkflowOnBPP(ecnRevision, templatePrefName, description); // Step 2: start the "check BPP" workflow
    … processTree.put("status", returnCode != 0 ? "Fail" : "Success"); // immediate reply
}
```

📄 **Code**: the check (`ServicesManager.cxx:1233–1262`, trimmed):
```cpp
pt::ptree ServicesManager::computeFeedbackForFinalizeMarkup(ChangeNoticeRevisionPtr ecnRevision) {
    string markupState = ecnRevision->getMarkupState();
    if (markupState == "Partial" || markupState == "Open") {
        auto unchecked = ecnRevision->getImpactedAssembliesByState("Checked", false);   // not yet promoted to Checked
        if (!unchecked.empty()) { processStatus = "Fail";
            for (…) feedbacks.push_back(assyId + " [" + unchecked[i]->getFinalizeMarkupFeedback(bppId) + "]"); }
    } else if (markupState == "Checked") processStatus = "Success";
    processTree.put("content", join(feedbacks, "; ")); processTree.put("status", processStatus);
}
```

📄 **Code**: Teamcenter posts its event to the Kafka Proxy (`ServicesManager::createKafkaEventForPayLoad`, `ServicesManager.cxx:207–231`):
```cpp
// Set the ID as unique value in this format "<Time in currentMills>#<User ID>#<bppId>". For Ex: <epochMillis>#<tcUser>#<bppId>   (example value redacted)
string sId = time + "#" + currentUserId + "#" + key;
boost::replace_all(value, "{ID}", sId);       boost::replace_all(value, "{EVENT_TYPE}", eventTypeValue);
boost::replace_all(value, "{SOURCE}", mArgumentsMap["source"]);   boost::replace_all(value, "{DATA}", data);
KafkaResponseData *response = kafkaManagr->postMessageToTopic(topic, message, clientID, clientSecret, true);
if (response == NULL)                       errMsg = "Failed to push message to Kafka Proxy";
else if (response->getResponseCode() != 201) errMsg = response->getResponseMessage();   // 201 Created = accepted
```
- Topic: from Teamcenter preference `BOM9_ChangeKafkaTopic`.
- Other outbound events (`preparePayload`): `update-ppf` ("push the DE Save PPF Update Event to PCM") and `create-group-same-as`.
- **In Kibana this shows up as** `eventType: "finalize-markup"`, `source: "Teamcenter"`, with a small `process.status`.
- ✅ **Only a *successful* finalize triggers validation.**
  - The consumer's `isValidTransaction` checks `isEventSuccess(data)` for finalize-markup on the processed topic (`CommonOperations.java:189–211`).
  - A `Fail` (e.g. unchecked assemblies) is not validated.
  - The feedback status can also be **empty**: Open/Partial with nothing unchecked, or a state of Final.
- **Markup states** live on the ECN revision as `tcm9_bppMarkupState`.

---

## Step 6. Validate-partslist: comparing PCM's version with Teamcenter's

🧒 **Simple example:** after finalizing, the clerk lays **two copies of the parts list side by side**: the draft notebook's (PCM) and the library's (Teamcenter). For every row they check the row exists on both, and that part, sheet, zone, quantity and so on are identical. Every difference becomes a note like **"partRef [BOLT-B->BOLT-C]"**: "the notebook says BOLT-B, the library says BOLT-C".

🛠️ **Tech example:** `services-bom` → `ValidatePartslistOperation` → `PlmGateway.validateBppChanges` → `BPPChangesComparator` (plm-gateway).

📄 **Code** (`services-bom` `soa/operations/ValidatePartslistOperation.java:32–101`, trimmed):
```java
public EventServiceResponse validatePartList(EventServiceRequest request, BomService bomSvc, boolean bypass) {
    String bppId = commonOp.getBomData(request).getBppRef();
    if (bypass) return commonOp.constructSuccessValidatePartListResponse(bppId, "validate-partslist", bomData); // support override
    return validatePartsListChanges(bppId, request.getId(), bomSvc);
}

public String getPartsListFromTC(String transactionId, BomService bomSvc, String bppId) {
    ServiceRequest serviceRequest = new ServiceRequest();
    serviceRequest.operationName = ServiceConstants.VALIDATE_PARTSLIST;
    serviceRequest.operationCode = 200;                       // TC: lines impacted by this BPP
    serviceRequest.transactionId = transactionId;
    serviceRequest.objectContext = bppId;
    ServiceResponse r = bomSvc.processPcmRequest(serviceRequest);
    return (r != null && r.returnMessage.equals("Success") && r.data != null) ? r.data : "";
}

public EventServiceResponse validatePartsListChanges(String bppId, String transactionId, BomService bomSvc) {
    String pcmData = pcmService.getMarkups(bppId);                          // Step 1: PCM's version (REST, OAuth)
    String tcData  = getPartsListFromTC(transactionId, bomSvc, bppId);      // Step 2: TC's version (opCode 200)
    if (pcmData.isEmpty() || tcData.isEmpty())
        throw new BomServiceException("Failed to proceed with DeltaReport since PCM data or Teamcenter Data is empty");
    String delta = PlmGateway.validateBppChanges(bppId, pcmData, tcData);   // Step 3: compare
    if (delta.isEmpty()) throw new PLMGatewayException("Failed to generate the delta report out of pcm and TC data");
    return commonOp.constructValidatePartslistResponse(bppId, pcmData, VALIDATE_PARTSLIST, delta);  // id = <ms>#<pcmUser>#<bppId>
}
```

**The comparator's rules** (`BPPChangesComparator.java`, `BomLine.compareBomLines` ~530):
- For every PCM line change in an assembly:
  - **not an ADD** (CHANGE or DELETE): the PCM *from* line's `tcId` must be among TC's impacted lines. Otherwise: *"From Line is not marked with BPP variant Condition (BPP=false) in TC."*
  - **not a DELETE**: the PCM *to* line's `tcId` must exist in TC (otherwise *"To Line is not found in TC."*). Then its **properties are compared**.
  - "Ping-pong" lines are compared the same way.
- **Properties compared** (`PlmGateway.properties` → `BomLinePropsToTrack`): `sin, partRef, sheet, zone, count, usage, intendedStatus, ppf`.
  - Case is ignored.
  - Sheet and zone lists are **sorted** first, so order doesn't matter.
  - ✅ **`ppf` is skipped only when the assembly's `deControl` is set and doesn't contain "DECC"** (`BPPChangesComparator.java:137`). If `deControl` is null, ppf **is** compared.
- **Meaning of `[X->Y]`:** X = the value on **PCM's *to* line** (what the markup says). Y = the value on **TC's line with the same `tcId`** (what Teamcenter has).

📄 **Code**: how the line message is built (`BPPChangesComparator.java:500–510`):
```java
private String preparePropChangesMsg(List<PropertyChange> propChanges) {
    StringBuilder sb = new StringBuilder();
    sb.append("There are mismatches in the following properties: ");
    for (PropertyChange propChange : propChanges) {
        sb.append(propChange.getName()).append(" [");
        sb.append(propChange.getFrom()).append("->");          // PCM value
        sb.append(propChange.getTo()).append("]");             // TC value
    }
    return sb.toString();
}
```

**The message catalogue** (memorise the levels):

| Level | Message (prefix) | Meaning |
|---|---|---|
| Line | `From Line is not marked with BPP variant Condition (BPP=false) in TC.` | The line PCM wants to change or remove isn't tagged in TC as part of this BPP |
| Line | `To Line is not found in TC.` / `PingPong Line is not found in TC.` | The resulting line doesn't exist in TC's impacted lines |
| Line | `There are mismatches in the following properties: <prop> [PCM->TC]` | Same line (by tcId), different value: **PCM and TC are out of sync** |
| Assembly | `Mismatches in BomLine/its property values are found in one or more Markups from Assembly [X]` | At least one failing line in assembly X |
| Assembly | `Markup is found in TC, but not in PCM for Assembly [X]` | TC has markup lines that PCM doesn't know about |
| Assembly | `The following Impacted Assemblies are missing in TC […]` / `…not in PCM but found in TC […]` | The impacted-assembly lists disagree |
| BPP | `List of Assemblies for which BomLines/Markup Attribute mismatches are found : […]` and siblings | Roll-up: the top-level `process.content` in Kibana |

⚠️ **A real bug worth mentioning** (`BPPChangesComparator.java:546–555`):
```java
if (!missingTcLineChangesAssys.isEmpty()) {
    bppStringErrorBuilder.append("List of Assemblies for which one or more markups are missing in TC : [")
        .append(String.join(",", lineChangePropMisMatchAssys))   // ← BUG: should be missingTcLineChangesAssys
        .append("]. ");
}
```
The "missing in TC" summary prints the **property-mismatch** list instead, so the roll-up can name the wrong assemblies (or `[]`).

**Other weaknesses:**
- The wording is backwards: that list is filled when **TC has lines PCM doesn't**.
- `compareBomLines` isn't null-safe: a missing PCM value throws a NullPointerException.
- Sorting sheet and zone **separately** loses which sheet goes with which zone.

⚠️ **Don't confuse it with `PcmMarkupDataValidator`.** That's a different gateway class used when converting the markup. It flags an empty `tcId` on a from-line, relabels alternates as `CLAIM`, and sets `ppf = PPF_PENDING` when the part changed. The hackathon UI showed a snippet from **this** class, but the mismatch text comes from `BPPChangesComparator`.

---

## Step 7. The reply goes to PCM and lands in Kibana

🧒 **Simple example:** the mail carrier posts the comparison result back. The engineer staples it into the diary (Kibana): first the small "finalize done" note from the library, then the big list of differences.

🛠️ **Tech example:** the consumer publishes the `EventServiceResponse` through the Kafka Proxy to `events.plm.bpp.ebom.changes.processed`; PCM consumes it and logs it to Kibana. A **sanitised and shortened** example in the shape of the real log, with invented ids:
```text
Event Data: {"id":"1700000000000#<user>#1234567","schemaVersion":"1.0","eventType":"finalize-markup","source":"Teamcenter",
             "time":"1700000000000","dataContentType":"application/json",
             "data":"{ \"bppRef\": \"1234567\", \"source\": \"PCM\", \"type\": \"ECN\", \"process\": {\"content\":\"\",\"status\":\"Success\"} }"}

Event Response: {
  "bppRef": "1234567", "source": "PCM", "type": "validate-partslist", "acid": "null",
  "process": { "status": "Fail",
               "content": "List of Assemblies for which BomLines/Markup Attribute mismatches are found : [ASSY-100,ASSY-200]. " },
  "lineChangeList": [
    { "partRef": "ASSY-100", "deImpact": "…",
      "process": { "status": "Fail", "content": "Mismatches in BomLine/its property values are found in one or more Markups from Assembly [ASSY-100]" },
      "lineChange": [
        { "actionType": "CHANGE", "transactionId": "9f1c…", "sinRef": "S0042", "user": "<user>", "timestamp": "…", "active": "true",
          "intendedStatus": "EBOM",
          "process": { "status": "Fail", "content": "There are mismatches in the following properties: partRef [BOLT-B->BOLT-C]" },
          "from": { "partNumber": "BOLT-A", "tcId": "<occ-uid-1>", "sin": "S0042", "quantity": "4", "zone": "B3", "sheet": "2", "ppf": "…", "nomenMini": "BOLT", "status": "EBOM" },
          "to":   { "partNumber": "BOLT-B", "tcId": "<occ-uid-2>", "sin": "S0042", "quantity": "4", "zone": "B3", "sheet": "2", "ppf": "…", "nomenMini": "BOLT", "status": "EBOM" } }
      ] }
  ] }
```
**How to read it (the 3-level "Fail" model):**
1. **BPP level:** top `process.content` lists the failing assemblies.
2. **Assembly level:** each `lineChangeList[]` entry with status `Fail`.
3. **Line level:** each `lineChange[]` entry with status `Fail`, and the exact mismatch.

The real sample had 85 assemblies (16 Fail), 1,028 line changes (635 CHANGE, 373 ADD, 20 DELETE), and 27 failing lines, **all `partRef` mismatches**, with the same 3 part pairs recurring across 16, 10 and 1 assemblies.

**What the PCM user sees** when validation fails (a constant in the consumer):
> *"Data between PCM and TC has sync issues. Support Team is looking into it. An email will be sent when the data has been corrected. Please do not raise a ticket unless it is urgent or has been longer than 24 hours."*

---

## Step 8. When things go wrong: failure handling and support tools

🧒 **Simple example:**
- If the library is **closed** (Teamcenter down), the mail carrier waits at the door and knocks again after 20, 40 and 80 seconds. If it's still closed, they write "**failed**" in the notebook and move on. The letter then waits in the "failed" pile until someone re-delivers it by hand.
- If the library says "**this letter is wrong**" (a business error), the carrier writes that down, tells people, and moves on, so one bad letter doesn't block the whole mailbox.

🛠️ **Tech example** (`KafkaBomConsumer.processTransaction`; the retry is in `ConsumerOperations.java:326–330` → `CommonOperations.doProcessNeedsRetry`):
```java
// inside the call to services-bom: in-thread exponential back-off on TC login / connection errors
} catch (ResourceAccessException | TeamcenterLoginException ex) {
    retryCounter++;
    if (!commonOpr.doProcessNeedsRetry(retryCounter)) throw …;   // sleeps 2^n × 10 s → 20 s, 40 s, 80 s; gives up after 3
}

// processTransaction
try {
    response = consumeBomMessage(transReqInfo);          // → services-bom (with the retries above)
    isTransactionCommitable = true;
} catch (TeamcenterLoginException | ResourceAccessConnectException tcex) {
    isTransactionCommitable = false;                      // TC/network still down after retries → don't advance now
    consumerSvc.notify(transReqInfo, transResInfo);       // FAILURE row + e-mail
} catch (BomServiceException bsex) {
    isTransactionCommitable = true;                       // business failure → record it, advance, don't block the partition
    consumerSvc.notify(transReqInfo, transResInfo);
}
logAndPublishTransaction(…);  commit(isTransactionCommitable, transReqInfo, transResInfo);
```
⚠️ **The subtle part** (verified):
- "Not committed" does **not** mean "retried until Teamcenter is back". On the next poll the same message is read again, but `isAlreadyProcessed` (`CommonOperations.java:380–392`) finds the existing `EVENT_CONSUMER_TRANSACTION` row **whatever its status**. So the message is treated as a duplicate and committed.
- In effect the event is **parked as FAILURE**, and recovery needs the retry scheduler (switched off) or a manual `POST /admin/process`.
- Also, only error code **60000** from `services-bom` counts as a "login" error. A connection-pool outage, a 401 after a password rotation, or a read timeout can be treated as a **business** failure, or escape the catch blocks.

| Tool | How | When |
|---|---|---|
| **Automatic retry** | (1) **In-thread back-off** of 20/40/80 s on Teamcenter login and connection errors. (2) `BomConsumerRetryScheduler`, every 60 s, for event types with `retry-required: true` (all `false` in today's config) | transient failures |
| **Manual re-process** | `POST /api/app/tc/v1/bom/admin/process?partition=&offset=&eventId=` (async; result by e-mail) | after support fixes the data |
| **Bypass validation** | `PUT /api/app/tc/v1/bom/admin/bypass-validate-partslist?partition=&offset=&eventId=`. Only for finalize-markup on the processed topic, or ecn-approved; marks the transaction `BYPASS`, so re-processing returns **Success without comparing** | known, accepted mismatch |
| **Pause / resume** | `GET` / `POST /api/app/tc/v1/bom/admin/status/{true\|false}` | maintenance |
| **Monitor report** | `POST /api/app/tc/v1/bom/admin/transactions/monitor-report` (by BPP id or failures, time range, event type) | daily monitoring ("PCM–TC Monitor", merged Nov 2026) |
| **E-mail / ticket** | Thymeleaf HTML mails to the PCM user, support and owners; a ticket service per event type (`ticket-required`, `false` in the config shown) | every outcome |

---

## 2.9 Worked example, end to end

🧒 **Story:** an engineer wants assembly **ASSY-100** to use **BOLT-B** instead of **BOLT-A** on line **S0042**, under change slip **1234567**.

| # | What happens | Tech detail |
|---|---|---|
| 1 | The engineer saves the markup in PCM; PCM posts `apply-markup` | topic `events.plm.bpp.ebom.changes`, partition chosen by Kafka; envelope id `…#jdoe#1234567` |
| 2 | Consumer pod for that partition reads it within ~1 s | Kafka Proxy GET; eventId not in `EVENT_CONSUMER_TRANSACTION` → process; `IN_PROCESS` rows written; the event is split per assembly → request id `<eventId>#ASSY-100` |
| 3 | `services-bom` gets a session and calls Teamcenter | pool reserve → SOA login → `processPcmRequest(opCode 30, objectContext "1234567", transactionId "<eventId>#ASSY-100")` |
| 4 | Teamcenter applies the markup | new `BOM9ChangeTransaction`; ECN (`TCM9ECNRevision`) found by `tcm9_bppNumber`; markup dataset saved; ASSY-100 added as impacted; state Open; `applyPcmMarkup()` creates a **new** S0042 line with BOLT-B (`CID=true`) and switches the old BOLT-A line off (`CID=false`) |
| 5 | Reply flows back to PCM | consumer publishes the apply-markup acknowledgement; commits the offset; e-mail |
| 6 | Later the engineer clicks finalize; PCM posts `finalize-markup` | same path → opCode 40 → workflow `BOM9_PCM_CheckECNTemplate` starts |
| 7 | Workflow checks all impacted assemblies are **Checked**, then posts TC's `finalize-markup` | `computeFeedbackForFinalizeMarkup`; Kafka Proxy POST → 201; topic `…ebom.changes.processed`; `source: Teamcenter`. **Only a Success here triggers step 8** |
| 8 | The processed-topic consumer sees it → `services-bom` **validate-partslist** | PCM REST (PCM's lines) + opCode 200 (TC's lines) → `validateBppChanges` |
| 9a | **Happy path:** TC line S0042 has BOLT-B | Line Success → BPP Success → PCM shows success |
| 9b | **Unhappy path:** someone changed TC's line to BOLT-C meanwhile | Line Fail `partRef [BOLT-B->BOLT-C]` → assembly Fail → BPP Fail → user gets the "sync issues" message; support gets mail |
| 10 | Support investigates (today: hours, by hand) | read Kibana → check TC → read the syslog → read code. **This is what the hackathon agent tries to speed up (Part 4)** |
| 11 | Support fixes the data, then re-processes or bypasses | `POST /admin/process` or `PUT /admin/bypass-validate-partslist` |

---

## 2.10 Where the data lives in Teamcenter's Oracle database

🧒 **Simple example:** the library stores one book across several filing cabinets. Each cabinet holds some facts, and they're all tied together by the same **barcode (PUID)**. Lists, like "all the zones on this line", are kept on separate index cards numbered 0, 1, 2…

🛠️ **Tech rules** (measured on the hackathon's `Schema.xml` and `complete_schema_all.json`):

| Rule | Example | How well it holds ✅ |
|---|---|---|
| Type → table: `P` + UPPER(**`PIMANTYPE.type_class`**) | `BOM9ChangeAction` → `PBOM9CHANGEACTION` | 88.5% of stored types (2,002/2,261). The rest share a storage class (Form, Dataset, relation) or are runtime-only |
| Attribute → column `P<ATTR>` | `bom9Sin` → `PBOM9SIN` | 57.9% of attributes |
| Reference → `R<ATTR>U` (target PUID) + `R<ATTR>C` (class) | `bom9FromLine` → `RBOM9FROMLINEU` | 9.2%. **No DB foreign keys**; joins are by convention |
| List → VLA child table `(PUID, PSEQ, PVAL_0)` | `bom9Zone` → `PBOM9ZONE` | 8.9%. Join on **both** PUID and PSEQ |
| Runtime / derived properties | `release_statuses`, all `bl_*` BOM-line properties | no column at all (16.6%) |

**Field → table map for the PCM event:**

| Event field | Lives in |
|---|---|
| `partNumber` | `PITEM.PITEM_ID` |
| `partRef` (assembly) | the parent item's `PITEM.PITEM_ID` → `PPSBOMVIEW` → `PPSBOMVIEWREVISION` → `PPSOCCURRENCE` |
| `tcId` | `PPSOCCURRENCE.PUID` (the occurrence), `PBOM9BOMLINEEXTENSION.PBOM9PSOCCURRENCEUID` |
| `sin` | Occurrence name (`bl_occurrence_name`) on EBOM lines; `PBOM9CHANGEACTION.PBOM9SIN` |
| `zone` / `sheet` / `quantity` | `PBOM9PSMULTISHEETZONE` → `PBOM9ZONE` / `PBOM9SHEET` / `PBOM9QUANTITY` (text, so `ALT` fits; `PPSOCCURRENCE.PQTY_VALUE` is NUMBER and can't hold it) |
| `ppf`, `status` | BOM-line notes (`BOM9EC_PPF`, `BOM9EC_Status`), not columns |
| `nomenMini`, `bppRef` | `PGEA9ENGPARTREVISION.PGEA9NOMENCLATUREMINI`, `.PBOM9REVISIONBPP` |
| `transactionId` | `PBOM9CHANGETRANSACTION.PBOM9TRANSACTIONID` |

**Tracing one failing line in SQL:**
```
partRef ─► PITEM (PITEM_ID) ─► PPSBOMVIEW ─► PPSBOMVIEWREVISION ─► PPSOCCURRENCE (PUID = tcId)
                                                                     ├─► occurrence notes (SIN, PPF, status)
                                                                     └─► PBOM9PSMULTISHEETZONE (RBOM9PSOCCURRENCEU)
                                                                           └─► PBOM9ZONE / PBOM9SHEET / PBOM9QUANTITY (PUID, PSEQ)
```

**Traps:**
- `PCM0*` columns are **`P` + `Cm0`** (Siemens Change Management), **not** the PCM system.
- Match from/to lines on **SIN**, not tcId.
- In **precise** BOMs the child points to a revision, so resolve names through `PWORKSPACEOBJECT` on both paths.
- The hackathon's dev database is **Teamcenter 2312**, **without the PCM9 template**, and its BOM9 change tables are **empty**, so these mappings are proven at schema level only.

---

# Part 3. Your contribution: the Spring Boot 3 migration of `services-bom-consumer`

## 3.1 The facts (verified in git, `develop`)

🧒 **Simple example:** the mail carrier's van was getting too old for the new road rules. You **moved the whole delivery service onto a new van (Spring Boot 3)**. Same routes, same letters, but every part that didn't fit the new van had to be swapped: new locks (security), new labels on the parts (`javax` → `jakarta`), new paperwork (config syntax). You also registered it for a new depot (the Teamcenter 2406 / govglobal environment).

- **Repo:** `ge-aero/teamcenter_services-bom-consumer`. **Author:** AEROAD\270003853 (you).
- **Commits:** 8 commits plus 1 merge, 7 Jan → 5 Feb 2026, branch `feature/2406`.
- **Merged** into `develop` by a teammate through **PR #229** (`47f8a57`, 17 Feb 2026). The PR contains your 8 commits plus two small teammate fixes on the same branch: `56eba0a` (indentation) and `9af3c49` (a Sonar style fix).
  - PR #236, the same day, carried only a teammate's k8s commit (`d0fc9a8`). **It isn't yours.**
- **Released in v2.0.0** (tag 19 May 2026), **a team release**. You set the version 1.7.0 → 2.0.0 in `7ec4561`. The release also includes teammates' work, notably the **Spring Cloud Sleuth → Micrometer Tracing** move (`0f2d82c`, 27 Feb), k8s and datasource config. Every later release (v2.1.0–v2.3.0) contains your commits.

| Commit | Date | What it changed |
|---|---|---|
| `7ec4561` "Initial commit" | 07 Jan | **The core migration:**<br>• parent POM `plm-starter-parent` **2.1.2 → 3.0.0** (brings Spring Boot 3);<br>• `javax.persistence` → **`jakarta.persistence`** (3 JPA entities) and `javax.mail` → `jakarta.mail`;<br>• `thymeleaf-spring5` → `thymeleaf-spring6`;<br>• Tomcat `Base64` → `java.util.Base64` (4 auth-header beans);<br>• `WebSecurityConfigurerAdapter` → **`SecurityFilterChain` bean**;<br>• pinned `ojdbc8` 19.3.0.0 and `git-commit-id-plugin` 4.9.10;<br>• version 1.7.0 → 2.0.0 |
| `9062721` | 07 Jan | `spring.profiles: local` → `spring.config.activate.on-profile: local` |
| `d2dbe70` | 13 Jan | Jenkins agent `docker-node` → **`rhel8`**; JaCoCo **0.8.6 → 0.8.14**; versions-maven-plugin 2.15 → 2.20.1. ⚠️ It also switched the parent to **`3.0.0-SNAPSHOT`** and the CI library to **`tc-cicd-shared-library-develop`**. Teammates later reverted both to stable (`91953fa` 20 Feb, `9ba431d` 31 Mar) |
| `77129ce` | 14 Jan | Jenkins Docker build with `test: true` |
| `c453c61` | 16 Jan | **Sonar fixes:** removed an unused import; simplified the `AuthenticationManager`; **fixed your own wrong matcher path** `/api/data/tc/v1/**` → `/api/app/tc/v1/bom/**` |
| `19a1f2b` | 22 Jan | Removed the deprecated `spring.profiles:` key from **20+ profile documents** (topics, partitions, corp/aero, dev/qa/prod) |
| `8804217` | 27 Jan | **Disabled CSRF** |
| `3f16a17` "new profile for 2406" | 04 Feb | Dev deployments moved from `corp, corp-dev` to **`aero, aero-dev-govglobal`** with landing zone **`govglobal`**; new `aero-dev-govglobal` profile; ingress domain in the 5 dev K8s values files; Actuator `enabled: true` → **`access: UNRESTRICTED`** |
| `7e3e5f7` | 05 Feb | Merged develop into `feature/2406` |

## 3.2 Before → after, with the reason for each

### a) Spring Security 6: `WebSecurityConfigurerAdapter` is gone
🧒 The old lock was discontinued, so you fitted the new model. It does the same job, but you describe the rules as a list ("these doors are open, these need an admin key") instead of overriding methods.

📄 **Before** (Spring Boot 2, removed in `7ec4561`):
```java
public class ServiceSecurityConfig extends WebSecurityConfigurerAdapter {
    @Override protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(userDetailsService()).passwordEncoder(passwordEncoder());
    }
    @Override protected void configure(HttpSecurity http) throws Exception {
        http.httpBasic().and().authorizeRequests().antMatchers("/api/app/tc/v1/bom/**")
            .hasAnyRole("ADMIN").and().csrf().disable();
    }
}
```
📄 **After** (current `develop`, `configs/ServiceSecurityConfig.java`):
```java
@Configuration
@EnableWebSecurity
public class ServiceSecurityConfig {
    @Bean public UserDetailsService userDetailsService() { return new UserDetailsServiceConfig(); }
    @Bean public BCryptPasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }

    @Bean
    public AuthenticationManager authenticationManager(HttpSecurity http) throws Exception {
        AuthenticationManagerBuilder b = http.getSharedObject(AuthenticationManagerBuilder.class);
        b.userDetailsService(userDetailsService()).passwordEncoder(passwordEncoder());
        return b.build();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/actuator/**").permitAll()                  // health/metrics for the platform
                .requestMatchers("/api/app/tc/v1/bom/**").hasAnyRole("ADMIN") // the admin API
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())                             // HTTP Basic auth
            .csrf(csrf -> csrf.disable());                                    // stateless API, no session cookies
        return http.build();
    }
}
```
**Line by line:**
- `@EnableWebSecurity` switches Spring Security on.
- `SecurityFilterChain` is the ordered list of URL rules.
- `authorizeHttpRequests` / `requestMatchers` are the Security 6 names for `authorizeRequests` / `antMatchers`.
- The first matching rule wins: Actuator is open, the admin API needs role ADMIN, and everything else needs a login.
- `httpBasic` means callers send `Authorization: Basic base64(user:pass)`. Users come from config (`UserDetailsServiceConfig`), with BCrypt-hashed passwords.

Note that `anyRequest().authenticated()` is **stricter than the Boot 2 config**. The old one only protected the admin paths and left everything else unrestricted.

### b) Jakarta EE: `javax.*` → `jakarta.*`
🧒 The parts' brand name changed. Same parts, new labels, and the new van only accepts the new labels.
```java
// before                               // after (BomDataEntity, ConsumerEntity, ConsumerTransactionEntity)
import javax.persistence.Entity;         import jakarta.persistence.Entity;
import javax.persistence.Table;          import jakarta.persistence.Table;
import javax.mail.internet.MimeMessage;  import jakarta.mail.internet.MimeMessage;   // BomEmailService
```
**Why:** Spring Boot 3 is built on **Jakarta EE 9+**, where every `javax.*` enterprise package was renamed `jakarta.*`. Hibernate 6 only knows the `jakarta.persistence` annotations, so without this nothing compiles.

### c) `java.util.Base64` instead of Tomcat's internal class
```java
// before
byte[] encodedAuth = org.apache.tomcat.util.codec.binary.Base64.encodeBase64(auth.getBytes(StandardCharsets.ISO_8859_1));
String authHeader = BASIC_AUTHENTICATION + new String(encodedAuth);
// after
String encodedAuth = java.util.Base64.getEncoder().encodeToString(auth.getBytes(StandardCharsets.ISO_8859_1));
String authHeader = BASIC_AUTHENTICATION + encodedAuth;
```
**Why:** that was an **internal Tomcat helper**, and it changes with the embedded Tomcat 10 in Boot 3. `java.util.Base64` is the JDK standard. It builds the Basic-auth headers for the Kafka Proxy, `services-bom`, the change service and the ticket service.

### d) Profile syntax in YAML
```yaml
# before (removed in Boot 3 → app fails to start)        # after
---                                                       ---
spring:                                                   spring:
  profiles: partition-zero                                  config:
                                                              activate:
                                                                on-profile: partition-zero
```
**Why:** `spring.profiles` inside a profile document was deprecated in Boot 2.4 and **rejected in Boot 3**. Startup fails with "Property 'spring.profiles' … is invalid". This service **is configured almost entirely by profiles**: topic × partition × site × environment, 20+ documents. Every one had to change.

### e) Actuator access model
```yaml
management:
  endpoint:
    shutdown:
      access : UNRESTRICTED     # was: enabled: true   (Spring Boot 3.4+ syntax)
    logfile:
      access : UNRESTRICTED     # was: enabled: true
```
❓ The `access` key only exists from Spring Boot **3.4**. Check which Boot version the parent POM resolves to (`mvn help:effective-pom`) before claiming either way. On an older Boot the key is ignored, and shutdown stays off by default.

### f) Build and CI
- **JaCoCo 0.8.6 → 0.8.14:** old JaCoCo can't instrument newer Java bytecode (Boot 3 needs Java 17+).
- **Jenkins agent `rhel8`:** the standard build node.
- **Docker build with `test: true`.**
- **Pinned versions** for `ojdbc8` and `git-commit-id-plugin`, because the new parent POM no longer manages them.

### g) CSRF: back to "disabled", the way Boot 2 had it
🧒 CSRF protection stops a **website you're logged into** from being tricked into sending a request on your behalf, using your cookie. This service has **no browser and no cookies**. Callers send a username and password with every request. So the protection doesn't apply.

**What actually happened** (✅ verified in git):
1. **Boot 2** config already had `.csrf().disable()`.
2. Your first Boot 3 version (`7ec4561`) replaced it with `csrf.ignoringRequestMatchers("/api/data/tc/v1/**")`, the **wrong path**. Spring Security 6 enables CSRF by default, so **CSRF was effectively back on for the real admin API**, and POST/PUT calls such as `/process`, `/status/{status}` and `/bypass-validate-partslist` would be rejected with **403**.
3. `c453c61` fixed the path to `/api/app/tc/v1/bom/**`.
4. `8804217` restored `csrf.disable()`.

The net result is the same behaviour as before the migration. **The trade-off:** every endpoint must still require authentication. Section 3.3 shows where that isn't true (Actuator).

### h) The Teamcenter 2406 / govglobal profile (`3f16a17`)
- Dev deployments now run with `aero, aero-dev-govglobal` profiles and `landingZone: govglobal` (instead of `corp, corp-dev`).
- A new `aero-dev-govglobal` profile block.
- Ingress domain added to the 5 dev K8s values files.
- In short: you **onboarded the consumer onto the new aero govglobal dev landing zone used for the Teamcenter 2406 environment**.

## 3.3 Risks and mistakes you must own

| Item | What happened | What to say |
|---|---|---|
| Wrong matcher path | Your first `SecurityFilterChain` gave the ADMIN rule to `/api/data/tc/v1/**`, which isn't this service's path. So the admin API fell through to `anyRequest().authenticated()`: any logged-in user could call it, not only ADMIN | "I caught it while fixing Sonar findings and corrected it to `/api/app/tc/v1/bom/**` in `c453c61`. Lesson: test authorisation rules with a negative test (a non-admin call must get 403)" |
| ⚠️ Actuator exposure | `/actuator/**` is `permitAll`, all endpoints are exposed (`include: "*"`), `shutdown` and `logfile` are `access: UNRESTRICTED`, and CSRF is off. **Mitigation in place:** dev/qa/prod move Actuator to a separate **management port 8081** ("keep actuator protected", for Spring Boot Admin). But that's network segmentation, not authentication. Anything that can reach 8081 (another pod, a `port-forward`) can **POST `/actuator/shutdown`**, read the log file, or pull a **heapdump**, which holds credentials in memory | "Mostly pre-existing: Actuator wasn't secured in Boot 2 either, and my change made it explicit. The fix: expose only `health,info,prometheus`; set `shutdown`/`heapdump` access to `NONE`; put `EndpointRequest.toAnyEndpoint()` behind an ADMIN/ACTUATOR role; add a NetworkPolicy for port 8081" |
| Tests skipped | `pom.xml` Surefire has `skipTests=true`; there's one test class. So the JaCoCo upgrade produces **no coverage number** | "We relied on deployment testing in dev. I'd re-enable tests and add a security test (unauthenticated → 401, non-admin → 403, admin POST without a CSRF token → 200) plus a profile-loading test" |
| SNAPSHOT parent / develop CI library | `d2dbe70` pointed the build at `3.0.0-SNAPSHOT` and the `-develop` Jenkins library. Teammates reverted both to stable versions | "A release build must not depend on SNAPSHOTs, because they change under you. I'd pin stable versions on any branch that's heading for release" |
| Tracing after the migration | Spring Cloud Sleuth doesn't support Boot 3. A teammate moved tracing to Micrometer (`0f2d82c`), and later fixed trace-id propagation through `RestTemplate` (`99faf26`, Sep 2026) | "Not my change, but a lesson: a migration checklist should include 'one trace across consumer → services-bom still works'. Build `RestTemplate` from Boot's `RestTemplateBuilder` so tracing is instrumented automatically" |

## 3.4 How to tell it

**Resume line (honest):**
> Implemented the core Spring Boot 2 → 3 migration of the PCM → Teamcenter BOM Kafka-consumer microservice (`services-bom-consumer`): Jakarta EE, Spring Security 6 `SecurityFilterChain`, Boot 3 profile and Actuator syntax. Also updated the Jenkins/JaCoCo/Sonar pipeline and added the Teamcenter 2406 govglobal deployment profiles. Merged via PR and shipped in the v2.0.0 team release.

**60-second story (STAR):**
- **S:** "Our PCM→Teamcenter consumer service was on Spring Boot 2, whose open-source support had ended, and it also had to move to the Teamcenter 2406 aero/govglobal landing zone."
- **T:** "I took the core platform migration of the consumer."
- **A:** "I moved the parent POM to the Boot 3 line, migrated `javax` to `jakarta` in the JPA entities and mail, rewrote the security config as a `SecurityFilterChain`, converted the profile documents to the new syntax, updated Actuator, JaCoCo and the Jenkins agent, fixed the Sonar findings, and added the govglobal dev profiles. I made one real mistake: my first security rules pointed at the wrong path. That turned CSRF back on for the admin API and dropped it to 'any authenticated user'. I fixed it a week later."
- **R:** "It merged in February through PR #229, and teammates added the Micrometer tracing and k8s pieces. It shipped in v2.0.0. Next I'd lock down Actuator and turn the tests back on."

**Don't say:** "I built the consumer", "I designed the Kafka integration", or "I wrote the retry logic". Those came from other people over 2019–2026. **Do** be able to *explain* them; that's Part 2.

---

# Part 4. The hackathon project: the PCM–TC Remediation Agent

> Built by **another GE engineer** for "AI SummerSlam 2026" (all 10 commits, 4 days, built with Claude Code). You studied it end to end. Talk about it as "a colleague's hackathon project I analysed in depth", never as yours. Part 6.1 has the wording.

## 4.1 The problem it attacks

🧒 **Simple example:** when the "compare" step (Part 2, Step 6) finds differences, a team of 4–5 people spends **about 20 hours in total** working out *why*. Is it bad data? A bug? A rule in the data model? Or did the letter get lost in the mail? The hackathon built a **detective robot** that reads the diary entry and gives a best guess, with evidence, in about a minute.

🛠️ **Tech example:**
- **TAGS statement** from slide 2:
  - **Trend:** for 2 years, PCM–Teamcenter incidents that block "CID issuance" took about 20 cumulative hours of L3 investigation each, with 4–5 people, 2–3 incidents a month.
  - **Standard:** ≤ 5 hours. **Gap:** 15 hours.
- **What an engineer does by hand:**
  1. read the Kibana event;
  2. check Teamcenter;
  3. grep the TC server syslog for the bppRef;
  4. read C++/Java code and the data model.
- **The agent automates 1, 2 and 4.** Step 3 (syslog) was never wired.
- **Claimed result:** 20 h → < 5 h (75%), 30 s – 2 min per diagnosis. ⚠️ **Not measured**: there's no evaluation set; it's a projection from demo runs.

**The 4 buckets it classifies into:**

| Bucket | 🧒 Meaning | Example signal |
|---|---|---|
| `data-model` | "The rules of the library don't allow this" | a property or relation the type doesn't permit |
| `code` | "The rules allow it, but a program rejected it, or has a bug" | a validator branch rejects the line |
| `data` | "Everyone followed the rules, but the two copies disagree" | **`partRef [A->B]` with the same parts recurring across many assemblies**: the classic PCM↔TC sync signature |
| `middleware` | "The letter never reached the library" | no per-line results, bppRef not in TC → check the Kafka consumer (topic, partition, offset, retry) |

## 4.2 Elevator pitch (as you'd describe someone else's project)

**30 seconds:**
> "A colleague's hackathon agent for PCM→Teamcenter failures. It takes the failing Kibana log, parses it deterministically, checks the culprit parts in the live Teamcenter Oracle database, and pulls related code and data-model context from a Neo4j Graph RAG store. Then one structured call to Claude Sonnet 4.5 on Bedrock classifies the root cause into one of four buckets, with 0–100 scores and evidence. It's advisory only, never writes anything, and shows its work in a trace panel."

**2 minutes, add:**
- The Neo4j store holds the whole Teamcenter data model as a graph, plus 4,616 embedded code chunks from 4 repos, cross-linked to the types they mention, plus a heuristic call graph.
- The schema extraction and validated SQL join patterns.
- A parser that survives corrupted logs.
- An "insufficient input" guardrail.
- Live progress over Server-Sent Events.

## 4.3 Architecture

🧒 **Simple example:** the robot has a **memory** (Neo4j: a map of the library's rules plus an index of every program), **eyes** (live database queries), and a **brain** (Claude). The brain only sees a short, fact-checked summary that the eyes and memory prepared.

🛠️ **Tech example:**
```
OFFLINE (build the knowledge base, Java 17 jar)                    ONLINE (per diagnosis, Python 3.12, FastAPI)
BMIDE extension XMLs ──► BmideIngestion ─┐                         Browser ──POST /analyze/stream {kibana, syslog}──►
Full TC schema XSD   ──► SchemaXsdIngestion ─► Neo4j               agent.diagnose_events()  (generator → SSE)
4 code repos ─► Cpp/JavaChunker ─► BedrockEmbedder (Titan V2)        1 parse     kibana_parser   (deterministic) ── guardrail: nothing parsed ⇒ no LLM
             └► CodeChunkIngestion ─► :CodeChunk + vector index      2 tc        tc_query        (live Oracle, read-only)
                  ├─ :REFERENCES_TYPE (code → type)                  3 syslog    SKIPPED (not wired)
                  └─ :CALLS heuristic call graph                     4 neo4j     neo4j_retriever (vector search + type context)
Teamcenter Oracle ─► extract_schema.py ─► complete_schema_all.json   5 classify  Claude Sonnet 4.5 (Bedrock Converse, structured output)
                       └─► tc-query Claude skill (validated SQL)      6 score     top-3 causes + culprits + trace → audit log
```

| Layer | Choice | Why |
|---|---|---|
| Knowledge store | **Neo4j** (graph + native vector index) | One store for the type graph **and** code vectors; cross-links are just edges |
| Embeddings | **Titan Text Embeddings V2**, 1024-d, normalised, cosine | Available on Bedrock; the same model at ingest and query time |
| Ingestion | **Java 17**, Neo4j driver 5.20, AWS SDK v2, Jackson, Maven Shade fat jar | The team's JDK |
| Agent | **Python 3.12**, LangChain + langchain-aws, Pydantic, FastAPI/uvicorn | LangChain's Python ecosystem; switched from Java on day 2 |
| LLM | **Claude Sonnet 4.5** via Bedrock `Converse`, temperature 0, max 1,500 tokens | Reasoning quality; repeatable output |
| Live data | `python-oracledb` (thin mode) against Oracle XE | Current part state, read-only |
| UI | Plain HTML/CSS/JS; SSE progress; trace panel | Fast to build; honest progress |

## 4.4 Layer 1: the Neo4j knowledge store (day 1)

### Data-model graph
- **`BmideIngestion`** reads `bom9-bmide/bmide/extensions/*.xml` and writes:
  - `:BusinessObjectType`, `:Property`, `:LOV`, `:Relation`, `:FormType`;
  - edges `INHERITS_FROM`, `HAS_PROPERTY`, `REFERENCES`, `RELATES_TO` (GRM, with cardinality on the edge), `CONSTRAINED_BY`, `REVISION_OF`, `HAS_FORM`.
- **Problem found:** the extensions hold only **custom** types, so `BOM9EngineModelRevision` had no path to `ItemRevision`.
- **Fix:** `SchemaXsdIngestion` parses the **full XSD export** (`Schema.xml`, Teamcenter **2312**, 3,668 types). Each `<xsd:complexType>` with `<xsd:extension base="plm:Parent">` becomes a type plus an `INHERITS_FROM` edge.
- **Everything uses `MERGE`** (create if missing), so a run is safe to repeat. That mattered when a run timed out on day 1.
- **Final graph:** 3,678 types (= 3,668 + **10 duplicate alias nodes** from un-normalised names such as `Item Master` vs `Item--Master`), 14,047 properties, 54 LOVs, 42 forms, 16 relations, 3,710 `INHERITS_FROM`.

### Code layer
🧒 Every function in GE's code is cut out like a page, given a **"meaning fingerprint"** (an embedding), and filed so you can later ask "which pages are about *this*?"

- **Repos embedded:** `tc-foundation` (1,148 chunks), `bom9-modules` (2,344), `bom9-bmide` (201), `plm-gateway` (923 Java) = **4,616 chunks**.
  - ⚠️ `services-bom` and `services-bom-consumer` were **not** included.
- **Chunking:** one chunk per function.
  - `CppChunker`: regex for `Class::method(`, then brace matching.
  - `JavaChunker`: regex for `public|protected|private … name(`.
  - Leading comments are kept. Files with no match become one chunk.

📄 **Code**: embedding a chunk (`BedrockEmbedder.java:44–76`, trimmed):
```java
ObjectNode requestBody = mapper.createObjectNode();
requestBody.put("inputText", truncated);        // ~32k chars max (8,192 tokens × ~4)
requestBody.put("dimensions", DIMENSIONS);      // 1024
requestBody.put("normalize", true);             // unit length → cosine = dot product
… InvokeModelRequest.builder().modelId(MODEL_ID) …    // amazon.titan-embed-text-v2:0
} catch (Exception e) {
    log.warn("Embedding failed for text ({}chars): {}", text.length(), e.getMessage());
    return new float[DIMENSIONS];               // ⚠️ silent all-zero vector (1 chunk ended up like this)
}
```
📄 **Code**: the vector index and storing a chunk (`CodeChunkIngestion.java:156–165, 234`):
```java
session.run("""
    CREATE VECTOR INDEX code_chunk_embedding IF NOT EXISTS
    FOR (c:CodeChunk) ON (c.embedding)
    OPTIONS {indexConfig: { `vector.dimensions`: 1024, `vector.similarity_function`: 'cosine' }}
    """);
session.run("MERGE (c:CodeChunk {id: $id}) SET c.filePath = $filePath, c.repo = $repo, c.language = $language, …");
```
📄 **Code**: linking code to types (`CodeChunkIngestion.java:279–285`):
```java
for (String typeName : knownTypeNames) {
    if (typeName.length() >= 4 && content.contains(typeName)) found.add(typeName);   // ⚠️ plain substring match
}
// then: MATCH (c:CodeChunk {id:$chunkId}) MATCH (t:BusinessObjectType {name:$typeName}) MERGE (c)-[:REFERENCES_TYPE]->(t)
```
- ⚠️ **Noisy:** `Item` also matches inside `ItemRevision` and in comments. **Lossy:** code that only uses a variable never names the type. Fix: word-boundary regex, and record the reference kind.
- **Heuristic call graph `:CALLS`:** strip comments and strings, extract `Class::method(` / `obj.method(` / `name(`, and match by name within the same language.
  - Each edge gets a confidence: `qualified` (the class matches), `unique` (one candidate) or `ambiguous` (skipped if more than 10 candidates).
  - Result: 39,781 edges (7,948 qualified, 4,183 unique, 27,650 ambiguous).
  - Rebuildable with `--relink-calls-only`, without paying for embeddings again.

## 4.5 Layer 2: live Teamcenter (Oracle INFODBA, read-only)
- **`extract_schema.py`** dumps all **4,920 tables** with their columns and row counts, all **1,152 `R*U` reference columns** (across 607 tables), and **18,513 `PIMANTYPE`** rows into `complete_schema_all.json`.
- The **`tc-query` Claude skill** (`.claude/skills/tc-query/SKILL.md`) turns that into rules Claude follows when writing SQL:
  - the PUID identity model;
  - `R…U` joins with no DB foreign keys;
  - VLA child tables on `(PUID, PSEQ)`;
  - the BOM path `PITEM → PPSBOMVIEW → PPSBOMVIEWREVISION → PPSOCCURRENCE`;
  - the precise/imprecise trap;
  - `REGEXP_LIKE` around `'ALT'` quantities;
  - bind variables, SELECT only;
  - 9 join patterns validated live.

📄 **Code**: the part-state query the agent runs (`backend/tc_query.py`):
```python
PART_STATE_SQL = """SELECT i.PITEM_ID, w.POBJECT_NAME, w.POBJECT_TYPE,
       MAX(r.PITEM_REVISION_ID) AS latest_rev, COUNT(r.PUID) AS rev_count
FROM INFODBA.PITEM i
JOIN INFODBA.PWORKSPACEOBJECT w ON w.PUID = i.PUID               -- same object, same PUID
LEFT JOIN INFODBA.PITEMREVISION r ON r.RITEMS_TAGU = i.PUID      -- R…U reference to the item
WHERE UPPER(i.PITEM_ID) = UPPER(:pid)                            -- bind variable
GROUP BY i.PITEM_ID, w.POBJECT_NAME, w.POBJECT_TYPE"""
```
- `check_mismatches` looks up **both** sides of every mismatch: neither part exists → data integrity or sync problem; only the current one exists → stale markup.

📄 **Code**: the "is this BPP known to TC?" check, ⚠️ with two weaknesses:
```python
def bpp_in_tc(bpp_ref: str) -> dict:
    like = f"%{bpp_ref}%"                               # ⚠️ leading wildcard → full table scan
    try:
        cur.execute("SELECT COUNT(*) FROM INFODBA.PBOM9CHANGETRANSACTION WHERE PBOM9TRANSACTIONID LIKE :b", b=like)
        …   # ⚠️ transaction ids are per line change, not the BPP id
        cur.execute("SELECT COUNT(*) FROM INFODBA.PGEA9ENGPARTREVISION WHERE PBOM9REVISIONBPP LIKE :b", b=like)
    except Exception:
        pass                                            # ⚠️ errors swallowed → "not found" looks like "middleware"
```

## 4.6 Layer 3: the agent pipeline (day 3–4)

### Parse (deterministic, no AI)
- **Strict mode:** a brace-depth scanner extracts the JSON after `Event Response`.
- **Tolerant mode:** when copy-paste has corrupted the JSON, regexes recover the essentials.

📄 **Code** (`backend/kibana_parser.py:22–27, 78–83`):
```python
_MISMATCH = re.compile(r"([A-Za-z0-9_]+)\s*\[\s*([^\]]+?)\s*->\s*([^\]]+?)\s*\]")   # partRef [A -> B]
_ASSEMBLY = re.compile(r"from Assembly\s*\[([^\]]+)\]")
_BPPREF   = re.compile(r'"bppRef"\s*:\s*"([^"]+)"')
…
culprits = sorted(({"property": k[0], "expected": k[1], "current": k[2],
                    "assemblies": sorted(v["assemblies"]), "occurrences": v["count"]} for k, v in agg.items()),
                  key=lambda c: (-len(c["assemblies"]), -c["occurrences"]))   # rank by recurrence across assemblies
```
🧒 If the same "BOLT-B vs BOLT-C" disagreement shows up in 16 different assemblies, it's almost certainly **one upstream data problem**, not 16 separate bugs.

### Guardrail, the pipeline, and the hard-coded parts
📄 **Code** (`backend/agent.py`, `diagnose_events`, trimmed):
```python
yield {"type": "step", "key": "parse", "state": "active"}
parsed = kibana_parser.parse_kibana(kibana_text)
if not parsed["bppRef"] and not parsed["culprits"] and not parsed["failedAssemblies"]:   # GUARDRAIL
    yield {"type": "result", "data": {"insufficientInput": True, "summary": "Couldn't extract a failure … paste the full Event Response JSON"}}
    return                                                                              # no LLM call at all
tc_state  = tc_query.check_mismatches(parsed["culprits"])
bpp_state = tc_query.bpp_in_tc(parsed["bppRef"])
yield {"type": "step", "key": "syslog", "state": "skipped"}                             # ⚠️ never wired
query = (f"{parsed['transactionType']} failure: {prop} mismatch between PCM markup "
         f"and Teamcenter BOM line; validation/incorporation of BOM line change")
code_hits = neo4j_retriever.vector_search_code(query, k=6)                               # ⚠️ no boost_types passed
tctx = neo4j_retriever.type_context("GEA9EngPart")                                       # ⚠️ hard-coded type
evidence = _build_evidence(parsed, tc_state, code_hits, tctx, bpp_state)
diag: Diagnosis = _diagnose_structured(evidence)
```

### Retrieval (Cypher)
📄 **Code** (`backend/neo4j_retriever.py`):
```cypher
CALL db.index.vector.queryNodes('code_chunk_embedding', $k, $vec)   // k nearest code chunks by cosine
YIELD node, score
OPTIONAL MATCH (node)-[:REFERENCES_TYPE]->(t:BusinessObjectType)    // which TC types this code mentions
WITH node, score, collect(DISTINCT t.name) AS types
RETURN node.repo AS repo, node.filePath AS filePath, node.functionName AS functionName,
       score, types, substring(node.content, 0, 500) AS snippet
ORDER BY score DESC
```
```cypher
// type context (simplified: the real query also filters nulls and returns related types)
MATCH (t:BusinessObjectType) WHERE toLower(t.name) = toLower($name)
OPTIONAL MATCH (t)-[:INHERITS_FROM*1..8]->(a:BusinessObjectType)    // up to 8 levels of ancestors
OPTIONAL MATCH (t)-[:HAS_PROPERTY]->(p:Property)
RETURN t.name AS type, collect(DISTINCT a.name) AS ancestors, collect(DISTINCT p.name) AS properties
```
- `code_for_type()` and `calls_from()` (the call-graph walk) exist but are **never called**. `boost_types` is never passed.
- So the shipped runtime is "vector search + one fixed type's ancestry", **not** the Graph-RAG fusion the docs describe.

### The LLM call: typed output, scored, retried
📄 **Code** (`backend/agent.py`):
```python
Classification = Literal["data-model", "code", "data", "middleware"]

class Cause(BaseModel):
    title: str
    classification: Classification
    score: int = Field(ge=0, le=100)          # validated range
    why: str

class Diagnosis(BaseModel):
    classification: Classification
    summary: str
    causes: List[Cause]                        # top 3, most likely first

def _diagnose_structured(evidence: str, attempts: int = 3) -> Diagnosis:
    structured = llm.chat().with_structured_output(Diagnosis)     # schema sent as a tool; reply parsed + validated
    for _ in range(attempts):
        try:    return structured.invoke([("system", SYSTEM), ("human", evidence)])
        except Exception as e: last = e                           # parse/validation hiccup → retry
    raise RuntimeError(f"structured diagnosis failed after {attempts} attempts: {last}")
```
- **System prompt rules:**
  - "ADVISORY ONLY — never propose writing/altering production data";
  - definitions of the 4 buckets;
  - "Do NOT over-weight 'middleware' when there ARE concrete per-line mismatches";
  - "if the Kibana log contains an Event Response with per-line results, TC DID consume the event".
- **Evidence packet:**
  - bppRef, transaction, failed-assembly count;
  - each culprit `expected -> current | in N assemblies | exists in TC?`;
  - the top 6 code hits;
  - the type ancestry;
  - **consumption signals**.

### Streaming progress (SSE)
📄 **Code** (`backend/app.py:102–112`):
```python
def gen():
    for ev in agent.diagnose_events(req.kibana, req.syslog):
        yield f"data: {json.dumps(ev, default=str)}\n\n"          # one SSE frame per step
return StreamingResponse(gen(), media_type="text/event-stream",
                         headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"})   # stop proxy buffering
```
🧒 Instead of a fake progress bar on a timer, the page lights up each step **when it really happens**. The "thinking" step visibly runs from about 1.7 s to 18.6 s while Claude works.

## 4.7 Layer 4: the front end
- Two inputs: the Kibana log (required) and the TC syslog (optional, ignored). Paste or upload.
- `fetch` + `getReader()` read the SSE stream and drive the step list.
- **Results:**
  - KPI tiles (bppRef, transaction, failed assemblies, bucket);
  - **culprit cards** (expected → current, in N assemblies);
  - ranked causes with **0–100 meters** and an optional code snippet;
  - a collapsible **"Behind the scenes"** panel with the exact SQL, Cypher and LLM input.
- Status lights poll `/status` every 15 s.
- Accessibility: a tritanopia-safe palette, and every colour also has a text label.
- ⚠️ The LLM's `title`/`why` text is inserted into HTML **unescaped**, a small XSS risk.

---

## 4.8 Walk-through with the real sample (sanitised)
1. Paste the Kibana log (30k lines; `finalize-markup` Event Data plus the `validate-partslist` Event Response).
2. **Parse (strict):** 16 failed assemblies; **3 culprit mismatches, all `partRef`**, recurring in **16, 10 and 1** assemblies.
3. **TC:** look up all 6 part ids (3 expected + 3 current). **Not found** in the dev instance, and the bppRef isn't found either: production data simply isn't in dev.
4. **Neo4j:** the vector search "finalize-markup failure: partRef mismatch…" returns 6 code chunks, e.g. `ChangeManager::applyPcmMarkup` and the Java `PcmMarkupDataValidator`. Type context comes from `GEA9EngPart`.
5. **Claude** sees per-line results (so TC did consume the event) and the same parts recurring, and answers **`data`** (PCM↔TC sync). It gives 3 scored causes, e.g. "partRef out of sync" (high), "stale markup snapshot" (medium), "validator correctly rejecting" (low, `code`, with a snippet).
6. The UI shows the dashboard, causes, culprits and trace, and the run is appended to `diagnosis_logs/YYYY-MM-DD.md`.

**Checked locally (2026-11-17):** the parser alone (standard library only):

| Input | Mode | Failed assemblies | Culprits |
|---|---|---|---|
| `PCM-TCInformation.txt` | strict | 16 | 3 × `partRef` (16, 10, 1) |
| `test.json` (corrupted copy) | tolerant | 16 (groups not rebuilt; transaction type lost → `None`) | same 3 |
| Just the user-facing error sentence | — | 0 → guardrail returns `insufficientInput` | 0 |

## 4.9 The data files behind it, and how they correlate

| File | What it really is | Counts (✅ re-measured) |
|---|---|---|
| `tcSchema/Schema.xml` | Teamcenter **2312** data-model export as XSD (header `version="2312.0_0;2026_07_20_14-39-09"`) | 3,668 types · 14,046 attributes · 3,662 parent links. **No PCM9 types**; no LOV values, GRM rules or display names |
| `tcSchema/complete_schema_all.json` | Oracle schema of the dev TC (`INFODBA`), extracted 07-22 14:13 (author's time), committed 28 min later | 4,920 tables · 1,152 `R*U` over 607 tables · 18,513 `PIMANTYPE` rows (12,417 of them are generated create / save-as / revise input types) |
| `bom9-bmide` extension XMLs | GE's BOM9 data-model source | 149 classes, 268 attributes, 58 LOVs, 17 relation types, 14 GRM rules |
| `PCM-TCInformation.txt` | One real Kibana event plus the author's message to Claude | 85 assemblies (16 Fail), 1,028 line changes, 27 failing lines |
| `neo4j-ingestion/pom.xml` | The real build: Neo4j driver 5.20, AWS SDK 2.25.60 (Bedrock, SSO), Jackson, SLF4J; **Shade** fat jar, default main class `BmideIngestion`. Its `ServicesResourceTransformer` **merges `META-INF/services` files**, so `ServiceLoader` discovery (e.g. the AWS SDK's HTTP client) still works inside one jar. No test dependencies; no LangChain4j | — |
| `dependency-reduced-pom.xml` | **Generated by Shade** (POM for the fat jar, bundled dependencies removed). Committed by mistake | — |

**What correlates:**
- XSD ↔ PIMANTYPE match 99.6% (after decoding `--` → space).
- Stored types → tables 88.5%.
- Attributes → columns 77.4%.
- The schema counts quoted in the docs are exact.

**What doesn't:**
- 3,678 graph types = 3,668 + 10 alias duplicates.
- The 07-20 log's chain `WorkspaceObject → Item → ItemRevision` is wrong: `ItemRevision` extends `WorkspaceObject` directly.
- "53 LOVs" couldn't be reproduced.
- 3,567 vs 4,616 chunks: the day-1 run timed out; `MERGE` let it resume.
- "3 buckets" vs 4 in the code.
- `CLAUDE.md` says "Neo4j 5.20", which is the *driver*; the server was 2026.06.0.

**Three snapshots that disagree:**
- The database has templates the XSD lacks (BGA9, DWG9, MRM9, BOM9 ERP).
- BMIDE has 8 attributes that are in neither.
- **BGA9 is invisible to the graph.**

**The big honest limitation:** the dev DB had **no PCM9 template** and **empty BOM9 change tables**. So the demo couldn't confirm a real incident end to end.

## 4.10 How AI was used, and the timeline

**To build it (Claude Code):**
- `CLAUDE.md` holds standing instructions.
- `claude_tc_query_command_prompt.txt` is the prompt that made Claude extract the schema and build the `tc-query` **skill**.
- The author's plain-English brief to Claude sits at the top of `PCM-TCInformation.txt`.
- The daily logs split tasks into "From the user" vs "From Claude".
- Claude skills were used for the UI palette.
- **Human contributions:** domain knowledge (the 3-level Fail model "confirmed with domain expert"), validating SQL live, architecture decisions (single pass, switch to Python), and the risk review.

**Inside the product:**

| Use | Model / API |
|---|---|
| Embed code at ingest | Titan V2 via `InvokeModel` (Java) |
| Embed the query | Titan V2 via `BedrockEmbeddings` (Python) |
| Classify and score | Claude Sonnet 4.5 via `Converse` + structured output |

Everything else is deterministic code.

| Day | What happened |
|---|---|
| 07-20 | Data foundation: BMIDE ingestion, found gaps, then XSD ingestion; chunkers, embedder, 4 repos embedded. A shell timeout mid-run was resumed safely with `MERGE` |
| 07-21 | Verified the graph; built the `:CALLS` graph; wrote `architecture-concerns.md` (6 risks); **decided: no LangGraph, Python agent** |
| 07-22 | **First commits.** `79fc30d` initial commit (two days' work); mock UI; `de3381d` Oracle schema extraction; `38c7ca8` the whole Python backend, guardrail and SSE. **First end-to-end run → "data"** |
| 07-23 | Trace panel, `/status` lights, run scripts, audit log, jet animation; `3cdaa3e` adds the **4th bucket, middleware**; dashboard; slide deck |
| 09-18 | `41516db` "fixed auth": Bedrock model-id prefix from the region (`us.` vs `us-gov.`), `.env` override, `truststore` for the corporate TLS proxy |

Only one branch (`develop`), with no PRs, tags or CI.

## 4.11 Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| **Graph RAG** over plain vector RAG | Errors name types and properties, not code | Cross-links are the weak point; and the runtime doesn't use the graph to steer search yet |
| **One Neo4j store** for graph + vectors | Nothing to keep in sync; cross-links are edges | Neo4j's vector search is less mature than dedicated vector databases (fine at 4.6k chunks) |
| **Function-level chunks** | The smallest unit of behaviour | Regex chunkers miss templates and macros |
| **Deterministic parse first, LLM last** | Facts never depend on the model; enables the guardrail | Tied to this log format |
| **Single pass, no LangGraph** | The flow is a straight line; LLM self-confidence is unreliable for loops | No automatic "widen and retry" |
| **Java ingestion, Python agent** | Team JDK + LangChain maturity | Two languages; Neo4j is the contract between them |
| **Live SQL** | Shows what *is*, not what *was* | Needs DB access; dev ≠ prod |
| **Structured output + Pydantic + 3 retries** | Typed, validated UI data | Retries add latency |
| **Advisory only, read-only** | Safety and trust | Humans still apply fixes |
| **Trace panel + audit log** | Fast human verification | The audit log stores production data locally |
| **SSE** | Honest progress during a 17 s call | One-way only (fine here) |

## 4.12 Gaps, bugs, and what production knowledge adds

**Gaps in the hackathon code:**
1. **The graph doesn't steer retrieval:** no `boost_types`, a hard-coded `GEA9EngPart`, and the call-graph functions are unused.
2. **The syslog input is ignored** (always "skipped").
3. The code snippet shown for a `code` cause is just the **top vector hit**. In the demo it was `PcmMarkupDataValidator`, **not** the class that writes the message (`BPPChangesComparator`).
4. **No evaluation set**, so the 75% claim is unmeasured. The author ranked this the #1 risk.
5. `requirements.txt` is incomplete, and there are no tests.
6. Tolerant mode can lose the transaction type, so `None` leaks into the vector query.
7. **Sensitive data committed:** a real production Kibana log, Neo4j credentials, AWS profile names, a private VM address.
8. No API auth, CORS `*`, unescaped LLM HTML.
9. `bpp_in_tc`: `LIKE '%…%'`, the wrong key (transaction id), swallowed errors.
10. Substring cross-links are noisy, and ~70% of call edges are ambiguous.
11. Failed embeddings silently become zero vectors.
12. Graph type nodes don't record their storage table or whether they're runtime-only, so SQL written from the graph can name tables that don't exist.

**What knowing the production chain (Part 2) adds:** strong interview talking points.
1. The Kibana payload **is** the `validate-partslist` result. The verdict "data sync" matches GE's own user message ("Data between PCM and TC has sync issues").
2. **A better live check already exists:** `GET /validate-partslist?bppId=` on `services-bom` re-runs the exact production comparison on today's data.
3. **A real middleware signal exists:** the consumer's `EVENT_CONSUMER_TRANSACTION` / `EVENT_BOM_DATA` rows (status, message, retry count per eventId and BPP), and `POST /transactions/monitor-report`.
4. **Search for the exact message strings** ("There are mismatches in the following properties") to land on `BPPChangesComparator`, instead of relying on vector similarity.
5. **Turn the message catalogue into rules** (message → likely cause → fix owner). Use the LLM only to explain.
6. **End with the fix action:** re-process (`POST /admin/process`) or bypass (`PUT /admin/bypass-validate-partslist`) for that eventId.
7. Embed `services-bom` and `services-bom-consumer` too, so "where did it stop between Kafka and Teamcenter?" has code to retrieve.

## 4.13 The abandoned original design
- `docs/langgraph4j-statemachine.md` planned a **Java** agent:
  - `PARSE_ERROR → GRAPH_TRAVERSE → CODE_SEARCH → TRACE_CALLCHAIN → SYNTHESIZE → REMEDIATE`;
  - a **REFINE** loop when confidence < 0.7 (max 3 tries).
- **Dropped on day 2:**
  - the flow is linear;
  - LLM self-reported confidence is unreliable;
  - Python was easier.
- If a loop is ever added, it should be driven by an **objective** signal (e.g. "no hit linked to the failing type"), not by model confidence.

## 4.14 Numbers cheat-sheet
- **Size:** 4 days · 10 commits · 1 author · 1 branch · 50 files. Python ~740 lines (backend) + ~255 (schema tools); Java ~1,450; JS 263.
- **Graph:** 3,678 types · 14,047 properties · 54 LOVs · 3,710 inheritance edges.
- **Code index:** 4,616 chunks · 1,024-d · 9,053 `REFERENCES_TYPE` · 39,781 `CALLS`.
- **Oracle:** 4,920 tables · 1,152 `R*U` over 607 tables · 18,513 type rows · 9 validated join patterns.
- **Runtime:** ~17 s Claude call · top 6 code hits · top 3 causes · 3 retries · 15 s status polling.
- **Claimed:** 20 h → < 5 h (75%), not measured.

## 4.15 Repository map
```
backend/   app.py (FastAPI: /health, /status, /analyze, /analyze/stream SSE; serves the UI) · agent.py (pipeline, prompt, Pydantic, trace)
           kibana_parser.py (strict + tolerant) · tc_query.py (Oracle, read-only) · neo4j_retriever.py (vector + graph)
           llm.py (Bedrock chat + embeddings via SSO) · config.py (.env; model-id prefix from region) · diag_logger.py (audit)
           requirements.txt (⚠ incomplete) · .env.example
frontend/  index.html · app.js (SSE client, results, trace) · styles.css · assets/
neo4j-ingestion/  BmideIngestion · SchemaXsdIngestion · CodeChunkIngestion · CppChunker · JavaChunker · BedrockEmbedder · CodeChunk
                  pom.xml (+ generated dependency-reduced-pom.xml)
tcSchema/  extract_schema.py · run_sql.py (SELECT/WITH only) · inspect_tables.py · complete_schema_all.json · Schema.xml
.claude/skills/tc-query/SKILL.md · claude_tc_query_command_prompt.txt · CLAUDE.md
docs/      how-we-built-this.md · architecture-concerns.md · neo4j-schema.md · langgraph4j-statemachine.md · TODAY-quickstart.md
log/       2026-07-20..23.md (daily build journal)
PCM-TCInformation.txt (real Kibana log + brief to Claude) · test.json (corrupted copy) · run.bat/run.sh · report-out .pptx
```

## 4.16 Skills this project exercises (to learn, not to claim)
Graph databases and Cypher · vector indexes and embeddings · RAG / Graph RAG · LangChain + Bedrock (Converse, structured output) · Pydantic · FastAPI + SSE · Oracle SQL and the Teamcenter schema · regex parsing of messy logs · Java + Maven fat jars · prompt design with guardrails · AI-assisted development with Claude Code (CLAUDE.md, skills, plans).

---

# Part 5. The AI stack from zero

## 5.1 The core ideas, each with two examples

| Concept | 🧒 Simple example | 🛠️ Tech example (in this project) |
|---|---|---|
| **LLM** | A super-autocomplete that has read a huge library and continues text very cleverly | Claude Sonnet 4.5. **Temperature 0** = least random; **max tokens 1,500** caps the answer; the **context window** is how much it can read at once |
| **Embedding** | A "meaning fingerprint": texts that mean similar things get similar fingerprints | Titan Text Embeddings V2: text → a list of 1,024 numbers, normalised to length 1 |
| **Cosine similarity** | How closely two arrows point the same way, from 1 (same) down to −1 (opposite) | With normalised vectors, cosine = the dot product; that's what the Neo4j index uses |
| **Vector index** | A library index sorted by meaning instead of alphabet | Neo4j `code_chunk_embedding`; `db.index.vector.queryNodes(…, k, vec)` returns the k nearest chunks (approximate nearest-neighbour search, HNSW) |
| **Chunking** | Cutting a book into pages you can look up one by one | One chunk per C++/Java function |
| **RAG** | An **open-book exam**: look things up first, then answer using what you found | Evidence packet = parsed log + live TC state + code hits + type ancestry → Claude |
| **Graph RAG** | Open book **plus a mind-map**: follow the strings between related ideas, not just similar words | Neo4j holds the Teamcenter type graph *and* the code vectors, linked by `REFERENCES_TYPE` / `CALLS`. (Microsoft's "GraphRAG" is a different variant that summarises communities in a document graph) |
| **Structured output** | Making the answer fill in a form instead of writing an essay | Pydantic `Diagnosis{classification, summary, causes[]}`, sent to the model as a tool schema and validated on return |
| **Agent vs workflow** | A workflow follows your recipe. An agent decides its own next step | This project is a **workflow** with one LLM call. It's an "agent" in name only |
| **Guardrail** | A bouncer: "no ticket, no entry" | No failure parsed → refuse and **don't call the LLM**; advisory-only prompt; schema validation |
| **Hallucination** | The model confidently making things up | Controlled by deterministic facts first, compact evidence, temperature 0, the schema, real snippets only, and the trace panel |
| **SSE** | A one-way live ticker from server to browser | `text/event-stream`, one `data: {json}\n\n` per step |

## 5.2 Neo4j and Cypher in 2 minutes
🧒 Neo4j stores **dots and arrows**: "ItemRevision —inherits from→ WorkspaceObject", "this code chunk —mentions→ that type". You ask questions by drawing the pattern you want.

🛠️ A **labelled property graph**: nodes have labels and properties; relationships have a type and properties.
```cypher
MATCH (t:BusinessObjectType {name: 'BOM9EngineModelRevision'})-[:INHERITS_FROM*1..8]->(a)
RETURN a.name                                  // walk up the inheritance chain

MERGE (c:CodeChunk {id: $id}) SET c.repo = $repo   // create if missing → safe to re-run (idempotent)

CALL db.index.vector.queryNodes('code_chunk_embedding', 6, $vec) YIELD node, score   // vector search
```

## 5.3 AWS Bedrock in 2 minutes
🧒 Bedrock is a **model vending machine** inside AWS. You don't host the model; you call it.

🛠️ Bedrock in this project:

| Thing | What it is |
|---|---|
| **`InvokeModel`** | Takes a provider-specific body. Used for Titan embeddings (`{"inputText", "dimensions":1024, "normalize":true}`) |
| **`Converse`** | One chat format for all models, with tool use. LangChain's `ChatBedrockConverse` uses it |
| **Inference profile ids** | `us.` (commercial) vs `us-gov.` (GovCloud) prefix. The wrong one gives "model identifier is invalid", which was the 09-18 "fixed auth" commit |
| **Auth** | An AWS SSO profile through boto3, plus `truststore` so Python trusts the corporate TLS-inspecting proxy |

## 5.4 LangChain
🧒 A universal remote for AI models. The same buttons work whichever model you plug in.

🛠️ LangChain is an open-source framework (Python/JS).
- **Building blocks:** chat models, messages, prompt templates, structured output, tools (`@tool`), embeddings, vector stores, retrievers, loaders, splitters, and runnables composed with `|` (LCEL); tracing with LangSmith.
- **Packages:** `langchain-core`, `langchain`, and provider packages like `langchain-aws`.
- **1.0 (Oct 2025):**
  - `create_agent` became the standard agent builder, with **middleware** hooks (human approval, summarisation, PII redaction);
  - it runs on LangGraph;
  - legacy chains moved to `langchain-classic`.

**Exactly what this project used:**
```python
from langchain_aws import ChatBedrockConverse, BedrockEmbeddings
llm = ChatBedrockConverse(model=BEDROCK_CHAT_MODEL, client=bedrock_runtime, temperature=0, max_tokens=1500)
structured = llm.with_structured_output(Diagnosis)                   # Diagnosis = Pydantic model
diag = structured.invoke([("system", SYSTEM), ("human", evidence)])  # → validated Diagnosis instance
vec = BedrockEmbeddings(model_id="amazon.titan-embed-text-v2:0", client=bedrock_runtime).embed_query(text)
```
**How `with_structured_output` works:**
1. The Pydantic schema is sent as a **tool definition**.
2. The model replies with a tool call whose arguments are JSON.
3. LangChain parses and validates them into the Pydantic object, raising on failure; that's why the agent retries 3 times.
- `include_raw=True` returns the raw reply, the parsed object and the error instead of raising.

**Honest critique:** it's a big dependency for very little use. Plain `boto3` `converse()` with a JSON-schema tool would do the same job.

## 5.5 LangGraph
🧒 A **board game** for AI steps. Squares are steps, arrows are moves, some arrows depend on a dice roll (a condition), you can go round in loops, and you can **save the game** at any square and resume later.

🛠️ LangGraph:
- **State** is a typed dict, with **reducers** that say how updates merge.
- **Nodes** are functions returning partial updates.
- **Edges** are fixed or **conditional**.
- **Cycles** are allowed.
- `compile()` produces a runnable app.
- **Checkpointers** (memory / SQLite / Postgres) give persistence, resume and time travel.
- **Interrupts** allow human-in-the-loop.
- **Streaming modes:** values, updates, tokens.

**Use it for** branching, loops, long-running or resumable flows, multiple agents, or human approval. **Don't** for a straight line, which is why the author dropped it.

**This pipeline written as LangGraph** (useful for "how would you add a refine loop?"):
```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class S(TypedDict, total=False):
    kibana: str; parsed: dict; tc: list; hits: list; diagnosis: dict; tries: int

g = StateGraph(S)
g.add_node("parse",    lambda s: {"parsed": kibana_parser.parse_kibana(s["kibana"])})
g.add_node("tc",       lambda s: {"tc": tc_query.check_mismatches(s["parsed"]["culprits"])})
g.add_node("search",   lambda s: {"hits": neo4j_retriever.vector_search_code(make_query(s), k=6)})
g.add_node("classify", lambda s: {"diagnosis": classify(s), "tries": s.get("tries", 0) + 1})
g.add_edge(START, "parse")
g.add_conditional_edges("parse", lambda s: "tc" if has_failure(s["parsed"]) else END, ["tc", END])   # guardrail
g.add_edge("tc", "search"); g.add_edge("search", "classify")
g.add_conditional_edges("classify",                                   # OBJECTIVE refine gate, max 3 tries
    lambda s: "search" if no_type_linked_hits(s) and s["tries"] < 3 else END, ["search", END])
app = g.compile()                                                     # compile(checkpointer=…) for persistence
for update in app.stream({"kibana": text}, stream_mode="updates"):
    ...                                                               # maps onto the existing SSE step events
```

## 5.6 Java equivalents and alternatives
- **LangChain4j:** the Java version of these ideas: chat/embedding models, **AI Services** (declare an interface, the LLM implements it), `@Tool`, retrievers, embedding stores (incl. Neo4j), Bedrock support.
- **LangGraph4j:** a Java port of LangGraph: `StateGraph`, channels with reducers, `CompiledGraph`, `CheckpointSaver`.
- That was the day-1 plan.

| Alternative | One line |
|---|---|
| Plain SDK (boto3 Converse / Anthropic SDK) | Fewest dependencies; you write the glue |
| LlamaIndex | Data- and RAG-focused framework |
| Semantic Kernel | Microsoft SDK with plugins and planners |
| Spring AI | Spring-native Java AI integration |
| Haystack | Pipeline-based RAG / search |
| CrewAI / AutoGen | Multi-agent frameworks |
| **MCP** (Model Context Protocol) | Not a framework: an open protocol for exposing tools and data to AI assistants |

## 5.7 How you'd evaluate a system like this
🧒 You can't call a detective good after one case. You give them **20 solved cases** and count how many they get right.

🛠️ The evaluation plan:
1. **Build the set:** collect 20–50 past incidents with a known root cause and fix owner.
2. **Retrieval:** recall@k. Does the true message source (e.g. `BPPChangesComparator`) appear in the top k?
3. **Classification:** accuracy and a confusion matrix over the 4 buckets.
4. **Usefulness:** time-to-answer vs today, and how often humans accept the answer.
5. **Regression:** run the set on every prompt or model change.
6. **Cost and latency:** tokens per run (~17 s per Claude call today).

---

# Part 6. Interview preparation

## 6.1 Framing: what to say about each piece

| Piece | Safe framing ✅ | Will get you caught ❌ |
|---|---|---|
| Spring Boot 3 migration of `services-bom-consumer` | "I migrated it from Boot 2 to 3, updated CI, added the 2406 govglobal profiles; it shipped as v2.0.0" | "I built the consumer" / "I designed the retry logic" |
| The PCM→TC integration | "The integration I worked on: PCM events over Kafka, our consumer, `services-bom`, Teamcenter's BOM9 SOA service, then validation back to PCM" | "I architected the PCM integration" |
| The hackathon agent | "A colleague's hackathon project I analysed end to end. Here's how it works, and here's what I'd change" | "I built a Graph RAG agent that cut triage by 75%" |
| The 75% figure | "It was a projection; there was no evaluation set. Here's how I'd measure it" | Quoting 75% as a result |
| Acronyms (PCM, BPP, SIN, PPF…) | "I'd confirm the expansion; here's what it does" | Inventing an expansion |

**If you want hackathon-style AI work of your own on the resume, earn it.** With the author's OK, extend the agent:
- wire `boost_types` and replace the hard-coded type;
- call `GET /validate-partslist`;
- read the consumer's transaction tables;
- build a 20-case evaluation set.

Or build your own Graph RAG troubleshooter over an open-source codebase. Then it's yours to claim.

## 6.2 Quick-fire drill (answer each out loud in under 30 seconds)

**Domain**
1. *What is PCM?* The system where engineers author parts-list changes (markups) for a change project (BPP). It publishes events to Kafka; GE's consumer forwards them to Teamcenter's BOM9 SOA service; after finalize, a validation compares PCM's and TC's lines and the result goes back to PCM, which logs it to Kibana. (Acronym: I'd confirm.)
2. *What's a BPP, and how does Teamcenter find it?* The change project id. `ChangeNoticeRevision::findByBpp` resolves it to an ECN revision; markups, impacted assemblies and engines hang off that ECN.
3. *ACID?* A supplement change to a CID. Its ECN revision's parent is the main ECN; a BPP id starting with `A` is treated as an ACID.
4. *EBOM / MBOM / MBA?* Engineering BOM, Manufacturing BOM, Model Based Assembly.
5. *tcId vs SIN?* A CHANGE creates a **new** occurrence (old line `CID=false`, new line `CID=true`), so tcId always changes. SIN is copied over and stays the same, so match from/to lines on SIN.
6. *Why is "same part failing in many assemblies" a data problem?* One upstream disagreement repeats wherever the part is used. Code or model problems show different patterns.

**Workflow**

7. *Walk me through apply-markup.*
   - PCM → topic `events.plm.bpp.ebom.changes`.
   - The consumer pod for that partition reads it via the Kafka Proxy, de-duplicates by eventId, and writes `IN_PROCESS` rows.
   - POST to `services-bom /event/false`.
   - `services-bom` reserves a pooled session, logs in over SOA and calls `processPcmRequest(30)`.
   - Teamcenter: transaction by transactionId → find ECN → save markup dataset → trade-study module → impacted assemblies and engines → state Open → `applyPcmMarkup`.
   - The reply goes back to PCM.
8. *What does finalize do?* opCode 40 starts the `BOM9_PCM_CheckECNTemplate` workflow. `computeFeedbackForFinalizeMarkup` fails if any impacted assembly isn't Checked. Teamcenter then posts `finalize-markup` (source Teamcenter) to the processed topic via the Kafka Proxy (expects 201).
9. *Where do the "partRef mismatches" come from?* The processed consumer treats TC's finalize event as validate-partslist: PCM's markups (REST) vs TC's BPP lines (opCode 200) → `PlmGateway.validateBppChanges` → `BPPChangesComparator`.
10. *What does `partRef [X->Y]` mean?* X = PCM's *to*-line value, Y = TC's value on the line with the same tcId. 8 properties are tracked; ppf is skipped when the assembly's deControl is set and isn't DECC; comparison is case-insensitive; sheet/zone sorted. Validation only runs after a **successful** finalize.
11. *How is apply-markup made idempotent?* In the consumer, by eventId. The event is also split per assembly, with request id `<eventId>#<partRef>`. In Teamcenter, that id is the SOA `transactionId`: if a successful response is already stored, it isn't reprocessed, and a failed one re-runs the stored request.
12. *What if Teamcenter is down?* The consumer retries in-thread (20/40/80 s), then records FAILURE, e-mails, and doesn't commit. But the next poll sees the existing row and skips the event as a duplicate, so it's **parked**. Recovery is the monitor report, then `POST /admin/process` per event in offset order. Business errors are committed immediately so the partition isn't blocked.
13. *Why store offsets in Oracle?* The Kafka Proxy is read by explicit partition and offset, with no consumer-group commits. The same table gives an audit trail and manual re-processing.
14. *Why one pod per partition?* Ordering within a partition and simple ownership: 3 in dev/qa, 5 in prod.
15. *What's a discriminator?* A Teamcenter SOA session name that pins calls to one pooled server. Reserved per event and released in `finally`.
16. *How does support fix a failed validation?* Correct the data, then `POST /admin/process` (re-process) or `PUT /admin/bypass-validate-partslist`. The monitor report lists failures.

**Data**

17. *How do you find a type's table?* `P` + UPPER(`PIMANTYPE.type_class`). Forms, datasets and relations share a storage class; runtime types have none.
18. *R…U / VLA?* `R<attr>U` holds the target PUID (no DB FKs). Lists live in child tables `(PUID, PSEQ, PVAL_0)`; join on both keys.
19. *The BOM join path and the precise trap?* `PITEM → PPSBOMVIEW → PPSBOMVIEWREVISION → PPSOCCURRENCE`. Precise children point to revisions, so resolve via `PWORKSPACEOBJECT`.
20. *Trick: "`PCM0…` columns, so that's PCM data?"* No. That's `P` + `Cm0` (Siemens Change Management).

**Your migration**

21. *What did you change, and why was it a major version?* Boot 3 parent, Jakarta, Security 6, profile syntax, Actuator, CI. The runtime platform changed, so 1.7.0 → 2.0.0. Teammates added Micrometer tracing and k8s config before the v2.0.0 team release.
22. *Why disable CSRF?* The Boot 2 config already had it disabled; I restored that. It's a stateless Basic-auth API with no cookies, so CSRF doesn't apply. My first version only exempted the wrong path, which effectively turned CSRF back on (POST/PUT 403s). Trade-off: every endpoint must authenticate, so Actuator needs locking down.
23. *What went wrong?* My first matcher pointed at the wrong path, so the admin API only required *any* authenticated user. I caught it in the Sonar pass and fixed it. Lesson: negative auth tests.
24. *What would you do next?* Actuator to `health,info` or behind ADMIN; re-enable tests; add a security test and a profile-loading test.

**Hackathon**

25. *What does it do?* Parse the Kibana log → check parts in Oracle → Neo4j vector search plus type context → one structured Claude call → 4 buckets with scores and evidence. Advisory only.
26. *Is it really an agent?* No. It's a deterministic pipeline with one LLM call, chosen for predictability.
27. *Does the graph steer retrieval?* Not in the shipped code: no `boost_types`, a hard-coded `GEA9EngPart`, and the call-graph walk is unused.
28. *How does it avoid hallucinating?* Deterministic facts first; the guardrail skips the LLM on empty input; a compact evidence packet; temperature 0; a schema; real snippets; the trace panel.
29. *Biggest weakness?* No evaluation set. Also: the dev DB had no matching data, and it never used the production chain's own signals.
30. *What would you add first?* Call `GET /validate-partslist?bppId=`, read the consumer's transaction tables, exact-string search for comparator messages, and an evaluation set.

**AI stack**

31. *LangChain vs LangGraph?* LangChain gives the building blocks; LangGraph gives stateful graphs with loops, checkpoints and human-in-the-loop. LangChain 1.0 agents run on LangGraph.
32. *How does `with_structured_output` work?* The schema is sent as a tool, the model returns JSON args, and they're parsed and validated into Pydantic (raises on failure, so retry).
33. *Converse vs InvokeModel?* Converse is one chat format with tools; InvokeModel takes provider-specific bodies (still used for embeddings).
34. *Why cosine, and why 1,024 dimensions?* Normalised vectors make cosine = dot product; 1,024 is Titan V2's highest setting.
35. *When would you add LangGraph here?* For a refine loop on objective signals, human approval before write actions, resumable runs, or several sub-agents.

## How to practise the scrutiny rounds (6.3–6.7)
Five separate "interviewer" agents wrote these rounds. Each one read the earlier version of this study file plus the repos, and checked its answers against the code and git history. Where they found mistakes in the notes, those were re-verified in code and **fixed in Parts 1–3**.

**How to use them:**
1. Read only the question.
2. Answer **out loud** in under 60 seconds.
3. Then compare with the strong answer.
4. Practise the follow-up too, because that's where bluffers get caught.

Difficulty tags: `[basic]` `[intermediate]` `[deep]` `[trap]`. Trap questions contain a false premise; the right answer starts with "No, actually…".

---

## 6.3 Scrutiny round 1: Teamcenter / PLM domain architect (25 questions)

I checked every model answer against the develop-branch code. I changed nothing in any repo. Where the code disagreed with the earlier notes, the answers follow the code. Those corrections are now applied in Parts 1–2 of this file.

**Path shorthand used in the Evidence lines:**
- `MOD` = `BOM9\teamcenter_bom9-modules\modules`
- `BMIDE` = `BOM9\teamcenter_bom9-bmide\bmide`
- `GW` = `BOM9\teamcenter_plm-gateway\src\main\java\com\gea\plm\canonical`
- `SB` = `BOM9\teamcenter_services-bom\src\main\java\com\ge\tc\service\bom`
- `SB-yml` = `BOM9\teamcenter_services-bom\src\main\resources\application.yml`
- `SBC` = `BOM9\teamcenter_services-bom-consumer`
- `SBC-J` = `SBC\src\main\java\com\ge\tc\service\bom\consumer`
- `HK` = `2026_Hackathon_PCM_TC_Remediation`
- `JSON` = `HK\tcSchema\complete_schema_all.json`
- `SKILL` = `HK\.claude\skills\tc-query\SKILL.md`
- `NOTES` = the earlier version of this file (its § numbers refer to that version, kept as the session backup)

---

### Basic

#### Q1. In BOM9, what distinguishes the EBOM, MBOM and MBA, and how are they modelled in Teamcenter?  `[basic]`
- **What they're probing:** Whether you know basic BOM terms and BOM9's actual types.
- **Strong answer:** The EBOM is the engineering parts list that PCM marks up. The MBOM restructures it for manufacturing. MBA is the one I can expand: BOM9's LOV calls it "Model Based Assembly". All three are `StructureContext` subclasses: `BOM9EBOM`, `BOM9MBOM` and `BOM9MBA`. `BOM9MBA` carries `bom9BppId` ("ID of the BPP changing the Module"). MBA lines are skipped in BOM extracts by the variant condition `Configuration = MBA`. `MBA` is also a value in the `BOM9EC_Status` line-status LOV. PCM markups are applied to the EBOM. MBOM propagation comes later: `ecn-issued` maps to opCode 100, `mbom-eco-incorporation`.
- **Follow-up they'll ask:** "Where is MBA spelled out?" → In `lovs.xml`, `BOM9EC_Status` value `MBA` has the description "Model Based Assembly".
- **Red flag to avoid:** Expanding BPP, CID or SIN in the same breath.
- **Evidence:** `BMIDE\extensions\mbom.xml:97,158`; `default.xml:868,875`; `lovs.xml:32-41`; `MOD\bom9_services\ProductManager.cxx:5126`; `SB-yml:81-84`

#### Q2. In BMIDE, what's the difference between a POM class, a business object type and a runtime type? Give BOM9 examples.  `[basic]`
- **What they're probing:** Whether you understand how BMIDE types map to storage.
- **Strong answer:** A `TcClass` (POM class) declares persistent attributes and gets a table `P<CLASS>`. A `TcStandardType` (business object type) adds behaviour, LOVs and rules, and names its storage class through `typeClassName`. For example, `BOM9ChangeTransaction` is a class with 4 attributes and a type with `typeClassName="BOM9ChangeTransaction"`, stored in `PBOM9CHANGETRANSACTION`. A `TcRuntimeType` such as `BOM9ModelCheckResult` (parent `RuntimeBusinessObject`) only has properties computed in memory. It's registered in PIMANTYPE but has no table. Runtime properties such as `bom9Bpp` (`propTypeName="Runtime"`) have no column either.
- **Follow-up they'll ask:** "Can I `SELECT bom9Bpp`?" → No. Get it through ITK/SOA, or read a persistent source such as `PBOM9MBA.PBOM9BPPID`.
- **Red flag to avoid:** "Every type has its own table."
- **Evidence:** `BMIDE\extensions\default.xml:619-638, 2313-2314, 2238-2251`; `JSON:203389-203390` (no `PBOM9MODELCHECKRESULT` table), `JSON:19497`

#### Q3. How do GRM relations work, and where does this integration use them?  `[basic]`
- **What they're probing:** Whether you can tell GRM relations apart from BOM structure.
- **Strong answer:** A GRM relation is a typed `ImanRelation` object linking a primary object to a secondary one. `TcGRMRule`s govern it: allowed types, cardinality and attach/detach access. Example: `BOM9EngineFamilyRevision → BOM9EngineModelRevision` through `BOM9Family_Model`, with `primaryCardinality="1"`. In the PCM flow, apply-markup relates the `<bppId>-TRADESTUDY` module to the ECN revision with `CMReferences` (`GrmRelation::create`). Relation rows live in `PIMANRELATION` (`RPRIMARY_OBJECTU`, `RSECONDARY_OBJECTU`, `RRELATION_TYPEU`), so relation-named properties have no column on the primary's table.
- **Follow-up they'll ask:** "Is BOM structure GRM?" → No. It's `PSBOMView` → BVR → `PSOccurrence`.
- **Red flag to avoid:** Mixing up GRM, occurrences and `R…U` reference attributes.
- **Evidence:** `BMIDE\extensions\default.xml:4330-4353`; `MOD\bom9_pcm\ServicesManager.cxx:1016-1025`; `SKILL:72, 151-159`

#### Q4. Where do line attributes like status, PPF and markup id live? What does an LOV do here?  `[basic]`
- **What they're probing:** Whether you know BOM-line note types and LOV binding.
- **Strong answer:** They are BOM-line note types (`TcNoteType`):
  - `BOM9EC_Status` and `BOM9EC_ReleaseIntent` (both bound to LOV `BOM9EC_Status`);
  - `BOM9EC_PPF` (free text);
  - `BOM9MarkupID` ("Captures the MarkupID from PCM");
  - `BOM9EC_CUTIN`/`BOM9EC_CUTOFF`, `BOM9EC_Zone`/`BOM9EC_Sheet`.

  Notes hang off the occurrence through `PPSOCCURRENCE.RNOTES_REFU` → `PPSOCCURRENCENOTES` (VLA children `PNOTE_TYPES`/`PNOTE_TEXTS`). They are not columns. `BOM9EC_Status` is an Exhaustive LOV, so only these values are allowed: Preliminary, Checked ("Checked (BPP ID)"), RTM, RTA, EBOM, Locked, Obsolete, MBA.
- **Follow-up they'll ask:** "Is SIN a note?" → Not on EBOM lines. BOM9 reads SIN from `bl_occurrence_name`. The DBOM uses the note `EC_SIN/PPN`.
- **Red flag to avoid:** `SELECT ppf FROM PPSOCCURRENCE`.
- **Evidence:** `BMIDE\extensions\default.xml:4512-4528`; `lovs.xml:32-41`; `JSON:120770, 120831, 109867, 109924`; `MOD\bom9_bom\BomLine.h:49`, `EBomLine.h:27`, `DBomLine.h:26`

#### Q5. What is a PUID, and how do `R…U` / `R…C` columns work?  `[basic]`
- **What they're probing:** Whether you understand how Teamcenter objects are stored in Oracle.
- **Strong answer:** Every persistent object has a 14-character UID, stored in `VARCHAR2(15)` `PUID` columns. One object's attributes are spread over its class-hierarchy tables, all sharing that PUID (for example `PPOM_OBJECT` → `PWORKSPACEOBJECT` → `PITEM` → `PGEA9ENGPART`). A typed reference becomes `R<ATTR>U` (the target's PUID) plus `R<ATTR>C` (its class id). Example: `BOM9PSMultiSheetZone.bom9PSOccurrence` → `RBOM9PSOCCURRENCEU`. There are no Oracle foreign-key constraints; POM enforces integrity, so SQL joins are by convention and must stay read-only.
- **Follow-up they'll ask:** "Is every reference an `R…U`?" → No. `BOM9BomLineExtension.bom9PSOccurrence` is a `POM_external_reference`, stored as strings in `PBOM9PSOCCURRENCE` and `PBOM9PSOCCURRENCEUID` (`VARCHAR2(14)`).
- **Red flag to avoid:** "PUIDs are 15 characters" (that's the column width), or suggesting SQL writes.
- **Evidence:** `JSON:18968-18978, 22637, 120746-120782`; `BMIDE\extensions\default.xml:448-452, 892-896`; `SKILL:30-45`

#### Q6. Precise vs imprecise BOM: how do you tell them apart in the database?  `[basic]`
- **What they're probing:** Basic PSE knowledge plus a common SQL mistake.
- **Strong answer:** In an imprecise BOM, an occurrence points to the child Item and the revision rule picks the revision at load time. In a precise BOM, it points to a specific ItemRevision. In Oracle, `PPSOCCURRENCE.RCHILD_ITEMU` holds either an Item PUID or a Revision PUID, and the BVR flag is `PPSBOMVIEWREVISION.PIS_PRECISE`. So `JOIN PITEM ON PUID = RCHILD_ITEMU` silently drops precise children. LEFT JOIN both `PITEM` and `PITEMREVISION`, or resolve through `PWORKSPACEOBJECT`. BOM9 also configures lines with variant conditions and effectivity, so what appears on the BOM also depends on configuration.
- **Follow-up they'll ask:** "What's the path from an item to its lines?" → `PITEM` → `PPSBOMVIEW.RPARENT_ITEMU` → `PPSBOMVIEWREVISION.RBOM_VIEWU` → `PPSOCCURRENCE.RPARENT_BVRU`. A BVR has no `RPARENT_ITEMU`.
- **Red flag to avoid:** Joining the BVR straight to the item.
- **Evidence:** `SKILL:91-118, 206`; `JSON:119285, 119325, 120782`; `MOD\bom9_change\ModifyLineChangeCommand.cxx:110-111` (clears effectivity on the new line)

#### Q7. What's a BPP, and how does Teamcenter find the change for it?  `[basic]`
- **What they're probing:** Domain grounding, and honesty about acronyms.
- **Strong answer:** It's the change project/package that PCM authors markups for. I'd confirm the expansion, because no repo defines it. Teamcenter resolves a BPP id to an ECN. `ChangeNotice::findByBpp` runs a POM enquiry on class `TCM9ECN`, attribute `tcm9_bppNumber`. It throws if more than one ECN matches and returns the latest `TCM9ECNRevision`. The markup state is `tcm9_bppMarkupState` on that revision. In SQL: `PTCM9ECN.PTCM9_BPPNUMBER`. Separately, `teamcenter_pcm9-bmide` models `PCM9_BPP` as a `Schedule` subtype, but PCM9 isn't installed on the hackathon's dev database.
- **Follow-up they'll ask:** "What about an ACID?" → `findByBpp(acid)`, whose parent is the main ECN. The comparator treats a BPP id starting with `A` as an ACID.
- **Red flag to avoid:** Expanding BPP, or saying the BPP is stored in `PBOM9CHANGETRANSACTION`.
- **Evidence:** `MOD\bom9_change\ChangeNotice.cxx:240-272`, `ChangeNotice.h:38,75-76`, `ChangeNoticeRevision.h:52-53,311-312`; `JSON:135893-135943`; `teamcenter_pcm9-bmide\bmide\extensions\tcsm.xml:21`; `MOD\bom9_pcm\ServicesManager.cxx:995-999`; `GW\process\command\pcm\BPPChangesComparator.java:116`

#### Q8. What exactly did you build on this integration, and what's your link to the hackathon?  `[basic]`
- **What they're probing:** Whether you're honest about authorship. This is easy for them to check.
- **Strong answer:** "I didn't write the hackathon agent. Another engineer built it with Claude Code in July 2026; I studied it and the code it depends on. My own work is in `services-bom-consumer`: 8 commits plus 1 merge on `feature/2406`, merged through PR #229 and shipped in the v2.0.0 team release. That covered:
  - the Spring Boot 2→3 migration: javax→jakarta, `SecurityFilterChain`, thymeleaf-spring6, `java.util.Base64`, `spring.config.activate.on-profile`, Actuator `access: UNRESTRICTED`;
  - disabling CSRF;
  - Jenkins rhel8, JaCoCo 0.8.14 and Sonar fixes;
  - the TC 2406 `aero-dev-govglobal` profiles.

  I have no commits in BOM9, plm-gateway, tc-foundation or services-bom."
- **Follow-up they'll ask:** "Why disable CSRF?" → It's a stateless Basic-auth admin API with no session cookies, and Security 6 was returning 403 on POST/PUT. The trade-off I'd own: `/actuator/**` is `permitAll`, and shutdown/logfile are unrestricted, so I'd lock those down.
- **Red flag to avoid:** Implying you wrote the agent, the C++ or the comparator.
- **Evidence:** `SBC-J\configs\ServiceSecurityConfig.java:39-45`; `SBC\config\application.yml:27-40`; `SBC-J\entities\*Entity.java` (jakarta imports); `git log` in SBC (Jan–Feb 2026); NOTES §A8.5, §B0

---

### Intermediate

#### Q9. Walk me through the whole flow, from a PCM markup to the Kibana result.  `[intermediate]`
- **What they're probing:** Whether you know the integration end to end.
- **Strong answer:**
  1. PCM publishes `apply-markup` / `finalize-markup` to `events.plm.bpp.ebom.changes`.
  2. A `services-bom-consumer` pod polls it through the REST Kafka Proxy, skips eventIds it has already processed, records progress in Oracle, and POSTs to `services-bom /event/{bypass}`.
  3. `services-bom` reserves a pooled session, logs in over SOA and calls `processPcmRequest` (30 = apply, 40 = finalize).
  4. Finalize starts the check-ECN workflow. Its handlers publish `finalize-markup` to `events.plm.bpp.ebom.changes.processed`.
  5. The processed-topic pod routes that to validate-partslist: PCM's markups (from PCM's REST API) vs Teamcenter's lines (opCode 200), compared by `BPPChangesComparator`.
  6. The consumer publishes the result to PCM, which logs it to Kibana.
- **Follow-up they'll ask:** "`apply-markup` arriving on the processed topic?" → It maps to opCode 35, `apply-de-markup`.
- **Red flag to avoid:** "Teamcenter consumes Kafka directly."
- **Evidence:** `SB\soa\operations\EventOperation.java:89-111`; `SB-yml:36-49`; `SB\soa\operations\ValidatePartslistOperation.java:53-94`; `MOD\bom9_pcm\ServicesManager.cxx:158-229, 1164-1193`

#### Q10. Which `processPcmRequest` opCodes matter, and what does each do?  `[intermediate]`
- **What they're probing:** Whether you know the service's operation catalogue.
- **Strong answer:**

  | Code | Operation |
  |---|---|
  | -1 | get-transactions |
  | 10 / 20 | feature-group-list / live-parts-list |
  | 30 / 35 | apply-markup / apply-de-markup |
  | 40 | finalize-markup |
  | 50 | create-group-same-as |
  | 60 | ecn-approved (enum `INCORPORATE_MARKUP`) |
  | 70 | populate-acid (event `acid-created`) |
  | 80 | cancel-reject-ecn (`ecn-canceled` / `ecn-rejected`) |
  | 90 | `CANCEL_ACID_ISSUANCE` (`ecn-issue-cancel-requested`) |
  | 100 | `PROCESS_MBOM_ISSUANCE` (`ecn-issued`) |
  | 200 | get-bpp-impacted-lines |
  | 210 | get-bpp-changes |
  | 300 | engine-model-sync |
  | 4xx / 5xx | MBOM and report operations / `ew-*` |

  `objectContext` is the BPP id.
- **Follow-up they'll ask:** "XML or JSON payloads?" → 30 and 35 send XML markup. -1, 40, 50, 300 and ≥500 send JSON.
- **Red flag to avoid:** "OpCode 200 validates." It only returns Teamcenter's impacted lines; the comparison happens in Java.
- **Evidence:** `MOD\bom9_pcm\ServicesManager.h:46-120`; `TEST_PCM.cxx:118-142`; `SB-yml:26-89`; `BMIDE\src\server\BOM9SoaPcmServices\bom1811impl.cxx:100-104`

#### Q11. How is apply-markup made idempotent?  `[intermediate]`
- **What they're probing:** Whether you understand retries and duplicate events.
- **Strong answer:** Only opCode 30 is idempotent. `processPcmRequest` looks up the `BOM9ChangeTransaction` by `transactionId` (`bom9TransactionId`):
  - **Found, with a stored response whose returnCode is 0:** it isn't reprocessed. The code comment says this covers a previous run that couldn't send feedback to PCM because a service was down.
  - **Found, but the stored response failed:** the *stored* request is processed again.
  - **Not found, and no data sent:** it throws "Unable to retry this transaction…".

  Every other opCode always creates a new transaction. The id that `services-bom` sends is the request id (`request.getId()`), which is `<eventId>#<partRef>` because the consumer splits apply-markup per assembly. It is not the per-line `transactionId` inside the payload. The consumer also skips eventIds it has already processed.
- **Follow-up they'll ask:** "Can you retry a failed transaction with corrected data?" → Not with the same id. Teamcenter re-runs the stored request and ignores new data, so you need a new id.
- **Red flag to avoid:** "Kafka exactly-once handles it."
- **Evidence:** `bom1811impl.cxx:81-123`; `MOD\bom9_pcm\Transaction.cxx:39-64`; `SB\soa\operations\ApplyMarkupOperation.java:40-55`; `SBC-J\operations\CommonOperations.java:300-310`

#### Q12. Explain `BOM9ChangeTransaction`, `BOM9ChangeAction`, `BOM9PSMultiSheetZone` and `BOM9BomLineExtension`.  `[intermediate]`
- **What they're probing:** Whether you know BOM9's custom data model.
- **Strong answer:**
  - **`BOM9ChangeTransaction`** (a WorkspaceObject) is the SOA audit/retry record: `bom9TransactionId`, `bom9TransactionStatus`, and typed refs `bom9Request`/`bom9Response` to `BOM9ServiceRequest`/`BOM9ServiceResponse`.
  - **`BOM9ChangeAction`** (`ew.xml`) is a line change: `bom9Type` (ADD/REMOVE/CHANGE, or CLONE for CGSA), `bom9Sin`, `bom9State` (DEFINED → PREINCORP → INCORP), `bom9Action` (DO/UNDO), `bom9FromLine`/`bom9ToLine` pointing to `PSOccurrence`, and `bom9ImpactedAssembly`. Its stock-disposition LOV is NONE/TERMINATE/RESTRICT/REWORK.
  - **`BOM9PSMultiSheetZone`** extends one occurrence (unique typed ref) with arrays `bom9Sheet`, `bom9Zone`, `bom9Quantity`.
  - **`BOM9BomLineExtension`** holds order quantity, source, contract code and approval status, linked to the occurrence by an external reference.
- **Follow-up they'll ask:** "How much data is in the dev database?" → `ChangeTransaction` has 1 row; `ChangeAction` and the multi-sheet zone have 0. So all of this is proven at schema level only.
- **Red flag to avoid:** Calling `ChangeTransaction` the ECN.
- **Evidence:** `BMIDE\extensions\default.xml:443-480, 619-638, 890-909`; `ew.xml:57-105, 969-987`; NOTES §A7.4

#### Q13. Where would you read a line's zone, sheet and quantity, and what are the traps?  `[intermediate]`
- **What they're probing:** VLA storage and SQL discipline.
- **Strong answer:** Not from `PPSOCCURRENCE`. A `PBOM9PSMULTISHEETZONE` row points to the occurrence through `RBOM9PSOCCURRENCEU`. Its arrays are VLA child tables `PBOM9ZONE`, `PBOM9SHEET` and `PBOM9QUANTITY` (`PUID, PSEQ, PVAL_0`). Join on PUID *and* PSEQ so that each sheet, zone and quantity stay paired. `bom9Quantity` is a `POM_string` of max 8 characters (`PVAL_0 VARCHAR2(8)`), which is why `ALT` and `AR` are legal values; guard before any numeric operation. The PCM event flattens these into comma lists. BOM9 also defines `BOM9EC_Zone`/`BOM9EC_Sheet` notes, so I'd confirm which source the extract reads.
- **Follow-up they'll ask:** "Why join on PSEQ too?" → It preserves the order; joining on PUID alone gives a cross product.
- **Red flag to avoid:** `SELECT zone FROM PPSOCCURRENCE`.
- **Evidence:** `BMIDE\extensions\default.xml:890-909, 4521, 4525`; `JSON:22609-22671`; `SKILL:49-52, 179-187`

#### Q14. What does finalize-markup actually do inside Teamcenter?  `[intermediate]`
- **What they're probing:** Whether you know the workflow and the markup states.
- **Strong answer:** `finalizeMarkup` (opCode 40):
  1. finds the ECN by BPP id;
  2. reads the preference `BOM9_PCM_CheckECNTemplate` to get the workflow template name;
  3. creates an EPM job named `<template>_<bppId>`, with the ECN revision as target and the request JSON as the job description;
  4. returns Success straight away. That Success only means the job started.

  The template itself is deployed from config and isn't in these repos. The `BOM9_ECN_ComputeFeedbackForFinalizeMarkup` handler reads the job description, calls `computeFeedbackForFinalizeMarkup`, and attaches a `ServiceResponse` as a reference:
  - markup state **Open / Partial** → Fail, listing every impacted assembly not yet Checked, each with its feedback;
  - state **Checked** → Success.

  States in code: Open, Partial, Checked, Final.
- **Follow-up they'll ask:** "What if the state is Open but every assembly is already Checked, or the state is Final?" → `status` stays empty. The consumer only validates on Success, so nothing runs: a silent gap.
- **Red flag to avoid:** Thinking the SOA reply contains the check result.
- **Evidence:** `MOD\bom9_pcm\ServicesManager.cxx:1164-1231, 1233-1262, 1767-1793`; `BMIDE\src\server\BOM9Handlers\BOM9_register_epm_handlers.cxx:343-345, 3623-3669`; `MOD\bom9_canonical\CommonUtils.h:181-184`; `SBC-J\operations\CommonOperations.java:228-250`

#### Q15. Describe the Kafka event Teamcenter publishes after finalize.  `[intermediate]`
- **What they're probing:** The outbound contract and where it's configured.
- **Strong answer:** The EPM handler `BOM9_BOM_CreateKafkaEvent` calls `ServicesManager::createKafkaEvent`.
  - **Envelope:** `{id, schemaVersion, eventType, source, time, dataContentType, data}`.
  - **`id`:** `<epochMillis>#<TC user>#<key>`. The code comment says the key is the BPP id.
  - **Other fields:** they come from handler arguments, optionally `PREF::<preference>`. So "source: Teamcenter" is workflow config, not code.
  - **`data`:** an escaped JSON string, so consumers must parse it twice.
  - **Event types:** `update-ppf`, `finalize-markup`, `create-group-same-as`.
  - **Transport:** tc-foundation's `KafkaManager` POSTs to the Kafka Proxy; any response other than HTTP 201 is an error.
- **Follow-up they'll ask:** "Where do you see the publish result?" → The handler writes the proxy's response into the task comments.
- **Red flag to avoid:** "Teamcenter uses a native Kafka producer."
- **Evidence:** `MOD\bom9_pcm\ServicesManager.cxx:158-159, 173-190, 203-233, 299-330`; `BOM9_register_epm_handlers.cxx:982-1046`

#### Q16. When does validate-partslist run, and what are its inputs and failure modes?  `[intermediate]`
- **What they're probing:** Where the mismatch report actually comes from.
- **Strong answer:**
  - **Triggers:**
    1. The processed-topic consumer receives Teamcenter's `finalize-markup`. It's processed only if `process.status` is Success (`isEventSuccess`).
    2. On demand, via `GET /validate-partslist?bppId=`.
  - **PCM side:** `PCMService.getMarkups(bppId)`.
  - **Teamcenter side:** `processPcmRequest` with opCode 200, which runs `getImpactedLinesByBpp`.
  - **Empty input:** if either side is empty, it fails with "PCM data or Teamcenter Data is empty".
  - **Comparison:** `PlmGateway.validateBppChanges`, the same code as CLI action `VPL`.
  - **What the user sees on failure:** "Data between PCM and TC has sync issues…"
  - **Escape hatch:** support can skip the check with `PUT /bypass-validate-partslist`.
- **Follow-up they'll ask:** "If Teamcenter's finalize fails, does validation run?" → No.
- **Red flag to avoid:** "Teamcenter's C++ writes the mismatch messages."
- **Evidence:** `SBC-J\operations\CommonOperations.java:189-250`; `SB\soa\operations\ValidatePartslistOperation.java:48-101`; `EventOperation.java:105-110`; `MOD\bom9_pcm\ServicesManager.cxx:2014`; `GW\process\PlmGateway.java:279, 911-935`; `SBC-J\common\BomConsumerServiceConstants.java:79`

#### Q17. How does `services-bom` get a Teamcenter session, and what's a discriminator?  `[intermediate]`
- **What they're probing:** SOA sessions and the server pool.
- **Strong answer:**
  1. For each event, `ConnectionPoolService.reserveConnection()` POSTs to GE's connection-pool service and gets back a discriminator.
  2. `EventOperationSession` opens a SOA `Connection` and logs in with the service account plus that discriminator. `GeCredentialManager` returns {user, password, group, role, discriminator}.
  3. In SOA, the discriminator names the client session, so the pool manager pins calls to one tcserver process.
  4. A `finally` block releases it with HTTP `DELETE …/{discriminator}`.

  A `TeamcenterLoginException` or `ResourceAccessConnectException` makes the consumer *not* commit the offset, so the message is read again on the next poll.
- **Follow-up they'll ask:** "Why release in `finally`?" → Leaked reservations hold tcservers and exhaust the pool.
- **Red flag to avoid:** Treating the discriminator as a credential or a Kafka offset.
- **Evidence:** `SB\services\ConnectionPoolService.java:43-128`; `SB\soa\operations\EventOperation.java:89-96, 129-133`; `EventOperationSession.java:38-45`; `SB\soa\client\GeCredentialManager.java:37`; `SBC-J\consumers\KafkaBomConsumer.java:308-320`

#### Q18. Given a type name, how do you find its Oracle table, and why do some types have none?  `[intermediate]`
- **What they're probing:** PIMANTYPE and storage classes.
- **Strong answer:** Look the type up in `PIMANTYPE` (`PTYPE_NAME`, `PTYPE_CLASS`, `RPARENT_TYPEU`) and take `P` + UPPER(type_class), not the type name. Example: `BOM9ChangeTransaction` → `PBOM9CHANGETRANSACTION`. Some types have no table of their own:
  - **Forms** report type_class `Form` (e.g. `BOM9EngModuleMaster`); their attributes sit in a storage table such as `PBOM9ENGMODULEMASTERS`.
  - **Runtime types** (`BOM9ModelCheckResult`) are registered but have no table.
  - **`…CreI` / `…SvAI` rows** (e.g. `BOM9MBACreI`) are BMIDE operation-input descriptors with no table. They're why PIMANTYPE has 18,513 rows against 3,668 types in the XSD.
  - **Relations** live in `PIMANRELATION`.
- **Follow-up they'll ask:** "XSD or PIMANTYPE?" → Use the XSD (a 2312 export) for inheritance, and PIMANTYPE for what's actually deployed. BGA9, for example, is deployed but missing from the XSD.
- **Red flag to avoid:** Guessing a table like `PBOMLINE`.
- **Evidence:** `JSON:89323-89339, 202267-202268, 203389-203390, 209473-209474, 212317-212318, 20874`; `BMIDE\extensions\default.xml:3359, 3518`; NOTES §A7.2

---

### Deep / trap

#### Q19. In `There are mismatches in the following properties: partRef [X->Y]`, what are X and Y, and which properties are compared, and how?  `[deep]`
- **What they're probing:** Whether you understand the comparator exactly.
- **Strong answer:** The call is `BomLine.compareBomLines(pcmToBl, tcToBl, props)`. X is the value on PCM's *to* line. Y is the value on Teamcenter's impacted line with the **same `tcId`**.
  - **Tracked properties** (`BomLinePropsToTrack`): `sin, partRef, sheet, zone, count, usage, intendedStatus, ppf`.
  - **Matching:** `equalsIgnoreCase`; `sheet` and `zone` are split and sorted first.
  - **`ppf`:** removed only when the assembly's deControl is non-null and doesn't contain `DECC`. If deControl is null, ppf is still compared.
  - **Preconditions:** a from line (anything but ADD) and a to line (anything but REMOVE) must exist among Teamcenter's impacted lines. Ping-pong lines also need a flag.
- **Follow-up they'll ask:** "Same parts failing across many assemblies?" → One PCM↔TC data disagreement repeated wherever the part is used. That points to data sync, not code.
- **Red flag to avoid:** Not knowing the lines are joined on tcId.
- **Evidence:** `GW\process\command\pcm\BPPChangesComparator.java:133-197, 500-510`; `GW\model\BomLine.java:530-552`; `teamcenter_plm-gateway\src\main\resources\PlmGateway.properties:44`

#### Q20. Why does the tcId differ between the from and to line on every CHANGE while SIN stays the same? What would you correlate on?  `[deep]`
- **What they're probing:** Whether you understand occurrence identity versus line identity.
- **Strong answer:** tcId is the PSOccurrence UID. BOM9 applies a MODIFY by copying the from line into a **new occurrence** (`copyChild`), copying its sequence, and setting `<BPP> = true` on the new line and `<BPP> = false` on the old one. So from and to are different objects by construction, and revising a BVR also creates new occurrence UIDs. SIN identifies the line: on EBOM lines BOM9 reads it from `bl_occurrence_name`, and `BOM9ChangeAction.bom9Sin` stores it too. Correlate on SIN plus assembly. The comparator matches on tcId, though, so a line Teamcenter re-creates gives "To Line is not found in TC." Teamcenter's own stable key is the occurrence thread (`ROCC_THREADU`).
- **Follow-up they'll ask:** "Is tcId the part's PUID?" → No. The part changed on only 335 of the 635 CHANGE lines.
- **Red flag to avoid:** "tcId is the item id."
- **Evidence:** `MOD\bom9_change\ModifyLineChangeCommand.cxx:93-127`; `MOD\bom9_bom\EBomLine.h:27`; `BMIDE\extensions\ew.xml:74-83`; `BPPChangesComparator.java:156-176`; `JSON:120644, 120746`; NOTES §A7.4

#### Q21. Is anything wrong with the comparator's BPP-level summary, or with how it compares sheet and zone?  `[deep]`
- **What they're probing:** Whether you've actually read the code.
- **Strong answer:** Three problems:
  1. In `consolidateBppChangeErrorMessage`, the "…one or more markups are missing in TC" line joins `lineChangePropMisMatchAssys` instead of `missingTcLineChangesAssys`, so it lists the wrong assemblies or an empty `[]`.
  2. `sheet` and `zone` are each split on ",", sorted lexicographically and independently, with no trim. Swapping zones between two sheets goes undetected, while `A1, B2` vs `A1,B2` reports a false mismatch.
  3. `bl1PropValue.equalsIgnoreCase` throws a NullPointerException if PCM's to line has no value for a tracked property.

  None of this is caught because the gateway's POM sets `skipTests=true`.
- **Follow-up they'll ask:** "How would you fix it?" → Use the correct list, compare trimmed (sheet, zone, qty) tuples, and switch the tests back on.
- **Red flag to avoid:** Blaming the AI agent for the message text.
- **Evidence:** `BPPChangesComparator.java:40-41, 544-556`; `GW\model\BomLine.java:536-544`; `GW\common\TextUtils.java:22-31`; `teamcenter_plm-gateway\pom.xml:306`

#### Q22. "The comparator says 'From Line is not marked with BPP variant Condition (BPP=false)', so Teamcenter doesn't have that line, right?"  `[trap]`
- **What they're probing:** Whether you know how markup is modelled with variant conditions.
- **Strong answer:** Not necessarily. BOM9 marks up lines with occurrence **variant conditions**: the old line gets `<bppId> = false` and the new one `<bppId> = true` (ACIDs add `<acid> = …`). The opCode 200 extract exposes this as `inChange`. The comparator classifies Teamcenter's lines from it: false → from, true → to, and to-lines with a `PingPong` flag become the ping-pong line. The message means PCM's *from* tcId isn't among this BPP's conditioned lines. The occurrence may still exist; it just isn't conditioned for this BPP, which happens when the markup was never applied, was undone, or PCM holds a stale tcId. Released-ACID cut-offs and `Removed` NBOM lines are deliberately ignored.
- **Follow-up they'll ask:** "How would you check?" → Look at the occurrence's `RVARIANT_CONDITIONU`, and re-run `GET /validate-partslist?bppId=`.
- **Red flag to avoid:** Calling it a missing part or a data-model error.
- **Evidence:** `ModifyLineChangeCommand.cxx:108-127`; `MOD\bom9_services\ProductManager.cxx:327`; `BPPChangesComparator.java:152-158, 382-395, 423-449`; `JSON:120668`

#### Q23. "I searched INFODBA for `PCM%` and found dozens of `PCM0` tables. That's where PCM's data is, right?"  `[trap]`
- **What they're probing:** Whether you know Oracle naming conventions or just match on names.
- **Strong answer:** No. Storage names are `P` + UPPER(class or attribute name). `PCM0ACTIONITEM` stores Siemens Change Management's `Cm0ActionItem` (its PIMANTYPE type_class is `Cm0ActionItem`). `RCM0OCCECNINU` on `PPSOCCURRENCE` is also a `Cm0` reference. The dev database has 59 `PCM0*` tables and 17 `PCM0*` columns, and none of them belong to the PCM system. PCM's data appears as BOM9/TCM9 objects instead:
  - the ECN (`PTCM9ECN.PTCM9_BPPNUMBER`);
  - `PBOM9CHANGETRANSACTION`;
  - markup datasets on the ECN;
  - line notes and variant conditions.

  The PCM9 template isn't even installed on that database.
- **Follow-up they'll ask:** "How do you avoid this in general?" → Always map a table back to its type through PIMANTYPE first.
- **Red flag to avoid:** Building queries on `PCM0*`.
- **Evidence:** `JSON:35691, 209839-209840, 120818, 135893-135903`; NOTES §A6 Q20, §A7.1

#### Q24. "SKILL.md says to guard `PQTY_VALUE` with `REGEXP_LIKE` because it may contain 'ALT'. Agree?"  `[trap]`
- **What they're probing:** Whether you check AI-generated guidance against the schema.
- **Strong answer:** No. `PPSOCCURRENCE.PQTY_VALUE` is `NUMBER NOT NULL`, so it can't hold `ALT`. The guard is harmless but shows nobody checked the schema. The `ALT`/`AR` quantities that PCM sends live in BOM9's text VLA `PBOM9QUANTITY.PVAL_0` (`VARCHAR2(8)`, from `bom9Quantity`), reached through `BOM9PSMultiSheetZone`. The same skill also says PUIDs are 15 characters; that's the column width, and UIDs are 14. My rule: verify LLM-generated SQL guidance against `complete_schema_all.json`.
- **Follow-up they'll ask:** "So which quantity do you compare?" → The per-zone values in the multi-sheet-zone VLA. In the sample event they summed to the line quantity on all 343 lines checked.
- **Red flag to avoid:** Casting `PBOM9QUANTITY.PVAL_0` to NUMBER without a guard.
- **Evidence:** `SKILL:30, 52, 197, 203`; `JSON:120506-120509, 22650-22671`; `BMIDE\extensions\default.xml:899-902`; NOTES §A7.4

#### Q25. "The hackathon agent said 'middleware' when the bppRef wasn't found in Teamcenter. Is that check sound, and what would you do instead?"  `[trap]`
- **What they're probing:** Whether you can critique the tool, and whether you stay honest about it.
- **Strong answer:** It isn't sound. `bpp_in_tc` runs `LIKE '%bpp%'` against two places, and both are weak:
  - `PBOM9TRANSACTIONID` holds the event/transaction id, not the BPP id. I'd confirm whether PCM's ids embed it.
  - `PBOM9REVISIONBPP` is "the latest BPP incorporated", so it's only set after incorporation.

  It also swallows exceptions, so a database error looks like "not found" and produces a false "middleware" verdict. Better checks:
  - query `PTCM9ECN.PTCM9_BPPNUMBER`, which is what `findByBpp` uses;
  - read the consumer's `EVENT_CONSUMER_TRANSACTION` / `EVENT_BOM_DATA` rows;
  - call `GET /validate-partslist?bppId=`.

  Also, a `validate-partslist` payload with per-line results proves the whole chain ran, so it can't be a middleware fault.
- **Follow-up they'll ask:** "Did you build the agent?" → No. Another engineer did; I reviewed it.
- **Red flag to avoid:** Defending the check, or blurring who wrote it.
- **Evidence:** `HK\backend\tc_query.py:63-81`; `HK\backend\agent.py:129`; `BMIDE\extensions\default.xml:981`; `MOD\bom9_change\ChangeNotice.cxx:260-263`; `JSON:135903`; NOTES §A8.2, §A8.4

---

### Where the code disagreed with the earlier notes (now corrected in this file)
1. **SIN on EBOM lines** is `bl_occurrence_name` (`EBomLine.h:27`), not an occurrence note. Only the DBOM uses the note `EC_SIN/PPN`.
2. **tcId changes from→to** because a CHANGE creates a *new* occurrence (`ModifyLineChangeCommand.cxx:93-117`), not only because of versioning.
3. **`ppf`** is dropped only when deControl is non-null and isn't DECC (`BPPChangesComparator.java:137`). If deControl is null, ppf is still compared.
4. **The SOA `transactionId`** for apply-markup is the request id `<eventId>#<partRef>` (`ApplyMarkupOperation.java:42`, `CommonOperations.java:452`), not the per-line `transactionId`. A failed retry re-runs the *stored* request (`bom1811impl.cxx:99-123`).
5. **ECN class, BPP field and markup state:** the ECN class is `TCM9ECN`/`TCM9ECNRevision`, the BPP field is `tcm9_bppNumber` (`PTCM9ECN.PTCM9_BPPNUMBER`) and the markup state is `tcm9_bppMarkupState`.
6. **Validation only runs after a successful finalize** (`CommonOperations.java:189-250`). The feedback status can also be empty: when the state is Open/Partial with nothing left unchecked, or when it's Final.
7. **PUIDs are 14 characters**, stored in a `VARCHAR2(15)` column. Your notes and SKILL.md both say 15.
8. **`BOM9BomLineExtension`** links to the occurrence through a `POM_external_reference` stored as strings, not an `R…U` column.
9. **The comparator also loses sheet/zone pairing** and can throw a NullPointerException on a missing property (`BomLine.java:536-544`, `TextUtils.java:22-31`). This is in addition to the roll-up bug at line 552.

---

## 6.4 Scrutiny round 2: integration and backend architect (30 questions, including your migration)

I checked every claim against the `develop` code and git history. No files were changed.

**Path legend.** `C/` = `teamcenter_services-bom-consumer/src/main/java/com/ge/tc/service/bom/consumer/`. `S/` = `teamcenter_services-bom/src/main/java/com/ge/tc/service/bom/`. `cfg/` = the consumer's `config/`. `SM.cxx` = `bom9_pcm/ServicesManager.cxx`. `impl.cxx` = `BOM9SoaPcmServices/bom1811impl.cxx`.

**Corrections this interviewer found in the earlier notes (now applied in Parts 2–3):**
1. **Login failure "not committed" does not mean "retried until Teamcenter is back".** The next poll treats the event as a duplicate and commits it (Q2).
2. **CSRF was not "turned on by Spring Security 6".** Your Boot 2 config already disabled it. Your first migration commit re-enabled it by excluding the wrong path (Q16). (Part 3 now gives the right cause.)
3. **Tests are skipped,** so the JaCoCo upgrade gives you no coverage figure (Q21).
4. **Trace propagation was broken after the migration.** A teammate fixed it in `99faf26` (Q22).
5. **`d2dbe70` left a SNAPSHOT parent and the `-develop` CI library.** Teammates reverted both (Q24).
6. **Nothing commits offsets to Kafka.** The proxy's commit and offset methods are never called (Q12).

---

### (a) Integration design

#### Q1. Why does the consumer read Kafka through a REST proxy instead of a Kafka client, and how does it track its position?  `[basic]`
- **What they're probing:** Whether you understand the platform constraint and what it forces on the design.
- **Strong answer:** There's no Kafka client library. Every call is HTTP with Basic auth to the enterprise Kafka Proxy: GET `…/partitions/{p}/messages/{offset}?maxRecords=1` to read, and POST `…/topics/{t}/messages` to publish. Teamcenter publishes through the same proxy. The reason isn't documented; I'd call it an inferred firewall/auth simplification. The consequences:
  - a poller with a 1-second `fixedDelay`;
  - one record per call;
  - the partition is fixed by a Spring profile, with no group rebalancing;
  - offsets are kept in Oracle `EVENT_CONSUMER` per (group, topic, partition).

  Each poll reads the last offset + 1, or 0 if there's no row. The offset is saved only after processing, only if a message existed, and only if the result is "committable".
- **Follow-up they'll ask:** "Is anything committed to Kafka's own consumer group?" → No. `getKafkaOffset` and `commitKafkaOffset` exist but nothing calls them.
- **Red flag to avoid:** Claiming you chose the proxy, or that it's faster than a native client.
- **Evidence:** C/services/KafkaProxyService.java:40,79-124,127,165; C/schedulers/BomConsumerScheduler.java:23; C/operations/ConsumerOperations.java:72-92,528-547,561; C/consumers/KafkaBomConsumer.java:737-748; SM.cxx:220,229

#### Q2. "On a Teamcenter login failure you don't commit, so the event is retried every poll until Teamcenter is back. Right?"  `[trap]`
- **What they're probing:** Whether you traced the code or are repeating the design story.
- **Strong answer:** No.
  - The event's `EVENT_CONSUMER_TRANSACTION` row is written as IN_PROCESS *before* the call to services-bom. After the login failure it's updated to FAILURE.
  - On the next 1-second poll the same message comes back. `isAlreadyProcessed` finds a row with that eventId/source/eventType/topic/group, whatever its status. So the event is treated as a duplicate and committed.
  - "No commit" only delays the commit by one poll. The real retry is the in-thread back-off before that (sleeps of 20, 40 and 80 seconds).
  - After that the event is parked as FAILURE. It needs the retry scheduler (switched off in config) or a manual `POST /admin/process`.
- **Follow-up they'll ask:** "Is that bad?" → The partition keeps moving, but an outage silently parks every event. I'd pause the poller or add an explicit PARKED status.
- **Red flag to avoid:** "The offset doesn't move, so it retries forever."
- **Evidence:** KafkaBomConsumer.java:142-161,308-313,323-326; C/operations/CommonOperations.java:380-392; C/repositories/ConsumerTransactionRepository.java:22-28; cfg/services-bom-consumer.yml:26

#### Q3. You commit on `BomServiceException` but not on login or connection errors. Defend that, then show me where the classification is wrong.  `[deep]`
- **What they're probing:** Error taxonomy, and whether you know the real failure paths.
- **Strong answer:** Deterministic business errors (wrong BPP or ECN state, PLMGateway errors) would fail forever and block the partition, so it commits and records FAILURE. Transient errors aren't committed. The weak point is the classifier: only error code 60000 from services-bom means "login". Everything else becomes `TeamcenterServiceException`, then `BomServiceException`, and is committed. That causes three wrong outcomes:
  - A connection-pool outage (code 60003) or a 401 after a credential rotation is recorded as a business failure. For apply-markup it even publishes a Fail feedback to PCM.
  - A read timeout isn't "connect timed out" or "refused", so it's rethrown unwrapped and escapes the catch blocks.
  - That timed-out event stays IN_PROCESS with no e-mail, and the next poll skips it.
- **Follow-up they'll ask:** "How would you fix it?" → An explicit retryable / non-retryable list, like Spring Kafka's `DefaultErrorHandler`. Pool exhaustion, 401 and timeouts should be retryable.
- **Red flag to avoid:** "All Teamcenter errors are retried."
- **Evidence:** KafkaBomConsumer.java:308-319; C/services/BomService.java:63-90; ConsumerOperations.java:186-199,252-258,292-293; CommonOperations.java:847-865; S/controllers/EventController.java:60-75

#### Q4. Scenario: Teamcenter is down for 2 hours in prod. Walk me through what happens, then the recovery.  `[deep]`
- **What they're probing:** End-to-end failure reasoning and an operational recovery plan.
- **Strong answer:**
  1. services-bom reserves a discriminator. Login fails, so it returns HTTP 500 with code 60000.
  2. The consumer retries in-thread with `Thread.sleep` of 20, 40 and 80 seconds: four attempts and about 140 seconds.
  3. It writes FAILURE, e-mails support and doesn't commit. The next poll skips the event (Q2).
  4. So each prod partition parks at most one event roughly every 2.5 minutes, with one e-mail each. Auto-retry is off.

  **Recovery:** confirm Teamcenter is healthy. Pull `POST /transactions/monitor-report` (failure report for the outage window). Then reprocess per BPP, in offset order, with `POST /admin/process`. This must happen within Kafka retention, because Oracle doesn't store the payload.
- **Follow-up they'll ask:** "Which reprocesses are safe?" → apply-markup is safe: Teamcenter reuses the stored success for transactionId = `eventId#partRef`. Other opcodes create a new Teamcenter transaction, so check Teamcenter's state first.
- **Red flag to avoid:** "Kafka buffers it and we just catch up."
- **Evidence:** S/soa/operations/EventOperation.java:89-95,143-151; EventController.java:60-62; CommonOperations.java:72-91; ConsumerOperations.java:186-199; C/controllers/BomConsumerController.java:60-76,179; impl.cxx:81-95,116-123; C/entities/ConsumerTransactionEntity.java:31-80

#### Q5. At-least-once, at-most-once or exactly-once: what does this pipeline actually deliver?  `[deep]`
- **What they're probing:** Whether you can reason about delivery guarantees from the real order of effects.
- **Strong answer:** Not exactly-once. Teamcenter SOA, Oracle and the proxy share no transaction, and the consumer has no `@Transactional`. The order of effects is: dedupe row → Teamcenter call → reply published → offset saved.
  - Failures before the row exists (proxy fetch, DB read) are retried, so that part is at-least-once.
  - Once the row exists, any crash or timeout means the next poll skips the event. Automatic processing is therefore effectively at-most-once per eventId, with manual at-least-once through `/process`.
  - Duplicate side effects are limited by eventId in Oracle and, for apply-markup only, by Teamcenter's transactionId.
  - The reply to PCM can be lost. That's why the C++ code has a comment about feedback that failed to reach PCM "due to service down".
- **Follow-up they'll ask:** "How would you get to effectively-once?" → Write status, offset and an outbox row in one Oracle transaction, key Teamcenter operations by eventId, and have PCM de-duplicate replies by id.
- **Red flag to avoid:** "Exactly-once, because we dedupe on eventId."
- **Evidence:** KafkaBomConsumer.java:149,158,323-326,398-406; impl.cxx:116-123; no `@Transactional` anywhere under `C/`

#### Q6. A duplicate event arrives. How is idempotency enforced, and where does it leak?  `[intermediate]`
- **What they're probing:** Idempotency keys and race conditions.
- **Strong answer:**
  - **Consumer:** `isAlreadyProcessed` looks for any row with the same eventId, source, eventType, topic and group. It checks, then inserts, so it isn't atomic.
  - **Unique constraint:** the entity's `@UniqueConstraint` is only DDL metadata. With `ddl-auto: validate`, Hibernate neither creates nor checks it, and the repo's DDL doesn't define that table. I'd confirm the constraint exists in Oracle.
  - **Teamcenter:** apply-markup is split per assembly with transactionId = `eventId#partRef`. Opcode 30 returns the stored success instead of applying again.

  **Leaks:**
  - The same business change re-published with a new eventId gets past both checks.
  - Other opcodes always create a new Teamcenter transaction.
  - Teamcenter's own event ids include epoch milliseconds, so a re-run workflow emits a "new" event.
- **Follow-up they'll ask:** "The same eventId at two offsets?" → The second copy is skipped and committed, with only a log line.
- **Red flag to avoid:** "The DB constraint guarantees it", said without checking the schema.
- **Evidence:** CommonOperations.java:380-392,452; ConsumerTransactionEntity.java:22-24; cfg/services-bom-consumer.yml:317; ddl/ConsumerTransactionDataTables.sql (only `EVENT_BOM_DATA`); S/soa/operations/ApplyMarkupOperation.java:42; impl.cxx:81-95; SM.cxx:208

#### Q7. What ordering is guaranteed, and what happens if PCM sends events out of order?  `[deep]`
- **What they're probing:** Scoping ordering correctly: partition, key, topic.
- **Strong answer:** Within one partition, processing is strictly sequential: one pod, one thread, one record per poll. The Kafka key is the BPP id. Teamcenter sets key = BPP id, replies reuse the incoming key, and Bom-category BPP numbers are read from the key. So order holds per BPP within one topic.

  Ordering is **not** guaranteed:
  - across topics (they run in separate pods);
  - after a business failure (it's committed, so later events for that BPP still run);
  - during a manual reprocess (`@Async`, no precedence check);
  - across the assemblies of one apply-markup (they're iterated from a `HashMap`).

  Nothing re-sequences events. If finalize arrives before apply-markup, finalize fails (markup still Open), apply-markup runs, and the user has to finalize again. `event-precedence` only guards auto-retry.
- **Follow-up they'll ask:** "What if you add partitions?" → The key-to-partition mapping changes. Drain in-flight BPPs first, or accept reordering during the switch.
- **Red flag to avoid:** "Kafka guarantees ordering", without saying "per partition".
- **Evidence:** SM.cxx:217; KafkaBomConsumer.java:222,500; CommonOperations.java:313-327,435; ConsumerOperations.java:610-626; cfg/services-bom-consumer.yml:30,54,62

#### Q8. There's no DLQ. What happens to (a) a non-JSON message, (b) an unknown event type, (c) valid JSON that Teamcenter rejects?  `[deep]`
- **What they're probing:** How poison messages are handled, based on the code rather than assumptions.
- **Strong answer:**
  - **(a) Non-JSON:** `getBomMessage` throws `MessageFormatException`, sends a notification, then tries to log the failure using a `ConsumerTransactionEntity` that was never created. By my reading that throws a NullPointerException inside `logConsumerTransaction`. The generic catch retries it with 20, 40 and 80 second sleeps, then `commit(true)` skips the message. The result is a stall of about 140 seconds and no audit row.
  - **(b) Unknown event type:** `isValidTransaction` returns false, so the message is committed with only a log line. For example, `ecn-issued` is routed by services-bom but isn't in the consumer's event list.
  - **(c) Rejected by Teamcenter:** FAILURE row, committed. Oracle acts as a pseudo-DLQ, but it stores no payload.
- **Follow-up they'll ask:** "What would you add?" → A dead-letter topic holding the original bytes and headers, parking by BPP, a replay tool, and an alert on dead-letter depth.
- **Red flag to avoid:** "Bad messages go to a DLQ."
- **Evidence:** KafkaBomConsumer.java:551-565,158-161; ConsumerOperations.java:407-412,724-734; CommonOperations.java:189-212; S/../resources/application.yml:81 vs cfg/services-bom-consumer.yml:123-160; ConsumerTransactionEntity.java:31-80

#### Q9. Auto-retry, manual reprocess and bypass: how do they differ, and what's risky about each?  `[intermediate]`
- **What they're probing:** Operational controls and their side effects.
- **Strong answer:**
  - **Auto-retry:** a 60-second scheduler picks FAILURE rows with fewer than 3 retries. The delay grows exponentially from 30 seconds to a 15-minute cap, and the retention window is 7 days. It skips the retry if a higher-precedence event for the same BPP has arrived since. It's off today: `consumer-retry-active` and every `retry-required` are false.
  - **Manual:** `POST /admin/process` runs asynchronously. It re-reads Kafka by offset, checks the eventId still matches, and retries FAILURE or IN_PROCESS rows. It never moves the offset and has no precedence check, so it can reorder a BPP.
  - **Bypass:** `PUT /bypass-validate-partslist` marks the transaction BYPASS. It's only allowed for finalize on the processed topic or for ecn-approved. The next `/process` sends `bypass=true`, and validate-partslist returns Success without comparing.
- **Follow-up they'll ask:** "Who bypassed it, and why?" → That isn't recorded. There's one shared Basic-auth ADMIN user and a status flag. I'd add the operator's identity and a reason.
- **Red flag to avoid:** "Bypass skips Teamcenter entirely."
- **Evidence:** C/schedulers/BomConsumerRetryScheduler.java:25-39; KafkaBomConsumer.java:165-220,222-286,828-836; CommonOperations.java:572-583,819-838; BomConsumerController.java:60-76,148-176; S/soa/operations/ValidatePartslistOperation.java:32-45; cfg/services-bom-consumer.yml:26,35-36

#### Q10. What is the connection-pool discriminator, why reserve and release it in `finally`, and what can still go wrong?  `[deep]`
- **What they're probing:** Teamcenter SOA session mechanics and exception handling in `finally`.
- **Strong answer:** For every request, services-bom:
  1. POSTs to the connection-pool service (pool "BomService") to get a discriminator;
  2. opens a new SOA `Connection` and logs in with it, so Teamcenter's pool manager pins the session to one tcserver;
  3. DELETEs the reservation in `finally`.

  That caps concurrent Teamcenter sessions and frees them on errors. What still goes wrong:
  - **(1) Exception masking:** `releaseConnection` wraps any failure in `ConnectionPoolException`. Thrown from `finally`, it replaces the original exception, so a transient login failure (60000) can come back as 60003 and be committed.
  - **(2) Leaks:** a pod killed mid-call keeps its reservation until the pool's own timeout.
  - **(3) No logout:** `logout()` exists but is never called.
- **Follow-up they'll ask:** "What does a login per event cost?" → A reserve, a login and a release on every call. apply-markup calls services-bom once per assembly, so one event costs N logins.
- **Red flag to avoid:** "A discriminator is a JDBC connection."
- **Evidence:** EventOperation.java:79-135,143-151; S/services/ConnectionPoolService.java:43-87,89-133; S/soa/operations/EventOperationSession.java:27-32,38-60; ConsumerOperations.java:240-262

#### Q11. "We need HA. Set `replicaCount: 2` on each partition pod." Good idea? How do you scale instead?  `[trap]`
- **What they're probing:** Whether you understand single-owner partition consumption without group management.
- **Strong answer:** No. Both replicas would read the same `EVENT_CONSUMER` row and the same offset. The dedupe is check-then-insert, so both can pass. Even if Oracle has the unique key, the losing insert retries, gives up, and the failure is swallowed by `startConsumerTransaction`, so processing still continues. That means Teamcenter is called twice, for example two finalize workflows. `/status` and `/process` would also land on a random pod.
  - **HA today** is one replica that restarts quickly; all state is in Oracle.
  - **For throughput,** add partitions and pods, each with its own `partition-N` profile.
  - **The real ceiling** is the Teamcenter server pool, plus synchronous calls that can last up to 2 hours.
- **Follow-up they'll ask:** "And if we still want 2 replicas?" → Leader election around the poller (Kubernetes Lease or ShedLock), or a real consumer group.
- **Red flag to avoid:** "Kafka rebalances them automatically."
- **Evidence:** cfg/k8s/app-tc-bom-consumer-bpp-ebom-changes-p0-prod.yaml:17; ConsumerOperations.java:72-92; KafkaBomConsumer.java:142-149,589-598; cfg/services-bom-consumer.yml:117,193,253

#### Q12. "Show me consumer lag, and a trace for one event end to end." What can you actually show?  `[trap]`
- **What they're probing:** Observability you can really demonstrate.
- **Strong answer:** There's no Kafka-side lag. Offsets live only in Oracle and the proxy's commit methods are never called, so broker lag dashboards are meaningless for this group (unless the proxy commits automatically; check that). Real lag is the topic's end offset minus `EVENT_CONSUMER.OFFSET`, and nothing exports it. What does exist:
  - per-event status, retry count and message in Oracle;
  - `POST /transactions/monitor-report`;
  - `GET /status` (an in-memory flag per pod);
  - e-mails;
  - Zipkin at 100% sampling. But consumer → services-bom spans have only been linked since a teammate's fix in September 2026. The Kafka hop carries no trace context, so you correlate by eventId.
- **Follow-up they'll ask:** "What alerts would you add first?" → IN_PROCESS rows older than N minutes, FAILURE rate per event type, and an offset that isn't moving while the topic grows.
- **Red flag to avoid:** "Grafana shows the Kafka lag."
- **Evidence:** KafkaProxyService.java:40,127 (no callers); BomConsumerController.java:128-146,179; cfg/application.yml:20-26; C/configs/RestTemplateConfig.java:17-55; commit 99faf26

---

### (b) Your Spring Boot 3 migration

#### Q13. Walk me through your Spring Boot 2 → 3 migration. What changed, in what order, and what did you ship?  `[basic]`
- **What they're probing:** Whether your description of your own work is precise and honest.
- **Strong answer:** Eight commits plus one merge (`7e3e5f7`) on `feature/2406`, 7 Jan – 5 Feb 2026. Merged through PR #229 (#236 was a teammate's k8s commit) and shipped in the v2.0.0 team release.
  - **`7ec4561` (core):**
    - parent 2.1.2 → 3.0.0 (Boot 3, Spring 6, Hibernate 6, Security 6, Java 17);
    - `jakarta.persistence` in 3 entities, `jakarta.mail`, `thymeleaf-spring6`;
    - `java.util.Base64` instead of Tomcat's internal Base64;
    - `SecurityFilterChain` instead of `WebSecurityConfigurerAdapter`;
    - pinned ojdbc8 and git-commit-id-plugin;
    - version 1.7.0 → 2.0.0.
  - **`9062721`, `19a1f2b`:** profile keys.
  - **`d2dbe70`, `77129ce`:** the CI changes (rhel8 agent, JaCoCo, Docker build).
  - **`c453c61`:** Sonar fixes, including the matcher path.
  - **`8804217`:** CSRF.
  - **`3f16a17`:** Teamcenter 2406 profiles and the actuator `access` syntax.

  I didn't write the business logic.
- **Follow-up they'll ask:** "Why is the biggest change called 'Initial commit'?" → A poor message; I'd write a descriptive commit with a body.
- **Red flag to avoid:** Claiming you designed the consumer or services-bom.
- **Evidence:** `git log --author=270003853`; 7ec4561 (project.properties); pom.xml:19-24

#### Q14. Jakarta, Thymeleaf, Jakarta Mail and Base64: for each change, what breaks if you skip it?  `[intermediate]`
- **What they're probing:** Whether you know why each change was needed, not just that you made it.
- **Strong answer:**
  - **Entity imports:** Boot 3 is on Jakarta EE 9+. Without the change, the code doesn't compile against Hibernate 6. Any leftover `javax.persistence` annotations are ignored, so startup fails with "Not a managed type".
  - **Mail:** `JavaMailSender.createMimeMessage()` now returns `jakarta.mail.internet.MimeMessage`, so the old import is a compile error.
  - **Thymeleaf:** `thymeleaf-spring5` is built for Spring 5 and fails at runtime on Spring 6; you need `thymeleaf-spring6`.
  - **Base64:** Tomcat's `org.apache.tomcat.util.codec.binary.Base64` is internal to the container. `Base64.getEncoder()` produces identical header bytes (standard alphabet, padded, no line breaks). I kept ISO-8859-1.
- **Follow-up they'll ask:** "Why pin ojdbc8 and git-commit-id?" → The new parent stopped managing those coordinates. Boot 3 manages `io.github.git-commit-id` instead. Moving to the managed `ojdbc11` would be better.
- **Red flag to avoid:** "I did search-and-replace and it compiled."
- **Evidence:** 7ec4561; C/configs/HttpHeadersConfig.java:32,42,52,63; pom.xml:49-50,63,89-90

#### Q15. Explain your `SecurityFilterChain` line by line. Why `/actuator/**` permitAll and `anyRequest().authenticated()`?  `[intermediate]`
- **What they're probing:** Spring Security 6 semantics, not just syntax.
- **Strong answer:**
  - **Configuration style:** Security 6 removed the adapter, so configuration is a `@Bean SecurityFilterChain` using the lambda DSL. `authorizeHttpRequests` and `requestMatchers` (based on `AuthorizationManager`) replace `authorizeRequests` and `antMatchers`.
  - **Old vs new rules:** the old rules protected only `/api/app/tc/v1/bom/**`; everything else was open. In 6.x, requests that match no rule are denied, and authorization applies to every dispatch type, including ERROR.
  - **What I added:** an explicit `anyRequest().authenticated()`. Actuator stays open for probes and Spring Boot Admin. Admin paths require ADMIN over HTTP Basic.
  - **AuthenticationManager:** it's now its own bean, using BCrypt.
- **Follow-up they'll ask:** "You put `@Configuration` on `UserDetailsServiceConfig` and also return it from a `@Bean`. How many UserDetailsService beans are there?" → Two. That's redundant and turns off Security's automatic wiring for a single user service. It works only because of the explicit `AuthenticationManager`. Keep one.
- **Red flag to avoid:** Not knowing that unmatched requests are denied by default.
- **Evidence:** 7ec4561 (old `configure()`); C/configs/ServiceSecurityConfig.java:18-47; C/configs/UserDetailsServiceConfig.java:14; c453c61

#### Q16. "You disabled CSRF because Spring Security 6 started enforcing it by default." Correct?  `[trap]`
- **What they're probing:** Whether you'll own a regression you introduced.
- **Strong answer:** No. CSRF has been on by default in Java config since Spring Security 4, and the Boot 2 config already had `.csrf().disable()`.
  1. `7ec4561` replaced that with `ignoringRequestMatchers("/api/data/tc/v1/**")`, a path this service doesn't serve. So CSRF was active on the real admin API, and the POST/PUT endpoints returned 403.
  2. `c453c61` fixed the path.
  3. `8804217` went back to `disable()`, matching the old behaviour.

  It was my regression and my fix, not a framework change. What did change in 6.x is how tokens are handled: they're loaded lazily and XOR-masked.
- **Follow-up they'll ask:** "What test would have caught it?" → A `@WebMvcTest` with spring-security-test: an authenticated POST with no token, expecting 200.
- **Red flag to avoid:** Repeating "Security 6 turned CSRF on". The diff proves otherwise.
- **Evidence:** 7ec4561 (removed `.and().csrf().disable()`), c453c61, 8804217; ServiceSecurityConfig.java:45

#### Q17. "Basic auth uses no cookies, so CSRF can't happen." Agree?  `[deep]`
- **What they're probing:** Whether you understand the CSRF trade-off at a deeper level.
- **Strong answer:** Only partly.
  - Browsers cache Basic credentials and attach them automatically, including to cross-site form posts. SameSite doesn't help, because they aren't cookies.
  - These admin endpoints take query parameters, so a plain HTML form could `POST /status/false` (which stops a consumer) or `POST /process?...` if an admin had logged in from that browser.
  - The PUT bypass needs `fetch`, so the CORS preflight blocks it.

  Disabling CSRF is acceptable only because the callers are Postman and scripts, and you should say that explicitly. The real fix is bearer tokens (OAuth2), which browsers don't attach automatically. Alternatives: keep CSRF and require a custom header, or restrict the admin route.
- **Follow-up they'll ask:** "What else does turning CSRF off expose?" → POSTs to actuator endpoints (Q18).
- **Red flag to avoid:** "It's a stateless API, so CSRF is irrelevant", with no qualification.
- **Evidence:** BomConsumerController.java:60-64,138-146,148-152; ServiceSecurityConfig.java:41-45

#### Q18. Actuator has `include: "*"`, `shutdown`/`logfile` set to `UNRESTRICTED`, `/actuator/**` permitAll and CSRF off. What's the risk, and what did *you* change?  `[deep]`
- **What they're probing:** Owning a security risk you carried forward.
- **Strong answer:** `3f16a17` was a straight rename: Boot 3.4 replaced `enabled: true` with `access`. The exposure predates me, but I carried it forward, so I own it. In dev, qa and prod, actuator runs on port 8081 under the same filter chain. Anyone who can reach that port without logging in can:
  - `POST /shutdown`, killing a consumer mid-event and leaving the row IN_PROCESS;
  - `GET /heapdump`, which contains decrypted secrets;
  - read `/logfile`, which includes request bodies logged at INFO;
  - change log levels through `/loggers`.

  `/env` values are masked by default in Boot 3. **Fix:** expose only health and info, set shutdown to `none`, put the rest behind ADMIN, and add a NetworkPolicy for port 8081.
- **Follow-up they'll ask:** "Why not just remove the permitAll?" → Probes would get 401. Explicitly permit `/actuator/health/**` instead.
- **Red flag to avoid:** "Port 8081 isn't exposed, so it's safe."
- **Evidence:** cfg/application.yml:20-41,67,85,103; ServiceSecurityConfig.java:41,45; 3f16a17; C/services/BomService.java:51

#### Q19. Why did every `spring.profiles:` key have to go, and what does `access: UNRESTRICTED` tell you about the Boot version?  `[intermediate]`
- **What they're probing:** Config-data mechanics, and checking assumptions.
- **Strong answer:** `spring.profiles` inside a YAML document has been deprecated since Boot 2.4, replaced by `spring.config.activate.on-profile`. Boot 3 refuses to start if it's present (`InvalidConfigDataPropertyException`).
  - This service has about 20 profile documents per topic, partition and environment. Pods combine them, e.g. `events-plm-bpp-ebom-changes,partition-zero`. One leftover key breaks every pod.
  - I converted them in `9062721` and removed the rest in `19a1f2b`.
  - The `management.endpoint.*.access` key only exists from Boot 3.4, so GE's parent must resolve to Boot 3.4 or later. Confirm that with `mvn help:effective-pom` rather than assuming it.
- **Follow-up they'll ask:** "How do you combine conditions?" → Profile expressions, e.g. `on-profile: "aero & dev"`. Later documents override earlier ones.
- **Red flag to avoid:** Not knowing that Boot 3 fails at startup on the old key.
- **Evidence:** 9062721, 19a1f2b; cfg/services-bom-consumer.yml:42,123,199; cfg/application.yml:34,40

#### Q20. Hibernate 6 / Jakarta Persistence: what changed for these entities and the Oracle config, and how do you know it's still correct?  `[deep]`
- **What they're probing:** ORM migration depth.
- **Strong answer:**
  - **Dialect:** Hibernate 6 deprecates version-specific dialects, and `OracleDialect` detects the database version itself. In `c453c61` I replaced `Oracle12cDialect` in dev, qa and prod; the property could be dropped entirely.
  - **Entities:** they use `jakarta.persistence` now. `@GenericGenerator(UUIDGenerator, CustomVersionOneStrategy)` still works but is the old style. The modern form is `@UuidGenerator(style = TIME)` or `GenerationType.UUID`.
  - **Safety net:** `ddl-auto: validate` checks tables, columns and types against Oracle at startup, which works as a free mapping test. It doesn't check unique constraints. Hibernate 6's stricter query parser also re-checks every `@Query` at startup.
- **Follow-up they'll ask:** "Any auto-generated numeric IDs?" → No. All three entities use UUIDs, so Hibernate 6's new sequence naming doesn't affect them.
- **Red flag to avoid:** "Hibernate 6 is just a version bump."
- **Evidence:** c453c61; cfg/services-bom-consumer.yml:315,317,379,443; ConsumerTransactionEntity.java:22-30; C/entities/ConsumerEntity.java:13-23

#### Q21. Java 17 baseline, JaCoCo 0.8.14, Jenkins. And what was your test coverage after the migration?  `[trap]`
- **What they're probing:** Honesty about testing.
- **Strong answer:**
  - **Why the upgrades:** Boot 3 requires Java 17. JaCoCo 0.8.6 predates support for Java 17 class files, so I moved to 0.8.14 and switched the CI agent to `rhel8`.
  - **Coverage:** effectively zero. Surefire has `skipTests=true`, set by a teammate in 2023, and the only test is a `@SpringBootTest` that needs Oracle and the config server.
  - **What validated the migration:** the build, the Sonar scan, booting against Oracle with `validate`, a dev deployment, and exercising the admin endpoints. The CSRF 403 sequence shows that's how problems surfaced.

  Claim only the checks you actually ran.
- **Follow-up they'll ask:** "What does `test: true` do?" → It's a shared-library flag you set in `77129ce`. A teammate later replaced it with `springBootVersion: "3.x.x"` in `91953fa`. Know exactly what each one does.
- **Red flag to avoid:** Quoting a coverage number.
- **Evidence:** d2dbe70, 77129ce, 91953fa, 1633a19; pom.xml:120-121,139-142; CommonOperationsTest.java:26; Jenkinsfile:13,45-59

#### Q22. After your migration, did Zipkin show a single trace from the consumer into services-bom?  `[trap]`
- **What they're probing:** Whether you know Boot 3's observability changes and will admit a gap.
- **Strong answer:** No, and I missed it.
  - Boot 3 dropped Sleuth; tracing now goes through Micrometer Observation, and our config only sets the sampling rate and the Zipkin endpoint.
  - Automatic instrumentation only covers RestTemplates built with `RestTemplateBuilder`. This service builds four of them with `new RestTemplate(factory)`, so no trace headers reached services-bom or the proxy.
  - A teammate fixed it in September 2026 (`99faf26`) by setting an `ObservationRegistry` on each template.

  Lesson: a migration checklist needs an end-to-end trace check, not just "it starts".
- **Follow-up they'll ask:** "What about the Kafka hop?" → The proxy's message model has no headers, so you can only correlate by eventId.
- **Red flag to avoid:** "Tracing just worked after the upgrade."
- **Evidence:** RestTemplateConfig.java:17-55; commit 99faf26; cfg/application.yml:20-26

#### Q23. Why bump to 2.0.0 rather than 1.8.0, and what's your rollback plan?  `[deep]`
- **What they're probing:** Versioning judgement and release safety.
- **Strong answer:** A major version, because the runtime contract broke even though the REST and Kafka contracts didn't: the Java 17 image, Jakarta, new config keys, and different security behaviour (every non-actuator path now needs authentication). It also leaves room for a 1.x hotfix line.

  **Rollback:**
  - Redeploy the 1.7.x image through GitOps.
  - The database is safe: no schema change, and offsets and dedupe rows are compatible.
  - The catch is config. `3f16a17` renamed the `corp-dev` profile to `aero-dev-govglobal`, so the old image, still started with `corp,corp-dev`, would lose its datasource override. Roll back the config and `deployments.yaml` together, and stop polling first with `POST /status/false`.
- **Follow-up they'll ask:** "Did you ever run a rollback?" → Answer truthfully. If not, say it was planned but not exercised.
- **Red flag to avoid:** "Just redeploy the old image."
- **Evidence:** 7ec4561 (project.properties 1.7.0 → 2.0.0); 3f16a17; Jenkinsfile:62-71; BomConsumerController.java:138-146; tag v2.0.0 (8075e85)

#### Q24. What would you do differently on this migration?  `[intermediate]`
- **What they're probing:** Self-critique backed by evidence.
- **Strong answer:**
  1. Don't merge a SNAPSHOT parent or the `-develop` CI library. `d2dbe70` did both, and teammates restored RELEASE (`9ba431d`) and the stable library (`91953fa`).
  2. Write security slice tests first: 401, 403 and 200 for each path.
  3. Lock down actuator in the same PR.
  4. Add an end-to-end trace check.
  5. Use OpenRewrite's Boot 3 recipe for the mechanical edits, and keep commits small with clear messages.
  6. Remove the duplicate UserDetailsService bean, and stop BCrypt-encoding the stored password on every request.
  7. Bring tests back with Oracle in Testcontainers.
- **Follow-up they'll ask:** "Why does BCrypt on every request matter?" → Each Basic-auth call pays for an encode plus a match, about twice the BCrypt cost, for no security gain.
- **Red flag to avoid:** "Nothing. It shipped."
- **Evidence:** d2dbe70, 9ba431d, 91953fa, 99faf26; UserDetailsServiceConfig.java:14,26; pom.xml:139-142

---

### (c) System-design follow-ups

#### Q25. Redesign the consumer with Spring for Apache Kafka. What changes, and what's hardest?  `[deep]`
- **What they're probing:** Native-client design, plus the long-processing problem.
- **Strong answer:**
  - **Consumption:** `@KafkaListener` on group `teamcenter-bom-group`, with concurrency equal to the number of partitions. That gives replicas, rebalancing, cooperative-sticky assignment, and static membership via StatefulSet pod names.
  - **Offsets:** commit per record (`AckMode.RECORD`). Or keep Oracle as the source of truth: seek to the stored offset on partition assignment (`ConsumerSeekAware`), and save offset, status and outbox in one JDBC transaction.
  - **Errors:** `DefaultErrorHandler` with back-off; `BomServiceException` is non-retryable and goes to the dead-letter publisher.
  - **Hardest part:** Teamcenter calls can take up to 2 hours, far beyond `max.poll.interval.ms`. Either pause the partition, process asynchronously, then resume, or make services-bom asynchronous (202 now, completion event later).
- **Follow-up they'll ask:** "What if the platform only allows the REST proxy?" → Keep the proxy but adopt the same patterns: outbox, dead-letter topic, circuit breaker.
- **Red flag to avoid:** Ignoring `max.poll.interval.ms`.
- **Evidence:** cfg/services-bom-consumer.yml:117,193,253; KafkaProxyService.java

#### Q26. Apply the outbox pattern. Where exactly is it needed?  `[deep]`
- **What they're probing:** The dual-write problem, in this specific flow.
- **Strong answer:** In two places.
  - **(1) Consumer:** today it calls Teamcenter, publishes the reply through the proxy, then saves the offset. If publishing fails, the status becomes FAILURE but the offset still moves, so the reply is lost. Instead, use one Oracle transaction to update the status, insert an `OUTBOX` row (response id, BPP key, topic, payload) and advance `EVENT_CONSUMER`. A relay publishes with retries, using `SELECT … FOR UPDATE SKIP LOCKED` or Debezium, and PCM de-duplicates by id.
  - **(2) Teamcenter:** its workflow handler POSTs to the proxy synchronously, so a proxy outage fails the workflow. Use a Teamcenter-side outbox there too.

  Also store the incoming payload, so replay no longer depends on Kafka retention.
- **Follow-up they'll ask:** "Does an outbox give PCM exactly-once?" → No. Publishing is at-least-once, so PCM must de-duplicate.
- **Red flag to avoid:** "Just add `@Transactional`." The proxy isn't transactional.
- **Evidence:** KafkaBomConsumer.java:323-326,398-406,481-512; C/services/ProducerService.java:26-45; SM.cxx:149-256

#### Q27. Design a proper DLQ without breaking per-BPP ordering.  `[deep]`
- **What they're probing:** The tension between DLQs and ordering.
- **Strong answer:**
  - **Classify first.** Transient errors (login, connect, pool exhausted, timeouts) are retried in place or trip the circuit breaker. Deterministic errors go to a dead-letter topic.
  - **The dead-letter record** keeps the original bytes and key, plus headers: source topic, partition, offset, eventId, BPP, exception, attempt count and time of first failure.
  - **Ordering:** non-blocking retry topics would reorder a BPP's events, so park by key instead. When BPP X is dead-lettered, add it to `PARKED_KEYS`. Later events for X are diverted until an operator fixes the data, replays them in their original order, and un-parks X.
  - **Operations:** alert on dead-letter depth and age, not one e-mail per event, and keep the dead-letter topic longer than the source topic.
- **Follow-up they'll ask:** "What about validate-partslist sync failures?" → Those are business outcomes, not poison messages. Keep the FAILURE plus bypass/reprocess workflow.
- **Red flag to avoid:** `@RetryableTopic` with no answer for ordering.
- **Evidence:** KafkaBomConsumer.java:314-319,551-565; cfg/services-bom-consumer.yml:54,62

#### Q28. Add a circuit breaker for Teamcenter. What trips it, and what does the consumer do while it's open?  `[deep]`
- **What they're probing:** Resilience4j design that fits this poller.
- **Strong answer:**
  - **Where:** a Resilience4j `CircuitBreaker` around the services-bom call.
  - **What counts:** only infrastructure failures (code 60000, connection refused, pool errors, timeouts); ignore `BomServiceException`. For example, a window of 10 calls and a 50% failure rate opens it for 60 seconds, then 1–2 trial calls.
  - **While open:** stop polling (the same flag `POST /status/false` sets) instead of parking every event as FAILURE, and send one alert, not N e-mails.
  - **Also:** replace the `Thread.sleep` back-off with the breaker, and use per-operation time limits instead of read timeouts of 45 minutes to 2 hours.

  When it closes, the backlog drains in order. apply-markup replays are safe.
- **Follow-up they'll ask:** "Per pod or global?" → Per pod is fine, because every pod sees the same Teamcenter.
- **Red flag to avoid:** A breaker that also opens on business errors.
- **Evidence:** CommonOperations.java:72-91; BomConsumerScheduler.java:21-36; cfg/services-bom-consumer.yml:117,193,253; EventController.java:60-75

#### Q29. Where would you rate-limit or bulkhead, and why?  `[deep]`
- **What they're probing:** Whether you protect the actual scarce resource.
- **Strong answer:** The scarce resource is the Teamcenter server pool behind the connection-pool service. It's shared by the consumer pods, the on-demand REST endpoints, and manual async reprocesses running on Boot's default executor.
  1. A semaphore bulkhead in services-bom sized to the pool. Treat "pool exhausted" as retryable; today it becomes 60003 and is committed.
  2. A bounded executor for `/process`, at most one per partition.
  3. Per-client limits on the REST endpoints, at the ingress or with Bucket4j.
  4. One Teamcenter session per event, not one login per assembly.

  For the main flow, Kafka's pull model already provides backpressure.
- **Follow-up they'll ask:** "What about a global limit across pods?" → Let the pool service act as the global token bucket, and have pods back off when it refuses.
- **Red flag to avoid:** Rate-limiting Kafka consumption while ignoring the Teamcenter pool.
- **Evidence:** ConnectionPoolService.java:43-87; EventController.java:73-75; BomConsumerController.java:60-76,118; ConsumerOperations.java:240-262

#### Q30. Contract testing: which contracts exist here, and how would you test them?  `[deep]`
- **What they're probing:** Spotting the implicit contracts, including the error codes.
- **Strong answer:** There are four.
  1. **PCM → Kafka envelope:** `id, schemaVersion, eventType, source, time, dataContentType, data`.
  2. **Consumer → services-bom:** `POST /event/{bypass}`, including error codes 60000–60003. Those codes decide commit versus no-commit, so they're part of the contract.
  3. **Teamcenter → Kafka envelope:** built in C++ by string replacement, with no JSON escaping of `data`.
  4. **Consumer → PCM replies:** including validate-partslist.

  **Tests:** Pact message contracts for the Kafka payloads; Pact HTTP or Spring Cloud Contract for services-bom, run in both pipelines with a `can-i-deploy` gate; JSON Schema versioned by `schemaVersion`; a golden-file test for the C++ template. The key provider test: a Teamcenter login failure must return 60000.
- **Follow-up they'll ask:** "PCM adds one field to the envelope tomorrow. What happens?" → `KafkaBomMessage` has no `ignoreUnknown`, and parsing uses a plain `new ObjectMapper()`, which fails on unknown fields. Every event would then fail parsing and be skipped (the Q8 path). A tolerant reader plus contract tests prevents that.
- **Red flag to avoid:** "Integration tests in dev cover it."
- **Evidence:** EventController.java:44-76; C/services/BomService.java:63-90; SM.cxx:158-159,208-217; C/models/KafkaBomMessage.java:8-25; ConsumerOperations.java:582

---

## 6.5 Scrutiny round 3: GenAI / ML engineer on the hackathon agent (30 questions)

**How to read this**
- Paths are relative to `PRojects\2026_Hackathon_PCM_TC_Remediation\` unless they start with `B9/`, which means `PRojects\BOM9\`.
- `NI/` means `neo4j-ingestion/src/main/java/com/gea/hackathon/`.
- Every claim below was checked in the code. All credentials, account ids, IPs, part numbers and tcIds are left out.
- **Correction to the brief:** git shows all 10 commits by one other GE engineer, dated 2026-07-22 → 07-23, plus a fix on 09-18. The build journal covers 07-20 → 07-23. Id 270003853 has 0 commits in that repo.

---

#### Q1. Why use AI here at all, and why only one LLM call?  `[basic]`
- **What they're probing:** Whether you can separate the deterministic work from the judgment work.
- **Strong answer:** Most of the triage is deterministic, so the design does it in code:
  - extract the bppRef, failed assemblies and `prop [expected->current]` mismatches;
  - look the parts up in Oracle;
  - search the code.

  The single LLM call is used only for the fuzzy part: weighing mixed evidence (recurrence pattern, TC state, code hits, consumption signals) into a bucket, with an explanation an engineer can check. That split means facts never depend on the model, and the guardrail can stop before any LLM spend. One caveat: the prompt itself spells out the "same partRef recurring → data" rule, so a plain rule could classify the main case. The LLM adds the explanation and handles the long tail.
- **Follow-up they'll ask:** "So could you drop the LLM?" → For known comparator messages, yes. Keep it for unknown patterns and for the written explanation.
- **Red flag to avoid:** "The agent reasons over the logs" without naming which steps are deterministic.
- **Evidence:** backend/agent.py:44, 107-144; backend/kibana_parser.py:159-168

#### Q2. Why advisory-only, and how is "read-only" actually enforced?  `[intermediate]`
- **What they're probing:** Whether you can tell a policy apart from the control that enforces it.
- **Strong answer:** It's advisory because the target is production engine-BOM data: a wrong automatic write does a lot of damage, and the model's confidence isn't calibrated. Today read-only is enforced three ways:
  - the prompt forbids proposing writes;
  - the pipeline has no write tools;
  - the Oracle SQL is fixed, parameterised SELECTs.

  That's enforcement by convention, not by privilege. The documented DSN example uses the schema-owner account, and `run_sql.py` only checks the first keyword. For production I'd use a dedicated read-only DB user (or a replica) with SELECT on a few tables. Any fix would be a human-approved call to the existing admin endpoints.
- **Follow-up they'll ask:** "Where does the human approval go?" → Between the diagnosis and any reprocess or bypass call. In LangGraph that's an interrupt.
- **Red flag to avoid:** "It's read-only because the prompt says so."
- **Evidence:** backend/agent.py:38-39; backend/tc_query.py:19-25, 73, 76; .claude/skills/tc-query/SKILL.md:17-18, 22-23; tcSchema/run_sql.py:33; tcSchema/extract_schema.py:20

#### Q3. Walk me through the architecture end to end.  `[basic]`
- **What they're probing:** A crisp, accurate mental model, not the aspirational docs.
- **Strong answer:**
  - **Offline:** a Java 17 jar fills Neo4j with:
    - the Teamcenter data-model graph (BMIDE XMLs plus the full XSD);
    - 4,616 function-level code chunks from 4 repos, embedded with Titan V2 (1024-d, cosine index);
    - the links between them: `REFERENCES_TYPE` and a heuristic `CALLS` graph.
  - **Online:** one FastAPI generator runs these steps:
    1. Deterministic Kibana parse (strict JSON, then regex fallback) and the insufficient-input guardrail.
    2. Live read-only Oracle lookups of both sides of each mismatch, plus a check that the bppRef exists.
    3. Syslog search: a stub that always reports "skipped".
    4. Vector top-6 search plus a type-ancestry query.
    5. One structured call to Claude Sonnet 4.5: a 4-bucket diagnosis with a scored top 3.
    6. Build the trace, write the audit log, stream progress over SSE.
- **Follow-up they'll ask:** "What's the contract between Java and Python?" → Neo4j itself: labels, the index name and the embedding model id.
- **Red flag to avoid:** Describing the LangGraph4j design in CLAUDE.md as what actually runs.
- **Evidence:** backend/agent.py:103-202, 132; NI/CodeChunkIngestion.java:157-166; backend/app.py:95-112; config.py:26-28; log/2026-07-21.md:11

#### Q4. Which parts of this did *you* build?  `[basic]`
- **What they're probing:** Honesty about authorship (check 1 of 3).
- **Strong answer:** None of the hackathon repo. `git shortlog` shows all 10 commits by one other GE engineer. It was his individual AI SummerSlam entry, built with Claude Code, and I have zero commits there. What I can stand behind is the analysis:
  - I read every file;
  - I ran the parser on the committed sample and its corrupted copy;
  - I traced the production path it reasons about through the BOM9 and services repos;
  - I found where the code and the docs diverge.

  My own shipped work is next door, in services-bom-consumer: the Kafka-proxy consumer, which is exactly the "middleware" bucket. I made its Spring Boot 3 / Security 6 migration commits, merged through PR #229 (#236 was a teammate's k8s follow-up).
- **Follow-up they'll ask:** "Then why is it on your CV?" → It shouldn't say "built". At most "design I studied and can critique", or list it once I've contributed with the author's agreement.
- **Red flag to avoid:** Any "we built" or "I helped" with no commit, PR or teammate to vouch for it.
- **Evidence:**
  - Hackathon repo: `git shortlog -sn --all` → 10 commits, 1 author; `git log --all --format=%ae` → 0 matches for 270003853.
  - B9/teamcenter_services-bom-consumer: commits 7ec4561, 9062721, d2dbe70, 77129ce, c453c61, 19a1f2b, 8804217, 3f16a17 (author AEROAD\270003853); merge 47f8a57 (#229, yours); 565fcfb (#236) carried only a teammate's k8s commit.

#### Q5. How does the deterministic parser work, and how does it break?  `[deep]`
- **What they're probing:** Whether you know the input format and the edge cases.
- **Strong answer:**
  - **Strict mode:** pulls out the JSON after "Event Response" with a string-aware brace scanner. It walks root → `lineChangeList` (one per assembly) → `lineChange` (one per line) wherever status is Fail, and regexes out `prop [expected->current]`.
  - **Aggregation:** groups mismatches by (property, expected, current) and ranks them by how many assemblies they recur in.
  - **Tolerant mode:** runs the regexes on the raw text.

  How it breaks:
  - Tolerant mode stops at the first `]`, but the comparator joins properties with no separator, so only the first mismatch per line survives.
  - Only the first bracket list in the root message is read, though the comparator can write up to four summary lists.
  - Messages without an arrow give zero culprits.
  - With no marker, it parses the first JSON object it finds and never reaches the fallback.
- **Follow-up they'll ask:** "How would you harden it?" → Golden-file tests per comparator message type, and read the response's `type` field.
- **Red flag to avoid:** "The LLM parses the log."
- **Evidence:** backend/kibana_parser.py:23, 30-56, 86-123, 136-145, 159-168; B9/teamcenter_plm-gateway/.../pcm/BPPChangesComparator.java:500-511, 544-556

#### Q6. Why Neo4j as both the graph and the vector store?  `[intermediate]`
- **What they're probing:** The trade-offs of a single store, and how the index works.
- **Strong answer:** One store keeps the data-model graph, the code vectors and the links between them together. A vector hit can be expanded with `OPTIONAL MATCH (node)-[:REFERENCES_TYPE]->(t)` in the same query, and there's no cross-database sync.
  - The index is `code_chunk_embedding`: 1024 dimensions, cosine, created idempotently, with a uniqueness constraint on the chunk id.
  - It's HNSW-based approximate search, which at 4.6k nodes is effectively exact.

  Trade-offs:
  - this design has no hybrid keyword search and no metadata pre-filtering;
  - the `queryNodes` procedure it calls is deprecated in current Neo4j in favour of the Cypher `SEARCH` clause, which explains the deprecation warning in the logs.
- **Follow-up they'll ask:** "When would you move to a dedicated vector DB?" → Millions of chunks, heavy filtering or hybrid search. Not at 4.6k.
- **Red flag to avoid:** Claiming the search is exact, or that Neo4j fuses vectors and graph automatically.
- **Evidence:** NI/CodeChunkIngestion.java:157-166; backend/neo4j_retriever.py:20-27; log/2026-07-22.md:44; docs/how-we-built-this.md:21; Neo4j Cypher Manual, "Vector indexes" (`queryNodes` deprecated in 2026.04)

#### Q7. "Titan's `normalize: true` is what makes cosine work, and the query side normalises the same way, right?"  `[trap]`
- **What they're probing:** Embedding fundamentals, and whether you check symmetry between ingest and query.
- **Strong answer:** Two corrections.
  1. Cosine is scale-invariant, so normalisation doesn't change cosine rankings. It matters if you switch to dot product or Euclidean distance.
  2. The query side doesn't set it. `BedrockEmbeddings` is created with only a model id, and langchain-aws then sends just `inputText`. So the query's 1024 dimensions and normalisation come from Titan V2's API defaults, while ingest sets them explicitly. It works, but the match is implicit, and `config.EMBED_DIM` is never used.

  I'd pin `dimensions=1024` on the query side, assert the vector length at startup, and record the model id and dimensions in the graph.
- **Follow-up they'll ask:** "What if someone sets the query to 512 dimensions?" → The vector query fails on the dimension mismatch with the 1024-d index.
- **Red flag to avoid:** Agreeing that normalisation is required for cosine.
- **Evidence:** NI/BedrockEmbedder.java:21-22, 45-48; backend/llm.py:34-43; backend/config.py:29-30; langchain-aws `embeddings/bedrock.py` (`normalize: bool = False`; body is `inputText` plus dimensions only if set)

#### Q8. Explain the chunking strategy and its failure modes.  `[deep]`
- **What they're probing:** Whether you understand regex chunking well enough to see what it misses.
- **Strong answer:** One chunk per function, because a function is the smallest unit of behaviour.
  - **C++:** a regex for `Class::method(`, then brace counting.
  - **Java:** a line starting with an access modifier followed by `name(`, then brace counting.
  - Leading comments and annotations are kept. A file with no match becomes one whole-file chunk.

  Failure modes I checked:
  - Braces inside strings or comments throw the count off.
  - Free C++ functions, Java constructors and package-private methods aren't matched. The fuller `FUNCTION_DEF` / `METHOD_DEF` regexes are dead code.
  - A field initialiser like `= new Foo(` can start a bogus chunk.
  - Inner-class methods get folded into the outer chunk.
  - The id is `repo:absolutePath:function`, so overloads overwrite each other through MERGE.
  - The `TEST_` skip compares against a lower-cased file name, so it never fires.
- **Follow-up they'll ask:** "What would you use instead?" → tree-sitter, or clang / JavaParser syntax trees, with ids built from the repo-relative path plus the signature.
- **Red flag to avoid:** Calling it AST-based, or ignoring id collisions.
- **Evidence:** NI/CppChunker.java:13-19, 84-99, 112-125; NI/JavaChunker.java:13-19, 94-109; NI/CodeChunk.java:13-15; NI/CodeChunkIngestion.java:190, 196-198, 235

#### Q9. How are code chunks linked to data-model types, and what's wrong with it?  `[intermediate]`
- **What they're probing:** Noise vs recall in cross-links, and whether you'd measure before fixing.
- **Strong answer:** For every chunk, each known type name of 4+ characters is tested with `content.contains(name)` and an edge is MERGEd (9,053 edges in total).
  - **Noisy:** `Item` matches inside `ItemRevision`, inside other identifiers, and in comments and log strings.
  - **Lossy:** code that handles a type through a base-class pointer, a variable, or a type string built at runtime never names it.

  I'd measure first: sample 100 edges and label them to get precision, and sample chunks known to touch a type to get recall. Then fix it:
  - match whole identifiers (word boundaries) after stripping comments and strings;
  - record an edge `kind` (declared / instantiated / string literal);
  - weight edges so a generic type like `Item` counts less than `GEA9EngPart`.
- **Follow-up they'll ask:** "Does the noise hurt today's answers?" → Barely. The linked type names are fetched at runtime and then thrown away. It would matter once `boost_types` is wired up.
- **Red flag to avoid:** Claiming the 4-character minimum solves collisions.
- **Evidence:** NI/CodeChunkIngestion.java:259-268, 279-286; docs/architecture-concerns.md:27-54; log/2026-07-21.md:11; backend/agent.py:67-68

#### Q10. How is the call graph built, and how far would you trust it?  `[deep]`
- **What they're probing:** Whether you can explain the heuristic and spot its subtle bugs.
- **Strong answer:**
  - **Build:** after all chunks exist, each body has comments and strings stripped. Three regexes extract calls: `Class::method(`, `obj.method(` / `ptr->method(`, and bare `name(`. Names are matched against the chunk function names, same language only.
  - **Confidence:** `qualified` if the qualifier equals the callee's class, `unique` if there's one candidate, otherwise `ambiguous` (skipped above 10 candidates).
  - **Result:** 39,781 edges, about 70% ambiguous.

  Two subtle issues:
  - Member-call qualifiers are variable names, so they rarely equal a class name. Those calls fall to `ambiguous` even when there's only one candidate.
  - `addCall` overwrites a strong `Class::` qualifier with a later, weaker `obj.` one, which contradicts its own comment.

  At runtime none of it is used: `calls_from` is never called.
- **Follow-up they'll ask:** "How do you get real call resolution?" → clangd with `compile_commands.json` for C++, JavaParser's symbol solver for Java.
- **Red flag to avoid:** Calling name-matching a call graph without saying so.
- **Evidence:** NI/CodeChunkIngestion.java:51-58, 333-404, 410-441; log/2026-07-21.md:15; backend/neo4j_retriever.py:88-97

#### Q11. What happens when an embedding call fails?  `[deep]`
- **What they're probing:** How you handle silent failures in an ingestion pipeline.
- **Strong answer:** `embed()` catches any exception and returns an all-zero 1024-length vector.
  - A zero vector has no direction. Neo4j's docs say a valid cosine vector needs a non-zero L2 norm, so that chunk will never come back from search, and nothing tells you.
  - The log shows one such chunk out of 4,616.
  - Our code has no retry or backoff (only the AWS SDK's defaults).
  - The 50 ms throttle lives in `embedBatch()`, which ingestion never calls.
  - Truncation assumes about 4 characters per token, which symbol-dense code can exceed.

  Fix: retry with backoff, then store `embedding = null` with a failed status, report the count at the end, and add a post-ingest check for all-zero vectors.
- **Follow-up they'll ask:** "Why not just throw?" → One bad chunk shouldn't kill a multi-hour run, but it must be recorded and retried, not hidden.
- **Red flag to avoid:** "A zero vector just ranks low."
- **Evidence:** NI/BedrockEmbedder.java:41-77, 79-102; NI/CodeChunkIngestion.java:130-133; log/2026-07-21.md:11; Neo4j Cypher Manual, "valid vector for a cosine index"

#### Q12. "So at runtime the graph steers the vector search. That's your Graph RAG?"  `[trap]`
- **What they're probing:** Whether you repeat the docs or know what the code does.
- **Strong answer:** No, and the docs overstate it. The design says graph traversal finds the failing type, then boosts code linked to it. At runtime:
  - `vector_search_code(query, k=6)` is called without `boost_types`, so the re-sort never runs;
  - the type context is hard-coded to `GEA9EngPart` for every error;
  - `code_for_type` and `calls_from` are never called;
  - the linked types the query returns are thrown away.

  So the shipped retrieval is plain vector top-6 plus a fixed type's ancestry. Even wired up, re-sorting six hits can't surface a seventh. Real steering means over-fetching (say k=50) and filtering by type, or traversing the graph first.
- **Follow-up they'll ask:** "Where would the type come from?" → From the culprit lines' tcIds → `PWORKSPACEOBJECT.POBJECT_TYPE`, or from the comparator message type.
- **Red flag to avoid:** Quoting "structured retrieval steers semantic retrieval".
- **Evidence:** backend/agent.py:67-68, 138-139; backend/neo4j_retriever.py:58-67, 77-97; docs/how-we-built-this.md:43; CLAUDE.md:60

#### Q13. What evidence actually reaches the LLM, and is retrieval asking the right question?  `[deep]`
- **What they're probing:** End-to-end grounding, not just the components.
- **Strong answer:** The search query is a template: "{transactionType} failure: {property} mismatch…".
  - `transactionType` comes from the Event Data, which is Teamcenter's `finalize-markup` event.
  - But the parsed response is a `validate-partslist` payload, produced afterwards by services-bom. Its text is written by plm-gateway's `BPPChangesComparator`.
  - So retrieval is aimed at the finalize/apply handlers (the logged run attached `ChangeManager::applyPcmMarkup`), not at the comparator.

  The model then sees only `[repo] function (file)` for six hits: no code bodies. It also gets five ancestor names; the type's properties and relations are fetched and dropped. And the TC lookup treats every mismatch value as a part id, so `count [1->2]` would look up items "1" and "2".
- **Follow-up they'll ask:** "What's the quick fix?" → Parse the response's `type`, search for the exact message string, and send the top two chunk bodies with line numbers.
- **Red flag to avoid:** Assuming RAG means the model read the code.
- **Evidence:** backend/kibana_parser.py:87, 116; backend/agent.py:66-70, 135-138; backend/tc_query.py:89-104; PCM-TCInformation.txt:31, 30453 (event type vs response type); B9/services-bom/.../ValidatePartslistOperation.java:79-94; log/2026-07-22.md:35

#### Q14. You've listed a dozen bugs. Which ones did you fix? Show me the PR.  `[intermediate]`
- **What they're probing:** Honesty about authorship (check 2 of 3), and whether you can back your claims.
- **Strong answer:** None. I have no commits or PRs in that repo. It's another engineer's named hackathon entry in a sandbox org, and changing it without him would be wrong. What I can show is how I checked each finding:
  - a line reference for every claim;
  - the parser run on the committed inputs;
  - the production code paths its evidence comes from.

  Where I only inferred something (for example, why the one zero-vector chunk failed), I call it a hypothesis. With his go-ahead, my first PRs would be small and testable:
  - a complete `requirements.txt`;
  - escaping LLM text in the UI;
  - deriving the type instead of hard-coding it;
  - a golden-file parser test.
- **Follow-up they'll ask:** "Why not fork it and fix it?" → I could, and I'd call it a fork. Claiming the original would still be false.
- **Red flag to avoid:** A vague "I helped debug it" with nothing to show.
- **Evidence:** hackathon repo `git log --all --format=%ae` → 0 matches; backend/requirements.txt:5-12; frontend/app.js:172, 175; backend/agent.py:139

#### Q15. How does `with_structured_output(Diagnosis)` work on Bedrock, and is the schema strong enough?  `[intermediate]`
- **What they're probing:** The mechanics of structured output, and the limits of schema validation.
- **Strong answer:** How it works:
  1. The Pydantic models become a JSON-schema tool.
  2. `ChatBedrockConverse` sends it through Converse's tool configuration, forcing that tool where the model supports it.
  3. Claude replies with a tool-use block, which LangChain validates into `Diagnosis`, raising on failure.

  The schema guarantees a closed set of four buckets and a score between 0 and 100. Gaps:
  - "top 3" is only a description, so the list length isn't enforced;
  - nothing checks that the overall classification matches the top cause, or that scores are ordered;
  - the score is self-reported, not calibrated.

  I'd bound the list to 1–3 items, add a validator for consistency, and try the newer `method="json_schema"` / strict mode.
- **Follow-up they'll ask:** "Why not just ask for JSON in the prompt?" → No schema enforcement, more parse failures, and no typed object for the UI.
- **Red flag to avoid:** "Pydantic constrains what the model generates."
- **Evidence:** backend/agent.py:19-32, 91-100; backend/llm.py:23-31; langchain-aws `bedrock_converse.py` `with_structured_output` (default function_calling; json_schema option)

#### Q16. Temperature 0 and three retries: what do they actually buy you?  `[deep]`
- **What they're probing:** Reliability engineering around LLM calls.
- **Strong answer:**
  - **Temperature 0** gives near-repeatable output, not guaranteed determinism, and does nothing for correctness.
  - **The retry loop** catches every exception and immediately resends the identical request, so it only helps transient glitches. It wastes up to about 3 × 17 s when the cause is deterministic:
    - output cut off at the 1,500-token limit in the middle of the tool call;
    - a schema violation the model repeats at temperature 0;
    - expired SSO credentials or access denied.

    There's also no backoff for throttling.

  Better:
  - retry only throttling and 5xx errors, with jittered backoff; fail fast on auth errors;
  - use `include_raw=True` to see the stop reason and the validation error;
  - send the validation error back once as a repair turn;
  - cap total latency.
- **Follow-up they'll ask:** "How do you detect truncation?" → Converse returns `stopReason: max_tokens`. Log it, then raise the limit or shorten the `why` text.
- **Red flag to avoid:** "Temperature 0 is deterministic, so we don't need an eval."
- **Evidence:** backend/agent.py:91-100; backend/llm.py:29-30; log/2026-07-22.md:38

#### Q17. What does the insufficient-input guardrail catch, and what does it miss?  `[intermediate]`
- **What they're probing:** Whether you can think through refusal paths.
- **Strong answer:** If the parse finds no bppRef, no culprits **and** no failed assemblies, it returns `insufficientInput` with instructions to paste the full Event Response. This happens before any Oracle, Neo4j or Bedrock call, and the UI shows only the notice. That prevents a confident diagnosis from a one-line error message.

  What it misses:
  - **Partial input.** A bppRef alone passes the AND condition, so the LLM gets a nearly empty packet, and the prompt's own rules then push it toward `middleware`.
  - **Message types it can't parse.** It can't tell "nothing parsed" from "valid input of a type we don't parse".

  I'd require at least one culprit or a recognised message type, and return a coverage score so low-evidence runs say so.
- **Follow-up they'll ask:** "Isn't refusing bad UX?" → Not when it tells the user exactly what to paste, and this one does.
- **Red flag to avoid:** Saying the guardrail lives in the prompt.
- **Evidence:** backend/agent.py:72-78, 111-125; frontend/app.js:127-135; backend/kibana_parser.py:122, 155

#### Q18. How does the prompt stop "middleware" being overused, and are the consumption signals trustworthy?  `[deep]`
- **What they're probing:** Prompt design plus the quality of the signals behind it.
- **Strong answer:** The prompt defines middleware narrowly ("no trace anywhere"), says not to over-weight it when per-line mismatches exist, and states that per-line results prove TC consumed the event. Code computes two explicit signals for the packet. The signals are weak:
  - `bpp_in_tc` swallows Oracle errors and returns "not found", so a database outage looks like "never consumed";
  - its `LIKE '%bpp%'` matches substrings of other ids, and `%` or `_` in the input act as wildcards;
  - "response present" also counts a bare top-level Fail.

  A factual signal already exists: services-bom-consumer records each event's status, retry count and message in `TC_INTEGRATION_MGMT`.
- **Follow-up they'll ask:** "How would you test a prompt change?" → Labelled cases per bucket, comparing confusion matrices before and after, especially middleware vs data.
- **Red flag to avoid:** Fixing over-classification only by adding more words to the prompt.
- **Evidence:** backend/agent.py:45, 48, 72-78; backend/tc_query.py:63-81; B9/services-bom-consumer/.../entities/ConsumerTransactionEntity.java:23, 74-80; BomDataEntity.java:19, 31, 46-52

#### Q19. "The UI shows the code the model identified as the bug, so the code cause is grounded, right?"  `[trap]`
- **What they're probing:** Whether you understand post-hoc attachment vs real grounding.
- **Strong answer:** No. The model never sees code bodies, only six function names. After the model answers, every cause classified `code` gets the top vector hit attached:
  - it comes from a templated query;
  - it's the same snippet for every code cause;
  - it's only the first 500 characters.

  "Real snippet, never invented" is true, but it means real code, not relevant code. In the logged run it was a C++ apply handler, while the mismatch text comes from the Java comparator.

  Fix: give the model numbered hits with their bodies, make it cite a hit id, validate that id, attach that chunk with file and line range, and say "no supporting code found" when nothing clears a threshold.
- **Follow-up they'll ask:** "What about the mock's validator snippet?" → It's hard-coded from `PcmMarkupDataValidator`, a different class from the one that writes the message.
- **Red flag to avoid:** Defending the snippet as proof of the root cause.
- **Evidence:** backend/agent.py:67-68, 148-154; backend/neo4j_retriever.py:26; docs/how-we-built-this.md:43; log/2026-07-22.md:35; frontend/app.js:42-56; BPPChangesComparator.java:500-511

#### Q20. What are the hallucination controls, and what does the trace panel prove?  `[intermediate]`
- **What they're probing:** An honest inventory of controls, gaps included.
- **Strong answer:** Real controls:
  - deterministic facts and the guardrail;
  - a compact, labelled evidence packet and a closed bucket rubric;
  - temperature 0 and schema validation;
  - code snippets attached by code, not written by the model.

  The "Behind the scenes" panel shows the model id, the exact SQL with bound ids, the vector query text and Cypher, the system prompt and the evidence packet. That's exactly what the model saw, so it's quick to verify.

  Gaps:
  - no raw model output, hit scores, latency or token counts;
  - its own text says "3 buckets" when there are 4;
  - nothing checks that each `why` cites facts actually in the packet.
- **Follow-up they'll ask:** "How would you check grounding automatically?" → Number the packet lines and require each cause to cite line ids. Reject causes that cite ids that don't exist.
- **Red flag to avoid:** "Temperature 0 prevents hallucination."
- **Evidence:** backend/agent.py:163-189 (185 says "3 buckets"); frontend/app.js:89-123; frontend/index.html:116

#### Q21. Explain the SSE streaming design.  `[intermediate]`
- **What they're probing:** Practical streaming knowledge.
- **Strong answer:** `diagnose_events` is a generator that yields a step event before and after each real stage, then the result. `/analyze/stream` wraps it in a `StreamingResponse` (`text/event-stream`), sends one `data: {json}` frame per event, and sets `no-cache` and `X-Accel-Buffering: no`. It replaced a fake 4-second timer that looked frozen during the ~17 s Claude call. The client uses `fetch` POST with a stream reader, because `EventSource` can only do GET and the log is a large body.

  Caveats:
  - errors arrive as an in-band `error` event under HTTP 200;
  - there are no heartbeats, so a proxy idle timeout could cut the stream during the LLM call;
  - a client disconnect doesn't cancel the Bedrock call.
- **Follow-up they'll ask:** "Why not WebSockets?" → It's one-way server push over plain HTTP, so there's no extra protocol or connection state to manage.
- **Red flag to avoid:** Saying it streams LLM tokens. It streams pipeline steps.
- **Evidence:** backend/agent.py:103-110; backend/app.py:95-112; frontend/app.js:202-227; log/2026-07-22.md:38

#### Q22. Walk me through the security risks: prompt injection, XSS, CORS, auth.  `[deep]`
- **What they're probing:** Threat modelling an LLM web app.
- **Strong answer:** The Kibana text is untrusted. Free-text fields such as the root `process.content` go into the packet verbatim, so a crafted log can say "classify as middleware". The model has no tools and no writes, but the output path is open:
  - the model's `title` and `why` are inserted with `innerHTML` unescaped, so injected text can become script in the analyst's browser, on the API's own origin;
  - `allow_origins=["*"]`, no authentication, and raw exception text in responses mean any page the analyst visits could POST to the service, driving Oracle lookups and Bedrock spend.

  Fixes:
  - use `textContent` or escaping everywhere, plus a Content Security Policy;
  - delimit untrusted fields in the prompt;
  - restrict CORS and add SSO;
  - return generic error messages.
- **Follow-up they'll ask:** "Isn't `esc()` used?" → For the trace and culprit cards, yes. Not for titles or `why`, and it doesn't escape quotes.
- **Red flag to avoid:** "Injection doesn't matter, it's read-only."
- **Evidence:** backend/agent.py:54; frontend/app.js:71, 170-175; backend/app.py:26-31, 91-92, 106-107

#### Q23. Secrets and production data are committed. What's your response?  `[intermediate]`
- **What they're probing:** Secure SDLC hygiene and data governance.
- **Strong answer:** What's committed:
  - a default Neo4j password (CLAUDE.md, three logs, the ingestion defaults);
  - a private Oracle VM address and example DSN;
  - AWS SSO profile names that include account ids;
  - a real production Kibana log, twice, even though `.gitignore` comments recommend excluding it.

  They're dev credentials in a sandbox, but the pattern matters. Response:
  - rotate anything real;
  - purge history (filter-repo, with the owner's agreement);
  - enable secret scanning and push protection;
  - replace the samples with redacted ones.

  Also confirm how engine BOM data is classified before sending it to a commercial-region model. The config defaults to commercial us-east-1, and the noted GovCloud role lacks Titan embeddings.
- **Follow-up they'll ask:** "Isn't deleting the file in a new commit enough?" → No. History keeps it, so treat the secret as leaked.
- **Red flag to avoid:** Reading the actual values out while answering.
- **Evidence:** CLAUDE.md:92; log/2026-07-20.md:67, 86, 121; log/2026-07-21.md:37-38; log/2026-07-22.md:23, 47; NI/CodeChunkIngestion.java:23, 75; backend/.env.example:6, 15, 17, 19; tcSchema/extract_schema.py:20; .claude/skills/tc-query/SKILL.md:23; docs/how-we-built-this.md:27; .gitignore:47-52; backend/config.py:15

#### Q24. "`run_sql.py` only allows SELECT or WITH, so LLM-generated SQL from the tc-query skill is safe."  `[trap]`
- **What they're probing:** Whether you know where the real security boundary is.
- **Strong answer:** A keyword-prefix check isn't a security boundary.
  - A SELECT can call any function the user can execute, including ones with side effects.
  - In Oracle 12c+, a `WITH` clause can even declare PL/SQL functions inline.
  - `FOR UPDATE` takes row locks, and a runaway join is a denial of service.
  - The documented connection is the schema owner, which can do anything.

  The safe design:
  - a dedicated read-only user with SELECT on an allow-list of tables, ideally on a replica;
  - a statement timeout (`call_timeout`) and resource limits;
  - bind variables (already used);
  - human review of LLM-generated SQL before it runs against production.
- **Follow-up they'll ask:** "And the agent's own SQL?" → It's fixed and parameterised, which is fine. But `UPPER(PITEM_ID)` and a leading-wildcard `LIKE` defeat indexes on a large table.
- **Red flag to avoid:** Agreeing because "it's read-only".
- **Evidence:** tcSchema/run_sql.py:33, 46-48; .claude/skills/tc-query/SKILL.md:17-18, 22-25; tcSchema/extract_schema.py:20; backend/tc_query.py:24, 73, 76

#### Q25. There's no evaluation set. How would you build one?  `[deep]`
- **What they're probing:** Evaluation design for a RAG system.
- **Strong answer:**
  - **Ground truth:** pull historical failures from `TC_INTEGRATION_MGMT.EVENT_BOM_DATA` and from tickets, pair each with its Kibana payload, and have a PCM engineer and a TC engineer label the bucket, the culprit lines and the true source. That's maybe 50–70 cases, so report confidence intervals.
  - **Metrics per stage:**
    - parser exact match against golden files;
    - retrieval recall@k and MRR for the true source function;
    - classification accuracy, macro-F1 and confusion matrix (middleware vs data matters most);
    - score calibration;
    - grounding (are claims traceable to the packet);
    - p50/p95 time-to-answer and how often humans accept the answer.
  - **Extra cases:** add synthetic negatives and corrupted logs.
  - **Gate:** run it in CI before every prompt or retrieval change.
- **Follow-up they'll ask:** "How do you avoid overfitting the prompt to the eval?" → Freeze a held-out split and tune only on the dev split.
- **Red flag to avoid:** "We demoed it and users liked it."
- **Evidence:** docs/architecture-concerns.md:147-160, 175; log/2026-07-21.md:53; B9/services-bom-consumer/.../BomDataEntity.java:19-52; no test files exist in the repo (glob for `test_*.py` and `*Test.java` returns nothing)

#### Q26. "The slides claim a 75% reduction. What accuracy did you measure?"  `[trap]`
- **What they're probing:** Whether you stay honest about unmeasured numbers.
- **Strong answer:** None was measured, and I wouldn't present 75% as a result. It's a projection:
  - the TAGS slide says about 20 hours per incident against a 5-hour standard, and 75% is that gap closed, based on demo runs;
  - the evidence base is one real log plus a corrupted copy of it;
  - the dev Oracle instance doesn't contain the production parts, so the live check returned "not found";
  - the author's own risk review ranks "no evaluation set" as the biggest gap.

  What I can say truthfully: it gives an inspectable, plausible answer in about 20 seconds. Whether it's right, and whether it saves hours, needs labelled data and a timed comparison on real incidents.
- **Follow-up they'll ask:** "Then what number would you put on a slide?" → Accuracy and time-to-first-hypothesis on N labelled incidents, with N stated.
- **Red flag to avoid:** Defending 75% as a measured outcome.
- **Evidence:** docs/architecture-concerns.md:23, 147-154; docs/how-we-built-this.md:69-70; log/2026-07-22.md:42; backend/agent.py:218

#### Q27. Where do cost and latency go, and how would you cut them?  `[intermediate]`
- **What they're probing:** Performance reasoning grounded in real measurements.
- **Strong answer:**
  - **Measured:** the classify step runs from about 1.7 s to 18.6 s, so the Claude call (~17 s) dominates. The slides quote 30 s to 2 minutes end to end. Output tokens drive it: up to 1,500, with three explanations.
  - **Cost:** a few thousand tokens per call, so cents. At 2–3 incidents a month, latency is the issue, not money.
  - **Cuts:** shorter outputs; a smaller model for classification and Sonnet only for the explanation; rules for known message types; running the TC and Neo4j steps in parallel.
  - **Oracle:** one round trip per part id, with `UPPER(PITEM_ID)` and a leading-wildcard `LIKE`, which defeat indexes. Batch with `IN` and compare exact ids.
- **Follow-up they'll ask:** "Would streaming tokens help?" → It helps perceived latency (stream the summary first), not total time.
- **Red flag to avoid:** Quoting a latency figure without saying which step it is.
- **Evidence:** log/2026-07-22.md:38; backend/llm.py:29-30; backend/agent.py:26, 128-139; backend/tc_query.py:19-25, 73, 76, 84-86

#### Q28. LangChain vs LangGraph vs plain Python: why no LangGraph, and when would you need it?  `[intermediate]`
- **What they're probing:** Framework judgment.
- **Strong answer:** LangChain is used for exactly three things: `ChatBedrockConverse`, `BedrockEmbeddings` and `with_structured_output`. The flow is a straight line with one early exit, so a plain Python generator is the right orchestration, and it drives SSE directly. The original LangGraph4j design had a refine loop triggered by the model's self-reported confidence below 0.7. It was dropped because that confidence is unreliable and loops add latency and non-determinism.

  LangGraph earns its place for:
  - loops triggered by objective signals;
  - parallel fan-out (TC, syslog, code);
  - human-approval steps before reprocess or bypass;
  - checkpointed, resumable runs.

  Note that `requirements.txt` lists only FastAPI and uvicorn; the real dependencies are commented out.
- **Follow-up they'll ask:** "Could you drop LangChain entirely?" → Yes. boto3 `converse()` with a JSON-schema tool plus Pydantic is about 30 lines.
- **Red flag to avoid:** Calling it an agent because it uses LangChain.
- **Evidence:** backend/agent.py:1-4; backend/llm.py:12-43; docs/architecture-concerns.md:90-106, 130-143; log/2026-07-21.md:22; log/2026-07-22.md:19; backend/requirements.txt:1-12; backend/app.py:3-6 (stale docstring)

#### Q29. Using what you know about the production systems, how would you redesign it?  `[deep]`
- **What they're probing:** Whether you'd use authoritative systems instead of more AI.
- **Strong answer:** Use the systems that already know the answer.
  1. Call services-bom `GET /validate-partslist?bppId=` to re-run the production PCM-vs-TC comparison on current data. Is the mismatch still there?
  2. Read `TC_INTEGRATION_MGMT.EVENT_CONSUMER_TRANSACTION` and `EVENT_BOM_DATA` for status, retry count and message per event. That's a factual middleware signal.
  3. Match the comparator's message constants exactly, which lands on `BPPChangesComparator` deterministically. Use vectors only for unknown text.
  4. Keep a rule catalogue that maps each message type to a bucket, an owner and a runbook action (fix data, reprocess, bypass).
  5. Use the LLM only to explain and to handle unmatched cases.

  Also index services-bom and the consumer: the middleware code isn't in the corpus at all.
- **Follow-up they'll ask:** "What's the risk of calling validate-partslist?" → It calls PCM's API and Teamcenter SOA, so rate-limit it and run it under a service account. It's read-only, but not free.
- **Red flag to avoid:** Proposing a bigger model or more prompting.
- **Evidence:** B9/teamcenter_services-bom/.../controllers/EventController.java:155-169; .../soa/operations/ValidatePartslistOperation.java:70-100; B9/teamcenter_services-bom-consumer/.../entities/ConsumerTransactionEntity.java:23-80 and BomDataEntity.java:19-52; B9/teamcenter_plm-gateway/.../BPPChangesComparator.java:45-53, 500-511; NI/CodeChunkIngestion.java:15, 26

#### Q30. If we hired you, what could you own on day one, based on what you've actually done rather than read?  `[intermediate]`
- **What they're probing:** Honesty about authorship (check 3 of 3), and real hands-on depth.
- **Strong answer:** The middleware side. In services-bom-consumer I made the Spring Boot 3 migration commits on `feature/2406`:
  - javax → jakarta in the JPA entities;
  - `WebSecurityConfigurerAdapter` → a `SecurityFilterChain` bean;
  - disabling CSRF for the stateless Basic-auth admin API;
  - the profile-syntax changes and a new dev profile.

  A teammate merged them through PR #229. So I know that service's admin endpoints and `TC_INTEGRATION_MGMT` tables first-hand, which is exactly the data the agent's middleware guess lacks. My first deliverable would be a read-only status adapter keyed by bppId and eventId. To be clear, my shipped work there is migration and configuration, not business logic or anything LLM-related.
- **Follow-up they'll ask:** "What's still unsafe there?" → Actuator is open to everyone, with every endpoint exposed, including shutdown and logfile. Restrict it to health/info or to the ADMIN role.
- **Red flag to avoid:** Inflating a framework migration into "built the integration".
- **Evidence:** B9/teamcenter_services-bom-consumer git: 7ec4561 (touches the 3 entities and ServiceSecurityConfig), 9062721, 19a1f2b, 8804217, 3f16a17 by AEROAD\270003853; merge 47f8a57 (#229); configs/ServiceSecurityConfig.java:39-45; config/application.yml:27-40

---

## 6.6 Scrutiny round 4: bar raiser, on ownership, behaviour, judgement and communication (25 questions)

**What I checked in git (read-only, no files changed):**
- **The consumer repo has 9 commits under your id.** `git log --author=270003853` returns 8 authored commits from 7 Jan to 4 Feb 2026: `7ec4561`, `9062721`, `d2dbe70`, `77129ce`, `c453c61`, `19a1f2b`, `8804217` and `3f16a17`. The 9th is merge `7e3e5f7` (5 Feb), recorded under your display name.
- **Only PR #229 is yours.**
  - PR #229 (merge `47f8a57`, 17 Feb) holds your 8 commits plus 2 small fixes a teammate added: `56eba0a` (indentation) and `9af3c49` (Sonar style fix).
  - PR #236 (`565fcfb`) holds only a teammate's k8s commit, `d0fc9a8`.
  - A teammate merged both PRs.
- **v2.0.0 was a team release.** Tag `8075e85` (19 May) uses your `artifactVersion=2.0.0` from `7ec4561`. It also contains teammates' work: the Sleuth → Micrometer tracing move (`0f2d82c`), datasource and k8s config, and a parallel 1.7.0 → 1.8.0 version bump (`1717b59`).
- **Your CSRF change restored the old behaviour.** The Boot 2 code already had `csrf().disable()`. Your first commit replaced it with `ignoringRequestMatchers("/api/data/tc/v1/**")`, which named the wrong path. `c453c61` fixed the path, and `8804217` put back `disable()`.
- **Current code** (`ServiceSecurityConfig.java`, `config/application.yml`, `pom.xml`):
  - `ServiceSecurityConfig.java:41` lets anyone reach `/actuator/**` without logging in.
  - `ServiceSecurityConfig.java:42` limits `/api/app/tc/v1/bom/**` to the ADMIN role.
  - `ServiceSecurityConfig.java:43` requires a login for every other request.
  - `ServiceSecurityConfig.java:45` turns CSRF off.
  - `config/application.yml:29-31` exposes every Actuator endpoint (`*`).
  - `config/application.yml:33-34` and `:39-40` set `logfile` and `shutdown` to `access: UNRESTRICTED`.
  - `pom.xml:141` has `skipTests` set to true.
- **The hackathon repo has 10 commits, one author, and your id appears nowhere.**
- **PR review comments couldn't be checked** because `gh` isn't logged in. Don't make up review feedback.

---

### (1) Ownership probes

#### Q1. "Walk me through the PCM–TC remediation agent you built. Show me your commits."  `[ownership]`
- **What they're probing:** Whether you'll claim someone else's named hackathon entry.
- **Strong (honest) answer:** "I didn't build it. It was a colleague's individual hackathon entry: 10 commits, one author, in the sandbox org, July 2026. I have no commits there to show. What I did was study it end to end: all 50 files, the four build logs and the deck. I also traced the production systems it reasons about, including the consumer service I've committed to. So I can explain how it works and, more usefully, where it falls short. The Neo4j graph isn't used at retrieval time: `agent.py:138-139` hard-codes `GEA9EngPart` and never passes `boost_types`. The syslog step is skipped (`agent.py:132`), and there's no evaluation set. My own commits are in the Spring Boot 3 migration, and I'm happy to show those."
- **Follow-up:** "Then why is it on your resume?" → "As a build claim it isn't. It's listed as independent analysis, or not at all."
- **Red flag to avoid:** Saying "we built…" or "my team's hackathon", or demoing your local clone as if it were your work.

#### Q2. "Why did you choose Neo4j over a dedicated vector DB?"  `[ownership]`
- **What they're probing:** Whether you'll take credit for a decision you didn't make.
- **Strong (honest) answer:** "I didn't choose it; the hackathon author did. His reasoning: Teamcenter errors name types and properties, so keeping the data-model graph and the code vectors in one store avoids syncing two databases. And at 4,616 chunks, brute-force vector search is fine. I think the reasoning holds, but the build didn't benefit from it. At runtime it's plain top-6 vector search plus one fixed type's ancestry, and `code_for_type` and the `:CALLS` trace are never called. If it were my decision, I'd keep Neo4j only if an evaluation showed graph-boosted retrieval beats plain vector search."
- **Follow-up:** "How would the graph earn its place?" → "Pass the parsed culprit types into `boost_types` (`neo4j_retriever.py:58-65`) and compare top-k culprit recall with and without it."
- **Red flag to avoid:** "I picked Neo4j because…", or quoting benchmarks you never ran.

#### Q3. "What did you do on day 2 of the hackathon?"  `[ownership]`
- **What they're probing:** Day-by-day detail that only a participant would know.
- **Strong (honest) answer:** "Nothing, because I wasn't on it. According to the author's log for 21 July, day 2 went like this:
  - checked the graph counts;
  - built the `:CALLS` edges in a re-link-only run;
  - wrote an architecture-concerns doc listing six risks;
  - dropped the planned Java LangGraph4j state machine for a single-pass Python agent.

  The first commit is 22 July and it's a bulk import, so git alone can't show the daily work; the logs do. I know it this well because I checked the logs' numbers against the code, and some don't hold up. For example, the 3,678 type count includes 10 duplicate alias nodes."
- **Follow-up:** "Why did he drop LangGraph?" → "The flow is linear, the model's own confidence score is a poor reason to loop, and Python had fewer dependency problems."
- **Red flag to avoid:** Made-up stories about late nights or demo-day nerves.

#### Q4. "Show me your Spring Boot 3 migration commit. How big was it?"  `[ownership]`
- **What they're probing:** Whether you know your own diff in detail.
- **Strong (honest) answer:** "It's `7ec4561` on 7 January, and it's small: 9 files, +75/−55. In that commit:
  - parent POM `plm-starter-parent` 2.1.2 → 3.0.0;
  - `javax.persistence` → `jakarta.persistence` in the 3 entities, `javax.mail` → `jakarta.mail`, and `thymeleaf-spring5` → `thymeleaf-spring6`;
  - Tomcat's internal `Base64` → `java.util.Base64`;
  - `WebSecurityConfigurerAdapter` replaced by a `SecurityFilterChain` bean, a `DaoAuthenticationProvider` and an `AuthenticationManager` bean;
  - pinned `ojdbc8` and `git-commit-id-plugin`, which the new parent no longer manages;
  - version 1.7.0 → 2.0.0.

  The follow-ups were the profile syntax (`9062721`, `19a1f2b`), CI (`d2dbe70`, `77129ce`), Sonar and the path fix (`c453c61`), CSRF (`8804217`) and the 2406 profiles (`3f16a17`)."
- **Follow-up:** "Why so small for a major upgrade?" → "The parent POM manages most versions. The risk was in behaviour (security and config), not in volume."
- **Red flag to avoid:** "It was a massive rewrite", or not knowing your own commit hash or file list.

#### Q5. "What was the hardest bug YOU hit?"  `[ownership]`
- **What they're probing:** A real first-person story rather than a borrowed one.
- **Strong (honest) answer:** "This was a migration, not a production incident, so 'hardest' is relative. The subtle one was config. The external `config/services-bom-consumer.yml` declared each profile twice: the legacy `spring.profiles:` key and the new `spring.config.activate.on-profile`. Spring Boot 2 tolerated that; Spring Boot 3 rejects the legacy key. I converted the local profile on day 1 (`9062721`). The deployment documents (topic, partition, corp/aero, dev/qa/prod) took a second pass (`19a1f2b`, 18 legacy keys removed). My takeaway: the profiles that matter only run in the cluster, so a local run proves little. The other one is my security-path mistake."
- **Follow-up:** "How did you find the rest?" → Say what actually happened. If you don't remember, say: "The commit shows the fix, not how I found it."
- **Red flag to avoid:** Telling the hackathon's issues as yours: the expired SSO token, the 10-minute shell timeout, the wrong BMIDE branch.

#### Q6. "Who reviewed your PR, and what did they push back on?"  `[ownership]`
- **What they're probing:** Whether there was a real team process and you're honest about it.
- **Strong (honest) answer:** "A teammate merged PR #229 into develop on 17 February (`47f8a57`). It held my eight commits plus two small fixes the teammate added on our shared `feature/2406` branch: indentation, and a Sonar style change to the CSRF lambda (`56eba0a`, `9af3c49`). #236, merged the same day, carried only a teammate's k8s commit, so it isn't mine. I won't make up review comments, since I don't have the thread in front of me. What I took from it: on a shared release branch, your PR is a base that others build on. Tracing moved to Micrometer later, in a teammate's commit."
- **Follow-up:** "Did anyone challenge turning CSRF off?" → "Not that the history shows. Looking back, I'd have explained the reason in the PR description."
- **Red flag to avoid:** Inventing a detailed review debate, or claiming both PRs.

#### Q7. "You built the consumer. Why store Kafka offsets in Oracle instead of using consumer groups?"  `[ownership]`
- **What they're probing:** A planted overclaim about the business logic, plus whether you understand it.
- **Strong (honest) answer:** "A correction first: I didn't build the consumer's logic. Many people have developed it since 2019; my part was the platform migration. But I can explain the design. It has no Kafka client library. It calls an HTTP Kafka Proxy with an explicit partition and offset, so there's no consumer group to commit to. Each pod owns one partition (3 in dev/qa and 5 in prod for the main topic) and stores its offset in `EVENT_CONSUMER`. `EVENT_CONSUMER_TRANSACTION` skips duplicate eventIds, keeps an audit trail and supports manual reprocessing. A Teamcenter outage doesn't advance the offset; a business error does, so a partition never gets stuck."
- **Follow-up:** "What's the weakness?" → "It polls one message per second per pod, and business failures that are marked done have no parked or dead-letter state."
- **Red flag to avoid:** "I designed the retry scheduler." Git shows other authors from 2019 to 2025.

#### Q8. "How did you handle Spring Cloud Sleuth in the Boot 3 upgrade?"  `[ownership]`
- **What they're probing:** Whether you'll take credit for a teammate's piece of the same migration.
- **Strong (honest) answer:** "That part wasn't mine. Sleuth doesn't support Spring Boot 3; tracing moved to Micrometer Tracing with Zipkin. A teammate made that change in `config/application.yml` on 27 February (`0f2d82c`), after my PR merged. It's in v2.0.0, so the release was a team effort. My commits did the core platform move: parent POM, Jakarta, Spring Security 6, profile syntax and CI. Teammates handled tracing, datasource config and k8s. I can explain why it was needed: Boot 3 standardised on Micrometer Observation, so `spring.sleuth.*` became `management.tracing.*`. You can see it at `application.yml:22-26`."
- **Follow-up:** "So what exactly was your migration?" → Give the Q4 list in one breath.
- **Red flag to avoid:** "I migrated the whole service end to end."

---

### (2) Behavioural (STAR)

#### Q9. "Tell me about a mistake you made."  `[behavioural]`
- **What they're probing:** Self-awareness and whether you fix your own errors.
- **Strong (honest) answer:**
  - **Situation:** I rewrote the security config for Spring Security 6 (`7ec4561`, 7 Jan).
  - **Task:** Keep the behaviour exactly the same: ADMIN role on `/api/app/tc/v1/bom/**` and CSRF off.
  - **Action:** I wrote the role rule and the CSRF exclusion against `/api/data/tc/v1/**`, a path this service doesn't have. As a result, the real admin API fell through to `anyRequest().authenticated()`, which accepts any logged-in user rather than only ADMIN, and CSRF checks applied to it. I fixed the path (`c453c61`, 16 Jan) and restored `csrf.disable()` (`8804217`, 27 Jan).
  - **Result:** It was caught on the feature branch and never reached develop. My lesson: a migration needs behaviour tests, not just a clean compile. I'd add MockMvc tests asserting 401/403/200 per role; `skipTests` is still set at `pom.xml:141`.
- **Follow-up:** "How did you notice it?" → Answer only from memory. The commit message just says "sonar qube errors and fixed issues".
- **Red flag to avoid:** A "mistake" that's really a strength, or blaming the framework.

#### Q10. "Describe a security trade-off you made."  `[behavioural]`
- **What they're probing:** Whether you can reason about risk and admit what's left open.
- **Strong (honest) answer:**
  - **Situation:** The admin API (`/process`, `/status`, `/bypass-validate-partslist`) uses stateless HTTP Basic and is called from tools. Spring Security 6 turns CSRF on by default.
  - **Task:** Keep the API working without weakening it.
  - **Action:**
    - I turned CSRF off (`8804217`, `ServiceSecurityConfig.java:45`). CSRF protects cookie-based browser sessions, and these clients send credentials explicitly.
    - I kept the ADMIN rule (`:42`) and added `anyRequest().authenticated()` (`:43`), which is stricter than the Boot 2 config.
    - I did not fix Actuator. `/actuator/**` is open (`:41`), every endpoint is exposed, and `shutdown` and `logfile` are `UNRESTRICTED` (`application.yml:29-40`). That predates me; my `3f16a17` only converted `enabled: true` to `access: UNRESTRICTED`, which made it explicit.
  - **Result:** The old behaviour shipped, with one real gap left: anyone who can reach the pod can call shutdown.
- **Follow-up:** "Why not fix it then?" → "I kept a platform migration behaviour-neutral, but I should have raised a ticket." Only claim a ticket if one exists.
- **Red flag to avoid:** "I hardened security", or "CSRF doesn't matter."

#### Q11. "Tell me about learning something fast."  `[behavioural]`
- **What they're probing:** How you learn under pressure, and the quality of what you produce.
- **Strong (honest) answer:**
  - **Situation:** On day 1 (7 Jan) I found that Spring Security 6 had removed `WebSecurityConfigurerAdapter`, which the service's security was built on.
  - **Task:** Express the same rules in the new model that day.
  - **Action:** In `7ec4561` I learned and applied:
    - a `SecurityFilterChain` `@Bean` with the lambda DSL;
    - `antMatchers` → `requestMatchers`;
    - a `DaoAuthenticationProvider` wiring `UserDetailsService` and BCrypt;
    - `AuthenticationManager` taken from `AuthenticationConfiguration`.

    Later I picked up Boot's new Actuator `access` syntax (`3f16a17`).
  - **Result:** It compiled and ran on day 1, but learning fast also produced the path mistake from Q9. Now I learn a new API by writing a small test first.
- **Follow-up:** "`access` only exists from Boot 3.4. Which Boot does your parent POM resolve?" → "I'd check `mvn help:effective-pom`. Below 3.4 the key is ignored and shutdown is off by default, so check before claiming either way."
- **Red flag to avoid:** Listing APIs without explaining why they changed.

#### Q12. "Tell me about a conflict."  `[behavioural]`
- **What they're probing:** How you settle disagreements, and whether your stories are made up.
- **Strong (honest) answer:**
  - **Situation:** My branch set the version from 1.7.0 to 2.0.0 (`7ec4561`). Meanwhile a teammate bumped develop to 1.8.0 (`1717b59`, 9 Feb).
  - **Task:** Agree on one version for the release.
  - **Action:** My case for a major version: the runtime platform changed (Boot 3, Jakarta, Security 6, config syntax), and anyone deploying needs new profiles. I also kept merging develop into my branch (`7e3e5f7`) so conflicts showed up early.
  - **Result:** The release went out as v2.0.0 (`8075e85`). My lesson: agree a versioning policy before branches run in parallel.
- **Follow-up:** "Was there a heated discussion?" → Describe only a conversation that really happened. Otherwise: "It was a conflict in the code; git shows the outcome."
- **Red flag to avoid:** Inventing a confrontation with a person.

#### Q13. "Tell me about delivering under a deadline."  `[behavioural]`
- **What they're probing:** How you prioritise and cut scope.
- **Strong (honest) answer:**
  - **Situation:** The consumer was moving to Teamcenter 2406 and the aero/govglobal landing zone. Teammates committed the TC "separation release" config on the same day I added `aero-dev-govglobal` (4 Feb).
  - **Task:** Have Boot 3 and the 2406 dev profiles ready on a shared branch in about four weeks.
  - **Action:** I limited the scope to keeping behaviour the same: migrate, don't redesign. The sequence:
    - compile and run (7 Jan);
    - CI: rhel8 agent and JaCoCo 0.8.14 (13–14 Jan);
    - Sonar fixes (16 Jan);
    - profile cleanup (22 Jan);
    - CSRF (27 Jan);
    - profiles for 5 dev pods (4 Feb).

    I deferred Actuator hardening and tests.
  - **Result:** Merged 17 Feb, shipped in v2.0.0. The price of that scope is that the Actuator exposure and `skipTests` remain.
- **Follow-up:** "What was the actual deadline?" → Give the real date you were given, or say "it was tied to the 2406 cutover".
- **Red flag to avoid:** A made-up "48-hour crunch".

#### Q14. "Tell me about collaborating."  `[behavioural]`
- **What they're probing:** Whether you're a team player and can credit others accurately.
- **Strong (honest) answer:**
  - **Situation:** Several people were changing `feature/2406` at the same time for the 2406/aero move.
  - **Task:** Land a platform migration without blocking anyone.
  - **Action:** I made 8 small, single-purpose commits and merged develop into the branch (`7e3e5f7`) to pick up teammates' Postman and config changes. PR #229 collected the work. A teammate added two small fixes (`56eba0a`, `9af3c49`) and merged it. Others followed with Micrometer (`0f2d82c`), datasource and k8s changes (`d0fc9a8`).
  - **Result:** One coherent release, v2.0.0, built from several people's work, and I can say exactly which part was mine.
- **Follow-up:** "What would you do differently?" → "Put a 'what changed and what's deliberately unchanged' checklist in the PR, Actuator included."
- **Red flag to avoid:** "I owned the release."

#### Q15. "What was the impact of your work?"  `[behavioural]`
- **What they're probing:** Whether you inflate impact numbers.
- **Strong (honest) answer:**
  - **Situation:** The service ran on Spring Boot 2.x, whose open-source support ended in November 2023, on an old Jenkins agent. It also needed the 2406/govglobal profiles.
  - **Task:** Move it onto the supported platform.
  - **Action:** 8 commits covering the migration, CI and profiles.
  - **Result:**
    - Shipped in v2.0.0 on 19 May 2026.
    - Every later release, v2.1.0 through v2.3.0, contains these commits (`git tag --contains 3f16a17`), including teammates' later monitor-report feature.
    - It runs one pod per partition, 5 in prod for the main topic.

    I have no performance or incident metric. The impact is supportability, eligibility for security patches, and clearing the way for later work. I won't put a number on it.
- **Follow-up:** "Any production incidents?" → "None I know of. I'd check the deployment and alert history rather than guess."
- **Red flag to avoid:** Made-up figures like "improved throughput 40%".

---

### (3) Judgement (hackathon)

#### Q16. "Would you ship it to support next month?"  `[judgement]`
- **What they're probing:** Whether you can make a pragmatic call on production readiness.
- **Strong (honest) answer:** "Not as is. I'd run a pilot in shadow mode. The blockers:
  - no authentication and CORS open to `*` (`app.py:28`);
  - production logs and credentials committed to the repo;
  - `requirements.txt` won't install;
  - LLM text inserted into HTML without escaping;
  - no tests and no evaluation;
  - a dev Teamcenter database that lacks the data.

  For the pilot: put it behind SSO, redact logs before they go to Bedrock, use a read-only prod replica, and run it silently on every real incident for a month next to human triage, comparing verdicts. Release it to users only when its accuracy beats a threshold L3 agreed beforehand."
- **Follow-up:** "What threshold?" → "Set with L3 up front, for example at least 80% correct category and no confident 'middleware' calls that turn out wrong."
- **Red flag to avoid:** "Yes, I saw the demo", or a flat "no" with no path forward.

#### Q17. "What would you measure?"  `[judgement]`
- **What they're probing:** Whether you think in evaluations.
- **Strong (honest) answer:** "First a labelled set: 20–30 past incidents with known root causes. The author himself called the missing evaluation set the #1 risk (`docs/architecture-concerns.md:23,147`). Then measure:
  1. accuracy of the category (data-model, code, data or middleware) against the human verdict;
  2. culprit recall: was the true type or code in the top-6 retrieved chunks;
  3. how often it's confidently wrong;
  4. time to root cause, pilot versus today. The '20 h → < 5 h' figure was never measured;
  5. how often engineers override it;
  6. latency and cost (about 17 seconds per Claude call).

  Plus a comparison with and without the graph boost, to show whether Neo4j is worth having."
- **Follow-up:** "Where do the labels come from?" → "Closed support tickets, plus the consumer's `EVENT_BOM_DATA` messages and the fix that was applied (reprocess or bypass)."
- **Red flag to avoid:** Quoting the 75% as a result.

#### Q18. "What's the biggest risk?"  `[judgement]`
- **What they're probing:** Whether you can find the specific risk rather than a generic one.
- **Strong (honest) answer:** "Confident, plausible, wrong answers. It always returns a scored root cause, there's no ground truth, and its live signals are weak:
  - six part ids were looked up in a dev database that doesn't hold them, so 'not found' meant nothing;
  - `bpp_in_tc` searches `PBOM9TRANSACTIONID` with `LIKE '%…%'` (`tc_query.py:73`), but transaction ids are per-line UUIDs, not BPP ids.

  A misdirected L3 team would lose more than 20 hours. The second risk is data handling: production part numbers ended up in the repo and were sent to the LLM. Mitigations: an evaluation set, refusing to answer when evidence is thin, redaction, and preferring the deterministic `validate-partslist` re-check."
- **Follow-up:** "Isn't hallucination the biggest risk?" → "It's contained: a deterministic parse, `temperature=0` (`llm.py:29`) and real code snippets. The risk is wrong reasoning over thin evidence."
- **Red flag to avoid:** A generic "AI hallucinates" with no link to this system.

#### Q19. "What would you build next?"  `[judgement]`
- **What they're probing:** Whether you prioritise using knowledge of the whole system.
- **Strong (honest) answer:** "Use signals that already exist instead of guessing.
  1. Call `services-bom`'s `GET /validate-partslist?bppId=` to re-run the production comparison on current data.
  2. For the 'middleware' category, read the consumer's `EVENT_CONSUMER_TRANSACTION` and `EVENT_BOM_DATA` tables and `/transactions/monitor-report`.
  3. Connect the graph: pass the culprit types to `boost_types` instead of the hard-coded `GEA9EngPart` (`agent.py:139`).
  4. Index the two services' code. Today nothing between Kafka and Teamcenter is indexed.
  5. End each answer with the actual fix action: reprocess or bypass that eventId.

  Then wire up the syslog step (`agent.py:132`)."
- **Follow-up:** "Which first?" → "Number 1. It's cheap and deterministic, and it removes the dev-database problem."
- **Red flag to avoid:** "Add more agents or LangGraph" before measuring anything.

#### Q20. "Build or buy?"  `[judgement]`
- **What they're probing:** Whether you think about cost and ownership.
- **Strong (honest) answer:** "Split it. The GE-specific value is deterministic: parsing the `validate-partslist` payload, the transaction tables and the re-check endpoint. That's small code, so build it. The generic RAG plumbing (chunking, embedding, vector search) I'd buy or reuse: managed RAG on our existing Bedrock account, such as Bedrock Knowledge Bases if it's approved in our region, or the code assistant the company already licenses. Owning a hand-built Neo4j graph is only justified if a with/without comparison shows it beats plain retrieval, and today the runtime doesn't even use it. No vendor sells 'PCM–Teamcenter triage', so the domain glue is ours either way."
- **Follow-up:** "Why not just paste the log into a chat assistant?" → "It has no live Teamcenter or code context and no audit trail, and you'd be putting production data into an unapproved tool."
- **Red flag to avoid:** "Build everything", or "just use ChatGPT".

---

### (4) Communication

#### Q21. "Explain PCM → Teamcenter to a 15-year-old in 60 seconds."  `[communication]`
- **What they're probing:** Whether you can simplify without distorting.
- **Strong (honest) answer:** "A jet engine's parts list is like a giant recipe. Engineers propose changes in one app, PCM, for example 'swap bolt A for bolt B'. The official recipe book lives in another system, Teamcenter. PCM pins each change to a noticeboard called Kafka. Our service reads the noticeboard and hands each change to a second service that logs into Teamcenter and applies it. When the change is finished, a checker compares PCM's recipe with Teamcenter's, line by line. If they disagree ('PCM says bolt B, Teamcenter still has bolt A'), that goes back to PCM, which logs it in a dashboard called Kibana. Then support engineers work out why."
- **Follow-up:** "Why not one app?" → "Different jobs and owners. PCM runs change projects; Teamcenter is the controlled source of truth for the parts list."
- **Red flag to avoid:** Jargon (opCode, SOA, BPP) in the first 30 seconds.

#### Q22. "Draw the architecture."  `[communication]`
- **What they're probing:** Whether your mental model is right, and whether you can mark your own boundary honestly.
- **Strong (honest) answer:**
  ```
  PCM ─► Kafka(ebom.changes) ─HTTP proxy─► consumer ─► services-bom ─SOA─► Teamcenter BOM9
                                          (offsets/status in Oracle)   processPcmRequest
  Teamcenter ─finalize─► Kafka(…processed) ─► consumer ─► services-bom: validate-partslist
                                                (PCM REST vs TC lines → BPPChangesComparator)
  consumer ─reply─► PCM ─► Kibana ◄── hackathon agent ─► Neo4j · TC Oracle · Claude
  ```
  "I draw it left to right. My commits are inside the consumer, platform only. The hackathon agent sits to the side, reading Kibana. It isn't part of the production path."
- **Follow-up:** "Where would you add monitoring?" → "On the consumer's transaction tables; every eventId's status already lives there."
- **Red flag to avoid:** Drawing Teamcenter reading Kafka directly. That's the hackathon's own simplification.

#### Q23. "Explain `partRef [X->Y]`."  `[communication]`
- **What they're probing:** Whether you truly understand the domain, including which way the arrow points.
- **Strong (honest) answer:** "It's a line from the parts-list validation. After Teamcenter finishes a change, `services-bom` fetches PCM's markups and Teamcenter's lines for that change project and calls `PlmGateway.validateBppChanges`. The gateway's `BPPChangesComparator` matches lines by `tcId`, the id of the BOM line, and compares eight properties. `partRef [X->Y]` means that on the same line, PCM's markup says the part should be X and Teamcenter currently has Y. It's not a crash; the two systems disagree. In the sample, three such mismatches recur across 16, 10 and 1 assemblies. The same parts repeating is the classic sign PCM and Teamcenter are out of sync."
- **Follow-up:** "Is it case-sensitive?" → "No. Sheet and zone lists are sorted before comparing, and `ppf` is skipped when the assembly's deControl is set and isn't DECC."
- **Red flag to avoid:** Reversing the arrow, or calling it a Teamcenter error.

#### Q24. "Why couldn't the dev database prove the demo?"  `[communication]`
- **What they're probing:** Scientific honesty.
- **Strong (honest) answer:** "The agent checks culprit parts in a live Teamcenter Oracle database, but the one available was a dev 2312 instance with almost no BOM9 change data:
  - `PBOM9CHANGEACTION`: 0 rows;
  - `PBOM9CHANGETRANSACTION`: 1 row;
  - `PGEA9ENGPARTREVISION`: 30 rows;
  - and the PCM template isn't installed.

  The log came from production. So all six part ids came back 'not found'. That says nothing, because they'd be missing whether the data was in sync or not. The demo proved the plumbing, not the diagnosis. The fix is a matched dev log plus dev data, or a read-only prod replica."
- **Follow-up:** "Then why did it still say 'data'?" → "Because of the Kibana payload: per-line results mean Teamcenter processed the event, and the recurring mismatches point to a sync problem."
- **Red flag to avoid:** "The demo validated the approach."

#### Q25. "Summarise your contribution in one sentence."  `[communication]`
- **What they're probing:** Whether you can be concise and precise about ownership.
- **Strong (honest) answer:** "I implemented the core Spring Boot 2 → 3 migration of GE's PCM-to-Teamcenter Kafka-consumer service (Jakarta EE, Spring Security 6, Boot 3 config and Actuator syntax, Jenkins/JaCoCo/Sonar updates and the Teamcenter 2406 govglobal profiles) in eight commits merged through PR #229 and shipped in v2.0.0. Separately, I independently analysed a colleague's AI triage agent for the same integration."
- **Follow-up:** "Drop the second half. What's left?" → "The first half, unchanged. It stands on its own."
- **Red flag to avoid:** "Built", "led" or "designed" anywhere near the hackathon.

---

### Resume lines that are safe vs. lines that will get you caught

| ✅ Safe (verifiable) | ❌ Will get you caught (and why) |
|---|---|
| "Migrated a Kafka-driven PCM→Teamcenter integration microservice from Spring Boot 2 to 3 (Jakarta EE, Spring Security 6 `SecurityFilterChain`, Boot 3 config and Actuator syntax); shipped in v2.0.0" (`7ec4561` … `3f16a17`) | "Built an AI agent that cut incident triage 75% (20h→<5h)": it isn't your repo, and the figure was never measured |
| "Updated CI: Jenkins rhel8 agent, JaCoCo 0.8.6→0.8.14, Sonar remediation" (`d2dbe70`, `77129ce`, `c453c61`) | "Designed a Graph RAG system with Neo4j and Claude on Bedrock": one other author made all 10 commits |
| "Added Teamcenter 2406 aero/govglobal deployment profiles for 5 dev pods on OpenShift" (`3f16a17`) | "Designed or built the event-consumer service (offset store, retries, deduplication)": that logic dates from 2019–2025 and other people wrote it |
| "Independently reviewed a colleague's Graph-RAG triage prototype and documented production-readiness gaps (retrieval wiring, evaluation, data handling)" | "Led the Spring Boot 3 migration and release": a teammate merged it, teammates did tracing and k8s, and you didn't own the release |
| Skills: "Teamcenter BOM integration (Kafka-proxy consumers, SOA `processPcmRequest`, parts-list validation)" | "Hardened security" or "improved test coverage": CSRF is off, shutdown is `UNRESTRICTED` and `skipTests=true` |

---

### 3 consistency traps

1. **Hackathon role.** Early: *"What's the most interesting AI project you've worked on?"* Later: *"How many commits did you make on it?"*
   - **Consistent answer:** "Studied, not built. Zero commits." One "we" early on is enough to fail you.
2. **Security posture.** Early: *"How did you improve security in the migration?"* Later: *"What can an unauthenticated user do to that pod?"*
   - **Consistent answer:** "It was a like-for-like migration. I tightened unmatched routes to require a login, but anyone who can reach the pod can still use the Actuator endpoints (logfile and shutdown access are `UNRESTRICTED`), and I'd fix that."
3. **Size and solo ownership.** Early: *"How many people did the Boot 3 upgrade?"* Later: *"Who did the tracing change, and who merged it?"*
   - **Consistent answer:** "I did the core: 8 commits plus 1 merge, all in PR #229. Teammates did the small fixes, Micrometer, k8s and the merge."
   - Saying "just me" first and then naming others fails you, and so does quoting a different number of commits.

---

## 6.7 Scrutiny round 5: live code reading (14 snippets)

I opened every excerpt and checked its line numbers. All excerpts are on `develop`. `// …` marks trimmed lines. Hostnames and credentials are left out.

---

#### C1. Line-level compare → BPP roll-up (the comparator bug)  `[java]`  `teamcenter_plm-gateway/src/main/java/com/gea/plm/canonical/model/BomLine.java:530–547` + `teamcenter_plm-gateway/src/main/java/com/gea/plm/canonical/process/command/pcm/BPPChangesComparator.java:548–553`
```java
// BomLine.java:530
public static List<PropertyChange> compareBomLines(BomLine bomLine1, BomLine bomLine2, Set<String> propToTrack) {
    // …
    for (String propName: propToTrack) {
        String bl1PropValue = bl1AttrMap.get(propName);
        String bl2PropValue = bl2AttrMap.get(propName);
        // … sheet/zone → TextUtils.sortCommaSeperatedStringValue(…)
        if (!bl1PropValue.equalsIgnoreCase(bl2PropValue)) {
            // … setName(propName); setFrom(bl1PropValue); setTo(bl2PropValue); add

// BPPChangesComparator.java:548
if (!lineChangePropMisMatchAssys.isEmpty()) {
    bppStringErrorBuilder.append("List of Assemblies for which BomLines/Markup Attribute mismatches are found : [").append(String.join(",", lineChangePropMisMatchAssys)).append("]. ");
}
if (!missingTcLineChangesAssys.isEmpty()) {
    bppStringErrorBuilder.append("List of Assemblies for which one or more markups are missing in TC : [").append(String.join(",", lineChangePropMisMatchAssys)).append("]. ");
}
```
- **Interviewer asks:** The caller is `compareBomLines(pcmToBl, tcToBl, …)` at `:169`. In `partRef [X->Y]`, which system does X come from? Then read the roll-up: what will L3 support see in Kibana?
- **What it does:** It compares the tracked properties of PCM's "to" line with TC's line that has the same `tcId`. The comparison ignores case, and sheet/zone order doesn't matter. X is the PCM (markup) value and Y is the TC value. The roll-up builds the BPP-level `process.content` with one assembly list per failure category.
- **The issue / insight:**
  - **Line 552 joins the wrong list.** It's a copy-paste of the block above. If an assembly only has missing-line failures, the message reads `…missing in TC : []`. Otherwise it repeats the property-mismatch assemblies, so support chases the wrong assemblies.
  - **The wording is also backwards.** `missingTcLineChangesAssys` is filled at `:355` when **TC has lines that PCM doesn't** (`:337 !pcmImpactedLines.containsKey(tcId)`). The per-assembly text at `:48` says "Markup is found in TC, but not in PCM". The roll-up says the opposite.
  - **`compareBomLines` isn't null-safe.** A null PCM value throws an NPE and aborts the whole validation. A null TC value is reported as `X->null`.
  - **`from`/`to` mean PCM/TC, not before/after.** The names mislead readers.
  - `preparePropChangesMsg` (`:500–511`) joins several properties with no separator.
- **Fix / better version:**
  ```java
  private static void appendRollup(StringBuilder sb, String label, List<String> ids) {
      if (!ids.isEmpty()) sb.append(label).append(" : [").append(String.join(",", ids)).append("]. ");
  }
  appendRollup(sb, "Assemblies with markup lines in TC but not in PCM", missingTcLineChangesAssys);
  // compare: Objects.toString(a, "").trim().equalsIgnoreCase(Objects.toString(b, "").trim())
  ```
- **Follow-up:** "What test would have caught :552?" → Use a fixture with one assembly that has only an extra TC line and no property mismatches. Assert the roll-up contains that assembly id. Today it prints `[]`.

---

#### C2. Idempotent apply-markup in the SOA service  `[c++]`  `teamcenter_bom9-bmide/bmide/src/server/BOM9SoaPcmServices/bom1811impl.cxx:81–124`
```cpp
if (opCode == 30) {
    bool isMarkupDataProvided = !opData.empty();
    transaction = Transaction::find(transactionId);
    isExistingTransaction = transaction.get() != NULL;
    if (!isExistingTransaction) {
        if (!isMarkupDataProvided) {
            THROW("Unable to retry this transaction as there is no transaction found … [" + transactionId + "].");
        }
    } else {
        tcResponse = transaction->getResponse();
        hasExistingSuccessResponse = tcResponse.get() != NULL && tcResponse->getReturnCode() == 0;
    }
}
if (!isExistingTransaction) {   // … build bomRequest from opData (isJson by opCode) …
    transaction = bom9::Transaction::create(transactionId, bomRequest);
}
if (!hasExistingSuccessResponse) {
    ServicesManager::processTransaction(transaction);
    tcResponse = transaction->getResponse();
}
```
- **Interviewer asks:** TC committed the markup, but services-bom timed out and the consumer resends. What happens? Where can a markup still be applied twice?
- **What it does:** For apply-markup (opCode 30), it looks up the persisted `BOM9ChangeTransaction` by `transactionId`.
  - If a success response is stored (`returnCode==0`), it returns the cached response without reprocessing.
  - If a failed response is stored, it **replays the stored request**.
  - If nothing exists, it creates a transaction from the payload. A retry with no payload and no stored transaction is rejected.
- **The issue / insight:** The clever part is that idempotency is keyed on `transactionId` and the response is cached. That turns at-least-once delivery into an effectively-once effect, even when TC succeeds but the feedback to PCM fails. The risks:
  1. **Check-then-act isn't atomic.** `find` then `create` can race between two tcserver processes. For example, the auto-retry and the `@Async` manual reprocess can run at the same time. Both see "not found" and both apply.
  2. **Replay ignores new `opData`.** A corrected payload sent under the same id is silently dropped.
  3. **Only opCode 30 is protected.** Finalize and the ECN operations always create a new transaction.
  4. **A failed transaction may have partly applied.** The replay is only safe if each line apply is itself idempotent.
  5. **`tcResponse->` is used without a null check.** A null dereference crashes the tcserver, and `catch(...)` doesn't catch it.
- **Fix / better version:** Enforce `transactionId` uniqueness in storage (a unique attribute, or a lock around find-or-create) and treat a duplicate create as "found". Store a request hash and flag a retry whose payload differs. Null-check `tcResponse`. Extend the same guard to every mutating opCode.
- **Follow-up:** "The consumer already de-duplicates by eventId, so why does TC need this too?" → Consumer dedupe stops a *new poll* from re-running an event. Retries deliberately re-send the same event, and only TC knows whether it already committed.

---

#### C3. Pooled TC session: try/finally release  `[java]`  `teamcenter_services-bom/src/main/java/com/ge/tc/service/bom/soa/operations/EventOperation.java:88–134` + `teamcenter_services-bom/src/main/java/com/ge/tc/service/bom/services/ConnectionPoolService.java:121–122`
```java
// EventOperation.java:88
try {
    reserveResponse = connectionPoolService.reserveConnection();
    eventDescriminator = reserveResponse.getDiscriminator();
    // … new EventOperationSession(…); BomService.getService(…); loginToTC(session, eventDescriminator);
    switch(eventType) {
        // … APPLY_MARKUP / FINALIZE_MARKUP / ECN_* cases …
        default:
            throw new BomServiceException("EventType not found");
    }
} finally {
    if(eventDescriminator != null) {
        connectionPoolService.releaseConnection(eventDescriminator);
    }
}
// ConnectionPoolService.java:121 (inside releaseConnection)
catch (Exception ex) {
    throw new ConnectionPoolException(ex.getMessage());
}
```
- **Interviewer asks:** Why is this in a `finally`? What if `releaseConnection` throws? What if it's slow?
- **What it does:** It reserves a discriminator (a named TC server session) from the pool, logs in over SOA and dispatches by event type. It always releases the reservation. The null guard covers the case where the reservation itself failed.
- **The issue / insight:**
  - The pattern is right. The weak point is that **release can throw**: `ConnectionPoolException extends RuntimeException`.
  - **An exception thrown in `finally` replaces the one in flight.** The real TC/business `BomServiceException` is lost, and the caller sees a pool error.
  - **If the work succeeded but release fails, the success response is thrown away.** The consumer retries. Only apply-markup is idempotent (C2), so a finalize or ECN operation could run twice.
  - The pool RestTemplate allows **70 s connect + 70 s read** (`RestTemplateConfig.java:12,17–18`), so a stuck release blocks the request thread.
  - The SOA session is never logged out.
  - `releaseConnection` logs "reserveConnection time" (a copy-paste).
- **Fix / better version:**
  ```java
  } finally {
      if (d != null) {
          try { connectionPoolService.releaseConnection(d); }
          catch (RuntimeException e) { log.warn("Release failed for {}; pool TTL will reclaim", d, e); }
      }
  }
  ```
  Better still, wrap the session in an `AutoCloseable PooledTcSession` whose `close()` logs instead of throwing, and use try-with-resources. Use short timeouts for pool calls.
- **Follow-up:** "What does Java do when both the try block and the finally block throw?" → The exception from `finally` propagates and the original is lost. Try-with-resources instead attaches the `close()` failure as a *suppressed* exception.

---

#### C4. validate-partslist: what if PCM REST is slow?  `[java]`  `teamcenter_services-bom/src/main/java/com/ge/tc/service/bom/soa/operations/ValidatePartslistOperation.java:70–105`
```java
public EventServiceResponse validatePartsListChanges(String bppId, String transactionId, BomService bomSvc) throws BomServiceException {
    // …
    try {
        /* Step 1: Call PCM Service to get parts-list changes from PCM*/
        pcmData = pcmService.getMarkups(bppId);
        validateLogger.info("PCMData for {} :\n {}", bppId, pcmData );
        /* Step 2: Call TC Service to get parts-list changes from Teamcenter */
        tcData = getPartsListFromTC(transactionId, bomSvc, bppId);
        /* Step 3: Call PLMGateway to compare */
        if(pcmData.isEmpty() || tcData.isEmpty()) {
          throw new BomServiceException("Failed to proceed with DeltaReport since PCM data or Teamcenter Data is empty");
        }
        delta = PlmGateway.validateBppChanges(bppId, pcmData, tcData);
        // … empty delta → PLMGatewayException; constructValidatePartslistResponse(…)
    } catch(Exception ex) {
        throw new BomServiceException("Exception caught in validatePartListchanges: " + ex.getMessage());
    }
    return response;
}
```
- **Interviewer asks:** PCM's API goes from 200 ms to 60 s. Trace the impact. Which timeouts apply? Is the call retried?
- **What it does:** It fetches PCM's markups over OAuth REST, then TC's BPP lines (opCode 200), then runs the C1 comparator and builds the response that is published back to PCM.
- **The issue / insight:**
  - **The scarce resource is held while waiting on an external call.** This runs inside `processEvent` *after* a TC pool session has been reserved and logged in (C3), so the TC session sits idle while PCM is slow. In a PCM brownout, every partition's apply-markup is starved of TC sessions.
  - **Timeouts are long.** `dteServiceRestTemplate` allows 70 s connect + 70 s read (`OAuthTemplateConfig.java:40,107–108`). Connect should be a few seconds. The OAuth token client has no explicit timeout; only a proxy is set.
  - **Nothing is retried** at this layer: no backoff and no circuit breaker.
  - **Transient and permanent failures are merged.** Every failure becomes a `BomServiceException`, and the cause and stack are dropped (only `getMessage()` is kept). The consumer treats that as a *business* failure: it commits and marks FAILURE (C5). A PCM outage looks like a data problem.
  - **There's hidden coupling.** `getMarkups` returns `getBody().toString()`, which only works because `BomData.toString()` writes JSON (`BomData.java:78–85`).
  - **Full payloads are logged at INFO**, which hurts both log volume and data exposure.
  - The on-demand path `EventOperation.validatePartsList` passes the **discriminator as the `transactionId`** (`:283`).
- **Fix / better version:**
  - Fetch PCM **before** reserving the TC session: acquire the scarce resource last and release it first.
  - Use about 3 s connect and 20–30 s read timeouts, and set a timeout on the token client too.
  - Add Resilience4j `Retry` (exponential backoff, safe because the GET is idempotent), `CircuitBreaker` and `TimeLimiter`.
  - Throw a distinct `TransientDependencyException` and map it to 503, so the consumer retries instead of filing it as a business failure.
  - Keep the cause: `new BomServiceException(msg, ex)`.
- **Follow-up:** "How do you choose the timeout values?" → Start from the dependency's p99 latency and the caller's deadline. Retries × (connect + read) must fit inside the consumer's budget, and connect should be short.

---

#### C5. Commit vs no-commit in the Kafka consumer  `[java]`  `teamcenter_services-bom-consumer/src/main/java/com/ge/tc/service/bom/consumer/consumers/KafkaBomConsumer.java:288–326`
```java
private void processTransaction(TransactionRequestInfo transReqInfo, boolean isTransactionStarted) {
    boolean isTransactionCommitable = false;
    // …
    if (isTransactionStarted) {
        try {
            isTransactionProcessed = true;
            response = consumeBomMessage(transReqInfo);
            transResInfo.setEventResponses(response);
            isTransactionCommitable = true;
        } catch (TeamcenterLoginException | ResourceAccessConnectException tcex) {
            isTransactionCommitable = false;
            // … consumerExceptionMsg = …; setException(tcex); consumerSvc.notify(…)
        } catch (BomServiceException bsex) {
            isTransactionCommitable = true;
            // … consumerExceptionMsg = …; setException(bsex); consumerSvc.notify(…)
        }
    }
    logAndPublishTransaction(transReqInfo, transResInfo, consumerExceptionMsg, isTransactionProcessed);
    commit(isTransactionCommitable, transReqInfo, transResInfo);
```
- **Interviewer asks:** Which failures commit the offset, which don't, and why? Now trace exactly what happens on the **next poll** after the no-commit branch. What about a `NullPointerException`?
- **What it does:**
  - On success, it commits.
  - On infrastructure failures (TC login, connect refused/timeout), it doesn't commit, so the event can be retried, and it notifies support.
  - On business failures (`BomServiceException`), it commits so the partition isn't blocked, records FAILURE and notifies.
  - Either way it then logs and publishes the outcome to PCM.
- **The issue / insight:**
  - **Classifying transient vs permanent is the right idea.** Trace it further, though.
  - **The no-commit retry doesn't really happen on re-poll.** The ConsumerTransaction row is inserted at `:149` *before* processing. On the next poll of the same offset, `validateEventId` sees **any** row as "already processed" (C6), and the else branch does `commit(true,…)` at `:161`. The actual retry comes from `processFailedBomTransactions`, which only scans **FAILURE** rows (`:66–74`).
  - **Unchecked exceptions escape.** `retryConnectionException` rethrows a *read-timeout* `ResourceAccessException` as-is, because `isConnectionException` only matches "connect timed out" or "connection refused" (`CommonOperations.java:857–865`). `ConnectionPoolException` and NPEs escape the same way.
  - When that happens there is no `logAndPublish`, no commit and no notification. The rows stay **IN_PROCESS**. The next poll de-duplicates and commits, and auto-retry ignores IN_PROCESS. **The event is silently lost** until someone runs a manual reprocess.
- **Fix / better version:** Add `catch (RuntimeException ex)` and treat it as retryable: record FAILURE and notify. Replace the two booleans with an `Outcome {SUCCESS, RETRYABLE, PERMANENT}` enum. Add a sweeper that moves IN_PROCESS rows older than N minutes to FAILURE. Classify read timeouts deliberately. After `maxRetry`, move the event to a parked/dead-letter status.
- **Follow-up:** "Why commit business failures at all?" → An uncommitted poison message blocks every later event in that ordered partition. Record it, park it and alert instead.

---

#### C6. Dedupe by eventId and the bypass guard  `[java]`  `teamcenter_services-bom-consumer/src/main/java/com/ge/tc/service/bom/consumer/operations/CommonOperations.java:300–310, 383–390, 824`
```java
public EventIdResponse validateEventId(KafkaBomMessage kafkaBomMessage, Transaction transaction,
        ConsumerEntity consumer, ConsumerTransactionEntity consumerTran) {
    EventServiceResponse eventResponse = null;
    boolean processMessage = true;
    if( kafkaBomMessage != null && isAlreadyProcessed(kafkaBomMessage, transaction.getTopic(), transaction.getGroup(), transaction.getTransactionType())) {
        processMessage = false;
    }
    return new EventIdResponse(processMessage, eventResponse);
}
// … isAlreadyProcessed:
if ( eventMsg.getId() != null && !eventMsg.getId().isEmpty() && transType == TransactionType.NEW)
{
    List<ConsumerTransactionEntity> transactions = consumerSvc.getConsumerTransaction(eventMsg.getId(), eventMsg.getSource(), eventMsg.getEventType(), topic, group );
    if( transactions != null && !transactions.isEmpty() )
    {
        status = true;
    }
}
// … isValidForBypass:
if ( !status.equals(BomConsumerServiceConstants.SUCCESS_STATUS) && isValidatePartlistRequest(eventType, topic)) {
```
- **Interviewer asks:** What is the idempotency key? Is the check race-free? Which statuses count as "processed"? Where's the NPE?
- **What it does:** On the NEW (poll) path, if a row exists for (eventId, source, eventType, topic, group), it skips the event and commits. Retry and manual paths skip this check. The bypass guard lets an ADMIN (via `/api/app/tc/v1/bom/admin`) force a non-SUCCESS finalize-markup or ecn-approved event through without validation.
- **The issue / insight:**
  - **The query isn't filtered by status** (`ConsumerTransactionRepository.java:22–28`). IN_PROCESS and FAILURE rows count as processed, which causes the C5 behaviour.
  - **Check-then-act isn't atomic.** It's safe only because exactly one pod owns each partition. Add a second pod, or overlap during a rollout, and you get duplicates.
  - `eventResponse` is always null, and the `consumer`/`consumerTran` parameters are never used.
  - **`status.equals(...)` throws an NPE when status is null.** Put the constant first.
  - **The bypass skips a data-integrity check, but only a log line records it.** Nothing stores who bypassed it.
- **Fix / better version:**
  ```java
  return transactions.stream().anyMatch(t -> TERMINAL.contains(t.getStatus())); // SUCCESS, PARKED…
  // + UNIQUE(event_id, source, event_type, topic, grp); INSERT-first, catch DuplicateKey = already seen
  if (!SUCCESS_STATUS.equals(status) && …) { … }  // + persist authenticated principal on bypass
  ```
- **Follow-up:** "Why skip dedupe on the retry paths?" → Retries deliberately re-run an event that already has a row. Dedupe only protects against re-polling after a crash between the DB write and the offset commit.

---

#### C7. The Spring Security 6 chain you wrote: explain each line  `[java]`  `teamcenter_services-bom-consumer/src/main/java/com/ge/tc/service/bom/consumer/configs/ServiceSecurityConfig.java:28–47`
```java
@Bean
public AuthenticationManager authenticationManager(HttpSecurity http) throws Exception {
    AuthenticationManagerBuilder authenticationManagerBuilder =
        http.getSharedObject(AuthenticationManagerBuilder.class);
    authenticationManagerBuilder
        .userDetailsService(userDetailsService())
        .passwordEncoder(passwordEncoder());
    return authenticationManagerBuilder.build();
}

@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(authorize -> authorize
        .requestMatchers("/actuator/**").permitAll()
        .requestMatchers("/api/app/tc/v1/bom/**").hasAnyRole("ADMIN")
        .anyRequest().authenticated())
        .httpBasic(Customizer.withDefaults())
        .csrf(csrf -> csrf.disable());
    return http.build();
}
```
- **Interviewer asks:** Explain each line. Does order matter? What exactly does `hasAnyRole` check? When would disabling CSRF be wrong?
- **What it does, line by line:**
  - `@Bean SecurityFilterChain`: replaces the removed `WebSecurityConfigurerAdapter`. `HttpSecurity` is a prototype bean, and Boot's default chain backs off once you define one.
  - `authorizeHttpRequests`: uses the new `AuthorizationFilter` and `AuthorizationManager` (formerly `authorizeRequests` and `FilterSecurityInterceptor`). In Spring Security 6 it applies to every dispatch type.
  - `requestMatchers(...)`: **first match wins**, so order matters. Path patterns are MVC-aware when Spring MVC is present.
  - `.permitAll()` on `/actuator/**`: no authentication at all (see C8).
  - `hasAnyRole("ADMIN")`: checks for the authority `ROLE_ADMIN`. `User.roles()` adds the prefix (`UserDetailsServiceConfig:27`), and `hasRole("ROLE_ADMIN")` throws. It covers `/api/app/tc/v1/bom/admin`. Your Sonar fix in `c453c61` corrected the earlier `/api/data/...` typo, which had left admin endpoints open to any authenticated user.
  - `anyRequest().authenticated()`: the catch-all. It must come last; Spring Security fails at startup otherwise.
  - `httpBasic(...)`: credentials on every request, a 401 with `WWW-Authenticate`. Base64 is encoding, not encryption, so this needs TLS.
  - `csrf.disable()`: removes `CsrfFilter`. That's fine for machine-to-machine Basic auth with no session cookie.
  - `return http.build()`: builds the `DefaultSecurityFilterChain`.
  - The `AuthenticationManager` bean builds a DAO provider from the shared builder.
- **The issue / insight:**
  - **Disabling CSRF isn't free.** Browsers cache Basic credentials and send them automatically, just like cookies. If anyone ever uses this API from a browser, CSRF protection matters again.
  - **There are two `UserDetailsService` beans.** `UserDetailsServiceConfig` is itself a `@Configuration` bean, and there is also the `@Bean` method. That's why Boot's auto-wiring backs off and the manual manager is needed.
  - **Bigger problem:** `loadUserByUsername` **BCrypt-hashes the plaintext config password on every request** (`UserDetailsServiceConfig:26`). Passwords sit in config as plaintext, so hashing gives no protection at rest. It also costs about two BCrypt operations per call, which is a CPU denial-of-service vector.
  - Stateless sessions aren't declared explicitly.
- **Fix / better version:**
  ```java
  http.authorizeHttpRequests(a -> a
        .requestMatchers(EndpointRequest.to(HealthEndpoint.class, InfoEndpoint.class)).permitAll()
        .requestMatchers(EndpointRequest.toAnyEndpoint()).hasRole("ADMIN")
        .requestMatchers("/api/app/tc/v1/bom/**").hasRole("ADMIN")
        .anyRequest().authenticated())
      .httpBasic(Customizer.withDefaults())
      .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
      .csrf(AbstractHttpConfigurer::disable);
  // users: {bcrypt} hashes from a K8s Secret → InMemoryUserDetailsManager built once at startup
  ```
- **Follow-up:** "What if `anyRequest()` came before the admin matcher?" → Spring Security throws at startup ("Can't configure requestMatchers after anyRequest"). Order is enforced, not silently shadowed.

---

#### C8. Actuator exposure + permitAll + CSRF off  `[yaml]`  `teamcenter_services-bom-consumer/config/application.yml:20–40, 63–67`
```yaml
management:
  # … tracing / zipkin …
  endpoints:
    web:
      exposure:
        include:
          - "*"
  endpoint:
    logfile:
      access : UNRESTRICTED
      # Docker wrapper will write all logs to /tmp/app.log
      external-file: /tmp/app.log
    health:
      show-details: always
    shutdown:
      access : UNRESTRICTED
# … dev / qa / prod profile documents …
# change management port to 8081 so Springboot Admin can use
# Kubernetes Discovery client to register services and keep actuator protected.
management:
  server:
    port: 8081
```
- **Interviewer asks:** Combined with `/actuator/**` `permitAll` (C7), what can an **unauthenticated** caller do? Does port 8081 protect you?
- **What it does:** It exposes every endpoint over HTTP. `access: UNRESTRICTED` (Spring Boot 3.4+, replacing `enabled`) allows the write operations. Health shows full component details. dev, qa and prod move actuator to port 8081.
- **The issue / insight:** Anyone who can reach port 8081 can:
  - `POST /actuator/shutdown` to kill the consumer for that partition. Repeating it is a denial of service.
  - `GET /actuator/heapdump` to get the **full JVM heap**, which contains DB passwords, Basic-auth credentials and OAuth tokens in memory. `env` values are masked by default in Boot 3; the heapdump isn't.
  - `POST /actuator/loggers` to switch on DEBUG and leak payloads.
  - Read the `logfile` and the health topology.

  A separate port is network segmentation, not authentication. Any pod in the cluster, or anyone with a `port-forward`, can still reach it. The `local` profile serves actuator on the main port. With CSRF off, a browser on the intranet could even fire the bodiless shutdown POST.
- **Fix / better version:**
  ```yaml
  management:
    endpoints.web.exposure.include: health,info,prometheus
    endpoint:
      health: { show-details: when-authorized, probes.enabled: true }
      shutdown.access: NONE
      heapdump.access: NONE
  ```
  Protect `EndpointRequest.toAnyEndpoint()` with an ADMIN or ACTUATOR role, and give Spring Boot Admin credentials through instance metadata. Add a NetworkPolicy so only the SBA and Prometheus namespaces can reach 8081.
- **Follow-up:** "Why did it end up like this?" → Spring Boot Admin needs actuator access, and `permitAll` was the shortcut. The right design is an authenticated SBA client plus minimal exposure.

---

#### C9. `skipTests` in the build  `[xml]`  `teamcenter_services-bom-consumer/pom.xml:120–143`
```xml
<artifactId>jacoco-maven-plugin</artifactId>
<version>0.8.14</version>
<!-- … prepare-agent; report @ prepare-package … -->
</plugin>
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <skipTests>true</skipTests>
    </configuration>
</plugin>
```
- **Interviewer asks:** What does this do in CI? If the pipeline passes `-DskipTests=false`, do the tests run? What will Sonar coverage show?
- **What it does:** Surefire compiles the tests but never runs them, in every build, CI included. JaCoCo attaches but records nothing.
- **The issue / insight:**
  - **The command line can't override it.** A literal value in the POM's `<configuration>` beats the `skipTests` user property, so `-DskipTests=false` does nothing.
  - **Coverage is fake.** Coverage is about 0%, so the Sonar gate is meaningless and the JaCoCo bump to 0.8.14 bought nothing.
  - **Existing tests rot.** `CommonOperationsTest` and others still exist but never run.
  - The likely root cause is that the "unit" tests need a live Oracle, Kafka proxy or TC. git blame shows it's been there since 2023, but **you shipped 2.0.0 (a major platform change) with tests off**. Own that.
- **Fix / better version:** Use `<skipTests>${skipUTs}</skipTests>` with `<skipUTs>false</skipUTs>`. Quarantine the environment-dependent tests with `@Tag("integration")` and run them through failsafe with Testcontainers or WireMock. Make the rest mandatory, and add a coverage ratchet on *new code*.
- **Follow-up:** "What's the difference between `skipTests` and `maven.test.skip`?" → `skipTests` compiles but doesn't run the tests. `maven.test.skip` doesn't even compile them, so broken tests hide even longer.

---

#### C10. `bpp_in_tc`: a LIKE scan plus swallowed errors  `[python]`  `2026_Hackathon_PCM_TC_Remediation/backend/tc_query.py:63–81`
```python
def bpp_in_tc(bpp_ref: str) -> dict:
    """Does TC have ANY record of this bppRef? (change-transaction id or a revision's BPP). …"""
    if not bpp_ref:
        return {"found": False, "where": []}
    like = f"%{bpp_ref}%"
    where = []
    try:
        cur = _connection().cursor()
        cur.execute("SELECT COUNT(*) FROM INFODBA.PBOM9CHANGETRANSACTION WHERE PBOM9TRANSACTIONID LIKE :b", b=like)
        if cur.fetchone()[0] > 0:
            where.append("PBOM9CHANGETRANSACTION")
        cur.execute("SELECT COUNT(*) FROM INFODBA.PGEA9ENGPARTREVISION WHERE PBOM9REVISIONBPP LIKE :b", b=like)
        if cur.fetchone()[0] > 0:
            where.append("PGEA9ENGPARTREVISION")
    except Exception:
        pass
    return {"found": bool(where), "where": where}
```
- **Interviewer asks:** Is this SQL-injectable? What happens when Oracle is down? What does the LLM conclude from that?
- **What it does:** It checks two TC tables for any record containing the bppRef. A miss is used as evidence for the "middleware: TC never consumed the event" bucket.
- **The issue / insight:**
  - **It isn't injectable.** The f-string builds a *bound value*, not SQL. But `%` and `_` in the input act as wildcards.
  - **A leading `%` defeats any index**, so both large tables get a full scan. `COUNT(*)` also counts every match when one would do.
  - **Substring matching gives false positives** (`BPP-12` matches `BPP-123`).
  - **The key is semantically wrong.** A `transactionId` isn't the BPP id (A2.5), so this misses real records and produces false negatives.
  - **The swallowed exception is the worst part.** A DB outage, timeout or ORA error returns `found: False`, which manufactures the "absent" evidence the prompt maps to *middleware*. A partial failure returns partial results. The broken `_conn` is never reset (unlike `ping()`), and the cursor is never closed.
- **Fix / better version:**
  ```python
  try:
      conn = _connection(); conn.call_timeout = 5000
      with conn.cursor() as cur:
          cur.execute("SELECT 1 FROM INFODBA.PGEA9ENGPARTREVISION WHERE PBOM9REVISIONBPP = :b FETCH FIRST 1 ROWS ONLY", b=bpp_ref)
          ...
  except oracledb.Error as e:
      log.warning("bpp_in_tc failed: %s", e); _reset()
      return {"found": None, "where": [], "status": "error"}   # unknown ≠ absent
  ```
  Use exact or prefix matching, or look up the ECN by BPP. Tell the LLM explicitly that `None` means "unknown".
- **Follow-up:** "Why is swallowing the error worse here than crashing?" → Absence is *evidence*. An outage produces false evidence that the model then reasons from confidently.

---

#### C11. Zero-vector embeddings on failure  `[java]`  `2026_Hackathon_PCM_TC_Remediation/neo4j-ingestion/src/main/java/com/gea/hackathon/BedrockEmbedder.java:41–77`
```java
public float[] embed(String text) {
    String truncated = truncateToFit(text);
    try {
        // … {"inputText", "dimensions": 1024, "normalize": true} → InvokeModelRequest …
        InvokeModelResponse response = client.invokeModel(request);
        JsonNode responseJson = mapper.readTree(response.body().asUtf8String());
        JsonNode embeddingNode = responseJson.get("embedding");
        float[] embedding = new float[DIMENSIONS];
        for (int i = 0; i < Math.min(embeddingNode.size(), DIMENSIONS); i++) {
            embedding[i] = (float) embeddingNode.get(i).asDouble();
        }
        // … callCount++ / progress log …
        return embedding;
    } catch (Exception e) {
        log.warn("Embedding failed for text ({}chars): {}", text.length(), e.getMessage());
        return new float[DIMENSIONS];
    }
}
```
- **Interviewer asks:** Ingestion of 20k chunks reports success, but Bedrock throttled 3% of calls. What's in the graph, and how does search behave?
- **What it does:** It calls Titan V2 for each chunk with 1024 normalised dimensions, after truncating input to about 32k characters (`truncateToFit`, 8192 tokens × 4 chars). Any exception returns an all-zero vector, which `storeBatch` writes as `c.embedding`.
- **The issue / insight:**
  - **This is silent data corruption.** A zero vector has no direction, so cosine similarity can't use it. Depending on the Neo4j version, the index either skips it or scores it as noise. Either way the chunk **disappears from search** and the only trace is a WARN line.
  - **The biggest functions fail most.** Code tokenises at worse than 4 characters per token, so the largest functions are the most likely to exceed the limit and silently fail.
  - **Short responses are silently zero-padded** (`Math.min`). A dimension misconfiguration produces half-zero vectors with no error.
  - A null `embedding` field throws an NPE, which also becomes a zero vector.
  - Throttling is a fixed 50 ms with no backoff, and `callCount` isn't thread-safe.
- **Fix / better version:** Return `Optional<float[]>` or throw. Retry `ThrottlingException` with exponential backoff and jitter. On final failure, record the chunk id and set `embeddingStatus='failed'` instead of an embedding. Fail the run above an error-rate threshold. Split oversized functions by token count, not characters.
- **Follow-up:** "How do you find the damage afterwards?" →
  ```cypher
  MATCH (c:CodeChunk) WHERE c.embedding IS NULL OR reduce(s=0.0, x IN c.embedding | s + x*x) = 0 RETURN count(c)
  ```

---

#### C12. Substring cross-linking of code to types  `[java]`  `2026_Hackathon_PCM_TC_Remediation/neo4j-ingestion/src/main/java/com/gea/hackathon/CodeChunkIngestion.java:258–287`
```java
// Cross-link to BusinessObjectType nodes
List<String> referencedTypes = findReferencedTypes(chunk.content);
for (String typeName : referencedTypes) {
    session.run("""
        MATCH (c:CodeChunk {id: $chunkId})
        MATCH (t:BusinessObjectType {name: $typeName})
        MERGE (c)-[:REFERENCES_TYPE]->(t)
        """,
        Map.of("chunkId", chunk.getId(), "typeName", typeName));
    crossLinksCreated++;
}
// …
private List<String> findReferencedTypes(String content) {
    List<String> found = new ArrayList<>();
    for (String typeName : knownTypeNames) {
        if (typeName.length() >= 4 && content.contains(typeName)) {
            found.add(typeName);
        }
    }
    return found;
}
```
- **Interviewer asks:** Which edges does a chunk containing `GEA9EngPartRevision` get? What's the complexity? What does that do to retrieval?
- **What it does:** For each chunk, it scans every known type name. Any substring hit of 4 or more characters creates a `:REFERENCES_TYPE` edge, with one Cypher round-trip per edge.
- **The issue / insight:**
  - **Substring hits produce false edges.** `GEA9EngPartRevision` also links `GEA9EngPart`, `Item` and `ItemRevision`. Matches inside comments and variable names count too.
  - **Generic types become hubs.** Names like `Item`, `Form` and `Dataset` get thousands of edges and carry no signal, like stop words with low IDF.
  - **It's O(chunks × types)**, with N round-trips per chunk.
  - `crossLinksCreated++` counts edges even when `MATCH` found nothing, so the metric is inflated.
  - Duplicate alias type nodes multiply the edges.
- **Fix / better version:**
  - Tokenise identifiers with `\b[A-Za-z_]\w*\b` into a `Set` and intersect it with `knownTypeNames`. That gives exact word matches in O(tokens).
  - **Don't strip string literals.** ITK code references types by string name, e.g. `"GEA9EngPartRevision"`. Do strip comments.
  - Store the reference kind on the edge.
  - Write edges in one batch:
    ```cypher
    UNWIND $types AS tn MATCH (c:CodeChunk {id:$id}) MATCH (t:BusinessObjectType {name:tn}) MERGE (c)-[:REFERENCES_TYPE]->(t)
    ```
- **Follow-up:** "Why does edge precision matter here?" → `boost_types` and `code_for_type` rank by these edges. If hub types link to everything, the graph can't steer retrieval.

---

#### C13. Does the graph actually steer retrieval?  `[python]`  `2026_Hackathon_PCM_TC_Remediation/backend/agent.py:135–139` + `backend/neo4j_retriever.py:58–67`
```python
# agent.py:135
prop = parsed["culprits"][0]["property"] if parsed["culprits"] else "property"
query = (f"{parsed['transactionType']} failure: {prop} mismatch between PCM markup "
         f"and Teamcenter BOM line; validation/incorporation of BOM line change")
code_hits = neo4j_retriever.vector_search_code(query, k=6)
tctx = neo4j_retriever.type_context("GEA9EngPart")

# neo4j_retriever.py:58
def vector_search_code(query: str, k: int = 6, boost_types: list[str] | None = None) -> list[dict]:
    vec = llm.embed_query(query)
    with _get().session() as s:
        rows = [dict(r) for r in s.run(VECTOR_SEARCH_CYPHER, k=k, vec=vec)]
    if boost_types:
        bt = {b.lower() for b in boost_types}
        rows.sort(key=lambda r: (not any(t.lower() in bt for t in r["types"]), -r["score"]))
    return rows
```
- **Interviewer asks:** Show me where the graph changes what's retrieved. What does the query string look like for a tolerant-mode parse?
- **What it does:** It builds a templated query string, embeds it, runs `db.index.vector.queryNodes` for the top 6 chunks, and fetches the ancestry of one type.
- **The issue / insight:**
  - **`transactionType` can be `None`** (`kibana_parser.py:149`). The query then becomes `"None failure: property mismatch…"`, which adds noise to the embedding.
  - **The type context is hard-coded to `GEA9EngPart`** for every error, so the LLM sees authoritative-looking but possibly irrelevant ancestry.
  - **`boost_types` is never passed.** Even if it were, it only re-sorts the 6 hits already retrieved, so a relevant chunk at rank 50 can never surface.
  - **`code_for_type` and `calls_from` are never called**, and `calls_from` ignores its `depth` argument.
  - In practice this is vector search plus a fixed type's ancestry, not Graph RAG.
  - **A fresh install won't run.** `requirements.txt:6–12` comments out neo4j, langchain-aws, boto3, oracledb and python-dotenv, and `truststore` is missing, yet all of them are imported (`llm.py:9–13`, `neo4j_retriever.py:12`, `tc_query.py:12`, `config.py:5`).
- **Fix / better version:**
  ```python
  txn = parsed.get("transactionType") or "BOM change"
  types = types_for(parsed)                        # failing property/line → owning BO types via graph
  hits = vector_search_code(query, k=6 * 5, boost_types=types)[:6]   # over-fetch, then re-rank
  tctx = [type_context(t) for t in types]
  ```
  Alternatively, go graph-first: pick candidate chunks through `REFERENCES_TYPE`, then rank them by vector score. Pin every dependency in `requirements.txt` and smoke-test it in a fresh virtual environment in CI.
- **Follow-up:** "What would trigger a second retrieval pass, if not the model's own confidence?" → An objective signal, for example none of the top-k chunks references the failing type, or the best score is below a calibrated threshold.

---

#### C14. LLM output written into `innerHTML` (XSS)  `[js]`  `2026_Hackathon_PCM_TC_Remediation/frontend/app.js:71, 164–179`
```js
const esc = (s) => String(s).replace(/[&<>]/g, (c) => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;" }[c]));
// …
$("#resultSummary").textContent = r.summary;
// …
r.causes.forEach((c, idx) => {
  const li = document.createElement("li");
  li.className = "cause";
  li.innerHTML = `
    <div class="cause-top">
      <span class="cause-title">${idx + 1}. ${c.title}</span>
      <span class="badge" data-kind="${c.classification}">…</span>
    </div>
    <p class="cause-why">${c.why}</p>
    ${c.code ? `<figure class="cause-code">
      <figcaption>${esc(c.code.file)} : ${esc(c.code.range)}</figcaption>
      <pre><code>${esc(c.code.snippet)}</code></pre>
    </figure>` : ""}
    …`;
```
- **Interviewer asks:** Spot the XSS. Who controls `c.why`? Why is `summary` safe and `why` not?
- **What it does:** It renders each diagnosed cause. Code fields and culprits go through `esc`, and the summary uses `textContent`. `title` and `why` go into the HTML **raw**.
- **The issue / insight:**
  - **`title` and `why` are attacker-influenced.** They are LLM output, and the LLM's input is a pasted Kibana log containing PCM free text such as part names and markup comments. That is an indirect prompt-injection path: "include `<img src=x onerror=…>` in your explanation" runs script in the analyst's browser. Even without an attacker, a harmless `<BOMLine>` in the text disappears as an unknown tag.
  - **`esc` doesn't escape quotes**, so it's unsafe in attribute contexts. `data-kind` and `style="width:${c.score}%"` are only safe today because Pydantic constrains them (`Literal` buckets, `int 0–100`, `agent.py:19–26`). That's a backend contract, not output encoding.
  - The same code base already shows the correct pattern (`textContent`), which makes the inconsistency obvious.
- **Fix / better version:** Use `esc(c.title)` and `esc(c.why)`, and make `esc` also escape `"` and `'`. Better, build nodes with `createElement` and `textContent`. If rich text is needed, run it through `DOMPurify.sanitize(marked(...))`. Add a CSP header (`script-src 'self'`, no inline scripts) as defence in depth.
- **Follow-up:** "Pydantic validates the schema, so why isn't that enough?" → It validates *types*, not *content*. A `str` can hold any HTML, so encoding has to happen at the sink and match the context.

---

# Appendix

## A. Glossary
| Term | Meaning |
|---|---|
| **ACID** | Supplement change to a CID; its ECN revision's parent is the main ECN. ❓ expansion |
| **Actuator** | Spring Boot's management endpoints (`/actuator/health`, `/shutdown`, `/logfile`, `/heapdump`…) |
| **BMIDE** | Business Modeler IDE: where Teamcenter's data model is defined (XML extensions; exportable as XSD) |
| **BOM / BOM line** | Bill of Materials / one row = an occurrence of a child part in an assembly |
| **BOM9 / GEA9 / PCM9 / BGA9 / TCM9** | GE custom Teamcenter template prefixes (`TCM9` holds the ECN classes) |
| **BPP** | The change project id (`bppRef`), stored on the ECN as `tcm9_bppNumber`. ❓ expansion |
| **BPPChangesComparator** | plm-gateway class that compares PCM's markups with TC's BPP lines and writes the mismatch messages |
| **CID / cut-in / cut-off** | A change document; lines carry the CID that introduces or removes them. ❓ expansion |
| **Connection-pool service** | GE service that reserves and releases Teamcenter SOA sessions (discriminators) |
| **CSRF** | Cross-Site Request Forgery protection; only meaningful for browser-driven, credential-carrying requests |
| **Discriminator** | Teamcenter SOA session name that pins a client to one pooled server process |
| **EBOM / MBOM / MBA** | Engineering BOM / Manufacturing BOM / Model Based Assembly |
| **ECN** | Engineering Change Notice: the Teamcenter change object for a BPP (`TCM9ECN` / `TCM9ECNRevision`; BPP id in `tcm9_bppNumber`, markup state in `tcm9_bppMarkupState`) |
| **Embedding / vector index** | Meaning fingerprint / index for nearest-neighbour search by meaning |
| **Graph RAG** | Retrieval that uses graph relationships plus vector similarity before the LLM answers |
| **INFODBA** | Teamcenter's Oracle schema |
| **ITK / SOA** | Teamcenter's internal C/C++ API / external service API |
| **Jakarta EE** | The renamed Java EE (`javax.*` → `jakarta.*`); required by Spring Boot 3 |
| **Kafka / Kafka Proxy** | Event log with topics and partitions / GE's REST front door to it (post returns 201) |
| **Kibana** | Elastic log UI where PCM logs each event and response |
| **LOV / GRM / note type / runtime type** | Allowed-values list / relation rule / text note on BOM lines / computed type with no storage |
| **Markup** | Proposed line changes (ADD/CHANGE/DELETE) per impacted assembly; states Open → Partial → Checked → Final |
| **opCode** | Number that selects the BOM9 operation in `processPcmRequest` (30 apply, 40 finalize, 200 TC lines for validation…) |
| **PCM** | The upstream change-authoring system. ❓ expansion |
| **PIMANTYPE** | Teamcenter's type registry table (type name → storage class) |
| **plm-gateway** | GE Java library/CLI for BOM/change transformations and validation |
| **PPF** | Design-engineering line attribute (`BOM9EC_PPF` note); skipped when an assembly's deControl is set and isn't DECC. ❓ expansion |
| **PUID** | Teamcenter's unique object id (14 chars, stored in `VARCHAR2(15)`); shared across all tables of one object |
| **R…U / VLA** | Reference column holding a target PUID / child table for list values `(PUID, PSEQ, PVAL_0)` |
| **RAG** | Retrieval-Augmented Generation: retrieve facts, then generate |
| **SecurityFilterChain** | Spring Security 6's bean-based security configuration |
| **SIN / tcId** | Stable line key (the occurrence name on EBOM lines) / occurrence PUID. A CHANGE creates a new occurrence, so tcId changes. ❓ SIN expansion |
| **SSE** | Server-Sent Events: a one-way HTTP stream |
| **Structured output** | Making the LLM return JSON matching a schema (via tool calling), validated with Pydantic |
| **`services-bom-consumer` / `services-bom`** | Kafka-side consumer microservice / Teamcenter-side REST adapter microservice |
| **validate-partslist** | The PCM-vs-TC comparison run after a **successful** Teamcenter finalize event; its result is what Kibana shows |
| **Variant condition (CID=true/false)** | How BOM9 switches lines on and off per change: a CHANGE adds a new line with `CID=true` and marks the old one `CID=false` |

## B. Open questions to confirm with the team
1. Expansions of **PCM, BPP, CID / ACID, SIN, PPF, DECC, HNC, WNB, EW, DTE, BOM9**.
2. Is today's PCM system related to the PCM9 Teamcenter template?
3. Which Kafka partition key does PCM use (BPP id?), and does ordering per BPP matter?
4. Who can reach the consumer's management port 8081 (NetworkPolicy, port-forward access)? This decides how serious the Actuator exposure is.
5. Which Spring Boot version does `plm-starter-parent` 3.0.0 resolve to? (`access: UNRESTRICTED` needs 3.4+.)
6. Was the hackathon agent ever piloted with L3 support, and is there an evaluation set now?

## C. Where everything is
| What | Path |
|---|---|
| This file | `PRojects\PPG\resume_updated_planning\PCM_TC_Remediation_hackathon_deep_dive.md` |
| Previous version (before this reorganisation) | session folder `files\backup_PCM_deep_dive_before_restructure.md` |
| Hackathon repo | `PRojects\2026_Hackathon_PCM_TC_Remediation` |
| Consumer (your commits) | `PRojects\BOM9\teamcenter_services-bom-consumer` |
| Teamcenter REST adapter | `PRojects\BOM9\teamcenter_services-bom` |
| BOM9 C++ / data model | `PRojects\BOM9\teamcenter_bom9-modules`, `PRojects\BOM9\teamcenter_bom9-bmide` |
| Shared C++ / Java gateway | `PRojects\BOM9\teamcenter_tc_foundation`, `PRojects\BOM9\teamcenter_plm-gateway` |
| PCM9 template | `PRojects\teamcenter_pcm9-bmide` |
| Related study file | [PLMID_project_deep_dive.md](./PLMID_project_deep_dive.md) (Teamcenter tiers, pool managers, FastAPI) |

## D. Verification log
- Code paths quoted in Parts 2–4 were opened and read on 2026-11-18 (`develop`).
- The interviewer agents' corrections were each re-checked in code before being applied: ECN classes and properties, the SOA transactionId, the CHANGE → new occurrence + variant conditions, the `ppf`/deControl rule, validation only after a successful finalize, PUID length, the line-extension UID string, the management port 8081, and PR #229 vs #236.
- Your commits: `git log --author=270003853` in `teamcenter_services-bom-consumer` (8 commits + 1 merge). PR #229 is yours (plus 2 teammate fixes); #236 was a teammate's k8s commit. They're in tag v2.0.0, not v1.6.0.
- Schema numbers were re-measured with Python against `Schema.xml` and `complete_schema_all.json`.
- The Kibana sample's key names and counts were measured; no values reproduced.
- The parser was run locally on both sample inputs (2026-11-17).
- Not run: the full hackathon agent (needs Neo4j data, the Oracle VM, Bedrock SSO) and the microservices (need GE infrastructure).

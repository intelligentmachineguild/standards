**IMG Enforcement Layer Concept Paper (Working Draft 1)**

# An Independent Enforcement Layer for Interoperable Intelligent Machines — Rationale and High-Level Guidelines

*Intelligent Machine Guild*

Status: Working Draft 1 as of 7 December 2026 - for Industrial Machine Guild working group review.

## Contents

- [Summary](#summary)
- [Foreword](#foreword)
- [1 Scope](#1-scope)
  - [1.1 Out of scope](#11-out-of-scope)
- [2 Terms and Definitions](#2-terms-and-definitions)
- [3 Why an Independent Enforcement Layer Is Needed](#3-why-an-independent-enforcement-layer-is-needed)
  - [3.1 Up-front testing and certification cannot cover every case](#31-up-front-testing-and-certification-cannot-cover-every-case)
  - [3.2 AI moves behavior from deterministic to probabilistic](#32-ai-moves-behavior-from-deterministic-to-probabilistic)
  - [3.3 When the system fails, vendors point at each other](#33-when-the-system-fails-vendors-point-at-each-other)
  - [3.4 No existing party is neutral](#34-no-existing-party-is-neutral)
- [4 Concept of the Enforcement Layer](#4-concept-of-the-enforcement-layer)
  - [4.1 Position in the architecture](#41-position-in-the-architecture)
  - [4.2 Four functions, explained by the policing analogy](#42-four-functions-explained-by-the-policing-analogy)
  - [4.3 The air traffic control analogy](#43-the-air-traffic-control-analogy)
  - [4.4 Observe and report first, act by exception](#44-observe-and-report-first-act-by-exception)
  - [4.5 Acting through the Coordination System in charge](#45-acting-through-the-coordination-system-in-charge)
  - [4.6 Evidence and learning](#46-evidence-and-learning)
  - [4.7 Open source, hosting and vendor independence](#47-open-source-hosting-and-vendor-independence)
- [5 Relationship to IMG STD 0001 and IMG STD 0002](#5-relationship-to-img-std-0001-and-img-std-0002)
- [Annex A (normative) Proposed Requirements for the Enforcement Layer](#annex-a-normative-proposed-requirements-for-the-enforcement-layer)
  - [A.1 Requirement language](#a1-requirement-language)
  - [A.2 Independence](#a2-independence)
  - [A.3 Openness, hosting and governance](#a3-openness-hosting-and-governance)
  - [A.4 Data acquisition](#a4-data-acquisition)
  - [A.5 Findings and Finding Confidence](#a5-findings-and-finding-confidence)
  - [A.6 Actions and escalation](#a6-actions-and-escalation)
  - [A.7 Enforcement Interface of Coordination Systems](#a7-enforcement-interface-of-coordination-systems)
  - [A.8 Black List and clearing](#a8-black-list-and-clearing)
  - [A.9 Evidence and reporting](#a9-evidence-and-reporting)
  - [A.10 Violation Reports](#a10-violation-reports)
  - [A.11 Learning from incidents](#a11-learning-from-incidents)
- [Annex B (informative) Open Items for the Working Group [Claude suggested follow up items]](#annex-b-informative-open-items-for-the-working-group-claude-suggested-follow-up-items)
- [Bibliography](#bibliography)

## Summary

Interoperability standards allow robots, Brokers and fleet controls from different vendors to share one environment. They do not yet answer two questions: who checks, independently of every vendor, that all participants keep to the shared rules, and who establishes the facts when something goes wrong. This paper proposes an **Enforcement Layer**: open-source software, hosted neutrally and kept separate from every orchestration platform, Broker, fleet control and fleet manager. It monitors compliance, secures evidence after incidents, investigates system failures across vendors, and receives reports from other machines. It mainly observes and reports. It acts on its own only when a finding is time-critical and its confidence is above a set threshold, and even then only through a specified interface of the Coordination System in charge of the machine. Below that threshold a human operator has to decide. Annex A proposes the requirements; Annex B lists the open items for the working group.

## Foreword

This concept paper is a contribution to the IMG mobile robot interoperability initiative. It follows the discussion of enforcement at the IMG workshop held during the Sick Robotics Exchange Summit in Minneapolis on 8 October 2026, and it is the enforcement concept paper referred to in IMG STD 0001, 5.15, Note 2. It is meant to be read alongside IMG STD 0001 (Shared World Model) and IMG STD 0002 (Human-Robot Interaction).

## 1 Scope

This paper explains why interoperable deployments of Intelligent Machines need an enforcement function that is independent of every participant, describes how such an Enforcement Layer can work, and proposes high-level requirements for it. It covers:

- the reasons for an independent Enforcement Layer (Clause 3);

- its position in the architecture, its functions, its escalation model, its interface to Coordination Systems, and its hosting and governance (Clause 4);

- its fit to IMG STD 0001 and IMG STD 0002 (Clause 5);

- proposed requirements (Annex A) and open items for the working group (Annex B).

### 1.1 Out of scope

The following are outside the scope of this paper:

- functional safety. Safety-rated stops, protective fields and risk assessments remain governed by functional safety standards. The Enforcement Layer is not a safety function and is not to be relied upon as one;

- legal determination of liability. Findings of the Enforcement Layer are technical evidence; legal consequences rest with contracts, insurers, courts and authorities;

- the detailed specification of the Enforcement Interface and of message formats, which this paper identifies as required work (Annex B);

- cybersecurity controls, which should follow established cybersecurity standards, as in IMG STD 0001.

## 2 Terms and Definitions

For the purposes of this document, the terms and definitions of IMG STD 0001 apply, in particular Intelligent Machine, Broker, Broker Operator, Observation, Confidence Level, Trust Score, Violation Report and Black List, together with the following.

**2.1 Coordination System**: any system that assigns tasks or issues orders to Intelligent Machines, routes, schedules or prioritizes them, receives their state, or relays data between them; this includes orchestration platforms, Brokers, fleet controls, fleet managers and warehouse execution systems. The Coordination System in charge of a machine is the one that issues its orders.

**2.2 Enforcement Layer**: a system, independent of all Coordination Systems and of all Intelligent Machine vendors, that monitors compliance with the Rule Set, investigates incidents and system failures, receives Violation Reports, and issues Findings and, by exception, Enforcement Directives.

**2.3 Enforcement Operator**: the party that hosts and operates an instance of the Enforcement Layer.

**2.4 Finding**: a structured, evidence-backed statement by the Enforcement Layer about whether a rule violation, fault or incident has occurred, including its attribution and its Finding Confidence.

**2.5 Finding Confidence**: the probability, estimated by the Enforcement Layer, that a Finding is correct, stated separately for occurrence (the event happened as described) and for attribution (the named Intelligent Machine or system that caused it).

**2.6 Enforcement Directive**: an instruction from the Enforcement Layer to the Coordination System in charge of an Intelligent Machine to stop, pause or restrict that machine.

**2.7 Enforcement Interface**: the specified interface through which a Coordination System receives, acknowledges and executes Enforcement Directives and reports their status.

**2.8 Human Supervisor**: a person authorized by the Enforcement Operator to review Findings, approve Enforcement Directives below the action threshold, and clear Black List entries.

**2.9 Rule Set**: the declared rules against which compliance is checked, including zones and rules of the road (IMG STD 0001, 5.10), site rules, and requirements of applicable IMG documents.

## 3 Why an Independent Enforcement Layer Is Needed

Four reasons together show that a party other than the vendors and the operators of Coordination Systems must watch the running system and establish the facts.

### 3.1 Up-front testing and certification cannot cover every case

Certification before deployment is necessary, but it is not sufficient. A mixed fleet in a real facility is a combinatorial system: robots of several vendors and software versions, changing layouts, people, manual vehicles and infrastructure. The number of possible situations is vastly greater than any test can comprehensively cover. In addition, every software update, map change or new participant changes the system that was approved. Certification shows that each participant can behave correctly under tested conditions. It does not prove that the combined system behaves correctly in operation. Aviation closes this gap by combining certification with continuous oversight during operation (see 4.3). Interoperable robot deployments need the same second line of defense: verification during operation, not only before it.

### 3.2 AI moves behavior from deterministic to probabilistic

Classical automation is deterministic: the same input produces the same output, so a test result can be repeated and a fault can be reproduced. Intelligent Machines increasingly use learned models for perception, prediction and planning. Their output is not deterministic. Two consequences follow: First, passing a test is evidence of probable behavior, not a guarantee of future behavior. Second, after an incident the exact behavior often cannot be reproduced in a lab, so the facts have to be captured at the moment they occur. Both point to continuous, independent observation and recording during operation (similar to police in automotives or the FAA in aviation).

### 3.3 When the system fails, vendors point at each other

When an interoperable system is down or degraded, the symptom appears in one place and the cause may sit in another: a robot, its fleet control, the Broker, the orchestration platform, the network or the facility. Each vendor sees only its own logs and has an understandable interest in showing that its own component behaved correctly. In practice one party, usually the one the customer calls first, spends the time to collect and correlate logs from systems it does not own. Afterward it is unclear who pays for that effort if that party was not at fault. A flat-rate service contract does not settle the question: it covers the vendor's own product, not the investigation of someone else's fault, and it gives the vendor no basis for recovering the cost. Meanwhile the customer waits for a root cause. A neutral record of what happened, and a neutral finding of what caused it, shortens downtime and gives contracts a factual basis for allocating cost. In practical application of current interoperability projects this aspect is often named as one of the dominant factors against more widespread deployment.

### 3.4 No existing party is neutral

Every Coordination System in an interoperable deployment is supplied or operated by a party with an economic interest. An orchestration platform or Broker influences which machines get priority and throughput; a fleet control represents its own vendor's fleet; the operator optimizes its own process. IMG STD 0001, 8.6 already recognizes this risk for Brokers and prohibits favoritism based on the vendor. Enforcement, however, cannot be delegated to any of these parties, because each of them may itself be the subject of an investigation. The function that checks compliance and establishes facts therefore has to be separate from all of them, whether orchestration platform, Broker, fleet control or fleet manager, and must not be controlled by any single vendor. This is the core design principle of the Enforcement Layer.

## 4 Concept of the Enforcement Layer

### 4.1 Position in the architecture

The Enforcement Layer is a separate system next to the Coordination Systems, not part of any of them. It:

- **listens**: it reads Shared World Model data from the Broker (IMG STD 0001) and, where the operator permits, machine state from the Coordination Systems in charge of the machines (for example VDA 5050 state messages), data from infrastructure sensors, and data from its own sensors where installed (compare to traffic light cameras on roads);

- **compares**: it checks observed behavior against the Rule Set and against the declared intent of each machine;

- **records**: it keeps a tamper-evident, time-synchronized evidence record;

- **reports**: it issues Findings to the parties entitled to them;

- **acts by exception**: it sends Enforcement Directives to the Coordination System in charge of the machine through the Enforcement Interface (4.5).

The Enforcement Layer is not in the control loop of any machine and does not direct or optimize traffic. Because it combines several independent sources, it can also detect where one source contradicts the others, for example a machine whose reported position differs from what infrastructure sensors and other machines observe.

### 4.2 Four functions, explained by the policing analogy

Public policing is a useful model because it separates the party that sets the rules, the participants who follow them, and an independent party that checks compliance and establishes facts. Four analogies describe the four functions of the Enforcement Layer.

**Traffic police:** **continuous monitoring and data analysis.** Like speed checks on a road, the Enforcement Layer continuously checks compliance with the Rule Set: zone entries, speed limits, right of way, wrong-way travel, dwell times, the match between declared intent and actual motion, and the adherence to all defined protocols / communication standards. Most deviations are minor and are handled statistically rather than individually: trends per machine, per software version, per area and per time of day. This analysis reveals degrading machines, badly designed rules or layouts, and systematic issues before they cause incidents, and it feeds Trust Scores (IMG STD 0001, 9.3).

**Police at an accident:** **physical incidents.** When a physical incident occurs (a collision, a near miss, an injury, damaged goods or infrastructure), the Enforcement Layer secures the evidence. It preserves the data from all sources for the period around the event before it is overwritten, and reconstructs positions, trajectories, declared intent and the commands that were issued. It does not decide liability. It establishes the facts on which owners, insurers and, where applicable, authorities decide. Preventing and mitigating the incident itself remains the task of the functional safety systems (1.1).

**FBI:** **investigation of system breakdowns.** When the system as a whole fails or degrades, for example through deadlocks, a collapse in throughput, loss of communication, conflicting commands or a faulty map version, the Enforcement Layer performs the cross-vendor investigation that no single vendor can perform neutrally (3.3). It correlates the records of all participants on one time base, identifies the first deviation and the chain of events, and issues a Finding with the probable root cause and its Finding Confidence. That Finding is the neutral basis for remediation and for allocating the cost of the investigation and of the downtime under the contracts in place.

**Whistleblower:** **reports by other machines.** Every Intelligent Machine is also a sensor. A machine that observes another machine violating a rule, for example by entering a no-go zone, reports it as a Violation Report (IMG STD 0001, 5.15). The Enforcement Layer collects these reports, correlates them with other evidence and turns them into Findings. As in IMG STD 0001, a report never triggers retaliation by the reporting machine. The reporter is protected: a correctly reported violation has no negative consequence for the reporter or its owner, while reports later shown to be false, lower the reporter's Trust Score. This follows the aviation principle that a reporting culture depends on protecting those who report (4.3).

### 4.3 The air traffic control analogy

Benz and Buxbaum argue that artificial intelligence needs an oversight regime comparable to air traffic control. Aviation handles a very large number of flights every day safely because every aircraft and every component is certified and uniquely identified, because aircraft continuously transmit their state and are guided under globally agreed rules with defined hand-over points, and because an independent controller watches the overall system and enforces minimum separation. AI agents, by contrast, often have no unique identity, no clear mandate, and no party with an overview of the overall system. The authors derive three principles: certify and identify; monitor and intervene through an instance that is independent of the monitored system, because humans alone are too slow; and learn systematically from errors and near misses. They assign responsibility to three actors: the model provider (comparable to the aircraft manufacturer); states, which set binding rules and coordinate them internationally (as ICAO does for aviation); and the company deploying the AI, which must name an accountable person who understands what is being released and which must protect those who report problems.

Source: K. Benz, J. Buxbaum, “Die KI braucht Lotsen wie in der Flugsicherung” (guest commentary), Handelsblatt, No. 225, weekend edition 20/21/22 November 2026, p. 22 (in German language).

Applied to interoperable Intelligent Machines, the identification principle is addressed by IMG STD 0001 (identity, 5.2; Local Identity Beacon, 5.2.2), the learning principle by the Finding and incident record of the Enforcement Layer (4.6), and the principle of independent monitoring by the Enforcement Layer itself. One important distinction though: an air traffic controller also directs traffic. In robot deployments, directing traffic is the job of the Coordination Systems. The Enforcement Layer takes on the independent oversight role only; it does not take over traffic control.

### 4.4 Observe and report first, act by exception

The default mode of the Enforcement Layer is to observe, record and report. Automatic action is the exception, justified only where waiting for a human would allow harm or significant loss. Because the inputs are themselves uncertain (3.2), every Finding carries a Finding Confidence, stated separately for occurrence and for attribution. A Finding that a no-go zone was entered with 99 % confidence, but attributed to a specific machine with only 60 % confidence, does not justify action against that machine.

Each Finding is handled at one of three levels:

| Level | Condition | Response |
| --- | --- | --- |
| Automatic action | The violation class is designated time-critical in the Rule Set, and both occurrence and attribution confidence are at or above the action threshold (proposed starting value: 90 %). | Enforcement Directive to the Coordination System in charge of the machine without delay; immediate notification of the Human Supervisor and the machine owner; Black List entry where the Rule Set provides for it, to be cleared only by a human. |
| Human-approved action | Action may be warranted, but the confidence is below the action threshold or the violation class is not time-critical. | Warning with the proposed action to the Human Supervisor, who approves, modifies or rejects it; the decision is recorded. |
| Report | No action is warranted (minor deviation, trend, or confidence too low to act on). | Structured report to the parties entitled to it; input to statistics and Trust Scores. |

Thresholds are set per deployment and per violation class, not globally. A no-go zone that keeps a fire exit clear justifies a lower bar for action than an occasional speed excess in an empty aisle. The 90 % value is a proposed starting point; how Finding Confidence is computed and calibrated is an open item (Annex B). Every automatic action is reviewed afterward. Automatic actions later found to be unjustified are counted and lead to recalibration. A Black List entry created by an automatic action is always cleared by a human, consistent with the human review step in IMG STD 0001, 9.4.

Like a police report, every report is structured so that a Human Supervisor can understand it and decide quickly: what happened, where and when; which machines and systems were involved; which rule applies; the evidence; the Finding Confidence; and the recommended action.

### 4.5 Acting through the Coordination System in charge

When the Enforcement Layer acts, it does not command the robot directly. A direct command would compete with the Coordination System that is driving the machine: two controllers sending conflicting instructions to one machine would race each other, the outcome would be unpredictable, and the Coordination System could immediately undo the stop. An Enforcement Directive is therefore sent to the Coordination System in charge of the machine, for example a VDA 5050 fleet control or a proprietary fleet manager. That system executes it as its own command and reports the result.

This requires every Coordination System that issues orders to Intelligent Machines in a conforming deployment to implement a specified Enforcement Interface. At minimum, that system has to receive a directive, verify that it comes from the authorized Enforcement Layer, acknowledge it, execute it within a defined time, report its execution status, and keep it in force until it is lifted. How people near a stopped machine are informed is a matter for IMG STD 0002 (Clause 9, Risk, Status, and Escalation Signaling). The content of the Enforcement Interface, its timing, and the fallback when the Coordination System does not acknowledge a directive in time remain to be specified (Annex B). This paper establishes only that the specification is required.

### 4.6 Evidence and learning

Findings are useful only if all parties accept the evidence behind them. The Enforcement Layer therefore keeps an evidence record that is time-synchronized across sources, tamper-evident and retained for a defined period. Access follows the sensitivity classes and access policy of IMG STD 0001, 8.7: owners see Findings about their own machines, facility owners about their facility, and zone authorities about their zones.

Findings and incidents are also kept for learning. Recurring patterns are analyzed and fed back to vendors, to those who set the rules, and to the IMG working groups, so that rules, maps and standards improve over time. This is the counterpart of the systematic analysis of errors and near misses in aviation.

### 4.7 Open source, hosting and vendor independence

Independence has two parts: authorship of software, and its deployment.

**Open source.** The Enforcement Layer should be developed as open-source software by a community under IMG governance. Open source makes the rules and algorithms that produce Findings transparent and auditable by every participant. It prevents any single vendor from controlling the referee, lets every participant contribute improvements and detection rules, and lowers the cost of deployment. A conformance test suite maintained by IMG gives operators confidence that a given build behaves as specified.

**Hosting.** The same software can be hosted in different ways, depending on the environment:

| Environment | Recommended Enforcement Operator | Rationale |
| --- | --- | --- |
| Public spaces (sidewalks, public campuses, roads, airspace) | Municipality or other public authority, or a neutral third party acting on its behalf | No single owner of the space; the public interest and the zone authorities must be represented. |
| Shared controlled environment (logistics park, multi-tenant building, port) | Neutral third party (service provider or consortium) under an agreement among the tenants | Several owners with competing interests share one environment. |
| Single-owner controlled environment (private warehouse, plant) | The facility owner (self-hosted), or a neutral service provider on its behalf | The owner carries the operational responsibility; a vendor of supervised machines or Coordination Systems is not neutral. |

Whatever the hosting model, the Enforcement Layer connects to other systems only through standardized interfaces: the Broker under IMG STD 0001, the Enforcement Interface, and standard machine control interfaces such as VDA 5050. A customer who replaces its Broker, orchestration platform or any other Coordination System therefore keeps its Enforcement Layer, its Rule Set and its evidence history. The Enforcement Layer thus also protects the customer's freedom to change vendors.

## 5 Relationship to IMG STD 0001 and IMG STD 0002

The Enforcement Layer builds on mechanisms already drafted in the sibling documents:

- **IMG STD 0001, 5.2 and 5.2.2** (identity data, Local Identity Beacon): attribute observed behavior to an individual machine;

- **IMG STD 0001, 5.10** (zones and rules of the road): the core of the Rule Set;

- **IMG STD 0001, 5.15** (Violation Reports): the whistleblower input. Under 5.15, enforcement decisions rest with the zone authority, the Broker Operator or the machine owner. This paper proposes that the Enforcement Layer prepares those decisions and, by exception, executes them through the Coordination System in charge of the machine;

- **IMG STD 0001, 8.6 and 8.7** (Broker governance, access control): the same governance models apply to the Enforcement Operator, which is one of the “enforcement actors” mentioned in 8.7;

- **IMG STD 0001, 9.3 to 9.5** (Trust Scores, Black List, owner notification): Findings feed Trust Scores and Black List decisions; the human review step of 9.4 c) and the owner notification of 9.5 apply to listings created by the Enforcement Layer;

- **IMG STD 0002, Clauses 9 and 13** (risk, status and escalation signaling; communication failure): a machine stopped by an Enforcement Directive communicates its state to people nearby.

As editorial follow-up, the out-of-scope item on enforcement actions in IMG STD 0001, 1.1 and Note 2 of 5.15 would refer to this document. On the open question in that Note, this paper recommends a separate IMG document for the Enforcement Layer. Its independence from the Broker and from the other Coordination Systems is its defining property, and placing it inside the Shared World Model standard would tie it to one of the systems it oversees.

## Annex A (normative) Proposed Requirements for the Enforcement Layer

### A.1 Requirement language

The requirements in this Annex use the requirement language of IMG documents:

- **shall / must** — a mandatory requirement; conforming implementations are required to meet it;

- **should** — a strong recommendation; deviating from it requires a documented, justified reason;

- **may** — optional; implementers may include or omit it at their discretion.

The requirements are proposals for the working group. Values in square brackets are placeholders still to be decided.

### A.2 Independence

a) The Enforcement Layer shall be logically and organizationally separate from every Coordination System it oversees, including orchestration platforms, Brokers, fleet controls and fleet managers.

b) The Enforcement Operator shall not be a vendor of any Coordination System or Intelligent Machine supervised by that instance. A facility owner may operate both its own Coordination Systems and the Enforcement Layer for its own facility.

c) The Enforcement Layer shall not prioritize, filter, delay or alter Findings on the basis of the manufacturer, vendor or owner of a machine or system.

d) The Enforcement Layer shall not be part of the control loop of any Intelligent Machine. It shall influence machine behavior only through Enforcement Directives (A.6, A.7).

### A.3 Openness, hosting and governance

a) The reference implementation of the Enforcement Layer should be published as open-source software under IMG governance.

b) The detection rules and the methods used to compute Finding Confidence shall be documented and available to all participants of the deployment.

c) In public spaces, the Enforcement Layer should be operated by a public authority or by a neutral third party.

d) The Enforcement Operator shall publish its identity and governance metadata, in line with IMG STD 0001, 8.6 c).

e) The Enforcement Layer shall connect to other systems only through standardized interfaces, so that replacing a Broker, orchestration platform or any other Coordination System does not require replacing the Enforcement Layer, its Rule Set or its evidence record.

f) An implementation should pass the IMG conformance test suite [to be developed].

### A.4 Data acquisition

a) The Enforcement Layer shall have read access to all Shared World Model data of the deployment (IMG STD 0001), (add the other standards as well) including data classified as restricted.

b) Coordination Systems that issue orders to Intelligent Machines should give the Enforcement Layer read access to the state of the machines they control (for example VDA 5050 state messages).

c) The Enforcement Layer may use its own sensors and infrastructure sensors.

d) All evidence shall be time-stamped against a common time reference.

### A.5 Findings and Finding Confidence

a) Each Finding shall state the rule concerned, the machines and systems involved, the period concerned, references to the evidence, and the recommended action.

b) Each Finding shall state Finding Confidence separately for occurrence and for attribution.d)  A Finding based on a single source should be marked as such.

c) Each Finding shall state its type: compliance monitoring, physical incident, system investigation, or Violation Report.

d) A Finding based on a single source should be marked as such.

### A.6 Actions and escalation

a) The Enforcement Layer shall act automatically only when the Rule Set designates the violation class as time-critical and both occurrence and attribution confidence are at or above the action threshold for that class [proposed default: 0.90 / or configurable].

b) Where action may be warranted but the conditions of a) are not met, the Enforcement Layer shall present the Finding and the proposed action to a Human Supervisor, and shall act only after approval.

c) Action thresholds shall be configurable per deployment and per violation class, and shall be documented in the Rule Set.

d) Every automatic action shall be notified to a Human Supervisor and to the owner or operator of the machine concerned within [configurable time TBD], and shall be reviewed afterward.

e) The Enforcement Layer shall record every action, approval and rejection, including the identity of the approving Human Supervisor.

f) The rate of automatic actions later found to be unjustified should be tracked and used to recalibrate thresholds.

### A.7 Enforcement Interface of Coordination Systems

a) The Enforcement Layer shall send Enforcement Directives only to the Coordination System in charge of the machine concerned, and shall not command Intelligent Machines directly.

b) A Coordination System that issues orders to Intelligent Machines in a conforming deployment shall implement the Enforcement Interface.

c) The specification of the Enforcement Interface shall define at least: the directive types (for example stop, pause, speed restriction, exclusion from an area, lift of a directive); authentication of the Enforcement Layer; time limits for acknowledgement and execution; status reporting; the rule that the Coordination System does not override an active directive; and the fallback when the Coordination System does not acknowledge a directive in time.

d) [The specification of the Enforcement Interface is to be developed by the working group; see Annex B.]

### A.8 Black List and clearing

a) The Enforcement Layer may place an Intelligent Machine on the Black List (IMG STD 0001, 9.4) as part of an automatic or an approved action.

b) A Black List entry created by an automatic action shall be cleared only by a Human Supervisor, after the owner or operator has submitted evidence of remediation (IMG STD 0001, 9.5).

c) Black List entries shall apply to individual machines, not to all machines of a manufacturer, model or Fleet (IMG STD 0001, 9.4).  Think through a potential “recall” if all robots that have that software version have to stop as well if the issue is with the software.

### A.9 Evidence and reporting

a) The evidence record shall be tamper-evident.

b) On detection of a physical incident or a system failure, the Enforcement Layer shall preserve all relevant data from [T1] before to [T2] after the event.

c) Evidence and Findings shall be retained for [period TBD]. Access shall follow the sensitivity classes of IMG STD 0001, 8.7 and the published access policy of the Enforcement Operator.

d) The owner or operator of a machine shall have access to every Finding about that machine and to the evidence behind it.

e) Reports to Human Supervisors shall follow a structured format [to be specified].

### A.10 Violation Reports

a) The Enforcement Layer shall accept Violation Reports (IMG STD 0001, 5.15) and correlate them with other evidence before issuing a Finding.

b) A correctly reported violation shall not lead to any negative consequence for the reporting machine or its owner.

c) Violation Reports later shown to be false shall be reflected in the reporter's Trust Score (IMG STD 0001, 9.3).

### A.11 Learning from incidents

a) The Enforcement Operator shall analyze Findings and incidents for recurring patterns at least every [interval TBD].

b) The results should be shared with IMG, with owner identities removed, to improve rules and standards.

## Annex B (informative) Open Items for the Working Group [Claude suggested follow up items]

a) Specification of the Enforcement Interface (A.7), including how directives map to existing machine control interfaces such as VDA 5050 instant actions, and the fallback when a Coordination System does not respond.

b) Method for computing and calibrating Finding Confidence, and default action thresholds per violation class.

c) Catalogue of violation classes, and which of them are time-critical.

d) Data format of Findings and of reports to Human Supervisors, aligned with the JSON schema in IMG STD 0001, Annex A.

e) Hosting and funding models: who pays for the Enforcement Operator in each type of environment.

f) Retention periods, privacy and data protection, including alignment with IMG STD 0002, Clause 7 (Privacy Disclosure).

g) Standing of Findings in service contracts and insurance, including the allocation of investigation and downtime cost.

h) Conformance testing of Enforcement Layer builds; open-source license and governance model.

i) Relationship to functional safety standards and to regulation on human oversight of automated systems, for example Article 14 of the EU Artificial Intelligence Act.

j) Decision whether the Enforcement Layer becomes a separate IMG document (recommended in Clause 5) or a section of IMG STD 0001.

## Bibliography

[1] IMG STD 0001:2026 (Working Draft 1), Shared World Model for Intelligent Machines. Intelligent Machine Guild.

[2] IMG STD 0002:2026 (Working Draft 1), Human-Robot Interaction for Intelligent Machines. Intelligent Machine Guild.

[3] VDA 5050, Interface for the Communication between Mobile Robots and a Fleet Control, Version 3.0.0, March 2026. Verband der Automobilindustrie (VDA).

[4] ISO 3691-4:2023, Industrial trucks — Safety requirements and verification — Part 4: Driverless industrial trucks and their systems.

[5] ANSI/RIA R15.08-1-2020, Industrial Mobile Robots — Safety Requirements — Part 1: Requirements for the Industrial Mobile Robot; ANSI/A3 R15.08-2-2023, Part 2: Requirements for IMR system(s) and IMR application(s).

[6] Regulation (EU) 2024/1689 (Artificial Intelligence Act), Article 14, Human oversight.

[7] K. Benz, J. Buxbaum, “Die KI braucht Lotsen wie in der Flugsicherung”, Handelsblatt, No. 225, 20/21/22 November 2026, p. 22 (in German language).

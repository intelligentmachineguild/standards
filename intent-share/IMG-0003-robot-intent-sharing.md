**IMG/WD 0003 (Working Draft 1)**

# Robot Intent Sharing for Intelligent Machines

*Intelligent Machine Guild*

Status: Working Draft 1 — for internal Guild working group review. Not yet balloted or approved. Contents subject to change.

## Contents

- [Foreword](#foreword)
- [Introduction](#introduction)
- [1 Scope](#1-scope)
  - [1.1 Out of Scope](#11-out-of-scope)
- [2 Normative References](#2-normative-references)
- [3 Terms and Definitions](#3-terms-and-definitions)
- [4 Symbols and Abbreviated Terms](#4-symbols-and-abbreviated-terms)
- [5 Shared Intent Data (What Is Shared)](#5-shared-intent-data-what-is-shared)
  - [5.1 General — Message Envelope](#51-general--message-envelope)
  - [5.2 Identity Data](#52-identity-data)
  - [5.3 Capability Data](#53-capability-data)
  - [5.4 Task Data](#54-task-data)
  - [5.5 Disclosure Granularity](#55-disclosure-granularity)
  - [5.6 Declared Intent and Observed Behavior](#56-declared-intent-and-observed-behavior)
  - [5.7 Location](#57-location)
  - [5.8 Route](#58-route)
  - [5.9 Environmental State](#59-environmental-state)
  - [5.10 Task Requests](#510-task-requests)
  - [5.11 Mission Status](#511-mission-status)
- [6. Sharing Architecture](#6-sharing-architecture)
  - [6.1 Fleet-level and individual-machine-level interfaces](#61-fleet-level-and-individual-machine-level-interfaces)
  - [6.2 Communication Model](#62-communication-model)
  - [6.3 Location and Reference Frames](#63-location-and-reference-frames)
- [7 Task Prioritization Framework](#7-task-prioritization-framework)
  - [7.1 General](#71-general)
  - [7.2 Priority FactorsPriority Classes and Factors](#72-priority-factorspriority-classes-and-factors)
  - [7.3 Task Trees](#73-task-trees)
  - [7.4 Task Qualifiers](#74-task-qualifiers)
  - [7.5 Deadlock Resolution](#75-deadlock-resolution)
  - [7.6 Emergency Commands](#76-emergency-commands)
- [8 Conflict Detection, Arbitration, and Data Quality](#8-conflict-detection-arbitration-and-data-quality)
  - [8.1 General](#81-general)
  - [8.2 Detecting Competing Intents](#82-detecting-competing-intents)
  - [8.3 Arbitration Process](#83-arbitration-process)
  - [8.4 Conflicting Reports of Intent](#84-conflicting-reports-of-intent)
  - [8.5 De-Duplication](#85-de-duplication)
  - [8.6 Confirmation Without Proliferation](#86-confirmation-without-proliferation)
  - [8.7 Trust Scoring](#87-trust-scoring)
  - [8.8 Black Listing](#88-black-listing)
- [9 Failure, Exception, and Degraded-State Signaling](#9-failure-exception-and-degraded-state-signaling)
  - [9.1 General](#91-general)
  - [9.2 States To Be Signaled](#92-states-to-be-signaled)
  - [9.3 Predicted Future State](#93-predicted-future-state)
- [10 Handling Missing, Delayed, or Stale Intent](#10-handling-missing-delayed-or-stale-intent)
  - [10.1 General](#101-general)
  - [10.2 Default Behavior](#102-default-behavior)
  - [10.3 Staleness Thresholds](#103-staleness-thresholds)
- [11 Infrastructure Coordination](#11-infrastructure-coordination)
  - [11.1 General](#111-general)
  - [11.2 Infrastructure Participants](#112-infrastructure-participants)
  - [11.3 Coordination Protocol](#113-coordination-protocol)
- [12 Update Frequency and Timing (Triggers)](#12-update-frequency-and-timing-triggers)
  - [12.1 General](#121-general)
  - [12.2 Zoning Rules](#122-zoning-rules)
  - [12.3 Triggering Events](#123-triggering-events)
- [13 Transport and Sharing Mechanics](#13-transport-and-sharing-mechanics)
  - [13.1 Transport Layer](#131-transport-layer)
  - [13.2 Real-Time Updates](#132-real-time-updates)
  - [13.3 Full-Model Query](#133-full-model-query)
  - [13.4 Message Format](#134-message-format)
  - [13.5 Channel Selection](#135-channel-selection)
  - [13.6 Broker Governance and Access](#136-broker-governance-and-access)
- [14 Policies, Governance, and Desired Effect of Communications](#14-policies-governance-and-desired-effect-of-communications)
  - [14.1 General](#141-general)
  - [14.2 Desired Effect of Communications](#142-desired-effect-of-communications)
- [Bibliography](#bibliography)

---

## Foreword

The Intelligent Machine Guild (IMG) is an industry-led, founder-led organization whose Mission is to advance Intelligent Machines from isolated innovations into trusted, interoperable systems through shared standards, collective learning, and global collaboration.

This document was prepared by an IMG cross-industry working group as one of several standards efforts launched by the Guild. It has a defined relationship to sibling IMG working group efforts, including Shared World Model (IMG STD 0001), Task & Environment Semantics, and Human-Robot Interaction; see 1.1 for how work is divided among them.

## Introduction

Intelligent Machines - mobile robots, autonomous vehicles, aerial systems, and the fixed Infrastructure that senses and coordinates with them - increasingly operate side by side in shared physical and virtual spaces: warehouses, campuses, roadways, airspace, and elsewhere. Each Intelligent Machine typically plans its own next actions using its own internal planning system, world model, or behavior tree. Without a common way to share that plan, two machines approaching the same intersection, the same aisle, or the same door may act on incompatible assumptions about what the other intends to do, creating Conflicts, deadlocks, or unsafe situations that undermine the interoperability IMG’s Mission calls for.

Where an existing standard already defines interoperable identity, location, planned-Route, or Task-request data, this document builds on that standard rather than replacing it. In particular, this document aligns its identity, location, Route, and Task-request data with ISO 21423. That alignment applies across every class of Intelligent Machine participating in Intent Sharing under this document — aerial, ground, marine, and fixed Infrastructure alike — and is not limited to the industrial mobile robots within ISO 21423's own scope. For the mechanics that are specific to Intent Sharing itself — terms of art, the Message Envelope, the publish/subscribe architecture, transport, and conflict-resolution and data-quality practice — this document sets out its own self-contained requirements, adapted from and consistent with the approach taken in IMG STD 0001, rather than incorporating them only by reference.

This document does not ask participants to replace their internal planning systems, behavior trees, or Task-allocation logic. Instead, it defines the minimum shared schema and coordination model needed for independently built Intelligent Machines to express their intent, detect and resolve competing Intent through fair and predictable priority rules, and behave safely when another Intelligent Machine's Intent is missing, delayed, or Stale — sufficient for interoperability, without prescribing how any one participant plans or executes its own Tasks.

## 1 Scope

This document specifies a machine-readable schema and coordination model that enable Intelligent Machines to share their planned actions (intent) with one another, in order to facilitate effective interoperability, prevent Conflicts before they occur, and resolve Conflicts that do arise.

This document establishes:

a) a standard structure for expressing what an Intelligent Machine plans to do next (its intent), including the granularity at which that Intent is disclosed;

b) a coordination model for detecting competing intents and resolving them through defined priority rules and Arbitration, rather than through ad hoc negotiation between Intelligent Machines;

c) a Task prioritization framework based on the importance of the Task itself, independent of the identity of the requesting machine or vendor, so that priority remains fair and predictable across a mixed fleet;a minimal set of standardized Priority Classes — emergency response and Deadlock resolution — and a basic Arbitration mechanism, independent of the identity of the requesting machine or vendor; broader optimization and fairness policies are left to local orchestration;

d) a method for signaling to other Intelligent Machines when an Intelligent Machine cannot execute its stated intent, whether due to a fault, an obstruction, or a conflicting priority;

e) default behavior for an Intelligent Machine when Expected Intent from another Intelligent Machine is missing, delayed, or stale, so that interoperability does not depend on every Message being received;

f) a shared protocol for coordinating with infrastructure, such as doors, elevators, lifts, conveyors, and traffic control systems, that Intelligent Machines depend on to carry out their plans.carry out their plans;

g) reporting of both Declared Intent and Observed Behavior, at Mission and Task level, so that divergence between what an Intelligent Machine says it will do and what it actually does can be detected;

h) standardized Emergency Commands to pause Intelligent Machines, send them home, or move them to designated non-interfering spaces.

This document specifies requirements at both the fleet level and the level of an individual Intelligent Machine. It remains neutral as to how a fleet organizes its internal coordination — centralized, decentralized, swarm, or another agentic architecture — treating that internal organization as an implementation choice of the fleet operator or vendor. Where this document imposes a requirement, it states, or it is clear from context, whether that requirement applies to a fleet acting as a single sharing entity, to each individual Intelligent Machine, or to both.

### 1.1 Out of Scope

The following are outside the scope of this document:

a) how an Intelligent Machine communicates its Intent to a human user (see the IMG STD 0002 Human-Robot Interaction standard);

b) how Tasks and capabilities are described and matched to a machine capable of performing them (see the IMG Task & Environment Semantics IMG STD 004);

c) the shared representation of the environment itself, including position, occupancy, and other environmental state (see IMG STD 0001, Shared World Model for Intelligent Machines);

d) the physical integration or certification of Infrastructure systems, which is left to each vendor and facility rather than treated as a requirement of this document.requirement of this document;

e) optimization of throughput, efficiency, or fairness among Intelligent Machines beyond the Priority Classes of 7.2, which is left to local orchestration systems;

f) enforcement actions taken in response to divergence between Declared Intent and Observed Behavior or to zone violations (see IMG STD 0001, 5.15).

## 2 Normative References

The following documents are referred to in the text in such a way that some or all of their content constitutes requirements of this document. For dated references, only the edition cited applies. For undated references, the latest edition of the referenced document (including any amendments) applies.

IMG STD 0001:2026, Shared World Model for Intelligent Machines

ISO 21423, Robotics — Industrial mobile robots — Communications and interoperability

IETF RFC 8259, The JavaScript Object Notation (JSON) Data Interchange Format

OASIS MQTT Version 5.0 (or the latest published OASIS MQTT standard edition in force at time of implementation)

ISO 8601-1:2019, Date and time — Representations for information interchange — Part 1: Basic rules

IETF RFC 9562, Universally Unique IDentifiers (UUIDs)

## 3 Terms and Definitions

For the purposes of this document, the terms and definitions in this clause apply.

3.1 Intent - description of an action or planned course of action that an Intelligent Machine intends to carry out in the shared environment, disclosed to other Intelligent Machines.

3.2 Declared Intent - Intent that an Intelligent Machine explicitly states, by Message or protocol, to one or more other Intelligent Machines.

3.3 Intelligent Machine - mobile or fixed robotic system capable of autonomous or semi-autonomous sensing, decision-making, or action, that produces or consumes shared Intent data under this document

NOTE to 3.3 - Fleet managers, nano-machines, bioengineered entities, and other entities can be Intelligent Machines if they can produce or consume shared Intent data under this document.

3.4 Observed Behavior- Behavior that an observing Intelligent Machine infers about another Intelligent Machine from direct **observation** of that Intelligent Machine's behavior, independent of any Intent declared by the observed Intelligent Machine

Note 1 to entry: Observed Behavior is used, among other purposes, to cross-check Declared Intent and to support behavior when Expected Intent is missing, delayed, or stale; see clause 10.

3.5 Mission - overall goal that Intelligent Machine(s), is/are working toward, of which one or more Tasks are constituent parts

3.6 Task - discrete unit of work undertaken by an Intelligent Machine in pursuit of a Mission, which may be composed of one or more Subtasks

3.7 Subtask - Task that constitutes a child of another Task in a Task Tree

3.8 Task Tree - hierarchical, parent-child relationship among a Mission and its constituent tasks and Subtasks

[Editor’s note: Definitions 3.5 to 3.8 are under review. Terminology based on Hierarchical Task Network (HTN) planning (e.g., compound and primitive Tasks, and a Task Network in place of a strict Task Tree) is being drafted for comparison with these definitions. Such terminology would also reduce the incentive to split a Task into many Subtasks to raise its priority (see 7.2.2).]

3.9 Disclosure Granularity - level of detail at which an Intelligent Machine shares its Intent with other Intelligent Machines, ranging from a Mission-level goal to a full behavior tree; see 5.5

3.10 Priority - relative importance assigned to a Task for the purpose of resolving a Conflict with another Task

3.11 Task Cost - calculated, rather than self-declared, measure of the resources, time, or impact required for an Intelligent Machine to perform a Task, used as a factor in priority determination and Arbitration

3.12 Conflict - condition in which the Declared Intent or Observed Behavior of two or more Intelligent Machines cannot be simultaneously satisfied, such as by requiring the same location, resource, or Infrastructure element at overlapping times

3.13 Arbitration - process by which a Conflict between two or more Intelligent Machines' Intents is resolved either through third party Arbitration, if there is an Arbitrator in that area, and/or through defined rules rather than through ad hoc negotiation.

NOTE to 3.13 For example, if two Intelligent Machines want to utilize the same resource at the same time, Arbitration can help prioritize who gets to utilize the resource first. In a controlled space (warehouse, parking lot), a third-party arbitrator might make the decision. In an uncontrolled space, objective rules can help the Intelligent Machines effectively negotiate who can use the resource first.

3.14 Qualifier - additional attribute of a Task that affects how its priority is determined or how it is Arbitrated, such as whether the Task involves movement through the shared environment

3.15 Route - ordered sequence of locations, and the times associated with them, that an Intelligent Machine plans to traverse in carrying out a Task that involves movement, each location being expressed as defined in 5.7

3.16 Stale Intent - previously Declared or Expected Intent that has not been updated or reaffirmed within the time period applicable to the reporting Intelligent Machine or receiving channel, and that accordingly should not be relied upon without a fallback behavior; see clause 10

3.17 Predicted Future State - environmental or Intelligent Machine state that an Intelligent Machine forecasts will occur at a future time, disclosed in addition to its currently observed or declared state

3.18 Working Space - volume or footprint of the physical environment that an Intelligent Machine occupies or requires in order to carry out its intent, in addition to its own physical footprint

Note 1 to entry: A fixed installation such as a camera, gate, or traffic signal is included as an Intelligent Machine for the purposes of this document when it participates in Intent Sharing; see also Infrastructure.

3.19 Infrastructure - object fixed in location, such as a stationary sensor, gate, or traffic control device, that might or might not be an Intelligent Machine

3.20 Covariance - statistical measure of the uncertainty and correlation among the components of a reported position or other multi-dimensional measurement

3.21 Trust Score - score assigned to an Intelligent Machine reflecting the historical reliability of its reported Intent

3.22 Black List - list of Intelligent Machines whose reported Intent are excluded or down-weighted based on a history of confirmed false or unreliable reporting

3.23 De-Duplication - process of identifying and merging multiple reports of the same Intent to avoid redundant representation

3.24 Message - discrete unit of shared Intent data transmitted by an Intelligent Machine at a single point in time

3.25 Message Envelope - set of fields common to every Message exchanged under this document, comprising at minimum a Message identifier, a timestamp, and an identifier of the sending Intelligent Machine

3.26 Mission Status - reported state of a Mission-level Declared Intent, such as accepted, re-planned, unable to proceed, failed, or completed; see 5.11

3.27 Priority Class - one of a small set of standardized categories (emergency, deadlock resolution, normal) that determines precedence between Tasks independent of the identity of the requesting Intelligent Machine; see 7.2.1

3.28 Deadlock - Conflict in which two or more Intelligent Machines cannot proceed because each is waiting on a location, resource, or action held by another

3.29 Arbitrator - party entitled to resolve Conflicts within a defined area, such as a fleet manager in a private facility or a municipality or neutral third party in public space

3.30 Emergency Command - command issued by an authority entitled to declare an emergency for an area, directing Intelligent Machines in that area to pause, return home, or relocate to a designated space; see 7.6

3.31 Divergence - condition in which an Intelligent Machine’s Observed Behavior is inconsistent with its most recently Declared Intent

## 4 Symbols and Abbreviated Terms

For the purposes of this document, the following abbreviated terms apply.

| # | Abbreviation | Full term |
| :---: | :---: | :---: |
| 4.1 | AGV | Automated Guided Vehicle |
| 4.2 | AI | Artificial Intelligence |
| 4.3 | AMR | Autonomous Mobile Robot |
| 4.4 | GPS | Global Positioning System |
| 4.5 | HRI | Human-Robot Interaction |
| 4.6 | JSON | JavaScript Object Notation |
| 4.7 | MQTT | Message Queuing Telemetry Transport |
| 4.8 | NURBS | Non-Uniform Rational B-Spline |
| 4.9 | UUID | Universally Unique Identifier |
| 4.10 | MCP | Model Context Protocol |
| 4.11 | JSONL | JSON Lines |
| 4.12 | P2P | peer-to-peer |

## 5 Shared Intent Data (What Is Shared)

### 5.1 General — Message Envelope

Every Message exchanged under this document shall include the following Message Envelope fields, in addition to the content fields specified for its data category in 5.2 through 5.10:

| Field | Description | Data Type |
| :---: | :---: | :---: |
| Message UUID | UUID uniquely identifying this individual Message instance | String format in accordance with IETF RFC 9562 |
| timestamp | date and time at which the Message was generated by the sending Intelligent Machine YYYY-MM-DDThh:mm:ss.fffZ | String format in accordance with ISO 8601-1:2019 |
| sender UUID | UUID of the Intelligent Machine that generated the Message; shall match the Intelligent Machine UUID declared under 5.2.  NOTE: This UUID is for the purposes of communicating as part of this document, and is not necessarily intended to be a unique identifier for the life of the Intelligent Machine. | String format in accordance with IETF RFC 9562 |
| data category | identifier of which of 5.2 through 5.10 the Message content represents: identity, capability, Task, Disclosure Granularity, Intent, location, Route, request, response, failure/exception, Mission Status, Observed Behavior, Emergency Command, Deadlock report [add complete list of possible values] | String |

NOTE 1 to entry: The Message timestamp (Message generation time) is distinct from any declaration, or request timestamp reported within the Message content; a Message may be generated later than the Intent it carries.

NOTE 2 to entry: The Message UUID (identifying the Message instance) is distinct from the sender UUID (identifying the Intelligent Machine) and from any UUID assigned to a Task or request.

### 5.2 Identity Data

This document specifies identity data as an independent section, consistent with the identity and description data defined in ISO 21423, across every class of Intelligent Machine within this document's scope. Each Intelligent Machine shall provide the following:

| Field | Description | Data Type |
| :---: | :---: | :---: |
| Intelligent Machine UUID | UUID uniquely identifying this Intelligent Machine, consistent with ISO 21423NOTE: This UUID is for the purposes of communicating as part of this document, and is not necessarily intended to be a unique identifier for the life of the Intelligent Machine. | String format in accordance with IETF RFC 9562 |
| manufacturer | manufacturer of the Intelligent Machine | String |
| model / type | Intelligent Machine's model or type designation | String |
| serial number | manufacturer serial number, where available | String |
| software version | current version of software running on the Intelligent Machine | Array of objects |
| physical representation | polygons or mesh representing the physical presence of the Intelligent Machine | Object (i.e. mesh) |
| integrator | system integrator responsible for the Intelligent Machine's deployment, where applicable | String |
| support provider | party responsible for ongoing maintenance and support of the Intelligent Machine | String |
| Working Space | volume or footprint required for the Intelligent Machine to safely carry out its intent, in addition to its physical representation | Object (i.e. mesh or bounding volume) |
| beacon ID | identifier broadcast by the Intelligent Machine’s Local Identity Beacon (IMG STD 0001, 5.2.2), allowing other Intelligent Machines and people to attribute Observed Behavior to it without network connectivity | String |

NOTE — Integrator, support provider, and Working Space extend the identity data model beyond what is defined in ISO 21423; the remaining fields in this table are consistent with, and expected to be harmonized against, ISO 21423 once that standard is published.

### 5.3 Capability Data

Each Intelligent Machine should provide the following capability data:

| Field | Description | Data Type |
| :---: | :---: | :---: |
| produces | information that the Intelligent Machine is able to produce and share with other Intelligent Machines participating in Intent Sharing | Array of Strings |
| consumes | information that the Intelligent Machine is able to receive or consume from other Intelligent Machines participating in Intent Sharing | Array of Strings |
| sensor suite | sensors equipped on the Intelligent Machine | Array of Strings |
| capability descriptor | functional description of what the Intelligent Machine is able to do including potential Task Cost i.e. duration to perform a task such as lifting a tote or picking up an object | Array of Strings |

### 5.4 Task Data

For each Task it undertakes, an Intelligent Machine shall provide the following, consistent with the Task and Mission interoperability data defined in ISO 21423:

| Field | Description | Data Type |
| :---: | :---: | :---: |
| Task UUID | UUID uniquely identifying this Task | String format in accordance with IETF RFC 9562 |
| Task objective | statement of what the Task accomplishes, e.g., move pallet from A to Z | Object |
| parent task UUID | UUID of the parent task in the Task Tree, where applicable | String in accordance with IETF RFC 9562 |
| child task UUID(s) | UUID(s) of any child tasks in the Task Tree, where applicable | Array of Strings in accordance with IETF RFC 9562 |
| Task location | location(s) associated with the Task, expressed per 5.8 | Object |
| Task duration | expected duration required to complete the Task | String or numeric (duration) |
| Task expected start time | date and time the Task is expected to begin | String format in accordance with ISO 8601-1:2019 |
| Task expected end time | date and time the Task is expected to complete | String format in accordance with ISO 8601-1:2019 |
| Task completion requirements | condition(s) that must be met for the Task to be considered complete | Object |

### 5.5 Disclosure Granularity

An Intelligent Machine shall disclose its Intent at the granularity of 5.5 b (Task / Subtask) , or 5.5 a (Mission), or both:

a) Mission (final goal) — the overall goal the Intelligent Machine is working toward, without disclosing incremental steps;

b) Task / Child Tasks (incremental steps) — the discrete step or steps the Intelligent Machine is currently taking toward its Mission;

EXAMPLE — The following disclosures may all describe the same underlying plan, at increasing granularity:

a) Mission-level: "proceeding to a charging dock";

b) Task-level: "moving toward dock X";

NOTE — The choice of Disclosure Granularity may vary by Intelligent Machine, by channel, and by receiving party, and may itself be a subject of policy under clause 14.

NOTE 2 — Mission-level Declared Intent need not include a deterministic path, since AI-driven planning may be nondeterministic. An Intelligent Machine declaring Intent at Mission level shall therefore report Mission Status (5.11) as its plan is accepted, changes, or fails.

### 5.6 Declared Intent and Observed Behavior

An Intelligent Machine shall report its Declared Intent at the Disclosure Granularity or granularities it supports, per 5.5. A receiving Intelligent Machine should maintain the resulting Declared Intent for each other Intelligent Machine it interacts with, updating it as new declarations are received.

Each Intelligent Machine shall make its own Observed Behavior available for comparison with its Declared Intent through the odometry it publishes under IMG STD 0001, 5.3.

Where an Intelligent Machine’s Observed Behavior diverges from its most recently Declared Intent, it shall signal that divergence using the failure and exception mechanisms of clause 9.

An Intelligent Machine may additionally reportAn Intelligent Machine should additionally report Observed Behavior that it has witnessed about another Intelligent Machine through direct observation; where reported, Observed Behavior shall be distinguished from Declared Intent in the Message data category and should be used to cross-check Declared Intent, particularly under the conditions described in clause 10.

A report of Observed Behavior about another Intelligent Machine shall identify the observed Intelligent Machine by its UUID or, where it cannot otherwise be attributed, by the beacon ID received from its Local Identity Beacon (IMG STD 0001, 5.2.2), and should include:

| Field | Description | Data Type |
| :---: | :---: | :---: |
| observed Intelligent Machine | UUID or beacon ID of the observed Intelligent Machine | String |
| observed trajectory | observed positions and times, per IMG STD 0001, 5.14 | Array of objects |
| Declared Intent reference | UUID of the Task or Mission whose Declared Intent the observation is compared against, where known | String format in accordance with IETF RFC 9562 |
| Divergence flag | whether the observer considers the Observed Behavior to diverge from the Declared Intent | Boolean |
| confidence level | confidence level of the observation | Numeric |

NOTE — Comparing Declared Intent with Observed Behavior supports troubleshooting and helps detect mislocalized, malfunctioning, or misbehaving Intelligent Machines. Confirmed Divergence feeds the Trust Score (8.7) and Black List (8.8); a Divergence that also breaches a declared zone may be recorded as a Violation Report under IMG STD 0001, 5.15.

### 5.7 Location

This document specifies location data as an independent section, consistent with the location and positioning data defined in ISO 21423, across every class of Intelligent Machine within this document's scope. For each location associated with a Task or reported as part of intent, an Intelligent Machine shall provide the following:

| Field | Description | Data Type |
| :---: | :---: | :---: |
| position | reported position of the Intelligent Machine or location, including orientation | Object |
| reference model | reference model applicable to the reported position, as defined in 6.3 | String |
| timestamp | date and time associated with the reported position | String format in accordance with ISO 8601-1:2019 |
| resolution / precision | resolution or precision of the reported position, e.g., ± 5 cm | Numeric |
| confidence level | confidence level or accuracy score for the reported position, where available | Numeric |

Unless otherwise required by the receiving channel, an Intelligent Machine shall express position using GPS coordinates (the geo/global reference model defined in 6.3). This requirement applies to every Intelligent Machine participating in Intent Sharing under this document — aerial, ground, marine, and fixed Infrastructure alike — and is not limited to industrial mobile robots operating indoors, notwithstanding the industrial-mobile-robot-specific scope of ISO 21423 itself.

Where GPS is unavailable, such as within an indoor facility, an Intelligent Machine shall instead express position using the fixed/absolute or relative reference model defined in 6.3, and shall declare which reference model applies.

NOTE — A facility-specific local coordinate frame (e.g., an indoor x, y, z frame) remains available as a fixed/absolute reference model for GPS-denied environments, but is not the default expression of location under this document.

### 5.8 Route

Where a Task involves movement (see the Task Qualifiers defined in 7.4), Intelligent Machines shall provide planned-route data as defined in ISO 21423. Route data is not required for a Task that does not involve movement. Each location within a Route shall be expressed in accordance with 5.7.

| Field | Description | Data Type | Mandatory or Optional |
| :---: | :---: | :---: | :---: |
| Route | ordered list of locations and associated times, each expressed per 5.7, or an equivalent NURBS representation | Array of objects, or Object | Mandatory  |
| expected wait time / occupancy | expected wait time or occupancy of a location along the Route | Numeric | Mandatory  |
| congestion | expected or observed congestion along the Route | Object or Numeric | Optional |

### 5.9 Environmental State

Where an Intelligent Machine's Intent depends on environmental state, such as occupancy or Infrastructure state, it shall reference that state using the identifiers and formats defined in IMG STD 0001.

### 5.10 Task Requests

This document specifies Task requests as an independent section, consistent with the Task-request and interoperability data defined in ISO 21423, across every class of Intelligent Machine within this document's scope. Where an Intelligent Machine requests that another Intelligent Machine, fleet, or Infrastructure element assign, modify, query, yield, or relinquish a Task, it shall provide the following:

| Field | Description | Data Type |
| :---: | :---: | :---: |
| request UUID | UUID uniquely identifying this request | String format in accordance with IETF RFC 9562 |
| requesting Intelligent MachineUUID | UUID of the Intelligent Machine making the request | String |
| target UUID | UUID of the Intelligent Machine element to which the request is directed | String |
| requested Task UUID | UUID of the Task the request concerns, where applicable | String |
| request type | e.g., assign, query, cancel, yield, priority-override; Emergency Commands: pause, return-home, relocate, resume (7.6) | String |
| response required flag | whether the target is required to acknowledge or respond to the request | Boolean |
| request timestamp | date and time the request was made | String format in accordance with ISO 8601-1:2019 |
| response | outcome reported by the target: accepted, rejected, or cancelled | String |

An Intelligent Machine element that receives a Task request should acknowledge it and report the outcome, using the Message Envelope and the update triggers defined in clause 12.

NOTE — This subclause defines the request/response shape for Task requests specifically. The general query mechanism used to retrieve an Intelligent Machine's full current shared Intent data is defined in 13.3; the request/response mechanism for Infrastructure coordination is specified in 11.3.

[Editor’s note: A note is in preparation mapping this request’s accept/reject/cancel mechanism (the inter-machine request, IMR) to the ISO 21423 coordination concept, showing how it can enable direct synchronous handoffs between Intelligent Machines without intermediate staging.]

### 5.11 Mission Status

An Intelligent Machine that declares Intent at Mission level shall report the Mission Status on each change, using one of the following values:

| Value | Description |
| :---: | :---: |
| accepted | the Intelligent Machine has accepted the Mission and is working toward it |
| rejected | the Intelligent Machine has declined the Mission |
| re-planned | the Intelligent Machine is still pursuing the Mission but its plan has materially changed |
| unable to proceed | the Intelligent Machine cannot currently make progress (see the states in 9.2) |
| failed | the Intelligent Machine has abandoned the Mission |
| completed | the Mission has been accomplished |

## 6. Sharing Architecture

### 6.1 Fleet-level and individual-machine-level interfaces

This document specifies intent-sharing requirements at two levels: the fleet, acting as a coordinated group of Intelligent Machines; and the individual Intelligent Machine. Each requirement in this document applies at the fleet level, the individual-machine level, or both, as stated or as clear from context.

A fleet may use a centralized, decentralized, swarm, or other agentic architecture internally, provided that the fleet, or each of its constituent Intelligent Machines, satisfies the external interface requirements of this document that apply to it.

| Value | Description |
| :---: | :---: |
| centralized | a single coordinating system plans and issues Intent on behalf of the fleet |
| decentralized | individual Intelligent Machines within the fleet plan and issue Intent independently, coordinating among themselves |
| swarm | Intelligent Machines within the fleet coordinate using local, peer-to-peer rules without a designated central or hierarchical coordinator |
| agentic | Intelligent Machine within the fleet use AI-driven, goal-directed decision-making, individually or in combination with the above |

NOTE to entry: A swarm not otherwise defined can act as a fleet made up of Intelligent Machines capable of moving in and out of the swarm and re-entering Intent Sharing as individual Intelligent Machines.

### 6.2 Communication Model

Intelligent Machines shall exchange shared Intent data using a publish/subscribe model (e.g. MQTT), in which an Intelligent Machine publishes updates to one or more channels and subscribes to the channels relevant to its operation.

Intelligent Machines should structure how they describe and exchange shared Intent context using the JSON Schema found in appendix A Annex A. The triggering conditions for publishing an Intent update are specified in clause 12; transport and Message format are specified in clause 13.

NOTE: The initial implementation contemplates an MQTT broker, but another method may be used in the future as technology evolves.

### 6.3 Location and Reference Frames

An Intelligent Machine shall declare which reference model applies to each location it reports, selected from:

a) geo/global — location expressed relative to an external geodetic datum or other global reference frame, with the datum identified; this is the default reference model required under 5.7.

b) fixed/absolute — location expressed relative to a fixed reference point within the operating environment;

c) relative — location expressed relative to another Intelligent Machine or a local reference point, with the reference point identified;

d) self-declared — location as reported directly by the Intelligent Machine, without independent verification by another Intelligent Machine;

The Intelligent Machine shall utilize geo/global if it is available.

NOTE 1 to entry: An Intelligent Machine may report a given location using more than one reference model concurrently, for example a self-declared position expressed against a global datum.

## 7 Task Prioritization Framework

### 7.1 General

Priority among Tasks shall be determined by the importance of the Task itself, independent of the identity of the requesting Intelligent Machine, fleet, or vendor, so that priority remains fair and predictable across a mixed fleet.This document standardizes priority only to the extent needed for emergency response and liveness: Priority Classes (7.2.1), Deadlock resolution (7.5), and Emergency Commands (7.6), together with the basic Arbitration process of clause 8. Priority shall not depend on the identity of the requesting Intelligent Machine, fleet, or vendor. Optimization of throughput or efficiency, and fairness policies among normal-class Tasks, are left to local orchestration (7.2.2).

### 7.2 Priority FactorsPriority Classes and Factors

#### 7.2.1 Priority Classes

Every Task shall carry a Priority Class. Where Tasks contend for the same shared resource, location, or Infrastructure element, a Task in a higher Priority Class shall take precedence over a Task in a lower Priority Class:

| Priority Class | Description |
| :---: | :---: |
| emergency (highest) | Task performed in response to an emergency by, or at the direction of, an authority entitled to declare an emergency for the area (e.g., emergency responders, a facility safety officer, or a municipal authority) |
| deadlock resolution | movement directed under 7.5 to break a Deadlock |
| normal | all other Tasks; precedence within this class is determined under 7.2.2 |

An Intelligent Machine shall not assign the emergency class to its own Task unless directed by an authority entitled to declare an emergency for the area, and the Task data shall identify that authority. Use of the emergency class shall be recorded and is subject to Trust Scoring (8.7).

NOTE — Limiting standardized priority semantics to emergency response and liveness reduces the opportunity for an Intelligent Machine, fleet, or vendor to gain advantage through self-reported priority.

#### 7.2.2 Priority within the normal class (informative)

Where two or more TasksWithin the normal Priority Class, where two or more Tasks for Intelligent Machines managed by different entities contend for the same shared resource, location, or Infrastructure element, their relative priority shall be determined using the following factors, in order of precedence, unless otherwise agreed between the participating Intelligent Machines:may be determined by local orchestration or by an Arbitrator, for example using the following factors in order of precedence:

a) the priority assigned to the parent Task by the Mission creator, propagated through the Task Tree;

b) dependencies and required ordering among the Tasks; where Tasks with more subtasks depending on its completion have higher priority over tasks with fewer subtasks.

c) the impact of each Task on other Tasks or on the overall system objective;

d) the Task Cost of each Task, which shall be calculated rather than self-declared by the performing Intelligent Machine, where a task with lower Task Cost has a higher priority over a higher Task Cost;

e) implementation-specific factors, used only as a final tie-breaker.

NOTE — Additional tie-breaking factors may be defined by implementers; this document does not mandate a specific precedence for such factors beyond a) through e).

NOTE 2 — Factors a) to c) rely on information that is largely self-reported and could be gamed (e.g., splitting a Task into many Subtasks to raise its priority under b)). They are therefore not mandated by this document.

### 7.3 Task Trees

Priority among Tasks within the same disclosed Task Tree shall follow the hierarchy of that Task Tree. Priority among Tasks within the same fleet but in different Task Trees is decided internally by the fleet and is not mandated by this document. Priority among Tasks belonging to different fleets, or to a fleet and an independent individual Intelligent Machine, shall be decided externally, using the Arbitration process defined in clause 8.

### 7.4 Task Qualifiers

An Intelligent Machine should provide one or more Qualifiers for each Task, describing attributes that affect priority determination or Arbitration.

EXAMPLE — Initial Task Qualifier values (non-exhaustive):

| Value | Description |
| :---: | :---: |
| Route / movement | the Task involves moving from one location to another through a path; Route data applies |
| stationary | the Task involves no movement |

NOTE — Additional Qualifiers may be defined by implementers and coordinated with the working group to avoid semantic collisions.

### 7.5 Deadlock Resolution

Where two or more Intelligent Machines are in Deadlock:

a) each shall report the Deadlock state (9.2), identifying the other Intelligent Machines involved;

b) if the Deadlock is not resolved within [time TBD] by their own fallback behavior, it shall be referred to the Arbitrator for the area, where one exists;

c) where no Arbitrator exists, [proposed:] the Intelligent Machine able to reach a non-interfering position with the least movement shall yield, and where this is equal, the Intelligent Machine with the lexicographically lower UUID shall yield.

Movement directed to break a Deadlock carries the deadlock-resolution Priority Class (7.2.1).

### 7.6 Emergency Commands

An authority entitled to declare an emergency for an area may issue the following Emergency Commands to the Intelligent Machines and fleets in that area. Emergency Commands shall be authenticated, and shall identify the issuing authority, the affected area (expressed per 5.7 or as a zone under IMG STD 0001, 5.10), the start time, and the expected duration where known. Each receiving Intelligent Machine shall acknowledge the command and comply, subject to its functional safety constraints.

| Command | Required behavior |
| :---: | :---: |
| pause | suspend non-emergency Tasks and hold position, moving clear first if the current position obstructs an emergency route |
| return-home | suspend non-emergency Tasks and return to the home or base location |
| relocate | move to the designated non-interfering space identified in the command |
| resume | resume normal operation |

## 8 Conflict Detection, Arbitration, and Data Quality

### 8.1 General

A Conflict exists when the Declared Intent and Observed Behavior of two or more Intelligent Machines cannot be simultaneously satisfied. This document defines a model for detecting such Conflicts and resolving them through the priority rules of clause 7 and the Arbitration process of 8.3, rather than through ad hoc negotiation between the Intelligent Machines involved. Where two or more Intelligent Machines instead report inconsistent Intent about the same underlying fact, rather than contending for the same resource, that Conflict is resolved under 8.4.

### 8.2 Detecting Competing Intents

An Intelligent Machine, or an arbitrating fleet or Infrastructure element acting on Intelligent Machines' behalf, shall evaluate Declared Intent for overlapping use of location, resource, or Infrastructure element, using the location and Route data specified in 5.7 and 5.8, and shall treat an overlap within applicable timing margins as a Conflict.

### 8.3 Arbitration Process

Where a Conflict is detected, it shall be resolved using the priority factors and precedence order defined in 7.2 and 7.3. The outcome of Arbitration shall be communicated to all affected Intelligent Machines as an update to Declared Intent for the deprioritized Task or Tasks.

Where an Arbitrator exists for the area, Conflicts between Tasks of different fleets should be referred to it; where none exists, the Priority Classes of 7.2.1 and the Deadlock resolution rule of 7.5 apply. Only the information needed to evaluate the Conflict should be disclosed to an Arbitrator.

NOTE — A fleet manager’s claim to reserved use of an area should be expressed as a zone under IMG STD 0001, 5.10, with its issuing authority identified, and need be honored by other fleets only where that authority governs the area.

### 8.4 Conflicting Reports of Intent

When two or more Intelligent Machines report Conflicting Declared, Intent or Observed Behavior for the same Task, location, or resource, and the Conflict is not a matter of Task priority under 7.2, the Conflict shall be resolved, unless otherwise agreed between the participating Intelligent Machines, using the following factors in order of precedence:

a) the confidence level associated with each reported intent;

b) the Trust Score of the reporting Intelligent Machine;

c) the recency of each report;

d) where the reported Intent concerns position data, the Covariance associated with each reported position.

NOTE — Additional factors, such as the software or operating-system version of the reporting Intelligent Machine, may be used as tie-breaking criteria; this document does not mandate a specific precedence for such factors beyond a) through d).

### 8.5 De-Duplication

Intelligent Machines should perform De-Duplication on incoming reports of Intent to avoid representing the same Declared Intent or Observed Behavior redundantly.

### 8.6 Confirmation Without Proliferation

When multiple Intelligent Machines independently report the same Observed Behavior, other Intelligent Machines should treat this as increased confidence in that Declared Intent or Observed Behavior rather than as a proliferation of separate, redundant records.

### 8.7 Trust Scoring

Intelligent machines should maintain a Trust Score for other Intelligent Machines, based on the historical accuracy of their Declared Intent and the reliability with which their Observed Behavior matched what they declared. Trust Scores shall be associated with individual Intelligent Machine UUIDs rather than with a manufacturer, model, or fleet. Divergence between Declared Intent and Observed Behavior, whether signaled by the Intelligent Machine itself or reported by peers (5.6), is a primary input.

### 8.8 Black Listing

An Intelligent Machine whose Declared Intent is confirmed to diverge from its Observed Behavior more than once in a twenty four hour period, without adequate signaling under clause 9, should be added to a Black List,should be added to a Black List in accordance with the graduated listing, owner-notification, and recovery model of IMG STD 0001, 9.4 and 9.5, and its subsequent Declared Intent should be down-weighted or excluded accordingly from Arbitration under section 8.3.

## 9 Failure, Exception, and Degraded-State Signaling

### 9.1 General

Where an Intelligent Machine cannot execute its Declared Intent, whether due to a fault, an obstruction, a Conflicting priority, or another cause, it shall communicate that condition to other Intelligent Machines as specified in this clause.

### 9.2 States To Be Signaled

An Intelligent Machine shall signal the following states, where applicable, in addition to any Predicted Future State reported under 9.3:

EXAMPLE — Initial state values (non-exhaustive):

| Value | Description |
| :---: | :---: |
| failure | the Intelligent Machine has experienced a fault preventing it from carrying out its Declared Intent |
| degraded | the Intelligent Machine is operating at less than its expected efficiency (e.g., moving more slowly than expected, or a faulty sensor limiting its ability to perceive its environment) |
| idle | the Intelligent Machine is not currently executing a Task, i.e. the original Task was canceled or completed |
| stuck / needs help | the Intelligent Machine cannot proceed and requires external intervention |
| obstacle in path | the Intelligent Machine has detected an obstacle obstructing its declared Route or Intent |
| waiting for input | the Intelligent Machine requires input, whether from a human, another Intelligent Machine, or infrastructure, before it can proceed |
| charging | Charging or fueling at a charging or fueling station |
| deadlocked | the Intelligent Machine cannot proceed because of mutual waiting with other Intelligent Machines; their UUIDs shall be reported (7.5) |
| starved | the Intelligent Machine is ready to work but is waiting for work or material to be supplied |
| emergency hold | the Intelligent Machine is paused, returning home, or relocated under an Emergency Command (7.6) |

[Editor’s note: These state values are to be aligned with the eleven robot states (e.g., charging, idle, blocked, starved, executing mission) in the chart circulated following the 10/22 workshop, and with IMG STD 0002, 9.1.]

### 9.3 Predicted Future State

An Intelligent Machine should additionally disclose its Predicted Future State from 9.2, where available, to support other Intelligent Machines' Arbitration (clause 8) and Route planning.  The Predicted Future State shall include the anticipated start time of the Predicted Future State and should include the end time of the Predicted Future State to the extent it is available.

## 10 Handling Missing, Delayed, or Stale Intent

### 10.1 General

Interoperability shall not depend on every Intent Message being received. This clause defines default behavior for an Intelligent Machine when Declared Intent from another Intelligent Machine is missing, delayed, or Stale.

### 10.2 Default Behavior

Where an Intelligent Machine does not receive an expected update to another Intelligent Machine’s Declared Intent within the time period applicable to the receiving channel (see 10.3), it shall treat that Intelligent Machine's Intent as Stale and shall rely on Observed Behavior where available, and by the environmental state reported under IMG STD 0001, rather than assuming the previously Declared Intent remains valid without Qualification.

NOTE — The specific fallback behaviors available to an Intelligent Machine (e.g., stop, yield, hold position, request confirmation) are implementation-specific and are expected to be elaborated in a future draft, potentially in coordination with the IMG Human-Robot Interaction working group where a human is present.

### 10.3 Staleness Thresholds

The time period after which Intent is considered Stale shall be defined per receiving channel (see clause 13), taking into account the frequency and timing provisions of clause 12.

## 11 Infrastructure Coordination

### 11.1 General

This document establishes a shared protocol for coordinating between Intelligent Machines and Infrastructure that Intelligent Machines depend on to carry out their intent, such as doors, elevators, lifts, conveyors, and traffic control systems.

### 11.2 Infrastructure Participants

EXAMPLE — Initial Infrastructure participant values (non-exhaustive; see also the Infrastructure element types defined in IMG STD 0001, 5.10):

| Value | Description |
| :---: | :---: |
| door / gate | door, gate, or other passage an Intelligent Machine's Route may depend on |
| elevator / lift | vertical transport an Intelligent Machine's Route may depend on |
| conveyor | automated material-handling system an Intelligent Machine's Task may depend on |
| traffic light | signal-controlled intersection an Intelligent Machine's Route may depend on |
| weather station | fixed sensor providing environmental condition data relevant to Route or Task planning |
| instrumented shelving | storage infrastructure capable of reporting its own state relevant to a Task |

### 11.3 Coordination Protocol

An Intelligent Machine whose Declared Intent depends on the state or cooperation of an Infrastructure element shall declare that dependency as part of its Task data or Route, and shall treat the Infrastructure element's reported state (IMG STD 0001, 5.11) as authoritative for Arbitration purposes (clause 8).

A request directed to an Infrastructure element, and that element's response, shall use the request/response query mechanism defined in 13.3 (full-model query), rather than a mechanism unique to this subclause. An Infrastructure element that receives a request tied to another Intelligent Machine's Declared Intent should acknowledge that request and report its resulting state change as required by IMG STD 0001, 5.11.

NOTE — How Infrastructure systems are physically integrated with, or certified for use by, Intelligent Machines is left to each vendor and facility and is out of scope of this document; see 1.1 d).

## 12 Update Frequency and Timing (Triggers)

### 12.1 General

An Intelligent Machine shall publish an update to its shared Intent data upon occurrence of any of the triggering events defined in 12.5defined in 12.3, in addition to any periodic update schedule the receiving channel requires, and consistent with the certainty-based, message-size, and zoning provisions of 12.2 through 12.3.

### 12.2 Zoning Rules

Intelligent Machines should increase update frequency in zones of higher operational significance, such as intersections or congested areas, relative to lower-significance zones.

Intelligent Machines should increase the update rate of Declared Intent when another Intelligent Machine is within [proximity threshold TBD], consistent with IMG STD 0001, 7.4.

### 12.3 Triggering Events

An Intelligent Machine shall publish an update:

a) on assignment of a new Task;

b) on change other than a change of location consistent with a previously declared Route or Predicted Future State;

c) on detection of a Conflict;

d) on failure or exception (clause 9);

e) on any change of Mission Status (5.11);

f) on receipt of an Emergency Command (7.6);

e)g) on any other implementation-defined trigger.

## 13 Transport and Sharing Mechanics

### 13.1 Transport Layer

Intelligent Machines shall use MQTT as the transport layer for publish/subscribe exchange of shared Intent data, organized as a broker/topic model in which each channel referenced in 6.2 corresponds to an MQTT topic.

NOTE 1 to entry: This document does not preclude an Intelligent Machine from additionally supporting peer-to-peer (P2P) exchange for point-to-point use cases (e.g., direct full-model query per 13.3); MQTT is mandated for the publish/subscribe channel model specifically.

NOTE 2 to entry: All Intelligent Machines participating within a given Broker’s domain shall use the transport and protocol version advertised by that Broker (IMG STD 0001, 8.5). Should a superior, widely adopted transport emerge, the working group intends to define a migration path in a future edition.

### 13.2 Real-Time Updates

Transient Intent data shall be published as real-time updates as it becomes available, subject to the frequency provisions of clause 12.

### 13.3 Full-Model Query

In addition to real-time updates, an Intelligent Machine shall support a query mechanism through which another Intelligent Machine may request its full current set of Declared Intent data, or a defined subset of it, such as its current Task Tree or Route, rather than relying solely on incremental updates. This query mechanism may use MQTT request/response topics, a direct peer-to-peer (P2P) connection, or both, and underlies the Task-request mechanism specified in 5.10 and the Infrastructure request mechanism specified in 11.3.

### 13.4 Message Format

Intelligent Machines shall encode shared Intent Messages using JSON , conforming to IETF RFC 8259. Intelligent Machines should use JSON Lines (JSONL) — one JSON object per line — for streamed or logged sequences of Shared Intent Messages, such as a sequence of Task requests or Declared Intent updates.

### 13.5 Channel Selection

An Intelligent Machine shall select the channel (topic) appropriate to the data category of the Message and to the triggering event that generated it.

### 13.6 Broker Governance and Access

Brokers used for Intent Sharing shall meet the registry, governance, and access-control provisions of IMG STD 0001, 8.5 to 8.7. Declared Intent may carry a sensitivity classification (e.g., restricted, for deliveries a client prefers not to disclose), which the Broker shall enforce.

## 14 Policies, Governance, and Desired Effect of Communications

### 14.1 General

The priority factors, Arbitration process, and disclosure granularities defined in this document are established and maintained through the Guild's working-group governance process, rather than unilaterally by any single vendor or fleet operator, so that they remain applicable and fair across a mixed fleet.

### 14.2 Desired Effect of Communications

The intent-sharing mechanisms defined in this document are intended to achieve, among other outcomes:

a) avoidance of congestion, and other physical Conflicts between Intelligent Machines;

b) prevention of deadlock and livelock in shared spaces;

c) fair and predictable allocation of priority across a mixed fleet;predictable, identity-independent priority for emergency response and Deadlock resolution across a mixed fleet;

d) graceful, safe degradation when Expected Intent is missing, delayed, or stale;

e) efficient use of shared Infrastructure and reduction of idle or waiting time.

## Bibliography

[No informative references are included in this working draft. This clause is retained as a placeholder per ISO document structure and will be populated as background sources are identified.]

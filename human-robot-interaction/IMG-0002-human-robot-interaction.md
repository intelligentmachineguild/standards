**IMG/WD 0002 (Working Draft 1)**

# Human-Robot Interaction for Intelligent Machines

*Intelligent Machine Guild*

Status: Working Draft 1 — for internal Guild working group review. Not yet balloted or approved. Contents subject to change.

## Contents

- [Foreword](#foreword)
- [Introduction](#introduction)
- [1 Scope](#1-scope)
  - [1.1 Out of scope](#11-out-of-scope)
- [2 Normative References](#2-normative-references)
- [3 Terms and Definitions](#3-terms-and-definitions)
- [4 Symbols and Abbreviated Terms](#4-symbols-and-abbreviated-terms)
- [s5 General — Cue Pairing Requirement](#s5-general--cue-pairing-requirement)
  - [5.1 Dual-cCue requirement](#51-dual-ccue-requirement)
  - [5.2 Uniqueness across items](#52-uniqueness-across-items)
  - [5.3 Cue catalog documentation](#53-cue-catalog-documentation)
  - [5.4 Cueing through mobile device](#54-cueing-through-mobile-device)
  - [5.5 Single-modality substitution](#55-single-modality-substitution)
  - [5.6 Accessibility floor](#56-accessibility-floor)
  - [5.7 Cue Intensity](#57-cue-intensity)
  - [5.8 Intrusiveness levels](#58-intrusiveness-levels)
  - [5.9 Visual-only presentation and proximity-based audio](#59-visual-only-presentation-and-proximity-based-audio)
- [6 Identity, Ownership, and Risk Disclosure](#6-identity-ownership-and-risk-disclosure)
  - [6.1 General](#61-general)
  - [6.2 Static vs. event-driven disclosure](#62-static-vs-event-driven-disclosure)
  - [6.3 Local identification without connectivity](#63-local-identification-without-connectivity)
- [7 Privacy Disclosure](#7-privacy-disclosure)
  - [7.1 General](#71-general)
  - [7.2 Unauthorized-user preferences](#72-unauthorized-user-preferences)
- [8 Intent Communication](#8-intent-communication)
  - [8.1 General](#81-general)
  - [8.2 Advance notice](#82-advance-notice)
  - [8.3 Audience determination](#83-audience-determination)
- [9 Risk, Status, and Escalation Signaling](#9-risk-status-and-escalation-signaling)
  - [9.1 Operational Mode](#91-operational-mode)
  - [9.2 Problem escalation](#92-problem-escalation)
- [10 Canonical Interaction Primitives](#10-canonical-interaction-primitives)
  - [10.1 General](#101-general)
  - [Physical Cues: Add this as a subsection](#physical-cues-add-this-as-a-subsection)
  - [10.2 Composability](#102-composability)
  - [10.3 Convergence intent](#103-convergence-intent)
- [11 Multi-User and Multi-Input Conflict Handling](#11-multi-user-and-multi-input-conflict-handling)
  - [11.1 General](#111-general)
  - [11.2 Precedence factors](#112-precedence-factors)
  - [11.3 Crowd and density handling](#113-crowd-and-density-handling)
  - [11.4 Active/passive role communication](#114-activepassive-role-communication)
- [12 Accessibility and Cue Design Requirements](#12-accessibility-and-cue-design-requirements)
  - [12.1 Visual primitive coding](#121-visual-primitive-coding)
  - [12.2 Acoustic primitive support for visually impaired personnel](#122-acoustic-primitive-support-for-visually-impaired-personnel)
  - [12.3 Reference alignment](#123-reference-alignment)
- [13 Communication Failure](#13-communication-failure)
  - [13.1 Fallback on communication failure](#131-fallback-on-communication-failure)
  - [13.2 Degraded-mode disclosure](#132-degraded-mode-disclosure)
- [14 Human to Robot Communication](#14-human-to-robot-communication)
  - [14.1 General](#141-general)
  - [14.2 Authorization and identity establishment](#142-authorization-and-identity-establishment)
  - [14.3 Command input methods](#143-command-input-methods)
  - [14.4 Minimum command set](#144-minimum-command-set)
  - [14.5 Unauthorized-user input](#145-unauthorized-user-input)
  - [14.5a Intelligent Machine needing assistance](#145a-intelligent-machine-needing-assistance)
  - [14.6 Passenger and role declaration](#146-passenger-and-role-declaration)
  - [14.7 Human presence sensing](#147-human-presence-sensing)
  - [14.8 Universal Commands and Acknowledgement](#148-universal-commands-and-acknowledgement)
  - [14.9 Mobile Query](#149-mobile-query)
- [15.0 Closed Loop Communication](#150-closed-loop-communication)
- [Bibliography](#bibliography)

---

## Foreword

The Intelligent Machine Guild (IMG) is an industry-led, founder-led organization whose mission is to advance Intelligent Machines from isolated innovations into trusted, interoperable systems through shared standards, collective learning, and global collaboration.

This document was prepared by an IMG cross-industry working group as one of several standards efforts launched by the Guild. It has a defined relationship to sibling IMG working group efforts, including Shared World Model, Robot Intent Sharing, and Task & Environment Semantics; see 1.1 for how work is divided among them.

## Introduction

Intelligent Machines — mobile robots, autonomous vehicles, aerial systems, and the fixed infrastructure that senses and coordinates with them — increasingly operate side by side with people in shared physical spaces: warehouses, campuses, roadways, sidewalks, homes, and public facilities. A person sharing that space with an Intelligent Machine cannot see the machine's internal state or plan, and today has no vendor-neutral way to reliably understand what the machine is about to do, what mode it is in, or what to do if something goes wrong. Each vendor currently invents its own lights, sounds, screens, and gestures, so the same signal can mean different — sometimes contradictory — things depending on which manufacturer built the machine in front of a person. Likewise Intelligent Machines currently do not have a universal method to receive information from humans. This undermines the predictable interaction that shared work and public spaces depend on, and the interoperability the IMG’s mission calls for. Having a defined method of bi-directional human robot interaction leads to increased behavioral trust, and increased adoption of Intelligent Machines.

This document defines the minimum set of things an Intelligent Machine must be able to communicate to a human sharing its space, and establishes a foundational requirement that runs through the entire document: every distinct piece of information a machine communicates to a human shall be paired with its own unique Visual Cue and its own unique Audio Cue, so that a person can reliably tell one kind of message from another regardless of which vendor's machine they are standing near, and regardless of whether that person primarily relies on sight or on hearing. This document also defines the basic methods humans can use to communicate to Intelligent Machines.

## 1 Scope

The Human-Robot Interaction (HRI) standard establishes standard, vendor-neutral methods for robots to communicate intended actions, current state, and operationally significant status information to humans sharing their workspace, sufficient to support predictable and accessible interaction. This document also defines the basic methods humans can use to communicate to Intelligent Machines.

This document specifies requirements across six core functional areas:

a) Intent Communication — standardized methods for robots to signal planned actions, trajectory, and upcoming operational changes prior to execution;

b) Status Signaling — standardized signaling to meet expectations and to disclose operational status conditions within shared workspaces, independent of, and without altering, any functional safety framework governing the underlying machine (see 1.1);

c) Multi-User & Multi-Input Conflict Handling — priority rules and arbitration frameworks, including spatial "spheres of influence" (proximity, object/human density, and local vs. remote command priority), for resolving conflicting human inputs and interactions, in support of building behavioral trust;

d) Minimal Status Model — mandatory baseline status information (system health, active protective or reduced-function modes, alerts, and failure modes) that must be continuously perceptible to nearby personnel;

e) Canonical Interaction Primitives — standardized visual, acoustic, and motion-based primitives across vendors. Visual primitives shall incorporate spatial ordering/pattern coding (e.g., standardized signal positioning for color-blind accessibility), and acoustic cues shall support visually impaired personnel.

f) Human communication of identity, authorization, intent, instructions, and consent to Intelligent Machines.consent to Intelligent Machines, including a limited universal set of gestures and spoken commands, Acknowledgement of every human input, and an offline-capable Mobile Query method (see Clause 14).

Running through the first five areas is a single cross-cutting requirement: for each discrete item of information a robot communicates to a human under this document, the robot shall provide a unique Visual Cue and a unique Audio Cue for that item, distinguishable from the Visual Cue and Audio Cue used for every other item this document requires or permits it to communicate, except where single-modality or visual-only presentation is permitted under 5.5 and 5.9 (see Clause 5). For human communication to Intelligent Machines, the information can be communicated either through a Visual Cue OR an Audio Cue.

### 1.1 Out of scope

The following are outside the scope of this document:

- social robots whose primary purpose is companionship or entertainment (toys);

- functional safety architecture — hard safety-rated performance levels, safety stop circuits, and risk assessments, which remain governed by established functional safety standards such as ISO 13849, ISO 10218, or IEC 62061. Nothing in this document alters, augments, substitutes for, or is contingent on those functional safety requirements; where a human-perceptible status disclosure required elsewhere in this document happens to coincide with a state also defined by such a framework, that coincidence does not bring functional safety architecture itself into the scope of this document; to the extent any requirement in this standard conflicts with a safety standard, the safety standard takes priority;

- full user interface, graphic layout, or aesthetic design choices, which remain vendor-specific;

- the machine-readable intent schema robots use to coordinate with one another (see the IMG Robot Intent Sharing working group);

- how tasks and capabilities are described (see the IMG Task & Environment Semantics working group);

- how environmental state itself is represented and synchronized across robots (see the IMG Shared World Model working group, IMG STD 0001);

- internal triage, fleet-operator, and engineering-console communication that is not perceptible to people physically sharing the robot's workspace (a human-machine-interface concern for each vendor's operations tooling, not a human-robot interaction concern);

- marketing, public-relations, and broad public-education messaging about Intelligent Machines, except to the extent such messaging must remain consistent with the disclosure content this document requires (e.g., a manufacturer's marketing materials shall not contradict the identity, ownership, or privacy disclosures required under Clause 6 and Clause 7).

- Cyber Security which is handled by other standards such as ISO 2700X, IEC 62443

**NOTE — Cross-references to sibling IMG working group documents will be updated with formal document numbers once those documents reach working-draft status.**

## 2 Normative References

The following documents are referred to in the text in such a way that some or all of their content constitutes requirements of this document. For dated references, only the edition cited applies. For undated references, the latest edition of the referenced document (including any amendments) applies.

- IMG STD 0001, *Shared World Model for Intelligent Machines*

- IETF RFC 8259, *The JavaScript Object Notation (JSON) Data Interchange Format*

- ISO 8601-1:2019, *Date and time — Representations for information interchange — Part 1: Basic rules*

- IETF RFC 9562, *Universally Unique IDentifiers (UUIDs)*

- ISO 7000, *Graphical symbols for use on equipment — Registered symbols*

- Web Content Accessibility Guidelines (WCAG) 2.1 or the latest published W3C recommendation in force at time of implementation

- ISO 2700X

- IEC 62443

NOTE 1 — ISO 13849, ISO 10218, and IEC 62061 are identified in 1.1 as the governing documents for functional safety architecture and are excluded from the scope of this document. They are cited here informatively only; nothing in this document depends on, incorporates, or alters their requirements.

NOTE 2 — The working group has not yet settled on a single accessibility reference appropriate across all jurisdictions in scope (see the industrial/non-industrial placeholder in the Foreword); WCAG 2.1 is cited as a working baseline and may be supplemented or replaced (e.g., with a jurisdiction-specific accessibility standard such as the ADA Standards for Accessible Design) before balloting.

## 3 Terms and Definitions

For the purposes of this document, the following terms and definitions apply. Terms 3.1 through 3.5 are adapted from IMG STD 0001, Clause 3; they are restated here, with wording adjusted for Human-Robot Interaction context, rather than incorporated purely by cross-reference, since the working group expects this document's usage of them to diverge from IMG STD 0001's over time. Where this document's definition differs from IMG STD 0001, this document's definition governs for the purposes of this document. IMG STD 0001 defines a number of additional terms specific to shared-world-model data exchange (e.g., world model, observation, digital twin, trust score) that are not restated here because they are not otherwise used in this document; consult IMG STD 0001, Clause 3 directly if needed.

Terms defined in this Clause are capitalized wherever they are used elsewhere in this document in their defined sense. Definitions below are ordered so that each definition depends only on terms already defined earlier in this Clause; none references a term number defined later in this Clause.

**3.1 Intelligent Machine** mobile or fixed robotic system capable of autonomous or semi-autonomous sensing, decision-making, or physical action, that communicates with, or is otherwise perceptible to, humans sharing its workspace

Note 1 to entry: Adapted from IMG STD 0001, 3.1, which defines this term relative to shared world model data rather than to human perceptibility.

**3.2 Fleet** group of Intelligent Machines controlled and monitored by a common system.

**3.3 Agent** uniquely identifiable participant addressed under this document, whether an individual Intelligent Machine, a Fleet, or human.

Note 1 to entry: A Fleet may itself constitute a single Agent, or its constituent Intelligent Machines may each constitute separate Agents, depending on deployment.

**3.4 Affected Personnel** person present in or near an Intelligent Machine's operating envelope who has not been granted role- or credential-based permission to direct, train, program, pause, or otherwise interact with the machine beyond its baseline interactions, and whose experience or well-being may be affected by its actions, regardless of whether that person has any task-related relationship to the machine.

Note 1 to entry: Referred to informally as a *bystander* or *passerby*.

**3.5 Authorized Personnel** person who has been granted permission, by role or credential, to direct, train, program, pause, or otherwise interact with an Intelligent Machine beyond the baseline interactions available to Affected Personnel

Note 1 to entry: Categories of Authorized Personnel identified by the working group include, without limitation, operators, technicians, super users, and emergency responders.

**3.6 Visual Cue** light, motion, projection, gesture, on-robot display, or other visually perceptible signal that an Intelligent Machine presents to communicate a specific item of information to a human

**3.7 Audio Cue** voice announcement, tone, horn pattern, or other audibly perceptible signal that an Intelligent Machine presents to communicate a specific item of information to a human

**3.8 Haptic Cue** touch, vibration, or physically perceptible signal that an Intelligent Machine presents to communicate a specific item of information to a human.

**3.9 Cue Pair** combination of one Visual Cue and one Audio Cue assigned to a single item of information under this document

**3.10 Cue Catalog** documented registry mapping each item of information an Intelligent Machine communicates under this document to its assigned Cue Pair

**3.11 Cue Uniqueness** property of a Cue Pair whereby its Visual Cue is distinguishable from the Visual Cue of every other Cue Pair in the same Intelligent Machine's Cue Catalog, and its Audio Cue is likewise distinguishable from the Audio Cue of every other Cue Pair in that catalog

**3.12 Canonical Interaction Primitive** standardized visual, acoustic, or motion-based building block, defined or referenced by this document, from which an Intelligent Machine's Cue Catalog is composed

**3.13 Intent Communication** communication by an Intelligent Machine of an action it has not yet taken but plans to take, as distinct from communication of its current or past state

**3.14 Minimal Status Model** baseline set of system health, active protective or reduced-function mode, alert, and failure-mode information that this document requires to be continuously perceptible to Affected Personnel near an Intelligent Machine

**3.15 Sphere of Influence** spatial region around an Intelligent Machine, or around a human interacting with it, within which proximity, human or object density, or command source (local vs. remote) affects the priority given to a command or interaction under Clause 11

**3.16 Local Command** instruction given to an Intelligent Machine by a human physically present at or near the machine

**3.17 Remote Command** instruction given to an Intelligent Machine by a human, or by automation acting on a human's behalf, who is not physically present at the machine (e.g., a teleoperator or a scheduling system)

**3.18 Directive Provider** person or entity, which may be an artificial intelligence system, that supplies the task, program, or instruction an Intelligent Machine is currently executing

**3.19 Severity Level** classification assigned to a known or unexpected problem detected or reported at an Intelligent Machine, used to determine the urgency of a response and the audience to whom it must be reported for resolution

**3.20 Escalation** process by which an unresolved problem detected or reported at an Intelligent Machine is communicated to a person or system with the authority or capability to resolve it, together with an associated Severity Level

**3.21 Operational Mode** one of a defined set of mutually exclusive states describing what an Intelligent Machine is currently doing at a system level (e.g., normal operation, maintenance, emergency response, charging, idle, teleoperation, or training), as distinct from Intent Communication, which concerns a specific future action

**3.22 Bystander** Affected Personnel who does not intend to interact with an Intelligent Machine (e.g., a person crossing its path in a public area)

**3.23 Acknowledgement** Cue by which an Intelligent Machine confirms that it has received a human input and indicates whether it has accepted, declined, or not understood that input

**3.24 Universal Command** one of a limited, standardized set of spoken words or gestures (informally “magic words”) that an Intelligent Machine recognizes regardless of manufacturer

**3.25 Intrusiveness Level** degree to which a Cue demands a person’s attention, ranging from information available only on request to an audible alert (see 5.8)

**3.26 Mobile Query** interaction in which a person uses a personal mobile device to retrieve information from, or send input to, an Intelligent Machine (e.g., via QR code, Bluetooth Low Energy, or augmented reality)

## 4 Symbols and Abbreviated Terms

| # | Abbreviation | Full term |
| :---: | :---: | :---: |
| 4.1 | ADA | Americans with Disabilities Act |
| 4.2 | AR | augmented reality |
| 4.3 | HRI | human-robot interaction |
| 4.4 | MFA | multi-factor authentication |
| 4.5 | RFID | Radio-Frequency Identification |
| 4.6 | SLA | Service-Level Agreement |
| 4.7 | SLO | Service-Level Objective |
| 4.8 | UWB | Ultra-Wideband |
| 4.9 | UX | user experience |
| 4.10 | WCAG | Web Content Accessibility Guidelines |

For the purposes of this document, the following abbreviated terms apply, in addition to those defined in IMG STD 0001, Clause 4.

| # | Abbreviation | Full term |
| :---: | :---: | :---: |
| 4.1 | ADA | Americans with Disabilities Act |
| 4.2 | AR | augmented reality |
| 4.3 | HRI | human-robot interaction |
| 4.4 | MFA | multi-factor authentication |
| 4.5 | RFID | Radio-Frequency Identification |
| 4.6 | SLA | Service-Level Agreement |
| 4.7 | SLO | Service-Level Objective |
| 4.8 | UWB | Ultra-Wideband |
| 4.9 | UX | user experience |
| 4.10 | WCAG | Web Content Accessibility Guidelines |

## s5 General — Cue Pairing Requirement

### 5.1 Dual-cCue requirement

For every item of information that this document requires (SHALL) or recommends (SHOULD) an Intelligent Machine to communicate to a human, that machine shall provide:

a) a Visual Cue for that item; andor

b) an Audio Cue for that item,

together forming a Cue Pair, except where 5.4 permits a single-modality substitute.except where 5.5 permits a single-modality substitute or 5.9 permits visual-only presentation.

### 5.2 Uniqueness across items

Within a single Intelligent Machine, no two items of information communicated under this document shall share the same Visual Cue, and no two items of information communicated under this document shall share the same Audio Cue. Cue Uniqueness shall be maintained even as new items are added to a Cue Catalog over time.

### 5.3 Cue catalog documentation

A manufacturer shall maintain a Cue Catalog for each Intelligent Machine model, mapping every item of information that model communicates under this document to its assigned Cue Pair, and shall make that catalog available to operators, Authorized Personnel, and, at minimum in summary form, to Affected Personnel (e.g., via placard, signage, or a publicly accessible reference).

### 5.4 Cueing through mobile device

A manufacturer may also provide bluetoothBluetooth connectivity and provide audio and visual cues to Affected Personnel over their digital devices (i.e. cell phones, etc)(e.g., mobile phones).See 14.9 for the minimum offline-capable Mobile Query method, which corresponds to the lowest Intrusiveness Level in 5.8.

### 5.5 Single-modality substitution

Where a manufacturer can demonstrate that a specific Visual Cue or Audio Cue is not technically feasible for a given Intelligent Machine form factor, the corresponding item may be communicated through its remaining modality alone, provided that:

a) the single remaining cue still satisfies the uniqueness requirement of 5.2; and

b) the limitation and its rationale are recorded in the Cue Catalog required under 5.3.

This substitution shall not be used for any item required under Clause 9 (Liability, Status, and Escalation Signaling).

### 5.6 Accessibility floor

A Cue Pair shall not rely on color alone to distinguish one Visual Cue from another, and shall not rely on pitch or volume alone to distinguish one Audio Cue from another; see Clause 12 for the accessibility requirements that apply to cue design.

### 5.7 Cue Intensity

Audio Cues shall be audible above the ambient noise of the environment, but only to the extent necessary to transmit information to the Affected Personnel in the Intelligent Machine’s Sphere of Influence to minimize sound pollution.

Visual Cues shall be perceivable and distinguishable in the environment (brightness, size), but only to the extent necessary to transmit information to the Affected Personnel in the Intelligent Machine’s Sphere of Influence to minimize light pollution.

Haptic cues, to the extent they are utilized, shall be perceivable in the environment (intensity, duration), but only to the extent necessary to transmit information to the Affected Personnel in the Intelligent Machine’s Sphere of Influence to minimize sensory overload.

### 5.8 Intrusiveness levels

Cues shall be no more intrusive than is needed to convey an item to its intended audience. The manufacturer shall assign each item in the Cue Catalog to one of the following Intrusiveness Levels, and should use the lowest level adequate to the item’s urgency and audience:

| Level | Description | Typical use |
| :---: | :---: | :---: |
| 1 — On request | detailed information retrievable on demand through a display, voice query, or Mobile Query (14.9); not pushed to the person | identity, ownership, and privacy details (Clauses 6 and 7); technician detail (8.3) |
| 2 — Glanceable | passive Visual Cue perceptible at a glance (e.g., steady light, status display, floor projection); no audio | Operational Mode (9.1); routine motion primitives (10.1) |
| 3 — Active visual | flashing or animated Visual Cue intended to attract attention | imminent change of motion; waiting for human action |
| 4 — Audible | Audio Cue, with intensity scaled to the distance of the nearest person in the Sphere of Influence (see 5.7) | a person is within the machine’s path, or the item requires a person’s action |

An Intelligent Machine may escalate an item to a higher Intrusiveness Level when the intended person does not respond, and should return to the lower level once the condition has cleared.

### 5.9 Visual-only presentation and proximity-based audio

Notwithstanding 5.1, a Canonical Interaction Primitive designated “visual-only; audio on proximity” in 10.1 may be presented by its Visual Cue alone, provided the Intelligent Machine also presents the corresponding Audio Cue whenever a person is detected within [proximity threshold TBD] of the machine or its intended path. This avoids continuous audio from many machines in shared spaces, while ensuring that a person who is close enough to be affected — including a person who cannot see the Visual Cue (see 12.2) — still receives the Audio Cue.

Visual-only presentation shall not be used for items required under Clause 9 or for any item assigned Intrusiveness Level 4.

NOTE: Visual Cues should be minimally intrusive (e.g., steady or slowly animated light, low-cost floor projection) rather than bright flashing, consistent with 5.7.

## 6 Identity, Ownership, and Risk Disclosure

### 6.1 General

An Intelligent Machine shall communicate the following identity and risk information to Affected Personnel and Authorized Personnel, each item paired with a unique Cue Pair, or made available on continuous or on-demand display where continuous novel cueing is impractical for static information (see 6.2).

| Item | Requirement | Example Visual Cue | Example Audio Cue |
| :---: | :---: | :---: | :---: |
| Directive Provider / programmer (which may be an AI system) | SHALL | Dedicated status-panel field or QR/AR-resolvable marker | Voice announcement on query ("Operating under program X") |
| Manufacturer and model number | SHALL | Nameplate/decal or a status-panel field or QR/AR resolvable marker | Voice announcement on query |
| Legal owner of the physical device | SHALL | Status-panel field or QR/AR-resolvable marker | Voice announcement on query |
| Party responsible for / insuring the device | SHALL | Status-panel field or QR/AR-resolvable marker | Voice announcement on query |
| Operator / License holder (where a license is required for operation) | SHALL | Status-panel field or QR/AR-resolvable marker | Voice announcement on query |
| Contact information | SHALL | Status-panel field or QR/AR-resolvable marker | Voice announcement on query |
| Unique Identifier (UUID) | SHALL | Status-panel field or QR/AR-resolvable marker | Voice announcement on query |

### 6.2 Static vs. event-driven disclosure

Items under 6.1 are largely static and need not be continuously re-signaled to Affected Personnel; a manufacturer satisfies the Visual Cue requirement for a static item through a persistent, legible marking (nameplate, decal, or scannable marker) and satisfies the Audio Cue requirement through an on-demand voice response to a query, provided the Cue Pair remains unique per 5.2. Unprompted cueing is required only where an item changes during operation (e.g., a change of Directive Provider mid-task) when it detects the presence of humans for a period of 24 hours.

### 6.3 Local identification without connectivity

Where an Intelligent Machine broadcasts a Local Identity Beacon (IMG STD 0001, 5.2.2), the identity and contact items in 6.1 should be retrievable from the beacon by a personal mobile device or other Intelligent Machines without internet connectivity (see 14.9), so that Affected Personnel and first responders can identify the machine and its owner, and report concerns, even where network coverage is unavailable.

## 7 Privacy Disclosure

### 7.1 General

An Intelligent Machine capturing sensor data of humans in its vicinity shall disclose the following, each paired with a unique Cue Pair per Clause 5:

| Item | Requirement | Example Visual Cue | Example Audio Cue |
| :---: | :---: | :---: | :---: |
| Whether biometric capture is active (e.g., facial recognition, voice recognition)<br>NOTE: The baseline assumption is that Intelligent Machines are not identifying humans, unless notified through the use of these audio and visual cues.  | SHALL | Dedicated blinking indicator light, active only while capture occurs | Distinct tone or brief voice announcement at capture onset |
| Whether visual or sound recording is active.<br>NOTE: The baseline assumption is that Intelligent Machines are not recording visual or audio, unless notified through the use of these audio and visual cues.  | SHALL | Dedicated solid indicator light during recording | Distinct tone or brief voice announcement at capture onset  |
| What data is captured | SHALL | Status-panel field or QR/AR-resolvable disclosure | Voice announcement on query |
| What data is stored, and in what form (e.g., immutable artifact or histogram equivalent to a robotics data-handling attestation) | SHALL | Status-panel field or QR/AR-resolvable disclosure | Voice announcement on query |
| How data is used | SHALL | Status-panel field or QR/AR-resolvable disclosure | Voice announcement on query |
| How long data is stored | Shall | Status-panel field or QR/AR-resolvable disclosure | Voice announcement on query |
| Where data is processed (on-device vs. cloud) | SHALL | Status-panel field; QR/AR-resolvable disclosure | Voice announcement on query |
| Who has permission to view captured data | SHALL | Status-panel field or QR/AR-resolvable disclosure | Voice announcement on query |
| How data is protected | SHALL | Status-panel field or QR/AR-resolvable disclosure | Voice announcement on query |
| Whether the machine is cloud-connected | SHALL | Persistent connectivity indicator light | Voice announcement on query |

NOTE: Intelligent Machines should follow relevant local privacy rules and regulations in regard to recorded data and other Personal Identity Information. See [add example privacy regulations / laws] for examples.

NOTE: TAG TC299/WG16 is working on the data lifecycle for data captured for humanoid robots. Once that standard is published, users of this document should comply with that standard.

### 7.2 Unauthorized-user preferences

An Intelligent Machine shall provide Affected Personnel a means of expressing a communication preference and may provide a means of expressing a “do not identify” preference (see IMG STD 0001 for any resulting change to environmental state sharing), and shall visually and audibly acknowledge receipt of such a preference using a dedicated Cue Pair distinct from those in 7.1.

NOTE: See ADA and other disability laws, rules and regulation to ensure compliance with local requirements

## 8 Intent Communication

### 8.1 General

Before executing a planned action, an Intelligent Machine shall communicate its Intent Communication to Affected Personnel and Authorized Personnel within its Sphere of Influence, using a Cue Pair unique to the level of intent being communicated, at each of the following levels of granularity to the extent each is available to the machine's planning system:

| Level | Example | Requirement |
| :---: | :---: | :---: |
| Final goal | "I am going to the charger." | SHALL |
| Incremental step toward the goal | "I am moving toward dock X." | SHALL |
| Immediate next primitive action (behavior-tree step) See Section 10. | "I am about to turn right." | SHALL |

### 8.2 Advance notice

Intent Communication cues required under 8.1 shall be presented with sufficient advance notice to transmit information to the Affected Personnel in the Intelligent Machine’s Sphere of Influence, relative to the Intelligent Machine's speed and the Affected Person's distance. Advance notice shall scale with the specific machine's operating speed.

NOTE: This document does not prescribe a fixed timing value, but operating speed, stopping distance, transmission time, human reaction time, and the environment are factors to consider when giving Intention Communication Cues .

### 8.3 Audience determination

An Intelligent Machine shall determine, for each Intent Communication, whether the communication is directed at Affected Personnel, Authorized Personnel, or both, and shall select cues accordingly; where a single Cue Pair cannot reach both audiences appropriately (e.g., a technical behavior-tree detail meaningful only to a technician), the machine should provide a simplified Cue Pair for Affected Personnel and a supplementary method (e.g., a technician display) for Authorized Personnel, provided both remain unique per 5.2.

## 9 Risk, Status, and Escalation Signaling

### 9.1 Operational Mode

An Intelligent Machine shall communicate its current Operational Mode to Affected Personnel and Authorized Personnel within its Sphere of Influence by providing the operational status on its user interface, or by other visible means shall continuously make the following perceptible :

| Operational Mode | Cue |
| :---: | :---: |
| Normal operation | Continuously perceptible cue that indicates normal operations.  Examples include “blinking eyes,” “breathing”, verbal communication, or steady lights.  |
| Failure or Maintenance  mode | Continuously perceptible cue that indicates failure or abnormal operations.  Examples include awkward, prone, or drooping pose distinguishable from normal operation, or closed eyes, flashing light cue, or written text / QR code on a user interface. |

### 9.2 Problem escalation

An Intelligent Machine shall provide a method of contacting the Responsible Party to inform them of an Intelligent Machine needing attention. This information shall be available to both authorized users and Affected Personnel. This shall be provided as part of a QR code or User Interface that is always visible to humans in the environment.

An Intelligent Machine should communicate, using the User Interface and a QR code, the minimum information needed for a person to engage the applicable SLO/SLA process, including:

a) what to do in the case of a known issue;

b) what to do in the case of an unexpected issue;

c) the Severity Level assigned to the issue and, where determinable, whom it has been escalated to under the Escalation;

d) a minimal actionable request where applicable (e.g., "path blocked — please move the obstacle" or "please move out of my way").

e) All QR Codes shall be at least 2 inches square, have high contrast with the surrounding colors, and be in a position that is easily viewable by humans.

## 10 Canonical Interaction Primitives

### 10.1 General

This document establishes the following Canonical Interaction Primitives as the baseline vocabulary from which manufacturers compose their Cue Catalogs. Each primitive below shall be communicated, when it occurs, using a unique Cue Pair distinct from every other primitive and from every item required under Clauses 6 through 9. The Cue Pairs can be given simultaneously or serially, but for each intended action, both the Visual and Audio cue must be communicated.

NOTE: When implementing the Visual and Audio Cues listed in the table below, manufacturers should use their best judgment to align the timing, intensity, and nature of the cues with the psychological expectations of human collaboration. For example, cues for "Starting motion" or "Turning left/right" should mimic how a human worker naturally signals intent through gaze, shifting weight before motion or posture prior to taking physical action.

| Primitive | Requirement | Visual Cue | Audio Cue | Physical Cue |
| :---: | :---: | :---: | :---: | :---: |
| Starting motion | SHALL | Pulsing directional light strip or double-flash light or opening of eyes | Two-tone rising acoustic chime or brief onset chime |  |
| Stopping motion | SHALL | Solid indicator changing to steady pulse or color-shift sequence, or closing of eyes or lowering to a prone posture | [Proposed: visual-only; audio on proximity (5.9)] Two-tone falling acoustic chime |  |
| Turning left | SHALL | Dynamic left-sweeping light strip or ground-projected directional vector, or hand gestures or leaning toward the left | [Proposed: visual-only; audio on proximity (5.9)] Intermittent left-panned tone or directional pulse |  |
| Turning right | SHALL | Dynamic right-sweeping light strip or ground-projected directional vector | [Proposed: visual-only; audio on proximity (5.9)] Intermittent right-panned tone or directional pulse |  |
| Moving forward | SHALL | Forward-chasing light strip or forward ground-projected arrow | [Proposed: visual-only; audio on proximity (5.9)] Continuous low-volume operational acoustic hum |  |
| Moving backward | SHALL | Rear hazard zone projection grid or alternating dual rear strobe | Standard pulse-modulated reverse acoustic tone |  |
| Gripping | SHALL | Inward-converging end-effector light indicators | [Proposed: visual-only; audio on proximity (5.9)] Brief single high-frequency latch pulse |  |
| Placing / releasing | SHALL | Outward-expanding end-effector light indicators | [Proposed: visual-only; audio on proximity (5.9)] Brief single low-frequency release chime |  |
| Rotating | SHALL | Concentric or rotational light pattern matching rotation axis | [Proposed: visual-only; audio on proximity (5.9)] Frequency-modulated sweeping acoustic tone |  |
| Ascending | SHALL | Upward-chasing vertical light array | [Proposed: visual-only; audio on proximity (5.9)] Ascending multi-step tone sequence |  |
| Descending | SHALL | Downward-chasing vertical light array | [Proposed: visual-only; audio on proximity (5.9)] Descending multi-step tone sequence |  |
| Accelerating | SHALL | Rate-increasing light pulse pattern or expanding ground footprint | [Proposed: visual-only; audio on proximity (5.9)] Pitch-escalating acoustic ramp |  |
| Decelerating | SHALL | Rate-decreasing light pulse pattern or contracting ground footprint | [Proposed: visual-only; audio on proximity (5.9)] Pitch-de-escalating acoustic ramp |  |
| Waiting for human action (local or remote) | SHALL | Low-frequency pulsing halo or breathing light pattern; status-panel disclosure | Intermittent soft reminder chime or voice announcement on query |  |
| Processing / planning (no motion imminent) | SHOULD | Alternating status activity indicator light; status-panel field | [Proposed: visual-only; audio on proximity (5.9)] Soft continuous harmonic tone or acoustic chime on query |  |
| Declaration of a future action not yet under way | SHOULD | Projected target path or boundary line on floor surface; AR-resolvable trajectory disclosure | [Proposed: visual-only; audio on proximity (5.9)] Double ascending preview tone or voice announcement on query |  |
| Acknowledging Command - Either Accepting or Rejecting command from an authorized useror other input from any human (see 14.8) | SHALL | Distinct accept and decline light patterns (e.g., single steady flash vs. double short flash), or nod / head-shake motion | Verbal Yes or Verbal No, or distinct accept and decline tones |  |

### Physical Cues: Add this as a subsection

Robots should provide physical cues before motion that follow best practices found in XXXXX (@paul Schmitt).  These are generally done by moving slightly and briefly in the opposite direction of the intended change of direction.

Give this paper a look: [https://machinelearning.apple.com/research/elegnt-expressive-functional-movement](https://machinelearning.apple.com/research/elegnt-expressive-functional-movement)

START HERE

### 10.2 Composability

A manufacturer may combine primitives from 10.1 to represent a compound action (e.g., "turning right while decelerating"), provided the combined presentation remains distinguishable, per 5.2, from the presentation of each constituent primitive occurring alone.

### 10.3 Convergence intent

Manufacturers are encouraged to align their implementation of each primitive in 10.1 to a common signal pattern across vendors, consistent with the vendor-neutrality goal of this document; this document does not yet mandate a single implementation per primitive, but the working group intends to develop reference implementations — to fill the placeholders in 10.1 — for future revisions.

NOTE: Low-cost projection and LED signaling already in field use — such as blue floor-projection lights on hospital robots, blue warning spotlights on forklifts, and light bars on delivery robots — are being compiled as candidate reference implementations for these primitives.

## 11 Multi-User and Multi-Input Conflict Handling

### 11.1 General

Where more than one human issues a command or interacts with the same Intelligent Machine at the same time, the machine shall resolve the conflict using the precedence factors in 11.2, and shall communicate the outcome of that resolution using a unique Cue Pair distinct from those used elsewhere in this document.

### 11.2 Precedence factors

Unless otherwise agreed between the parties responsible for a given deployment, conflicting human commands shall be resolved using the following factors, in order of precedence:

a) commands from law enforcement or emergency personnel, where such role can be verified;

b) commands from Authorized Personnel over Affected Personnel ;

c) Local Commands over Remote Commands;

d) proximity — a human within a smaller Sphere of Influence takes precedence over one farther away;

e) recency of the command.

### 11.3 Crowd and density handling

Where an Intelligent Machine must determine which of several unauthorized humans (Affected Personnel acting individually, in a group, or as part of a larger flow of people) to prioritize for a response, it should prioritize based on proximity and local human or object density within its Sphere of Influence, treating a dense group as a single aggregate presence (flocking) rather than attempting to individually resolve every member's position.

### 11.4 Active/passive role communication

An Intelligent Machine shall communicate, using a unique Cue Pair, which of the machine or the human is currently in the active role for a given interaction (e.g., the machine is autonomously executing vs. the machine is awaiting or under direct human control), so that a human can determine whether their own action is expected or is redundant.

## 12 Accessibility and Cue Design Requirements

### 12.1 Visual primitive coding

Visual Cues shall incorporate spatial ordering or pattern coding (e.g., consistent physical positioning of a signal on the machine, or a distinguishing flash/motion pattern) in addition to color, so that a person with color-vision deficiency can distinguish between Cue Pairs without relying on color alone.

### 12.2 Acoustic primitive support for visually impaired personnel

Audio Cues shall be designed to independently and completely convey the information carried by their paired Visual Cue, such that a person who cannot perceive the Visual Cue (e.g., a person who is blind or has low vision) can rely on the Audio Cue alone to receive the same item of information.

### 12.3 Reference alignment

Visual Cue design should align with ISO 7000 graphical symbol conventions where a communicated item overlaps with a symbol already registered under that standard, and should meet WCAG 2.1 (or the accessibility standard ultimately adopted per the Normative References note in Clause 2) contrast and perceptibility guidance where applicable to on-robot displays and signage.

## 13 Communication Failure

### 13.1 Fallback on communication failure

Where an Intelligent Machine determines that it cannot reliably present a required Cue Pair (e.g., a failed display, a damaged speaker, or a sensor fault preventing it from confirming a human's presence has been acknowledged), it shall cease the action associated with the undeliverable Cue Pair until the communication capability is restored or an Authorized Personnel intervenes.

NOTE — This document does not specify the machine's resulting motion or control behavior (e.g., a stop), which is a matter for the functional safety and control frameworks referenced in 1.1; it specifies only that the communication-dependent action shall not proceed while the required disclosure cannot be made.

### 13.2 Degraded-mode disclosure

Where 13.1 applies, the Intelligent Machine should communicate its degraded communication state through whichever cue modality remains available to it, using a Cue Pair reserved for this purpose and distinguishable from every other Cue Pair in its catalog.

## 14 Human to Robot Communication

### 14.1 General

Clauses 6 through 10 specify what an Intelligent Machine communicates to a human. This Clause specifies the counterpart: the minimum methods by which a human shall be able to communicate with an Intelligent Machine. This includes establishing a human's identity and authorization level (14.2); issuing commands to the machine (14.3 and 14.4); providing input the machine needs to receive from a human, such as an unauthorized-user preference or a Passenger declaration (14.5 and 14.6); and the machinethe machine's own capability to sense that a human is present and attempting to communicate (14.7).(14.7); a limited set of Universal Commands with mandatory Acknowledgement (14.8); and an offline-capable Mobile Query method (14.9).

NOTE — The Cue Pair requirement in Clause 5 applies to communication from an Intelligent Machine to a human, not the reverse, and so does not itself apply to the human-originated inputs addressed in this Clause. Where an Intelligent Machine acknowledges receipt of a human communication addressed under this Clause, that acknowledgment is outbound machine-to-human communication and remains subject to Clause 5.

### 14.2 Authorization and identity establishment

An Intelligent Machine that grants Authorized Personnel privileges beyond the baseline available to Affected Personnel shall support at least one Authorization Credential type from the following non-exhaustive list, and should support more than one to accommodate differing human capabilities and preferences:

| Credential type | Requirement |
| :---: | :---: |
| RFID or physical token | SHOULD |
| Multi-factor authentication (MFA) via computer or mobile device | SHOULD |
| Voice-based identification | MAY |
| Biometric identification (e.g., facial or fingerprint recognition) | MAY |

Where a biometric Authorization Credential is used to identify a human, the disclosure requirements of Clause 7 (Privacy Disclosure) apply to that use.

An Intelligent Machine shall communicate, using a Cue Pair per Clause 5, the outcome of an authorization attempt (granted or denied) to the human who initiated it.

### 14.3 Command input methods

An Intelligent Machine shall support at least one, and should support more than one, of the following methods by which a human may issue a command to it, selected as appropriate to its form factor and deployment environment:

| Method | Examples |
| :---: | :---: |
| Voice | Spoken command interpreted by the machine directly, or relayed through a connected AI system; see 14.8 for the Universal Command set |
| Touch | Physical control such as a button, touchscreen, or emergency stop |
| Gesture | Hand or body gesture recognized by the machine's sensors; see 14.8 for the Universal Command set |
| Posture | Gaze direction or body position recognized by the machine's sensors as an implicit signal |
| Haptic | Force feedback applied to or through the machine |
| Computer / API | Command issued through a connected computer, mobile application, or programmatic interface, including Mobile Query (14.9) |
| Physical constraint marker | Passive marker (e.g., tape, cone, sign, barcode, fiducial) that the machine interprets as an instruction or constraint without requiring a live human present |

Where an Intelligent Machine accepts a Remote Command under this subclause, the manufacturer should select, or allow the operator to select, a channel appropriate to the latency the command requires, and should document in the Cue Catalog or equivalent technical documentation where a selected channel (e.g., Bluetooth or Wi-Fi) is subject to latency that a time-critical Local Command channel should avoid (e.g., an Ultra-Wideband (UWB) channel).

### 14.4 Minimum command set

An Intelligent Machine shall be able to receive and act on the following commands from Authorized Personnel, using any method supported under 14.3:

| Command | Requirement |
| :---: | :---: |
| Stop / pause | SHALL |
| Start / resume | SHALL |
| Assign a task | SHOULD |
| Enter training or programming mode | SHOULD, subject to an Authorization Credential appropriate to that mode |

NOTE — Nothing in this subclause limits an emergency stop or comparable protective control from being made accessible to Affected Personnel or the general public; the accessibility of such a control is a matter for the functional safety framework referenced in 1.1, not this document.

An Intelligent Machine should act on a command received under this subclause unless doing so is prevented by a functional safety framework referenced in 1.1, or the command is superseded under the precedence factors in 11.2.

### 14.5 Unauthorized-user input

Clause 7.2 specifies the communication-preference and do-not-record input an Intelligent Machine shall accept from Affected Personnel. That input mechanism is itself a method under 14.3, and shall be available to Affected Personnel without an Authorization Credential under 14.2.

### 14.5a Intelligent Machine needing assistance

Humans should contact the Intelligent Machine provider when they observe an Intelligent Machine needing attemptionattention. Contact information shall be obtainable as described in 9.2 and 14.9.

### 14.6 Passenger and role declaration

Where an Intelligent Machine is capable of carrying a human Passenger , it shall provide a method under 14.3 by which a human may declare their presence as a Passenger, and shall treat that declaration as an input to the status and precedence determinations of Clause 9 and Clause 11.

An Intelligent Machine shall provide a method under 14.3 by which Authorized Personnel may declare which of the machine or the human is to take the active role for a given interaction, consistent with the active/passive role communication required of the machine under 11.4.

### 14.7 Human presence sensing

An Intelligent Machine shall be able to sense the presence of a human within its Sphere of Influence using at least one sensing modality (e.g., camera, microphone, LIDAR, sonar, or radar), sufficient to support the methods it implements under 14.3 and the audience determinations required under 8.3, 9.3, and 11.2.8.3, 11.2, and 14.8.

### 14.8 Universal Commands and Acknowledgement

An Intelligent Machine that accepts voice or gesture input should recognize the Universal Commands in the table below. Universal Commands are intentionally few and simple; complex or detailed instructions should be given through Mobile Query (14.9) or another method under 14.3, rather than through extended gesture or voice vocabularies.

| Command | Spoken word(s) | Gesture | Available to | Required machine response |
| :---: | :---: | :---: | :---: | :---: |
| Stop | “Stop” | raised open palm facing the machine | anyone | Acknowledge. From a Bystander or Affected Personnel: pause and yield for [duration TBD], then resume once the person has moved clear. From Authorized Personnel: stop until resumed (14.4). |
| Wait / yield | “Wait” | palm-down patting motion | anyone | Acknowledge; pause and yield right of way to the person for [duration TBD]. |
| Proceed | “Go ahead” | sweeping wave in the machine’s direction of travel | anyone | Acknowledge; the machine may proceed, subject to its own perception; does not override any safety function. |
| Move aside | “Move aside” | sideways sweeping arm motion | Affected Personnel; Authorized Personnel | Acknowledge. Accept only where a safe space to move into is available; otherwise decline. |
| Help | “Help” | both arms waved overhead | anyone | Acknowledge; present escalation and contact information (9.2, 14.9) and notify the responsible party. |
| Resume | “Resume” | [TBD] | Authorized Personnel only | Acknowledge; resume after authorization (14.2); decline if not authorized. |

[Editor’s note: Proposed starter set for review by the HRI working group, which is to finalize the words, gestures, durations, and responses.]

For every Universal Command or other human input it detects, an Intelligent Machine shall provide an Acknowledgement, using the Acknowledging primitive in 10.1, indicating one of the following, so that the person is not left uncertain or prompted to repeat the input:

a) accepted — the machine will act on the input;

b) declined — the input was received but will not be acted on (e.g., the person lacks authority, or acting would conflict with safety or a higher-precedence command under 11.2);

c) not understood — the person should repeat the input or use another method under 14.3.

An Intelligent Machine shall differentiate its response by audience. Bystanders and other Affected Personnel may issue only the Universal Commands available to them; such commands shall not direct the machine to perform a task, change its destination, or take an action affecting other people. Inputs beyond the Universal Commands require Authorized Personnel status established under 14.2.

In publicly accessible areas, gesture and voice input from persons other than Authorized Personnel should be limited to the Universal Commands. An Intelligent Machine shall not respond to any human input in a manner hostile to Bystanders (e.g., approaching, following, or obstructing a person).

NOTE: This subclause specifies how commands are communicated, interpreted, acknowledged, and confirmed. It applies whether or not the voice or gesture recognition system is safety-rated, and does not make it so; see 1.1.

### 14.9 Mobile Query

An Intelligent Machine that operates in areas accessible to the public, or that may be encountered by first responders, shall provide at least one Mobile Query method that functions without internet connectivity on the part of either the machine or the person’s device. Through it, a person shall be able to retrieve at minimum the identity and contact information in 6.1, the machine’s current Operational Mode (9.1), and the escalation information in 9.2.

| Method | Offline capability |
| :---: | :---: |
| QR code | static information encoded directly in the code; dynamic information requires another method |
| Bluetooth Low Energy | local exchange with the machine, including via its Local Identity Beacon (IMG STD 0001, 5.2.2) |
| Augmented reality | overlay resolved from a visual marker or local beacon |
| Visual identifier | printed fleet or unit number usable to look up the machine once connectivity is available |

Authorized Personnel, including first responders, may use Mobile Query to issue commands beyond the Universal Commands, after authorization under 14.2.

## 15.0 Closed Loop Communication

NOTE: Robots may be able to perceive from human reactions that the message has been received.

[Editor’s note: The mobile-device interaction subgroup is evaluating QR code, Bluetooth, AR, and visual identification, and will propose the specific minimum offline-capable mechanism.]

## Bibliography

**[No informative references are included in this working draft. This clause is retained as a placeholder per ISO document structure and will be populated as background sources are identified.]**

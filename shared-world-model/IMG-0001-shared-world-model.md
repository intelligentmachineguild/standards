**IMG/WD 0001 (Working Draft 1)**

# Shared World Model for Intelligent Machines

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
- [5 Shared Environmental State (What Is Shared)](#5-shared-environmental-state-what-is-shared)
  - [5.1 General — Message Envelope](#51-general--message-envelope)
  - [5.2 Identity Data](#52-identity-data)
  - [5.3 Intelligent Machine Odometry](#53-intelligent-machine-odometry)
  - [5.4 Physical Objects](#54-physical-objects)
  - [5.5 Location and Time of Observation](#55-location-and-time-of-observation)
  - [5.6 Confidence and Accuracy](#56-confidence-and-accuracy)
  - [5.7 Overhead Data](#57-overhead-data)
  - [5.8 Object Dynamics and Occupant Presence](#58-object-dynamics-and-occupant-presence)
  - [5.9 Traffic-related metadata](#59-traffic-related-metadata)
  - [5.10 Zones and Rules of the Road](#510-zones-and-rules-of-the-road)
  - [5.11 Infrastructure State](#511-infrastructure-state)
  - [5.12 Raw Sensor Data](#512-raw-sensor-data)
  - [5.13 Environmental Conditions](#513-environmental-conditions)
  - [5.14 Trajectories of Observed Dynamic Objects](#514-trajectories-of-observed-dynamic-objects)
  - [5.15 Violation Reports](#515-violation-reports)
- [6 Sharing Architecture (Who Shares and How)](#6-sharing-architecture-who-shares-and-how)
  - [6.1 Sharing Entities](#61-sharing-entities)
  - [6.2 Location and Reference Frames](#62-location-and-reference-frames)
  - [6.3 Communication Model](#63-communication-model)
- [7 Update Frequency and Timing](#7-update-frequency-and-timing)
  - [7.1 General](#71-general)
  - [7.2 Certainty-Based Triggering](#72-certainty-based-triggering)
  - [7.3 Frequency Relative to Message Size](#73-frequency-relative-to-message-size)
  - [7.4 Zoning Rules](#74-zoning-rules)
  - [7.5 Recency and Staleness](#75-recency-and-staleness)
  - [7.6 Map Versioning and Staged Rollout](#76-map-versioning-and-staged-rollout)
- [8 Transport and Sharing Mechanics](#8-transport-and-sharing-mechanics)
  - [8.1 Transport Layer](#81-transport-layer)
  - [8.2 Real-Time Updates](#82-real-time-updates)
  - [8.3 Full-Model Query](#83-full-model-query)
  - [8.4 Data Format](#84-data-format)
  - [8.5 MQTT Broker Registry](#85-mqtt-broker-registry)
  - [8.6 Broker Governance](#86-broker-governance)
  - [8.7 Access Control and Data Sensitivity](#87-access-control-and-data-sensitivity)
- [9 Conflict Resolution and Data Quality](#9-conflict-resolution-and-data-quality)
  - [9.1 Conflicting Observations](#91-conflicting-observations)
  - [9.2 De-Duplication](#92-de-duplication)
  - [9.3 Trust Scoring](#93-trust-scoring)
  - [9.4 Black Listing](#94-black-listing)
  - [9.5 Owner Notification and Recovery](#95-owner-notification-and-recovery)
- [Annex A (normative) JSON Schema for Shared World Model Messages](#annex-a-normative-json-schema-for-shared-world-model-messages)
  - [A.1 General](#a1-general)
  - [A.2 Conventions](#a2-conventions)
  - [A.3 Topic structure (informative)](#a3-topic-structure-informative)
  - [A.4 Schema](#a4-schema)
  - [A.5 Sample Messages (informative)](#a5-sample-messages-informative)
- [Bibliography](#bibliography)

## Foreword

The Intelligent Machine Guild (IMG) is an industry-led, founder-led organization whose mission is to advance Intelligent Machines from isolated innovations into trusted, interoperable systems through shared standards, collective learning, and global collaboration.

This document was prepared by an IMG cross-industry working group as one of several standards efforts launched by the Guild. It has a defined relationship to sibling IMG working group efforts, including Robot Intent Sharing, Task & Environment Semantics, and Human-Robot Interaction; see 1.1 for how work is divided among them.

## Introduction

Intelligent Machines - mobile robots, autonomous vehicles, aerial systems, and the fixed Infrastructure that senses and coordinates with them - increasingly operate side by side in shared virtual and physical spaces: warehouses, campuses, roadways, airspace, and virtual spaces that correlate to the physical world. Each Intelligent Machine typically maintains its own internal model of its environment. Without a common way to align those models, two machines observing the same intersection, the same aisle, or the same obstacle may act on incompatible understandings of it, undermining the interoperability the Guild's mission calls for.

This document does not ask participants to replace their internal World Models or Digital Twins. Instead, it defines the minimum shared vocabulary, data, and protocols needed for independently built Intelligent Machines to reach a mutually consistent understanding of their shared environment — sufficient for interoperability, without prescribing how any one participant builds its own internal representation.

## 1 Scope

This document specifies protocols and shared data representations that enable multiple Intelligent Machines and supporting Infrastructure operating in a common environment to maintain a mutually consistent understanding of that environment, to a degree sufficient for effective interoperability.

This document establishes:

- the minimum set of Environmental States — including position, Occupancy, and other entities that occupy the environment — that are synchronized across Intelligent Machines and supporting systems;

- rules for validating Environmental State data received from another source;

- a method for resolving disagreement between two or more Intelligent Machines' Observations of the same Environmental State;

- a synchronization model defining when state updates are triggered, how frequently they occur, and what latency is acceptable.acceptable;

- a provenance and trust model — identity, timestamps, Confidence Levels, and Trust Scores — enabling each consumer to decide how much weight to give data received from others;

- a Local Identity Beacon enabling nearby Intelligent Machines, Infrastructure, and people to attribute observed behavior to a specific Intelligent Machine without network connectivity;

- data structures for recording observed violations of declared zones (e.g., no-go and no-fly zones) for review under the governance of the applicable Broker;

- metadata supporting Broker governance and access control for private and public deployments.

This document aligns Shared World Models to the extent needed for interoperability. It does not prescribe a full Digital Twin implementation, and where a Digital Twin is already in use by a participant, this document aligns with it only to the extent needed for interoperability.

### 1.1 Out of scope

The following are outside the scope of this document:

- safety;

- how an Intelligent Machine represents or shares its planned actions with other Intelligent Machines (see the IMG Robot Intent Sharing working group);

- how tasks and capabilities are described (see the IMG Task & Environment Semantics working group);

- how Environmental State is communicated to human users (a human-robot interaction concern);

- the sensor fusion algorithms used by an individual Intelligent Machine;

- the fidelity of any underlying simulation or Digital Twin used by a participant.participant;

- priority, optimization, and fairness policies applied by consumers of Shared World Model data; this document exposes Provenance, Confidence Level, timing, and Trust Score so that consumers and local authorities can implement policies appropriate to their context (emergency-response and deadlock-resolution priority are addressed by the IMG Robot Intent Sharing working group);

- enforcement actions taken in response to Violation Reports (see 5.15);

- cybersecurity controls for participants and Brokers, which should follow established cybersecurity standards (see Bibliography).

NOTE — Cross-references to sibling IMG working group documents will be updated with formal document numbers once those documents reach working-draft status.

## 2 Normative References

The following documents are referred to in the text in such a way that some or all of their content constitutes requirements of this document. For dated references, only the edition cited applies. For undated references, the latest edition of the referenced document (including any amendments) applies.

- IETF RFC 8259, *The JavaScript Object Notation (JSON) Data Interchange Format*

- OASIS MQTT Version 5.0 (or the latest published OASIS MQTT standard edition in force at time of implementation)

- ISO 8601-1:2019, *Date and time — Representations for information interchange — Part 1: Basic rules*

- IETF RFC 9562, *Universally Unique IDentifiers (UUIDs)*

- ISO 6709, Standard representation of geographic point location by coordinates

- JSON Schema: A Media Type for Describing JSON Documents, draft 2020-12 (json-schema.org)

- NGA.STND.0036, Department of Defense World Geodetic System 1984 (WGS 84)

Note 1 to entry: JSON Lines (JSONL), referenced in 8.4, is a widely used community convention (see jsonlines.org) rather than a document published by a formal standards body; it is referenced here informatively and is not itself a normative reference.

## 3 Terms and Definitions

For the purposes of this document, the following terms and definitions apply.

3.1 Shared World Model - mutually consistent representation of Environmental State maintained collectively by two or more Intelligent Machines, sufficient to support interoperability

3.2 Intelligent Machine - mobile or fixed robotic system capable of autonomous or semi-autonomous sensing, decision-making, or physical action, that produces or consumes Shared World Model data

Note 1 to entry: A fixed installation such as a camera, gate, or traffic signal is included as an Intelligent Machine for the purposes of this document when it participates in the Shared World Model; see also Infrastructure.

3.3 Occupancy - state describing whether a given location in the environment is physically occupied by an object

3.4 Infrastructure - object in fixed location, such as a stationary sensor, gate, or traffic control device that might or might not be an Intelligent Machine

3.5 Fleet - group of Intelligent Machines under common operation or management that participates in the Shared World Model as a single Intelligent Machine or as a coordinated group of Intelligent Machines

NOTE to 3.5 - A swarm not defined separately can act as a Fleet made up of Intelligent Machines capable of swapping in and out of a Fleet and reentering a world as individual Intelligent Machines.

3.6 Environmental State - description of a condition or attribute of the physical environment at a given place and time, including but not limited to position, Occupancy, and the presence of other Intelligent Machines, and Infrastructure.

3.7 Interoperability - ability of two or more Intelligent Machines to exchange and correctly interpret Shared World Model data such that each can act on it without additional integration effort

3.8 World Model - internal representation that an Intelligent Machine maintains of its environment, whether or not any part of it is shared with other Intelligent Machines

3.9 Observation - report of an Environmental State generated by an Intelligent Machine based on its own sensing, at a specific place and time

3.10 Digital Twin - detailed, high-fidelity virtual representation of a physical environment or system, typically maintained by a single participant, that may exceed the level of Environmental State detail required for Interoperability

3.11 Confidence Level - degree of certainty, typically expressed as a numeric score, associated with an Observation or other item of Shared World Model data

3.12 Covariance - statistical measure of the uncertainty and correlation among the components of a reported position or other multi-dimensional measurement

3.13 Conflicting Observation - condition in which two or more Intelligent Machines report inconsistent Environmental State data for the same object, location, or time

3.14 De-Duplication - process of identifying and merging multiple reports of the same Environmental State or object to avoid redundant representation in the Shared World Model

3.15 Trust Score - score assigned to an Intelligent Machine reflecting the historical reliability of its Observations

3.16 Black List - list of Intelligent Machines, identified by individual Intelligent Machine UUID, whose Observations are excluded or down-weighted for a defined period based on a history of confirmed false or unreliable Observations

3.17 Message - discrete unit of Shared World Model data transmitted by an Intelligent Machine at a single point in time

3.18 Message Envelope - set of fields common to every Message exchanged under this document, comprising at minimum a Message identifier, a timestamp, and an identifier of the sending Intelligent Machine

3.19 Provenance - record of the Intelligent Machine that originally produced an item of Shared World Model data and the time and location of its capture, together with any Intelligent Machine, Fleet, or Broker that subsequently relayed or transformed it

3.20 Operating Space - bounded region of the environment, described by its geometry rather than as a discrete node, within which one or more Intelligent Machines may operate concurrently subject to the rules, capacity, and permitted flows declared for it

3.21 Broker - Message-routing service through which Intelligent Machines publish and subscribe to Shared World Model data for a defined geographic area or facility

3.22 Broker Operator - entity responsible for operating a Broker and for the governance, access-control, and data-retention policies applied to it (e.g., a facility owner, a municipality, or a neutral third party)

3.23 Local Identity Beacon - short-range, peer-to-peer broadcast by which an Intelligent Machine announces its identity to nearby Intelligent Machines and devices without relying on a Broker or internet connectivity

Note 1 to entry: A Local Identity Beacon is informally described as a “virtual license plate”.

3.24 Violation Report - Observation recording that an Intelligent Machine appears to have entered, or operated within, a zone contrary to the rules declared for that zone

3.25 Map Version - identifier of a specific published revision of the static portion of the Shared World Model for a given area

3.26 Trajectory - time-ordered sequence of positions, with optional velocities, describing the observed motion of an Intelligent Machine or other dynamic object

## 4 Symbols and Abbreviated Terms

For the purposes of this document, the following abbreviated terms apply.

| # | Abbreviation | Full term |
| :---: | :---: | :---: |
| 4.1 | GPS | Global Positioning System |
| 4.2 | JSON | JavaScript Object Notation |
| 4.3 | JSONL | JSON Lines |
| 4.4 | MCP | Model Context Protocol |
| 4.5 | MQTT | Message Queuing Telemetry Transport |
| 4.6 | P2P | peer-to-peer |
| 4.7 | SLAM | Simultaneous Localization and Mapping |
| 4.8 | UUID | Universally Unique Identifier |
| 4.9 | BLE | Bluetooth Low Energy |
| 4.10 | RTK | Real-Time Kinematic (positioning) |
| 4.11 | WGS 84 | World Geodetic System 1984 |

## 5 Shared Environmental State (What Is Shared)

### 5.1 General — Message Envelope

Every Message exchanged under this document shall include the following Message Envelope fields, in addition to the content fields specified for its data category in 5.2 through 5.135.2 through 5.15:

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| Message UUID | UUID uniquely identifying this individual Message instance | String format in accordance with IETF RFC 9562 |
| timestamp | date and time at which the Message was generated by the sending Intelligent Machine | String format in accordance with ISO 8601-1:2019 |
| sender UUID | UUID of the Intelligent Machine that generated the Message; shall match the Intelligent Machine UUID declared under 5.2 | String format in accordance with IETF RFC 9562 |
| data category | identifier of which of 5.2 through 5.135.2 through 5.15 the Message content represents:[Add list of possible values]identity, odometry, physical-object, overhead, traffic-metadata, zone, infrastructure-state, raw-sensor-data, sensor-data-request, environmental-condition, trajectory, violation-report, trust-score, black-list | String  |
| origin UUID | where the Message relays or aggregates data first produced by another Intelligent Machine (e.g., a Fleet manager or Broker republishing an Observation), the UUID of the Intelligent Machine that originally produced the data; omitted when the sender is the originator | String format in accordance with IETF RFC 9562 |
| map version | Map Version (see 7.6) against which locations in the Message are expressed, where a fixed/absolute reference model (6.2) is used | String |
| sensitivity | access classification the Broker shall apply to the Message: public, restricted, or private (see 8.7); defaults to the Broker’s policy where omitted | String |

Note 1 to entry: The Message timestamp (Message generation time) is distinct from the Observation timestamp required in 5.5, which records when the reported Environmental State was observed; a Message may be generated later than the Observation it carries.

Note 2 to entry: The Message UUID (identifying the Message instance) is distinct from the sender UUID (identifying the Intelligent Machine) and from any UUID assigned to a physical object under 5.4 or 5.8.

Note 3 to entry: Together, the sender UUID, origin UUID, and timestamp establish the Provenance of each Message, allowing each consumer to weight, discount, or disregard data according to its own trust policy (see Clause 9).

### 5.2 Identity Data

Each Intelligent Machine shall provide the following identity data to other Intelligent Machines participating in the Shared World Model: Intelligent Machine UUID, capabilities, location, and model/type. Intelligent Machines should additionally provide serial number and sensor suite, where available.

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| Intelligent Machine UUID | UUID uniquely identifying this Intelligent Machine | String format in accordance with IETF RFC 9562 |
| capabilities | Intelligent Machine capabilities as defined in Section 5.2.1  | Object  |
| Manufacturer | Manufacturer of the Intelligent Machine | String |
| model / type | Intelligent Machine's model or type designation | String |
| serial number | manufacturer serial number | String |
| Software version | Current version of software running on Intelligent Machines | Array of objects |
| Physical representation  | Polygons representing the physical presence of the Intelligent Machine, including overall dimensions (length, width, height) used to determine whether multiple Intelligent Machines can share an Operating Space | Object (i.e. mesh) |
| owner / operator contact | reference to the owner or operator responsible for the Intelligent Machine, used for owner notification under 5.15 and 9.5; may be an opaque reference resolvable only by the Broker Operator | String |
| beacon ID | identifier broadcast by the Intelligent Machine’s Local Identity Beacon (5.2.2), allowing locally observed behavior to be correlated with Broker-published data | String |

#### 5.2.1 Capabilities

Each Intelligent Machine shall provide the following information describing the capabilities of the environment in which it operatesits capabilities with respect to the Shared World Model:

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| Produces | Information that the Intelligent Machine is able to produce and share to others in the Shared World Model | Array of Strings |
| Consumes | Information that the Intelligent Machine is able to receive / consume from others in the Shared World Model | Array of Strings |
| sensor suite | sensors equipped on the Intelligent Machine | Array of Strings |
| sensor data on request | raw sensor data payload types (5.12) the Intelligent Machine is able to provide in response to a sensor data request (5.12.1) | Array of Strings |

#### 5.2.2 Local Identity Beacon

Each mobile Intelligent Machine should continuously broadcast a Local Identity Beacon so that nearby Intelligent Machines, Infrastructure, and personal devices can identify it without network connectivity. The Local Identity Beacon supplements, and does not replace, the identity data published through the Broker under 5.2.

Where provided, the Local Identity Beacon shall:

a) contain at minimum the beacon ID declared under 5.2 and a timestamp or rolling counter;

b) be receivable without pairing, authentication, or internet connectivity;

c) operate independently of the Intelligent Machine’s primary operational systems where practicable, so that broadcasting does not affect operational performance.

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| beacon ID | identifier of the Intelligent Machine, as declared under 5.2 | String |
| timestamp / counter | time of broadcast or rolling counter, allowing receivers to detect replayed broadcasts | String or Integer |
| broker reference | identifier of the Broker (8.5) on which the Intelligent Machine publishes, allowing observers to retrieve its published data | String |

Note 1 to entry: A dedicated low-cost microcontroller transmitter (e.g., BLE advertising) is one implementation approach that avoids loading the Intelligent Machine’s main operational systems. [Physical layer, range, broadcast interval, and privacy treatment of a persistent beacon ID to be specified by the Local Identity Beacon subgroup.]

Note 2 to entry: Observers that correlate a beacon ID with Broker-published Odometry (5.3) and declared intent (IMG Robot Intent Sharing) can attribute observed behavior to a specific Intelligent Machine, supporting Violation Reports (5.15), owner notification, and local human-robot interaction via a personal mobile device (IMG Human-Robot Interaction).

### 5.3 Intelligent Machine Odometry

For each physical Intelligent Machine present in the environment, the Intelligent Machine shall provide the following information:Each mobile Intelligent Machine shall publish its own odometry, comprising the following information:

| **Field** | **Description** | **Data Type** |
| --- | --- | --- |
| location | current location of the Intelligent Machine, expressed per the reference model in 6.2 | Object |
| Orientation | Angular position of an object in relation to the reference model in 6.2 | Object |
| Linear velocity | Rate that an Intelligent Machine changes its position along a straight line | Object |
| Angular velocity | Rate that an Intelligent Machine rotates or spins around an axis over time | Object |
| measurement timestamp | date and time at which the odometry values were measured, allowing consumers to judge recency | String format in accordance with ISO 8601-1:2019 |
| localization confidence | Confidence Level (5.6) in the reported location, allowing consumers to detect and discount mislocalized data | Float |

Note 1 to entry: Odometry reports the Intelligent Machine’s measured (observed) state. Planned or declared motion is reported under IMG Robot Intent Sharing; consumers may compare the two to detect divergence between declared and observed intent. Motion of other Intelligent Machines and dynamic objects observed by the reporting Intelligent Machine is reported under 5.14.

Note 2 to entry: Odometry is low-bandwidth and should be published frequently; see 7.4 for increased rates when other Intelligent Machines are in proximity.

### 5.4 Physical Objects

For each physical object present in the environment, an Intelligent Machine shall provide the object type/class and geometry/extent, and should provide an object UUID, where available.

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| object UUID | UUID for the object, where available; see 5.8 | String format in accordance with IETF RFC 9562 |
| object type / class | classification of the physical object, where known | String |
| geometry / extent | bounding shape or extent of the object, including its observed dimensions | Object (i.e. mesh) |

EXAMPLE — Initial object type / class values (non-exhaustive; additional values may be defined by implementers):

| Value | Description |
| :---: | :---: |
| wall | fixed building wall or partition |
| shelf-or-rack | storage shelving or racking |
| pallet | palletized load |
| forklift | manually or human-operated forklift |
| AMR-AGV | autonomous mobile robot or automated guided vehicle |
| vehicle | other powered vehicle (e.g., car, truck, bus) |
| person | human occupant of the Shared World |
| door | door or doorway |
| pillar-or-column | structural pillar or column |
| box-or-container | box, bin, or container |
| debris | unexpected loose material or obstruction |
| furniture | Chair or other furniture |
| organics | Tree, bush, or plant |
| window | Window |
| reflective surface | Mirror or other reflective surface |
| unknown | object detected but not classifiable with available data |

### 5.5 Location and Time of Observation

For each physical object reported under 5.4, an Intelligent Machine shall provide the following:

| Field | Description | Required or Optional |
| :---: | :---: | :---: |
| position | GPS coordinates, for environments in motion, relative x, y, z position, of the closest point observedlocation of the closest observed point of the object, expressed per 6.2 (latitude, longitude, and altitude where a geo/global reference is available; otherwise x, y, z in the declared fixed/absolute or relative frame) | Shall |
| Direction of travel | Observed direction of travel, if any | Should |
| Picture of the Object | Picture of the observed object | Should |
| Observation timestamp | date and time at which the object was observed; distinct from the Message Envelope timestamp  | Shall |

### 5.6 Confidence and Accuracy

Intelligent Machines shouldshall provide a Confidence Level or accuracy score for each Observation they report.

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| Confidence Level | Confidence Level or accuracy score for the Observation on a scale of 0 (not sure at all) to 1 (100% confident) | Float |

### 5.7 Overhead Data

Intelligent Machines should provide information related to overhead features of the environment, such as ceilings and overhangs.

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| overhead geometry / clearance | height or geometry of overhead features such as ceilings or overhangs | x, y, z GPS coordinatesObject (geometry expressed per 6.2) |

### 5.8 Object Dynamics and Occupant Presence

Intelligent Machines should indicate, for each reported physical object:

| **Field** | **Description** | **Data Types** |
| :---: | :---: | :---: |
| dynamic / stationary flag | whether the object is a structure or otherwise stationary, or is dynamic | booleanString (stationary, dynamic, or unknown) |
| object identification | object identification, where available | object |
| object UUID | UUID for the object, where available | String in the ISO formatString format in accordance with IETF RFC 9562 |
| people-present flag | whether people are present in the vicinity of the object | boolean |

EXAMPLE — Initial dynamic / stationary flag values: stationary, dynamic, unknown.

### 5.9 Traffic-related metadata

Intelligent Machines should provide traffic-related metadata, including rules of the road such as stop signs, traffic lights, intersections, and expected travel patterns.

| **Field** | **Description** |
| :---: | :---: |
| traffic control type | e.g., stop sign, traffic light, intersection |
| travel pattern | expected direction(s) of travel |
| Altitude at which traffic patterns apply | i.e. ground level traffic rules versus airborne traffic rules vs surface water vs underwater rules |

EXAMPLE — Initial traffic control type values (non-exhaustive; distinct from the zone type values in 5.10, which describe a behavioral rule rather than a physical control device):

| **Value** | **Description** |
| :---: | :---: |
| stop-sign | posted or virtual stop sign |
| yield-sign | posted or virtual yield sign |
| traffic-light | signal-controlled intersection |
| roundabout | traffic circle or roundabout |
| crosswalk | marked pedestrian crossing |
| speed-bump | speed bump or hump |
| railroad-crossing | at-grade railroad or rail-guided-vehicle crossing |

### 5.10 Zones and Rules of the Road

Intelligent Machines should describe applicable rules of the road, including no-go zones and do-not-fly areas. Zone declarations should identify the issuing authority, so that Violation Reports (5.15) can be routed to it, and may describe a zone as an Operating Space in which several Intelligent Machines can operate concurrently.

| **Field** | **Description** |
| :---: | :---: |
| zone geometry | boundary of the zone (e.g., no-go zone, do-not-fly area) |
| zone type | classification of the zone or rule |
| zone UUID | UUID identifying the zone, referenced by Violation Reports (5.15) |
| issuing authority | entity that declared the zone (e.g., facility owner, municipality, aviation authority) |
| validity period | start and end date and time during which the zone applies; omitted for permanent zones |
| applicability | classes of Intelligent Machine to which the zone applies (e.g., ground, aerial, all) and any exemptions (e.g., emergency response) |
| capacity / permitted flows | for an Operating Space, the maximum number or combined footprint of Intelligent Machines that may occupy it concurrently, and the directions of travel that may proceed simultaneously |
| clearance | minimum clear width and height available within the zone |

EXAMPLE — Initial zone type values (non-exhaustive; additional values may be defined by implementers, and should be coordinated with the working group to avoid semantic collisions):

| **Value** | **Description** |
| :---: | :---: |
| no-go | area Intelligent Machines are prohibited from entering |
| no-fly | airspace aerial Intelligent Machines are prohibited from entering |
| one-way | travel within the zone is permitted in one direction only |
| right-hand-travel | travel within the zone shall keep to the right |
| left-hand-travel | travel within the zone shall keep to the left |
| no-u-turn | reversal of travel direction is prohibited within the zone |
| u-turns-allowed | reversal of travel direction is permitted within the zone |
| yield-to-cross-traffic | an Intelligent Machine shall yield right-of-way to crossing traffic before proceeding through the zone |
| stop-before-proceeding | an Intelligent Machine shall come to a complete stop before proceeding through the zone |
| pedestrian-crossing | zone designated for pedestrian crossing; an Intelligent Machine shall yield to pedestrians |
| speed limits | maximum or minimum velocity |
| shared-operating-space | Operating Space in which multiple Intelligent Machines may operate concurrently, subject to the declared capacity and permitted flows |

Note 1 to entry: Describing areas as Operating Spaces with declared capacity and permitted concurrent flows, rather than as exclusive nodes, allows consumers to permit simultaneous movement where safe (e.g., two Intelligent Machines passing in an aisle, or north–south flow alongside east–west flow) and avoids gridlock that results when an intersection admits only one Intelligent Machine at a time.

### 5.11 Infrastructure State

Intelligent Machines should provide Infrastructure state data, such as whether a door is open or closed, a bridge is up or down, or a parking lot is full or empty.

| **Field** | **Description** |
| :---: | :---: |
| Infrastructure element UUID | UUID for the Infrastructure element, where available |
| state | current state (e.g., open/closed, up/down, full/empty) |

EXAMPLE — Initial Infrastructure element type and corresponding state values (non-exhaustive). Permitted state values depend on the Infrastructure element type being reported:

| **Element Type** | **Example State Values** |
| --- | :---: |
| door | open, closed, ajar |
| gate | open, closed, in-transition |
| bridge | up, down, in-transition |
| parking-area | full, available, partial (with reported capacity) |
| traffic-signal | red, yellow, green, flashing, out-of-service |
| charging-station | available, occupied, out-of-service |
| docking-station | available, occupied, reserved, out-of-service |
| parking-space | vacant, occupied, reserved |

### 5.12 Raw Sensor Data

Intelligent Machines may share raw sensor data, where allowed by the controlling broker, including:

a) SLAM keyframes; b) camera images.b) camera images; c) LiDAR point clouds and other 3D scans.

Raw sensor data should not be published routinely on real-time channels, because of its bandwidth and privacy cost. Because of privacy and bandwidth costs, decisions should be made at the edge by each Intelligent Machine, and raw sensor data should be shared only on request (5.12.1), for onboarding, troubleshooting, or map validation (7.6), or where agreed under the governance of the Broker (8.6).

Where an Intelligent Machine shares a sensor data payload under this subclause, it shall include a capture timestamp and capture location for that payload.a capture timestamp, capture location, and payload type for that payload.

| **Field** | **Description** |
| :---: | :---: |
| sensor data payload | SLAM keyframe or camera image data |
| capture timestamp | date and time the raw sensor data was captured; mandatory whenever a sensor data payload is provided |
| capture location | geo-stamp of where the raw sensor data was captured; mandatory whenever a sensor data payload is provided |
| payload type | type of sensor data payload; see the example values below |
| sensor pose | position and orientation of the sensor at capture, expressed per 6.2 |
| payload reference | where the payload is large, a reference (e.g., URI or topic) from which it can be retrieved, in place of the inline payload |

EXAMPLE — Initial sensor data payload type values (non-exhaustive):

| **Value** | **Description** |
| :---: | :---: |
| slam-keyframe | SLAM keyframe |
| camera-image-rgb | RGB camera image |
| camera-image-depth | depth camera image |
| lidar-point-cloud | LiDAR point cloud |
| thermal-image | thermal/infrared image |

#### 5.12.1 Sensor Data Requests

An Intelligent Machine may request raw sensor data of a defined area — such as a high-fidelity 3D scan — from another Intelligent Machine that has declared the corresponding capability under 5.2.1 (e.g., a robot requesting a 3D scan of an aisle from a nearby sensor-equipped robot). The receiving Intelligent Machine shall respond by accepting, rejecting, or deferring the request, and may decline for operational, bandwidth, or privacy reasons.

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| request UUID | UUID identifying the request | String format in accordance with IETF RFC 9562 |
| payload type | requested sensor data payload type (5.12) | String |
| area of interest | geometry of the area to be captured, expressed per 6.2 | Object |
| maximum age | oldest acceptable capture timestamp; allows an existing capture to satisfy the request | String format in accordance with ISO 8601-1:2019 |
| response | accepted, rejected, or deferred (sent by the receiving Intelligent Machine) | String |
| payload reference | where accepted, the reference (e.g., URI or topic) at which the payload will be delivered | String |

Note 1 to entry: Requests and responses may use MQTT request/response topics or a direct peer-to-peer connection, as for the full-model query in 8.3. Large payloads should be transferred out of band and referenced.

### 5.13 Environmental Conditions

Intelligent Machines may share environmental condition data, such as temperature, humidity, and air quality.

| **Field** | **Description** |
| :---: | :---: |
| condition type | e.g., temperature, humidity, air quality |
| value | measured value and unit |

EXAMPLE — Initial condition type values (non-exhaustive):

| **Value** | **Description** |
| :---: | :---: |
| temperature | ambient temperature |
| humidity | relative humidity |
| air-quality-index | composite air quality index |
| particulate-matter | particulate matter concentration (e.g., PM2.5, PM10) |
| noise-level | ambient sound level |
| wind-speed | ambient wind speed |
| illumination-level | ambient light level |
| surface condition | dry, wet, flooded, ice, snow, blocked |

### 5.14 Trajectories of Observed Dynamic Objects

Intelligent Machines should publish the observed Trajectories of other Intelligent Machines and of dynamic objects (5.8) within their sensing range. Trajectory reports are low-bandwidth and assist other Intelligent Machines with localization, route planning, and operator displays. Each report shall be tagged with the location and time of observation so that consumers can judge staleness.

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| observed object | object UUID (5.4), or the beacon ID (5.2.2) or Intelligent Machine UUID of the observed Intelligent Machine where attributable | String |
| object type / class | classification of the observed object (5.4) | String |
| trajectory | time-ordered positions (per 6.2), each with its observation timestamp and, where available, velocity | Array of objects |
| last observed | date and time of the most recent position in the trajectory | String format in accordance with ISO 8601-1:2019 |
| Confidence Level | Confidence Level (5.6) of the trajectory | Float |

Note 1 to entry: Trajectories observed by peers can reveal divergence between an Intelligent Machine’s declared intent (IMG Robot Intent Sharing) and its actual motion, indicating a possible localization failure, malfunction, or bad actor (see 9.3).

### 5.15 Violation Reports

An Intelligent Machine or Infrastructure that observes another Intelligent Machine entering or operating within a zone declared under 5.10 contrary to that zone’s rules (e.g., a no-go or no-fly zone breach) may publish a Violation Report to the Broker.

Violation Reports are records for review. A Violation Report shall not by itself cause any Intelligent Machine to take retaliatory or punitive action against the reported Intelligent Machine (e.g., blocking, pursuit, or interference). Enforcement decisions rest with the issuing authority of the zone, the Broker Operator, or the owner of the reported Intelligent Machine, in accordance with the governance of the applicable Broker (8.6).

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| violation UUID | UUID identifying the Violation Report | String format in accordance with IETF RFC 9562 |
| zone UUID | UUID of the zone (5.10) concerned | String format in accordance with IETF RFC 9562 |
| reported Intelligent Machine | Intelligent Machine UUID and/or beacon ID (5.2.2) of the observed Intelligent Machine | String |
| violation type | e.g., entry into no-go zone, entry into no-fly zone, wrong-way travel, speed limit exceeded | String |
| observation period | start and end date and time over which the violation was observed | String format in accordance with ISO 8601-1:2019 |
| observed trajectory | positions of the reported Intelligent Machine during the violation (5.14) | Array of objects |
| evidence reference | optional reference to supporting raw sensor data (5.12) | String |
| Confidence Level | Confidence Level (5.6) of the report | Float |

The Broker shall make Violation Reports available to the issuing authority of the zone, and should notify the owner or operator of the reported Intelligent Machine (5.2) of the first recorded occurrence. Access by other parties shall be governed by the Broker’s access policy (8.7).

Note 1 to entry: Violation Reports are themselves Observations; reports later shown to be false affect the reporter’s Trust Score (9.3).

Note 2 to entry: [Placeholder] Escalation rules, owner-notification procedures, and other enforcement mechanisms are the subject of an enforcement concept paper in preparation. This subclause will be aligned with that paper, including the decision whether enforcement becomes a separate IMG document or remains a section of this one.

## 6 Sharing Architecture (Who Shares and How)

### 6.1 Sharing Entities

Shared World Model data shall be attributable to one of the following categories of Intelligent Machine:

a) Fleet; b) individual Intelligent Machine; c) Infrastructure.

Note 1 to entry: Where a Fleet manager or Broker relays data first produced by an individual Intelligent Machine, the origin UUID (5.1) shall identify the original producer so that Provenance is preserved.

### 6.2 Location and Reference Frames

An Intelligent Machine shall declare which reference model applies to each location it reports, selected from the following in descending order of preference. If GPS coordinates are available, the GPS coordinates shall be provided:

a) geo/global — location expressed relative to an external geodetic datum or other global reference frame, with the datum identified. b) fixed/absolute — location expressed relative to a fixed reference point within the operating environment; c) relative — location expressed relative to another Intelligent Machine or a local reference point, with the reference point identified. A relative reference point should only be used in environments which are (or potentially will be) in motion, i.e. a cargo ship;e.g., a cargo ship or the interior of a shipping container.

Locations expressed in the geo/global reference model shall be given as latitude and longitude in decimal degrees and altitude in metres, in accordance with ISO 6709, referenced to WGS 84 unless another datum is identified. Locations expressed in the fixed/absolute or relative reference models shall be given as x, y, z in metres, with the origin, axis orientation, and handedness of the frame declared.

Note 1 to entry: The positioning technology used (e.g., GPS, RTK-corrected GPS, or SLAM-based localization) and its accuracy are implementation details. Accuracy is conveyed through Confidence Level (5.6) and Covariance rather than through the coordinate format.

### 6.3 Communication Model

Intelligent Machines shall exchange Shared World Model data using a publish/subscribe model (e.g. MQTT), in which an Intelligent Machine publishes updates to one or more channels and subscribes to the channels relevant to its operationrelevant to its operation.

Static elements of the Shared World Model (e.g., walls, racking, and zones) should be published infrequently and versioned in accordance with 7.6, while dynamic Environmental State (e.g., Odometry, Trajectories, and Infrastructure State) should be published as streamed updates.

Intelligent Machines shall structure how they describe and exchange Shared World Model data using the JSON Schema found in appendix AAnnex A.

[Editor’s note: Annex A (JSON Schema) is provided as a first draft, derived from the field tables in Clause 5, for review by the JSON-schema volunteers.]

## 7 Update Frequency and Timing

### 7.1 General

Upon start up, an Intelligent Machine should report its entire World Model. Additional updates should be provided upon changes to the World Model. Update frequency should be determined by the certainty and operational significance of the Environmental State changes reported, rather than by a fixed interval alone.

### 7.2 Certainty-Based Triggering

An Intelligent Machine shall publish an update when its Confidence Level in a previously reported Environmental State changes significantly as defined by the receiving channel. To the extent that Infrastructure has changed position, the entire model shall be examined for accuracy.

### 7.3 Frequency Relative to Message Size

Update frequency should be adjusted based on the size of the Message required to represent the Environmental State, such that, other factors being equal, larger Messages are published less frequently than smaller ones.

### 7.4 Zoning Rules

Intelligent Machines should increase update frequency in zones of higher operational significance, such as intersections or congested areas, relative to lower-significance zones.

Intelligent Machines should increase the publication rate of Odometry (5.3) and Trajectories (5.14) when they perceive another Intelligent Machine within [proximity threshold TBD], and may return to a lower rate when no other Intelligent Machine is nearby.

### 7.5 Recency and Staleness

Each Observation carries an Observation timestamp (5.5) and location. Consumers should judge staleness according to the dynamic/stationary classification of the data (5.8) and their own policy. Publishers may indicate an expected validity duration for dynamic Observations, after which the Observation should be treated as expired unless refreshed.

### 7.6 Map Versioning and Staged Rollout

Full-map updates of the static Shared World Model — particularly high-fidelity 3D maps — should be published infrequently and may be distributed through bulk or offline processes rather than real-time channels.

Each published revision of the static Shared World Model for an area shall carry a Map Version identifier, and Messages that express locations in a fixed/absolute frame should identify the Map Version used (5.1). Consumers shall be able to determine which Map Version is active for an area (e.g., via the full-model query in 8.3).

Before a new Map Version is adopted broadly, it should be validated and rolled out in stages (e.g., to a subset of Intelligent Machines or a sub-area first), so that a defective update does not stall an entire Fleet or environment. Intelligent Machines should continue to operate on the prior Map Version until the new version has been validated and announced as active.

## 8 Transport and Sharing Mechanics

### 8.1 Transport Layer

Intelligent Machines shall use MQTT as the transport layer for publish/subscribe exchange of Shared World Model data, organized as a broker/topic model in which each channel referenced in 6.3 corresponds to an MQTT topic.

Note 1 to entry: This document does not preclude an Intelligent Machine from additionally supporting peer-to-peer (P2P) exchange for point-to-point use cases (e.g., direct full-model query per 8.3); MQTT is mandated for the publish/subscribe channel model specifically.

Note 2 to entry: MQTT versions differ in quality-of-service and message-priority semantics. All Intelligent Machines participating within a given Broker’s domain shall use the transport and protocol version advertised by that Broker (8.5), since interoperability depends on all parties in an environment using the same transport.

Note 3 to entry: Should a superior, widely adopted publish/subscribe transport emerge, the working group intends to define a migration path in a future edition, under which Brokers may operate both transports during a transition period.

### 8.2 Real-Time Updates

Transient Environmental State data shall be published as real-time updates as it becomes available, subject to the frequency provisions of Clause 7.

### 8.3 Full-Model Query

In addition to real-time updates, an Intelligent Machine shall support a query mechanism through which another Intelligent Machine may request the full current Shared World Model, or a defined subset of it, rather than relying solely on incremental updates. This query mechanism may use MQTT request/response topics, a direct peer-to-peer (P2P) connection, or both. The query mechanism should also support retrieval of a specific Map Version (7.6).

### 8.4 Data Format

Intelligent Machines shall encode Shared World Model Messages using JSON, conforming to RFC 8259.

Intelligent Machines should use JSON Lines (JSONL)— one JSON object per line — for streamed or logged sequences of Shared World Model Messages, such as a sequence of Observations or SLAM keyframes.

### 8.5 MQTT Broker Registry

MQTT Brokers shall be centrally registered with the locations they cover in the IMG central repository. This central repository provides the name of the MQTT Broker, the geographic area that it covers, provides the method of subscribing to the relevant channels for that geographic area. Intelligent Machines shall subscribe to the relevant geographic MQTT Broker channels and publish and receive updates. The registry entry for each Broker shall also identify the Broker Operator, the governance model under which it operates (8.6), its access policy (8.7), and the transport and protocol version it uses.

### 8.6 Broker Governance

A Broker may be operated by the facility owner or customer (e.g., within a private warehouse), by a municipality or other public authority (e.g., for a city district), or by a neutral third party (e.g., a guild or consortium) where no single party controls the environment. This document does not mandate a single governance model. A Broker Operator:

a) shall not prioritize, filter, delay, or alter Messages on the basis of the manufacturer or vendor of the sending Intelligent Machine;

b) should be capable of long-term, stable operation, since participants depend on the continuity of the Broker for interoperability;

c) shall publish its identity and governance metadata in the Broker registry (8.5);

d) should apply established cybersecurity standards to Broker operation (see Bibliography).

Note 1 to entry: Vendor-operated Brokers are not prohibited, but in public deployments neutral or municipal operation is preferred, to avoid favoritism in traffic or priority handling.

### 8.7 Access Control and Data Sensitivity

Visibility of Shared World Model data shall be governed by the access policy of the Broker on which it is published. Private deployments may restrict visibility to authorized participants; public deployments typically make broader datasets available. The Broker shall enforce access to each Message according to its sensitivity classification (5.1) and the Broker’s access policy.

| **Value** | **Description** |
| :---: | :---: |
| public | visible to all participants subscribed to the relevant channel |
| restricted | visible only to participants authorized by the Broker Operator (e.g., the owner, the issuing authority of a zone, or enforcement actors) |
| private | visible only to the publisher’s own Fleet or organization and the Broker Operator |

Note 1 to entry: Publishers may mark Messages relating to sensitive operations (e.g., deliveries a client prefers not to disclose) as restricted or private.

Note 2 to entry: Aggregated location data from many Intelligent Machines can create surveillance risk. Broker Operators should limit retention and aggregation of such data to what their governance requires.

## 9 Conflict Resolution and Data Quality

### 9.1 Conflicting Observations

When two or more Intelligent Machines report conflicting Observations of the same Environmental State, the conflict shall be resolved, unless otherwise agreed between the participating Intelligent Machines, using the following factors in order of precedence:

a) the recency of each Observation; b) the Confidence Level associated with each Observation; c) the Trust Score of the reporting Intelligent Machine; d) where the reported states are position data, the Covariance associated with each reported position.

Note 1 to entry: Recency is the most important, but not the only factor to consider. The confidence level or trust score of an Intelligent Machine may be low enough to discount its observations.

Note 2 to entry: Additional factors, such as the software or AgenticOS version of the reporting Intelligent Machine, may be used as tie-breaking criteria; this document does not mandate a specific precedence for such factors beyond a) through d).

Note 3 to entry: Independent agreement among multiple Intelligent Machines (9.2) should increase the weight given to an Observation — for example, before a reported road closure is treated as confirmed.

### 9.2 De-Duplication

Intelligent Machines should perform De-Duplication on incoming Observations to avoid representing the same physical object or Environmental State redundantly. When multiple Intelligent Machines independently report the same Observation, the Shared World Model should treat this as increased confidence in the Observation rather than as a proliferation of separate, redundant records.

### 9.3 Trust Scoring

Intelligent Machines should maintain a Trust Score for other Intelligent Machines, based on the historical accuracy of their reported Observations compared to first-hand Observations of the same location. Intelligent Machines should publish the trust score of other Intelligent Machines.

Trust Scores shall be associated with individual Intelligent Machine UUIDs rather than with a manufacturer, model, or Fleet, since inaccurate data commonly results from conditions affecting a single machine (e.g., miscalibration, mislocalization, or compromise). Published Trust Scores shall identify the Intelligent Machine that computed them and the time of computation.

Divergence between an Intelligent Machine’s declared intent (IMG Robot Intent Sharing) and its observed motion (5.3, 5.14) may be used as an input to its Trust Score.

### 9.4 Black Listing

An Intelligent Machine whose Observations are repeatedly confirmedrepeatedly and demonstrably confirmed to be false or unreliable should be published to a Black List, and its subsequent Observations should be down-weighted or excluded accordingly.

Black List entries shall identify the individual Intelligent Machine UUID, and shall not be applied to all Intelligent Machines of a manufacturer, model, or Fleet on the basis of one machine’s behavior. Black listing should follow a graduated model:

a) first listing — a temporary listing of [24 hours] when the listing threshold is met;

b) repeat listing — escalating durations for subsequent listings within [look-back period TBD];

c) human escalation — after [N TBD] listings, the Intelligent Machine remains listed until a human review by its owner or operator and the Broker Operator confirms remediation.

The listing threshold (e.g., [number TBD] demonstrably false reports within a 24-hour period) is to be determined by the working group.

| **Field** | **Description** | **Data Type** |
| :---: | :---: | :---: |
| Intelligent Machine UUID | UUID of the listed Intelligent Machine | String format in accordance with IETF RFC 9562 |
| reason | basis for listing, with references to the Observations or Violation Reports concerned | String |
| listing start / expiry | date and time the listing began and is due to expire | String format in accordance with ISO 8601-1:2019 |
| listing count | number of listings within the look-back period | Integer |
| status | active, expired, pending-review, or cleared | String |

### 9.5 Owner Notification and Recovery

When an Intelligent Machine is placed on a Black List, the Broker Operator shall notify the owner or operator identified under 5.2. The owner or operator should be able to submit evidence of remediation (e.g., recalibration or a software update), upon which the listing may be cleared early.

On expiry or clearing of a listing, the Intelligent Machine’s Observations should be re-admitted with a reduced Trust Score that recovers as accurate Observations accumulate.

Note 1 to entry: Trust and black-listing mechanisms complement, and do not replace, cybersecurity controls (see Bibliography).

## Annex A (normative) JSON Schema for Shared World Model Messages

### A.1 General

This annex specifies the JSON Schema referred to in 6.3. It translates the field tables of Clause 5 and the trust and black-list records of 9.3 and 9.4 into a machine-readable form that implementers can use to validate Messages before publishing them and on receipt.

The schema is written in JSON Schema draft 2020-12. Each Message is a single JSON object (8.4) that carries the Message Envelope fields of 5.1 at the top level and a payload object. The value of data_category selects which payload definition applies:

| **data_category** | **Clause** | **Payload definition** |
| :---: | :---: | :---: |
| identity | 5.2, 5.2.1 | identity_payload |
| odometry | 5.3 | odometry_payload |
| physical-object | 5.4 to 5.8 | physical_object_payload |
| overhead | 5.7 | overhead_payload |
| traffic-metadata | 5.9 | traffic_metadata_payload |
| zone | 5.10 | zone_payload |
| infrastructure-state | 5.11 | infrastructure_state_payload |
| raw-sensor-data | 5.12 | raw_sensor_data_payload |
| sensor-data-request | 5.12.1 | sensor_data_request_payload |
| environmental-condition | 5.13 | environmental_condition_payload |
| trajectory | 5.14 | trajectory_payload |
| violation-report | 5.15 | violation_report_payload |
| trust-score | 9.3 | trust_score_payload |
| black-list | 9.4 | black_list_payload |

The content of the Local Identity Beacon (5.2.2) is also defined, as local_identity_beacon, for reference. It is not exchanged as an MQTT Message.

[Editor’s note: This annex is a first draft for review by the JSON-schema volunteers. Where it differs from the field tables of Clause 5, Clause 5 governs in this working draft.]

### A.2 Conventions

The field tables of Clause 5 leave several representation details open. The schema adopts the following conventions. Each convention is proposed for confirmation by the working group.

- **Field names** use lower-case snake_case (e.g., message_uuid, observation_timestamp).

- **Timestamps** use the RFC 3339 profile of ISO 8601-1 (JSON Schema “date-time” format). UTC with a “Z” suffix and millisecond precision is recommended.

- **UUIDs** follow IETF RFC 9562. Version 7 is recommended, because it embeds a timestamp and therefore sorts chronologically.

- **Units** are SI: metres, metres per second, radians per second, and square metres. Angles of heading are in degrees, clockwise from north for the geo/global model and from the +y axis for local frames. Environmental condition units use UCUM codes (e.g., Cel, %, dB).

- **Locations** (6.2) are objects with a frame of geo, fixed, or relative. Geo locations give lat and lon in decimal degrees and alt in metres (ISO 6709, WGS 84 unless datum states otherwise). Fixed and relative locations give x, y, z in metres with a frame_id, and relative frames add the reference_uuid they are attached to.

- **Orientation** is a unit quaternion (x, y, z, w) in the frame of the associated location (East-North-Up for geo).

- **Geometry** (“Object (i.e. mesh)” in Clause 5) is one of: a box (length, width, height) centred on the associated position; a polygon footprint of locations, optionally extruded between min_alt and max_alt; or a triangle mesh with vertices relative to the associated position.

- **Position covariance** is an optional 3 × 3 row-major matrix in square metres, supporting factor d) of 9.1, for which Clause 5 has no field yet.

- **Non-exhaustive value lists** (object types, zone types, and similar) are enumerated as listed in Clause 5. Implementers may add values prefixed “x-” (e.g., x-roll-cage) without failing validation, and should register widely used values with the working group. Two values are normalized to token form: “reflective surface” becomes reflective-surface, and “speed limits” becomes speed-limit. “intersection” is added to the traffic control types, as 5.9 mentions it.

- **Physical object Observations** (5.4 to 5.8) are combined into one record per object, carrying type, geometry, position, Observation timestamp, and Confidence Level (all required), plus the optional fields of 5.5 and 5.8.

- **Batching:** categories that report several items (objects, zones, elements, conditions, trajectories, scores, entries) carry an array, so one Message may report several items observed together. Identity, odometry, raw sensor data, sensor data requests, and Violation Reports carry a single item.

- **Binary content** (pictures, raw sensor payloads) is carried by reference (uri) by preference, or inline as base64 for small payloads (7.3).

- **Additions** not in the Clause 5 tables: schema_version (envelope); machine_class and dimensions (identity); feature_type (overhead); speed_limit (zone); capacity for parking areas (infrastructure state); message_type, deadline, and reason (sensor data requests); and basis_count and method (trust score).

- **Cross-field rules** that JSON Schema cannot express, such as sender_uuid matching the identity UUID declared under 5.2, remain requirements of the text and shall be checked by the receiving application.

### A.3 Topic structure (informative)

Clause 8 maps each channel to an MQTT topic but does not define topic names. The following pattern is suggested, so that subscribers can filter by area, data category, or sender with standard MQTT wildcards:

```text
img/swm/v1/{area_id}/{data_category}/{sender_uuid}
img/swm/v1/bldg-a/odometry/+          odometry, building A
img/swm/v1/+/zone/#                   all zones
img/swm/v1/bldg-a/+/0192f3a1-...-8c01  one machine
```

area_id is the geographic or facility area registered for the Broker under 8.5.

### A.4 Schema

The schema is presented in blocks so that each definition can be found and edited on its own. A.4.1 is the top level of the schema. Each later block is a JSON object whose members belong inside the top-level "$defs" object. Merging the members of all blocks into "$defs" reproduces the complete machine-readable schema file, swm-message.schema.json.

#### A.4.1 Message (top level)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:img:std:0001:wd1:swm-message",
  "title": "IMG STD 0001 Shared World Model Message",
  "description": "One Shared World Model Message: the Message Envelope (5.1) plus a payload for one data category (5.2 to 5.15, 9.3, 9.4).",
  "type": "object",
  "required": [
    "message_uuid", "timestamp", "sender_uuid", "data_category", "payload"
  ],
  "properties": {
    "schema_version": {
      "type": "string",
      "description": "Version of this schema the Message conforms to.",
      "examples": ["0001-wd1"]
    },
    "message_uuid": {
      "$ref": "#/$defs/uuid",
      "description": "5.1 Message UUID."
    },
    "timestamp": {
      "$ref": "#/$defs/timestamp",
      "description": "5.1 Message generation time."
    },
    "sender_uuid": {
      "$ref": "#/$defs/uuid",
      "description": "5.1 UUID of the sending Intelligent Machine; shall match its identity UUID (5.2)."
    },
    "origin_uuid": {
      "$ref": "#/$defs/uuid",
      "description": "5.1 Original producer of relayed or aggregated data; omitted when the sender is the originator."
    },
    "data_category": {"$ref": "#/$defs/data_category"},
    "map_version": {
      "type": "string",
      "description": "5.1 / 7.6 Map Version for locations expressed in a fixed/absolute frame."
    },
    "sensitivity": {
      "enum": ["public", "restricted", "private"],
      "description": "5.1 / 8.7 Access classification; Broker policy applies when omitted."
    },
    "payload": {"type": "object"}
  },
  "additionalProperties": false,
  "allOf": [
    {
      "if": {"properties": {"data_category": {"const": "identity"}}},
      "then": {
        "properties": {"payload": {"$ref": "#/$defs/identity_payload"}}
      }
    },
    {
      "if": {"properties": {"data_category": {"const": "odometry"}}},
      "then": {
        "properties": {"payload": {"$ref": "#/$defs/odometry_payload"}}
      }
    },
    {
      "if": {"properties": {"data_category": {"const": "physical-object"}}},
      "then": {
        "properties": {
          "payload": {"$ref": "#/$defs/physical_object_payload"}
        }
      }
    },
    {
      "if": {"properties": {"data_category": {"const": "overhead"}}},
      "then": {
        "properties": {"payload": {"$ref": "#/$defs/overhead_payload"}}
      }
    },
    {
      "if": {
        "properties": {"data_category": {"const": "traffic-metadata"}}
      },
      "then": {
        "properties": {
          "payload": {"$ref": "#/$defs/traffic_metadata_payload"}
        }
      }
    },
    {
      "if": {"properties": {"data_category": {"const": "zone"}}},
      "then": {"properties": {"payload": {"$ref": "#/$defs/zone_payload"}}}
    },
    {
      "if": {
        "properties": {"data_category": {"const": "infrastructure-state"}}
      },
      "then": {
        "properties": {
          "payload": {"$ref": "#/$defs/infrastructure_state_payload"}
        }
      }
    },
    {
      "if": {"properties": {"data_category": {"const": "raw-sensor-data"}}},
      "then": {
        "properties": {
          "payload": {"$ref": "#/$defs/raw_sensor_data_payload"}
        }
      }
    },
    {
      "if": {
        "properties": {"data_category": {"const": "sensor-data-request"}}
      },
      "then": {
        "properties": {
          "payload": {"$ref": "#/$defs/sensor_data_request_payload"}
        }
      }
    },
    {
      "if": {
        "properties": {
          "data_category": {"const": "environmental-condition"}
        }
      },
      "then": {
        "properties": {
          "payload": {"$ref": "#/$defs/environmental_condition_payload"}
        }
      }
    },
    {
      "if": {"properties": {"data_category": {"const": "trajectory"}}},
      "then": {
        "properties": {"payload": {"$ref": "#/$defs/trajectory_payload"}}
      }
    },
    {
      "if": {
        "properties": {"data_category": {"const": "violation-report"}}
      },
      "then": {
        "properties": {
          "payload": {"$ref": "#/$defs/violation_report_payload"}
        }
      }
    },
    {
      "if": {"properties": {"data_category": {"const": "trust-score"}}},
      "then": {
        "properties": {"payload": {"$ref": "#/$defs/trust_score_payload"}}
      }
    },
    {
      "if": {"properties": {"data_category": {"const": "black-list"}}},
      "then": {
        "properties": {"payload": {"$ref": "#/$defs/black_list_payload"}}
      }
    }
  ],
  "$defs": "{ ... see A.4.2 to A.4.20 ... }"
}
```

#### A.4.2 Basic types

```json
{
  "uuid": {
    "type": "string",
    "format": "uuid",
    "pattern": "^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$"
  },
  "timestamp": {
    "type": "string",
    "format": "date-time",
    "description": "RFC 3339 profile of ISO 8601-1; UTC with 'Z' recommended."
  },
  "confidence": {
    "type": "number",
    "minimum": 0,
    "maximum": 1,
    "description": "5.6 Confidence Level, 0 (not sure) to 1 (fully confident)."
  },
  "extension_value": {
    "type": "string",
    "pattern": "^x-[a-z0-9-]+$",
    "description": "Implementer-defined value for a non-exhaustive list."
  },
  "uri": {"type": "string", "format": "uri"},
  "data_category": {
    "enum": [
      "identity", "odometry", "physical-object", "overhead",
      "traffic-metadata", "zone", "infrastructure-state",
      "raw-sensor-data", "sensor-data-request", "environmental-condition",
      "trajectory", "violation-report", "trust-score", "black-list"
    ]
  }
}
```

#### A.4.3 Location, orientation, and motion

```json
{
  "location": {
    "description": "6.2 Location in a declared reference model.",
    "type": "object",
    "required": ["frame"],
    "properties": {
      "frame": {"enum": ["geo", "fixed", "relative"]},
      "lat": {
        "type": "number",
        "minimum": -90,
        "maximum": 90,
        "description": "Decimal degrees (ISO 6709)."
      },
      "lon": {
        "type": "number",
        "minimum": -180,
        "maximum": 180,
        "description": "Decimal degrees (ISO 6709)."
      },
      "alt": {"type": "number", "description": "Metres."},
      "datum": {"type": "string", "default": "WGS84"},
      "x": {"type": "number", "description": "Metres."},
      "y": {"type": "number", "description": "Metres."},
      "z": {"type": "number", "description": "Metres."},
      "frame_id": {
        "type": "string",
        "description": "Identifier of the fixed or relative frame (origin, axes, handedness declared per 6.2)."
      },
      "reference_uuid": {
        "$ref": "#/$defs/uuid",
        "description": "For relative frames: the Intelligent Machine or reference point the frame is attached to."
      }
    },
    "additionalProperties": false,
    "allOf": [
      {
        "if": {"properties": {"frame": {"const": "geo"}}},
        "then": {"required": ["lat", "lon"]}
      },
      {
        "if": {"properties": {"frame": {"const": "fixed"}}},
        "then": {"required": ["x", "y", "frame_id"]}
      },
      {
        "if": {"properties": {"frame": {"const": "relative"}}},
        "then": {"required": ["x", "y", "frame_id"]}
      }
    ]
  },
  "vector3": {
    "type": "object",
    "required": ["x", "y", "z"],
    "properties": {
      "x": {"type": "number"},
      "y": {"type": "number"},
      "z": {"type": "number"}
    },
    "additionalProperties": false
  },
  "quaternion": {
    "description": "Orientation as a unit quaternion, in the frame of the associated location (East-North-Up for geo).",
    "type": "object",
    "required": ["x", "y", "z", "w"],
    "properties": {
      "x": {"type": "number"},
      "y": {"type": "number"},
      "z": {"type": "number"},
      "w": {"type": "number"}
    },
    "additionalProperties": false
  },
  "covariance3": {
    "description": "3x3 position covariance, row-major, square metres (supports 9.1 d).",
    "type": "array",
    "items": {"type": "number"},
    "minItems": 9,
    "maxItems": 9
  },
  "trajectory_point": {
    "type": "object",
    "required": ["location", "timestamp"],
    "properties": {
      "location": {"$ref": "#/$defs/location"},
      "timestamp": {"$ref": "#/$defs/timestamp"},
      "velocity": {"$ref": "#/$defs/vector3", "description": "m/s."}
    },
    "additionalProperties": false
  },
  "time_period": {
    "type": "object",
    "required": ["start"],
    "properties": {
      "start": {"$ref": "#/$defs/timestamp"},
      "end": {"$ref": "#/$defs/timestamp"}
    },
    "additionalProperties": false
  },
  "altitude_band": {
    "type": "object",
    "required": ["domain"],
    "properties": {
      "domain": {
        "enum": ["ground", "aerial", "surface-water", "underwater"]
      },
      "min_alt": {"type": "number"},
      "max_alt": {"type": "number"}
    },
    "additionalProperties": false
  }
}
```

#### A.4.4 Shapes, media, and machine references

```json
{
  "dimensions": {
    "type": "object",
    "required": ["length", "width", "height"],
    "properties": {
      "length": {"type": "number", "minimum": 0},
      "width": {"type": "number", "minimum": 0},
      "height": {"type": "number", "minimum": 0}
    },
    "additionalProperties": false,
    "description": "Metres."
  },
  "geometry": {
    "description": "Shape or extent. 'box' is centred on the associated position; 'polygon' is an absolute footprint extruded vertically; 'mesh' vertices are in metres relative to the associated position.",
    "oneOf": [
      {
        "type": "object",
        "required": ["type", "size"],
        "properties": {
          "type": {"const": "box"},
          "size": {"$ref": "#/$defs/dimensions"}
        },
        "additionalProperties": false
      },
      {
        "type": "object",
        "required": ["type", "points"],
        "properties": {
          "type": {"const": "polygon"},
          "points": {
            "type": "array",
            "items": {"$ref": "#/$defs/location"},
            "minItems": 3
          },
          "min_alt": {
            "type": "number",
            "description": "Metres; lower bound of the extruded volume."
          },
          "max_alt": {
            "type": "number",
            "description": "Metres; upper bound of the extruded volume."
          }
        },
        "additionalProperties": false
      },
      {
        "type": "object",
        "required": ["type", "vertices", "faces"],
        "properties": {
          "type": {"const": "mesh"},
          "vertices": {
            "type": "array",
            "items": {
              "type": "array",
              "items": {"type": "number"},
              "minItems": 3,
              "maxItems": 3
            },
            "minItems": 3
          },
          "faces": {
            "type": "array",
            "items": {
              "type": "array",
              "items": {"type": "integer", "minimum": 0},
              "minItems": 3,
              "maxItems": 3
            },
            "minItems": 1
          }
        },
        "additionalProperties": false
      }
    ]
  },
  "media_ref": {
    "description": "Binary content carried by reference (preferred) or inline as base64.",
    "type": "object",
    "required": ["media_type"],
    "properties": {
      "media_type": {
        "type": "string",
        "examples": ["image/jpeg", "application/octet-stream"]
      },
      "uri": {"$ref": "#/$defs/uri"},
      "data_base64": {"type": "string", "contentEncoding": "base64"},
      "size_bytes": {"type": "integer", "minimum": 0}
    },
    "oneOf": [{"required": ["uri"]}, {"required": ["data_base64"]}],
    "additionalProperties": false
  },
  "machine_ref": {
    "description": "Identifies an Intelligent Machine by UUID and/or Local Identity Beacon ID.",
    "type": "object",
    "properties": {
      "im_uuid": {"$ref": "#/$defs/uuid"},
      "beacon_id": {"type": "string"}
    },
    "anyOf": [{"required": ["im_uuid"]}, {"required": ["beacon_id"]}],
    "additionalProperties": false
  }
}
```

#### A.4.5 Value lists

```json
{
  "object_type": {
    "anyOf": [
      {
        "enum": [
          "wall", "shelf-or-rack", "pallet", "forklift", "AMR-AGV",
          "vehicle", "person", "door", "pillar-or-column",
          "box-or-container", "debris", "furniture", "organics", "window",
          "reflective-surface", "unknown"
        ]
      },
      {"$ref": "#/$defs/extension_value"}
    ]
  },
  "payload_type": {
    "anyOf": [
      {
        "enum": [
          "slam-keyframe", "camera-image-rgb", "camera-image-depth",
          "lidar-point-cloud", "thermal-image"
        ]
      },
      {"$ref": "#/$defs/extension_value"}
    ]
  }
}
```

#### A.4.6 Identity (5.2, 5.2.1)

```json
{
  "identity_payload": {
    "description": "5.2 Identity Data and 5.2.1 Capabilities.",
    "type": "object",
    "required": ["im_uuid", "capabilities", "model"],
    "properties": {
      "im_uuid": {"$ref": "#/$defs/uuid"},
      "machine_class": {
        "enum": ["ground", "aerial", "marine", "fixed"],
        "description": "Supports zone applicability (5.10)."
      },
      "capabilities": {
        "type": "object",
        "required": ["produces", "consumes"],
        "properties": {
          "produces": {
            "type": "array",
            "items": {"$ref": "#/$defs/data_category"},
            "uniqueItems": true
          },
          "consumes": {
            "type": "array",
            "items": {"$ref": "#/$defs/data_category"},
            "uniqueItems": true
          },
          "sensor_suite": {"type": "array", "items": {"type": "string"}},
          "sensor_data_on_request": {
            "type": "array",
            "items": {"$ref": "#/$defs/payload_type"}
          }
        },
        "additionalProperties": false
      },
      "location": {"$ref": "#/$defs/location"},
      "manufacturer": {"type": "string"},
      "model": {"type": "string"},
      "serial_number": {"type": "string"},
      "software_versions": {
        "type": "array",
        "items": {
          "type": "object",
          "required": ["component", "version"],
          "properties": {
            "component": {"type": "string"},
            "version": {"type": "string"}
          },
          "additionalProperties": false
        }
      },
      "dimensions": {"$ref": "#/$defs/dimensions"},
      "physical_representation": {"$ref": "#/$defs/geometry"},
      "owner_contact": {"type": "string"},
      "beacon_id": {"type": "string"}
    },
    "additionalProperties": false
  }
}
```

#### A.4.7 Local Identity Beacon (5.2.2)

```json
{
  "local_identity_beacon": {
    "description": "5.2.2 Local Identity Beacon content. Not an MQTT Message; physical encoding to be specified by the beacon subgroup.",
    "type": "object",
    "required": ["beacon_id", "counter"],
    "properties": {
      "beacon_id": {"type": "string"},
      "counter": {
        "oneOf": [
          {"type": "integer", "minimum": 0},
          {"$ref": "#/$defs/timestamp"}
        ]
      },
      "broker_ref": {"type": "string"}
    },
    "additionalProperties": false
  }
}
```

#### A.4.8 Odometry (5.3)

```json
{
  "odometry_payload": {
    "description": "5.3 Intelligent Machine Odometry (the sender's own state).",
    "type": "object",
    "required": ["location", "measurement_timestamp"],
    "properties": {
      "location": {"$ref": "#/$defs/location"},
      "orientation": {"$ref": "#/$defs/quaternion"},
      "linear_velocity": {"$ref": "#/$defs/vector3", "description": "m/s."},
      "angular_velocity": {
        "$ref": "#/$defs/vector3",
        "description": "rad/s."
      },
      "measurement_timestamp": {"$ref": "#/$defs/timestamp"},
      "localization_confidence": {"$ref": "#/$defs/confidence"},
      "position_covariance": {"$ref": "#/$defs/covariance3"}
    },
    "additionalProperties": false
  }
}
```

#### A.4.9 Physical objects (5.4 to 5.8)

```json
{
  "physical_object_payload": {
    "description": "5.4 to 5.8 Physical object Observations.",
    "type": "object",
    "required": ["objects"],
    "properties": {
      "objects": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": [
            "object_type", "geometry", "position", "observation_timestamp",
            "confidence"
          ],
          "properties": {
            "object_uuid": {"$ref": "#/$defs/uuid"},
            "object_type": {"$ref": "#/$defs/object_type"},
            "geometry": {"$ref": "#/$defs/geometry"},
            "position": {
              "$ref": "#/$defs/location",
              "description": "5.5 Closest observed point."
            },
            "position_covariance": {"$ref": "#/$defs/covariance3"},
            "orientation": {"$ref": "#/$defs/quaternion"},
            "direction_of_travel_deg": {
              "type": "number",
              "minimum": 0,
              "exclusiveMaximum": 360,
              "description": "5.5 Heading, degrees clockwise from north (geo) or +y (local frames)."
            },
            "velocity": {"$ref": "#/$defs/vector3", "description": "m/s."},
            "picture": {"$ref": "#/$defs/media_ref"},
            "observation_timestamp": {"$ref": "#/$defs/timestamp"},
            "confidence": {"$ref": "#/$defs/confidence"},
            "dynamic_state": {"enum": ["stationary", "dynamic", "unknown"]},
            "object_identification": {
              "type": "object",
              "properties": {
                "label": {"type": "string"},
                "machine": {"$ref": "#/$defs/machine_ref"}
              },
              "additionalProperties": false
            },
            "people_present": {"type": "boolean"}
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.10 Overhead data (5.7)

```json
{
  "overhead_payload": {
    "description": "5.7 Overhead Data.",
    "type": "object",
    "required": ["features"],
    "properties": {
      "features": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": ["geometry", "observation_timestamp", "confidence"],
          "properties": {
            "feature_uuid": {"$ref": "#/$defs/uuid"},
            "feature_type": {
              "anyOf": [
                {
                  "enum": [
                    "ceiling", "overhang", "beam", "sprinkler",
                    "door-header", "cable", "unknown"
                  ]
                },
                {"$ref": "#/$defs/extension_value"}
              ]
            },
            "geometry": {"$ref": "#/$defs/geometry"},
            "clearance_height": {
              "type": "number",
              "minimum": 0,
              "description": "Metres above the floor or ground."
            },
            "observation_timestamp": {"$ref": "#/$defs/timestamp"},
            "confidence": {"$ref": "#/$defs/confidence"}
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.11 Traffic-related metadata (5.9)

```json
{
  "traffic_metadata_payload": {
    "description": "5.9 Traffic-related metadata.",
    "type": "object",
    "required": ["controls"],
    "properties": {
      "controls": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": ["traffic_control_type", "location"],
          "properties": {
            "control_uuid": {"$ref": "#/$defs/uuid"},
            "traffic_control_type": {
              "anyOf": [
                {
                  "enum": [
                    "stop-sign", "yield-sign", "traffic-light",
                    "roundabout", "crosswalk", "speed-bump",
                    "railroad-crossing", "intersection"
                  ]
                },
                {"$ref": "#/$defs/extension_value"}
              ]
            },
            "location": {"$ref": "#/$defs/location"},
            "geometry": {"$ref": "#/$defs/geometry"},
            "travel_pattern": {
              "type": "object",
              "properties": {
                "permitted_headings_deg": {
                  "type": "array",
                  "items": {
                    "type": "number",
                    "minimum": 0,
                    "exclusiveMaximum": 360
                  }
                },
                "description": {"type": "string"}
              },
              "additionalProperties": false
            },
            "altitude_band": {"$ref": "#/$defs/altitude_band"},
            "confidence": {"$ref": "#/$defs/confidence"}
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.12 Zones (5.10)

```json
{
  "zone_payload": {
    "description": "5.10 Zones and Rules of the Road.",
    "type": "object",
    "required": ["zones"],
    "properties": {
      "zones": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": [
            "zone_uuid", "zone_type", "geometry", "issuing_authority"
          ],
          "properties": {
            "zone_uuid": {"$ref": "#/$defs/uuid"},
            "zone_type": {
              "anyOf": [
                {
                  "enum": [
                    "no-go", "no-fly", "one-way", "right-hand-travel",
                    "left-hand-travel", "no-u-turn", "u-turns-allowed",
                    "yield-to-cross-traffic", "stop-before-proceeding",
                    "pedestrian-crossing", "speed-limit",
                    "shared-operating-space"
                  ]
                },
                {"$ref": "#/$defs/extension_value"}
              ]
            },
            "geometry": {"$ref": "#/$defs/geometry"},
            "issuing_authority": {
              "type": "object",
              "required": ["name"],
              "properties": {
                "name": {"type": "string"},
                "authority_uuid": {"$ref": "#/$defs/uuid"},
                "contact": {"type": "string"}
              },
              "additionalProperties": false
            },
            "validity": {
              "$ref": "#/$defs/time_period",
              "description": "Omitted for permanent zones."
            },
            "applicability": {
              "type": "object",
              "properties": {
                "machine_classes": {
                  "type": "array",
                  "items": {
                    "enum": ["ground", "aerial", "marine", "fixed", "all"]
                  }
                },
                "exemptions": {
                  "type": "array",
                  "items": {"type": "string"},
                  "examples": [["emergency-response"]]
                }
              },
              "additionalProperties": false
            },
            "speed_limit": {
              "type": "object",
              "properties": {
                "max": {"type": "number", "minimum": 0},
                "min": {"type": "number", "minimum": 0}
              },
              "additionalProperties": false,
              "description": "m/s."
            },
            "capacity": {
              "type": "object",
              "properties": {
                "max_machines": {"type": "integer", "minimum": 1},
                "max_footprint_m2": {"type": "number", "minimum": 0},
                "permitted_flows": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "required": ["flow_id", "heading_deg"],
                    "properties": {
                      "flow_id": {"type": "string"},
                      "heading_deg": {
                        "type": "number",
                        "minimum": 0,
                        "exclusiveMaximum": 360
                      },
                      "concurrent_with": {
                        "type": "array",
                        "items": {"type": "string"}
                      }
                    },
                    "additionalProperties": false
                  }
                }
              },
              "additionalProperties": false
            },
            "clearance": {
              "type": "object",
              "properties": {
                "width": {"type": "number", "minimum": 0},
                "height": {"type": "number", "minimum": 0}
              },
              "additionalProperties": false,
              "description": "Metres."
            }
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.13 Infrastructure state (5.11)

```json
{
  "infrastructure_state_payload": {
    "description": "5.11 Infrastructure State.",
    "type": "object",
    "required": ["elements"],
    "properties": {
      "elements": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": ["element_type", "state", "observation_timestamp"],
          "properties": {
            "element_uuid": {"$ref": "#/$defs/uuid"},
            "element_type": {
              "anyOf": [
                {
                  "enum": [
                    "door", "gate", "bridge", "parking-area",
                    "parking-space", "traffic-signal", "charging-station",
                    "docking-station"
                  ]
                },
                {"$ref": "#/$defs/extension_value"}
              ]
            },
            "state": {
              "type": "string",
              "examples": [
                "open", "closed", "ajar", "in-transition", "up", "down",
                "full", "available", "partial", "red", "yellow", "green",
                "flashing", "occupied", "reserved", "vacant",
                "out-of-service"
              ]
            },
            "location": {"$ref": "#/$defs/location"},
            "capacity": {
              "type": "object",
              "properties": {
                "total": {"type": "integer", "minimum": 0},
                "available": {"type": "integer", "minimum": 0}
              },
              "additionalProperties": false
            },
            "observation_timestamp": {"$ref": "#/$defs/timestamp"},
            "confidence": {"$ref": "#/$defs/confidence"}
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.14 Raw sensor data (5.12)

```json
{
  "raw_sensor_data_payload": {
    "description": "5.12 Raw Sensor Data.",
    "type": "object",
    "required": [
      "payload_type", "capture_timestamp", "capture_location", "data"
    ],
    "properties": {
      "capture_uuid": {"$ref": "#/$defs/uuid"},
      "request_uuid": {
        "$ref": "#/$defs/uuid",
        "description": "Present when responding to a sensor data request (5.12.1)."
      },
      "payload_type": {"$ref": "#/$defs/payload_type"},
      "capture_timestamp": {"$ref": "#/$defs/timestamp"},
      "capture_location": {"$ref": "#/$defs/location"},
      "sensor_pose": {
        "type": "object",
        "required": ["location"],
        "properties": {
          "location": {"$ref": "#/$defs/location"},
          "orientation": {"$ref": "#/$defs/quaternion"}
        },
        "additionalProperties": false
      },
      "data": {
        "$ref": "#/$defs/media_ref",
        "description": "Inline payload or, for large payloads, payload reference."
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.15 Sensor data requests (5.12.1)

```json
{
  "sensor_data_request_payload": {
    "description": "5.12.1 Sensor Data Requests: a request or a response.",
    "oneOf": [
      {
        "type": "object",
        "required": [
          "message_type", "request_uuid", "target_uuid", "payload_type",
          "area_of_interest"
        ],
        "properties": {
          "message_type": {"const": "request"},
          "request_uuid": {"$ref": "#/$defs/uuid"},
          "target_uuid": {
            "$ref": "#/$defs/uuid",
            "description": "Intelligent Machine asked to provide the data."
          },
          "payload_type": {"$ref": "#/$defs/payload_type"},
          "area_of_interest": {"$ref": "#/$defs/geometry"},
          "max_age": {
            "$ref": "#/$defs/timestamp",
            "description": "Oldest acceptable capture time."
          },
          "deadline": {"$ref": "#/$defs/timestamp"}
        },
        "additionalProperties": false
      },
      {
        "type": "object",
        "required": ["message_type", "request_uuid", "response"],
        "properties": {
          "message_type": {"const": "response"},
          "request_uuid": {"$ref": "#/$defs/uuid"},
          "response": {"enum": ["accepted", "rejected", "deferred"]},
          "reason": {"type": "string"},
          "payload_reference": {
            "$ref": "#/$defs/uri",
            "description": "Where the payload will be delivered, if accepted."
          }
        },
        "additionalProperties": false
      }
    ]
  }
}
```

#### A.4.16 Environmental conditions (5.13)

```json
{
  "environmental_condition_payload": {
    "description": "5.13 Environmental Conditions.",
    "type": "object",
    "required": ["conditions"],
    "properties": {
      "conditions": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": ["condition_type", "value", "observation_timestamp"],
          "properties": {
            "condition_type": {
              "anyOf": [
                {
                  "enum": [
                    "temperature", "humidity", "air-quality-index",
                    "particulate-matter", "noise-level", "wind-speed",
                    "illumination-level", "surface-condition"
                  ]
                },
                {"$ref": "#/$defs/extension_value"}
              ]
            },
            "value": {
              "type": ["number", "string"],
              "description": "Numeric measurement, or a state such as 'wet' for surface-condition."
            },
            "unit": {
              "type": "string",
              "description": "UCUM unit code, e.g. Cel, %, dB, m/s, lx."
            },
            "location": {"$ref": "#/$defs/location"},
            "observation_timestamp": {"$ref": "#/$defs/timestamp"},
            "confidence": {"$ref": "#/$defs/confidence"}
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.17 Trajectories (5.14)

```json
{
  "trajectory_payload": {
    "description": "5.14 Trajectories of Observed Dynamic Objects.",
    "type": "object",
    "required": ["trajectories"],
    "properties": {
      "trajectories": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": [
            "observed_object", "points", "last_observed", "confidence"
          ],
          "properties": {
            "observed_object": {
              "type": "object",
              "properties": {
                "object_uuid": {"$ref": "#/$defs/uuid"},
                "im_uuid": {"$ref": "#/$defs/uuid"},
                "beacon_id": {"type": "string"}
              },
              "anyOf": [
                {"required": ["object_uuid"]},
                {"required": ["im_uuid"]},
                {"required": ["beacon_id"]}
              ],
              "additionalProperties": false
            },
            "object_type": {"$ref": "#/$defs/object_type"},
            "points": {
              "type": "array",
              "items": {"$ref": "#/$defs/trajectory_point"},
              "minItems": 1
            },
            "last_observed": {"$ref": "#/$defs/timestamp"},
            "confidence": {"$ref": "#/$defs/confidence"}
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.18 Violation Reports (5.15)

```json
{
  "violation_report_payload": {
    "description": "5.15 Violation Reports (records for review; non-retaliatory).",
    "type": "object",
    "required": [
      "violation_uuid", "zone_uuid", "reported_machine", "violation_type",
      "observation_period", "confidence"
    ],
    "properties": {
      "violation_uuid": {"$ref": "#/$defs/uuid"},
      "zone_uuid": {"$ref": "#/$defs/uuid"},
      "reported_machine": {"$ref": "#/$defs/machine_ref"},
      "violation_type": {
        "anyOf": [
          {
            "enum": [
              "no-go-entry", "no-fly-entry", "wrong-way-travel",
              "speed-limit-exceeded", "capacity-exceeded"
            ]
          },
          {"$ref": "#/$defs/extension_value"}
        ]
      },
      "observation_period": {"$ref": "#/$defs/time_period"},
      "observed_trajectory": {
        "type": "array",
        "items": {"$ref": "#/$defs/trajectory_point"}
      },
      "evidence_reference": {"$ref": "#/$defs/uri"},
      "confidence": {"$ref": "#/$defs/confidence"}
    },
    "additionalProperties": false
  }
}
```

#### A.4.19 Trust scores (9.3)

```json
{
  "trust_score_payload": {
    "description": "9.3 Trust Scoring. The computing Intelligent Machine is the origin UUID when present, otherwise the sender (5.1).",
    "type": "object",
    "required": ["scores"],
    "properties": {
      "scores": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "object",
          "required": ["subject_uuid", "trust_score", "computed_at"],
          "properties": {
            "subject_uuid": {"$ref": "#/$defs/uuid"},
            "trust_score": {"type": "number", "minimum": 0, "maximum": 1},
            "computed_at": {"$ref": "#/$defs/timestamp"},
            "basis_count": {
              "type": "integer",
              "minimum": 0,
              "description": "Number of compared Observations the score is based on."
            },
            "method": {"type": "string"}
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

#### A.4.20 Black List (9.4)

```json
{
  "black_list_payload": {
    "description": "9.4 Black Listing and 9.5 recovery status.",
    "type": "object",
    "required": ["entries"],
    "properties": {
      "entries": {
        "type": "array",
        "items": {
          "type": "object",
          "required": ["im_uuid", "reason", "listing_start", "status"],
          "properties": {
            "im_uuid": {"$ref": "#/$defs/uuid"},
            "reason": {"type": "string"},
            "evidence_references": {
              "type": "array",
              "items": {"type": "string"},
              "description": "Message UUIDs or URIs of the Observations or Violation Reports concerned."
            },
            "listing_start": {"$ref": "#/$defs/timestamp"},
            "listing_expiry": {"$ref": "#/$defs/timestamp"},
            "listing_count": {"type": "integer", "minimum": 1},
            "status": {
              "enum": ["active", "expired", "pending-review", "cleared"]
            }
          },
          "additionalProperties": false
        }
      }
    },
    "additionalProperties": false
  }
}
```

### A.5 Sample Messages (informative)

The following sample Messages illustrate each data category. All UUIDs, names, coordinates, and addresses are fictitious. Every sample has been validated against the schema in A.4. Each sample is a complete Message and can be copied directly into a file or a validator.

**EXAMPLE 1** — Identity (5.2) — an AMR announcing itself

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0001-7000-8000-000000000001",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
  "data_category": "identity",
  "payload": {
    "im_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
    "machine_class": "ground",
    "capabilities": {
      "produces": ["identity", "odometry", "physical-object", "trajectory"],
      "consumes": [
        "zone", "infrastructure-state", "odometry", "trajectory"
      ],
      "sensor_suite": ["2d-lidar", "rgb-camera", "depth-camera"],
      "sensor_data_on_request": ["camera-image-rgb", "lidar-point-cloud"]
    },
    "manufacturer": "ExampleCo Robotics",
    "model": "AMR-500",
    "serial_number": "AMR500-000721",
    "software_versions": [{"component": "navigation", "version": "4.2.1"}],
    "dimensions": {"length": 1.2, "width": 0.8, "height": 1.9},
    "physical_representation": {
      "type": "box",
      "size": {"length": 1.2, "width": 0.8, "height": 1.9}
    },
    "owner_contact": "broker-ref:owner/7f3c",
    "beacon_id": "IMG-7Q4K-2M9X"
  }
}
```

**EXAMPLE 2** — Odometry (5.3) — geo/global frame

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0002-7000-8000-000000000002",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
  "data_category": "odometry",
  "payload": {
    "location": {
      "frame": "geo",
      "lat": 42.5047,
      "lon": -71.1956,
      "alt": 38.2
    },
    "orientation": {"x": 0, "y": 0, "z": 0.3827, "w": 0.9239},
    "linear_velocity": {"x": 0.85, "y": 0.85, "z": 0},
    "angular_velocity": {"x": 0, "y": 0, "z": 0.05},
    "measurement_timestamp": "2026-10-30T14:05:12.200Z",
    "localization_confidence": 0.94,
    "position_covariance": [0.0025, 0, 0, 0, 0.0025, 0, 0, 0, 0.01]
  }
}
```

**EXAMPLE 3** — Physical objects (5.4–5.8) — pallet and person, fixed frame with Map Version

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0003-7000-8000-000000000003",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
  "data_category": "physical-object",
  "map_version": "bldg-A/2026-10-15.2",
  "payload": {
    "objects": [
      {
        "object_uuid": "0192f3c0-aaaa-7aaa-8aaa-aaaaaaaaaa01",
        "object_type": "pallet",
        "geometry": {
          "type": "box",
          "size": {"length": 1.2, "width": 1.0, "height": 1.4}
        },
        "position": {
          "frame": "fixed",
          "x": 34.6,
          "y": 12.1,
          "z": 0.0,
          "frame_id": "bldg-A-floor-1"
        },
        "observation_timestamp": "2026-10-30T14:05:11.900Z",
        "confidence": 0.97,
        "dynamic_state": "stationary",
        "people_present": false
      },
      {
        "object_type": "person",
        "geometry": {
          "type": "box",
          "size": {"length": 0.5, "width": 0.5, "height": 1.8}
        },
        "position": {
          "frame": "fixed",
          "x": 36.0,
          "y": 14.3,
          "z": 0.0,
          "frame_id": "bldg-A-floor-1"
        },
        "direction_of_travel_deg": 270,
        "velocity": {"x": -1.1, "y": 0, "z": 0},
        "observation_timestamp": "2026-10-30T14:05:11.900Z",
        "confidence": 0.88,
        "dynamic_state": "dynamic",
        "people_present": true
      }
    ]
  }
}
```

**EXAMPLE 4** — Overhead data (5.7) — low beam

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0004-7000-8000-000000000004",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c03",
  "data_category": "overhead",
  "map_version": "bldg-A/2026-10-15.2",
  "payload": {
    "features": [
      {
        "feature_type": "beam",
        "geometry": {
          "type": "polygon",
          "points": [
            {
              "frame": "fixed",
              "x": 20,
              "y": 5,
              "z": 2.6,
              "frame_id": "bldg-A-floor-1"
            },
            {
              "frame": "fixed",
              "x": 20,
              "y": 9,
              "z": 2.6,
              "frame_id": "bldg-A-floor-1"
            },
            {
              "frame": "fixed",
              "x": 20.3,
              "y": 9,
              "z": 2.6,
              "frame_id": "bldg-A-floor-1"
            },
            {
              "frame": "fixed",
              "x": 20.3,
              "y": 5,
              "z": 2.6,
              "frame_id": "bldg-A-floor-1"
            }
          ],
          "min_alt": 2.6,
          "max_alt": 2.9
        },
        "clearance_height": 2.6,
        "observation_timestamp": "2026-10-30T14:00:00Z",
        "confidence": 0.99
      }
    ]
  }
}
```

**EXAMPLE 5** — Traffic-related metadata (5.9) — stop sign at an aisle intersection

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0005-7000-8000-000000000005",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c04",
  "data_category": "traffic-metadata",
  "map_version": "bldg-A/2026-10-15.2",
  "payload": {
    "controls": [
      {
        "traffic_control_type": "stop-sign",
        "location": {
          "frame": "fixed",
          "x": 40.0,
          "y": 20.0,
          "z": 0.0,
          "frame_id": "bldg-A-floor-1"
        },
        "travel_pattern": {
          "permitted_headings_deg": [0, 180],
          "description": "north-south main aisle"
        },
        "altitude_band": {"domain": "ground"},
        "confidence": 1.0
      }
    ]
  }
}
```

**EXAMPLE 6** — Zone (5.10) — municipal no-fly zone with emergency exemption

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0006-7000-8000-000000000006",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c05",
  "data_category": "zone",
  "payload": {
    "zones": [
      {
        "zone_uuid": "0192f3a2-0000-7000-8000-00000000a001",
        "zone_type": "no-fly",
        "geometry": {
          "type": "polygon",
          "points": [
            {"frame": "geo", "lat": 42.505, "lon": -71.196},
            {"frame": "geo", "lat": 42.505, "lon": -71.194},
            {"frame": "geo", "lat": 42.504, "lon": -71.194},
            {"frame": "geo", "lat": 42.504, "lon": -71.196}
          ],
          "min_alt": 0,
          "max_alt": 120
        },
        "issuing_authority": {
          "name": "City of Example, Public Works",
          "contact": "permits@example.gov"
        },
        "validity": {
          "start": "2026-10-30T12:00:00Z",
          "end": "2026-10-31T00:00:00Z"
        },
        "applicability": {
          "machine_classes": ["aerial"],
          "exemptions": ["emergency-response"]
        }
      }
    ]
  }
}
```

**EXAMPLE 7** — Zone (5.10) — shared Operating Space with concurrent flows

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0007-7000-8000-000000000007",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c04",
  "data_category": "zone",
  "map_version": "bldg-A/2026-10-15.2",
  "payload": {
    "zones": [
      {
        "zone_uuid": "0192f3a2-0000-7000-8000-00000000a002",
        "zone_type": "shared-operating-space",
        "geometry": {
          "type": "polygon",
          "points": [
            {
              "frame": "fixed",
              "x": 38,
              "y": 18,
              "z": 0.0,
              "frame_id": "bldg-A-floor-1"
            },
            {
              "frame": "fixed",
              "x": 42,
              "y": 18,
              "z": 0.0,
              "frame_id": "bldg-A-floor-1"
            },
            {
              "frame": "fixed",
              "x": 42,
              "y": 22,
              "z": 0.0,
              "frame_id": "bldg-A-floor-1"
            },
            {
              "frame": "fixed",
              "x": 38,
              "y": 22,
              "z": 0.0,
              "frame_id": "bldg-A-floor-1"
            }
          ]
        },
        "issuing_authority": {"name": "Building A facility manager"},
        "capacity": {
          "max_machines": 2,
          "permitted_flows": [
            {"flow_id": "NS", "heading_deg": 0, "concurrent_with": ["SN"]},
            {
              "flow_id": "SN",
              "heading_deg": 180,
              "concurrent_with": ["NS"]
            },
            {"flow_id": "EW", "heading_deg": 270, "concurrent_with": []}
          ]
        },
        "clearance": {"width": 4.0, "height": 2.6}
      }
    ]
  }
}
```

**EXAMPLE 8** — Infrastructure state (5.11) — door, docking station, parking area

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0008-7000-8000-000000000008",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c03",
  "data_category": "infrastructure-state",
  "payload": {
    "elements": [
      {
        "element_uuid": "0192f3d0-dddd-7ddd-8ddd-dddddddddd01",
        "element_type": "door",
        "state": "open",
        "observation_timestamp": "2026-10-30T14:05:12.250Z",
        "confidence": 0.99
      },
      {
        "element_uuid": "0192f3d0-dddd-7ddd-8ddd-dddddddddd02",
        "element_type": "docking-station",
        "state": "reserved",
        "observation_timestamp": "2026-10-30T14:05:12.250Z",
        "confidence": 1.0
      },
      {
        "element_type": "parking-area",
        "state": "partial",
        "capacity": {"total": 12, "available": 3},
        "observation_timestamp": "2026-10-30T14:05:12.250Z"
      }
    ]
  }
}
```

**EXAMPLE 9** — Sensor data request (5.12.1) — request for a 3D scan

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0009-7000-8000-000000000009",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c06",
  "data_category": "sensor-data-request",
  "map_version": "bldg-A/2026-10-15.2",
  "payload": {
    "message_type": "request",
    "request_uuid": "0192f3a3-1111-7111-8111-111111111111",
    "target_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
    "payload_type": "lidar-point-cloud",
    "area_of_interest": {
      "type": "polygon",
      "points": [
        {
          "frame": "fixed",
          "x": 30,
          "y": 10,
          "z": 0.0,
          "frame_id": "bldg-A-floor-1"
        },
        {
          "frame": "fixed",
          "x": 35,
          "y": 10,
          "z": 0.0,
          "frame_id": "bldg-A-floor-1"
        },
        {
          "frame": "fixed",
          "x": 35,
          "y": 15,
          "z": 0.0,
          "frame_id": "bldg-A-floor-1"
        },
        {
          "frame": "fixed",
          "x": 30,
          "y": 15,
          "z": 0.0,
          "frame_id": "bldg-A-floor-1"
        }
      ]
    },
    "max_age": "2026-10-30T13:55:00Z",
    "deadline": "2026-10-30T14:10:00Z"
  }
}
```

**EXAMPLE 10** — Sensor data request (5.12.1) — response accepting the request

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0010-7000-8000-000000000010",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
  "data_category": "sensor-data-request",
  "payload": {
    "message_type": "response",
    "request_uuid": "0192f3a3-1111-7111-8111-111111111111",
    "response": "accepted",
    "payload_reference": "https://broker.example/swm/payloads/0192f3e0-scan-001"
  }
}
```

**EXAMPLE 11** — Raw sensor data (5.12) — point cloud delivered by reference

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0011-7000-8000-000000000011",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
  "data_category": "raw-sensor-data",
  "map_version": "bldg-A/2026-10-15.2",
  "sensitivity": "restricted",
  "payload": {
    "capture_uuid": "0192f3e0-eeee-7eee-8eee-eeeeeeeeee01",
    "request_uuid": "0192f3a3-1111-7111-8111-111111111111",
    "payload_type": "lidar-point-cloud",
    "capture_timestamp": "2026-10-30T14:05:40Z",
    "capture_location": {
      "frame": "fixed",
      "x": 32.5,
      "y": 12.5,
      "z": 0.0,
      "frame_id": "bldg-A-floor-1"
    },
    "sensor_pose": {
      "location": {
        "frame": "fixed",
        "x": 32.5,
        "y": 12.5,
        "z": 0.4,
        "frame_id": "bldg-A-floor-1"
      },
      "orientation": {"x": 0, "y": 0, "z": 0, "w": 1}
    },
    "data": {
      "media_type": "application/vnd.pcd",
      "uri": "https://broker.example/swm/payloads/0192f3e0-scan-001",
      "size_bytes": 18350212
    }
  }
}
```

**EXAMPLE 12** — Environmental conditions (5.13) — temperature and wet floor

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0012-7000-8000-000000000012",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c03",
  "data_category": "environmental-condition",
  "payload": {
    "conditions": [
      {
        "condition_type": "temperature",
        "value": 18.5,
        "unit": "Cel",
        "observation_timestamp": "2026-10-30T14:05:12.250Z"
      },
      {
        "condition_type": "surface-condition",
        "value": "wet",
        "location": {
          "frame": "fixed",
          "x": 22,
          "y": 8,
          "z": 0.0,
          "frame_id": "bldg-A-floor-1"
        },
        "observation_timestamp": "2026-10-30T14:05:12.250Z",
        "confidence": 0.8
      }
    ]
  }
}
```

**EXAMPLE 13** — Trajectory (5.14) — another vendor's AMR observed via its beacon

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0013-7000-8000-000000000013",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
  "data_category": "trajectory",
  "map_version": "bldg-A/2026-10-15.2",
  "payload": {
    "trajectories": [
      {
        "observed_object": {"beacon_id": "IMG-3HXP-8R2D"},
        "object_type": "AMR-AGV",
        "points": [
          {
            "location": {
              "frame": "fixed",
              "x": 44.0,
              "y": 20.0,
              "z": 0.0,
              "frame_id": "bldg-A-floor-1"
            },
            "timestamp": "2026-10-30T14:05:10Z",
            "velocity": {"x": -1.0, "y": 0, "z": 0}
          },
          {
            "location": {
              "frame": "fixed",
              "x": 43.0,
              "y": 20.0,
              "z": 0.0,
              "frame_id": "bldg-A-floor-1"
            },
            "timestamp": "2026-10-30T14:05:11Z"
          },
          {
            "location": {
              "frame": "fixed",
              "x": 42.0,
              "y": 20.1,
              "z": 0.0,
              "frame_id": "bldg-A-floor-1"
            },
            "timestamp": "2026-10-30T14:05:12Z"
          }
        ],
        "last_observed": "2026-10-30T14:05:12Z",
        "confidence": 0.9
      }
    ]
  }
}
```

**EXAMPLE 14** — Violation report (5.15) — drone observed inside the no-fly zone

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0014-7000-8000-000000000014",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c03",
  "data_category": "violation-report",
  "sensitivity": "restricted",
  "payload": {
    "violation_uuid": "0192f3f0-ffff-7fff-8fff-ffffffffff01",
    "zone_uuid": "0192f3a2-0000-7000-8000-00000000a001",
    "reported_machine": {
      "im_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c02",
      "beacon_id": "IMG-9DRN-41AA"
    },
    "violation_type": "no-fly-entry",
    "observation_period": {
      "start": "2026-10-30T14:02:05Z",
      "end": "2026-10-30T14:03:40Z"
    },
    "observed_trajectory": [
      {
        "location": {
          "frame": "geo",
          "lat": 42.5045,
          "lon": -71.1955,
          "alt": 35
        },
        "timestamp": "2026-10-30T14:02:05Z"
      },
      {
        "location": {
          "frame": "geo",
          "lat": 42.5046,
          "lon": -71.195,
          "alt": 36
        },
        "timestamp": "2026-10-30T14:03:40Z"
      }
    ],
    "evidence_reference": "https://broker.example/swm/evidence/0192f3f0-clip-01",
    "confidence": 0.86
  }
}
```

**EXAMPLE 15** — Relayed Message — fleet manager republishing a trust score with origin UUID

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0015-7000-8000-000000000015",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c04",
  "data_category": "trust-score",
  "origin_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c01",
  "payload": {
    "scores": [
      {
        "subject_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c06",
        "trust_score": 0.72,
        "computed_at": "2026-10-30T14:00:00Z",
        "basis_count": 418,
        "method": "position-agreement-24h"
      }
    ]
  }
}
```

**EXAMPLE 16** — Black list (9.4) — temporary first listing published by the Broker

```json
{
  "schema_version": "0001-wd1",
  "message_uuid": "0192f3b0-0016-7000-8000-000000000016",
  "timestamp": "2026-10-30T14:05:12.250Z",
  "sender_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c05",
  "data_category": "black-list",
  "payload": {
    "entries": [
      {
        "im_uuid": "0192f3a1-7c2e-7a10-9b3d-4e5f6a7b8c06",
        "reason": "Three demonstrably false obstacle reports in 24 h (pending threshold decision)",
        "evidence_references": ["0192f3b0-0003-7000-8000-000000000003"],
        "listing_start": "2026-10-30T14:00:00Z",
        "listing_expiry": "2026-10-31T14:00:00Z",
        "listing_count": 1,
        "status": "active"
      }
    ]
  }
}
```

NOTE: The schema also rejects Messages that omit a required envelope field, report a Confidence Level outside 0 to 1, carry a payload that does not match their data_category, or use an unregistered value without the “x-” prefix. These cases were tested alongside the samples above.

## Bibliography

[No informative references are included in this working draft. This clause is retained as a placeholder per ISO document structure and will be populated as background sources are identified.]IEC 62443 (all parts), Security for industrial automation and control systems

ISO/IEC 27001, Information security, cybersecurity and privacy protection — Information security management systems — Requirements

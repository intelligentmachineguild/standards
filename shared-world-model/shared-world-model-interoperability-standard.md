**IMG STD 0001:2026 (Working Draft 1)**

# Shared World Model for Intelligent Machines

*Intelligent Machine Guild*

## Contents

- [Foreword](#foreword)
- [Introduction](#introduction)
- [1 Scope](#1-scope)
  - [1.1 Out of scope](#11-out-of-scope)
- [2 Normative References](#2-normative-references)
- [3 Terms and Definitions](#3-terms-and-definitions)
- [4 Symbols and Abbreviated Terms](#4-symbols-and-abbreviated-terms)
- [5 Shared Environmental State (What Is Shared)](#5-shared-environmental-state-what-is-shared)
  - [5.1 General — message envelope](#51-general--message-envelope)
  - [5.2 Identity data](#52-identity-data)
  - [5.3 Intelligent Machine Odometry](#53-intelligent-machine-odometry)
  - [5.4 Physical objects](#54-physical-objects)
  - [5.5 Location and time of observation](#55-location-and-time-of-observation)
  - [5.6 Confidence and accuracy](#56-confidence-and-accuracy)
  - [5.7 Overhead data](#57-overhead-data)
  - [5.8 Object dynamics and occupant presence](#58-object-dynamics-and-occupant-presence)
  - [5.9 Traffic-related metadata](#59-traffic-related-metadata)
  - [5.10 Zones and Rules of the Road](#510-zones-and-rules-of-the-road)
  - [5.11 Infrastructure State](#511-infrastructure-state)
  - [5.12 Raw sensor data](#512-raw-sensor-data)
  - [5.13 Environmental conditions](#513-environmental-conditions)
- [6 Sharing Architecture (Who Shares and How)](#6-sharing-architecture-who-shares-and-how)
  - [6.1 Sharing entities](#61-sharing-entities)
  - [6.2 Location and reference frames](#62-location-and-reference-frames)
  - [6.3 Communication model](#63-communication-model)
- [7 Update Frequency and Timing](#7-update-frequency-and-timing)
  - [7.1 General](#71-general)
  - [7.2 Certainty-based triggering](#72-certainty-based-triggering)
  - [7.3 Frequency relative to message size](#73-frequency-relative-to-message-size)
  - [7.4 Zoning rules](#74-zoning-rules)
- [8 Transport and Sharing Mechanics](#8-transport-and-sharing-mechanics)
  - [8.1 Transport layer](#81-transport-layer)
  - [8.2 Real-time updates](#82-real-time-updates)
  - [8.3 Full-model query](#83-full-model-query)
  - [8.4 Data format](#84-data-format)
  - [8.5 MQTT Broker Registry](#85-mqtt-broker-registry)
- [9 Conflict Resolution and Data Quality](#9-conflict-resolution-and-data-quality)
  - [9.1 Conflicting observations](#91-conflicting-observations)
  - [9.2 De-duplication](#92-de-duplication)
  - [9.3 Trust Scoring](#93-trust-scoring)
  - [9.4 Black Listing](#94-black-listing)
- [Bibliography](#bibliography)

---

IMG STD 0001:2026 (Working Draft 1)

Shared World Model for Intelligent Machines

*Intelligent Machine Guild*

Status: Working Draft 1 — for internal Guild working group review. Not yet balloted or approved. Contents subject to change.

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

- a synchronization model defining when state updates are triggered, how frequently they occur, and what latency is acceptable.

This document aligns Shared World Models to the extent needed for interoperability. It does not prescribe a full Digital Twin implementation, and where a Digital Twin is already in use by a participant, this document aligns with it only to the extent needed for interoperability.

### 1.1 Out of scope

The following are outside the scope of this document:

- safety;

- how an Intelligent Machine represents or shares its planned actions with other Intelligent Machines (see the IMG Robot Intent Sharing working group);

- how tasks and capabilities are described (see the IMG Task & Environment Semantics working group);

- how Environmental State is communicated to human users (a human-robot interaction concern);

- the sensor fusion algorithms used by an individual Intelligent Machine;

- the fidelity of any underlying simulation or Digital Twin used by a participant.

NOTE — Cross-references to sibling IMG working group documents will be updated with formal document numbers once those documents reach working-draft status.

## 2 Normative References

The following documents are referred to in the text in such a way that some or all of their content constitutes requirements of this document. For dated references, only the edition cited applies. For undated references, the latest edition of the referenced document (including any amendments) applies.

- IETF RFC 8259, *The JavaScript Object Notation (JSON) Data Interchange Format*

- OASIS MQTT Version 5.0 (or the latest published OASIS MQTT standard edition in force at time of implementation)

- ISO 8601-1:2019, *Date and time — Representations for information interchange — Part 1: Basic rules*

- IETF RFC 9562, *Universally Unique IDentifiers (UUIDs)*

Note 1 to entry: JSON Lines (JSONL), referenced in 8.4, is a widely used community convention (see jsonlines.org) rather than a document published by a formal standards body; it is referenced here informatively and is not itself a normative reference.

## 3 Terms and Definitions

For the purposes of this document, the following terms and definitions apply.

3.1 Shared World Model - mutually consistent representation of Environmental State maintained collectively by two or more Intelligent Machines, sufficient to support interoperability

3.2 Intelligent Machine - mobile or fixed robotic system capable of autonomous or semi-autonomous sensing, decision-making, or physical action, that produces or consumes Shared World Model data

> Note 1 to entry: A fixed installation such as a camera, gate, or traffic signal is included as an Intelligent Machine for the purposes of this document when it participates in the Shared World Model; see also Infrastructure.

3.3 Occupancy - state describing whether a given location in the environment is physically occupied by an object

3.4 Infrastructure - object in fixed location, such as a stationary sensor, gate, or traffic control device that might or might not be an Intelligent Machine

3.5 Fleet - group of Intelligent Machines under common operation or management that participates in the Shared World Model as a single Intelligent Machine or as a coordinated group of Intelligent Machines

> NOTE to 3.5 - A swarm not defined separately can act as a Fleet made up of Intelligent Machines capable of swapping in and out of a Fleet and reentering a world as individual Intelligent Machines.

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

3.16 Black List - list of Intelligent Machines whose Observations are excluded or down-weighted based on a history of confirmed false or unreliable Observations

3.17 Message - discrete unit of Shared World Model data transmitted by an Intelligent Machine at a single point in time

3.18 Message Envelope - set of fields common to every Message exchanged under this document, comprising at minimum a Message identifier, a timestamp, and an identifier of the sending Intelligent Machine

## 4 Symbols and Abbreviated Terms

For the purposes of this document, the following abbreviated terms apply.

| \#  | Abbreviation | Full term                             |
|-----|--------------|---------------------------------------|
| 4.1 | GPS          | Global Positioning System             |
| 4.2 | JSON         | JavaScript Object Notation            |
| 4.3 | JSONL        | JSON Lines                            |
| 4.4 | MCP          | Model Context Protocol                |
| 4.5 | MQTT         | Message Queuing Telemetry Transport   |
| 4.6 | P2P          | peer-to-peer                          |
| 4.7 | SLAM         | Simultaneous Localization and Mapping |
| 4.8 | UUID         | Universally Unique Identifier         |

## 5 Shared Environmental State (What Is Shared)

### 5.1 General — Message Envelope

Every Message exchanged under this document shall include the following Message Envelope fields, in addition to the content fields specified for its data category in 5.2 through 5.13:

| **Field** | **Description** | **Data Type** |
|----|----|----|
| Message UUID | UUID uniquely identifying this individual Message instance | String format in accordance with IETF RFC 9562 |
| timestamp | date and time at which the Message was generated by the sending Intelligent Machine | String format in accordance with ISO 8601-1:2019 |
| sender UUID | UUID of the Intelligent Machine that generated the Message; shall match the Intelligent Machine UUID declared under 5.2 | String format in accordance with IETF RFC 9562 |
| data category | identifier of which of 5.2 through 5.13 the Message content represents:<br>[Add list of possible values] | String |

Note 1 to entry: The Message timestamp (Message generation time) is distinct from the Observation timestamp required in 5.5, which records when the reported Environmental State was observed; a Message may be generated later than the Observation it carries.

Note 2 to entry: The Message UUID (identifying the Message instance) is distinct from the sender UUID (identifying the Intelligent Machine) and from any UUID assigned to a physical object under 5.4 or 5.8.

### 5.2 Identity Data

Each Intelligent Machine shall provide the following identity data to other Intelligent Machines participating in the Shared World Model: Intelligent Machine UUID, capabilities, location, and model/type. Intelligent Machines should additionally provide serial number and sensor suite, where available.

| **Field** | **Description** | **Data Type** |
|----|----|----|
| Intelligent Machine UUID | UUID uniquely identifying this Intelligent Machine | String format in accordance with IETF RFC 9562 |
| capabilities | Intelligent Machine capabilities as defined in Section 5.2.1 | Object |
| Manufacturer | Manufacturer of the Intelligent Machine | String |
| model / type | Intelligent Machine's model or type designation | String |
| serial number | manufacturer serial number | String |
| Software version | Current version of software running on Intelligent Machines | Array of objects |
| Physical representation | Polygons representing the physical presence of the Intelligent Machine | Object (i.e. mesh) |

#### 5.2.1 Capabilities

Each Intelligent Machine shall provide the following information describing the capabilities of the environment in which it operates:

| **Field** | **Description** | **Data Type** |
|----|----|----|
| Produces | Information that the Intelligent Machine is able to produce and share to others in the Shared World Model | Array of Strings |
| Consumes | Information that the Intelligent Machine is able to receive / consume from others in the Shared World Model | Array of Strings |
| sensor suite | sensors equipped on the Intelligent Machine | Array of Strings |

### 5.3 Intelligent Machine Odometry

For each physical Intelligent Machine present in the environment, the Intelligent Machine shall provide the following information:

| **Field** | **Description** | **Data Type** |
|----|----|----|
| location | current location of the Intelligent Machine, expressed per the reference model in 6.2 | Object |
| Orientation | Angular position of an object in relation to the reference model in 6.2 | Object |
| Linear velocity | Rate that an Intelligent Machine changes its position along a straight line | Object |
| Angular velocity | Rate that an Intelligent Machine rotates or spins around an axis over time | Object |

### 5.4 Physical Objects

For each physical object present in the environment, an Intelligent Machine shall provide the object type/class and geometry/extent, and should provide an object UUID, where available.

| **Field** | **Description** | **Data Type** |
|----|----|----|
| object UUID | UUID for the object, where available; see 5.8 | String format in accordance with IETF RFC 9562 |
| object type / class | classification of the physical object, where known | String |
| geometry / extent | bounding shape or extent of the object | Object (i.e. mesh) |

EXAMPLE — Initial object type / class values (non-exhaustive; additional values may be defined by implementers):

| Value | Description |
|----|----|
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
|----|----|----|
| position | GPS coordinates, for environments in motion, relative x, y, z position, of the closest point observed | Shall |
| Direction of travel | Observed direction of travel, if any | Should |
| Picture of the Object | Picture of the observed object | Should |
| Observation timestamp | date and time at which the object was observed; distinct from the Message Envelope timestamp | Shall |

### 5.6 Confidence and Accuracy

Intelligent Machines should provide a Confidence Level or accuracy score for each Observation they report.

| **Field** | **Description** | **Data Type** |
|----|----|----|
| Confidence Level | Confidence Level or accuracy score for the Observation on a scale of 0 (not sure at all) to 1 (100% confident) | Float |

### 5.7 Overhead Data

Intelligent Machines should provide information related to overhead features of the environment, such as ceilings and overhangs.

| **Field** | **Description** | **Data Type** |
|----|----|----|
| overhead geometry / clearance | height or geometry of overhead features such as ceilings or overhangs | x, y, z GPS coordinates |

### 5.8 Object Dynamics and Occupant Presence

Intelligent Machines should indicate, for each reported physical object:

| **Field** | **Description** | **Data Types** |
|----|----|----|
| dynamic / stationary flag | whether the object is a structure or otherwise stationary, or is dynamic | boolean |
| object identification | object identification, where available | object |
| object UUID | UUID for the object, where available | String in the ISO format |
| people-present flag | whether people are present in the vicinity of the object | boolean |

EXAMPLE — Initial dynamic / stationary flag values: stationary, dynamic, unknown.

### 5.9 Traffic-related metadata

Intelligent Machines should provide traffic-related metadata, including rules of the road such as stop signs, traffic lights, intersections, and expected travel patterns.

| **Field** | **Description** |
|----|----|
| traffic control type | e.g., stop sign, traffic light, intersection |
| travel pattern | expected direction(s) of travel |
| Altitude at which traffic patterns apply | i.e. ground level traffic rules versus airborne traffic rules vs surface water vs underwater rules |

EXAMPLE — Initial traffic control type values (non-exhaustive; distinct from the zone type values in 5.10, which describe a behavioral rule rather than a physical control device):

| **Value**         | **Description**                                   |
|-------------------|---------------------------------------------------|
| stop-sign         | posted or virtual stop sign                       |
| yield-sign        | posted or virtual yield sign                      |
| traffic-light     | signal-controlled intersection                    |
| roundabout        | traffic circle or roundabout                      |
| crosswalk         | marked pedestrian crossing                        |
| speed-bump        | speed bump or hump                                |
| railroad-crossing | at-grade railroad or rail-guided-vehicle crossing |

### 5.10 Zones and Rules of the Road

Intelligent Machines should describe applicable rules of the road, including no-go zones and do-not-fly areas.

| **Field**     | **Description**                                          |
|---------------|----------------------------------------------------------|
| zone geometry | boundary of the zone (e.g., no-go zone, do-not-fly area) |
| zone type     | classification of the zone or rule                       |

EXAMPLE — Initial zone type values (non-exhaustive; additional values may be defined by implementers, and should be coordinated with the working group to avoid semantic collisions):

| **Value** | **Description** |
|----|----|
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

### 5.11 Infrastructure State

Intelligent Machines should provide Infrastructure state data, such as whether a door is open or closed, a bridge is up or down, or a parking lot is full or empty.

| **Field** | **Description** |
|----|----|
| Infrastructure element UUID | UUID for the Infrastructure element, where available |
| state | current state (e.g., open/closed, up/down, full/empty) |

EXAMPLE — Initial Infrastructure element type and corresponding state values (non-exhaustive). Permitted state values depend on the Infrastructure element type being reported:

| **Element Type** | **Example State Values**                          |
|------------------|---------------------------------------------------|
| door             | open, closed, ajar                                |
| gate             | open, closed, in-transition                       |
| bridge           | up, down, in-transition                           |
| parking-area     | full, available, partial (with reported capacity) |
| traffic-signal   | red, yellow, green, flashing, out-of-service      |
| charging-station | available, occupied, out-of-service               |

### 5.12 Raw Sensor Data

Intelligent Machines may share raw sensor data, including:

a) SLAM keyframes; b) camera images.

Where an Intelligent Machine shares a sensor data payload under this subclause, it shall include a capture timestamp and capture location for that payload.

| **Field** | **Description** |
|----|----|
| sensor data payload | SLAM keyframe or camera image data |
| capture timestamp | date and time the raw sensor data was captured; mandatory whenever a sensor data payload is provided |
| capture location | geo-stamp of where the raw sensor data was captured; mandatory whenever a sensor data payload is provided |

EXAMPLE — Initial sensor data payload type values (non-exhaustive):

| **Value**          | **Description**        |
|--------------------|------------------------|
| slam-keyframe      | SLAM keyframe          |
| camera-image-rgb   | RGB camera image       |
| camera-image-depth | depth camera image     |
| lidar-point-cloud  | LiDAR point cloud      |
| thermal-image      | thermal/infrared image |

### 5.13 Environmental Conditions

Intelligent Machines may share environmental condition data, such as temperature, humidity, and air quality.

| **Field**      | **Description**                          |
|----------------|------------------------------------------|
| condition type | e.g., temperature, humidity, air quality |
| value          | measured value and unit                  |

EXAMPLE — Initial condition type values (non-exhaustive):

| **Value**          | **Description**                                      |
|--------------------|------------------------------------------------------|
| temperature        | ambient temperature                                  |
| humidity           | relative humidity                                    |
| air-quality-index  | composite air quality index                          |
| particulate-matter | particulate matter concentration (e.g., PM2.5, PM10) |
| noise-level        | ambient sound level                                  |
| wind-speed         | ambient wind speed                                   |
| illumination-level | ambient light level                                  |
| surface condition  | dry, wet, flooded, ice, snow, blocked                |

## 6 Sharing Architecture (Who Shares and How)

### 6.1 Sharing Entities

Shared World Model data shall be attributable to one of the following categories of Intelligent Machine:

a) Fleet; b) individual Intelligent Machine; c) Infrastructure.

### 6.2 Location and Reference Frames

An Intelligent Machine shall declare which reference model applies to each location it reports, selected from the following in descending order of preference. If GPS coordinates are available, the GPS coordinates shall be provided:

a) geo/global — location expressed relative to an external geodetic datum or other global reference frame, with the datum identified. b) fixed/absolute — location expressed relative to a fixed reference point within the operating environment; c) relative — location expressed relative to another Intelligent Machine or a local reference point, with the reference point identified. A relative reference point should only be used in environments which are (or potentially will be) in motion, i.e. a cargo ship;

### 6.3 Communication Model

Intelligent Machines shall exchange Shared World Model data using a publish/subscribe model (e.g. MQTT), in which an Intelligent Machine publishes updates to one or more channels and subscribes to the channels relevant to its operation

Intelligent Machines shall structure how they describe and exchange Shared World Model data using the JSON Schema found in appendix A

## 7 Update Frequency and Timing

### 7.1 General

Upon start up, an Intelligent Machine should report its entire World Model. Additional updates should be provided upon changes to the World Model. Update frequency should be determined by the certainty and operational significance of the Environmental State changes reported, rather than by a fixed interval alone.

### 7.2 Certainty-Based Triggering

An Intelligent Machine shall publish an update when its Confidence Level in a previously reported Environmental State changes significantly as defined by the receiving channel. To the extent that Infrastructure has changed position, the entire model shall be examined for accuracy.

### 7.3 Frequency Relative to Message Size

Update frequency should be adjusted based on the size of the Message required to represent the Environmental State, such that, other factors being equal, larger Messages are published less frequently than smaller ones.

### 7.4 Zoning Rules

Intelligent Machines should increase update frequency in zones of higher operational significance, such as intersections or congested areas, relative to lower-significance zones.

## 8 Transport and Sharing Mechanics

### 8.1 Transport Layer

Intelligent Machines shall use MQTT as the transport layer for publish/subscribe exchange of Shared World Model data, organized as a broker/topic model in which each channel referenced in 6.3 corresponds to an MQTT topic.

Note 1 to entry: This document does not preclude an Intelligent Machine from additionally supporting peer-to-peer (P2P) exchange for point-to-point use cases (e.g., direct full-model query per 8.3); MQTT is mandated for the publish/subscribe channel model specifically.

### 8.2 Real-Time Updates

Transient Environmental State data shall be published as real-time updates as it becomes available, subject to the frequency provisions of Clause 7.

### 8.3 Full-Model Query

In addition to real-time updates, an Intelligent Machine shall support a query mechanism through which another Intelligent Machine may request the full current Shared World Model, or a defined subset of it, rather than relying solely on incremental updates. This query mechanism may use MQTT request/response topics, a direct peer-to-peer (P2P) connection, or both.

### 8.4 Data Format

Intelligent Machines shall encode Shared World Model Messages using JSON, conforming to RFC 8259.

Intelligent Machines should use JSON Lines (JSONL)— one JSON object per line — for streamed or logged sequences of Shared World Model Messages, such as a sequence of Observations or SLAM keyframes.

### 8.5 MQTT Broker Registry

MQTT Brokers shall be centrally registered with the locations they cover in the IMG central repository. This central repository provides the name of the MQTT Broker, the geographic area that it covers, provides the method of subscribing to the relevant channels for that geographic area. Intelligent Machines shall subscribe to the relevant geographic MQTT Broker channels and publish and receive updates.

## 9 Conflict Resolution and Data Quality

### 9.1 Conflicting Observations

When two or more Intelligent Machines report conflicting Observations of the same Environmental State, the conflict shall be resolved, unless otherwise agreed between the participating Intelligent Machines, using the following factors in order of precedence:

a) the recency of each Observation; b) the Confidence Level associated with each Observation; c) the Trust Score of the reporting Intelligent Machine; d) where the reported states are position data, the Covariance associated with each reported position.

Note 1 to entry: Recency is the most important, but not the only factor to consider. The confidence level or trust score of an Intelligent Machine may be low enough to discount its observations.

Note 2 to entry: Additional factors, such as the software or AgenticOS version of the reporting Intelligent Machine, may be used as tie-breaking criteria; this document does not mandate a specific precedence for such factors beyond a) through d).

### 9.2 De-Duplication

Intelligent Machines should perform De-Duplication on incoming Observations to avoid representing the same physical object or Environmental State redundantly. When multiple Intelligent Machines independently report the same Observation, the Shared World Model should treat this as increased confidence in the Observation rather than as a proliferation of separate, redundant records.

### 9.3 Trust Scoring

Intelligent Machines should maintain a Trust Score for other Intelligent Machines, based on the historical accuracy of their reported Observations compared to first-hand Observations of the same location. Intelligent Machines should publish the trust score of other Intelligent Machines.

### 9.4 Black Listing

An Intelligent Machine whose Observations are repeatedly confirmed to be false or unreliable should be published to a Black List, and its subsequent Observations should be down-weighted or excluded accordingly.

## Bibliography

\[No informative references are included in this working draft. This clause is retained as a placeholder per ISO document structure and will be populated as background sources are identified.\]

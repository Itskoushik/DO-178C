<div align="center">

# DO-178C

### Software Considerations in Airborne Systems and Equipment Certification

**A technical reference and documentation-template library for airborne software assurance**

<p>
  <a href="#do-178c-overview"><img alt="DO-178C overview" src="https://img.shields.io/badge/01-DO--178C%20OVERVIEW-163A5F?style=for-the-badge"></a>
  <a href="#documentation-library"><img alt="Documentation library" src="https://img.shields.io/badge/02-DOCUMENTATION%20LIBRARY-287A65?style=for-the-badge"></a>
</p>

[Purpose](#purpose) · [DAL / Software Levels](#design-assurance-levels-software-levels) · [Life-Cycle Processes](#software-life-cycle-processes) · [Templates](#documentation-library) · [References](#authoritative-references)

</div>

---

## Purpose

This repository is a structured learning and engineering reference for **RTCA DO-178C**, *Software Considerations in Airborne Systems and Equipment Certification*. It brings together concise technical explanations and reusable starting-point templates for software planning, development, verification, configuration management, quality assurance, and certification-related life-cycle data.

The repository is organized into two main sections:

| Section | What it contains |
|---|---|
| **[DO-178C Overview](#do-178c-overview)** | Purpose and scope, software levels, life-cycle processes, verification concepts, and related guidance. |
| **[Documentation Library](#documentation-library)** | Reusable document templates, checklists, example records, and guidance for adapting them to a project. |

> **Scope note:** DO-178C addresses software intended for airborne systems and equipment. A ground-based test system, maintenance tool, or manufacturing test application is not automatically airborne software under DO-178C. Whether DO-178C objectives or DO-330 tool-qualification considerations apply depends on the system context, intended use, certification basis, and the credit claimed for the tool. See [Tool considerations](#tool-qualification-and-do-330).

---

# 01 · DO-178C Overview

<a id="do-178c-overview"></a>

## What is DO-178C?

**DO-178C** is the RTCA document titled *Software Considerations in Airborne Systems and Equipment Certification*. It provides software life-cycle objectives, activities, and guidance used to demonstrate that software in airborne systems and equipment performs its intended function with an appropriate level of confidence in safety.

RTCA published DO-178C on **December 13, 2011**. The FAA identifies **AC 20-115D** as an active advisory circular recognizing DO-178C and the associated software supplements as an acceptable means—but not the only means—of showing compliance with applicable airworthiness regulations for airborne software. An advisory circular is guidance; it is not itself a regulation.

### What the guidance addresses

- Planning the software life cycle and the means of compliance.
- Developing and controlling high-level and low-level software requirements.
- Designing, implementing, and integrating software.
- Verifying requirements, design, source code, and executable software.
- Managing software configuration and life-cycle data.
- Assuring that planned processes are followed and recorded.
- Preparing evidence to support certification activities.

## Design Assurance Levels (Software Levels)

DO-178C uses the concept of a **software level**. It is commonly discussed alongside the term **Design Assurance Level (DAL)**. The level reflects the severity of the aircraft failure condition that could result from anomalous software behaviour. The system safety assessment process determines the appropriate level; a software team should not select a level solely by preference.

| Level | Failure-condition classification | Relative assurance rigor |
|:---:|---|---|
| **A** | Catastrophic | Highest |
| **B** | Hazardous / Severe-Major | Very high |
| **C** | Major | High |
| **D** | Minor | Lower |
| **E** | No effect on aircraft operational capability or pilot workload | No DO-178C objectives apply to Level E software |

As the software level becomes more critical, the applicable objectives, independence expectations, and required evidence increase. The project must use the applicable DO-178C objective tables and its approved certification approach to determine the exact activities and data required.

### Structural coverage objectives by software level

Structural coverage analysis evaluates whether the software structure has been exercised by requirements-based tests. The commonly cited coverage objectives are:

| Software level | Structural coverage objective |
|:---:|---|
| **A** | Modified Condition/Decision Coverage (MC/DC) |
| **B** | Decision coverage |
| **C** | Statement coverage |
| **D** | No structural coverage objective specified by DO-178C |
| **E** | No DO-178C objectives apply |

Coverage results do not replace requirements-based testing. Any uncovered structure must be assessed and dispositioned in accordance with the applicable objectives and project plans. Additional analysis may be needed where the object code is not fully represented by the source code.

## Software Life-Cycle Processes

DO-178C addresses software planning and development together with integral processes that provide assurance and control throughout the life cycle.

| Process area | Main purpose | Typical activities / outputs |
|---|---|---|
| **Planning** | Define the life-cycle approach, standards, methods, and data to be produced. | PSAC and software life-cycle plans; development and verification standards. |
| **Software development** | Develop software from allocated system requirements. | High-level requirements, software architecture, low-level requirements, source code, integration. |
| **Software verification** | Provide evidence that the software life-cycle outputs satisfy their requirements and applicable objectives. | Reviews, analyses, requirements-based tests, test results, coverage analysis where applicable. |
| **Software configuration management** | Identify, control, track, and preserve software and life-cycle data. | Configuration identification, baselines, change control, problem reporting, configuration status records. |
| **Software quality assurance** | Provide assurance that the approved processes and plans are followed. | Process audits, compliance records, reviews, non-compliance tracking. |
| **Certification liaison** | Coordinate certification-related communication and evidence. | Certification data coordination and responses to authority or applicant review findings. |

### Software development and verification flow

```text
System and Safety Processes
            |
            v
  Software Planning (PSAC and plans)
            |
            v
   High-Level Requirements
            |
            v
   Software Architecture /
   Low-Level Requirements
            |
            v
       Source Code
            |
            v
       Integration
            |
            v
 Requirements-Based Verification
     Reviews / Analyses / Tests
            |
            v
 Verification Results and Evidence
            |
            v
 Configuration, Quality Assurance,
 and Certification Data
```

The diagram is a simplified orientation aid. Actual project life cycles can be iterative, and the approved plans define the project's transitions, activities, and data.

## Core Planning Documents

The following plans are commonly used to define how the project will satisfy applicable software life-cycle objectives:

| Acronym | Document name | Main purpose |
|---|---|---|
| **PSAC** | Plan for Software Aspects of Certification | Describes the software, proposed software level, life-cycle approach, applicable guidance, and means of showing compliance. |
| **SDP** | Software Development Plan | Defines the software development life-cycle activities, methods, and standards. |
| **SVP** | Software Verification Plan | Defines verification methods, activities, responsibilities, and environments. |
| **SCMP** | Software Configuration Management Plan | Defines configuration identification, baselines, change control, problem reporting, and records. |
| **SQAP** | Software Quality Assurance Plan | Defines how software quality assurance activities and records will be performed. |

The plans are related and should be consistent with each other. Their content and the required supporting standards and data depend on the software level, project context, and agreed certification approach.

## Verification: key concepts

Verification is broader than executing tests. Depending on the applicable objectives, it can include:

- **Reviews:** examination of requirements, design, source code, and life-cycle data.
- **Analyses:** evaluation of properties such as correctness, consistency, compliance, and coverage.
- **Requirements-based testing:** demonstrating required behaviour using defined inputs, expected results, and pass/fail criteria.
- **Integration testing:** verifying software components and their interfaces in the integrated environment.
- **Structural coverage analysis:** evaluating statement, decision, or MC/DC coverage as applicable.
- **Data and control coupling analysis:** examining interactions between software components where required.

Test cases and procedures should be traceable to the requirements they verify. Results should identify the software version, configuration, test environment, actual outcomes, anomalies, and supporting evidence.

## Stages of Involvement (SOI)

Four **Stages of Involvement** are commonly used as review milestones when assessing a DO-178C project:

| Stage | Common name | Typical review focus |
|---|---|---|
| **SOI #1** | Planning | Plans, standards, and proposed means of compliance. |
| **SOI #2** | Development | Requirements, design, implementation, and development evidence. |
| **SOI #3** | Verification | Verification cases, procedures, results, analyses, and coverage evidence. |
| **SOI #4** | Final / Certification | Completion of life-cycle data, open problem reports, and final compliance evidence. |

The timing, scope, and conduct of reviews depend on the certification authority, project, and applicable guidance. The table is an orientation summary, not a replacement for the authority's procedures or project agreements.

## Tool qualification and DO-330

**DO-330 – Software Tool Qualification Considerations** provides guidance for qualifying software tools when qualification is required by the project's tool-use assessment. Tool qualification is not automatic for every tool used on a project. The assessment depends on how the tool is used, whether its output is independently verified, and whether an error could introduce or fail to detect an error in the airborne software or its verification evidence.

For a ground-based test system or automated verification tool, do not assume that DO-178C or DO-330 applies—or that it does not apply—based only on the fact that the tool operates on the ground. Document the intended use, the verification credit claimed, the consequence of tool error, and the project's agreed tool assessment.

## Related RTCA documents

| Document | Subject | Relationship |
|---|---|---|
| **DO-330** | Software Tool Qualification Considerations | Guidance for software tool qualification, when applicable. |
| **DO-331** | Model-Based Development and Verification Supplement | Supplements DO-178C when applicable model-based techniques are used. |
| **DO-332** | Object-Oriented Technology and Related Techniques Supplement | Supplements DO-178C for applicable object-oriented technologies and techniques. |
| **DO-333** | Formal Methods Supplement | Supplements DO-178C when applicable formal methods are used. |
| **DO-248C** | Supporting Information for DO-178C and DO-278A | Supporting information, FAQs, and rationale. |
| **DO-254** | Design Assurance Guidance for Airborne Electronic Hardware | Addresses airborne electronic hardware assurance; it is not a software supplement to DO-178C. |
| **DO-160** | Environmental Conditions and Test Procedures for Airborne Equipment | Addresses environmental qualification testing of airborne equipment; it is not a software life-cycle standard. |

---

# 02 · Documentation Library

<a id="documentation-library"></a>

This library is intended to provide **editable starting-point templates** and practical reference material for preparing and maintaining software life-cycle data. Templates will be added progressively and linked from the tables below.

> **Important:** DO-178C defines objectives and life-cycle data expectations; it does not prescribe one universal Word or Excel layout for every project. A document listed here may be a project-specific supporting artifact, a combined data item, or a convenient working form. Confirm applicability and content against the official standard, approved plans, contracts, and certification approach before using it on a project.

**Template status:** `Planned` = not yet added · `Available` = a document file is present and linked below · `Project-specific` = include or tailor when required by the project.

## Planning

| Document | Purpose | Status |
|---|---|:---:|
| Plan for Software Aspects of Certification (PSAC) | Defines the overall software certification approach and proposed means of compliance. | [Available](DO-178C-Documentation-Library/01_Planning/PSAC/PSAC.docx) |
| Software Development Plan (SDP) | Defines development activities, methods, and standards. | [Available](DO-178C-Documentation-Library/01_Planning/SDP/SDP.docx) |
| Software Verification Plan (SVP) | Defines verification activities, methods, responsibilities, and environments. | [Available](DO-178C-Documentation-Library/01_Planning/SVP/SVP.docx) |
| Software Configuration Management Plan (SCMP) | Defines configuration control and records. | [Available](DO-178C-Documentation-Library/01_Planning/SCMP/SCMP.docx) |
| Software Quality Assurance Plan (SQAP) | Defines software quality assurance activities and records. | [Available](DO-178C-Documentation-Library/01_Planning/SQAP/SQAP.docx) |

## Development

| Document / artifact | Purpose | Status |
|---|---|:---:|
| Software Requirements Data | Captures high-level and low-level software requirements and applicable derived requirements. | [Available](DO-178C-Documentation-Library/02_Development/Software_Requirements/SRD.docx) |
| Software Design Description | Describes software architecture and detailed design information. | [Available](DO-178C-Documentation-Library/02_Development/Software_Design/SDD.docx) |
| Software Coding Standard | Defines language usage, coding rules, restrictions, and complexity guidance. | [Available](DO-178C-Documentation-Library/02_Development/Coding_Standards/SCS.docx) |
| Requirements Review Checklist | Supports review of requirements for correctness, completeness, consistency, and verifiability. | Planned |
| Design Review Checklist | Supports review of architecture and detailed design. | Planned |
| Source Code Review Checklist | Supports review against requirements and coding standards. | Planned |

## Verification

| Document / artifact | Purpose | Status |
|---|---|:---:|
| Verification Case Specification | Defines verification cases, inputs, expected results, and requirement links. | Planned |
| Verification Procedure | Defines repeatable step-by-step execution instructions. | Planned |
| Verification Results | Records actual results, pass/fail status, configuration, anomalies, and evidence. | Planned |
| Requirements Traceability Matrix (RTM) | Tracks traceability between requirements and verification cases/results. | Planned |
| Structural Coverage Analysis Report | Records applicable structural coverage analysis and disposition of uncovered code. | Planned |
| Data / Control Coupling Analysis | Records applicable coupling analysis and verification evidence. | Planned |
| Verification Review Checklist | Supports review of verification cases, procedures, results, and reports. | Planned |

## Configuration management

| Document / artifact | Purpose | Status |
|---|---|:---:|
| Software Configuration Index (SCI) | Identifies the software product and the applicable configuration items and versions. | Planned |
| Change Request | Records a proposed change, its rationale, impact, review, and approval. | Planned |
| Problem Report | Records a problem, affected configuration item, investigation, correction, and closure. | Planned |
| Configuration Status Record | Tracks versions, baselines, changes, and implementation status. | Planned |
| Software Release Record | Records the contents and identification of a released software baseline. | Project-specific |

## Quality assurance

| Document / artifact | Purpose | Status |
|---|---|:---:|
| SQA Audit Checklist | Supports checks of compliance with approved plans and standards. | Planned |
| SQA Audit / Review Report | Records audit scope, findings, evidence, and corrective-action status. | Planned |
| Process Compliance Record | Records monitoring of software life-cycle process compliance. | Planned |
| Non-compliance / Corrective Action Record | Tracks process deviations and their resolution. | Planned |

## Certification data

| Document / artifact | Purpose | Status |
|---|---|:---:|
| Software Accomplishment Summary (SAS) | Summarizes the software product, life-cycle activities, and compliance status at completion. | Planned |
| Software Life-Cycle Data Index | Provides a project-specific index of required and submitted life-cycle data. | Project-specific |

## Template design conventions

Where applicable, templates in this repository will include:

- Document title, identifier, revision, date, and status.
- Revision history and change description.
- Author, reviewer, and approval fields.
- Purpose, scope, references, definitions, and abbreviations.
- Applicable software level and objective references, where known.
- Clear instructions for completion and project-specific tailoring.
- Record of evidence, findings, deviations, and approval, where relevant.

A blank template is not evidence that an objective has been satisfied. The project must complete, review, approve, control, and retain the applicable data in accordance with its approved plans.

---

## Repository structure

The following is the intended organization. Directories and files will become active as templates and reference pages are added.

```text
DO-178C/
├── README.md
├── do178c/
│   ├── overview.md
│   ├── software-levels.md
│   ├── life-cycle-processes.md
│   ├── verification.md
│   └── related-guidance.md
├── documentation/
│   ├── planning/
│   ├── development/
│   ├── verification/
│   ├── configuration-management/
│   ├── quality-assurance/
│   └── certification/
├── examples/
│   └── README.md
└── references/
    └── README.md
```

---

## Authoritative references

Use the official publications and applicable authority guidance as the controlling sources. Public summaries and this repository are learning aids; they do not replace the licensed standard or project-specific certification material.

1. **RTCA – DO-178C and software standards**: [RTCA DO-178() standards page](https://www.rtca.org/do-178/). Provides the official publication context and links to DO-178C, DO-330, DO-331, DO-332, DO-333, and DO-248C.
2. **FAA – AC 20-115D**: [Airborne Software Development Assurance Using EUROCAE ED-12( ) and RTCA DO-178( )](https://www.faa.gov/airports/resources/advisory_circulars/index.cfm/go/document.information/documentNumber/20-115D). The FAA page identifies AC 20-115D as active and describes it as an acceptable, but not exclusive, means of showing compliance with applicable airworthiness regulations for airborne software.
3. **FAA – Software and Airborne Electronic Hardware**: [FAA software regulations and guidance](https://www.faa.gov/aircraft/air_cert/design_approvals/air_software/software_regs). Lists relevant FAA advisory circulars and orders.

**Reference check:** The FAA AC 20-115D page and RTCA DO-178() page were checked on **10 December 2026**. Always re-check the authority's current guidance and the project's certification basis before relying on a reference.

---

## Disclaimer

This repository is developed for educational, learning, and engineering reference purposes. It provides technical information, explanations, and documentation resources for registered organizations and authorized users who have access to the repository.

The materials are intended to support knowledge sharing, technical understanding, and documentation practices. Their use should be limited to the intended purposes and access permissions of the repository.

---

<div align="center">

**DO-178C · SOFTWARE ASSURANCE · VERIFICATION · DOCUMENTATION**

*An organized reference for learning and engineering use.*

</div>

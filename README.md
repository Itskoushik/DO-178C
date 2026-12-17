<div align="center">

---

## Purpose

This repository is a structured learning and engineering reference for **RTCA DO-178C**, *Software Considerations in Airborne Systems and Equipment Certification*. It brings together concise technical explanations and reusable starting-point templates for software planning, development, verification, configuration management, quality assurance, and certification-related life-cycle data.

The repository is organized into two main sections:

| Section                                                  | What it contains                                                                                                                                                                                              |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[DO-178C Overview](#do-178c-overview)**           | Purpose and scope, software levels, life-cycle processes, verification concepts, and related guidance.                                                                                                        |
| **[Documentation Library](#documentation-library)** | Available editable templates for system requirements, planning, development, verification, and certification; supporting checklist, example, and reference folders are identified as placeholders when empty. |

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

|    Level    | Failure-condition classification                               | Relative assurance rigor                        |
| :---------: | -------------------------------------------------------------- | ----------------------------------------------- |
| **A** | Catastrophic                                                   | Highest                                         |
| **B** | Hazardous / Severe-Major                                       | Very high                                       |
| **C** | Major                                                          | High                                            |
| **D** | Minor                                                          | Lower                                           |
| **E** | No effect on aircraft operational capability or pilot workload | No DO-178C objectives apply to Level E software |

As the software level becomes more critical, the applicable objectives, independence expectations, and required evidence increase. The project must use the applicable DO-178C objective tables and its approved certification approach to determine the exact activities and data required.

### Structural coverage objectives by software level

Structural coverage analysis evaluates whether the software structure has been exercised by requirements-based tests. The commonly cited coverage objectives are:

| Software level | Structural coverage objective                         |
| :------------: | ----------------------------------------------------- |
|  **A**  | Modified Condition/Decision Coverage (MC/DC)          |
|  **B**  | Decision coverage                                     |
|  **C**  | Statement coverage                                    |
|  **D**  | No structural coverage objective specified by DO-178C |
|  **E**  | No DO-178C objectives apply                           |

Coverage results do not replace requirements-based testing. Any uncovered structure must be assessed and dispositioned in accordance with the applicable objectives and project plans. Additional analysis may be needed where the object code is not fully represented by the source code.

## Software Life-Cycle Processes

DO-178C addresses software planning and development together with integral processes that provide assurance and control throughout the life cycle.

| Process area                                | Main purpose                                                                                                | Typical activities / outputs                                                                              |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Planning**                          | Define the life-cycle approach, standards, methods, and data to be produced.                                | PSAC and software life-cycle plans; development and verification standards.                               |
| **Software development**              | Develop software from allocated system requirements.                                                        | High-level requirements, software architecture, low-level requirements, source code, integration.         |
| **Software verification**             | Provide evidence that the software life-cycle outputs satisfy their requirements and applicable objectives. | Reviews, analyses, requirements-based tests, test results, coverage analysis where applicable.            |
| **Software configuration management** | Identify, control, track, and preserve software and life-cycle data.                                        | Configuration identification, baselines, change control, problem reporting, configuration status records. |
| **Software quality assurance**        | Provide assurance that the approved processes and plans are followed.                                       | Process audits, compliance records, reviews, non-compliance tracking.                                     |
| **Certification liaison**             | Coordinate certification-related communication and evidence.                                                | Certification data coordination and responses to authority or applicant review findings.                  |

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

| Acronym        | Document name                              | Main purpose                                                                                                                |
| -------------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **PSAC** | Plan for Software Aspects of Certification | Describes the software, proposed software level, life-cycle approach, applicable guidance, and means of showing compliance. |
| **SDP**  | Software Development Plan                  | Defines the software development life-cycle activities, methods, and standards.                                             |
| **SVP**  | Software Verification Plan                 | Defines verification methods, activities, responsibilities, and environments.                                               |
| **SCMP** | Software Configuration Management Plan     | Defines configuration identification, baselines, change control, problem reporting, and records.                            |
| **SQAP** | Software Quality Assurance Plan            | Defines how software quality assurance activities and records will be performed.                                            |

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

| Stage            | Common name           | Typical review focus                                                                |
| ---------------- | --------------------- | ----------------------------------------------------------------------------------- |
| **SOI #1** | Planning              | Plans, standards, and proposed means of compliance.                                 |
| **SOI #2** | Development           | Requirements, design, implementation, and development evidence.                     |
| **SOI #3** | Verification          | Verification cases, procedures, results, analyses, and coverage evidence.           |
| **SOI #4** | Final / Certification | Completion of life-cycle data, open problem reports, and final compliance evidence. |

The timing, scope, and conduct of reviews depend on the certification authority, project, and applicable guidance. The table is an orientation summary, not a replacement for the authority's procedures or project agreements.

## Tool qualification and DO-330

**DO-330 – Software Tool Qualification Considerations** provides guidance for qualifying software tools when qualification is required by the project's tool-use assessment. Tool qualification is not automatic for every tool used on a project. The assessment depends on how the tool is used, whether its output is independently verified, and whether an error could introduce or fail to detect an error in the airborne software or its verification evidence.

For a ground-based test system or automated verification tool, do not assume that DO-178C or DO-330 applies—or that it does not apply—based only on the fact that the tool operates on the ground. Document the intended use, the verification credit claimed, the consequence of tool error, and the project's agreed tool assessment.

## Related RTCA documents

| Document          | Subject                                                             | Relationship                                                                                                   |
| ----------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **DO-330**  | Software Tool Qualification Considerations                          | Guidance for software tool qualification, when applicable.                                                     |
| **DO-331**  | Model-Based Development and Verification Supplement                 | Supplements DO-178C when applicable model-based techniques are used.                                           |
| **DO-332**  | Object-Oriented Technology and Related Techniques Supplement        | Supplements DO-178C for applicable object-oriented technologies and techniques.                                |
| **DO-333**  | Formal Methods Supplement                                           | Supplements DO-178C when applicable formal methods are used.                                                   |
| **DO-248C** | Supporting Information for DO-178C and DO-278A                      | Supporting information, FAQs, and rationale.                                                                   |
| **DO-254**  | Design Assurance Guidance for Airborne Electronic Hardware          | Addresses airborne electronic hardware assurance; it is not a software supplement to DO-178C.                  |
| **DO-160**  | Environmental Conditions and Test Procedures for Airborne Equipment | Addresses environmental qualification testing of airborne equipment; it is not a software life-cycle standard. |

---

# 02 · Documentation Library

<a id="documentation-library"></a>

This library provides editable starting-point templates and practical reference material for preparing software life-cycle data. The tables below link the document files currently present.

> **Important:** DO-178C defines objectives and life-cycle data expectations; it does not prescribe one universal Word or Excel layout for every project. A document listed here may be a project-specific supporting artifact, a combined data item, or a convenient working form. Confirm applicability and content against the official standard, approved plans, contracts, and certification approach before using it on a project.

## Available document templates

The links below point to files currently present in the repository. A template is a starting point for project-controlled life-cycle data; its presence does not indicate project completion or approval.

### System engineering

| Document            | Purpose                                               | File                                                                                                        |
| ------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| System Requirements | Captures system-level requirements and their records. | [DOCX](<DO-178C-Documentation-Library/00_System_Engineering/System_Requirements/System%20Requirements.docx>) |

### Planning

| Document                                          | Purpose                                                                                                               | File                                                                                                              |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Plan for Software Aspects of Certification (PSAC) | Defines the overall software certification approach.                                                                  | [DOCX](<DO-178C-Documentation-Library/01_Planning/PSAC/Plan%20for%20Software%20Aspects%20of%20Certification.docx>) |
| Software Development Plan (SDP)                   | Defines development processes, standards adoption, and development environment.                                       | [DOCX](<DO-178C-Documentation-Library/01_Planning/SDP/Software%20Development%20Plan.docx>)                         |
| Software Verification Plan (SVP)                  | Defines verification organization, independence, strategy, methods, environment, and transitions.                     | [DOCX](<DO-178C-Documentation-Library/01_Planning/SVP/Software%20Verification%20Plan.docx>)                        |
| Software Configuration Management Plan (SCMP)     | Defines configuration identification, baselines, change/problem control, status accounting, archive, and release.     | [DOCX](<DO-178C-Documentation-Library/01_Planning/SCMP/Software%20Configuration%20Management%20Plan.docx>)         |
| Software Quality Assurance Plan (SQAP)            | Defines SQA authority, independence, monitoring, audits, corrective-action oversight, and supplier quality oversight. | [DOCX](<DO-178C-Documentation-Library/01_Planning/SQAP/Software%20Quality%20Assurance%20Plan.docx>)                |

### Development

| Document                          | Purpose                                                                                                       | File                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Software Requirements Standard    | Defines requirements development, notation, attributes, quality, traceability, and derived-requirement rules. | [DOCX](DO-178C-Documentation-Library/02_Development/Software_Requirements/Software_Requirements_Standard.docx)                          |
| Software Requirement Data (SRD)   | Contains the software high-level requirements and their allocation and traceability.                          | [DOCX](<DO-178C-Documentation-Library/02_Development/Software_Requirements/Software%20Requirement%20Data.docx>)                         |
| Software Design Standard          | Defines design methods, architecture rules, design constraints, and design-tool rules.                        | [DOCX](<DO-178C-Documentation-Library/02_Development/Software_Design/Software_Design_Standard/Software%20Design%20Standard.docx>)       |
| Software Design Description (SDD) | Contains the software architecture, low-level requirements, interfaces, and detailed design.                  | [DOCX](<DO-178C-Documentation-Library/02_Development/Software_Design/Software_Design_Description/Software%20Design%20Description.docx>) |
| Software Code Standard (SCS)      | Defines programming-language, source-code, implementation, and coding-tool rules.                             | [DOCX](<DO-178C-Documentation-Library/02_Development/Coding_Standards/Software%20Code%20Standard.docx>)                                 |

### Verification

| Document                                        | Purpose                                                                                                 | File                                                                                                       |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Software Verification Case and Procedure (SVCP) | Defines review/analysis procedures and HLT/LLT test cases and procedures.                               | [DOCX](DO-178C-Documentation-Library/03_Verification/Verification_Case_and_Procedure/SVCP.docx)             |
| Software Verification Results (SVR)             | Records review, analysis, and test outcomes, evidence references, discrepancies, and completion status. | [DOCX](<DO-178C-Documentation-Library/03_Verification/Test_Results/Software%20Verification%20Results.docx>) |

### Certification

| Document                              | Purpose                                                                        | File                                                                                                                             |
| ------------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| Software Accomplishment Summary (SAS) | Summarizes the software product, life-cycle activities, and compliance status. | [DOCX](<DO-178C-Documentation-Library/06_Certification/Software_Accomplishment_Summary/Software%20Accomplishment%20Summary.docx>) |

Other configuration-management, SQA, checklist, analysis, reference, and example folders currently contain no additional document files. Their contents remain planned or project-specific.

## Documentation coordination

For the category-by-category file list, see the [Documentation Library README](DO-178C-Documentation-Library/README.md).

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

The current repository is organized as follows; placeholder folders are retained for supporting materials that do not yet have document files.

```text
DO-178C/
|-- README.md
|-- DO-178C-Documentation-Library/
    |-- 00_System_Engineering/
    |-- 01_Planning/
    |-- 02_Development/
    |-- 03_Verification/
    |-- 04_Configuration_Management/
    |-- 05_Quality_Assurance/
    |-- 06_Certification/
    |-- 07_Reference_Materials/
    |-- 08_Examples/
    `-- README.md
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

DO-178C
Software Considerations in Airborne Systems and Equipment Certification
<p align="center">
  <strong>A Technical Reference &amp; Documentation Library</strong>
</p><p align="center">
  <a href="#1-do-178c-overview">📘 DO-178C OVERVIEW</a>
  &nbsp; | &nbsp;
  <a href="#2-documentation-library">📂 DOCUMENTATION LIBRARY</a>
</p>About This Repository
Welcome to the DO-178C Reference Repository.

This repository is intended to be a structured technical reference and documentation library for understanding the software life-cycle processes and evidence associated with RTCA DO-178C — Software Considerations in Airborne Systems and Equipment Certification.

It brings together introductory material, Design Assurance Level (DAL) references, software life-cycle concepts, reusable documentation templates, verification guidance, and supporting engineering resources.
Repository Objectives
- Understand the purpose, structure, and key concepts of DO-178C.
- Learn how Design Assurance Levels (DAL A–E) relate to software failure conditions.
- Understand the planning, development, and integral software life-cycle processes.
- Explore commonly used software life-cycle data and documentation.
- Maintain reusable templates for project-specific adaptation.
- Reference verification, configuration management, and quality assurance practices.
Scope note: This repository is a learning and engineering reference. It does not establish that a product or project is compliant with DO-178C. Applicability, DAL, objectives, plans, and evidence must be determined for each project using its system safety assessment and certification basis.

1. DO-178C Overview
Back to top
1.1 What is DO-178C?
DO-178C — Software Considerations in Airborne Systems and Equipment Certification is guidance published by RTCA in 2011. It describes software life-cycle processes and objectives used to provide assurance for software intended for airborne systems and equipment.

It provides a framework for planning, developing, verifying, and controlling airborne software, and for producing the life-cycle data needed to demonstrate that the applicable objectives have been satisfied.

The main goal is to provide confidence that the software performs its intended functions and that errors introduced during the software life cycle are identified and addressed.
Key Areas
- Software planning
- Software requirements development
- Software design
- Software implementation
- Software verification
- Software configuration management
- Software quality assurance
- Certification coordination and supporting evidence
1.2 Software Life-Cycle Overview
The following is a simplified view of how system requirements are allocated to software and developed into verified software. Actual project processes and data relationships are defined in the approved plans.
System Requirements and Safety Assessment
                    |
                    v
          High-Level Requirements
                    |
                    v
           Software Architecture
          and Low-Level Requirements
                    |
                    v
              Source Code
                    |
                    v
          Integration and Testing
                    |
                    v
        Verification and Analysis
                    |
                    v
      Traceable Verification Evidence
                    |
                    v
       Certification Data and Summary
1.3 Design Assurance Levels (DAL)
DO-178C uses five Design Assurance Levels. The software level is determined by the system safety assessment, based on the failure condition to which software failure could contribute. The software development team should not select a DAL independently of that assessment.
DAL	Failure Condition	Relative Assurance Rigor
A	Catastrophic	Highest
B	Hazardous / Severe-Major	Very high
C	Major	High
D	Minor	Lower
E	No Effect	No DO-178C software objectives


DAL A — Catastrophic
Software failure could contribute to a catastrophic aircraft failure condition. DAL A has the most demanding set of applicable objectives and verification activities. Structural coverage includes Modified Condition/Decision Coverage (MC/DC).
DAL B — Hazardous / Severe-Major
Software failure could contribute to a hazardous or severe-major aircraft failure condition. DAL B requires a rigorous set of development and verification activities. Structural coverage includes decision coverage.
DAL C — Major
Software failure could contribute to a major aircraft failure condition. DAL C requires a structured development and verification process. Structural coverage includes statement coverage.
DAL D — Minor
Software failure could contribute to a minor aircraft failure condition. Fewer objectives apply than at DAL A, B, or C. DO-178C does not specify a structural coverage objective for DAL D.
DAL E — No Effect
Software failure has no effect on aircraft safety. DO-178C software life-cycle objectives do not apply to DAL E software.
Important: The table is an introductory summary. The applicable objectives, independence requirements, and verification activities must be determined from the official DO-178C objective tables and the project's approved plans.

1.4 Software Life-Cycle Processes
DO-178C organizes the software life cycle into three broad process groups:
Process Group	Purpose
Planning Process	Defines the software life-cycle activities, standards, methods, and means of compliance.
Development Process	Covers requirements development, software design, and implementation.
Integral Processes	Provide verification, configuration management, quality assurance, and certification liaison throughout the life cycle.


Integral Processes
1. Software Verification: Reviews, analyses, and tests that provide evidence that the software outputs satisfy their requirements and applicable objectives.
2. Software Configuration Management: Identifies and controls software life-cycle data, baselines, changes, and releases.
3. Software Quality Assurance: Provides assurance that the planned processes and standards are followed and that required records are produced.
4. Certification Liaison: Coordinates certification-related communication, reviews, and delivery of compliance data.
1.5 Core Planning Documents
The following plans are commonly used to describe how a project will meet its applicable software life-cycle objectives:
Acronym	Document	Purpose
PSAC	Plan for Software Aspects of Certification	Describes the software, applicable standards, software level, life-cycle approach, and proposed means of compliance.
SDP	Software Development Plan	Defines the software development life cycle, methods, standards, and activities.
SVP	Software Verification Plan	Defines verification methods, activities, responsibilities, and evidence.
SCMP	Software Configuration Management Plan	Defines configuration identification, baselines, change control, and release management.
SQAP	Software Quality Assurance Plan	Defines quality assurance activities, responsibilities, and records.


The exact content and applicability of planning data depend on the project's scope, software level, and certification approach.
1.6 Software Verification
Verification provides evidence that software life-cycle outputs satisfy their requirements and applicable DO-178C objectives. Verification activities may include:
- Requirements reviews and analyses
- Software design reviews and analyses
- Source code reviews and analyses
- Requirements-based testing
- Integration testing
- Structural coverage analysis, where applicable
- Data coupling and control coupling analysis, where applicable
- Review of verification results and resolution of discrepancies
1.7 Structural Coverage
Structural coverage analysis assesses whether the software structure has been exercised during requirements-based testing. The commonly referenced coverage objectives are:
DAL	Structural Coverage Objective
A	Modified Condition/Decision Coverage (MC/DC)
B	Decision Coverage
C	Statement Coverage
D	No structural coverage objective specified
E	No DO-178C objectives


Structural coverage does not replace requirements-based testing. Any uncovered code must be assessed and dispositioned in accordance with the applicable objectives and project plans.
1.8 Stages of Involvement (SOI)
Certification authority involvement is commonly organized around four review stages:
Stage	Common Description
SOI #1	Planning Review
SOI #2	Development Review
SOI #3	Verification Review
SOI #4	Certification Review


The reviews examine project plans and life-cycle evidence at relevant points in the project. The review approach and authority involvement are established for the particular certification programme.
1.9 Related Standards and Supplements
Document	General Scope
DO-178C	Software considerations in airborne systems and equipment certification
DO-330	Software Tool Qualification Considerations
DO-331	Model-Based Development and Verification Supplement to DO-178C and DO-278A
DO-332	Object-Oriented Technology and Related Techniques Supplement to DO-178C and DO-278A
DO-333	Formal Methods Supplement to DO-178C and DO-278A
DO-254	Design Assurance Guidance for Airborne Electronic Hardware
DO-160	Environmental Conditions and Test Procedures for Airborne Equipment


These documents have different scopes. Their applicability should be evaluated against the system, software, hardware, and certification objectives of the project.
2. Documentation Library
Back to top

This section is the catalogue for reusable documentation templates and reference materials. Templates will be added as they are prepared and reviewed.

Template formats: Editable DOCX documents, XLSX workbooks, and supporting Markdown guidance where appropriate.
2.1 Planning Documents
Document	Description	Template
PSAC	Describes the overall software certification approach and proposed means of compliance.	Coming soon
SDP	Defines software development processes, methods, standards, and activities.	Coming soon
SVP	Defines software verification activities, methods, responsibilities, and evidence.	Coming soon
SCMP	Defines configuration identification, baselines, change control, and releases.	Coming soon
SQAP	Defines software quality assurance activities and records.	Coming soon


2.2 Development Documents
Document	Description	Template
Software Requirements Data	Captures high-level and low-level software requirements and related data.	Coming soon
Software Design Description	Describes software architecture, components, interfaces, and detailed design as applicable.	Coming soon
Software Coding Standards	Defines project coding rules, restrictions, and conventions.	Coming soon
Requirements Review Checklist	Supports review of requirements for correctness, consistency, completeness, and verifiability.	Coming soon
Design Review Checklist	Supports review of software architecture and design data.	Coming soon
Code Review Checklist	Supports review of source code against requirements and coding standards.	Coming soon


2.3 Verification Documents
Document	Description	Template
Software Verification Plan	Defines the overall verification strategy and activities.	Coming soon
Test Case Specification	Defines test cases, inputs, expected results, and pass/fail criteria.	Coming soon
Test Procedure	Provides repeatable instructions for performing verification tests.	Coming soon
Test Results Report	Records execution details, actual results, status, and supporting evidence.	Coming soon
Requirements Traceability Matrix	Records traceability between requirements and relevant development and verification data.	Coming soon
Structural Coverage Report	Records applicable structural coverage analysis and disposition of uncovered structure.	Coming soon
Verification Review Report	Records verification reviews, findings, and closure status.	Coming soon
Verification Summary	Summarizes verification activities and results for a defined scope.	Coming soon


2.4 Configuration Management Documents
Document	Description	Template
Configuration Index	Identifies the configuration items and versions included in a controlled baseline or delivery.	Coming soon
Change Request	Records a proposed change, its rationale, impact, review, and disposition.	Coming soon
Problem Report	Records a problem or discrepancy, its analysis, corrective action, and closure.	Coming soon
Configuration Status Record	Tracks configuration item versions, changes, and status.	Coming soon
Software Release Record	Records the contents and approval of a software release.	Coming soon


2.5 Quality Assurance Documents
Document	Description	Template
Software Quality Audit Report	Records quality assurance audit scope, results, findings, and actions.	Coming soon
Process Compliance Checklist	Supports checks against approved plans, procedures, and standards.	Coming soon
Quality Assurance Review Checklist	Supports review of required life-cycle data and records.	Coming soon
Corrective Action Record	Tracks process non-compliances and corrective actions.	Coming soon


2.6 Certification Documents
Document	Description	Template
Software Accomplishment Summary (SAS)	Summarizes the software, applicable level, life-cycle completion, and compliance status.	Coming soon
Software Configuration Index	Identifies the software and life-cycle data submitted or delivered for a defined milestone.	Coming soon
Certification Review Checklist	Supports preparation and review of certification data.	Coming soon


2.7 Tool Qualification References
Document	Description	Template
Tool Assessment Record	Records tool usage, output reliance, and assessment of qualification needs.	Coming soon
Tool Qualification Plan	Defines the planned qualification approach when qualification is required.	Coming soon
Tool Qualification Results	Records qualification activities and results.	Coming soon


Tool qualification is addressed by DO-330. Whether a particular tool requires qualification depends on its intended use and the applicable project objectives; not every development or test tool automatically requires qualification.

3. Repository Structure
The repository is organized by software life-cycle process so that related templates and guidance can be located easily.
DO-178C/
│
├── README.md
│
├── do178c/
│   ├── overview.md
│   ├── dal-levels.md
│   ├── software-lifecycle.md
│   ├── verification.md
│   └── certification-process.md
│
├── documentation/
│   ├── README.md
│   │
│   ├── planning/
│   │   ├── PSAC/
│   │   ├── SDP/
│   │   ├── SVP/
│   │   ├── SCMP/
│   │   └── SQAP/
│   │
│   ├── development/
│   │   ├── requirements/
│   │   ├── design/
│   │   └── coding-standards/
│   │
│   ├── verification/
│   │   ├── test-plans/
│   │   ├── test-cases/
│   │   ├── test-procedures/
│   │   ├── test-results/
│   │   ├── traceability/
│   │   └── coverage-analysis/
│   │
│   ├── configuration-management/
│   ├── quality-assurance/
│   ├── certification/
│   └── tool-qualification/
│
├── examples/
│
└── references/
Folders and template links will become active as their contents are added to the repository.
4. Template Preparation Guidelines
Templates in this repository should be consistent, editable, and clearly identified as either blank templates or illustrative examples.
Recommended Document Control Information
Where appropriate, each document should include:
1. Document title and unique document identifier
2. Revision and date
3. Revision history
4. Author, reviewer, and approval fields
5. Purpose and scope
6. Applicable references
7. Definitions and abbreviations
8. Main technical content
9. Applicable software level and objective references, where relevant
10. Supporting records and appendices
Template Quality Guidelines
- Use clear, unambiguous, and reviewable wording.
- Include editable placeholders and instructions for completion.
- Identify project-specific information that must be supplied by the project team.
- Distinguish mandatory project data from optional examples.
- Reference the applicable DO-178C objectives accurately; do not assume every objective applies at every DAL.
- Maintain revision history when templates are changed.
- Do not present example content as approved project evidence.
5. Reference Materials
This section will contain supporting technical references and learning material.
Resource	Description	Status
DAL Reference	Overview of DAL A–E and their safety significance.	Planned
DO-178C Objective Reference	Working index of software life-cycle objectives.	Planned
Glossary	Common aviation software assurance terminology.	Planned
Verification Reference	Guidance on reviews, analyses, testing, and coverage.	Planned
SOI Review Reference	Overview of the four commonly used stages of involvement.	Planned
DO-330 Tool Qualification Reference	Overview of tool assessment and qualification concepts.	Planned


External References
- RTCA — Official Website
- FAA — Advisory Circulars and Regulatory Guidance
The official DO-178C document is commercially distributed by RTCA. Refer to the official publication and applicable authority guidance when preparing or approving project documentation.
6. Disclaimer
This repository is intended for educational, technical reference, and documentation preparation purposes.

The materials and templates provided here are not substitutes for the official RTCA DO-178C standard, applicable regulatory guidance, approved project plans, or certification authority agreements. They are not, by themselves, evidence of compliance or certification.

Each project must determine its applicable software level, objectives, processes, verification activities, tool qualification needs, and required life-cycle data based on its system safety assessment and certification basis.
7. Contributions
Contributions that improve the accuracy, clarity, and usability of this repository are welcome.

Before submitting changes:
- Check technical statements against authoritative references.
- Keep terminology and document naming consistent.
- Preserve document revision history.
- Identify illustrative examples clearly.
- Avoid unsupported claims of regulatory compliance or certification.
<p align="center">
  <strong>DO-178C | SOFTWARE ASSURANCE | VERIFICATION | CERTIFICATION</strong>
  <br />
  A technical reference for the avionics software engineering community.
</p>

# 4.7.1 General Requirements for Testing

**Project Name:** Operation and Maintenance of NYC Automated Traffic Enforcement Programs  
**Agency PIN:** 84124MBTR648 | **E-PIN:** 84124P0012  

## Document Control

### Revision History
| Revision | Date | Description of Changes | Author / Prepared By |
| :--- | :--- | :--- | :--- |
| 0.1 | December 1, 2026 | Initial Draft | Cy Nelson |
| [1.0] | [Insert Date] | Baseline Submission for City Review | [Insert Author Name] |

### Approvals & Signatures
| Role | Name | Title | Signature | Date |
| :--- | :--- | :--- | :--- | :--- |
| Contractor Project Manager | [Insert Name] | [Insert Title] | | [Insert Date] |
| City Project Manager | [Insert Name] | [Insert Title] | | [Insert Date] |

---
## Overview 

[This section provides a high-level overview of the testing Plans required for the Project. The testing will be conducted in various phases and stages, as detailed below, to systematically and thoroughly validate System and RSE integrity, reliability, functionality, and compliance to the Conformed Scope of Work and Requirements Documents (CSWRD). The Contractor must define Demonstration, Testing, and Commissioning Plans for the System and all RSE introduced at any time throughout the Contract Term. No RSE may be installed without a defined Plan and the Contractor’s execution of said Plan. The Contractor must provide the City clear and convincing justification, through a process of design, field verification, and documentation, that the System and RSE meets the requirements of the Conformed Scope of Work and Requirements Documents (CSWRD). The first City-witnessed System testing will be a demonstration that the developed System is on a path to meet the Requirements. Upon completing the demonstration, the Contractor will demonstrate to the City that all functional elements of the System meet the Requirements (“System Component Testing”), all Interfaces meet the Requirements (“System Interface Testing”), and all Interfaces and functional elements of the System are full integrated (“Software Integration Testing”). Once the City Approves, the Contractor may install the Hardware, Equipment, and Software in accordance with the Approved Project Implementation Schedule. When the Contractor completes the installation activities at the System’s primary production and Disaster Recovery environments, the Contractor will demonstrate to the City that all Interfaces and functional elements of the System meet the Requirements (“Onsite System Integration Testing”) and the System is installed and completely operational, including the successful completion of the Approved Transition and Data Migration Plan (“Onsite System Installation and Commissioning Testing”). Regarding testing of the RSE functionality, the City is requiring RSE that has been operating in a production capacity at a similarly sized facility for at least one year, and the City believes it has no unique or unusual RSE requirements. As such, the City is willing to waive traditional Factory Acceptance Testing. In place of a traditional Factory Acceptance Testing, the City requires the Contractor to perform a First Site Installation and Integration Test (FSIIT) at the City-selected enforcement zone which will be the first to be transitioned to the Contractor’s RSE. The System must be installed in its final primary production environment must have completed Onsite System Integration Testing and ready prior to the start of the FSIIT. Upon completing the FSIIT, the City will approve the Contractor to install the remaining RSE. The proper installation and operation of each will be validated during each enforcement zone’s respective Site Installation and Commissioning Test (SICT), which is anticipated to be a subset of the FSIIT. For the first enforcement zone the FSIIT will last 60 consecutive days. For the remainder of the enforcement zones, SICT will last 14 days. Upon completing the Onsite System Installation and Commissioning Testing, the City will Approve the Contractor to Go-Live for the primary production System environment and begin the System Acceptance Testing. During System Acceptance Testing, the Contractor will demonstrate to the City that the System functions in the primary production System environment over a period of sixty (60) consecutive Days in accordance with all functionalities, availability, accuracy, and performance Requirements. If any anomalies or defects with a high severity are discovered during the System Acceptance Testing, the System Acceptance Testing must be restarted.]

## Glossary
| Term | Definition |
| :--- | :--- |
| CSWRD | Conformed Scope of Work and Requirements Documents |

## 4245 Testing Scope

The Approved [4155 Master Test Plan](4_5_5_5_Master_Test_Plan.md) contains a series of tests that clearly and convincingly demonstrate the following:

### 4245.a System and RSE meet CSWRD

[the System and RSE can meet all Requirements in the Conformed Scope of Work and Requirements Documents (CSWRD) (“functional testing”]

### 4245.b System and RSE Meets Commissioning Requirements

[The installed System and RSE satisfies all Requirements in the Conformed Scope of Work and Requirements Documents (CSWRD) (“commissioning”]

## 4246 Contractor Testing Strategy Requirements

[The Contractor’s testing strategy must include:]

### 4246.a Pre-functional testing for equipment and system readiness

[pre-functional testing to validate individual equipment or component readiness to work in conjunction with the associated system as a whole; and]

### 4246.b Testing Equipment Performance Against Design Specifications

[functional performance testing to evaluate equipment or component performance under operating conditions for compliance with the Approved Detailed Design Document(s) and the Conformed Scope of Work and Requirements Documents (CSWRD]

## 4247 Contractor Testing Augments OEM Startup Procedures

[The Contractor’s pre-functional testing strategy must augment original equipment manufacturer start-up checklists. Completion and Approval of the pre-functional testing should allow the Contractor to ensure that the overall installation reflects the original equipment manufacturer’s installation requirements, the Approved Detailed Design Document(s), the Conformed Scope of Work and Requirements Documents (CSWRD).]

## 4248 Dynamic Testing Procedures for Contractor Performance

[The Contractor’s functional performance testing strategy must present dynamic testing procedures for equipment and systems under any credible combination of operating conditions.]

## 4249 City retains discretion over test plan merging

[Based on the Contractor’s Approved Software Development Plan and Approved Master Test Plan, the City may Approve combining some of the tests described; however, the City is under no obligation to do so.]

## 4250 Testing Plan Revisions Required During Implementation Phase

[The City anticipates that as Design and development activities take place, testing strategies and plans may change and require revisions. As such, throughout the Implementation Phase, the Contractor must revise the Master Test Plan and Test Plans and provide these updated Plans to the City for review and Approval. In this way, the Master Test Plan will represent a record of all testing performed during the Implementation Phase.]

## 4251 Contractor Must Provide All Test Requirements

[The Contractor must provide all necessary Hardware, Equipment, Software, connectivity, and human resources required to conduct all tests.]

## 4252 Software and System Performance Monitoring Requirements

[During testing, the Contractor must employ automated testing Software and System application performance and response monitoring tools. The City expects that these will be the same applications and tools incorporated into the PMMS during the Operations and Maintenance Phase.]

## 4253 Defect Tracking System Requirements for Contractors

[The Contractor must provide a browser-based, best-in-class, and commercially available defect tracking system, that is continuously viewable by Authorized Users, to document and track all defects, issues, clarifications, or deviations from the Detailed Design Document(s) and Requirements identified as part of testing, and any subsequent actions taken to correct those defects, including but not limited to:]

### 4253.a Prioritizing and categorizing technical defects

[categorizing and prioritizing defects]

### 4253.b Defect tracking: date and time logging

[logging the date and time the defect was reported]

### 4253.c Name of the Defect Reporter

[the name of the individual who reported the defect]

### 4253.d Description of erroneous system behavior

[description of the erroneous behavior]

### 4253.e Defect Reproduction Details and Instructions

[details on how to reproduce the defect]

### 4253.f Developers who worked on the defect

[the developers who worked on the defect]

### 4253.g Defect life-cycle tracking and management

[defect life-cycle tracking; and]

### 4253.h Defect Status Reporting and Analysis

[reporting on the status of all defects]

## 4254 Contractor's Defect Handling Approach in Test Plan

[The Master Test Plan must include the Contractor’s approach to handling issues or defects discovered from the tests in accordance with the defect priority ratings shown in Table F - 9, at the end of this section.]

## 4255 Required Stakeholder Participation in Testing and Review

[Throughout testing, the Contractor should expect and must facilitate the participation of the City, the Roadside Equipment Contractors, and any required Third-Party Service Providers, in all applicable meetings, testing, and test plan reviews.]

## 4256 Contractor Role in Roadside Equipment Testing

[The Contractor must participate in the testing of the Roadside Equipment Contractors provided functionality and to work with the respective contractor to incorporate these elements into the overall test plan and procedures.]

## 4257 City Oversight of Testing and Compliance

[The City must be invited to attend, participate, and witness each test. The Contractor must make all information and results of the test available to the City during the test to ensure strict compliance with the Conformed Scope of Work and Requirements Documents (CSWRD).]

## 4258 Updating Project Documents After Each Test

[After each test and prior to the subsequent test, the Contractor must update the Requirements Traceability Matrix, the Detailed Design Document(s), and/or Business Rules Document, as required based on the results of the test.]

# OCR-Based Attendance Verification System Integrated into a School Management System

**Project Title:** Design and Implementation of an OCR-Based Attendance Verification System Integrated into a School Management System for Ensuring the Integrity of Students' Mark Records.

An academic Software Engineering project focused on integrating Optical Character Recognition (OCR) technology into a School Management System to automate attendance verification and improve the integrity of students' examination marks records.

---

## 1. Project Overview

The project involves the design and implementation of an OCR-based attendance verification system integrated into a School Management System, using the LMUI Examinations Office as its institutional case study.

The proposed solution aims to address inconsistencies in examination attendance and marks processing by automating attendance verification, identifying students who are present during examinations and validating their corresponding marks during the mark-entry process.

The system will use OCR technology to recognize relevant student identification information from standardized attendance documents and reconcile the verified attendance records with examination marks.

By integrating this functionality into the School Management System, the project seeks to reduce errors associated with coding, decoding and manual data entry while improving the reliability, accountability and integrity of academic records.

## 2. Problem Statement

The manual processing of examination attendance and marks records can introduce errors during student identification, attendance verification and marks entry. These errors may result in missing marks, incorrect student records or marks being assigned to students who did not attend an examination.

There is therefore a need for an integrated OCR-based attendance verification mechanism within the School Management System to automate attendance recognition, validate marks entry and reduce inconsistencies in students' academic records.

## 3. Project Aim

To design and implement an OCR-based attendance verification system integrated into a School Management System to improve the integrity of students' examination marks records at the LMUI Examinations Office.

## 4. Specific Objectives

The project seeks to:

1. Analyse the existing attendance and examination marks processing system to identify sources of coding, decoding and data-entry errors.
2. Design a standardized examination attendance sheet suitable for accurate automatic recognition.
3. Develop an OCR-based module for extracting and verifying student attendance information.
4. Develop a marks reconciliation mechanism that validates examination marks against OCR-verified attendance records.
5. Integrate the attendance verification and marks reconciliation functionality into the School Management System.
6. Evaluate the performance, accuracy and reliability of the integrated system.

## 5. Proposed System

The proposed system will integrate OCR-based attendance verification into the existing School Management System.

### General System Workflow

1. **Student Records:** Retrieve the registered students and their identification information from the School Management System.
2. **Attendance Sheet Generation:** Generate standardized examination attendance sheets containing student information and designated signature areas.
3. **Attendance Recording:** Students sign the attendance sheet during the examination.
4. **Document Acquisition:** Capture or scan the completed attendance sheets.
5. **Image Preprocessing:** Improve document quality through image processing techniques.
6. **OCR Processing:** Extract and recognize relevant student identification information.
7. **Attendance Verification:** Determine and validate students' examination attendance.
8. **Marks Entry:** Lecturers enter examination marks using the corresponding student identification records.
9. **Marks Reconciliation:** Compare marks against OCR-verified attendance.
10. **Discrepancy Detection:** Identify missing marks, unauthorized marks and inconsistent student records.
11. **Reporting and Validation:** Generate reports and flag discrepancies for examination officers to review.

### Marks Reconciliation Rules

The system will implement the following verification rules:

| Case | Attendance | Marks | Expected System Response |
|---|---|---|---|
| A | Signed | Available | Valid – mark accepted |
| B | Signed | Empty | Mark Not Keyed (MNK) – lecturer must enter the mark |
| C | Not signed | Available | Mark blocked and discrepancy logged |
| D | Not signed | Empty | Absent – no mark required |

A mark of zero (0) is considered a valid mark and must not be confused with an empty marks field.

The system will also maintain a record of identified discrepancies to support examination verification and accountability.

## 6. Research Areas

The project involves research and investigation in the following areas:

### A. Optical Character Recognition
- OCR fundamentals and principles.
- Tesseract OCR.
- Character and alphanumeric recognition.
- OCR accuracy and confidence.
- Recognition of student identification codes.

### B. Document Image Processing
- Image acquisition.
- Grayscale conversion.
- Image binarization.
- Global and adaptive thresholding.
- Noise removal.
- Image enhancement.
- Image segmentation.
- Document alignment and correction.

### C. Attendance Verification
- Standardized attendance sheet design.
- Student identification.
- Signature presence detection.
- Attendance classification.
- Document processing and validation.

### D. Marks Reconciliation
- Student record matching.
- Coding and decoding errors.
- Marks-entry validation.
- Missing marks detection.
- Mark Not Keyed (MNK) classification.
- Unauthorized marks detection.
- Discrepancy reporting.

### E. School Management System Integration
- System architecture.
- Database integration.
- Backend development.
- API and application integration.
- Data validation.
- Access control and security.

### F. System Evaluation
- Character Error Rate (CER).
- Word Error Rate (WER).
- OCR recognition accuracy.
- Attendance verification accuracy.
- Marks reconciliation accuracy.
- System reliability and usability.

## 7. Technologies and Tools

The toolkit establishes the following proposed technology stack:

| Category | Technology |
|---|---|
| Programming Language | Python 3 |
| Backend Framework | Django |
| OCR Engine | Tesseract OCR |
| Image Processing | OpenCV |
| Database | MySQL / PostgreSQL |
| Version Control | Git and GitHub |
| Project Management | Trello |
| System Design | Draw.io |
| Documentation | Microsoft Word / Google Docs |
| Research | Google Scholar |

The final implementation will follow the technology requirements and architecture established during system analysis and design.

## 8. Project Development Approach

The project will follow an iterative Software Engineering and Design Science Research approach.

The major development phases include:

1. Project Understanding and Problem Identification.
2. Literature Review and Related Work.
3. Existing System Analysis.
4. Requirements Specification.
5. System Architecture and Design.
6. Attendance Sheet and OCR Module Development.
7. Marks Reconciliation Development.
8. School Management System Integration.
9. Testing and Performance Evaluation.
10. Documentation and Final Presentation.

Development will be organized into manageable iterations, allowing individual modules to be developed, tested and integrated progressively.

## 9. Project Documentation

This repository serves as the central documentation and version-control platform for the project.

It will contain:

- Project background and overview.
- Problem statement and objectives.
- Literature review and research papers.
- Research paper summaries.
- OCR technologies and algorithms.
- Image preprocessing investigations.
- Existing system analysis.
- LMUI Examinations Office case study.
- System requirements and specifications.
- School Management System integration design.
- UML diagrams and system architecture.
- Attendance sheet design.
- Marks reconciliation rules.
- Meeting notes and project decisions.
- Sprint reports and progress updates.
- Implementation documentation.
- Testing and evaluation results.
- Final project report.

## 10. Project Team

This project is being undertaken by a multidisciplinary student team.

| Name | Responsibility |
|---|---|
| Tracy Takang | Team Lead – Software Engineering |
| Mary | Software Engineering |
| Loveth | Civil Engineering |
| Gilbert | Civil Engineering |

## 11. Team Collaboration

GitHub will serve as the central platform for managing project documentation, research materials, source code and technical contributions.

Team members are expected to:

- Document completed research activities.
- Upload and summarize relevant research papers.
- Contribute to system analysis and design.
- Maintain meeting notes and project decisions.
- Document assigned tasks and completed activities.
- Participate in technical discussions.
- Review and update project documentation.

Trello will complement GitHub by supporting task allocation, sprint planning and progress monitoring.

## 12. Project Status

**Current Phase: Project Understanding, Research and System Analysis**

The team is currently focusing on understanding the reference toolkit, investigating OCR technology, examining document image processing techniques and studying the existing attendance and marks verification process.

The current activities include:

- Understanding the LMUI Examinations Office case study.
- Investigating OCR engines and recognition techniques.
- Studying image preprocessing algorithms.
- Examining attendance sheet design.
- Understanding coding, decoding and keying-in errors.
- Investigating marks reconciliation rules.
- Establishing system requirements and integration considerations.

Implementation will progress after the necessary research, analysis and system design activities.

## 13. Repository Structure

The repository will be organized as follows:

```text
ocr-attendance-verification-system/
│
├── README.md
│
├── documentation/
│   ├── project-overview/
│   ├── literature-review/
│   ├── system-analysis/
│   ├── system-design/
│   └── meeting-notes/
│
├── research/
│   ├── research-papers/
│   ├── ocr-technologies/
│   ├── image-preprocessing/
│   ├── recognition-algorithms/
│   └── existing-systems/
│
├── requirements/
│   ├── functional-requirements/
│   └── non-functional-requirements/
│
├── design/
│   ├── architecture/
│   ├── uml-diagrams/
│   ├── database-design/
│   └── attendance-sheet-design/
│
├── project-management/
│   ├── sprint-reports/
│   ├── weekly-progress/
│   └── team-contributions/
│
├── implementation/
│   ├── attendance-module/
│   ├── ocr-module/
│   ├── reconciliation-module/
│   └── school-management-integration/
│
├── testing/
│   ├── test-cases/
│   └── evaluation-results/
│
└── report/
    ├── chapter-one/
    ├── chapter-two/
    ├── chapter-three/
    ├── chapter-four/
    └── chapter-five/
```

## 14. Project Purpose

The project aims to demonstrate how OCR technology can be integrated into a School Management System to improve examination attendance verification and protect the integrity of students' academic records.

The repository will maintain a structured history of the team's research, technical investigations, design decisions, contributions and implementation activities.

It will serve as the central project workspace throughout the development lifecycle, supporting teamwork, accountability, technical learning and final academic reporting.

---
## 10. Project Team & Contributors

This project is developed by a multidisciplinary team of students working collaboratively to design and implement an OCR-based attendance verification system integrated into a School Management System.

| S/N | Team Member | GitHub Username | Role |
|---|---|---|---|
| 1 | Tracy Takang | [@Tracy-takang](https://github.com/Tracy-takang) | Team Lead – Software Engineering |
| 2 | Mary | To be added | Software Engineering |
| 3 | Loveth | To be added | Civil Engineering |
| 4 | Gilbert | To be added | Civil Engineering |

### Team Contributions

All team members are encouraged to contribute to:
- Research and literature review.
- System analysis and requirements gathering.
- System design and documentation.
- Technical development and testing.
- Project progress reporting.

**Collaboration Platform:** GitHub  
**Project Management:** Trello

---

### Project Information

**Project:** OCR-Based Attendance Verification System Integrated into a School Management System.

**Institutional Case Study:** LMUI Examinations Office.

**Degree Programme:** Bachelor of Technology.

**Supervisor:** Engr. Kah Kissinger.

**Repository Owner:** Tracy Takang.

**Project Status:** Research and System Analysis.

**Version:** 1.0.

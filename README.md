# Integrated Control Crosswalk

**ISO/IEC 27001:2022, ISO/IEC 27701:2019, ISO/IEC 42001:2023, NIST Cybersecurity Framework 2.0 and NIST AI Risk Management Framework 1.0**

Working draft, version 0.1, December 2026. Author: Cássio Campos Marcelino.

## Purpose

Organizations that hold sensitive data and use artificial intelligence are asked to answer to several frameworks at once. Each one is usually handled by a different team, with its own risk register and its own evidence. This crosswalk groups the requirements of five frameworks into 21 control domains, so that one body of evidence can answer all five.

It is written from the auditor's side. For each domain, the table states what an auditor expects to see and where each framework asks for it.

## How to use it

1. Take one domain at a time and collect the evidence described in the third column.
2. Check that evidence against each reference in the same row.
3. Record gaps once, in a single risk register and a single action plan.

A small business that follows the NIST Cybersecurity Framework can read the table from the CSF column. An organization certified to ISO/IEC 27001 can read it from that column and see what is missing for privacy and for AI.

## Crosswalk

| ID | Control domain | What one body of evidence must show | ISO/IEC 27001:2022 | ISO/IEC 27701:2019 | ISO/IEC 42001:2023 | NIST CSF 2.0 | NIST AI RMF 1.0 |
|---|---|---|---|---|---|---|---|
| D01 | Context and interested parties | Scope, internal and external issues, legal and contractual requirements, roles of the organization (controller, processor, AI provider, AI deployer) | 4.1, 4.2, 4.3 | 5.2 | 4.1, 4.2, 4.3 | GV.OC | MAP 1 |
| D02 | Leadership and policy | Approved policies for security, privacy and AI, communicated and reviewed | 5.1, 5.2; A.5.1 | 5.3; 6.2 | 5.1, 5.2; A.2 | GV.PO | GOVERN 1 |
| D03 | Roles and accountability | Assigned responsibilities, segregation of duties, reporting lines to top management | 5.3; A.5.2, A.5.3, A.5.4 | 5.3; 6.3 | 5.3; A.3 | GV.RR | GOVERN 2 |
| D04 | Risk assessment and treatment | One risk method, one register, treatment plan and statement of applicability covering security, privacy and AI risks | 6.1.2, 6.1.3, 8.2, 8.3 | 5.4 | 6.1.2, 6.1.3, 8.2, 8.3 | GV.RM, ID.RA | MAP 5, MANAGE 1 |
| D05 | Impact assessment | Assessment of impact on individuals and society, linked to the risk register | A.5.34 | A.7.2.5 | 6.1.4, 8.4; A.5 | ID.RA | MAP 5 |
| D06 | Objectives and planning of changes | Measurable objectives and controlled changes to the management system | 6.2, 6.3 | 5.4 | 6.2, 6.3 | GV.RM | GOVERN 1 |
| D07 | Competence and awareness | Competence records and awareness program covering security, privacy and responsible use of AI | 7.2, 7.3; A.6.3 | 5.5; 6.4 | 7.2, 7.3; A.4.6 | PR.AT | GOVERN 2 |
| D08 | Documented information | Controlled documents and records, retention rules | 7.5 | 5.5 | 7.5 | GV.PO | GOVERN 1 |
| D09 | Inventory of assets, processing and AI systems | Inventory of information assets, records of processing of personal data, register of AI systems and their resources | A.5.9, A.5.12 | A.7.2.8; 6.5 | A.4 | ID.AM | MAP 2, MAP 4 |
| D10 | Data governance | Classification, minimization, quality, provenance and preparation of data, including data used to train and test AI | A.5.12, A.5.13, A.5.14, A.8.10, A.8.11, A.8.12 | A.7.4; 6.5 | A.7 | PR.DS | MAP 2, MEASURE 2 |
| D11 | Identity and access | Access rules, authentication, privileged access, access review, including access to models and training data | A.5.15 to A.5.18; A.8.2 to A.8.5 | 6.6 | A.4 (through the controls of ISO/IEC 27001) | PR.AA | MEASURE 2 |
| D12 | Secure development and AI system life cycle | Requirements, design, verification and validation, release and change control for software and AI systems | A.8.25 to A.8.29, A.8.32 | 6.11; A.7.4 | A.6 | PR.PS, ID.IM | MAP 3, MEASURE 2, MANAGE 2 |
| D13 | Suppliers and third parties | Due diligence, contract clauses, monitoring of suppliers, processors, cloud services and AI components | A.5.19 to A.5.23 | 6.12; A.7.2.6; B.8.5 | A.10 | GV.SC | GOVERN 6, MANAGE 3 |
| D14 | Transparency and information for interested parties | Notices to individuals, handling of requests, system documentation and information for users of AI | A.5.34 | A.7.3; B.8.3 | A.8 | GV.OC, RS.CO | GOVERN 5, MEASURE 2 |
| D15 | Operation, intended use and human oversight | Operating procedures, defined intended use, human oversight of AI outputs | 8.1; A.5.37 | 5.6 | 8.1; A.9 | PR.PS | MAP 3, MANAGE 2 |
| D16 | Logging and monitoring | Event logs, monitoring of systems and of AI behavior in operation, review of alerts | A.8.15, A.8.16 | 6.9 | A.6.2.6, A.6.2.8 | DE.CM, DE.AE | MEASURE 2, MEASURE 3 |
| D17 | Incident management | Detection, triage, response, notification to authorities and individuals, lessons learned | A.5.24 to A.5.28 | 6.13 | A.8.4 | RS.MA, RS.AN, RS.CO, RS.MI | MANAGE 4 |
| D18 | Continuity and recovery | Continuity plans, backup, redundancy, tested recovery | A.5.29, A.5.30, A.8.13, A.8.14 | 6.14 | A.6 (through the controls of ISO/IEC 27001) | PR.IR, RC.RP, RC.CO | MANAGE 4 |
| D19 | Legal and regulatory compliance | Register of legal, regulatory and contractual requirements and evidence of compliance | A.5.31 to A.5.36 | 6.15; 5.2 | 4.2 | GV.OC | GOVERN 1 |
| D20 | Performance evaluation, internal audit and management review | Indicators, internal audit program, management review outputs | 9.1, 9.2, 9.3 | 5.7 | 9.1, 9.2, 9.3 | GV.OV, ID.IM | MEASURE 1, MEASURE 4 |
| D21 | Nonconformity and improvement | Corrective actions with root cause and verification of effectiveness | 10.1, 10.2 | 5.8 | 10.1, 10.2 | ID.IM | MANAGE 4 |

## Notes on scope

- References are to clauses and control identifiers only. The text of the ISO/IEC standards is protected by copyright and is not reproduced here. The NIST frameworks are public documents.
- ISO/IEC 27701 is cited by the clause numbers of the 2019 edition. References to the 2025 edition will be added in version 0.2.
- NIST references are at category level. Subcategory level references will be added in version 0.2.
- The crosswalk is an aid for planning and audit preparation. It does not replace the standards and it is not a statement of conformity.

## Feedback

Corrections and suggestions are welcome through the Issues tab of this repository.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt this work with attribution.

## How to cite

Campos Marcelino, C. (2026). Integrated Control Crosswalk: ISO/IEC 27001, ISO/IEC 27701, ISO/IEC 42001, NIST CSF 2.0 and NIST AI RMF 1.0 (Version 0.1). GitHub. https://github.com/cassiodatacyber/integrated-control-crosswalk

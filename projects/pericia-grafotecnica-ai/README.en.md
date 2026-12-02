# Perícia Grafotécnica AI

### Forensic Handwriting Examination Support System

**Software Architecture and Engineering Case Study**

[Português](README.md) | [English](README.en.md)

`Java 21` `Spring Boot` `Angular 22` `TypeScript` `PostgreSQL` `Spring Security` `Flyway` `GitHub Actions`

**Role:** Founder, Owner, Software Architect and Full Stack Developer.

**Status:** Under development and technical validation.

**Production:** Not authorized — operational NO-GO.

**Source code:** Private.

## 1. Overview

Perícia Grafotécnica AI is an independent software engineering project focused on developing a platform to support forensic handwriting examination activities.

The project combines software architecture, specialized domain modeling, security engineering, document management, software quality and responsible artificial intelligence.

Its purpose is to develop technological tools that support forensic workflows while preserving the autonomy, responsibility and technical reasoning of the human examiner.

The application is not intended to replace forensic examiners or automatically determine the authorship, authenticity or falsity of documents and signatures.

## 2. Background and problem

Forensic handwriting examination involves document organization, observation, comparative analysis, technical record keeping, reasoning and report preparation.

Structuring these activities within a specialized platform presents engineering challenges involving document integrity, traceability, information security and the separation of observations, interpretations and conclusions.

The project aims to develop a solution that supports these workflows in an organized and technically controlled manner.

## 3. Solution objectives

- Support forensic case organization.
- Structure document management.
- Preserve material integrity and provenance.
- Support the recording of observations, measurements and analyses.
- Organize materials used in forensic reasoning.
- Support report preparation and review.
- Develop security, authorization and auditing mechanisms.
- Preserve human examiner decision-making autonomy.
- Investigate responsible applications of artificial intelligence.

## 4. My role and contributions

As the founder, owner, software architect and full-stack developer, I am responsible for the project's conception, technological direction and ongoing development.

My responsibilities encompass:

- Product conception and objective definition.
- Software architecture.
- Backend and frontend development.
- Specialized domain modeling.
- Data modeling and persistence.
- API development and component integration.
- Definition of security and document integrity requirements.
- Quality engineering and technical validation strategies.
- Governance and controlled software evolution.
- Evaluation of responsible artificial intelligence applications.
- Technical documentation and architectural decisions.

The project represents an independent software engineering initiative applied to a specialized domain.

## 5. Functional domains

| Domain | Purpose |
|---|---|
| Forensic case management | Organization of procedures and administrative information. |
| Document management | Material organization, preservation and provenance. |
| Handwriting examination | Support for recording observations, measurements and analyses. |
| Technical artifacts | Organization of materials used in forensic reasoning. |
| Reporting | Support for report preparation, review and document organization. |
| Identity and access | Control of access to functionality and information. |
| Auditing | Support for activity traceability. |
| Artificial intelligence | Investigation of assistive capabilities subject to validation. |

These domains represent the architectural and functional scope of the project at different stages of development and validation.

Their inclusion in this case study does not imply comprehensive operational validation.

## 6. Technology stack

### Backend

- Java 21.
- Spring Boot.
- Spring Web.
- Spring Data JPA.
- Bean Validation.
- Maven.

### Frontend

- Angular 22.
- TypeScript.
- RxJS.

### Persistence

- PostgreSQL.
- JPA.
- Flyway.

### Security and identity

- Spring Security.
- OAuth 2.0.
- JWT.
- Keycloak in a development environment.
- Backend for Frontend (BFF) in a laboratory context.

### Document processing and APIs

- Apache PDFBox.
- SpringDoc OpenAPI.

### Software quality

- JUnit.
- Testcontainers.
- Spring Security Test.
- Vitest.
- jsdom.

### Continuous integration

- GitHub Actions.
- Maven Wrapper.
- Node.js.
- npm.

These technologies constitute the project's development foundation. The presence of a technology does not imply operational integration approval or security certification.

## 7. Software architecture

The main backend adopts a modular monolith architecture, organizing responsibilities around business domains.

This approach aims to reduce initial coordination complexity, support transactional control and enable incremental application evolution.

```mermaid
flowchart TD
    P[Human forensic examiner] --> F[Angular interface]
    F --> B[Modular Spring Boot backend]
    B --> D[Forensic domains]
    B --> S[Security and auditing]
    B --> DB[(PostgreSQL)]
```

The diagram provides a simplified conceptual overview of the main architecture.

Identity and BFF integration components are also studied and developed within controlled laboratory contexts. These components are not presented as approved operational infrastructure.

## 8. Engineering challenges

### Specialized domain modeling

Representing forensic handwriting examination concepts while preserving distinctions between administrative information, documentary materials, technical observations and conclusions.

### Document integrity

Developing mechanisms intended to preserve original documents and support the traceability of derived materials.

### Security and authorization

Structuring identity, contextual access, least-privilege and accountability controls for information and functionality.

### Data consistency

Organizing transactional operations, relational persistence and controlled database evolution.

### Human reasoning

Organizing tools that support the recording of observations, measurements, interpretations and technical reasoning while preserving professional accountability.

### Controlled evolution

Incremental development supported by acceptance criteria, documented evidence and technical impediment assessment.

## 9. Architectural decisions

| Approach | Objective |
|---|---|
| Modular monolith | Organize responsibilities and reduce initial complexity. |
| Domain boundaries | Preserve separation between business responsibilities. |
| Relational persistence | Support data consistency and organization. |
| Versioned migrations | Control database schema evolution. |
| Contextual security | Restrict access according to applicable identity and authorization. |
| Document provenance | Preserve relationships between originals and derived materials. |
| Assistive AI | Preserve human technical authority. |
| Incremental validation | Assess software deliveries within controlled scopes. |

## 10. Responsible artificial intelligence

Artificial intelligence is considered a potentially assistive technology, subordinate to the analysis and decisions of the human forensic examiner.

The project establishes the following principles:

- Do not fabricate observations, measurements or evidence.
- Distinguish available information from assisted interpretation.
- Preserve the traceability of information used.
- Require human review of relevant assisted content.
- Do not automatically promote AI outputs to forensic conclusions.
- Preserve the ability to conduct essential activities manually.

```mermaid
flowchart TD
    E[Examination material] --> A[Experimental assistive AI]
    A --> R[Assisted draft]
    R --> H[Human technical review]
    H --> D{Human decision}
    D --> AC[Accept]
    D --> ED[Edit]
    D --> RE[Reject]
    AC --> V[Examiner-validated content]
    ED --> H
```

The diagram represents a future conceptual model for AI assistance and human review.

The strategy established for the initial professional release requires AI to remain disabled, prioritizing the consolidation and validation of human-led forensic workflows.

## 11. Software governance and quality

The project adopts a development approach guided by documentation, acceptance criteria, technical review and controlled delivery.

Engineering practices encompass:

- Architectural decision records.
- Incremental development.
- Unit testing.
- Database integration testing.
- Frontend testing.
- Authorization and negative-behavior scenarios.
- Workflow validation in controlled environments.
- Continuous integration.
- Evidence and impediment review.
- Human approval of relevant stages.

The continuous integration workflow includes backend and frontend tests and builds, including PostgreSQL integration tests.

Completion of isolated tests, synthetic validations or development activities does not automatically constitute production authorization.

## 12. Security and privacy

The project considers principles of least privilege, information protection, document integrity, traceability and secure-by-default design.

Security controls are developed and assessed within specific scopes, subject to applicable technical and operational validation.

This case study does not certify regulatory compliance, legal validity, comprehensive security effectiveness or suitability for real-world forensic use.

## 13. Current status and limitations

Perícia Grafotécnica AI remains under development and technical validation.

The project has an evolving software and technical documentation foundation, including components assessed through controlled and synthetic validation scenarios.

These results have defined scopes and do not constitute comprehensive product approval.

Production use remains expressly unauthorized.

Operational release depends on satisfying applicable technical and governance criteria, resolving relevant impediments and obtaining the corresponding human approval.

## 14. Intellectual property

Source code, proprietary mechanisms, internal governance documents, configurations and restricted technical evidence remain protected.

This case study is intended exclusively for professional and educational purposes.

Real forensic documents, personal information, credentials, proprietary algorithms and confidential information are not disclosed.

## 15. Case study author

**Wastênio da Silva Rocha**

Founder, Owner, Software Architect and Full Stack Developer of Perícia Grafotécnica AI.

Software Engineer | Java Developer | Full Stack Developer

[GitHub](https://github.com/wastenio) · [LinkedIn](https://www.linkedin.com/in/wastenio-da-silva-rocha)

[Back to portfolio](../../README.en.md)

---

**Disclaimer:** This document is a software engineering presentation. It does not constitute forensic validation, security certification, scientific validation or production authorization.

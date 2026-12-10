
# Destino Humboldt — Regenerative Tourism Platform

### Client Project | Full Stack Engineering | Spec-Driven Development

Destino Humboldt is a digital tourism platform developed by Kriterial SpA to promote the natural, cultural and tourism heritage of the Humboldt Archipelago and its surrounding territory in Chile.

The project originated from a client initiative supported by a prototyping fund through CEDUC UCN.

Through an incremental and specification-driven engineering approach, the initial prototype requirements evolved into a functional web platform available through a dedicated public domain.

**Role:** Founder of Kriterial SpA & Full Stack Software Developer  
**Development period:** 2026  
**Project type:** Commercial client project  
**Project status:** Functional MVP with published frontend  
**Source code:** Private

### [Visit Destino Humboldt](https://destinohumboldt.cl)

---

## Project Background

The client secured funding for the development of a digital prototype focused on regenerative tourism and territorial promotion.

Kriterial SpA was selected to provide software design and development services.

The engineering challenge was to transform the initial requirements into a functional digital experience while working within the constraints of a prototyping project.

Rather than limiting the delivery to a static visual prototype, I applied structured requirements analysis, spec-driven development and incremental implementation to deliver a functional web platform.

## Project Objectives

- Promote tourism experiences and local service providers.
- Highlight the natural and cultural heritage of the territory.
- Support regenerative and sustainable tourism initiatives.
- Provide accessible tourism information.
- Establish a technical foundation for future platform expansion.
- Deliver a responsive and functional digital experience.

---

## Technology Stack

### Frontend

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### Backend

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

### Infrastructure & Development

![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-131415?style=flat-square&logo=railway&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)

---

## Product Scope

### Tourism Experience

- Tourism destination presentation.
- Experience and service provider information.
- Seasonal tourism content.
- Natural and cultural heritage promotion.
- Territorial photography and editorial content.

### User Experience

- Responsive web interface.
- Mobile navigation.
- Visual identity adapted to the destination.
- WhatsApp and Instagram contact channels.
- Tourism-oriented navigation and content organization.

### Technical Foundation

- Next.js frontend application.
- NestJS backend foundation.
- REST API architecture.
- Relational database integration.
- Frontend automated testing.
- Cloud deployment workflows.
- Monorepository organization.

The backend and administrative capabilities are designed to support the platform's progressive evolution.

---

## High-Level Architecture

```mermaid
flowchart TD
    A[Visitors] --> B[Public Website]

    B --> C[Next.js / React / TypeScript]
    C --> D[Vercel]

    C -.->|REST API| E[NestJS Backend]
    E --> F[Railway]
    E -.-> G[MySQL / TypeORM]

    classDef frontend fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef backend fill:#be123c,color:#fff,stroke:#9f1239
    classDef infrastructure fill:#475569,color:#fff,stroke:#334155

    class B,C frontend
    class E backend
    class D,F,G infrastructure
```

This diagram represents a simplified architectural overview.

Dashed connections indicate integration areas whose complete production behavior is not asserted in this case study.

---

## Spec-Driven Development

A key engineering approach in Destino Humboldt was the application of Spec-Driven Development (SDD).

The project was organized around clearly defined requirements, technical planning and incremental implementation.

The development process emphasized:

- Client requirements analysis.
- Functional and technical specifications.
- Structured implementation planning.
- Incremental software development.
- Technical validation.
- AI-assisted engineering under human supervision.
- Version control and controlled changes.
- Continuous refinement based on project needs.

This approach supported efficient development while maintaining a structured technical foundation.

Internal specifications, proprietary development workflows and agent configurations remain confidential.

## Engineering Challenges

### From Prototype to Functional Platform

Transforming an initial prototyping initiative into a published digital experience with a dedicated domain.

### Requirements and Scope Management

Balancing client expectations, available resources, technical requirements and delivery constraints.

### Territorial User Experience

Creating an interface that reflects the destination's natural environment, cultural identity and tourism opportunities.

### Full Stack Architecture

Establishing frontend and backend foundations that support future development.

### Quality and Maintainability

Using structured specifications, typed development, automated testing and controlled version management.

---

## My Responsibilities

As the founder of Kriterial SpA and software developer responsible for the project, my work included:

- Client requirements analysis.
- Technical planning and architecture.
- Full-stack software development.
- Frontend implementation.
- Backend foundation development.
- Responsive interface implementation.
- Technical documentation.
- Spec-driven development.
- Automated testing and technical validation.
- Cloud deployment and domain coordination.
- Client communication and incremental delivery.

## Project Outcomes

- Transformation of an initial prototyping initiative into a functional web platform.
- Publication of a responsive tourism website.
- Establishment of a full-stack technical foundation.
- Integration of direct communication channels.
- Delivery of a digital experience aligned with territorial tourism objectives.
- Creation of a foundation for future functional expansion.

### Public Website

[https://destinohumboldt.cl](https://destinohumboldt.cl)

---

## About This Repository

This repository is a public technical case study created for professional portfolio purposes.

It presents selected information about the project's objectives, software architecture, engineering approach and delivery outcomes.

The original source code, client documentation, internal specifications and commercial information remain private.

## Credits

**Client initiative:** Destino Humboldt  
**Software development:** Kriterial SpA  
**Software developer:** Mauricio Espinosa  
**Project context:** Prototyping initiative supported through CEDUC UCN

All third-party content, photographs, branding and client materials remain subject to their respective ownership and usage rights.

---

## Author

**Mauricio Espinosa**

Software Engineer | Full Stack Developer  
Founder of Kriterial SpA

- [GitHub Profile](https://github.com/mauricioespinosafl)
- [GitLab Profile](https://gitlab.com/mauricioespinosafl)
- [Destino Humboldt](https://destinohumboldt.cl)

# Software Project Management Information System (SPMIS)

Requirements, data model and architecture documentation for a web-based software project management platform. This repository contains documentation only, there is no running application.

![Markdown](https://img.shields.io/badge/Markdown-000000?logo=markdown&logoColor=white)
![Mermaid](https://img.shields.io/badge/Mermaid-FF3670?logo=mermaid&logoColor=white)

![Logical architecture diagram of SPMIS: client layer, API gateway, microservices, external services and data layer](docs/screenshots/logical-architecture.png)

*Logical architecture (section 7.3).*

## Diagrams

The diagrams in this README are rendered from the Mermaid sources inside `doc/project-documentation.md` (sections 7.3 and 6.2). Section 7.4 also contains a deployment diagram, and section 8 contains ASCII sketches of the planned screens (these are text mockups, not screenshots of a working application).

![Entity relationship diagram of SPMIS with the Projects, Sprints, Tasks, Users, Teams and Comments entities](docs/screenshots/er-diagram.png)

*Entity relationship diagram (section 6.2).*

## Project Overview

This repository contains the comprehensive project documentation for a Software Project Management Information System - a web-based platform designed to streamline and enhance project management processes for software development teams.

## Documentation Structure

The complete project documentation is located in the `doc/` directory:

- **`doc/project-documentation.md`** - Main project documentation file containing all required sections

## Documentation Sections

The documentation includes all 10 required sections as specified in the assignment:

1. **Introduction** - Project purpose, scope, background, and stakeholders
2. **Terminology and Definitions** - Glossary, abbreviations, and standards
3. **Business Requirements and Context** - Problem description, business processes, and user needs
4. **Functional Requirements** - Use cases, functional description, and user roles
5. **Non-functional Requirements** - Performance, security, usability, and compatibility requirements
6. **Data Model** - Core data description, ER diagrams, and object relationships
7. **System Architecture** - Architectural principles, technologies, and deployment view
8. **User Interface and Prototypes** - Screen mockups and UX principles
9. **Risk Analysis** - Major risks and mitigation strategies
10. **Additional Documentation** - Constraints, integrations, and future plans

## Key Features of the System

- **Project Management**: Complete project lifecycle management
- **Task Management**: Agile task tracking with Kanban boards
- **Team Collaboration**: Real-time communication and file sharing
- **Sprint Management**: Scrum and Kanban methodology support
- **Reporting & Analytics**: Comprehensive dashboards and metrics
- **Integration Support**: Git, CI/CD, and third-party tool integrations

## Technology Stack

- **Backend**: Node.js, Express.js, PostgreSQL, Redis
- **Frontend**: React.js, TypeScript, Material-UI
- **Infrastructure**: Docker, Kubernetes, Cloud-native architecture
- **Security**: JWT authentication, OAuth 2.0, GDPR compliance

## Target Audience

- Small to medium-sized software development companies (10-100 employees)
- Freelance developers and small development teams
- Educational institutions teaching software project management
- Open-source project maintainers

## Document Information

- **Version**: 1.0
- **Last Updated**: 2024-01-15
- **Language**: English
- **Format**: Markdown

## Getting Started

To view the complete documentation, navigate to the `doc/` directory and open `project-documentation.md` in any Markdown viewer or text editor.

## Contact

For questions about this documentation or the project, please contact the project management team.

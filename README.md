# YETI Software Startup — Team 06

## Mission

Design, develop and publish a functional Progressive Web App on Microsoft Azure within a single Scrum Sprint.

## Team

| Scrum Accountability | Team Member |
|---|---|
| Product Owner | To be assigned |
| Scrum Master | To be assigned |
| Developer 01 | To be assigned |
| Developer 02 | To be assigned |
| Developer 03 | To be assigned |

## Product Vision

To be defined by the startup team.

## Product Name

To be defined by the startup team.

## Target Audience

To be defined by the startup team.

## Sprint Goal

Publish a functional Progressive Web App on Microsoft Azure and demonstrate its value in a three-minute startup pitch.

## Development Principles

- GitHub is our Single Source of Truth.
- Scrum is our development framework.
- Microsoft Azure is our cloud platform.
- Security and quality are shared responsibilities.
- Working software is our primary deliverable.
- The main branch represents our stable development baseline.

## Links

- [Central YETI LAB Guide](https://github.com/YETI-Azure-LAB/YETI-LAB-Guide)
- [YETI-StartUp-06 GitHub Project](https://github.com/orgs/YETI-Azure-LAB/projects/6)
- [Product Backlog / Issues](https://github.com/YETI-Azure-LAB/YETI-StartUp-06/issues)

## Three-Tier Architecture


```mermaid
flowchart LR
    User[Users] -->|HTTPS| Frontend[Frontend Tier: PWA / NGINX]
    Frontend -->|Internal API| Backend[Backend Tier: REST API]
    Backend -->|Internal database| Database[Database Tier: PostgreSQL]
```

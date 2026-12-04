# Justification for the Selected Architecture

## Selected Architecture

The Hostel Maintenance & Issue Ticketing System uses a **layered, component-oriented architecture** with independently deployable business services. It separates the presentation layer, API/security layer, core business services, data infrastructure, and external gateways.

## Rationale

### Separation of concerns and maintainability

Residents, wardens, and maintenance staff need different interfaces, but all use the same API layer. Keeping the interfaces, security mechanisms, business rules, persistence, and external integrations separate means that a change to one area—such as the dispatch workflow—has limited impact on the others. Each component can also be developed, tested, and maintained independently.

### Security and controlled access

The API Gateway and Authentication/RBAC Middleware provide a single controlled entry point to the system. They enforce HTTPS, JWT validation, rate limiting, and role-based permissions for residents, wardens, and maintenance staff. This protects ticket, room, and photo data while ensuring that each user can perform only authorised actions.

### Scalability and reliability

Ticket management, dispatch, SLA tracking, notifications, and media verification are separate components. Services with greater demand, such as ticket logging, photo uploads, and SLA timers, can be scaled without scaling the entire application. Redis/RabbitMQ also allows escalation and notification jobs to be processed asynchronously, so external messaging delays do not block normal user requests.

### Support for functional requirements

The components map directly to the major system requirements:

- Ticket Management Service supports issue logging, categorisation, validation, and lifecycle tracking.
- Dispatch & Assignment Service supports warden triage and skill-based technician allocation.
- Geo-Tag & Media Verification Service validates proof-of-work photographs and location metadata.
- SLA Tracking & Escalation Engine detects overdue high-priority issues and triggers escalation.
- Closure & Verification Service supports resident sign-off and ticket reopening.

### Suitable data management and external integration

A relational database maintains consistent transactional records for tickets, users, assignments, and audit trails. Object storage is appropriate for large issue and proof-of-work images. The SMS/email and GIS gateways are isolated from core business logic, allowing providers to be replaced or new integrations to be added with minimal changes to the application.

## Conclusion

This architecture is appropriate for a secure, maintainable, and scalable hostel-maintenance ticketing platform. It supports the required workflows and non-functional needs while allowing individual services and external providers to evolve independently.

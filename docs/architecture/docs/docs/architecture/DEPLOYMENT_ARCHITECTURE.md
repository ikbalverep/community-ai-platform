
# Deployment Architecture

## 1. Purpose

This document defines how the Community AI Platform is developed, tested, operated and deployed.

The deployment architecture must support:

- Local development.
- Reproducible development environments.
- Secure testing.
- Future self-hosting.
- Optional cloud deployment.
- Portability between hosting environments.
- Cost control.
- Data ownership and privacy.
- Incremental scaling.

No hosting provider or paid infrastructure is selected by default.

## 2. Deployment Principles

The platform follows these principles:

1. Local-first development whenever practical.
2. Open-source technologies where suitable.
3. No mandatory dependency on a single cloud provider.
4. No paid services without explicit approval.
5. No automatic public deployment.
6. Secure configuration and secret management.
7. Reproducible builds and environments.
8. Data portability and exportability.
9. Separate development, testing and production environments.
10. Infrastructure must be documented and version-controlled.

## 3. Initial Development Environment

### Primary development hardware

Initial development target:

- Apple Mac mini M4.
- Apple Silicon ARM64 architecture.
- macOS host system.
- Available storage and memory must be monitored.

### Linux development environment

A Debian ARM64 environment can be used through UTM.

The Linux environment should support:

- Python.
- Node.js.
- Git.
- PostgreSQL.
- Development tools.
- Automated tests.
- Optional container tooling.

The exact division between native macOS development and Debian development will be evaluated before implementation.

### Alternative development environment

GitHub Codespaces may be used when local development is impractical.

It is an optional environment, not a mandatory platform dependency.

Its available resources, free quotas and costs must be checked before use.

## 4. Environment Separation

The platform must distinguish three environments.

### Development

Purpose:

- Implementing features.
- Testing integrations.
- Running local services.
- Debugging.
- Experimenting with models and plugins.

Development data must not contain unnecessary real personal data.

### Testing

Purpose:

- Automated tests.
- Integration tests.
- Security tests.
- Performance tests.
- Compatibility checks.
- Database migration verification.

Testing should use controlled test data.

### Production

Purpose:

- Operating the actual platform.
- Hosting users and communities.
- Managing real media and user data.
- Running approved AI services.

Production must be isolated from development and testing.

## 5. Application Deployment Structure

The initial architecture is a modular monolith.

The application should initially run as a manageable set of components:

- Frontend application.
- Backend API.
- PostgreSQL database.
- Media storage adapter.
- Background task processing.
- AI integration layer.

Heavy processing components may later become independent services when justified.

Examples:

- Video processing.
- AI inference.
- Media analysis.
- Large-scale indexing.
- Workflow execution.

Service separation must be based on measurable technical requirements, not unnecessary complexity.

## 6. Containerization

Docker-compatible containers may be used to make environments reproducible.

Potential components:

- Frontend container.
- Backend container.
- PostgreSQL container.
- Background worker container.
- Optional supporting services.

Containerization must remain optional where native installation is more practical.

The project must not depend on proprietary container hosting.

## 7. Infrastructure Portability

The application must avoid unnecessary provider lock-in.

Requirements:

- Standard HTTP APIs.
- PostgreSQL-compatible database access.
- S3-compatible storage abstraction where appropriate.
- Environment-based configuration.
- Portable database migrations.
- Documented installation procedures.
- Version-controlled infrastructure configuration.

Provider-specific features must be isolated behind adapters.

## 8. Configuration and Secrets

Sensitive configuration must never be committed to GitHub.

Examples:

- API keys.
- Database passwords.
- Authentication secrets.
- OAuth credentials.
- Encryption keys.
- Storage access credentials.

Requirements:

- Environment variables or secure secret storage.
- Separate secrets for each environment.
- No secrets embedded in frontend source code.
- No secrets in logs.
- `.env.example` may contain placeholders only.
- `.env` files must be excluded through `.gitignore`.

## 9. Database and Storage Deployment

PostgreSQL is the planned primary database.

The database architecture must support:

- Schema migrations.
- Backups.
- Recovery.
- Data export.
- Access control.
- Index management.
- Vector search extensions where supported.

Media storage must be independent of the application server.

The storage adapter should allow changing providers without redesigning the entire application.

Database files and media files require separate backup strategies.

## 10. Backup and Recovery

The platform must provide a documented backup strategy.

Backup scope:

- Database.
- Uploaded media.
- User-generated content.
- Application configuration.
- Important metadata.
- Workflow definitions.
- Model and plugin configuration.

Requirements:

- Scheduled backups when production is introduced.
- Encrypted backup storage.
- Recovery testing.
- Retention policies.
- Protection against accidental deletion.
- Export and restore procedures.

A backup is not considered reliable until restoration has been tested.

## 11. CI and Quality Control

A continuous integration pipeline may be introduced through GitHub Actions or another suitable system.

Checks should include:

- Dependency installation.
- Code formatting.
- Static analysis.
- Type checking.
- Unit tests.
- Integration tests.
- Security and dependency checks.
- Build verification.

No deployment should occur automatically without an explicitly approved deployment policy.

## 12. Deployment Process

The intended deployment process is:

1. Implement changes in a development environment.
2. Run automated tests.
3. Review changes.
4. Verify security and configuration.
5. Build the application.
6. Test the build in an isolated environment.
7. Create a backup before production changes.
8. Obtain explicit deployment approval.
9. Deploy.
10. Verify application health.
11. Monitor errors and performance.
12. Maintain a rollback procedure.

Destructive database migrations require additional review.

## 13. Cost Management

The initial development phase should avoid unnecessary infrastructure expenses.

Cost categories to evaluate:

- Hosting.
- Storage.
- Database services.
- AI inference.
- External APIs.
- Domain names.
- Bandwidth.
- Backups.
- Monitoring.

Rules:

- Prefer free and open-source solutions where practical.
- Respect official free-tier limits.
- Never bypass quotas or payment restrictions.
- Monitor resource consumption.
- Require approval before introducing paid services.
- Keep optional integrations replaceable.

## 14. Scaling Strategy

Scaling should happen incrementally.

### Stage 1 — Local development

- Single developer environment.
- Local database.
- Local application services.
- Basic automated testing.

### Stage 2 — Stable testing environment

- Reproducible setup.
- Isolated test data.
- Integration testing.
- Backup and recovery tests.

### Stage 3 — Initial production

- Secure hosting.
- Persistent database.
- Media storage.
- Monitoring.
- Backup procedures.
- Controlled deployment.

### Stage 4 — Horizontal scaling

Only when justified:

- Separate background workers.
- Dedicated media processing.
- Dedicated AI inference.
- Caching.
- Distributed task processing.
- Additional application instances.

## 15. Monitoring and Operations

The platform should eventually provide:

- Application health checks.
- Error tracking.
- Structured logs.
- Resource monitoring.
- Database monitoring.
- Background task monitoring.
- Storage usage monitoring.
- AI usage and quota monitoring.
- Security event logging.

Monitoring must avoid collecting unnecessary personal information.

## 16. Open Decisions

The following decisions remain open until the relevant implementation phase:

- Native macOS versus Debian-based development.
- Docker or native service installation.
- Local PostgreSQL installation strategy.
- Production hosting provider.
- Media storage provider.
- Backup destination.
- Monitoring stack.
- CI provider.
- Deployment automation.
- Domain and network configuration.

Decisions must be documented with technical, financial, security and licensing considerations.

## 17. Acceptance Criteria

The deployment architecture is considered ready for implementation planning when:

- Development, testing and production are clearly separated.
- The local development environment is documented.
- Deployment does not require a specific cloud provider.
- Secrets are handled securely.
- Database and media backups are planned.
- Recovery procedures are defined.
- Costs and free-tier restrictions are considered.
- Deployment requires explicit approval.
- The application can be moved between suitable environments.

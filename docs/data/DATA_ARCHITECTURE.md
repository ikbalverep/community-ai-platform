
# Data Architecture

## 1. Purpose

The platform uses a unified, modular data architecture.

All modules share consistent identifiers, access permissions, metadata standards and data lifecycle rules.

## 2. Core Database

Initial target: PostgreSQL.

Extensions and capabilities:
- pgvector for vector embeddings and similarity search.
- PostgreSQL Full-Text Search.
- JSONB for flexible metadata.
- Relational constraints and indexes.
- Database migrations and version control.

## 3. Main Data Domains

### Users and Identity
- User profiles
- Authentication references
- Roles and permissions
- Privacy settings
- Consent records

### Social Network
- Posts
- Comments
- Reactions
- Followers
- Messages
- Notifications

### Media
- Universal media IDs
- Media metadata
- File references
- Technical properties
- Tags and descriptions
- Licenses and provenance

### Communities
- Groups
- Memberships
- Roles
- Shared collections
- Community annotations

### AI and Intelligence
- AI tasks
- Model references
- Analysis results
- Embeddings
- Confidence scores
- Model versions
- Processing history

### Recommendations
- User-controlled interest profiles
- Recommendation signals
- Ranking results
- Feedback
- Diversity and repetition controls

### Safety and Moderation
- User reports
- Moderation cases
- Review decisions
- Appeals
- Audit records

### Trend Intelligence
- Topics
- Hashtags
- Time-series observations
- Trend measurements
- Forecasts and confidence levels

## 4. Media Storage

Large binary files must not be stored directly in ordinary relational database records.

Use an object storage abstraction for:
- Images
- Videos
- Audio
- Documents
- Thumbnails
- Generated media
- Derived processing files

The exact storage provider remains OPEN pending cost, privacy, licensing and performance evaluation.

## 5. Unified Media Identity

Every media object receives one stable universal media ID.

Posts, collections, communities, search results and AI workflows reference this ID instead of creating unnecessary duplicate media records.

Original files, derivatives, metadata and analysis results must remain traceable.

## 6. Data Relationships

- Users own or are associated with authorized resources.
- Posts can reference multiple media objects.
- Collections reference media objects.
- Communities can contain posts and shared collections.
- AI analyses reference their input media and model version.
- Recommendations reference their underlying signals.
- Moderation records reference the relevant content and review process.

All relationships must enforce authorization and visibility rules.

## 7. Data Lifecycle

Every data domain must define:
- Ownership
- Access permissions
- Purpose of processing
- Retention period
- Deletion rules
- Export options
- Backup requirements

Private content must not become publicly searchable without authorization.

## 8. AI Data Governance

- Uploading media does not automatically grant permission for model training.
- Training consent must be explicit and separately recorded.
- Model, dataset and content provenance must be maintained.
- Licenses and usage restrictions must be respected.
- AI-generated and AI-modified content should be identifiable.

## 9. Privacy and Security

- Least-privilege access.
- Encryption in transit and at rest where supported.
- Secure handling of credentials and API keys.
- Separation of public, private and restricted data.
- Audit logs for sensitive operations.
- User-controlled export and deletion processes.

## 10. Backups and Recovery

The system must support:
- Automated database backups.
- Object storage backups.
- Recovery testing.
- Backup retention policies.
- Documented disaster recovery procedures.

## 11. Open Architecture Decisions

The following decisions require further research:

- OPEN: Final database configuration.
- OPEN: Object storage provider.
- OPEN: Local versus cloud storage strategy.
- OPEN: Backup provider and retention periods.
- OPEN: Data partitioning and scaling strategy.
- OPEN: Search infrastructure beyond PostgreSQL.
- OPEN: GDPR-compliant deletion and retention implementation.

No paid infrastructure may be selected without explicit approval.

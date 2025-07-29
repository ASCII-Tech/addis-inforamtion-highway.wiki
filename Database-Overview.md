System Internals: Database & Interaction Models

Version: 1.0
Audience: Developers, Architects, and Technical Stakeholders

1. Introduction

This document provides a detailed technical breakdown of the Trust Broker's data layer. It is divided into two parts:

The Database Model: A static description of all data entities, their fields, and their relationships. This represents the "nouns" of our system—the things we store.

The Interaction Models: A dynamic description of how the database state changes during key system workflows. This represents the "verbs" of our system—how data is created and manipulated over time.

A thorough understanding of both is essential for building, maintaining, and integrating with the platform.

2. The Database Model

The schema is the blueprint of our system. It is designed to be normalized, secure, and supportive of the "Trust Broker" architecture.

Core RBAC & Onboarding Models

These models define the participants and the rules of the ecosystem.

Model: Institution

Represents a participating organization (e.g., a bank, an employer).

Field Name	Type	Description / Purpose
id	String (CUID)	Primary key.
name	String	The public name of the institution.
roleId	String	Foreign key to the Role table. Defines the institution's capabilities.
clientId	String	The public API key used for authentication with the Broker.
clientSecretHash	String	A securely hashed version of the client secret. Never store in plaintext.
publicKey	String	The institution's public key. Used to verify signatures. Critical for end-to-end trust.
apiEndpoint	String	The public URL where this institution can be contacted directly by other authorized institutions for data transfer.
users	InstitutionUser[]	Relation: A list of all user accounts associated with this institution for dashboard access.
relationshipsProposed	Relationship[]	Relation: A list of all data-sharing rules this institution has proposed.
Model: Role

A category or type of institution (e.g., "Bank", "Government Agency").

Field Name	Type	Description / Purpose
id	String (CUID)	Primary key.
name	String	The unique name of the role (e.g., "Employer").
description	String	A brief explanation of the role's purpose in the ecosystem.
Model: Relationship

The "Rulebook." Defines which roles can request specific data from other roles.

Field Name	Type	Description / Purpose
id	String (CUID)	Primary key.
requesterRoleId	String	Foreign key to the Role that is making the request.
providerRoleId	String	Foreign key to the Role that is providing the data.
dataSchemaId	String	Foreign key to the DataSchema that can be exchanged.
status	RelationshipStatus	The state of the rule: PENDING, ACTIVE, REJECTED, REVOKED. A rule is only enforced when ACTIVE.
proposedByInstitutionId	String	Foreign key to the Institution that initiated this rule proposal. Provides a clear audit trail.
Model: InstitutionUser

A user account for an individual at an institution, used to access the Partner Dashboard.

Field Name	Type	Description / Purpose
id	String (CUID)	Primary key.
email	String	The user's login email address.
hashedPassword	String	The user's securely hashed password.
institutionId	String	Foreign key to the Institution this user belongs to.
role	InstitutionUserRole	Permissions within the dashboard: ADMIN (can manage rules/users) or MEMBER (view-only).
Transactional & User Data Models

These models are created and updated during the live operation of the platform.

Model: User

Represents the end-user who owns the data.

Field Name	Type	Description / Purpose
id	String (CUID)	Primary key.
externalId	String	The user's identifier in the provider's system. Critically, this model contains no other PII to protect privacy.
Model: DataSchema

A definition of a specific, versioned piece of shareable data.

Field Name	Type	Description / Purpose
id	String	Primary key.
schemaId	String	The unique, human-readable ID of the schema (e.g., "salary_v1").
description	String	A detailed description of the data this schema represents.
Model: DataRequest

The transactional log of a single data-sharing event from initiation to completion.

Field Name	Type	Description / Purpose
id	String (CUID)	Primary key.
requesterId	String	Foreign key to the Institution that initiated the request.
providerId	String	Foreign key to the Institution that is expected to provide the data.
dataOwnerId	String	Foreign key to the User who owns the data.
dataSchemaId	String	Foreign key to the DataSchema being requested.
status	DataRequestStatus	The current state of the request (e.g., AWAITING_CONSENT, APPROVED).
consentTokenJti	String	The unique ID (JTI claim) from the user's signed JWT. This is the cryptographic proof of consent. Prevents replay attacks.
expiresAt	DateTime	The timestamp when the request will automatically expire if not completed.
failureReason	String	An optional field to log why a request failed.
3. The Interaction Models

This section describes how the database models change during the two most critical system workflows.

Interaction 1: The "Digital Handshake" (Relationship Lifecycle)

This workflow describes how two institutions agree on a data-sharing rule using the self-service Partner Dashboard.

Visual Flow:

Generated mermaid
sequenceDiagram
    participant RequesterAdmin as Requester Admin
    participant Dashboard as Partner Dashboard
    participant BrokerAPI as Trust Broker API
    participant ProviderAdmin as Provider Admin

    RequesterAdmin->>Dashboard: 1. Proposes new connection
    Dashboard->>BrokerAPI: POST /v1/relationships
    
    Note over BrokerAPI, ProviderAdmin: Provider is notified
    
    ProviderAdmin->>Dashboard: 2. Approves connection request
    Dashboard->>BrokerAPI: PATCH /v1/relationships/{id}/approve


Database State Changes:

Step #	Action	Triggering API Call	Database Changes
1	Requester Proposes Rule	POST /v1/relationships	CREATE a new record in the Relationship table with:<br>- status = PENDING<br>- proposedByInstitutionId = ID of the requester
2	Provider Approves Rule	PATCH /v1/relationships/{id}/approve	UPDATE the existing Relationship record where id matches:<br>- Set status = ACTIVE
-	(Alternate) Provider Rejects	PATCH /v1/relationships/{id}/reject	UPDATE the existing Relationship record where id matches:<br>- Set status = REJECTED
Interaction 2: The User-Consented Data Request Lifecycle

This is the primary transactional workflow of the platform.

Visual Flow:

Generated mermaid
sequenceDiagram
    participant Requester as Requester App
    participant BrokerAPI as Trust Broker API
    participant UserWallet as User's Wallet App
    participant Provider as Provider App

    Requester->>BrokerAPI: 1. Initiate Request
    BrokerAPI->>UserWallet: 2. Request Consent
    UserWallet->>BrokerAPI: 3. Submit Consent
    BrokerAPI-->>Requester: 4. Notify of Approval
    Requester->>Provider: 5. Direct Data Transfer
    Requester->>BrokerAPI: 6. Mark as Complete
IGNORE_WHEN_COPYING_START
content_copy
download
Use code with caution.
Mermaid
IGNORE_WHEN_COPYING_END

Database State Changes:

Step #	Action	Triggering API Call	Database Changes
1	Requester Initiates Request	POST /v1/data-requests	CREATE a new record in the DataRequest table with:<br>- All foreign keys (requesterId, providerId, etc.) populated.<br>- status = INITIATED (or AWAITING_CONSENT after validation)
2	Broker Notifies User	(Internal Logic)	UPDATE the DataRequest record:<br>- Set status = AWAITING_CONSENT
3	User Provides Consent	POST /v1/data-requests/{id}/consent	UPDATE the DataRequest record:<br>- Verify the JWT, then...<br>- Set status = APPROVED<br>- Set consentTokenJti = The unique JTI claim from the JWT
4	Broker Notifies Requester	(Internal Logic via Webhook/Polling)	SELECT the DataRequest record and its related Institution (provider) to get the apiEndpoint to send to the Requester.
5	Direct Data Transfer	(Requester calls Provider's API)	No changes to the Broker's database. This is the key to our architecture. The data transfer happens off-platform.
6	Requester Marks Complete	PATCH /v1/data-requests/{id}/complete	UPDATE the DataRequest record:<br>- Set status = COMPLETED
-	(Alternate) User Denies	(User action in Wallet)	UPDATE the DataRequest record:<br>- Set status = DENIED
-	(Alternate) Request Expires	(Scheduled job / Cron)	UPDATE any DataRequest where expiresAt < now():<br>- Set status = EXPIRED
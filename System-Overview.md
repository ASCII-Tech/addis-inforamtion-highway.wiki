# Project Trust Broker: System Architecture & API Documentation

**Version:** 1.0
**Last Updated:** [Date]

## 1. Core Philosophy & Overview

Project Trust Broker is a decentralized identity and data-sharing platform. It enables institutions to request and receive user data from other institutions in a secure, scalable, and legally compliant manner.

The core architectural principle is to act as a **Trust Broker, not a Data Proxy**. Our system **never** sees, processes, or stores the user's raw, sensitive data (e.g., salary, health records). Instead, we orchestrate the connection by verifying three things:

1.  **The Rule:** Is the requesting institution *allowed* to ask for this type of data from the providing institution? (Role-Based Access Control).
2.  **The Consent:** Has the data's owner (the end-user) given explicit, cryptographic consent for this specific transaction?
3.  **The Identity:** Are all parties (Requester, Provider, User) who they claim to be?

This approach shifts liability away from the central platform, empowers the user, and creates a highly scalable and resilient ecosystem.

## 2. System Architecture & Components

The system is comprised of four key components:

1.  **The Trust Broker (Our Platform):** The central API service that manages roles, rules, and validates user consent.
2.  **Institutions (Partners):** The Requesters (e.g., banks) and Providers (e.g., employers) of data. They interact with our API and each other.
3.  **The User & Wallet App:** The end-user who owns the data. They authorize every transaction via a secure mobile application (the "Wallet").
4.  **The Partner Dashboard:** A web interface we provide for institutions to manage their API credentials and propose/approve data-sharing relationships with other partners.

### High-Level Flow Diagrams (Mermaid)

*You can paste this code directly into a GitHub `.md` file to render the diagrams.*

#### Flow 1: The "Digital Handshake" (Self-Service Relationship Setup)

```mermaid
sequenceDiagram
    participant RequesterAdmin as Requester Admin
    participant Dashboard as Partner Dashboard
    participant BrokerAPI as Trust Broker API
    participant ProviderAdmin as Provider Admin

    RequesterAdmin->>Dashboard: Logs in, navigates to "Create Connection"
    Dashboard->>BrokerAPI: POST /v1/relationships (status: PENDING)
    BrokerAPI-->>Dashboard: 201 Created (Relationship ID)
    
    Note over BrokerAPI, ProviderAdmin: Provider is notified of pending request
    
    ProviderAdmin->>Dashboard: Logs in, sees pending request
    Dashboard->>BrokerAPI: PATCH /v1/relationships/{id}/approve
    BrokerAPI-->>Dashboard: 200 OK (status: ACTIVE)
    
    Note over RequesterAdmin, ProviderAdmin: The rule is now active.
```

#### Flow 2: The User-Consented Data Request

```mermaid
sequenceDiagram
    participant Requester as Requester App
    participant BrokerAPI as Trust Broker API
    participant UserWallet as User's Wallet App
    participant Provider as Provider App

    Requester->>BrokerAPI: 1. POST /v1/data-requests (Initiate)
    BrokerAPI->>UserWallet: 2. Push Notification: "Approve/Deny?"
    
    UserWallet->>BrokerAPI: 3. POST /v1/data-requests/{id}/consent (with signed JWT)
    BrokerAPI-->>Requester: 4. Notifies Requester (Webhook/Polling)
    
    Note over Requester, Provider: Data flows directly, bypassing the Broker
    Requester->>Provider: 5. Direct API Call (with auth token from Broker)
    Provider-->>Requester: 6. Returns user data directly
    
    Requester->>BrokerAPI: 7. PATCH /v1/data-requests/{id}/complete (Optional)
```

## 3. API Reference

All endpoints are prefixed with `/v1`. The base URL is `https://api.trustbroker.com`.

### 3.1 Authentication

Authentication is performed using the OAuth 2.0 Client Credentials flow. Each institution is issued a `clientId` and `clientSecret` from the Partner Dashboard.

#### `POST /auth/token`

Exchanges your institution's credentials for a short-lived bearer token.

-   **Request Body:** `application/x-www-form-urlencoded`
    -   `grant_type`: "client_credentials"
    -   `client_id`: "your_client_id"
    -   `client_secret`: "your_client_secret"
-   **Success Response (200 OK):**
    ```json
    {
      "access_token": "ey...",
      "token_type": "Bearer",
      "expires_in": 3600
    }
    ```

### 3.2 Relationship Management API (for Partner Dashboard)

These endpoints allow institutions to manage the "Rulebook." All requests must include the `Authorization: Bearer <token>` header.

#### `POST /relationships`

Propose a new data-sharing relationship.

-   **Description:** An institution proposes that it should be allowed to request a certain type of data from institutions of another role.
-   **Request Body:**
    ```json
    {
      "providerRoleId": "role_id_of_employer", // e.g., The Role ID for "Employer"
      "dataSchemaId": "schema_id_for_salary_v1" // The Schema ID for "salary_v1"
    }
    ```
-   **Success Response (201 Created):** The full relationship object with `status: "PENDING"`.

#### `GET /relationships`

List all relationships relevant to your institution (proposed, incoming, active).

-   **Query Parameters:**
    -   `status` (optional): `PENDING`, `ACTIVE`, `REJECTED`
-   **Success Response (200 OK):** An array of relationship objects.

#### `PATCH /relationships/{id}/approve`

Approve a pending relationship request made by another institution.

-   **Description:** Must be called by an institution whose role matches the `providerRoleId` of the relationship.
-   **Request Body:** (empty)
-   **Success Response (200 OK):** The full relationship object with `status: "ACTIVE"`.

### 3.3 Data Request API (Transactional Flow)

These endpoints manage the lifecycle of a single data request.

#### `POST /data-requests`

Initiate a request for data about a specific user.

-   **Description:** The first step in the data flow. This validates the rule and triggers the consent request to the user.
-   **Request Body:**
    ```json
    {
      "ownerExternalId": "abebe_fayda_id", // The user's ID known by the Provider
      "schemaId": "salary_v1", // The unique ID of the data schema being requested
      "expiresInSeconds": 600 // Optional: How long the user has to approve
    }
    ```
-   **Success Response (202 Accepted):**
    ```json
    {
      "dataRequestId": "req_cuid_12345",
      "status": "AWAITING_CONSENT",
      "expiresAt": "2023-10-27T10:10:00Z"
    }
    ```

#### `POST /data-requests/{id}/consent`

Submit the user's signed consent token.

-   **Description:** This endpoint is called by the User's Wallet App after they approve the request.
-   **Request Body:**
    ```json
    {
      "consentToken": "ey..." // The signed JWT from the user's wallet
    }
    ```
-   **Success Response (200 OK):**
    ```json
    {
      "status": "APPROVED",
      "instructions": {
        "providerEndpoint": "https://api.ethio_telecom.et/data",
        "authTokenForProvider": "broker_generated_token_for_direct_call"
      }
    }
    ```
-   **Error Responses:**
    -   `401 Unauthorized`: JWT signature is invalid.
    -   `409 Conflict`: Consent already submitted or token `jti` has been used.

#### The User Consent Token (JWT)

This is a standard JSON Web Token signed by the user's private key, stored securely in their wallet app. It **must** contain the following claims:

-   `iss`: The user's unique identifier (`ownerExternalId`).
-   `sub`: The `dataRequestId` this consent is for.
-   `aud`: The audience, which is the `clientId` of the Requester.
-   `jti`: A unique token identifier to prevent replay attacks.
-   `exp`: A short expiration timestamp.
-   `schemaId`: The specific schema ID being approved (e.g., "salary_v1").

## 4. Internal Functions & Services

Our Trust Broker platform is built on a service-oriented architecture. Key internal functions include:

-   **Auth Service:** Manages institution `clientId` and `clientSecret` validation and issues bearer tokens.
-   **RBAC Service:** The core logic engine. When a data request is initiated, this service checks the `Relationship` table to see if a rule with `status: ACTIVE` exists for the given Requester role, Provider role, and Data Schema.
-   **Request Orchestration Service:** A state machine that manages the lifecycle of a `DataRequest` object, moving it between statuses (`AWAITING_CONSENT`, `APPROVED`, etc.).
-   **Notification Service:** Responsible for sending push notifications and/or webhooks to the User Wallet App and partner systems.
-   **JWT Service:** Verifies the signature and claims of incoming User Consent Tokens and generates the `authTokenForProvider` for direct communication.

## 5. Onboarding & Getting Started

Follow these steps to integrate your institution with the Trust Broker platform:

1.  **Register:** Contact us to have your `Institution` and an initial `ADMIN` user created in our system.
2.  **Get Credentials:** Log in to the Partner Dashboard to generate a `clientId` and `clientSecret`.
3.  **Configure Endpoints:** In the dashboard, submit your public-facing `apiEndpoint` where other institutions can securely call you to retrieve data.
4.  **Build a Wrapper Function:** Implement the logic in your application to call our Data Request API. This function should be able to:
    -   Initiate a data request.
    -   Receive notification of user approval.
    -   Make a direct, authorized API call to the Provider's endpoint.
5.  **Propose Connections:** Use the Partner Dashboard to find other institutions and propose data-sharing relationships. You cannot request data until a relationship is `ACTIVE`.
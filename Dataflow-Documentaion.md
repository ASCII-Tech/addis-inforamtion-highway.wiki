Of course. This data flow documentation, complete with use case diagrams, will serve as the master guide for how information moves through your platform. It clearly illustrates the "Trust Broker" model in action.

The documentation is written in Markdown and uses the Mermaid syntax for diagrams, which renders perfectly on GitHub and can be easily exported.

---

# System Data Flow Documentation

**Version:** 1.0
**Audience:** Developers, Architects, Product Managers, and Integration Partners

## 1. Introduction & Core Principles

This document outlines the end-to-end data flow for the Trust Broker platform. Our architecture is founded on a principle of **Zero Data Liability**. The Trust Broker service **never** sees, touches, or stores the end-user's sensitive personal data. It acts as a secure coordinator, orchestrating a "digital handshake" based on pre-approved rules and real-time user consent.

### Key Actors in the Flow

*   **Requester:** An institution that wants to receive data (e.g., a Bank).
*   **Provider:** An institution that holds the data and can provide it (e.g., an Employer).
*   **User (via Wallet App):** The individual who owns the data and has the sole authority to approve its transfer.
*   **Trust Broker:** Our central platform, which manages rules, identities, and consent verification.

### Diagram Legend

The following diagrams use these conventions:

```mermaid
graph TD
    subgraph Legend
        direction LR
        A[Actor / System]
        B{Data / Payload}
        C(("External<br>Data Flow"))
    end
```
*   **Rectangle:** An actor or system component.
*   **Diamond:** A data packet or payload being transferred.
*   **Dashed Circle:** Represents a flow that happens *outside* the Trust Broker's direct control.

---

## 2. Use Case 1: The "Happy Path" - A Successful Data Request

This is the primary operational flow of the system. It details how a Requester gets user-consented data from a Provider.

### Data Flow Diagram

```mermaid
sequenceDiagram
    participant Requester as Requester App
    participant Broker as Trust Broker API
    participant UserWallet as User's Wallet App
    participant Provider as Provider App

    rect rgb(200, 220, 255)
        Requester->>Broker: 1. Initiate Request <br> {ownerExternalId, schemaId}
    end
    
    Broker-->>UserWallet: 2. Notification <br> "Approve/Deny request?"
    
    rect rgb(200, 255, 220)
        UserWallet->>Broker: 3. Submit Consent <br> {consentToken (JWT)}
    end
    
    rect rgb(200, 255, 220)
        Broker-->>Requester: 4. Approval & Instructions <br> {providerEndpoint, authToken}
    end

    Note right of Requester: The Trust Broker's job is now done.<br>The following data flow is direct.

    rect rgb(255, 220, 220)
        Requester->>+Provider: 5. Direct API Call <br> (Header: Authorization: Bearer {authToken})
        Provider-->>-Requester: 6. Returns Raw User Data <br> {e.g., salary, address}
    end
```

### Detailed Step-by-Step Breakdown

| Step | Actor      | Action & Endpoint                           | Data Payload / Key Information                                                                               | System Impact (in Trust Broker DB)                                                              |
| :--: | ---------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| **1**  | Requester  | `POST /v1/data-requests`                    | `{ "ownerExternalId": "abebe_fayda_id", "schemaId": "salary_v1" }`                                           | `CREATE` a new `DataRequest` record. After rule validation, set `status` to `AWAITING_CONSENT`.    |
| **2**  | Broker     | Sends Push Notification                     | A user-friendly message: "Awash Bank is requesting your Proof of Income."                                  | `UPDATE`s the `DataRequest`'s `status` to `AWAITING_CONSENT` if it wasn't already.                    |
| **3**  | User Wallet| `POST /v1/data-requests/{id}/consent`       | `{ "consentToken": "signed.jwt.from.user" }`                                                               | `UPDATE`s the `DataRequest` `status` to `APPROVED` and stores the unique `consentTokenJti`.      |
| **4**  | Broker     | Notifies Requester (e.g., via webhook)        | `{ "status": "approved", "providerEndpoint": "...", "authTokenForProvider": "..." }`                         | `SELECT` query to retrieve the Provider's `apiEndpoint` from the `Institution` table.               |
| **5**  | Requester  | Direct API call to Provider's endpoint    | The `authTokenForProvider` is included in the `Authorization` header.                                      | **None.** This interaction does not involve the Broker's systems.                                   |
| **6**  | Provider   | Returns data directly to the Requester    | The raw, sensitive user data (e.g., `{ "salary": 5000, "currency": "ETB" }`).                              | **None.** The sensitive data never flows through the Broker's servers.                              |

---

## 3. Use Case 2: The "Digital Handshake" - Rule Creation

This flow describes how two institutions create a standing rule that allows future data requests to be made. This is typically done via the Partner Dashboard.

### Data Flow Diagram

```mermaid
sequenceDiagram
    participant RequesterAdmin as Requester Admin
    participant Dashboard as Partner Dashboard
    participant Broker as Trust Broker API
    participant ProviderAdmin as Provider Admin

    rect rgb(200, 220, 255)
        RequesterAdmin->>Dashboard: 1. Proposes New Connection
        Dashboard->>Broker: POST /v1/relationships <br> {providerRoleId, dataSchemaId}
    end

    Broker-->>ProviderAdmin: 2. Notification <br> "You have a new connection request"

    rect rgb(200, 255, 220)
        ProviderAdmin->>Dashboard: 3. Approves Connection
        Dashboard->>Broker: PATCH /v1/relationships/{id}/approve
    end
```

### Detailed Step-by-Step Breakdown

| Step | Actor          | Action & Endpoint                     | Data Payload / Key Information                                       | System Impact (in Trust Broker DB)                                                                   |
| :--: | -------------- | ------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **1**  | Requester Admin| `POST /v1/relationships`                | `{ "providerRoleId": "role_employer", "dataSchemaId": "schema_salary_v1" }` | `CREATE` a new `Relationship` record. Set `status` to `PENDING`.                                       |
| **2**  | Broker         | Notifies relevant Provider Admins     | Details of the proposal: "Awash Bank wants to be able to request 'salary_v1' data." | **None.** This is an external notification action (e.g., email, dashboard alert).                    |
| **3**  | Provider Admin | `PATCH /v1/relationships/{id}/approve`  | (Empty body)                                                         | `UPDATE`s the `Relationship` record where `id` matches. Sets `status` from `PENDING` to `ACTIVE`. |

---

## 4. Alternate & Error Flows

The system is designed to gracefully handle non-happy paths.

*   **User Denies Request:** If the user selects "Deny" in their Wallet App, the app calls a `POST /v1/data-requests/{id}/deny` endpoint. The Broker updates the `DataRequest` `status` to `DENIED` and notifies the Requester.
*   **Request Expires:** A scheduled job on the Broker's server periodically checks for requests where `expiresAt` < `now()`. It updates the `status` of any such `DataRequest` to `EXPIRED` and notifies the Requester.
*   **"Digital Handshake" Rejected:** If a Provider Admin rejects a connection proposal, they trigger an API call that updates the `Relationship` `status` to `REJECTED`. The rule is not created.
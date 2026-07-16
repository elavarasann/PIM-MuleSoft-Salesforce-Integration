# Akeneo to Salesforce Product Integration

This technical proof of concept (POC) synchronizes products from a local Akeneo PIM installation to Salesforce `Product2` using MuleSoft. It demonstrates authentication, REST API consumption, DataWeave transformation, Salesforce upsert, pagination, incremental synchronization, Object Store watermarking, and scheduled execution.

## Architecture

```mermaid
flowchart LR
    subgraph AK["Akeneo PIM - Source System"]
        direction TB
        A1["Akeneo Docker<br/>localhost:8082"]
        A2["OAuth Token API<br/>/api/oauth/v1/token"]
        A3["Products UUID API<br/>/api/rest/v1/products-uuid"]
        A4["Search Filter<br/>updated &gt; last checkpoint"]
        A1 --> A2
        A1 --> A3
        A4 -.-> A3
    end

    subgraph MU["MuleSoft Integration Layer - Runtime 4.11.6 / Java 17"]
        direction TB
        M1{"Synchronization trigger"}
        M2["Manual page<br/>POST /sync/products"]
        M3["Full catalogue<br/>POST /sync/all-products"]
        M4["Incremental<br/>POST /sync/updated-products"]
        M5["Scheduled run<br/>Every 15 minutes"]
        M6["HTTP Connector<br/>Authenticate and retrieve"]
        M7["Pagination Controller<br/>Count items and calculate pages<br/>100 records per page"]
        M8["DataWeave Mapping<br/>UUID, code, name,<br/>description, active status"]
        M9["Salesforce Connector<br/>OAuth Client Credentials"]
        M10["Object Store Watermark<br/>Last successful UTC timestamp"]

        M1 --> M2
        M1 --> M3
        M1 --> M4
        M1 --> M5
        M2 --> M6
        M3 --> M6
        M4 --> M6
        M5 --> M10 --> M4
        M6 --> M7 --> M8 --> M9
    end

    subgraph SF["Salesforce - Target System"]
        direction TB
        S1["External Client App<br/>Client Credentials Flow"]
        S2["Product2 Upsert"]
        S3{"Akeneo_UUID__c exists?"}
        S4["Update existing Product2"]
        S5["Create new Product2"]
        S6["Mapped fields<br/>ProductCode, Name,<br/>Description, IsActive"]

        S1 --> S2 --> S3
        S3 -->|"Yes"| S4
        S3 -->|"No"| S5
        S4 --> S6
        S5 --> S6
    end

    A2 -->|"Bearer access token"| M6
    M6 -->|"Authorized GET + search parameters"| A3
    A3 -->|"Paginated JSON response"| M7
    M9 -->|"OAuth + upsert batches"| S1
    S6 -.->|"Result / error metadata"| M9
    M5 -.->|"Read and update after success"| M10

    classDef source fill:#7b1fa2,color:#fff,stroke:#4a0072,stroke-width:2px;
    classDef mule fill:#00a2df,color:#fff,stroke:#006b94,stroke-width:2px;
    classDef process fill:#ffb300,color:#111,stroke:#b27b00,stroke-width:2px;
    classDef target fill:#1798c1,color:#fff,stroke:#0b6380,stroke-width:2px;
    classDef store fill:#6a1b9a,color:#fff,stroke:#38006b,stroke-width:2px;
    class A1,A2,A3,A4 source;
    class M1,M2,M3,M4,M5,M6,M9 mule;
    class M7,M8 process;
    class M10 store;
    class S1,S2,S3,S4,S5,S6 target;
```

MuleSoft acts as the integration layer. It authenticates with both systems, retrieves Akeneo products, transforms their fields, and upserts Salesforce Product records.

## Technology

- Akeneo PIM running locally in Docker
- Mule Runtime 4.11.6
- Java 17
- Mule HTTP Connector 1.11.3
- Mule Salesforce Connector 11.5.0
- Mule Object Store Connector 1.3.0
- Salesforce External Client App using OAuth Client Credentials
- DataWeave for transformation

## Local URLs

| Service | URL |
|---|---|
| Akeneo | `http://localhost:8082` |
| Mule health check | `http://localhost:8081/health` |
| Public Akeneo/ngrok domain | `https://adapted-helped-oarfish.ngrok-free.app` |

The Mule-to-Akeneo connection currently uses local HTTP because both applications run on the same development machine. Production deployments should use HTTPS.

## Salesforce Configuration

### External Client App

The Salesforce connection uses OAuth Client Credentials.

Required configuration:

- Enable Client Credentials Flow
- OAuth scope: `Manage user data via APIs (api)`
- App authorization: admin-approved users are pre-authorized
- Run As user: an active internal Salesforce user with the required API and Product permissions
- Selected profile: `System Administrator` for this POC environment

Do not commit the Consumer Key or Consumer Secret.

### Product External ID

A custom field was created on Salesforce Product (`Product2`):

| Setting | Value |
|---|---|
| Label | Akeneo UUID |
| API name | `Akeneo_UUID__c` |
| Type | Text (36) |
| External ID | Enabled |
| Unique | Enabled |

This field provides idempotency. Re-running a synchronization updates an existing Salesforce Product instead of creating a duplicate.

## Product Field Mapping

| Akeneo | Salesforce `Product2` |
|---|---|
| `uuid` | `Akeneo_UUID__c` |
| `identifier` | `ProductCode` |
| `values.name[0].data` | `Name` |
| `values.description[0].data` | `Description` |
| `enabled` | `IsActive` |

When an Akeneo identifier or name is missing, the mapping falls back to the product UUID.

## DataWeave

DataWeave is MuleSoft's transformation language. The mappings are embedded in:

```text
src/main/mule/akeneo-salesforce-integration.xml
```

Example:

```dataweave
output application/java
---
products map (product) -> {
    Akeneo_UUID__c: product.uuid,
    ProductCode: product.identifier default product.uuid,
    Name: ((product.values.name default [])[0].data
        default product.identifier
        default product.uuid),
    Description: ((product.values.description default [])[0].data default null),
    IsActive: product.enabled default false
}
```

`application/java` means that DataWeave produces Java-compatible objects for the Salesforce connector. No custom Java code is required.

## Available Endpoints

### Health Check

```powershell
curl.exe -i "http://localhost:8081/health"
```

### Read Akeneo Products

```powershell
curl.exe -i "http://localhost:8081/akeneo/products?limit=1"
```

### Read Salesforce Products

```powershell
curl.exe -i "http://localhost:8081/salesforce/products"
```

### Synchronize One Page

```powershell
curl.exe -i -X POST "http://localhost:8081/sync/products?limit=10&page=1"
```

This endpoint is useful for controlled testing and troubleshooting.

### Synchronize the Full Catalogue

```powershell
curl.exe -i -X POST "http://localhost:8081/sync/all-products"
```

The flow requests the Akeneo product count, calculates the number of pages, processes 100 products per page, and upserts every page into Salesforce.

Example verified result:

```json
{
  "status": "completed",
  "totalProducts": 1239,
  "totalPages": 13,
  "pageSize": 100,
  "processed": 1239
}
```

### Synchronize Products Updated Since a Timestamp

Akeneo timestamps are interpreted using the Akeneo server time zone. The local Akeneo responses use UTC.

```powershell
curl.exe -i -X POST "http://localhost:8081/sync/updated-products?since=2026-07-16%2000:00:00"
```

Example verified result after changing three products:

```json
{
  "status": "completed",
  "since": "2026-07-16 00:00:00",
  "matchingProducts": 3,
  "totalPages": 1,
  "processed": 3
}
```

## Automatic Incremental Synchronization

A Mule scheduler runs every 15 minutes.

```mermaid
flowchart TD
    S(["Scheduler<br/>Every 15 minutes"]) --> T["Capture UTC run-start time"]
    T --> O["Object Store<br/>Read last successful checkpoint"]
    O --> A["Akeneo API<br/>Filter: updated &gt; checkpoint"]
    A --> Q{"Updated products found?"}
    Q -->|"No"| K["Save new checkpoint"]
    Q -->|"Yes"| P["Paginate updated products"]
    P --> W["DataWeave mapping"]
    W --> U["Salesforce Product2 upsert"]
    U --> M{"More pages?"}
    M -->|"Yes"| P
    M -->|"No"| K
    K --> L(["Log successful completion"])

    U -.->|"Failure"| R["Keep previous checkpoint<br/>Changes are retried next run"]

    classDef event fill:#263238,color:#fff,stroke:#000,stroke-width:2px;
    classDef store fill:#6a1b9a,color:#fff,stroke:#38006b,stroke-width:2px;
    classDef api fill:#00897b,color:#fff,stroke:#005b4f,stroke-width:2px;
    classDef mule fill:#00a2df,color:#fff,stroke:#006b94,stroke-width:2px;
    classDef decision fill:#ffb300,color:#111,stroke:#b27b00,stroke-width:2px;
    classDef failure fill:#c62828,color:#fff,stroke:#8e0000,stroke-width:2px;
    class S,L event;
    class O,K store;
    class A,U api;
    class T,P,W mule;
    class Q,M decision;
    class R failure;
```

The Object Store checkpoint key is:

```text
akeneo.products.lastSuccessfulSync
```

The scheduler uses `disallowConcurrentExecution="true"` so a second run cannot begin while the previous run is still active.

The first scheduled execution starts approximately one minute after application deployment. Subsequent executions run every 15 minutes. Mule must remain running for the scheduler to execute.

Successful scheduled runs write a message similar to this in the Mule terminal:

```text
Scheduled product sync completed
```

## Starting and Stopping Mule

In VS Code:

1. Press `Ctrl+Shift+P`.
2. Select **MuleSoft: Run Mule Application**.
3. Wait for `STATUS: DEPLOYED`.

To stop Mule, focus the Mule terminal and press `Ctrl+C`. If Windows asks `Terminate batch job (Y/N)?`, enter `Y`.

Use a second terminal for test commands so the Mule process remains active.

## Configuration Files

Local connection properties are stored under:

```text
src/main/resources/
```

The project loads:

- `local.properties`
- `salesforce.properties`
- `salesforce-oauth.properties`

These files are intentionally excluded by `.gitignore` because they can contain credentials. Create and populate them locally; never commit real secrets.

Recommended future improvement: use Mule Secure Configuration Properties or an external secret manager.

## Git Safety

The following local or sensitive content is ignored:

- `local.properties`
- `salesforce.properties`
- `salesforce-oauth.properties`
- `target/`
- `.mule/`
- `.tooling-project`

Always verify ignored files before committing:

```powershell
git status --short --ignored
```

## Current Behavior and Limitations

- Akeneo is the source of truth for synchronized product fields.
- A deleted Salesforce Product can be recreated during a later Akeneo synchronization.
- Disabling an Akeneo product maps to `Product2.IsActive = false`.
- Hard-deleted Akeneo products are not returned by the normal updated-products API and need a separate deletion strategy.
- Only the currently mapped fields are synchronized.
- The local Object Store checkpoint can be lost if local Mule runtime data is deleted or the application is deployed to a different runtime.
- Production deployments should add structured error handling, retry policy, monitoring, secure properties, and HTTPS.

## Suggested Production Enhancements

1. Move secrets to secure properties or a secret manager.
2. Add per-record error logging and retry handling.
3. Add alerting for failed scheduled runs.
4. Define a product deletion/deactivation policy.
5. Add MUnit automated tests.
6. Deploy Mule to an always-running managed environment.
7. Add CI/CD validation and deployment.

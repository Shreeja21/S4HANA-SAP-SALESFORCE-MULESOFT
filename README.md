# SAP S/4HANA → Salesforce Order Integration (MuleSoft, API-led)

An end-to-end integration built with **MuleSoft (Mule 4)** that reads product master data from the **SAP S/4HANA Cloud API** and creates or updates **Orders in Salesforce**, using **API-led connectivity** (System, Process and Experience layers).

> Originally presented at **Sivarforce Chapter 2**, El Salvador's Salesforce community, in the talk *"Del ERP al cliente: automatización de extremo a extremo con MuleSoft"*.

---

## The business problem

Many companies keep products and orders in their **ERP (SAP)** while their sales team works in **Salesforce (CRM)**. Without an integration, someone has to copy data between both systems by hand, which is slow and error-prone. This project automates that flow: a product in SAP becomes an Order in Salesforce with one API call.

## Architecture

```mermaid
flowchart LR
    C[Client / App] -->|GET /process-order| E[Experience API]
    E -->|GET /api/process/Orders| P[Process API]
    P -->|GET /api/erp/Products| S[System API]
    S -->|OData V2 + APIKey| SAP[(SAP S/4HANA Cloud<br/>Product Master API)]
    P -->|SOQL: find Account| SF[(Salesforce)]
    P -->|Upsert Order by External ID| SF
```

| Layer | Flow | Responsibility |
|---|---|---|
| **System API** | `s4hana-products-system` | The only piece that "speaks SAP". Calls the S/4HANA Product Master OData API, decompresses the gzip response and maps SAP fields to a **canonical product model**. |
| **Process API** | `order-process-api` | Business logic. Gets the product from the System API, finds the customer Account in Salesforce and **upserts** the Order. |
| **Experience API** | `experience-api` | Entry point for consumers (an app, a portal). Receives the request and returns the result. |

**Why API-led?** Each layer can change independently. When SAP decommissioned the ES5 demo system this project originally used, **only the System API had to change**. The Process and Experience layers stayed the same, because they depend on the canonical model, not on SAP.

## Tech stack

- **MuleSoft Mule 4** runtime 4.12 (Java 17), Anypoint Studio
- **DataWeave 2.0** transformations
- **HTTP Connector** (OData V2 calls to SAP)
- **Compression Module** 2.2.9 (gzip decompression)
- **Salesforce Connector** 10.22 (SOQL query + upsert)
- **SAP S/4HANA Cloud** Product Master API (`API_PRODUCT_SRV`) via SAP Business Accelerator Hub
- **Salesforce** custom fields and permission set deployed with **Salesforce CLI** (`/salesforce`)

## Data mapping

| SAP S/4HANA (`A_Product`) | Canonical model | Salesforce `Order` |
|---|---|---|
| `Product` | `ProductID` | `External_Order_Number__c` (`<id>-S4H`), `Name` (`S4H-<id>`) |
| `to_Description` (EN) | `Name` | `Description__c` |
| `ProductGroup` | `Category` | `Category__c` |
| `GrossWeight` | `WeightMeasure` | `Weight__c` |
| `WeightUnit` | `DimUnit` | `Dimensions_Unit__c` |

## Engineering decisions worth noting

- **Idempotent writes:** Orders are **upserted** using `External_Order_Number__c` (External ID, unique). Sending the same product twice updates the Order instead of duplicating it.
- **No hardcoded org IDs:** the customer Account is looked up with SOQL at runtime, so the app works in any org.
- **gzip responses:** the SAP API Hub always returns gzip-compressed bodies, even when asked not to (`Accept-Encoding: identity`). A decompression step runs before DataWeave parses the JSON.
- **Server-side filtering:** the System API filters in SAP with OData `$filter` instead of loading all products into memory.
- **No secrets in the repo:** credentials and the API key are passed as runtime properties, never committed.

## Run it locally

### 1. Salesforce setup
```bash
cd salesforce
sf org login web --alias myorg
sf project deploy start --source-dir force-app --target-org myorg
sf org assign permset --name Order_Integration_Fields --target-org myorg
```
Then, in Salesforce:
- **Setup → User Interface →** enable **"Enable SOAP API login()"** (disabled by default in new orgs).
- Give your user the **"Use Any API"** system permission via a permission set (Login History shows *"SOAP Login requires the Use Any API Auth user permission"* if it's missing).
- Create at least one **Account**.

### 2. SAP API key
Create a free account at [api.sap.com](https://api.sap.com), open **Product Master (A2X)** and copy your key from **Show API Key**.

### 3. Run in Anypoint Studio
Import the project and add these **VM arguments** in *Run Configurations*:
```
-M-Dsalesforce.username=YOUR_USER -M-Dsalesforce.password=YOUR_PASSWORD -M-Dsalesforce.securityToken=YOUR_TOKEN -M-Derp.apiKey=YOUR_SAP_API_KEY
```

### 4. Test
```bash
# System API only (SAP)
curl "http://localhost:8081/api/erp/Products?productId=68"

# End to end (SAP → Salesforce)
curl "http://localhost:8081/process-order?productId=68"
```
Expected response:
```json
{
  "accountId": "001...",
  "results": [{ "id": "801...", "success": true, "statusCode": null, "message": null }]
}
```

## Roadmap (v2)

- [ ] **POST** for order creation and a **RAML** spec per layer
- [ ] Deploy each layer as a **separate application** on CloudHub 2.0
- [ ] **OAuth 2.0 JWT Bearer** for Salesforce (SOAP `login()` is being retired in Summer '27)
- [ ] **Secure Properties** (encrypted config) instead of runtime arguments
- [ ] Price and supplier data from the S/4HANA pricing and business partner APIs
- [ ] Inventory validation before creating the Order (order management flow)
- [ ] Proper HTTP status codes and error propagation in the System API
- [ ] **MUnit** test suite

## Author

**Jessica Zavaleta**: Salesforce Developer & Architect · MuleSoft Certified Developer · Agentforce Specialist

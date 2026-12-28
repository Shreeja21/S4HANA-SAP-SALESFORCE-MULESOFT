<<<<<<< HEAD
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
=======
# SAP S/4HANA – Salesforce Integration Using MuleSoft

**An Enterprise API-Led Integration Project**

![SAP](https://img.shields.io/badge/SAP-S%2F4HANA-0FA6D6?style=flat&logo=sap&logoColor=white)
![Salesforce](https://img.shields.io/badge/Salesforce-CRM-00A1E0?style=flat&logo=salesforce&logoColor=white)
![MuleSoft](https://img.shields.io/badge/MuleSoft-API%20Integration-00A0DF?style=flat)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Database-4479A1?style=flat&logo=mysql&logoColor=white)

## Project Overview

This project explores enterprise application integration between **SAP S/4HANA and Salesforce CRM using MuleSoft and API-led connectivity**.

Many organizations use SAP to manage enterprise operations, including product management, inventory, and sales orders, while Salesforce manages customer relationships, accounts, and sales activities. When these systems operate independently, organizations can experience data duplication, inconsistent records, manual data entry, and delays in business processes.

The objective of this project is to design an integration workflow that enables SAP product and business data to be exchanged with Salesforce through REST APIs, structured data transformations, and centralized integration logic.

The project focuses on improving data consistency, reducing manual intervention, and supporting seamless information exchange between ERP and CRM systems.

## Business Objectives

- Integrate SAP S/4HANA product information with Salesforce CRM.
- Automate the exchange of product and order-related information.
- Maintain consistent customer and product records across systems.
- Implement data mapping and transformation between different formats.
- Identify duplicate records and data inconsistencies.
- Improve integration reliability through validation and error handling.
- Support enterprise reporting and business process visibility.

## System Architecture

The proposed architecture follows MuleSoft's API-led connectivity approach, consisting of three layers.

### 1. System API

Responsible for communicating with SAP S/4HANA.

Responsibilities:
- Retrieve product master information.
- Connect to SAP OData services.
- Extract relevant product attributes.
- Transform SAP responses into standardized data structures.

### 2. Process API

Responsible for business logic and orchestration.

Responsibilities:
- Process product and order information.
- Apply business validation rules.
- Match customer account information.
- Transform and prepare data for Salesforce.
- Handle integration exceptions and duplicate records.

### 3. Experience API

Provides an interface for external applications and consumers.

Responsibilities:
- Expose integration endpoints.
- Receive incoming requests.
- Invoke process-level workflows.
- Return structured responses and integration results.

### Integration Flow

```text
       SAP S/4HANA
             |
             | OData / REST API
             |
             v
       System API
             |
             v
       Process API
             |
       Data Mapping
       Validation
       Transformation
             |
             v
      Experience API
             |
             v
        Salesforce
             |
       Customer Accounts
       Product Information
       Sales Orders
```

## Technology Stack

| Technology | Purpose |
|---|---|
| SAP S/4HANA | Enterprise Resource Planning |
| SAP MM / SD | Procurement, inventory and sales processes |
| Salesforce CRM | Customer and sales management |
| MuleSoft Anypoint Platform | Enterprise application integration |
| REST APIs | System-to-system communication |
| OData | SAP data access |
| DataWeave | Data transformation |
| XML / JSON | Data exchange formats |
| Python | Data validation and reconciliation utilities |
| SQL | Data analysis and validation |
| Postman | API testing |

## Key Functional Modules

### 1. SAP Product Data Integration
- Retrieve product master records from SAP.
- Extract product descriptions, categories, and measurement details.
- Transform SAP data into a standardized format.
- Prepare records for Salesforce processing.

### 2. Salesforce Customer and Order Management
- Retrieve customer account information.
- Match customer records using business identifiers.
- Process order-related information.
- Support Salesforce record creation and updates.

### 3. Data Transformation and Mapping

Convert SAP source fields into a standardized integration model before sending information to Salesforce.

Example mapping:

| SAP Field | Canonical Field | Salesforce Field |
|---|---|---|
| Product | ProductID | External reference |
| Product Description | ProductName | Description |
| Product Group | Category | Category |
| Gross Weight | Weight | Weight |
| Weight Unit | WeightUnit | Weight Unit |

### 4. Data Validation and Reconciliation
- Identify missing or invalid records.
- Detect duplicate customer and product information.
- Compare source and destination records.
- Generate reconciliation results.
- Maintain error logs for unsuccessful transactions.

### 5. API Testing and Error Handling
- Validate API requests and responses.
- Test successful and unsuccessful integration scenarios.
- Handle missing fields and invalid data.
- Monitor integration failures.
- Maintain structured error responses.

## Project Structure

```text
S4HANA-SAP-SALESFORCE-MULESOFT/
│
├── docs/
│   ├── architecture.md
│   ├── business-requirements.md
│   └── data-mapping.md
│
├── api-specifications/
│   ├── system-api.raml
│   ├── process-api.raml
│   └── experience-api.raml
│
├── data/
│   ├── sap-products.json
│   ├── salesforce-accounts.json
│   └── sample-orders.json
│
├── transformations/
│   └── product-mapping.dwl
│
├── scripts/
│   ├── data_validation.py
│   └── reconciliation.py
│
├── tests/
│   └── test_scenarios.md
│
├── .gitignore
└── README.md
```

*Note: This is the intended project structure. Add each file as its corresponding implementation is developed.*

## Implementation Roadmap

- [ ] Define business requirements and integration use cases.
- [ ] Design the SAP–Salesforce integration architecture.
- [ ] Configure SAP S/4HANA API connectivity.
- [ ] Develop System API for SAP product information.
- [ ] Develop Process API for integration orchestration.
- [ ] Configure Salesforce connectivity.
- [ ] Implement DataWeave transformations.
- [ ] Implement customer and product validation.
- [ ] Develop order synchronization workflows.
- [ ] Perform API testing using Postman.
- [ ] Implement error handling and reconciliation.
- [ ] Document functional and technical test scenarios.

## Testing Scenarios

| Test Scenario | Expected Result |
|---|---|
| Valid SAP product record | Successfully transformed |
| Missing product identifier | Validation error |
| Existing Salesforce record | Update existing record |
| New Salesforce record | Create new record |
| Duplicate source record | Duplicate detection |
| Invalid API response | Error handling |
| Missing customer account | Business validation error |

## Security Considerations

- Store credentials outside source code.
- Use secure API authentication.
- Avoid committing access tokens and sensitive information.
- Apply appropriate access permissions.
- Validate incoming API requests.
- Maintain integration logs without exposing sensitive customer information.

## Expected Business Benefits

- Reduced manual data entry between ERP and CRM systems.
- Improved customer and product data consistency.
- Better visibility into sales and order-related information.
- Reduced duplicate records and reconciliation effort.
- More maintainable integration architecture.
- Improved cross-functional business process coordination.

## Learning Outcomes

This project provides practical exposure to:

- SAP S/4HANA enterprise business processes.
- SAP MM and SD integration scenarios.
- Salesforce CRM data management.
- MuleSoft API-led connectivity.
- REST API and OData integration.
- Data mapping and transformation.
- SQL-based data validation.
- Enterprise integration testing.
- Functional requirements and technical documentation.

## References

- [SAP S/4HANA](https://www.sap.com/products/erp/s4hana.html)
- [Salesforce Developer Documentation](https://developer.salesforce.com/docs)
- [MuleSoft Documentation](https://docs.mulesoft.com/)
- [MuleSoft Accelerator for SAP](https://anypoint.mulesoft.com/exchange/org.mule.examples/mulesoft-accelerator-for-sap/)
- [Original Integration Reference](https://github.com/jessmzp/sap-s4hana-salesforce-mulesoft)

---

**Author:** Shreeja Gudiseva

**GitHub:** [Shreeja21](https://github.com/Shreeja21)

**Project Type:** Enterprise Application Integration | SAP | Salesforce | MuleSoft
>>>>>>> 750199c5c4f4a0dfab03801f397fa9ae28614a33

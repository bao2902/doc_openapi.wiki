# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/07de6cf7-2ea1-4776-b112-05e0022a9021" />

# Concepts

## Node.js

Node.js is an open-source, cross-platform JavaScript runtime environment that executes JavaScript code outside of a web browser. Built on Google Chrome's V8 JavaScript engine, it enables developers to use JavaScript for server-side scripting, building web APIs, backend services, and command-line interfaces (CLIs).

**npm**

npm (Node Package Manager) is the default package manager and official software registry for Node.js. It consists of two primary components: an online repository (registry) for sharing open-source JavaScript code and a command-line interface (CLI) tool for installing and managing project dependencies.

## Redocly

Redocly is a developer platform and tool ecosystem designed for building, managing, linting, and publishing API documentation based on OpenAPI (formerly Swagger) specifications.
* It is best known for providing fast, modern API documentation rendering tools and powerful CLI utilities that automate API governance in CI/CD pipelines.

**Redocly CLI**

Redocly CLI is an open-source, command-line interface tool designed to build, validate, format, and manage OpenAPI specifications (both OpenAPI 2.0/Swagger and OpenAPI 3.x).
* It serves as the developer-facing powerhouse of the Redocly ecosystem, enabling teams to adopt an API-as-Code workflow by managing API contracts directly inside Git repositories alongside application source code.

**redocly lint**

redocly lint is the command in the Redocly CLI used to perform static code analysis and quality validation on OpenAPI specifications (both OpenAPI 2.0/Swagger and OpenAPI 3.x).
* Just as tools like ESLint or Pylint validate programming code, redocly lint validates your API definition files to catch syntax errors, broken schema references, missing documentation, and structural flaws.

**redocly preview**

redocly preview is a built-in alias command in the Redocly CLI designed to launch an interactive, live-reloading preview server for your API documentation directly in your web browser.

**redocly build-docs**

redocly build-docs is the command in the Redocly CLI used to render and package an OpenAPI specification into a standalone, production-ready static HTML documentation site.
* Where preview-docs runs a temporary local server for editing, build-docs generates static assets ready to be deployed to production.

## OpenAPI Specification (OAS)

OpenAPI Specification (OAS)—formerly known as the Swagger Specification—is an open-source, vendor-neutral framework for describing and defining RESTful APIs.
* Written in either YAML or JSON, an OpenAPI file serves as a machine-readable, human-readable contract that details every aspect of an API without requiring access to the underlying backend source code.

# Prerequisites

## Install NodeJS and Redocly CLI

**Download and install NodeJS**

* https://nodejs.org/en/download
* "C:\Users\baovietnguyen\Downloads\node-v24.19.0-x64.msi"

**Check NodeJS and Node Package Manager version**
```ps
# Check NodeJS version
node -v
v24.19.0

# Change the script execution policy only for the current PowerShell session (process) to RemoteSigned
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process

# Check Node Package Manager version
npm -v
11.17.0
```

**Install Redocly CLI**

```ps
# Install Redocly CLI
npm install -g @redocly/cli
added 1 package in 14s
npm notice
npm notice New major version of npm available! 11.17.0 -> 12.0.2
npm notice Changelog: https://github.com/npm/cli/releases/tag/v12.0.2
npm notice To update run: npm install -g npm@12.0.2
npm notice

# Check redocly version
redocly --version
2.47.0
```

## Create SQL Server table
```sql
CREATE TABLE dim_customer (
    -- Surrogate and Natural Keys
    customer_key         BIGINT NOT NULL PRIMARY KEY,  -- Auto-increment / hash surrogate key
    customer_id          VARCHAR(64) NOT NULL,         -- Source system natural key (e.g., UUID or CRM ID)
    
    -- Demographics & Profile Attributes
    first_name           VARCHAR(100),
    last_name            VARCHAR(100),
    full_name            VARCHAR(200),                 -- Pre-concatenated for analytical UI speed
    email                VARCHAR(255),
    phone_number         VARCHAR(50),
    gender               VARCHAR(20),
    date_of_birth        DATE,
    customer_segment     VARCHAR(50),                  -- e.g., 'Retail', 'SMB', 'Enterprise'
    loyalty_tier         VARCHAR(50),                  -- e.g., 'Bronze', 'Silver', 'Gold'
    
    -- Address Attributes (Denormalized into dimension)
    address_line_1       VARCHAR(255),
    address_line_2       VARCHAR(255),
    city                 VARCHAR(100),
    state_province       VARCHAR(100),
    postal_code          VARCHAR(20),
    country              VARCHAR(100),
    
    -- Behavioral & Lifecycle Metadata
    registration_date    DATE,
    acquisition_channel  VARCHAR(100),                 -- e.g., 'Organic', 'Google Ads', 'Referral'
    is_active_account    BIT DEFAULT 1,
    
    -- SCD Type 2 Metadata Columns
    effective_start_date DATETIME2 NOT NULL,
    effective_end_date   DATETIME2,
    is_current           BIT NOT NULL DEFAULT 1,
    version_number       INT NOT NULL DEFAULT 1
);
```
## Create SQL Server procedure

> migrations\sqlserver\usp_GetCustomerDetails.sql

```sql
CREATE OR ALTER PROCEDURE dbo.usp_GetCustomerDetails
    @CustomerID           VARCHAR(64) = NULL,   -- Operational Natural Key (e.g., 'CUST-00001')
    @CustomerKey          BIGINT      = NULL,   -- Specific DW Surrogate Key (e.g., 10001)
    @AsOfDate             DATETIME2   = NULL,   -- Point-in-time lookup (Defaults to current version if NULL)
    @IncludeHistory       BIT         = 0       -- Set to 1 to return all historical SCD Type 2 versions
AS
BEGIN
    SET NOCOUNT ON;

    -- Guard clause: Ensure at least one search key is provided
    IF @CustomerID IS NULL AND @CustomerKey IS NULL
    BEGIN
        RAISERROR('You must provide either @CustomerID or @CustomerKey.', 16, 1);
        RETURN;
    END;

    -- Scenario 1: Fetch exact record by Surrogate Key (Direct primary key lookup)
    IF @CustomerKey IS NOT NULL
    BEGIN
        SELECT 
            customer_key,
            customer_id,
            first_name,
            last_name,
            full_name,
            email,
            phone_number,
            gender,
            date_of_birth,
            customer_segment,
            loyalty_tier,
            address_line_1,
            address_line_2,
            city,
            state_province,
            postal_code,
            country,
            registration_date,
            acquisition_channel,
            is_active_account,
            effective_start_date,
            effective_end_date,
            is_current,
            version_number
        FROM dbo.dim_customer
        WHERE customer_key = @CustomerKey;

        RETURN;
    END;

    -- Scenario 2: Fetch all SCD Type 2 historical versions for a Natural Key
    IF @IncludeHistory = 1
    BEGIN
        SELECT 
            customer_key,
            customer_id,
            first_name,
            last_name,
            full_name,
            email,
            phone_number,
            gender,
            date_of_birth,
            customer_segment,
            loyalty_tier,
            address_line_1,
            address_line_2,
            city,
            state_province,
            postal_code,
            country,
            registration_date,
            acquisition_channel,
            is_active_account,
            effective_start_date,
            effective_end_date,
            is_current,
            version_number
        FROM dbo.dim_customer
        WHERE customer_id = @CustomerID
        ORDER BY version_number ASC;

        RETURN;
    END;

    -- Scenario 3: Point-In-Time (PIT) or Current State Lookup by Natural Key
    -- If @AsOfDate is NULL, defaults to GETUTCDATE() to pull the active (is_current = 1) profile
    DECLARE @TargetDate DATETIME2 = ISNULL(@AsOfDate, SYSUTCDATETIME());

    SELECT TOP (1)
        customer_key,
        customer_id,
        first_name,
        last_name,
        full_name,
        email,
        phone_number,
        gender,
        date_of_birth,
        customer_segment,
        loyalty_tier,
        address_line_1,
        address_line_2,
        city,
        state_province,
        postal_code,
        country,
        registration_date,
        acquisition_channel,
        is_active_account,
        effective_start_date,
        effective_end_date,
        is_current,
        version_number
    FROM dbo.dim_customer
    WHERE customer_id = @CustomerID
      AND @TargetDate >= effective_start_date
      AND @TargetDate < effective_end_date
    ORDER BY version_number DESC;
END;
GO
```

# Use Redocly to lint, preview, and build OpenAPI Specification

## Create primary entry-point specification file

docs\OpenAPI\v3\openapi.yml

```yml
openapi: 3.0.3
info:
  title: Customer Data Warehouse API
  description: API endpoints for querying customer profiles and historical SCD Type 2 dimension data.
  version: 1.0.0
paths:
  /api/v1/customers/details:
    get:
      summary: Get Customer Details
      description: |
        Retrieves customer dimension attributes from `dim_customer` via the `usp_GetCustomerDetails` procedure.
        Supports fetching current profiles, point-in-time historical snapshots, direct surrogate key lookups, or full version history.
      operationId: getCustomerDetails
      parameters:
        - $ref: '#/components/parameters/customer_id'
        - name: customer_key
          in: query
          description: Data Warehouse surrogate primary key (e.g., `10001`).
          required: false
          schema:
            type: integer
            format: int64
            example: 10001
        - name: as_of_date
          in: query
          description: Point-in-time timestamp for historical profile lookup (`YYYY-MM-DDTHH:mm:ssZ`).
          required: false
          schema:
            type: string
            format: date-time
            example: '2022-03-15T00:00:00Z'
        - name: include_history
          in: query
          description: If `true`, returns all historical SCD Type 2 versions for the specified `customer_id`.
          required: false
          schema:
            type: boolean
            default: false
            example: false
      responses:
        '200':
          description: Customer record(s) retrieved successfully.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '_customer.yml#/components/schemas/CustomerDimension'
        '400':
          description: Bad Request - Missing required parameter combination.
          content:
            application/json:
              schema:
                $ref: '_customer.yml#/components/schemas/ErrorResponse'
              example:
                code: BAD_REQUEST
                message: You must provide either customer_id or customer_key.
        '404':
          description: Customer record not found.
          content:
            application/json:
              schema:
                $ref: '_customer.yml#/components/schemas/ErrorResponse'
              example:
                code: NOT_FOUND
                message: No customer record matching the provided criteria was found.
        '500':
          description: Internal Server Error.
          content:
            application/json:
              schema:
                $ref: '_customer.yml#/components/schemas/ErrorResponse'

components:
  parameters:
    customer_id:
      name: customer_id
      in: query
      description: Operational natural key (e.g., `CUST-00001`).
      required: false
      schema:
        $ref: '_misc.yml#/components/schemas/customer_id'
```

docs\OpenAPI\v3\openapi.yml is the primary entry-point specification file for your Customer Data Warehouse API. Written in OpenAPI 3.0.3 format, it acts as the interface contract that documents, validates, and exposes your data warehouse's dim_customer table to external consumers, microservices, or reporting platforms.

1. API Metadata (openapi, info)
* OpenAPI Version: 3.0.3
* API Title: Customer Data Warehouse API (v1.0.0)
* Description: Exposes read endpoints for querying customer demographic profiles and historical Slowly Changing Dimension Type 2 (SCD Type 2) records.

2. Endpoint Routing (paths)
* Defines the GET /api/v1/customers/details endpoint (operation ID: getCustomerDetails). Under the hood, this API wraps and executes a SQL stored procedure: usp_GetCustomerDetails.

3. Query Parameters (parameters)
The endpoint accepts four optional query parameters to flexibly query active or point-in-time dimensional records:
* customer_id (Reused from _misc.yml): The operational natural/business key (e.g., CUST-00001) used to track a customer across all historical record versions.
* customer_key: The data warehouse surrogate primary key (e.g., 10001) pointing directly to a single, specific version row.
* as_of_date: ISO-8601 timestamp (YYYY-MM-DDTHH:mm:ssZ) used to perform point-in-time queries (matching records effective at that exact moment in history).
* include_history: Boolean flag (default: false). When set to true, it overrides current-state filtering to return the complete SCD Type 2 version lineage for a customer_id.

4. HTTP Responses (responses)
* 200 OK: Successfully returns an array of customer records conforming to the CustomerDimension schema defined in _customer.yml.
* 400 Bad Request: Triggered when client parameter logic fails (e.g., failing to supply either a customer_id or customer_key).
* 404 Not Found: Triggered when no matching customer record exists for the given filter criteria.
* 500 Internal Server Error: Catches underlying database execution errors.
* Note on Errors: Status codes 400, 404, and 500 return standardized JSON error objects matching the ErrorResponse schema in _customer.yml.

5. Modular Reusability (components)
* Instead of duplicating schema definitions inside a single file, it defines reusable parameter components (like customer_id) and uses relative file references ($ref: '_customer.yml#...' and $ref: '_misc.yml#...') to pull in schemas from separate YAML files.

## Create modular component specification file

> docs\OpenAPI\v3\_customer.yml

```yml
components:
  schemas:
    CustomerDimension:
      type: object
      properties:
        customer_key:
          type: integer
          format: int64
          description: Surrogate key primary identifier in the data warehouse.
          example: 10001
        customer_id:
          type: string
          description: Operational source system natural key.
          example: CUST-00001
        first_name:
          type: string
          nullable: true
          example: Jane
        last_name:
          type: string
          nullable: true
          example: Doe
        full_name:
          type: string
          nullable: true
          example: Jane Doe
        email:
          type: string
          format: email
          nullable: true
          example: jane.doe@example.com
        phone_number:
          type: string
          nullable: true
          example: +1-555-0192
        gender:
          type: string
          nullable: true
          example: Female
        date_of_birth:
          type: string
          format: date
          nullable: true
          example: '1988-04-12'
        customer_segment:
          type: string
          nullable: true
          example: Retail
        loyalty_tier:
          type: string
          nullable: true
          example: Gold
        address_line_1:
          type: string
          nullable: true
          example: 742 Evergreen Terrace
        address_line_2:
          type: string
          nullable: true
          example: Apt 4B
        city:
          type: string
          nullable: true
          example: Springfield
        state_province:
          type: string
          nullable: true
          example: IL
        postal_code:
          type: string
          nullable: true
          example: '62701'
        country:
          type: string
          nullable: true
          example: USA
        registration_date:
          type: string
          format: date
          nullable: true
          example: '2021-01-15'
        acquisition_channel:
          type: string
          nullable: true
          example: Organic
        is_active_account:
          type: boolean
          example: true
        effective_start_date:
          type: string
          format: date-time
          example: '2021-01-15T00:00:00Z'
        effective_end_date:
          type: string
          format: date-time
          example: '9999-12-31T23:59:59Z'
        is_current:
          type: boolean
          example: true
        version_number:
          type: integer
          example: 1

    ErrorResponse:
      type: object
      required:
        - code
        - message
      properties:
        code:
          type: string
          example: BAD_REQUEST
        message:
          type: string
          example: You must provide either customer_id or customer_key.
```

docs\OpenAPI\v3\_customer.yml serves as a modular component library that defines the core data schemas for customer dimensions and error responses used across your API specifications.

1. CustomerDimension Schema
This schema represents a single row from the dim_customer Slowly Changing Dimension Type 2 (SCD Type 2) data warehouse table. Its properties fall into four distinct categories:
**Primary & Alternate Keys:**
* customer_key: Long integer (int64) serving as the Data Warehouse Surrogate Key (e.g., 10001). Uniquely identifies a single version/row of a customer profile.
* customer_id: String representing the source CRM's Natural/Business Key (e.g., CUST-00001). Used to identify the customer across all historical versions.
**Customer Profile & Demographic Attributes:**
* Personal details: first_name, last_name, full_name, email, phone_number, gender, date_of_birth.
* Business & Marketing metadata: customer_segment, loyalty_tier, registration_date, acquisition_channel, and is_active_account (boolean).
**Geographic / Address Attributes:**
* Standard location fields: address_line_1, address_line_2, city, state_province, postal_code, and country.
**SCD Type 2 Audit & Temporal Metadata:**
* effective_start_date (date-time): Timestamp marking when this specific record version became active.
* effective_end_date (date-time): Timestamp marking when this version was superseded (set to 9999-12-31T23:59:59Z for active records).
* is_current (boolean): Flags whether this record is the active profile (true) or a historical snapshot (false).
* version_number (integer): Incremental version counter for the customer lineage (e.g., 1, 2, 3).

2. ErrorResponse Schema
This schema establishes a contract for error messages returned by HTTP statuses like 400, 404, and 500.
* code (string, required): Machine-readable error code (e.g., BAD_REQUEST, NOT_FOUND).
* message (string, required): Human-readable error explanation detailing what went wrong or how to fix the query parameters.

## Create modular schema specification file

> docs\OpenAPI\v3\_misc.yml

```yml
components:
  schemas:
    customer_id:
      type: string
      example: "CUST-00001"
      description: The operational natural key for the customer. Always matches `^CUST-\d+$`.
```

docs\OpenAPI\v3\_misc.yml is a lightweight, modular schema file that acts as a shared repository for common primitive data types and validation rules across your API specification.

1. Target Schema: customer_id
* Data Type: string
* Example Value: "CUST-00001"
* Description & Regex Rule: Represents the operational Natural Key assigned to a customer by the upstream CRM or ERP system. The description establishes a strict format rule: it must match the regular expression pattern ^CUST-\d+$ (starting with CUST- followed by one or more digits).

## Use Redocly to lint OpenAPI specification file
```ps
PS D:\Bao\AI_SQLServer> redocly lint docs\OpenAPI\v3\openapi.yml

No configurations were provided -- using built in recommended configuration by default.

validating docs\OpenAPI\v3\openapi.yml...
[1] docs\OpenAPI\v3\openapi.yml:3:1 at #/openapi

Servers must be present.

1 | #Generate the OpenAPI Specification for the usp_GetCustomerDetails procedure above
2 |
3 | openapi: 3.0.3
4 | info:
5 |   title: Customer Data Warehouse API

Error was generated by the no-empty-servers rule.

Reference: https://redocly.com/docs/cli/rules/oas/no-empty-servers


[2] docs\OpenAPI\v3\openapi.yml:10:5 at #/paths/~1api~1v1~1customers~1details/get

Every operation should have security defined on it or on the root level.

 8 | paths:
 9 |   /api/v1/customers/details:
10 |     get:
11 |       summary: Get Customer Details
12 |       description: |

Error was generated by the security-defined rule.

Reference: https://redocly.com/docs/cli/rules/oas/security-defined


[3] docs\OpenAPI\v3\openapi.yml:4:1 at #/info

Info object should contain `license` field.

2 |
3 | openapi: 3.0.3
4 | info:
5 |   title: Customer Data Warehouse API
6 |   description: API endpoints for querying customer profiles and historical SCD Type 2 dimension data.

Warning was generated by the info-license rule.

Reference: https://redocly.com/docs/cli/rules/oas/info-license


docs\OpenAPI\v3\openapi.yml: validated in 49ms

❌ Validation failed with 2 errors and 1 warning.
run `redocly lint --generate-ignore-file` to add all problems to the ignore file.
```

## Use Redocly to live preview OpenAPI documentation
```ps
PS D:\Bao\AI_SQLServer> cd D:\Bao\AI_SQLServer\docs
PS D:\Bao\AI_SQLServer\docs> redocly preview 

Launching preview of Realm enterprise using NPX.

(node:60848) [DEP0190] DeprecationWarning: Passing args to a child process with shell option true can lead to security vulnerabilities, as the arguments are not escaped, only concatenated.
(Use `node --trace-deprecation ...` to show where the warning was created)
[info] Starting project preview mode.

[info] JavaScript compiled dur="9937ms"
[info] File system scan completed dur="28ms"
[info] Computing scorecard...
[info] Scorecard processed dur="29ms"
[info] Configuring MCP servers...
[info] Registered Docs MCP Server endpoint at /mcp
[info] Creating default redirect for index page => /openapi/v3/openapi/other/getcustomerdetails
[info] Preparing search documents and create indexes...
[info] Search indexes created dur="16ms"
[info] Initializing local database client...
[info] Local database client initialized dur="78ms"


  Previewing with @redocly/realm@0.139.2
  🌐 Preview URL: http://127.0.0.1:4000
  ✅ Status: No errors found
  📄 Total pages: 2
  👀 Watching for changes...

Press (q) to quit
```
<img alt="image" src="https://github.com/user-attachments/assets/521fa870-3dbd-46b0-a4f3-433ab0900a70" />

## Use Redocly to build static HTML documentation
```ps
redocly build-docs docs\OpenAPI\v3\openapi.yml -o docs\index.html
Prerendering docs
🎉 bundled successfully in: docs\index.html (328 KiB) [⏱ 2ms].
```
<img alt="image" src="https://github.com/user-attachments/assets/5f619cd2-aa5e-48b2-b0d8-8dacabe4b64b" />



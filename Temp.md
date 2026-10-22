
# Prerequisites

```sql
  -- Demographics & Profile Attributes
  first_name        VARCHAR(100),
  last_name         VARCHAR(100),
  full_name         VARCHAR(200),        -- Pre-concatenated for analytical UI speed
  email             VARCHAR(255),
  phone_number      VARCHAR(50),
  gender            VARCHAR(20),
  date_of_birth     DATE,
  customer_segment  VARCHAR(50),         -- e.g., 'Retail', 'SMB', 'Enterprise'
  loyalty_tier      VARCHAR(50),         -- e.g., 'Bronze', 'Silver', 'Gold'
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

migrations\sqlserver\usp_GetCustomerDetails.sql

Generete a SQL Server stored procedure to get information of a custormer basing on the dim_customer table above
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

docs\OpenAPI\v3\openapi.yml

Generate the OpenAPI Specification for the usp_GetCustomerDetails procedure above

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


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
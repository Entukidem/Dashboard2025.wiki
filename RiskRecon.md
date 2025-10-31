# Description
Riskrecon.com provides cybersecurity ratings and insights for companies. The dashboard uses Riskrecon's API to pull its data.

API Documentation: <br>
https://api.riskrecon.com/api_docs/documentation/

# Credentials needed for access
To generate and API Key, a user admin on your account would need to create it in System Administration > API Keys. <br> https://api.riskrecon.com/api_docs/tutorial/generate-oauth-bearer-tokens/step2/

# Script explanation
## RiskRecon Historical Analysis Retrieval Script (Power Query for Power BI)

This Power Query script connects Power BI to the **RiskRecon API** to retrieve historical security analysis data for a specific organization. Here's how it works:

### 1. API Endpoint Construction
- Dynamically builds the request URL using the organization ID to target the correct entity's analysis history.

### 2. Authentication & Request
- Sends a **GET** request to the RiskRecon API using a **Bearer token** for authentication.
- Specifies headers to accept and return JSON-formatted data.

### 3. Data Transformation
- Converts the JSON response into a Power BI-compatible table.
- Expands key fields such as:
  - `analysis_id`
  - `rating`
  - `trend`
  - `rating_numeric`
  - `analysis_ts` (timestamp)
- Cleans the timestamp by removing the `" UTC"` suffix and converts it to a proper datetime format.
- Ensures numeric fields like `rating_numeric` are typed correctly for analysis.

### 4. Power BI Integration
- The final table enables historical trend analysis of security ratings across domains, supporting dashboards and reporting.

# Description
Absolute has information about company devices like encryption status and antivirus status. The dashboard pulls in data from their API that provides much of the data from the Absolute Console. 

Documentation can be found here:<br>
https://api.absolute.com/api-doc/doc.html

# Credentials needed for access
You will need a user with the manage permission to generate an API token. More details can be found here: <br>
https://api.absolute.com/api-doc/doc.html#section/Getting-started:-Create-your-credentials/Create-your-API-token 

# Script explanation
## Absolute Device Data Retrieval Script (Python for Power BI via Power Query)
This Python script is embedded in Power BI via Power Query to fetch and format device data from the Absolute API, specifically targeting active devices. Here's how it works:

**Authentication Setup:**
Uses an API token ID and secret key to securely sign requests using JSON Web Signature (JWS).
These credentials are injected as parameters in Power Query for flexibility and security.

**Request Construction:**
Builds a signed GET request to the /v3/reporting/devices endpoint.
Filters for active devices (agentStatus=A) and sets a page size of 500 records.

**Data Retrieval & Pagination:**
Sends the signed request to the appropriate Absolute API URL (based on region).
Parses the JSON response and extracts relevant fields into a Pandas DataFrame.
Automatically handles pagination using the nextPage token to retrieve all available records.

**Data Formatting:**
Extracts key device attributes such as encryption status, OS details, and antivirus info.
Cleans and standardizes encryption status values for readability using Absolute’s documentation.

**Power BI Integration:**
The final DataFrame is returned to Power BI, enabling dynamic reporting and visualization of device health and security posture.
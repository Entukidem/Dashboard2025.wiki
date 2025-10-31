# Description
Netspi is a company that provides cybersecurity services like their External Attack Surface Management (EASM). They have a site called https://platform.netspi.ai/ that provides data and details on the findings from EASM. The dashboard displays some of the data found there via their API.

The documentation for their API can be found here: <br>
https://platform.netspi.ai/docs/easm/api/ 

# Credentials needed for access
You need an API token to pull data from their EASM API. More details can be found here: <br>
https://platform.netspi.ai/docs/settings/user-management/#create-an-api-token-for-your-users  

# Script explanation
## Power BI Findings by Severity Retrieval Script (Power Query)
This Power Query script pulls vulnerability findings data from the NetSPI platform, grouped by severity level, for use in Power BI visualizations. Here's how it works:

**Date Calculation:**
It dynamically calculates the date exactly one month prior to the current date to filter recent findings.

**API Request Setup:**
Sends a POST request to NetSPI’s time-series API endpoint.
Includes custom headers such as an authorization token and required app name.
The request body specifies the data model (finding_count_time_series), severity columns, and filters (e.g., findings identified in the past month).

**Data Transformation:**
The JSON response is parsed and converted into a table.
Columns are renamed for readability (e.g., publishedUnresolvedCriticalFindings → Critical).
Data types are adjusted to ensure compatibility with Power BI visuals.

**Usage Tip:**
The API body and endpoint was derived by inspecting the network traffic of the NetSPI dashboard. Similar techniques can be used to recreate the other charts on the webpage by identifying their respective API calls.
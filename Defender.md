# Description
The dashboard pulls in the Secure Score from the microsoft defender security console. 

# Credentials needed for access
A Client Secret from an entra app with the permission SecurityEvents.Read.All.

# Script explanation
## Power BI Secure Score Retrieval Script (Power Query)
This Power Query script is used within Power BI to retrieve Microsoft Secure Score data from Microsoft Graph API. Here's how it works:

**Authentication Setup:**
It uses three parameters—Tenant ID, Client ID, and Client Secret—to authenticate via Entra ID using the OAuth 2.0 client credentials flow.

**Token Generation:**
The script constructs a POST request to the Microsoft identity platform to obtain an access token for Microsoft Graph.

**API Call:**
With the access token, it sends a GET request to the Secure Scores endpoint (/beta/security/secureScores) of Microsoft Graph.

**Data Retrieval:**
The response is parsed as JSON and returned as the data source for Power BI.
****
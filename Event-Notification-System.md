## Kount Event Notification System (ENS) and Kount Application Programming Interface (API)
Kount allows a great deal of control over fraud management through a variety of methods including the risk score, rules to determine risk thresholds, VIP lists, and many others that are administered through the Agent Web Console. Kount also provides the ability for interaction for some functions without the need of the Agent Web Console by utilizing the Event Notification System (ENS) and the Application Programming Interface (API).

### RIS API Keys
To preserve the security of RIS data, merchants must authenticate to Kount using an API Key when submitting RIS requests. API Keys are created within the Agent Web Console. Additional coding examples can be found in the SDK Guide.
API Keys are used to track and control permissions to Kount APIs and RIS. Rather than creating separate certificates for APIs and RIS, a single API Key can be used to manage both.

> <strong>NOTE:</strong> For Kount Central customers, an API Key can manage APIs, RIS, and Kount Central permissions.

To open the API Key’s page, click Admin tab, choose API Keys. By default, no API Keys exist when the API Keys page is opened for the first time. To create a key, click the Create API Key button at the lower right of the table.
The Create API Key dialog box appears.

1. **Key Name:** Give the new key a name.
2. **Key Permissions:** Select RIS, API, or both.
3. **Create API Key:** Click this button to create the key.

> <strong>NOTE:</strong> If the merchant is a Kount Central customer, a third check box for Kount Central will be present under Key Permissions and available to be selected.
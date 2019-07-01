## Kount Event Notification System (ENS) and Kount Application Programming Interface (API)
Kount allows a great deal of control over fraud management through a variety of methods including the risk score, rules to determine risk thresholds, VIP lists, and many others that are administered through the Agent Web Console. Kount also provides the ability for interaction for some functions without the need of the Agent Web Console by utilizing the Event Notification System (ENS) and the Application Programming Interface (API).

### RIS API Keys
To preserve the security of RIS data, merchants must authenticate to Kount using an API Key when submitting RIS requests. API Keys are created within the Agent Web Console. Additional coding examples can be found in the SDK Guide.
API Keys are used to track and control permissions to Kount APIs and RIS. Rather than creating separate certificates for APIs and RIS, a single API Key can be used to manage both.

> <strong>NOTE:</strong> For Kount Central customers, an API Key can manage APIs, RIS, and Kount Central permissions.

To open the API Key’s page, click Admin tab, choose API Keys.<br /> 
![AWC Admin menu](https://github.com/Kount/onboarding/blob/master/awc_admin%20api%20keys.png)

By default, no API Keys exist when the API Keys page is opened for the first time. To create a key, click the Create API Key button at the lower right of the table.
The Create API Key dialog box appears.

1. **Key Name:** Give the new key a name.
2. **Key Permissions:** Select RIS, API, or both.
3. **Create API Key:** Click this button to create the key.

![create API key dialog box](https://github.com/Kount/onboarding/blob/master/create%20api%20key%20dialog%20box.png)

> <strong>NOTE:</strong> If the merchant is a Kount Central customer, a third check box for Kount Central will be present under Key Permissions and available to be selected.

<table>
<tr valign="bottom">
<td><strong>Field</strong></td>
<td><strong>Description</strong></td>
</tr>
<tr valign="top">
<td><strong>Name</strong></td>
<td>The name of the newly created key appears here.</td>
</tr>
<tr valign="top">
<td><strong>Permissions</strong></td>
<td>The permissions given to the key during creation appear here.</td>
</tr>
<tr valign="top">
<td><strong>Key</strong></td>
<td>The key value appears here.</td>
</tr>
<tr valign="top">
<td><strong>Created</strong></td>
<td>The date and time the key was created appears here.</td>
</tr>
<tr valign="top">
<td><strong>Revoke (Gear)</strong></td>
<td>Click the "gears" and then click Revoke to revoke the key.</td>
</tr>
<tr valign="top">
<td><strong>Create API Key (button)</strong></td>
<td>Click this button to create a new key. There is no limit on quantity of keys.</td>
</tr>
<tr valign="top">
<td><strong>Success Message</strong></td>
<td>As with all success messages, click on this green box to close it.</td>
</tr>
</table>

Once you have created the API Key in the Agent Web Console, send the custom header request to Kount. The value of the header is the API Key generated in the Agent Web Console. Below are examples:

<table>
<tr valign="bottom">
<td><strong>Setting</strong></td>
<td><strong>Example</strong></td>
</tr>
<tr valign="top">
<td>PHP settings.initial</td>
<td>$ch = curl_init();<br />
    curl_setopt($ch, CURLOPT_HTTPHEADER,<br />
    array("X-Kount-Api-Key: {$this->apiKey}"));</td>
</tr>
<tr valign="top">
<td>.NET App.config</td>
<td>HttpWebRequest webReq = (HttpWebRequest)WebRequest.Create(this.url);<br />
    webReq.Headers["X-Kount-Api-Key"] = this.apiKey;</td>
</tr>
<tr valign="top">
<td>Java</td>
<td>URL url = new URL(this.risServerUrl);<br />
    HttpsURLConnection urlConn = (HttpsURLConnection) url.openConnection();<br />
    urlConn.setRequestProperty("X-Kount-Api-Key", getApiKeyData());</td>
</tr>
</table>

<p>&nbsp;</p>

### NEXT: <a href="RIS-API-Endpoints">RIS API Endpoints</a>
## API Access Endpoints

<table>
<tr valign="bottom">
<td><strong>API Endpoint</strong></td>
<td><strong>Description</strong></td>
<td><strong>Type of Request</strong></td>
</tr>
<tr valign="top">
<td><code>/info</code></td>
<td>An endpoint to retrieve various Kount Access information</td>
<td>POST</td>
</tr>
<tr valign="top">
<td><code>/getdevices</code></td>
<td>An endpoint that returns all stored Device IDs and trust relationships for the identified UNIQ (business userID)</td>
<td>GET</td>
</tr>
<tr valign="top">
<td><code>/getuniques</code></td>
<td>An endpoint that returns all stored UNIQ (business userID) and trust relationships for the identified Device</td>
<td>GET</td>
</tr>
<tr valign="top">
<td><code>/devicetrustbysession</code></td>
<td>An endpoint that sets the trust state for the Device ID associated with the SessionID and the identified UNIQ (business userID)</td>
<td>POST</td>
</tr>
<tr valign="top">
<td><code>/devicetrustbydevice</code></td>
<td>An endpoint that sets the trust state for the Device ID and the identified UNIQ (business userID)</td>
<td>POST</td>
</tr>
</table>
<p>&nbsp;</p>

## `/info` Endpoint
 URL: [http://api-sandbox01.kountaccess.com/api/info](http://api-sandbox01.kountaccess.com/api/info)
 
The Kount Access `/info` is a configurable endpoint that allows a business to get specific arrays of information from Kount Access.

The arrays returned in the response are dependent on the `/info` value (**`i`**) that is passed with the request. By adding the corresponding info values, the business can choose to receive several data arrays packaged in the return of a single call.

### Required & Optional values for the `/info` Endpoint

<table>
<tr valign="bottom">
<td><strong>Variable</strong></td>
<td><strong>Description</strong></td>
<td><strong>Data Type</strong></td>
<td><strong>Required/Optional</td>
<td><strong>Length of Field</td>
</tr>
<tr valign="top">
<td><code>i</code></td>
<td>The set of data elements in request</td>
<td>Exact integer value from 1 to 15</td>
<td>Required</td>
<td>1-15</td>
</tr>
<tr valign="top">
<td><code>v</code></td>
<td>Service Version</td>
<td>Four-digit string reflecting the version</td>
<td>Required (current version 0430)</td>
<td>4</td>
</tr>
<tr valign="top">
<td><code>s</code></td>
<td>Session ID</td>
<td>Alpha-numeric string</td>
<td>Required</td>
<td>32</td>
</tr>
<tr valign="top">
<td><code>uniq</code></td>
<td>Customer Identifier</td>
<td>Alpha-numeric string</td>
<td>Required only: i = 8-15</td>
<td>1-32</td>
</tr>
<tr valign="top">
<td><code>ph</code></td>
<td>Password Hash</td>
<td>Alpha-numeric string</td>
<td>Required only: i = 2-7, 10-15</td>
<td>32 or 64</td>
</tr>
<tr valign="top">
<td><code>uh</code></td>
<td>User Hash</td>
<td>Alpha-numeric string</td>
<td>Required only: i = 2-7, 10-15</td>
<td>32 or 64</td>
</tr>
<tr valign="top">
<td><code>ah</code></td>
<td>Account Hash</td>
<td>Alpha-numeric string</td>
<td>Required only: i = 2-7, 10-15</td>
<td>32 or 64</td>
</tr>
</table>

### The **`i`** Value Table

> <strong>NOTE:</strong> When adding the values together you can see this is a logical progression of data. For example to obtain both Device Info (**`i` =1**) and Trusted Device (**`i`=8**), use an **`i`** value of **9**. 

### **1** *(Device)* + **8** *(Trust)*  = **9** *(both Device and Trust)*

<table>
<tr valign="bottom">
<td><strong><code>i</code> Value</strong></td>
<td><strong>Device Info</strong></td>
<td><strong>Velocity</strong></td>
<td><strong>Decision</strong></td>
<td><strong>Trusted Device</strong></td>
</tr>
<tr valign="top">
<td>i = 1</td>
<td align="center">Y</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr valign="top">
<td>i = 3</td>
<td align="center">Y</td>
<td align="center">Y</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr valign="top">
<td>i = 4</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td align="center">Y</td>
<td>&nbsp;</td>
</tr>
<tr valign="top">
<td>i = 5</td>
<td align="center">Y</td>
<td>&nbsp;</td>
<td align="center">Y</td>
<td>&nbsp;</td>
</tr>
<tr valign="top">
<td>i = 6</td>
<td>&nbsp;</td>
<td align="center">Y</td>
<td align="center">Y</td>
<td>&nbsp;</td>
</tr>
<tr valign="top">
<td>i = 7</td>
<td align="center">Y</td>
<td align="center">Y</td>
<td align="center">Y</td>
<td>&nbsp;</td>
</tr>
<tr valign="top">
<td>i = 8</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td align="center">Y</td>
</tr>
<tr valign="top">
<td>i = 9</td>
<td align="center">Y</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td align="center">Y</td>
</tr>
<tr valign="top">
<td>i = 10</td>
<td>&nbsp;</td>
<td align="center">Y</td>
<td>&nbsp;</td>
<td align="center">Y</td>
</tr>
<tr valign="top">
<td>i = 11</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td align="center">Y</td>
<td align="center">Y</td>
</tr>
<tr valign="top">
<td>i = 12</td>
<td>&nbsp;</td>
<td>&nbsp;</td>
<td align="center">Y</td>
<td align="center">Y</td>
</tr>
<tr valign="top">
<td>i = 13</td>
<td align="center">Y</td>
<td>&nbsp;</td>
<td align="center">Y</td>
<td align="center">Y</td>
</tr>
<tr valign="top">
<td>i = 14</td>
<td>&nbsp;</td>
<td align="center">Y</td>
<td align="center">Y</td>
<td align="center">Y</td>
</tr>
<tr valign="top">
<td>i = 15</td>
<td align="center">Y</td>
<td align="center">Y</td>
<td align="center">Y</td>
<td align="center">Y</td>
</tr>
</table>

### `/info` Endpoint - CURL 
```
curl --write-out "{\"HTTP_CODE\": %{http_code}}\n" -s -u MID:<JWTTOKEN> -X POST "https://<DOMAIN>.kountaccess.com/api/info?i=9&v=0400&s=<SESSIONID>&uniq=<CUSTOMERUID>"
```

### `/info` Sample Response 
```
{"response_id":"1111111111111111111111111111111","device":{"id":"22222222222222222222222222222222","ipAddress":"10.10.10.10","ipGeo":"US","mobile":0,"proxy":0,"tor":0,"region":"ID","country":"US","geoLat":43.5952,"geoLong":-116.1954},
"trusted":{"state":"not_trusted"}}
{"HTTP_CODE": 200}
```
<br/>
<br/>

## `/getDevices` Endpoint
 URL: [https://api-sandbox01.kountaccess.com/api/getDevices](https://api-sandbox01.kountaccess.com/api/getDevices)

The `/getDevices` endpoint is used to get a list of all Device IDs (and their trust states) that have a relationship with a specific `uniq`.

<table>
<tr valign="bottom">
<td><strong>Variable</strong></td>
<td><strong>Description</strong></td>
<td><strong>Data Type</strong></td>
<td><strong>Required/Optional</strong></td>
<td><strong>Length of Field</strong></td>
</tr>
<tr valign="top">
<td><code>v</code></td>
<td>Service Version</td>
<td>Four-digit string reflecting the version</td>
<td>Required (current version 0430)</td>
<td>4</td>
</tr>
<tr valign="top">
<td><code>uniq</code></td>
<td>Customer Identifier</td>
<td>Alpha-numeric string</td>
<td>Required</td>
<td>1-32</td>
</tr>
</table>

### `/getDevices` Endpoint - CURL 
```
curl --write-out "{\"HTTP_CODE\": %{http_code}}\nContent-type: %{content_type}\nDate: `date`\n" -X GET 'https://<DOMAIN>.kountaccess.com/api/getdevices?uniq=<CUSTOMERUID>&v=0400' -H 'Authorization: Basic <HASHEDMID>|<HASHED_JWT_TOKEN>'
```

### `/getDevice` Sample Response 
```
{"response_id":"11111111111111111111111111111111","devices":[{"deviceid":"12345678909a454db9e7e60987654321","truststate":"banned","datefirstseen":"2018-02-28T22:37:21.619Z","friendlyname":""},{"deviceid":"0987654321604241b678ef1234567890","truststate":"trusted","datefirstseen":"2018-02-27T23:00:54.974Z","friendlyname":""}]}
{"HTTP_CODE": 200}
Content-type: application/json
Date: Fri Mar 9 15:50:34 MST 2018
```
<br/>
<br/>

## `/getUniques` Endpoint
URL: [https://api-sandbox01.kountaccess.com/api/getUniques](https://api-sandbox01.kountaccess.com/api/getUniques)

The `/getUniques` endpoint is used to get a list of all `uniq` values (Customer ID), and their Trust State relationships with a specific Device ID.

<table>
<tr valign="bottom">
<td><strong>Variable</strong></td>
<td><strong>Description</strong></td>
<td><strong>Data Type</strong></td>
<td><strong>Required/Optional</strong></td>
<td><strong>Length of Field</strong></td>
</tr>
<tr valign="top">
<td><code>v</code></td>
<td>Service Version</td>
<td>Four-digit string reflecting the version</td>
<td>Required (current version 0430)</td>
<td>4</td>
</tr>
<tr valign="top">
<td><code>s</code></td>
<td>Session ID</td>
<td>Alpha-numeric string</td>
<td>Only one of these is required: Session ID or Device ID</td>
<td>32</td>
</tr>
<tr valign="top">
<td><code>d</code></td>
<td>Device ID (obtained from Data Collection)</td>
<td>Alpha-numeric string</td>
<td>Only one of these is required: Session ID or Device ID</td>
<td>32</td>
</tr>
</table>

### `/getUniques` Endpoint - CURL 
```
curl --write-out "{\"HTTP_CODE\": %{http_code}}\nContent-type: %{content_type}\nDate: `date`\n" -X GET 'https://<DOMAIN>.kountaccess.com/api/getuniques?d=<DEVICEID>&v=0400' -H 'Authorization: Basic <HASHEDMID>|<HASHED_JWT_TOKEN>' 
```

### `/getUniques` Sample Response 
```
{"response_id":"22222222222222222222222222222222","uniques":[{"unique":"acct12345678","datelastseen":"2018-02-06T18:48:28.809Z","truststate":"banned"},{"unique":"acct098765432","datelastseen":"2018-02-09T23:25:53.901Z","truststate":"trusted"},{"unique":"acct465692374","datelastseen":"2018-02-12T23:13:05.384Z","truststate":"trusted"},{"unique":"acct376032751","datelastseen":"2018-02-16T21:30:23.348Z","truststate":"trusted"},{"unique":"acct437535834","datelastseen":"2018-02-19T20:17:38.011Z","truststate":"trusted"},{"unique":"acct348757459","datelastseen":"2018-02-27T22:44:25.392Z","truststate":"banned"},
{"HTTP_CODE": 200}
Content-type: application/json
Date: Thu Mar 8 15:20:33 MST 2018
```
<br/>
<br/>

## `/deviceTrustBySession` Endpoint | POST
URL: [https://api-sandbox01.kountaccess.com/api/devicetrustbysession](https://api-sandbox01.kountaccess.com/api/devicetrustbysession)

The `/devicetrustbysession` endpoint is used to set the trust state for the Device ID associated with a Session ID.
 > **A DEVICE COLLECTION MUST HAVE RUN USING THE SAME SESSION ID PRIOR TO MAKING THIS CALL IN THE PAST 6 DAYS.**

<table>
<tr valign="bottom">
<td><strong>Variable</strong></td>
<td><strong>Description</strong></td>
<td><strong>Data Type</strong></td>
<td><strong>Required/Optional</strong></td>
<td><strong>Length of Field</strong></td>
</tr>
<tr valign="top">
<td><code>v</code></td>
<td>Service Version</td>
<td>Four-digit string reflecting the version</td>
<td>Required (current version 0430)</td>
<td>4</td>
</tr>
<tr valign="top">
<td><code>s</code></td>
<td>Session ID</td>
<td>Alpha-numeric string</td>
<td>Required</td>
<td>32</td>
</tr>
<tr valign="top">
<td><code>uniq</code></td>
<td>Customer Identifier</td>
<td>Alpha-numeric string</td>
<td>Required only: i = 8-15</td>
<td>1-32</td>
</tr>
<tr valign="top">
<td><code>ts</code></td>
<td>Trust State assigned to a Device ID</td>
<td>1 of 3 values:
    <ul><li>not_trusted (default)</li>
        <li>trusted</li>
        <li>banned</li>
    </ul></td>
<td>Required only: i = 2-7, 10-15</td>
<td><ul><li>not_trusted (default)</li>
        <li>trusted</li>
        <li>banned</li>
    </ul></td>
</tr>
</table>

> <strong>NOTE:</strong> `not_trusted` state removes the trust state relationship with the Device ID and `uniq` from the database.

### `/deviceTrustBySession` - CURL 
```
curl --write-out "{\"HTTP_CODE\": %{http_code}}\n" -s -u <MID>:<JWTTOKEN>
 -X POST "https://<DOMAIN>.kountaccess.com/api/devicetrustbysession?s=<SESSIONID>&uniq=<CUSTOMERUID>&ts=<TRUSTSTATE>&v=0400"
```

### `/deviceTrustBySession` Sample Response
```
{"HTTP_CODE": 200}
```
<br/>
<br/>

## `/deviceTrustByDevice` Endpoint | POST
URL: [https://api-sandbox01.kountaccess.com/api/devicetrustbydevice](https://api-sandbox01.kountaccess.com/api/devicetrustbydevice)

The `/devicetrustbydevice` endpoint is used to set the trust state for the Device ID when the merchant knows the Device ID. This can be used when there is no associated session (or no known associated session) for a device but the Device ID is known.

<table>
<tr valign="bottom">
<td><strong>Variable</strong></td>
<td><strong>Description</strong></td>
<td><strong>Data Type</strong></td>
<td><strong>Required/Optional</strong></td>
<td><strong>Length of Field</strong></td>
</tr>
<tr valign="top">
<td><code>v</code></td>
<td>Service Version</td>
<td>Four-digit string reflecting the version</td>
<td>Required (current version 0430)</td>
<td>4</td>
</tr>
<tr valign="top">
<td><code>s</code></td>
<td>Session ID</td>
<td>Alpha-numeric string</td>
<td>Required</td>
<td>32</td>
</tr>
<tr valign="top">
<td><code>d</code></td>
<td>Device ID (obtained from Data Collection)</td>
<td>Alpha-numeric string</td>
<td>Required</td>
<td>32</td>
</tr>
<tr valign="top">
<td><code>ts</code></td>
<td>Trust State assigned to a Device ID</td>
<td>1 of 3 values:
    <ul><li>not_trusted (default)</li>
        <li>trusted</li>
        <li>banned</li>
    </ul></td>
<td>Required only: i = 2-7, 10-15</td>
<td><ul><li>not_trusted (default)</li>
        <li>trusted</li>
        <li>banned</li>
    </ul></td>
</tr>
</table>

### `/deviceTrustByDevice` - CURL
 
```
curl --write-out "{\"HTTP_CODE\": %{http_code}}\n" -s -u <MID>:<JWTTOKEN> -X POST "https://<DOMAIN>.kountaccess.com/api/devicetrustbydevice?d=<DEVICEID>&uniq=<CUSTOMERUID>&ts=<TRUSTEDSTATE>&v=0400"
```

### `/deviceTrustByDevice` Sample Response

```
{"HTTP_CODE": 200}
```
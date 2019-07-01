## API Access Endpoints

| **API Endpoint**   | **Description**                      | **Type of Request** |
|:-------------------|:-------------------------------------|:-----------------|
| `/info` | An endpoint to retrieve various Kount Access information | POST |
| `/getdevices` | An endpoint that returns all stored Device IDs and trust relationships for the identified UNIQ (business userID) | GET |
| `/getuniques` | An endpoint that returns all stored UNIQ (business userID) and trust relationships for the identified Device ID | GET |
| `/devicetrustbysession` | An endpoint that sets the trust state for the Device ID associated with the SessionID and the identified UNIQ (business userID) | POST |
| `/devicetrustbydevice` | An endpoint that sets the trust state for the Device ID and the identified UNIQ (business userID) | POST |

<br/>
<br/>

## `/info` Endpoint
 URL: [http://api-sandbox01.kountaccess.com/api/info](http://api-sandbox01.kountaccess.com/api/info)
 
The Kount Access `/info` is a configurable endpoint that allows a business to get specific arrays of information from Kount Access.

The arrays returned in the response are dependent on the `/info` value (**`i`**) that is passed with the request. By adding the corresponding info values, the business can choose to receive several data arrays packaged in the return of a single call.

### Required & Optional values for the `/info` Endpoint

| **Variable**   | **Description** | **Data Type** | **Required/Optional** | **Length of Field** |
|:--------------|:---------------|:--------------|:---------------|:--------------|
|`i` | The set of data elements in request <br/> See table below for index of “i” values. | Exact integer value from 1 to 15 | Required | 1 -15 |
|`v` | Service Version | Four digit string reflecting the version | Required<br/> (current version 0430) | 4 |
|`s` | Session ID | Alpha-numeric string | Required | 32 |
|`uniq` | Customer Identifier | Alpha-numeric string | Required Only:<br/> i = 8-15 | 1 - 32 |
|`ph` | Password Hash | Alpha-numeric string | Required Only:<br/> i= 2-7, 10-15 | 32 or 64 |
|`uh` | User Hash | Alpha-numeric string | Required Only:<br/> i= 2-7, 10-15 | 32 or 64 |
|`ah` | Account Hash | Alpha-numeric string | Required Only:<br/> i= 2-7, 10-15 | 32 or 64 |

### The **`i`** Value Table

> ℹ️  Notice: When adding the values together you can see this is a logical progression of data. For example to obtain both Device Info (**`i` =1**) and Trusted Device (**`i`=8**), use an **`i`** value of **9**. 

### **1** *(Device)* + **8** *(Trust)*  = **9** *(both Device and Trust)*

| **`i` Value** | **Device Info** | **Velocity** | **Decision** | **Trusted Device** |
|:--------------|:---------------|:--------------|:---------------|:--------------|
| i = 1 | Y |   |   |  |
| i = 3 | Y | Y |   |  |
| i = 4 |   |   | Y |  |
| i = 5 | Y |   | Y |  |
| i = 6 |   | Y | Y |  |
| i = 7 | Y | Y | Y |  |
| i = 8 |   |   |   | Y |
| i = 9 | Y |   |   | Y |
| i = 10 |   | Y |   | Y |
| i = 11 |   |   | Y | Y |
| i = 12 |   |   | Y | Y |
| i = 13 | Y |   | Y | Y |
| i = 14 |   | Y | Y | Y |
| i = 15 | Y | Y | Y | Y |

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

| **Variable**   | **Description** | **Data Type** | **Required/Optional** | **Length of Field** |
|:--------------|:---------------|:--------------|:---------------|:--------------|
| `v` | Service Version | Four digit string reflecting the version | Required<br/> (current version 0430) | 4 |
| `uniq` | Customer Identifier | Alpha-numeric string | Required | 1 - 32 |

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

| **Variable**   | **Description** | **Data Type** | **Required/Optional** | **Length of Field** |
|:--------------|:---------------|:--------------|:---------------|:--------------|
| `v` | Service Version | Four digit string reflecting the version | Required<br/> (current version 0430) | 4 |
| `s` | Session ID | Alpha-numeric string | Only one of these is required: <br/> Session ID or Device ID | 32 |
| `d` | Device ID (obtained from Data Collection) | Alpha-numeric string | Only one of these is required: <br/> Session ID or Device ID | 32 |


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

| **Variable**   | **Description** | **Data Type** | **Required/Optional** | **Length of Field** |
|:--------------|:---------------|:--------------|:---------------|:--------------|
| `v` | Service Version | Four digit string reflecting the version | Required<br/> (current version 0430) | 4 |
| `s` | Session ID | Alpha-numeric string | Required | 32 |
| `uniq` | Customer Identifier | Alpha-numeric string | Required Only: <br/> i = 8-15 | 1 - 32 |
| `ts` | Trust State assigned to a Device ID | 1 of 3 values:<br/> <ul><li>not_trusted (default)</li><li>trusted</li><li>banned</li></ul> | Required Only:<br/>i= 2-7, 10-15 | <ul><li>not_trusted (default)</li><li>trusted</li><li>banned</li></ul> |

> **Note: `not_trusted` state removes the trust state relationship with the Device ID and `uniq` from the database.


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

| **Variable**   | **Description** | **Data Type** | **Required/Optional** | **Length of Field** |
|:--------------|:---------------|:--------------|:---------------|:--------------|
| `v` | Service Version | Four digit string reflecting the version | Required | 0430 |
| `s` | Session ID | Alpha-numeric string | Required | 32 character string |
| `d` | Device ID <br/> (obtained from Data Collection) | Alpha-numeric string | Required | 32 character string |
| `ts` | Trust State assigned to a Device ID | 1 of 3 values:<ul><li>not_trusted (default)</li><li>trusted</li><li>banned</li></ul> | Required Only: <br/> i= 2-7, 10-15 | <ul><li>not_trusted (default)</li><li>trusted</li><li>banned</li></ul> |


### `/deviceTrustByDevice` - CURL
 
```
curl --write-out "{\"HTTP_CODE\": %{http_code}}\n" -s -u <MID>:<JWTTOKEN> -X POST "https://<DOMAIN>.kountaccess.com/api/devicetrustbydevice?d=<DEVICEID>&uniq=<CUSTOMERUID>&ts=<TRUSTEDSTATE>&v=0400"
```

### `/deviceTrustByDevice` Sample Response

```
{"HTTP_CODE": 200}
```
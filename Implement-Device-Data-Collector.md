### Data Collection
The Kount Data Collector is designed to run in the background while a web page loads in a client browser, or while in a mobile application (iOS or Android).

![Kount Data Collector Diagram](https://github.com/Kount/onboarding/blob/master/data%20collector%20diagram.png)

> The Inquiry Services (for Kount Complete or Kount Access) are designed to be used in conjunction with the Data Collection process. The Data Collection process is passive and provides no information back to a Merchant (Client). There is optional "callback" code that alerts a Merchant (Client) when the Data Collection has finished.

### Session ID Discussion
The Session ID is the unique identifier for the collection event and is specific to the user’s request. You will use the Session ID for subsequent calls to the Inquiry Service.
- Data Collector should be run once for each user’s session within the web browser.
- Session IDs must be unique per request. They must be unique for a minimum of 30 days.
- Session ID values must be alpha-numeric values `(0-9, a-z or A-Z)`. Dashes `(-)` and underscores `(_)` are acceptable.
- Session ID values should be 32 characters in length. Session ID values of less than 32 characters will be accepted, but it is strongly recommended to use a 32 character value. **Note: 32 characters is the maximum number of characters, an error will be thrown if the Session ID exceeds 32 characters.**

### Variable Values

| VAR |	Description | Sample
|:----------|:-------------------|:----------------------------------------------------------------------------------|
| `m` |	six digit Merchant ID number issued by Kount |	m=123456 |
| `s` |	32 character session id; see Session ID Discussion above for more information | s=abcdefg12345abababab123456789012 |
| `Data_Collector_URL` | The URLs for the Data Collector are Environment specific. There is a URL for Test and a URL for Production. The URL must be obtained from Client Success. Please contact your Client Success Manager or support@kount.com |
			
<p>&nbsp;</p>

- Verify

<p>&nbsp;</p>

### NEXT: <a href="Integration-Maturity-Model">Kount Integration Maturity Model</a>
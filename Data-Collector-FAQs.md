## FAQs
### General:
<strong>Q: Where do I get the Merchant ID?</strong><br />
A Sandbox Boarding Information document will be sent following the initial kick-off call. It contains the Merchant ID and URLs associated with the DC and RIS processes. A separate document for production will be sent with the production service URLs once the test transactions are certified.<br />

<strong>Q: How do I receive a login to the Agent Web Console?</strong><br />
Kount will create the initial administrator user. Once the user has been created, an automated e-mail will be sent requesting a password creation.<br />

<strong>Q: Should I send production traffic to the test environment?</strong><br />
Production traffic should not be sent to the test environment due to the possibility of skewed scoring from the test orders.<br />

<p>&nbsp;</p>

### JavaScript:
<strong>Q: Where should I place the Javascript on my website?</strong><br />
On any web page prior to the completion of the order, typically somewhere in the order summary or checkout process. This could be different if various payment methods take the customer “off of the site” prior to completion of the order.<br />

<p>&nbsp;</p>

### Session Identifier: 
<strong>Q: What does the session identifier do?</strong><br />
The session identifier is used to join the device data with the order data sent to the RIS service. When the RIS process posts data to Kount it must use the session identifier that was created when the customer initiated the Data Collection.<br />

<strong>Q: Does the session identifier need to be unique?</strong><br />
Yes, the session identifier must be unique over a thirty-day period. If there are duplicate session identifiers, device data originating from the Data Collection process may be erroneously connected to RIS order data. See Session ID Discussion for more information.<br />

<strong>Q: Are there limitations on the session identifier?</strong><br />
Yes, it must be alpha-numeric, a minimum of 10, and a maximum of 32 characters long. Dashes and underscores are allowed.<br />

<strong>Q: What should I use for the session identifier? The merchant may determine what is used, as long as the limitation guidelines are followed. Potential identifiers include the unique web session, UNIX time stamp, and order number appended by time stamp.<br />

<p>&nbsp;</p>

### Troubleshooting the Data Collector:
<strong>Q: Have appropriate DNS entries, NATs, and firewall settings been configured correctly?</strong><br />
Due to the security concerns regarding test environments or production environment the merchant’s network operations may need to verify that proper access is available.<br />

<strong>Q: Does the JavaScript code contain the correct Merchant ID?</strong><br />
Verify that the Merchant ID is the correct ID supplied by Kount.<br />

<strong>Q: Is the Session ID created in the DC process the same session ID being sent with the RIS post?</strong><br /> Ensure that the Session ID being created and stored during the DC process is the correct one being used in the RIS post to Kount and adheres to the session ID requirements.<br />

<strong>Q: How do I know the Data Collection process is Successful?</strong><br />
Determine if the process was successful by using Developer Tools within Chrome or Firefox:

![](https://github.com/Kount/onboarding/blob/master/dc%20faq%20image%201.png?raw=true)

A successful data collection will be represented by multiple GET/POST requests, including one in which the file, “fin,” indicates the data collection process is complete.

![](https://github.com/Kount/onboarding/blob/master/dc%20faq%20image%202.png?raw=true)

<p>&nbsp;</p>

### NEXT: <a href="Risk-Inquiry-Service">Step 3 - Risk Inquiry Service</a>
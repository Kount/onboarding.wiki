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
			
### SDK for Native Mobile Apps (iOS and Android)
The implementation of the Data Collector is different for native Mobile Apps. Kount has native Mobile SDKs for both iOS and Android. These SDKs can be used with all current Kount products. The native Mobile SDKs collect more data and increase the reliability of the Device ID across the life of a device. Choose the links below for more information.
* [Android Mobile SDK](http://kount.github.io/mobile-client/android.html): A java jar file is provided for native Android applications.
* [iOS Mobile SDK](http://kount.github.io/mobile-client/ios.html) 

### Web Clients or Browser
The Data Collector runs on a client’s browser and collects a variety of information that helps uniquely identify the device. Add the <script> tag to the web page where you want to trigger the Data Collection. The variables are found in the above table. (Code example below.) 

High Level Integration Steps
1. Update the Content Security Policy to the header of the page.
2. Add the load event to the class `kaxsdc` in the BODY (this may be attached to a different html element).
3. Add the Script tag with the correct Data Collection URL, Merchant ID and Session value.
4. Set the `ka.ClientSDK` to autorun when kaxsdc class loads.

### Create the kaxsdc Class (Responsible for Triggering Data Collection)
The Client Collector SDK data collection process is triggered by the 'load' data-event. This gives the collector the most available time to complete its work. The collection is bound to the page load event by adding the kaxsdc class and `data-event=‘load’` to an HTML element, such as the HTML body or a div. (Code example below.)

### Namespace & `ka.ClientSDK` Object
The Kount collector JavaScript is namespaced under the ka JavaScript object. It is required to have the above /collect/sdk script tag into your page, which will import the Client Collector SDK. To start using the Client Collector SDK, create a new ClientSDK object: `var client = new ka.ClientSDK();` (Code example below.)

Available methods in the ka.ClientSDK object

| Method       | Description                                                                                         |
|:-------------|:----------------------------------------------------------------------------------------------------|
|**autoLoadEvents()** | Attaches the collection process to be automatically triggered by the page elements load event with the className “kaxsdc.” |
|**setupCallback(config)** | (OPTIONAL) A client programmable callback system that allows the client to execute custom code at certain points in the data collection process. This method allows a merchant to add a callback function to be called at a specified life-cycle hook. A merchant can pass a JavaScript object containing one or more life cycle hooks with a function pointer or an anonymous function to be executed.<br/>List of hooks (in order of firing):<br/><ul><li> `collect-begin` - Triggers when the collection starts.<br/><li> `collect-end` - Triggers when the collection ends.<br/></ul>When executed, the callback function is passed a JavaScript object containing the following properties:<br/><ul><li> `MercSessId` – The merchant provided session.<br/><li>`MerchantId` – The merchant Id.</ul>|



Code Example:
This code collects device information on page load and includes an optional code example that will fire an alert when the process reaches the collect-begin and collect-end hooks.

> It is recommended that the Data Collector code exist at the top of the page load so it has adequate time to run before a user finishes their interaction with the web page.

```html
<html>
<head>
<!--Following is for Content Security Policy - For more information, please see that section within this wiki -->

<meta http-equiv="Content-Security-Policy" content="img-src https://DATA_COLLECTOR_URL;
connect-src 'self' 'unsafe-eval' 'unsafe-inline' https://DATA_COLLECTOR_URL; script-src 'unsafe-eval'
'unsafe-inline' https://DATA_COLLECTOR_URL; child-src https://DATA_COLLECTOR_URL"> 

    <!--Get the Collector SDK. In the example, `DATA_COLLECTOR_URL`, `m=123456`
        and `s=abcdefg12345abababab123456789012` are placeholder values. Both 
        DATA_COLLECTOR_URL and the "m" values will be supplied by your Kount Client 
        Success Manager. The "s" value will be the dynamic session of your customer 
        and should be a variable representing the customer's current session ID -->  

    <script type='text/javascript' src='https://DATA_COLLECTOR_URL/collect/sdk?
     m=123456&s=abcdefg12345abababab123456789012'> </script>


    <!--The following script starts the ClientSDK for the collection. 
        OPTIONAL elements are the callbacks for when the collection starts and
        when the collection ends. These callbacks can be useful if a business
        wants to be sure that the collection has completed before asking for a
        risk evaluation (or to know that a risk evaluation is being made with or
        without a complete set of information) -->

    <script type='text/javascript'>
        var client=new ka.ClientSDK();

        // Optional Callback code
        client.setupCallback(
            {
                'collect-end': //Fires when collection has finished; The example below would not enable the Login button until collection has completed
                    function(params) {
                        //Enable login button
                        loginButton = document.getElementById('login_button');
                        loginButton.removeAttribute('disabled');
                        //Now user can login and navigate away from the page
                    },
                'collect-begin': //Fires when collection has started. 
                    function(params) {
                        //Add hidden form element to post session id
                        var loginForm = document.forms['loginForm'];
                        var input = document.createElement('input');
                        input.type = 'hidden';
                        input.name = 'kaId';
                        input.value = params['MercSessId'];
                        loginForm.appendChild(input);
                    }
            }
        );
        //END OPTIONAL SECTION

        /* The auto load looks for an element with the 'kaxsdc' class and
           data-event equal to a DOM event (load in this case). Data collection begins
           when that event fires on that element--immediately in this example
        */
        client.autoLoadEvents();
    </script>
</head>
<!--Adding the data-event=load to the class kaxsdc will start the Client in The
autoload. Note - this may be added to different data elements like a div -->
<body class='kaxsdc' data-event='load'>


</body>
</html>
```

<p>&nbsp;</p>

## Kount Integration Maturity Model
![Kount Integration Maturity Model](https://github.com/Kount/onboarding/blob/master/kount%20maturity%20model.png)

- Verify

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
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

### NEXT: <a href="Data-Collector-Mobile">Mobile SDKs</a>
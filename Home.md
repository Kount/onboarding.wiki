![](https://github.com/Kount/Kount.github.io/blob/master/img/logo2.png)

### Welcome to the Kount Onboarding Resource Center

This wiki will guide you through the Kount onboarding process, navigating the five steps you'll complete before going live. These five steps are:

1. Request Access to Kount Environment
2. Implement Device Data Collector
3. Learn Risk Inquiry Service
4. Implement Restful API
5. Gain Certification

## Kount Overview
Kount aggregates and evaluates data from two primary sources: the Data Collector (DC) and the Risk Inquiry Service (RIS). After collecting and evaluating customer data, Kount returns a string of key-value pairs to the merchant. Order-related data is also displayed in the Agent Web Console, accessible via a secured merchant login over the Internet.

The Data Collector gathers information from a customer’s device by redirecting the device browser momentarily to Kount then back to the merchant. This passive analysis obfuscates Kount’s interaction with the customer and does not affect the customer’s purchasing experience.

To create a fraud score, the Risk Inquiry Service evaluates the data provided by the Data Collector and the order-form data submitted from the merchant. Merchant specified rules are also assessed for each transaction during this evaluation process. Once an order has been evaluated, a response string of key value pairs is returned to the merchant including a score, device fingerprint, and an automated response code. Upon receipt of this response data the merchant can disposition orders based upon specified rules.

## Kount Environments
Kount has separate environments for test and production. Initial integration for both the Data Collector and Risk Inquiry Service will take place in the test environment. A boarding document containing required test environment information will be sent to the merchant.

The test environment is not engineered to support load testing; it is designed primarily to verify connectivity and proper data submission. Many features such as order linking, scoring, device location, and persona-related information are limited in the test environment. The following features are not available or will not display accurately in the test environment:

- Persona orders will not link to merchants across the Kount network
- Persona Risk Score
- Boost Safety Rating
- Address and phone validation through Melissa Data
- VELO and VMAX
- Network and device information
- Distance calculators
- External services

Test credit cards can be passed into the test environment but will fail in the production environment.

Port 443/HTTPS is required for submission and receipt of Data Collector and Risk Inquiry Service data in both the test and production environments.

Upon certifying that the correct data is being passed for both the Data Collector and Risk Inquiry Service, the merchant will be issued a Certification Letter and additional production boarding information. Any customized data created in the test environment will have to be re-created in the production environment. This includes users, rules, site IDs, user defined fields, and API Keys.

The test environment will continue to be available for testing purposes but should not be used for production traffic. Typically, Kount has quarterly releases with new or enhanced features that are backward compatible. These new features will also be available in the test environment.

<p>&nbsp;</p>
<p>&nbsp;</p>
<strong>NEXT: <a href="https://github.com/Kount/onboarding/wiki/Request-Access-to-Kount-Environment">Step 1 - Request Access to Kount Environment</a></strong>
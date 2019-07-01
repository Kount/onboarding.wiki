### General
<strong>Q: Do RIS requests need to be initiated from the same server as the Data Collector process?</strong><br />
No, they can be autonomous, but the RIS session ID must be the same session ID sent from the DC process for that transaction.<br />

<strong>Q: How soon does the RIS request need to be sent after the Data Collector?</strong><br />
There is no set time though the sooner the better.<br />

<strong>Q: How do I code for the PayPal payment type?</strong><br />
On the initial RIS inquiry call (MODE=Q), specify the payment type as PayPal (PTYP=PYPL). With this method of coding for PayPal the order details will not be displayed in the Agent Web Console until after the PayPal Payer ID has been returned to Kount in the subsequent RIS update call (MODE=U).<br />

<strong>Q: Why am I not seeing any log files in the path I specified?</strong><br />
Check your configuration file and make sure the logger is set to the desired logging level.

<p>&nbsp;</p>

### NEXT: <a href="Implement-Restful-API">Implement RESTful API</a>
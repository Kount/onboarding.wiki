### User Defined Fields
Kount provides a way for merchants to include additional information related to their business that may not be a standard field in Kount by creating user defined fields. UDFs are created in the Agent Web Console by browsing to the Fraud Control tab and clicking on User Defined Fields. Once you have defined the UDF in the Agent Web Console you will be able to pass this data into Kount via an array called UDF as key-value pairs where the label is the key and the data passed in is the value. The maximum number of UDFs that can be created is 500, and response time for evaluating transactions will degrade as more UDFs are added. There are four data types available for user defined fields.

<strong>NOTE: UDF labels can be up to 28 characters in length and cannot begin with a number.</strong>

<strong>UDF Data Types</strong>
1) <strong>Number:</strong> This UDF type is not eligible for VIP List options or for Velocity tracking; however, it is available for use in the Kount Rules Engine.
2) <strong>Alpha-Numeric:</strong> This UDF type is eligible for VIP List Management, as well as for tracking Persona Velocities within the Kount Rules Engine. Separate VIP Lists for the values being passed in these UDFs may be created. Additionally, Persona Velocity for a specific value contained within the UDF may be tracked.
3) <strong>Date:</strong> This UDF type is not eligible for VIP List options or for Velocity tracking; however, it is available for use in the Kount Rules Engine.
4) <strong>Amount:</strong> This UDF type is not eligible for VIP List options or for Velocity tracking; however, it is available for use in the Kount Rules Engine.

<p>&nbsp;</p>

<table>
<tr valign="bottom">
<td><strong>Attribute</strong></td>
<td><strong>Size</strong></td>
<td><strong>Description</strong></td>
<td><strong>Example</strong></td>
</tr>
<tr valign="top">
<td>UDF[NUMERIC_LABEL]=value</td>
<td>1-255</td>
<td>Whole numbers and decimal points.</td>
<td>UDF[FREQUENCY]=107.9</td>
</tr>
<tr valign="top">
<td>UDF[ALPHA_NUMERIC_LABEL]=value</td>
<td>1-255</td>
<td>Letters, numbers, or both</td>
<td>UDF[COUPON]=BUY11</td>
</tr>
<tr valign="top">
<td>UDF[DATE_LABEL]=value</td>
<td>1-20</td>
<td>Formatted as YYYY-MM-DD or YYYYMM-DD HH:MI:SS</td>
<td>UDF[FIRST_CONTACT]=2012-04-10 17:00:01</td>
</tr>
<tr valign="top">
<td>UDF[AMOUNT_LABEL]=value</td>
<td>1-255</td>
<td>Integers only; no decimal points, signs, or symbols.</td>
<td>UDF[BALANCE]=1100</td>
</tr>
</table>

<p>&nbsp;</p>


### RIS Optional Keys

<table>
<tr valign="bottom">
<td><strong>RIS Optional Inquiry Key</strong></td>
<td><strong>Description</strong></td>
<td><strong>Max Field Length</strong></td>
<td><strong>Source</strong></td>
</tr>
<tr valign="top">
<td>ANID</td>
<td>Automatic Number Identification (ANI) submitted with order. If the ANI cannot be determined, merchant must pass 0123456789 as the ANID. This field is optional for MODE=Q RIS submissions.</td>
<td>32</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>AVST</td>
<td>Address Verification System Street verification response returned to merchant from processor. Acceptable values are ’M’ for match, ’N’ for no-match, or ’X’ for unsupported or unavailable.</td>
<td>1</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>AVSZ</td>
<td>Address Verification System Zip Code verification response returned to merchant from processor. Acceptable values are ’M’ for match, ’N’ for no-match, or ’X’ for unsupported or unavailable.</td>
<td>1</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>B2A1</td>
<td>Billing street address - Line 1</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>B2A2</td>
<td>Billing street address - Line 2</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>B2CC</td>
<td>Billing address - Country Code</td>
<td>2</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>B2CI</td>
<td>Billing address - City</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>B2PC</td>
<td>Billing address - Postal Code</td>
<td>20</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>B2PN</td>
<td>Bill-to Phone Number</td>
<td>32</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>B2ST</td>
<td>Billing address - State/Province</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>BPREMISE</td>
<td>Bill-to Premise address for UK (Required for 192.com)</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>BSTREET</td>
<td>Bill-to street address for UK (Required for 192.com)</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>CASH</td>
<td>Total cash amount in currency submitted</td>
<td>15</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>CVVR</td>
<td>Card Verification Value response returned to merchant from processor. Acceptable values are 'M' for Match, 'N' for no-match, or 'X' unsupported or unavailable.</td>
<td>1</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>DOB</td>
<td>Date of Birth | Format: YYYY-MM-DD</td>
<td>YYYY-MM-DD</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>EPOC</td>
<td>The EPOC date is a special “timestamp” value that represents the date a customer account was created. The EPOC date is found on the Transaction Details page under the Customer section in the field called <strong>Created:</strong> The timestamp is expressed as a number such as 1422377956. The timestamp value represents the number of seconds elapsed since midnight 01/01/1970. Reference: <a href="http://www.epochconverter.com/">www.epochconverter.com</a><br /><br /><strong>Notes:</strong><ul><li>The <strong>Cust. ID:</strong> field is populated on the Transaction Details page using the UNIQ key.</li><li>If EPOC is not sent in the RIS call, the default time will be the time of the transaction.</li></ul></td>
<td>10</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>FRMT</td>
<td>Specifies the format of the RIS response if not using SDK, XML, JSON, or YAML.</td>
<td>4</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>GENDER</td>
<td>M or F</td>
<td>1</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>LAST4</td>
<td>Last 4 numbers of the Credit Card Value</td>
<td>4</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>NAME</td>
<td>Name submitted with the order. Kount currently supports 2-bit character sets. Unicode character sets are not supported at this time.</td>
<td>64</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>ORDR</td>
<td>Merchant's Order Number</td>
<td>32</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2A1</td>
<td>Shipping street address - Line 1</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2A2</td>
<td>Shipping street address - Line 2</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2CC</td>
<td>Shipping address - Country code</td>
<td>2</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2CI</td>
<td>Shipping address city</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2EM</td>
<td>Shipping address - Email address of recipient</td>
<td>64</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2NM</td>
<td>Shipping address - Name of recipient</td>
<td>64</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2PC</td>
<td>Shipping address - Postal code</td>
<td>20</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2PN</td>
<td>Ship-to phone number</td>
<td>32</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>S2ST</td>
<td>Shipping address - State/Province</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>SHTP</td>
<td>Shipping type. The following nomenclature is expected for shipping types to be passed to Kount:<ul><li>Same Day = SD</li><li>Next Day = ND</li><li>Second Day = 2D</li><li>Standard = ST</li></ul></td>
<td>2</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>SPREMISE</td>
<td>Ship-to premise address for UK (Required for 192.com)</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>SSTREET</td>
<td>Ship-to street address for UK (Required for 192.com)</td>
<td>256</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>UNIQ</td>
<td>Merchant-assigned alpha-numeric account number for consumer, which maps to customer ID.</td>
<td>32</td>
<td>Merchant</td>
</tr>
<tr valign="top">
<td>UAGT</td>
<td>Customer User-Agent HTTP header</td>
<td>1024</td>
<td>Merchant</td>
</tr>
</table>

<p>&nbsp;</p>

### NEXT: <a href="Risk-Inquiry-Service---User-Defined-Fields">RIS - User Defined Fields</a>
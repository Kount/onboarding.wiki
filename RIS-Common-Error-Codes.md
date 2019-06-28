<table>
<tr valign="bottom">
<td><strong>RIS Response Key</strong></td>
<td><strong>Warning/Error Label</strong></td>
<td><strong>Brief Description</strong></td>
</tr>
<tr valign="top">
<td>201</td>
<td>MISSING_VERS</td>
<td>Missing version of Kount, this is built into SDK but must be supplied by merchant if not using the SDK</td>
</tr>
<tr valign="top">
<td>202</td>
<td>MISSING_MODE</td>
<td>The mode type for post is missing</td>
</tr>
<tr valign="top">
<td>203</td>
<td>MISSING_MERC</td>
<td>The six digit Merchant ID was not sent</td>
</tr>
<tr valign="top">
<td>204</td>
<td>MISSING_SESS</td>
<td>The unique session ID was not sent</td>
</tr>
<tr valign="top">
<td>205</td>
<td>MISSING_TRAN</td>
<td>Transaction ID number missing</td>
</tr>
<tr valign="top">
<td>211</td>
<td>MISSING_CURR</td>
<td>The currency was missing in the RIS submission</td>
</tr>
<tr valign="top">
<td>212</td>
<td>MISSING_TOTL</td>
<td>The total amount was missing</td>
</tr>
<tr valign="top">
<td>221</td>
<td>MISSING_EMAL</td>
<td>The email address was missing</td>
</tr>
<tr valign="top">
<td>222</td>
<td>MISSING_ANID</td>
<td>For MODE=P RIS inquiries the caller ID is missing</td>
</tr>
<tr valign="top">
<td>223</td>
<td>MISSING_SITE</td>
<td>The website identifier that was created in the Agent Web Console ('DEFAULT' is the default website ID) is missing</td>
</tr>
<tr valign="top">
<td>231</td>
<td>MISSING_PTYP</td>
<td>The payment type is missing</td>
</tr>
<tr valign="top">
<td>232</td>
<td>MISSING_CARD</td>
<td>The credit card information is missing</td>
</tr>
<tr valign="top">
<td>233</td>
<td>MISSING_MICR</td>
<td>Missing Magnetic Ink Character Recognition string</td>
</tr>
<tr valign="top">
<td>234</td>
<td>MISSING_PYPL</td>
<td>The Paypal Payer ID is missing</td>
</tr>
<tr valign="top">
<td>235</td>
<td>MISSING_PTOK</td>
<td>The payment token is missing</td>
</tr>
<tr valign="top">
<td>241</td>
<td>MISSING_IPAD</td>
<td>The IP address is missing</td>
</tr>
<tr valign="top">
<td>251</td>
<td>MISSING_MACK</td>
<td>The merchant acknowledgement is missing</td>
</tr>
<tr valign="top">
<td>261</td>
<td>MISSING_POST</td>
<td>The RIS query submitted to Kount contained no data</td>
</tr>
<tr valign="top">
<td>271</td>
<td>MISSING_PROD_TYPE</td>
<td>The shopping cart data array attribute is missing</td>
</tr>
<tr valign="top">
<td>272</td>
<td>MISSING_PROD_ITEM</td>
<td>The shopping cart data array attribute is missing</td>
</tr>
<tr valign="top">
<td>273</td>
<td>MISSING_PROD_DESC</td>
<td>The shopping cart data array attribute is missing</td>
</tr>
<tr valign="top">
<td>274</td>
<td>MISSING_PROD_QUANT</td>
<td>The shopping cart data array attribute is missing</td>
</tr>
<tr valign="top">
<td>275</td>
<td>MISSING_PROD_PRICE</td>
<td>The shopping cart data array attribute is missing</td>
</tr>
<tr valign="top">
<td>301</td>
<td>BAD_VERS</td>
<td>The version of Kount supplied by merchant does not fit the four-integer parameter</td>
</tr>
<tr valign="top">
<td>302</td>
<td>BAD_MODE</td>
<td>The mode type is invalid</td>
</tr>
<tr valign="top">
<td>303</td>
<td>BAD_MERC</td>
<td>The six-digit Merchant ID is malformed or wrong</td>
</tr>
<tr valign="top">
<td>304</td>
<td>BAD_SESS</td>
<td>The unique session ID is invalid</td>
</tr>
<tr valign="top">
<td>305</td>
<td>BAD_TRAN</td>
<td>Transaction ID number is malformed</td>
</tr>
<tr valign="top">
<td>311</td>
<td>BAD_CURR</td>
<td>The currency was wrong in the RIS submission</td>
</tr>
<tr valign="top">
<td>312</td>
<td>BAD_TOTL</td>
<td>The total amount is wrong; TOTL is the whole number amount charged to customer</td>
</tr>
<tr valign="top">
<td>321</td>
<td>BAD_EMAL</td>
<td>The email address does not meet required format or is greater than 64 characters in length</td>
</tr>
<tr valign="top">
<td>322</td>
<td>BAD_ANID</td>
<td>For MODE=P RIS inquiries the caller ID is malformed</td>
</tr>
<tr valign="top">
<td>323</td>
<td>BAD_SITE</td>
<td>The website identifier that was created in the Agent Web Console ('DEFAULT' is the default website ID) does not match what was created in the Agent Web Console</td>
</tr>
<tr valign="top">
<td>324</td>
<td>BAD_FRMT</td>
<td>The specified format is wrong; format options are key value pairs, XML, JSON, and YAML</td>
</tr>
<tr valign="top">
<td>331</td>
<td>BAD_PTYP</td>
<td>The payment type is wrong</td>
</tr>
<tr valign="top">
<td>332</td>
<td>BAD_CARD</td>
<td>The credit card information is malformed or wrong (test cards do not work in the production environment)</td>
</tr>
<tr valign="top">
<td>333</td>
<td>BAD_MICR</td>
<td>Malformed or improper Magnetic Ink Character Recognition string</td>
</tr>
<tr valign="top">
<td>334</td>
<td>BAD_PYPL</td>
<td>The Paypal Payer ID is malformed or corrupt</td>
</tr>
<tr valign="top">
<td>335</td>
<td>BAD_GOOG</td>
<td>Malformed or improper Google Checkout Account ID string</td>
</tr>
<tr valign="top">
<td>336</td>
<td>BAD_BLML</td>
<td>Malformed or improper Bill Me Later account number</td>
</tr>
<tr valign="top">
<td>337</td>
<td>BAD_PENC</td>
<td>The encryption method specified is wrong</td>
</tr>
<tr valign="top">
<td>338</td>
<td>BAD_GDMP</td>
<td>The GreenDot payment token is not valid</td>
</tr>
<tr valign="top">
<td>339</td>
<td>BAD_HASH</td>
<td>When payment type equals ‘CARD’, [PTYP=CARD] and payment encryption type equals ‘KHASH’, [PENC=KHASH] the value must be 20 characters in length.</td>
</tr>
<tr valign="top">
<td>340</td>
<td>BAD_MASK</td>
<td>Invalid or excessive characters in the PTOK field</td>
</tr>
<tr valign="top">
<td>341</td>
<td>BAD_IPAD</td>
<td>The IP address does not match specifications</td>
</tr>
<tr valign="top">
<td>342</td>
<td>BAD_GIFT</td>
<td>The Gift Card payment token is invalid due to invalid characters, null, or exceeding character length</td>
</tr>
<tr valign="top">
<td>351</td>
<td>BAD_MACK</td>
<td>The merchant acknowledgement must be 'Y' or 'N'</td>
</tr>
<tr valign="top">
<td>362</td>
<td>BAD_CART</td>
<td>There is a discrepancy in the shopping cart key count and the number of items actually being sent in the cart</td>
</tr>
<tr valign="top">
<td>371</td>
<td>BAD_PROD_TYPE</td>
<td>The shopping cart data array attribute is corrupt or missing</td>
</tr>
<tr valign="top">
<td>372</td>
<td>BAD_PROD_ITEM</td>
<td>The shopping cart data array attribute is corrupt or missing</td>
</tr>
<tr valign="top">
<td>373</td>
<td>BAD_PROD_DESC</td>
<td>The shopping cart data array attribute is corrupt or missing</td>
</tr>
<tr valign="top">
<td>374</td>
<td>BAD_PROD_QUANT</td>
<td>The shopping cart data array attribute is corrupt or missing</td>
</tr>
<tr valign="top">
<td>375</td>
<td>BAD_PROD_PRICE</td>
<td>The shopping cart data array attribute is corrupt or missing</td>
</tr>
<tr valign="top">
<td>399</td>
<td>BAD_OPTN</td>
<td>A UDF has been mistyped of does not exist in the Agent Web Console</td>
</tr>
<tr valign="top">
<td>401</td>
<td>EXTRA_DATA</td>
<td>RIS keys submitted by merchant were not part of SDK</td>
</tr>
<tr valign="top">
<td>404</td>
<td>UNNECESSARY_PTOK</td>
<td>When PTYP equals NONE and a PTOK is submitted</td>
</tr>
<tr valign="top">
<td>413</td>
<td>REQUEST_ENTITY_TOO_LARGE</td>
<td>The RIS post to Kount exceeded the 40,960 byte limit</td>
</tr>
<tr valign="top">
<td>501</td>
<td>UNAUTH_REQ</td>
<td>Error regarding certificate; using test certificate in prod</td>
</tr>
<tr valign="top">
<td>502</td>
<td>UNAUTH_MERC</td>
<td>Invalid Merchant ID has been entered</td>
</tr>
<tr valign="top">
<td>601</td>
<td>SYS_ERR</td>
<td>Unspecified system error - contact Merchant Services</td>
</tr>
<tr valign="top">
<td>602</td>
<td>SYS_NOPROCESS</td>
<td>Kount will not process particular transaction</td>
</tr>
<tr valign="top">
<td>701</td>
<td>NO_HDR</td>
<td>No header found with merchantId=[XXXXX], sessionId=[htot2kk5khpamo45f777q455], trans=[122347] This error occurs when a RIS request goes to the database and there is no data available in the reply. The Update post had an invalid transaction ID#. Check all required fields for update post and confirm they are being passed correctly.</td>
</tr>
</table>
<p>&nbsp;</p>

<strong>Missing:</strong> When this designation appears, the customer has failed to complete a required field.<br />
<strong>Bad:</strong> When this designation appears, some data was sent but failed to meet specifications. This could also be explained as malformed data or bad code that did not meet specifications, such as AVS=W instead of AVS=M.
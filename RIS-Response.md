After a merchant has posted RIS information to Kount, a key-value pair string will be returned to the merchant. The RIS response format will be the same that was specified in the RIS post, with the default being named pairs. Each data field must be invoked by ’getter’ methods on the response object found in the SDK. The merchant can then use the RIS response to automate the order management process by keying off the AUTO field and can utilize any of the additional data returned for internal processing.

An important use of the RIS response is the ability to verify if the Data Collector process was successful and view any warnings or errors that were made during the RIS post from the merchant. The KAPT field is used to determine if the Data Collector process was successful. KAPT=Y means successful, KAPT=N means the process was unsuccessful. All warnings will be displayed in the response and if errors do occur the RIS response will be returned with a MODE=E.

At minimum, Kount recommends the following methods/functions used in the RIS response.

RIS response Java method examples:

<table>
<tr>
<td>MERC</td>
<td>getMerchant()</td>
</tr>
<tr>
<td>MODE</td>
<td>getMode()</td>
</tr>
<tr>
<td>TRAN</td>
<td>getTransactionId()</td>
</tr>
<tr>
<td>ORDR</td>
<td>getOrderNumber()</td>
</tr>
<tr>
<td>AUTO</td>
<td>getAuto()</td>
</tr>
<tr>
<td>SCOR</td>
<td>getScore()</td>
</tr>
<tr>
<td>KAPT</td>
<td>getKaptcha()</td>
</tr>
<tr>
<td>SITE</td>
<td>getSite()</td>
</tr>
<tr valign="top">
<td>WARNING</td>
<td>hasWarnings()<br />
    getWarningCount()<br />
    getWarnings()</td>
</tr>
<tr valign="top">
<td>ERROR</td>
<td>hasErrors()<br />
    getErrorCount()<br />
    getErrors()<br />
    getErrorCode()</td>
</tr>
</table>

### Example Responses

<strong>RIS response example from recommended methods</strong><br />
MERC=900100<br />
MODE=Q<br />
TRAN=6GJX0Y6HVQ72<br />
ORDR=736d473edd<br />
AUTO=A<br />
SCOR=29<br />
KAPT=Y<br />
SITE=DEFAULT<br />
WARNING_COUNT=2<br />
WARNING_0=399 BAD_OPTN Field: [DOB], Value: [1980-00-00]<br />
WARNING_1=399 BAD_OPTN Field: [GENDER], Value: [H]<br /><br />

MODE=E<br />
ERRO=323<br />
ERROR_0=323 BAD_SITE Field: [SITE], Value: [DEFAULT1]<br />
ERROR_1=311 BAD_CURR Field: [CURR], Value: [US]<br />
ERROR_2=341 BAD_IPAD Field: [IPAD], Value: [127.0.0.1234]<br />
ERROR_COUNT=3<br />
WARNING_0=399 BAD_OPTN Field: [DOB], Value: [1980-00-00]<br />
WARNING_1=399 BAD_OPTN Field: [GENDER], Value: [K]<br />
WARNING_COUNT=2<br /><br />

<strong>RIS response example using all methods without warnings and with rules triggered</strong><br />
VERS=0690<br />
MODE=Q<br />
TRAN=6GJX0Y6HVQ72<br />
MERC=100100<br />
SESS=51b4511430736d473eddc2022a22d556<br />
ORDR=736d473edd<br />
AUTO=A<br />
SCOR=29<br />
GEOX=US<br />
BRND=DISC<br />
REGN=US_ID<br />
NETW=A<br />
KYCF=N<br />
KAPT=Y<br />
CARDS=1<br />
DEVICES=1<br />
EMAILS=1<br />
VELO=0<br />
VMAX=0<br />
SITE=DEFAULT<br />
DEVICE_LAYERS=.877D53E52E.910C7E4A6A.61FD602D96.DFBD320050<br />
FINGERPRINT=00482B9BED15A272730FCB590FFEBDDD<br />
TIMEZONE=420<br />
LOCALTIME=2016-08-30 18:00<br />
REGION=<br />
COUNTRY=US<br />
PROXY=N<br />
JAVASCRIPT=Y<br />
FLASH=Y<br />
COOKIES=Y<br />
HTTP_COUNTRY=US<br />
LANGUAGE=EN<br />
MOBILE_DEVICE=N<br />
MOBILE_TYPE=<br />
MOBILE_FORWARDER=N<br />
VOICE_DEVICE=N<br />
PC_REMOTE=N<br />
RULES_TRIGGERED=2<br />
// If RULES_TRIGGERED=0, then RULE_ID_X and RULE_DESCRIPTION_X lines do not appear.<br />
RULE_ID_0=417436<br />
RULE_DESCRIPTION_0=Custom Counter 3<br />
RULE_ID_1=417488<br />
RULE_DESCRIPTION_1=Custom Counter 1<br />
// If COUNTERS_TRIGGERED > 0, then COUNTER_NAME_X and COUNTER_VALUE_X appear.<br />
COUNTERS_TRIGGERED=2<br />
COUNTER_NAME_0=COUNTER WITH SPACES<br />
COUNTER_VALUE_0=4<br />
COUNTER_NAME_1=MYCOUNTER<br />
COUNTER_VALUE_1=3<br />
REASON_CODE=<br />
MASTERCARD=<br />
DDFS=2016-08-15<br />
DSR=768x1024<br />
UAS=Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko)<br />
Chrome/29.0.1547.62 Safari/537.36<br />
BROWSER=Chrome 29.0.1547.62<br />
OS=Windows 7<br />
PIP_IPAD=192.168.0.1<br />
PIP_LAT=13.0788<br />
PIP_LON=-59.5853<br />
PIP_COUNTRY=BB<br />
PIP_REGION=Saint Michael<br />
PIP_CITY=Bridgetown<br />
PIP_ORG=Example Organization<br />
IP_IPAD=10.0.0.1<br />
IP_LAT=43.6091<br />
IP_LON=-116.2097<br />
IP_COUNTRY=US<br />
IP_REGION=Idaho<br />
IP_CITY=Boise<br />
IP_ORG=Company Inc.<br />
WARNING_COUNT=0<br /><br />

<strong>RIS response using all methods with warnings and rules triggered example</strong><br />
VERS=0690<br />
MODE=Q<br />
TRAN=6GJX0HJD1RM9<br />
MERC=100100<br />
SESS=51b4511430736d473eddc2022a22d556<br />
ORDR=736d473edd<br />
AUTO=A<br />
SCOR=29<br />
GEOX=US<br />
BRND=DISC<br />
REGN=US_ID<br />
NETW=A<br />
KYCF=N<br />
KAPT=Y<br />
CARDS=1<br />
DEVICES=1<br />
EMAILS=1<br />
VELO=0<br />
VMAX=0<br />
SITE=DEFAULT<br />
DEVICE_LAYERS=.877D53E52E.910C7E4A6A.61FD602D96.DFBD320050<br />
FINGERPRINT=00482B9BED15A272730FCB590FFEBDDD<br />
TIMEZONE=420<br />
LOCALTIME=2016-08-30 18:01<br />
REGION=<br />
COUNTRY=US<br />
PROXY=N<br />
JAVASCRIPT=Y<br />
FLASH=Y<br />
COOKIES=Y<br />
HTTP_COUNTRY=US<br />
LANGUAGE=EN<br />
MOBILE_DEVICE=N<br />
MOBILE_TYPE=<br />
MOBILE_FORWARDER=N<br />
VOICE_DEVICE=N<br />
PC_REMOTE=N<br />
RULES_TRIGGERED=1<br />
RULE_ID_0=1234<br />
RULE_DESCRIPTION_0=Deny all orders originating from Country<br />
COUNTERS_TRIGGERED=0<br />
REASON_CODE=<br />
MASTERCARD=<br />
DDFS=2016-08-15<br />
DSR=768x1024<br />
UAS=Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko)<br />
Chrome/29.0.1547.62 Safari/537.36<br />
BROWSER=Chrome 29.0.1547.62<br />
OS=Windows 7<br />
PIP_IPAD=192.168.0.1<br />
PIP_LAT=13.0788<br />
PIP_LON=-59.5853<br />
PIP_COUNTRY=BB<br />
PIP_REGION=Saint Michael<br />
PIP_CITY=Bridgetown<br />
PIP_ORG=Example Organization<br />
IP_IPAD=10.0.0.1<br />
IP_LAT=43.6091<br />
IP_LON=-116.2097<br />
IP_COUNTRY=US<br />
IP_REGION=Idaho<br />
IP_CITY=Boise<br />
IP_ORG=Company Inc.<br />
WARNING_0=399 BAD_OPTN Field: [DOB], Value: [1980-00-00]<br />
WARNING_1=399 BAD_OPTN Field: [GENDER], Value: [H]<br />
WARNING_COUNT=2<br /><br />

<strong>RIS response error without warnings</strong><br />
MODE=E<br />
ERRO=323<br />
ERROR_0=323 BAD_SITE Field: [SITE], Value: [DEFAULT1]<br />
ERROR_1=341 BAD_IPAD Field: [IPAD], Value: [127.0.0.1234]<br />
ERROR_COUNT=2<br />
WARNING_COUNT=0<br /><br />

<strong>RIS response error with warnings</strong><br />
MODE=E<br />
ERRO=323<br />
ERROR_0=323 BAD_SITE Field: [SITE], Value: [DEFAULT1]<br />
ERROR_1=311 BAD_CURR Field: [CURR], Value: [US]<br />
ERROR_2=341 BAD_IPAD Field: [IPAD], Value: [127.0.0.1234]<br />
ERROR_COUNT=3<br />
WARNING_0=399 BAD_OPTN Field: [DOB], Value: [1980-00-00]<br />
WARNING_1=399 BAD_OPTN Field: [GENDER], Value: [K]<br />
WARNING_COUNT=2<br /><br />

<strong>NOTE:</strong> In the previous examples, the MASTERCARD field is used to return the MasterCard EMS Score if the 3rd-party callout was performed as part of the RIS evaluation. If the callout was not performed, the field has a null value.
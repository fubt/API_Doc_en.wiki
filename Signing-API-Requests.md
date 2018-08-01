## Components of a Query Request
At present, for apikey application and modification, please do the relevant operation on the "personal center API application" page. Where AccessKey is the API access key, and SecretKey is the key for users to sign the request (visible only when applied).

- #### Important Note: Do not reveal your 'AccessKey' and 'SecretKey' to anyone. They are as important as your password.

---
## Components of a Query Request

Fubt requires that each HTTPS request formatted for Signature should contain the following:

- Path:rest.fubt.top, and the method followed like 'https://rest.fubt.top/v1/order/orders'.

- AccessKeyId: The 'AccessKey' distributed by Huobi when you applied for APIKEY.

- SignatureMethod: The hash-based protocol used to calculate the signature. This should be HmacSHA256.

-Timestamp: The time at which you make the request. Include this in the Query request to help prevent third parties from intercepting your request.This should be formatted in UTC time, like '2017-05-11T16:22:06'.

- Required and optional parameters: Each action has a set of required and optional parameters that define the API call.This shows in the API reference.

- AccessKey，SecretKey，Timestamp AccessKey

-Signature: The calculated value that ensures the signature is valid and is not tampered.。

**For example:**

https://rest.fubt.top/v1/order/orders/entrust?</br>
symbol=fuc_fbt,</br>
size=2,</br> 
sign=dae950994a90f77f2f057813b16af3dfc1aef369, </br>
type=entruts, </br>
timestamp=1523841781850


## How to Generate a Signature
Web service requests are sent across the Internet and are vulnerable to tampering. For security reasons, Huobi requires a signature as part of every request.

#### The steps required to calculate the signature:
Because using HMAC for signature computation, the result of using different contents will be totally different. So before signing the calculation, please first standardize the request. The following is an example of querying the current delegation and historical delegation request.

https://rest.fubt.top/v1/order/orders/entrust?</br>
symbol=fuc_fbt,</br>
size=2,</br> 
sign=dae950994a90f77f2f057813b16af3dfc1aef369, </br>
type=entruts, </br>
timestamp=1523841781850

1.Sort the parameter names according to the sort of parameter key (using UTF-8 encoding and URI encoding).

For example, the following is the original order of request parameters, which have been encoded.

symbol=fuc_fbt,</br>
type=entruts,</br> 
size=2, </br>
timestamp=1523841781850, 

These parameters will be sorted as:

symbol=fuc_fbt,</br> 
size=2, </br>
type=entruts, </br>
timestamp=1523844018762

2.In accordance with the order above, use the characters' & 'to connect the parameters.

symbol=fuc_fbt&size=2&type=entruts&timestamp=1523844018762

3.Calculate the signature and pass the following parameters into the encrypted hash function:

- The string to be signed (timestamp does not carry out signature operations).

symbol=fuc_fbt&size=2&type=entruts

- Key for signing（SecretKey）

qdxxxxxxxxxxxxxxxxxxxxxxxxxxee

Get the result of the signature calculation

dae950994a90f77f2f057813b16af3dfc1aef369

4.Add the above value as parameter sign to the API request.

5.Assign the (AccessKey) account information to the AccessKeyId parameter and put it in the request header.

6.Finally, the API request sent to the server should be:

https://rest.fubt.top/v1/order/orders/entrust?symbol=fuc_fbt&size=2&sign=dae950994a90f77f2f057813b16af3dfc1aef369&type=entruts&timestamp=1523845535949</br>
header message,AccessKeyId：uOxxxxxxxxxxxxxxxxTz
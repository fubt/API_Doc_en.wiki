#### Request description
1.Access address Fubt: quote: https://rest.fubt.top/market transaction: https://rest.fubt.top/v1

2.All methods that require signature verification need to be passed into the timestamp parameter for time judgment, in milliseconds. The link is rejected over the current time of 5 seconds.

3.All request parameters are encapsulated according to API specification.

4.The API request with the wrapped parameter is submitted to the server through POST or GET.

5.The Fubt website processes the request and returns the corresponding JSON format result.

6.Please use the HTTPS request.

7.Limit frequency (quotation interface 1 times a second, trading interface 30 seconds).
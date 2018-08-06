#### symbol rules：Base currency+Valuation currency。For example FUC/FBT，The symbol is fuc_fbt；ETH/BTC， The symbol is eth_btc。

# Market API

#### GET /market/history/kline Get the K-line data

#### Request parameters:

name | must | type | describe | value
---|--- | --- | --- | ---
symbol | true | String | Transaction pair | fuc_btc 
period | true | Integer | K-line type, minute | 1,5,15,30,60,1440,10080
size | false | Integer | Size | [1,300]

Response 

Explain of the Data：

```
"data":[
    [
　　　　　　1522916220000,		        //Time, unit: millisecond
　　　　　　0.3195,				//Open price
　　　　　　0.3195,				//The highest price
　　　　　　0.2233,				//Minimum price
　　　　　　0.2905,				//settlement，For the latest transaction price
　　　　　　13868.1695			        //volume
    ]...
]
```
#### GET /market/detail/merged Ticker(24h)

#### Request parameters:

name | must | type | describe | value
---|--- | --- | --- | ---
symbol | true | String | describe | fuc_btc 

Response

Explain of the Data：

```
"data":[
　　　	{
　　　　　　"total": 9318262.3125,		      //volume
　　　　　　"price":0.3,				      //Latest transaction price
　　　　　　"buy":0.2049,			      //Buy 1 price
　　　　　　"sell":0.27,				      //Sell 1 price
　　　　　　"rose":34.6499102,			      //Rise and fall ratio
　　　　}
]
```
#### GET /market/tickers(All symbols)                             //Coming soon

#### Request parameters:

null 

Response

Explain of the Data：

```
"data":[
　　　	{
           "symbol":"FUC_FBT"                         //Transaction pair
　　　　　　"total": 9318262.3125,		      //volume
　　　　　　"price":0.3,				      //Latest transaction price
　　　　　　"buy":0.2049,			      //Buy 1 price
　　　　　　"sell":0.27,				      //Sell 1 price
　　　　　　"rose":34.6499102,			      //Rise and fall ratio
　　　　}
]
```
#### GET /market/depth Get Data Of Market Depth 

#### Request parameters:

name | must | type | describe | Value
---|--- | --- | --- | ---
symbol | true | String | Transaction pair | fuc_btc 

Response

Explain of the Data：


```
"data": {
    "buys": [			    //buy
      {
        "amount": 362,		//volume
        "price": 0.2049,	//price	
        "id": 1			    //id
      }...
    ],
    "sell": [			    //sell
      {
        "amount": 360,		//volume
        "price": 0.2,		//price
        "id": 1			    //id
      }...
    ]
  }
```
#### GET /market/history/trade    Batch acquisition of recent transaction records

#### Request parameters:

name | must | type | describe | value
---|--- | --- | --- | ---
symbol | true | String | Transaction pair | fuc_btc 
size | false | Integer | size |

Response

Explain of the Data：

```
"data": {
    "trades": [			
      {
        "amount": 6.6895,	//volume
        "price": 0.3,		//price	
        "id": 1,			//id
        "time": "14:54:30",	//time	
        "en_type": "bid",	//buy	
        "type": "买入"		//bid or ask
      }...
    ]
  }
```
# Public API

#### GET /v1/common/symbols      All transaction pairs supported by the query

#### Request parameters:(null)

Response

Explain of the Data：

```
"data": {		
    {
      "symbol" : "FUC_FBT",		//Transaction pair	
      "base-currency" : "FUC" ,		//Base currency	
      "quote-currency" : "FBT"		//Quote currency
    }...
  }
```
#### GET /v1/common/currencys          All currencies supported by the query

#### Request parameters:(null)

Response

Explain of the Data：

```
"data": {		
    [
	    "FBT",
	    "FUC",
	    "TKC"...
    ]
  }
```
#### GET /v1/account/accounts        Query the current user's account

#### Request parameters:(null)

Response

Explain of the Data：

```
"data": {		
    "id"：81541，		//id
    "state":"正常" 		//state
 }
```
#### GET /v1/account/accounts/balance          Inquire the balance of the specified account

#### Request parameters:(null)

Response

Explain of the Data：

```
"data": [	
    {
        "trade"：134.6499，	        //Available
        "frozen": 20.604, 		//Frozen
        "currency": "FBT"		//Currency
    }...
]
```
#### POST /v1/order/orders/place         Place an order

#### Request parameters:

name | must | type | describe | value
---|--- | --- | --- | ---
symbol | true | String | Transaction pair | fuc_btc 
tradeAmount | true | String | amount |
tradePrice | true | String | price |
source | true | String | source | api
type | true | String | type | buy,sell

Response

Explain of the Data：

"data": 346326		//id

#### POST /v1/order/orders/submitcancel          Application for revocation of an order request

#### Request parameters:

name | must | type | describe | value
---|--- | --- | --- | ---
id | true | String | Order id |

Response

"msg":"成功"

#### GET /v1/order/orders               Inquire for details of an order

#### Request parameters:

name | must | type | describe | value
---|--- | --- | --- | ---
id | true | String | order id |

Response

Explain of the Data：

```
"data": {
    "symbol"："FUC_FBT"，		//Transaction pair
    "amount": 101.0000000, 	        //Amount
    "fieldFees": 0.0000,		//Fee
    "source": "API",			//Source
    "type": "已撤销",		        //Not deal,part dell,complete dell,handling the withdrawal,withdrawal
    "finishedAt": 0,			//The final transaction time
    "createdAt": 1523502075000,	        //Order creation time
    "canceledAt": 1523503343000,        //Order revocation time
    "price": 0.2060000,		        //Order price
    "fieldCashAmount": 0E-10,	        //Total amount of transaction
    "fieldAmount": 0E-10,		//Number of transactionsNumber of transactions
    "id": 346326,			//Order ID
    "state": "买单"			//State
}
```
#### GET /v1/order/orders/matchresults       Inquire the details of an order

#### Request parameters:

name | must | type | describe | value
---|--- | --- | --- | ---
id | true | String | Orde id |

Response

Explain of the Data：

```
"data": {
    "createdAt"："2018-01-18 09:55:52"，            //Transaction time
    "symbol": "FUC_FBT", 		    	    //Transaction pair
    "orderId": 236304,		        	    //Order id
    "price": 0.2070000,		            	    //Transaction price
    "id": 44033,			            //Order transaction record ID
    "type": "买单",			            //Type 
    "filledAmount": 100.0000000,	    	    //Number of transactions
    "matchId": "235466"			            //Match Id	
}
```
#### GET /v1/order/orders/entrust                Query the current delegate and historical delegate

#### Request parameters:

name | must | type | describe | value
---|--- | --- | --- | ---
symbol | true | String | Transaction pair | fuc_fbt
type | true | String | type | entruts:Current entrustment,historyEntruts:HistoryEntruts
size | false | String | size |

Response

Explain of the Data：

```
"data": [
{
	"createdAt"：1523356243000,		//Transaction time
	"symbol": "FUC_FBT", 			//Transaction pair
	"amount": 100.0000000000,		//Order quantity
	"canceledAt": 0,		        //Order revocation time
	"fieldFees": 0E-10,			//Transaction fee
	"price": 0.2059000000,			//Price
	"fieldCashAmount": 0E-10,		//Amount
	"fieldAmount": 0E-10,			//Number of transactions
	"id": 346305,				//id
	"source": "WEB",				//source
	"state": "未成交",				//state
	"type": "卖单"				//type
}...	
]
```
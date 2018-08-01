#### symbol规则：基础币种+计价币种。如FUC/FBT，symbol为fuc_fbt；ETH/BTC， symbol为eth_btc。以此类推

# 行情API

#### GET /market/history/kline Get the K-line data

#### Request parameters:

name | must | type | describation | value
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

name | must | type | describation | value
---|--- | --- | --- | ---
symbol | true | String | 交易对 | fuc_btc 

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
#### GET /market/depth Get Data Of Market Depth 

#### 请求参数:

参数名称 | 是否必须 | 类型 | 描述 | 取值
---|--- | --- | --- | ---
symbol | true | String | 交易对 | fuc_btc 

响应参数

Data说明：


```
"data": {
    "buys": [			    //买
      {
        "amount": 362,		//成交量
        "price": 0.2049,	//价格	
        "id": 1			    //顺序排列
      }...
    ],
    "sell": [			    //卖
      {
        "amount": 360,		//成交量
        "price": 0.2,		//价格
        "id": 1			    //顺序排列
      }...
    ]
  }
```
#### GET /market/history/trade 批量获取最近的交易记录

#### 请求参数:

参数名称 | 是否必须 | 类型 | 描述 | 取值
---|--- | --- | --- | ---
symbol | true | String | 交易对 | fuc_btc 
size | false | Integer | 大小 |

响应参数

Data说明：

```
"data": {
    "trades": [			
      {
        "amount": 6.6895,	//成交量	
        "price": 0.3,		//价格	
        "id": 1,			//排序id
        "time": "14:54:30",	//时间	
        "en_type": "bid",	//成交方向bid为买入，ask为卖出	
        "type": "买入"		//买入或卖出
      }...
    ]
  }
```
# 公共API

#### GET /v1/common/symbols 查询支持的所有交易对

#### 请求参数:(无)

响应参数

Data说明：

```
"data": {		
    {
      "symbol" : "FUC_FBT",		//交易对	
      "base-currency" : "FUC" ,		//基础币种	
      "quote-currency" : "FBT"		//计价币种
    }...
  }
```
#### GET /v1/common/currencys 查询支持的所有币种

#### 请求参数:(无)

响应参数

Data说明：

```
"data": {		
    [
	    "FBT",
	    "FUC",
	    "TKC"...
    ]
  }
```
#### GET /v1/account/accounts 查询当前用户的账户

#### 请求参数:(无)

响应参数

Data说明：

```
"data": {		
    "id"：81541，		//用户id
    "state":"正常" 		//用户状态
 }
```
#### GET /v1/account/accounts/balance 查询指定账户的余额

#### 请求参数:(无)

响应参数

Data说明：

```
"data": [	
    {
        "trade"：134.6499，	//可用
        "frozen": 20.604, 		//冻结
        "currency": "FBT"		//币种
    }...
]
```
#### POST /v1/order/orders/place 下单

#### 请求参数:

参数名称 | 是否必须 | 类型 | 描述 | 取值
---|--- | --- | --- | ---
symbol | true | String | 交易对 | fuc_btc 
tradeAmount | true | String | 数量 |
tradePrice | true | String | 单价 |
source | true | String | 订单来源 | api
type | true | String | 类型 | buy,sell

响应参数

Data说明：

"data": 346326		//订单id

#### POST /v1/order/orders/submitcancel 申请撤销一个订单请求

#### 请求参数:

参数名称 | 是否必须 | 类型 | 描述 | 取值
---|--- | --- | --- | ---
id | true | String | 订单id |

响应参数

"msg":"成功"

#### GET /v1/order/orders 查询某个订单详情

#### 请求参数:

参数名称 | 是否必须 | 类型 | 描述 | 取值
---|--- | --- | --- | ---
id | true | String | 订单id |

响应参数

Data说明：

```
"data": {
    "symbol"："FUC_FBT"，		//交易对
    "amount": 101.0000000, 	    //数量
    "fieldFees": 0.0000,		//手续费
    "source": "API",			//来源
    "type": "已撤销",		    //未成交,部分成交,完全成交,撤单处理中,已撤销
    "finishedAt": 0,			//最后成交时间
    "createdAt": 1523502075000,	//订单创建时间
    "canceledAt": 1523503343000,//订单撤销时间
    "price": 0.2060000,		    //订单价格
    "fieldCashAmount": 0E-10,	//已成交总金额
    "fieldAmount": 0E-10,		//已成交数量
    "id": 346326,			    //订单id
    "state": "买单"			
}
```
#### GET /v1/order/orders/matchresults 查询某个订单的成交明细

#### 请求参数:

参数名称 | 是否必须 | 类型 | 描述 | 取值
---|--- | --- | --- | ---
id | true | String | 订单id |

响应参数

Data说明：

```
"data": {
    "createdAt"："2018-01-18 09:55:52"，    //成交时间
    "symbol": "FUC_FBT", 		    	    //交易对
    "orderId": 236304,		        	    //订单id
    "price": 0.2070000,		            	//成交价格
    "id": 44033,			              	//订单成交记录id
    "type": "买单",			            	//类型
    "filledAmount": 100.0000000,	    	//成交数量
    "matchId": "235466"			            //撮合id		
}
```
#### GET /v1/order/orders/entrust 查询当前委托、历史委托

#### 请求参数:

参数名称 | 是否必须 | 类型 | 描述 | 取值
---|--- | --- | --- | ---
symbol | true | String | 交易对 | fuc_fbt
type | true | String | 类型 | entruts:当前委托,historyEntruts:历史委托
size | false | String | 大小 |

响应参数

Data说明

```
"data": [
{
	"createdAt"：1523356243000,		//成交时间
	"symbol": "FUC_FBT", 			//交易对
	"amount": 100.0000000000,		//订单数量
	"canceledAt": 0,				//订单撤销时间
	"fieldFees": 0E-10,				//已成交手续费
	"price": 0.2059000000,			//订单价格
	"fieldCashAmount": 0E-10,		//已成交总金额
	"fieldAmount": 0E-10,			//已成交数量	
	"id": 346305,				    //id
	"source": "WEB",				//来源
	"state": "未成交",				//状态
	"type": "卖单"				//类型
}...	
]
```
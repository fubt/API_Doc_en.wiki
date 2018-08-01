## 安全认证
目前关于apikey申请和修改，请在“个人中心 - API申请”页面进行相关操作。其中AccessKey为API 访问密钥，SecretKey为用户对请求进行签名的密钥（仅申请时可见）。

- #### 重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。

---
## 合法请求结构

基于安全考虑，除行情API 外的 API 请求都必须进行签名运算。一个合法的请求由以下几部分组成：

- 方法请求地址 即访问服务器地址：https://rest.fubt.top 后面跟上方法名，比如https://rest.fubt.top/v1/order/orders。

- API 访问密钥（AccessKeyId） 您申请的 APIKEY 中的AccessKey。

- 签名方法（SignatureMethod） 用户计算签名的基于哈希的协议，此处使用 HmacSHA1。

- 时间戳（Timestamp） 您发出请求的时间System.currentTimeMillis()。在查询请求中包含此值有助于防止第三方截取您的请求和验证请求的时效性。如：1483159625851，1483159625851为2018年04月13日 05:11:17 923 

- 必选和可选参数 每个方法都有一组用于定义 API 调用的必需参数和可选参数。可以在每个方法的说明中查看这些参数及其含义。

- AccessKey，SecretKey，时间戳 AccessKey需要

- 签名 签名计算得出的值，用于确保签名有效和未被篡改。

**例：**

https://rest.fubt.top/v1/order/orders/entrust?</br>
symbol=fuc_fbt,</br>
size=2,</br> 
sign=dae950994a90f77f2f057813b16af3dfc1aef369, </br>
type=entruts, </br>
timestamp=1523841781850


## 签名运算
API 请求在通过 Internet 发送的过程中极有可能被篡改。为了确保请求未被更改，我们会要求用户在每个请求中带上签名（行情 API 除外），来校验参数或参数值在传输途中是否发生了更改。

#### 计算签名所需的步骤：
因为使用 HMAC 进行签名计算时，使用不同内容计算得到的结果会完全不同。所以在进行签名计算前，请先对请求进行规范化处理。下面以查询当前委托、历史委托请求为例进行说明

https://rest.fubt.top/v1/order/orders/entrust?</br>
symbol=fuc_fbt,</br>
size=2,</br> 
sign=dae950994a90f77f2f057813b16af3dfc1aef369, </br>
type=entruts, </br>
timestamp=1523841781850

1.根据参数key的排序对参数名进行排序(使用 UTF-8 编码，且进行了 URI 编码)。

例如，下面是请求参数的原始顺序，进行过编码后。

symbol=fuc_fbt,</br>
type=entruts,</br> 
size=2, </br>
timestamp=1523841781850, 

这些参数会被排序为：

symbol=fuc_fbt,</br> 
size=2, </br>
type=entruts, </br>
timestamp=1523844018762

2.按照以上顺序，将各参数使用字符’&’连接。

symbol=fuc_fbt&size=2&type=entruts&timestamp=1523844018762

3.计算签名，将以下个参数传入加密哈希函数：

- 要进行签名计算的字符串(timestamp不进行签名运算)

symbol=fuc_fbt&size=2&type=entruts

- 进行签名的密钥（SecretKey）

qdxxxxxxxxxxxxxxxxxxxxxxxxxxee

得到签名计算结果

dae950994a90f77f2f057813b16af3dfc1aef369

4.将上述值作为参数sign的取值添加到 API 请求中。

5.将申请的（AccessKey)账号信息赋给AccessKeyId参数，然后放入到请求头中。

6.最终，发送到服务器的 API 请求应该为：

https://rest.fubt.top/v1/order/orders/entrust?symbol=fuc_fbt&size=2&sign=dae950994a90f77f2f057813b16af3dfc1aef369&type=entruts&timestamp=1523845535949</br>
header信息,AccessKeyId：uOxxxxxxxxxxxxxxxxTz
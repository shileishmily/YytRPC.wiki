### 1. 个人中心-首页
接口地址:/personal/home

接口交互:GET

接口描述:个人中心-首页

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|


##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |
|result        |jsonobject    		|计数信息      |

##### result数据结构
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|userId       		|int		        |用户ID			 |    |
|headImg       		|string		        |头像地址			 |    |
|nickname       	|string		        |昵称			 |    |
|collectGoodsNum    |int		        |收藏宝贝数量			 |    |
|collectStoreNum    |int		        |收藏店铺数量			 |    |
|traceNum       	|int		        |我的足迹数量			 |    |
|waitPayNum       	|int		        |待付款数量			 |    |
|waitReceiveNum     |int		        |待发货数量			 |    |
|waitRateNum       	|int		        |待评价数量			 |    |



### 2. 个人信息设置页面查询接口
接口地址:/personal/setting

接口交互:GET

接口描述:个人信息设置页面查询接口

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|


##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |
|result        |jsonobject    		|计数信息      |

##### result数据结构
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|userId       		|int		        |用户ID			 |    |
|headImg       		|string		        |头像地址			 |    |
|nickname       	|string		        |昵称			 |    |
|phone    |string		        |绑定手机号			 |   13911113333 |
|authName    |string		        |实名认证			 |  张三  |
|authCompany    |string		        |卖家实名认证			 | 晶艺印刷公司   |


### 3. 实名认证
接口地址:/personal/auth

接口交互:POST

接口描述:实名认证

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|

##### form入参
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|userId       		|int		        |用户ID			 |    |
|idNo       		|string		        |身份证号			 |    |
|cardNo       		|string		        |银行卡号			 |    |
|bankName    		|string		        |发卡银行			 |    |
|phone    			|string		        |手机号			 |  13911113333  |
|agree    			|int		        |是否同意快捷支付协议  | 1-同意；0-不同意   |

##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |


### 4. 绑定手机
接口地址:/personal/bindPhone

接口交互:POST

接口描述:绑定手机

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|

##### form入参
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|phone    		|string		        |手机号			 |  13911113333  |
|smsCode    	|string		        |验证码			 |  DS23WE  |
|phone    		|int		        |验证码类型			 |  1  |

##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |


### 5. 我的足迹
接口地址:/personal/trace

接口交互:GET

接口描述:我的足迹

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|

##### query入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|goodsId		 | 	111	  |	   M    |	商品ID	|

##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |
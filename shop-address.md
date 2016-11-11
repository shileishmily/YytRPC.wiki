### 1. 收货地址
接口地址:/address/list

接口交互:GET

接口描述:收货地址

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
|result       |jsonarray    		|收货地址列表      |


##### result数据结构
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|name       |string		|收货人姓名			|张三      |
|phone       |string	|收货人手机号			|13811112222      |
|address     |string	|收货人地址			|北京市海淀区中关村      |
|defaultFlag |int	    |是否是默认收货地址	  |1-是；0-否      |


### 2. 添加收货地址
接口地址:/address/add

接口交互:POST

接口描述:添加收货地址

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|

##### form入参
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|name       |string		|收货人姓名			|张三      |
|phone      |string	|收货人手机号			|13811112222      |
|region      |string	|地区			|北京      |
|street      |string	|街道			|小南庄街道      |
|address     |string	|收货人详细地址			|北京市海淀区中关村1栋2201      |
|defaultFlag |int	    |是否是默认收货地址	  |1-是；0-否      |

##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |


### 3. 修改收货地址
接口地址:/address/update

接口交互:POST

接口描述:修改收货地址

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|

##### form入参
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|id       |int		|地址ID			|123      |
|name       |string		|收货人姓名			|张三      |
|phone      |string	|收货人手机号			|13811112222      |
|region      |string	|地区			|北京      |
|street      |string	|街道			|小南庄街道      |
|address     |string	|收货人详细地址			|北京市海淀区中关村1栋2201      |
|defaultFlag |int	    |是否是默认收货地址	  |1-是；0-否      |

##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |


### 4. 删除收货地址
接口地址:/address/delete

接口交互:POST

接口描述:删除收货地址

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|

##### form入参
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|id       |int		|地址ID			|123      |

##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |


### 5. 设为默认收货地址
接口地址:/address/setDefault

接口交互:POST

接口描述:设为默认收货地址

##### header入参
|Parameter	|Sample value	|Optional	|Description|
|--------|--------|--------|--------|
|ak		 |0130000 |M	|版本号|
|sessionid	 |20161110124538|M    |会话ID|
|userid	 |66666     |M    |用户id|

##### form入参
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|id       |int		|地址ID			|123      |

##### 响应
| Parameter | 描述 |例子 |
|--------|--------|--------|
|status        |string        |0000：成功      |
|message       |string    		|提示      |


### 6. 查询默认收货地址
接口地址:/address/getDefaultAddr

接口交互:GET

接口描述:查询默认收货地址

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
|result       |jsonobect    		|收货信息      |

##### result数据结构
| Parameter |类型| 描述 |例子 |
|--------|--------|--------|--------|
|id       |int		|地址ID			|123      |
|name       |string		|收货人姓名			|张三      |
|phone      |string	|收货人手机号			|13811112222      |
|region      |string	|地区			|北京      |
|street      |string	|街道			|小南庄街道      |
|address     |string	|收货人详细地址			|北京市海淀区中关村1栋2201      |
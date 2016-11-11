商城API
===================

#### (/goods)
| Path | Note |
| ---- | ---- |
| [/goods/home](https://github.com/shileishmily/YytRPC/wiki/shop-goods#1-%E5%95%86%E5%9F%8E%E9%A6%96%E9%A1%B5%E6%8E%A5%E5%8F%A3)    | 商城首页|
| [/goods/detail](https://github.com/shileishmily/YytRPC/wiki/shop-goods#2-%E5%95%86%E5%93%81%E8%AF%A6%E6%83%85%E6%8E%A5%E5%8F%A3)    | 商品详情|
| [/goods/marque](https://github.com/shileishmily/YytRPC/wiki/shop-goods#3-%E5%95%86%E5%93%81%E5%9E%8B%E5%8F%B7%E8%A7%84%E6%A0%BC%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)    | 商品型号规格查询接口|
| [/goods/rateList](https://github.com/shileishmily/YytRPC/wiki/shop-goods#4-%E5%95%86%E5%93%81%E8%AF%84%E4%BB%B7%E8%AE%B0%E5%BD%95)    | 商品评价记录|
| [/goods/classifyQuery](https://github.com/shileishmily/YytRPC/wiki/shop-goods#5-%E6%9F%A5%E8%AF%A2%E4%B8%8B%E4%B8%80%E7%BA%A7%E5%AD%90%E5%88%86%E7%B1%BB)    | 商品分类查询|
| [/goods/queryByClassifyId](https://github.com/shileishmily/YytRPC/wiki/shop-goods#6-%E6%9F%A5%E8%AF%A2%E6%9F%90%E5%88%86%E7%B1%BB%E4%B8%8B%E7%9A%84%E6%89%80%E6%9C%89%E5%8F%B6%E5%AD%90%E5%88%86%E7%B1%BB)    | 查询某分类下的所有叶子分类|


#### (/store)
| Path | Note |
| ---- | ---- |
| [/store/home](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 店铺首页|
| [/store/allGoods](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 全部宝贝|
| [/store/newGoods](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 新品上市|
| [/store/classify](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 店铺分类|
| [/store/myStoreList](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 收藏的店铺|
| [/store/cancelMyStore](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 取消收藏的店铺|


#### (/order)
| Path | Note |
| ---- | ---- |
| [/order/all](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 全部订单|
| [/order/waitPay](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 待付款|
| [/order/waitRate](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 待评价|
| [/order/waitReceive](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 待收货|
| [/order/makeOrder](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 下单接口|
| [/order/payOrder](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 付款接口|
| [/order/rate](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 评价接口|
| [/order/confirmReceive](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 确认收货|
| [/order/expressQuery](http://192.168.1.62/doc/pub_wiki/wikis/shop_api_page#)    | 查看物流|


#### (/basket)
| Path | Note |
| ---- | ---- |
| [/basket/list](https://github.com/shileishmily/YytRPC/wiki/shop-basket#1-%E8%B4%AD%E7%89%A9%E8%BD%A6)    | 购物车|
| [/basket/addGoods](https://github.com/shileishmily/YytRPC/wiki/shop-basket#2-%E6%B7%BB%E5%8A%A0%E5%95%86%E5%93%81%E5%88%B0%E8%B4%AD%E7%89%A9%E8%BD%A6)    | 添加商品到购物车|
| [/basket/updateGoods](https://github.com/shileishmily/YytRPC/wiki/shop-basket#3-%E4%BF%AE%E6%94%B9%E8%B4%AD%E7%89%A9%E8%BD%A6%E5%95%86%E5%93%81%E6%95%B0%E9%87%8F)    | 修改购物车商品数量|
| [/basket/deleteGoods](https://github.com/shileishmily/YytRPC/wiki/shop-basket#4-%E4%BB%8E%E8%B4%AD%E7%89%A9%E8%BD%A6%E5%88%A0%E9%99%A4%E5%95%86%E5%93%81)    | 从购物车删除商品|

#### (/personal)
| Path | Note |
| ---- | ---- |
| [/personal/home](https://github.com/shileishmily/YytRPC/wiki/shop-personal#1-%E4%B8%AA%E4%BA%BA%E4%B8%AD%E5%BF%83-%E9%A6%96%E9%A1%B5)    | 个人中心-首页|
| [/personal/setting](https://github.com/shileishmily/YytRPC/wiki/shop-personal#2-%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF%E8%AE%BE%E7%BD%AE%E9%A1%B5%E9%9D%A2%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)    | 个人信息设置|
| [/personal/auth](https://github.com/shileishmily/YytRPC/wiki/shop-personal#3-%E5%AE%9E%E5%90%8D%E8%AE%A4%E8%AF%81)    | 实名认证|
| [/personal/bindPhone](https://github.com/shileishmily/YytRPC/wiki/shop-personal#4-%E7%BB%91%E5%AE%9A%E6%89%8B%E6%9C%BA)    | 绑定手机|
| [/personal/trace](https://github.com/shileishmily/YytRPC/wiki/shop-personal#5-%E6%88%91%E7%9A%84%E8%B6%B3%E8%BF%B9)    | 我的足迹|


#### (/address)
| Path | Note |
| ---- | ---- |
| [/address/list](https://github.com/shileishmily/YytRPC/wiki/shop-address#1-%E6%94%B6%E8%B4%A7%E5%9C%B0%E5%9D%80)    | 收货地址|
| [/address/add](https://github.com/shileishmily/YytRPC/wiki/shop-address#2-%E6%B7%BB%E5%8A%A0%E6%94%B6%E8%B4%A7%E5%9C%B0%E5%9D%80)    | 添加收货地址|
| [/address/update](https://github.com/shileishmily/YytRPC/wiki/shop-address#3-%E4%BF%AE%E6%94%B9%E6%94%B6%E8%B4%A7%E5%9C%B0%E5%9D%80)    | 修改收货地址|
| [/address/delete](https://github.com/shileishmily/YytRPC/wiki/shop-address#4-%E5%88%A0%E9%99%A4%E6%94%B6%E8%B4%A7%E5%9C%B0%E5%9D%80)    | 删除收货地址|
| [/address/setDefault](https://github.com/shileishmily/YytRPC/wiki/shop-address#5-%E8%AE%BE%E4%B8%BA%E9%BB%98%E8%AE%A4%E6%94%B6%E8%B4%A7%E5%9C%B0%E5%9D%80)    | 设为默认收货地址|
| [/address/getDefaultAddr](https://github.com/shileishmily/YytRPC/wiki/shop-address#6-%E6%9F%A5%E8%AF%A2%E9%BB%98%E8%AE%A4%E6%94%B6%E8%B4%A7%E5%9C%B0%E5%9D%80)    | 查询默认收货地址|

#### (/collection)
| Path | Note |
| ---- | ---- |
| [/collection/list](https://github.com/shileishmily/YytRPC/wiki/shop-collect#1-%E6%94%B6%E8%97%8F%E7%9A%84%E5%AE%9D%E8%B4%9D)    | 收藏的宝贝|
| [/collection/cancel](https://github.com/shileishmily/YytRPC/wiki/shop-collect#2-%E5%8F%96%E6%B6%88%E6%94%B6%E8%97%8F%E7%9A%84%E5%AE%9D%E8%B4%9D)    | 取消收藏的宝贝|

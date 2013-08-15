## 什么是sinaads
sinaads是用来支持sina统一商业广告的展现的脚本，主要实现通过发送广告统一资源码（PDPS），从投放引擎中获取广告对应的数据，在页面上展现广告的功能。

从前端的角度来看，统一广告脚本解决了旧sina投放方式将所有广告位相关数据注入在页面上，造成页面加载数据过多，浪费流量，以及需要人工控制投放时间，轮播数等可能出现的问题。

## sinaads支持的广告类型
根据资源分析，旧代码分析，目前sinaads支持以下几种sina常用的广告类型。

### 跨栏广告CoupletMedia

### 视窗广告VideoWindowMedia

### 流媒体广告StreamMedia


### 全屏广告FullscreenMedia


### 背投广告BpMedia


### 普通块状广告EmbedMedia



## sinaads详细设计

### 投放方法
要投放一个广告，仅需在投放广告的位置填入下面的代码，其中data-ad-pdps=“xxxx”替换成该位置对应的统一资源码
```html
<script async charset="utf-8" src="http://d1.sina.com.cn/litong/zhitou/sianads/src/sinaads.js"></script>
<ins class="sinaads" data-ad-pdps="PDPS000000037694"></ins>
<script>
    (sinaads = window.sinaads || []).push({});
</script>
```
> 注意：sinaads.js可以在head或者body最后统一一次引入（当然，类似上面，你可以在每个区块都引入），甚至在文档中间任意地方引入，不会造成广告无法加载异常，但是需要注意的是，广告真正开始渲染的时间取决于此js在什么时候加载完成（确切的说，是初始化完成）


如果这个广告位有特殊的设置，你还可以对上文中的push的对象进行详细配置，如下：
```javascript
(sinaads = window.sinaads || []).push({
    element : HTMLDOMElement, //广告填充的具体容器，如果没有指定，就是指它上面紧跟的那个ins容器
    params : {
        sinaads_ad_width : 100, //广告宽度
        sinaads_ad_height : 100, //广告高度，
        sinaads_ad_pdps : 'PDPS2222', //资源吗
        sinaads_couplet_top : 10, //针对跨栏广告，距离顶部的高度
        sinaads_ad_delay : 5, //广告展现延迟时间，只针对非嵌入式块状广告
        ...   //其他扩展属性
    }
});
```

如果页面上有许多的广告位，那么你可能需要对广告位进行批量请求，那么，在`<head>`标签内增加下面这段代码：(素组内容为需要批量加载的广告资源码)
```html
<script>
        var sinaadsPerloadData = [
            'PDPS000000047211', 
            'PDPS000000042135', 
            'PDPS000000006450',
            'PDPS000000042135'
        ];
</script>
```
如果你想了解当前广告执行的详细过程，或者看到抛出的异常，在广告页面的url后面添加__sinaadToolkitDebug__参数即可
* ie7及以下，你可以看到下面的信息

![](https://raw.github.com/acelan86/sinaads/master/doc/images/KS{X8{1CII3022E~7{YJ4T6.jpg)
* 其他浏览器你可以在控制台中看到信息

![](https://raw.github.com/acelan86/sinaads/master/doc/images/CB311CD4-9097-4BA5-BC74-FEA68E0299CF.png)

### 主要流程
![](https://raw.github.com/acelan86/sinaads/master/doc/images/BF4D2768-DCA3-4CD7-AF97-31DA543B8AF9.png)
### 接口数据
请求接口
```text
http://sax.sina.com.cn/impress?
    rotate_count=0&   //轮播数，递增种子
    adunitid=PDPS000000005564,PDPS000000001111& //pdps，一个或多个
    TIMESTAMP=1373868393016&   //时间戳
    referral=http%3A%2F%2Fsports.sina.com.cn%2F&  //广告所在页面
    tgkw=%2F%2F&     //关键词定向，用逗号分割
    tgentry=%2F%2F&  //入口定向
    tgtpl=%2F%2F     //模板定向
```
响应接口
```json
{
    "type" : "kl", //kl-跨栏 lmt-流媒体 sc-视窗 hzh-画中画 tl-通栏 jx-矩形 dtl-短通栏 an-按钮 wzl-文字链
    "content" : [
      {
        "src" : ["url1", "url2", "url3"],
        "link" : ["link1", "link2", "link3"],
        "type" : "url", //url, html, js, image, flash, text
        "pv" : ["pv1", "pv2", "pv3"],
        "monitor" : ["monitor1", "monitor2", "monitor3"]
      },
      ...
    ],
    "mapUrl" : ["mapping1", "mapping2", "mapping3"],
    "id" : "pdps code",
    "size" : "width*height"
}
````
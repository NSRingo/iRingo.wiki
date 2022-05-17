## 简介
  * 保持模块启用,即可正常使用「来自APPLE的内容\来自APPLE的建议\Siri建议」  

  * 注:
    * 「询问Siri」(“Hey Siri.”)的搜索结果直接来源于`guzzoni.apple.com`,无法MitM改写请求
    * 「询问Siri」(“Hey Siri.”)的版本可被[定位服务](#定位服务)模块修改切换至海外版

## 使用说明
* 如启用本模块后未立刻生效，可按照下列步骤激活「来自APPLE的内容\来自APPLE的建议\Siri建议」:
  * 未装有SIM卡的iOS/iPadOS/macOS设备，可省略`✈️飞行模式`相关步骤
  1. 保持`Wi-Fi`或`有线网络`连接
  2. 启用`📍定位服务`模块（🇨🇳CN版除外，可辅以`全局代理`确保稳定）
  3. 开启`✈️飞行模式`
  4. 重新打开一次`地图`应用
  5. 此时应在`Surge`的`工具`-`最近请求`或`Loon`的`仪表`-`最近请求`或`Quantumult X`的`网络活动`中观察到:
     1. `基于网络的地区检测`的`gspe1-ssl.ls.apple.com`链接
     2. 激活`Siri建议`的`api.smoot.apple.com/bag`链接
  6. 执行一次Spotlight搜索，测试「来自APPLE的内容\来自APPLE的建议\Siri建议」是否正常工作
  7. 关闭`✈️飞行模式`
  8. 关闭`📍定位服务`模块
  9. 正常使用
  * 注:
    * 功能开启和变更，需要等待Siri搜索下一次获取下发配置文件时生效，等待时间1-12小时不等
    * 开关机、切换国家地区设置、飞行模式全局触发定位监测有概率手动触发Siri配置下发检测（注意开启您VPN的“开机自启”等相关功能以便截取到配置下发链接，如错过配置下发只能等待下一次自动检测）

## 辅助激活与切换「Siri建议」服务器地区的方式
* 不同地区的服务器提供的功能、搜索结果、建议有所不同，可通过下列手段刷新服务器（仅针对`旧版，用重写(Rewrite)功能修改为固定地区`的`Siri_Suggestions`）
  * macOS上关闭再开启`系统偏好设置`-`聚焦`-`Siri建议`
  * iOS上关闭再开启`设置`-`Siri与搜索`-`来自APPLE的内容`和`来自APPLE的建议`
  * 更改`设置`-`通用`-`语言与地区`-`地区`  
  * 等待约半小时，「Siri建议」会根据`基于网络的地区检测`结果向服务器`*.smoot.apple.com/bag`请求刷新区域设置与功能可用状态
  * 激活过程中采用不同的`Geo_Services_*.sgmodule`模块模拟不同地区的`基于网络的地区检测`结果

## 功能列表
  * 在以下位置及功能中可用:
    - [x] 聚焦搜索(Spotlight)
    - [x] 查询(Look Up)
    - [x] Safari浏览器(Safari)
      - [x] 视觉搜索(Visual Look Up)
      - [x] 智能历史记录
    - [x] 地图(Apple Maps)
    - [x] 新闻(Apple News)
    - [ ] 询问Siri(Ask Siri)
      - [x] 无SIM卡设备可被[定位服务](#定位服务)模块修改切换至海外版(维基百科)
      - [ ] SIM卡设备会因「MCC / MNC」检测回退至国内版(百度百科)
    - [x] 照片
      - [x] 视觉搜索(Visual Look Up)
    - [x] 电话
    - [x] 家庭
    - [x] 日历
    - [x] 提醒事项
    - [x] 通讯录
    - [x] 信息
    - [x] 邮件
  * 启用的功能:
    - [x] 来自APPLE的内容(CONTENT FROM APPLE)
    - [x] 来自APPLE的建议(SUGGESTIONS FROM APPLE)
    - [x] Siri建议(Siri Suggestions)
  * 已知可用的信息卡片:
    - [x] 天气 (已在`🆕新版Siri_Suggestions.*`中修复，搜索关键词`城市名 天气`或`天气 城市名`，例如`天气 上海`，不是所有城市都有天气搜索结果)
    - [x] Siri资料(Siri Knowledge)  截图:[macOS](../blob/main/ScreenShots/Siri%20Knowledge%20-%20Spotlight%20-%20macOS.png?raw=true "Siri Knowledge - Spotlight - macOS")
    - [x] Siri建议的网站(Siri Suggested Websites)
    - [x] 维基百科 (macOS端需要Surge启用“增强模式”)
    - [ ] 地图 (当地图为中国区时不显示内容，有知道解决方法或成因的请联系我)
    - [x] 体育  截图:[macOS](../blob/main/ScreenShots/Sports%20-%20Spotlight%20-%20macOS.png?raw=true "Sports - Spotlight - macOS") / [iOS](./ScreenShots/Sports%20-%20Spotlight%20-%20iOS.jpeg?raw=true "Sports - Spotlight - iOS")
    - [x] 股票  截图:[macOS](../blob/main/ScreenShots/Stock%20-%20Spotlight%20-%20macOS.png?raw=true "Stock - Spotlight - macOS")
    - [x] 航班  截图:[macOS](../blob/main/ScreenShots/Flights%20-%20Spotlight%20-%20macOS.png?raw=true "Flights - Spotlight - macOS")
    - [x] App Store\Mac App Store  截图:[macOS](../blob/main/ScreenShots/Mac%20App%20Store%20-%20Spotlight%20-%20macOS.png?raw=true "Mac App Store - Spotlight - macOS") / [iOS](../blob/main/ScreenShots/App%20Store%20-%20Spotlight%20-%20iOS.jpeg?raw=true "App Store - Spotlight - iOS")
    - [x] 电影 & 电视节目
      - [x] tv  截图:[macOS](../blob/main/ScreenShots/tv%20-%20Spotlight%20-%20macOS.png?raw=true "tv - Spotlight - macOS")
      - [x] iTunes
    - [x] 音乐
      - [x] Apple Music  截图:[macOS](../blob/main/ScreenShots/Apple%20Music%20-%20Spotlight%20-%20macOS.png?raw=true "Apple Music - Spotlight - macOS") / [iOS](../blob/main/ScreenShots/Apple%20Music%20-%20Spotlight%20-%20iOS.jpeg?raw=true "Apple Music - Spotlight - iOS")
      - [x] iTunes
    - [x] 新闻
    - [ ] Twitter集成 (官方功能列表中有此功能，有知道解决方法或成因的请联系我)

## 已知「Siri建议」服务器列表
* 可通过Surge的`工具`-`最近请求`或`请求查看器`或`Quantumult X`的`网络活动`查看最近的*.smoot.apple.com前缀判断当前服务器   

|  域名前缀  | 对应地区 | MitM |
|   :-:   |   :-:   |   :-:   |
|api|未知|有效|
|api-aka|未知|有效|
|api-glb|未知|有效|
|api-glb-apne|亚太东北|有效|
|api-glb-apse|亚太东南|有效|
|api-glb-usw|西美|有效|
|api-glb-euc|中欧|有效|
|api-glb-euw|西欧|有效|
|api-glb-nyc|纽约|未知|
|api-glb-ash|Nashua(US)|未知|
|api-glb-sjc|圣何塞|未知|
|api-glb-ams|阿姆斯特丹|未知|
|api-glb-fra|法兰克福|未知|
|api-glb-man|曼彻斯特|未知|
|api-glb-jnb|约翰内斯堡|未知|
|api-chi|芝加哥|未知|

## 配置方法
  * 方法1: 直接使用
    * 默认开启所有功能，地区设置为🇹🇼TW台湾，语言自动跟随系统语言。
  * 方法2: 配合`BoxJs`及订阅使用
    1. 安装`BoxJs`插件并更新引用资源或脚本:
      * [BoxJs官方说明文档](https://chavyleung.gitbook.io/boxjs/)
      * Loon: [boxjs.rewrite.loon.plugin](https://github.com/chavyleung/scripts/raw/master/box/rewrite/boxjs.rewrite.loon.plugin "BoxJs")
      * Quantumult X: [boxjs.rewrite.quanx.conf](https://github.com/chavyleung/scripts/raw/master/box/rewrite/boxjs.rewrite.quanx.conf "BoxJs")
      * Surge (Shadowrocket): [boxjs.rewrite.surge.sgmodule](https://github.com/chavyleung/scripts/raw/master/box/rewrite/boxjs.rewrite.surge.sgmodule "BoxJs")
      * Stash: [boxjs.rewrite.stash.stoverride](https://github.com/chavyleung/scripts/raw/master/box/rewrite/boxjs.rewrite.stash.stoverride "BoxJs")
    2. 安装本项目订阅:
       1. 安装BoxJs后一键订阅: [ iRingo](http://boxjs.com/#/sub/add/https%3A%2F%2Fgithub.com%2FVirgilClyne%2FiRingo%2Fblob%2Fmain%2Fbox%2FiRingo.boxjs.json%3Fraw%3Dtrue " iRingo")
       2. 浏览器访问[BoxJs.com](http://boxjs.com)，在[`订阅`](http://boxjs.com/#/sub)页面点击`+`复制粘贴添加本项目订阅: [iRingo.boxjs.json](../blob/main/box/iRingo.boxjs.json?raw=true " iRingo")
  * 方法3: 配合`argument`字段使用:
    * Loon、Surge:
      * 此方法可以将相关脚本及配置固化到Loon或Surge的配置文件中
      * 使用[@baranwang](https://github.com/baranwang)的[Surge模块Argument代理](https://sgmodule-argument-proxy.vercel.app/)直接生成带配置的专属模块[使用说明](https://github.com/baranwang/sgmodule-argument-proxy#readme)
      * 格式如下:
        * 🆕V3版:
      ```
      argument=Switch=true&CountryCode=TW&Domains=web,itunes,app_store,movies,restaurants,maps&Functions=flightutilities,lookup,mail,messages,news,safari,siri,spotlight,visualintelligence&Safari_Smart_History=true
      ```
    * Stash:
      * 此方法可以将相关脚本及配置固化到Stash的配置文件中
      * 格式如下:
        * 🆕V3版:
      ```
      argument: Switch=true&CountryCode=TW&Domains=web,itunes,app_store,movies,restaurants,maps&Functions=flightutilities,lookup,mail,messages,news,safari,siri,spotlight,visualintelligence&Safari_Smart_History=true
      ```

## 安装链接
### 🆕V2版
  * V2版，支持通过BoxJs面板控制具体功能，并且开启更多地区限制性功能
    * Shadowrocket:
      * 兼容性版本，将在Shadowrocket发布下个版本时移除
      * 🆕:[Siri.sgmodule](../blob/main/shadowrocket/Siri.sgmodule?raw=true " iRingo for Siri & Search")
    * Loon:
      * 需要2.1.18(377)及以上版本
      * 🆕:[Siri.plugin](../blob/main/plugin/Siri.plugin?raw=true " iRingo for Siri & Search")
    * Quantumult X:
      * ~~需要1.0.29(656)及以上版本~~
      * 增加兼容方案，Quantumult X商店版现在可以使用
      * 🆕:[Siri.qxrewrite](../blob/main/qxrewrite/Siri.qxrewrite?raw=true " iRingo for Siri & Search")
    * Surge (Shadowrocket):
      * 适用于iOS/iPadOS,不含macOS规则集的模块:
      * 🆕:[Siri.sgmodule](../blob/main/sgmodule/Siri.sgmodule?raw=true " iRingo for Siri & Search")
        * macOS用域名集:[Wikipedia_for_Look_Up.list](../blob/main/RuleSet/Wikipedia_for_Look_Up.list?raw=true "Wikipedia for Look Up")
        * 此域名集只作用于macOS的`词典`和维基百科搜索集成，且需要开启Surge的`增强模式`，iOS/iPadOS不需要此域名集，运行于M1处理器的Mac设备上的Loon与Quantumult X可能有效。
      * macOS/iOS通用模块:
      * 🆕针对策略组为`PROXY`的模块:[Siri_for_Uppercase_PROXY.sgmodule](../blob/main/sgmodule/Siri_for_Uppercase_PROXY.sgmodule?raw=true " iRingo for Siri & Search")
      * 🆕针对策略组为`Proxy`的模块:[Siri_for_Proxy.sgmodule](../blob/main/sgmodule/Siri_for_Proxy.sgmodule?raw=true " iRingo for Siri & Search") 
      * 🆕针对策略组为`🌑Proxy`的模块(如:DivineEngine):[Siri_for_DivineEngine.sgmodule](../blob/main/sgmodule/Siri_for_DivineEngine.sgmodule?raw=true " iRingo for Siri & Search") 
      * 🆕针对策略组为`Apple`的模块:[Siri_for_Apple.sgmodule](../blob/main/sgmodule/Siri_for_Apple.sgmodule?raw=true " iRingo for Siri & Search") 
      * 🆕针对策略组为`🍎Apple`的模块:[Siri_for_Apple_icon.sgmodule](../blob/main/sgmodule/Siri_for_Apple_icon.sgmodule?raw=true " iRingo for Siri & Search")
      * 🆕针对策略组为`🍎 Apple`的模块(如:Surgio):[Siri_for_Surgio.sgmodule](../blob/main/sgmodule/Siri_for_Surgio.sgmodule?raw=true " iRingo for Siri & Search")
      * 🆕针对策略组为`🍎 苹果服务`的模块(如:ACL4SSR):[Siri_for_ACL4SSR.sgmodule](../blob/main/sgmodule/Siri_for_ACL4SSR.sgmodule?raw=true " iRingo for Siri & Search") 
    * Stash:
      * 需要1.6.0(260)及以上版本
      * 🆕:[Siri.stoverride](../blob/main/stoverride/Siri.stoverride?raw=true " iRingo for Siri & Search")
### V1.5版
  * 已归档，不再更新
  * V1.5版，用脚本(Script)功能自动自动修改「来自APPLE的内容\来自APPLE的建议\Siri建议」的地区与语言设置为`设置`-`通用`-`语言与地区`相同设置的语言及地区（中国大陆地区无此服务，所以默认修改为台湾地区）。
    * Loon:
      * 1.5版:[Siri_Suggestions.plugin](../blob/main/Archive/plugin/Siri_Suggestions.plugin?raw=true " Enable Siri Suggestions")
    * Quantumult X:
      * 1.5版:[Siri_Suggestions.qxrewrite](../blob/main/Archive/qxrewrite/Siri_Suggestions.qxrewrite?raw=true " Enable Siri Suggestions")
    * Surge (Shadowrocket):
      * 适用于iOS/iPadOS,不含macOS规则集的模块:
      * 1.5版:[Siri_Suggestions.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions.sgmodule?raw=true " Enable Siri Suggestions")
        * macOS用域名集:[Wikipedia_for_Look_Up.list](./RuleSet/Wikipedia_for_Look_Up.list?raw=true "Wikipedia for Look Up")
        * 此域名集只作用于macOS的`词典`和维基百科搜索集成，且需要开启Surge的`增强模式`，iOS/iPadOS不需要此域名集，运行于M1处理器的Mac设备上的Loon与Quantumult X可能有效。
      * macOS/iOS通用模块:
      * 针对策略组为`PROXY`的模块:[Siri_Suggestions_for_Uppercase_PROXY.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_for_Uppercase_PROXY.sgmodule?raw=true " Enable Siri Suggestions")
      * 针对策略组为`Proxy`的模块:[Siri_Suggestions_for_Proxy.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_for_Proxy.sgmodule?raw=true " Enable Siri Suggestions") 
      * 针对策略组为`🌑Proxy`的模块(如:DivineEngine):[Siri_Suggestions_for_DivineEngine.sgmodule](../blob/main/Archive/sgmodule/archive/Siri_Suggestions_for_DivineEngine.sgmodule?raw=true " Enable Siri Suggestions") 
      * 针对策略组为`Apple`的模块:[Siri_Suggestions_for_Apple.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_for_Apple.sgmodule?raw=true " Enable Siri Suggestions") 
      * 针对策略组为`🍎Apple`的模块:[Siri_Suggestions_for_Apple_icon.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_for_Apple_icon.sgmodule?raw=true " Enable Siri Suggestions")
      * 针对策略组为`🍎 Apple`的模块(如:Surgio):[Siri_Suggestions_for_Surgio.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_for_Surgio.sgmodule?raw=true " Enable Siri Suggestions")
      * 针对策略组为`🍎 苹果服务`的模块(如:ACL4SSR):[Siri_Suggestions_for_ACL4SSR.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_for_ACL4SSR.sgmodule?raw=true " Enable Siri Suggestions") 
    * Stash:
      * 1.5版:[Siri_Suggestions.stoverride](../blob/main/Archive/stoverride/Siri_Suggestions.stoverride?raw=true " Enable Siri Suggestions")
    * Clash:
      * 规则组:[Wikipedia_for_Look_Up.yaml](../blob/main/RuleSet/Wikipedia_for_Look_Up.yaml?raw=true "Wikipedia for Look Up")
      * 此规则组只作用于启用macOS的`词典`和维基百科搜索集成(此功能独立于Siri建议，所以可由Clash激活)。
### V1版
  * 已归档，不再更新
  * V1版，用重写(Rewrite)功能修改为固定地区
    * Loon:
      * 旧版，用重写修改地区为🇹🇼TW:[Siri_Suggestions_TW.plugin](../blob/main/Archive/plugin/Siri_Suggestions_TW.plugin?raw=true " Enable Siri Suggestions 🇹🇼TW")
      * 旧版，用重写修改地区为🇯🇵JP:[Siri_Suggestions_JP.plugin](../blob/main/Archive/plugin/Siri_Suggestions_JP.plugin?raw=true " Enable Siri Suggestions 🇯🇵JP")
      * 旧版，用重写修改地区为🇺🇸US:[Siri_Suggestions_US.plugin](../blob/main/Archive/plugin/Siri_Suggestions_US.plugin?raw=true " Enable Siri Suggestions 🇺🇸US")
    * Quantumult X:
      * 旧版，用重写修改地区为🇹🇼TW:[Siri_Suggestions_TW.qxrewrite](../blob/main/Archive/qxrewrite/Siri_Suggestions_TW.qxrewrite?raw=true " Enable Siri Suggestions 🇹🇼TW") (Author:@edgexyz)
      * 旧版，用重写修改地区为🇯🇵JP:[Siri_Suggestions_JP.qxrewrite](../blob/main/Archive/qxrewrite/Siri_Suggestions_JP.qxrewrite?raw=true " Enable Siri Suggestions 🇯🇵JP")
      * 旧版，用重写修改地区为🇺🇸US:[Siri_Suggestions_US.qxrewrite](../blob/main/Archive/qxrewrite/Siri_Suggestions_US.qxrewrite?raw=true " Enable Siri Suggestions 🇺🇸US") (Author:@edgexyz)
    * Surge (Shadowrocket):
      * 适用于iOS/iPadOS,不含macOS规则集的模块:
      * 旧版，用重写修改地区为🇹🇼TW:[Siri_Suggestions_TW.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_TW.sgmodule?raw=true " Enable Siri Suggestions 🇹🇼TW")
      * 旧版，用重写修改地区为🇯🇵JP:[Siri_Suggestions_JP.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_JP.sgmodule?raw=true " Enable Siri Suggestions 🇯🇵JP")
      * 旧版，用重写修改地区为🇺🇸US:[Siri_Suggestions_US.sgmodule](../blob/main/Archive/sgmodule/Siri_Suggestions_US.sgmodule?raw=true " Enable Siri Suggestions 🇺🇸US")
        * macOS用域名集:[Wikipedia_for_Look_Up.list](../blob/main/RuleSet/Wikipedia_for_Look_Up.list?raw=true "Wikipedia for Look Up")
        * 此域名集只作用于macOS的`词典`和维基百科搜索集成，且需要开启Surge的`增强模式`，iOS/iPadOS不需要此域名集，运行于M1处理器的Mac设备上的Loon与Quantumult X可能有效。

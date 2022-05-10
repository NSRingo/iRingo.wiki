## 简介
  * 保持模块/规则启用,即可让此网关下属终端设备正常直连使用「iCloud 专用代理」。
  
  * 注:
    * 🆕iOS 15.2起，Wi-Fi设置中的`iCloud专用代理`选项变更为`限制IP地址追踪`,启用并生效后不再有Wi-Fi设置中的DNS进行域名解析，猜测由下列DOH解析
    * iCloud 专用代理本质为TUN模式透明代理，所以与本机TUN模式VPN冲突，解决方法待验证。
    * 启用模块/规则的设备自身无法解锁/使用「iCloud 专用代理」（待验证）。
    * 仅在`Surge for Mac`的`网关模式`下通过测试，未在`Surge for iOS`的`Wi-Fi访问`测试过。
    * 「可用性验证」环节依旧需要走代理（域名列表待优化），「专用代理」自身流量为直链访问，落地服务器取决于「可用性验证」环节指向的代理服务器。
    * 一旦「专用代理」启用工作，除iCloud专用代理相关检测域名外，其余`邮件`和`Safari浏览器`流量将不再暴露于「专用代理」之外。
    * 「专用代理」访问采用QUIC(UDP,443)技术，相关服务器由Akamai、Fastly 和Cloudflare提供，请保证自身直连访问这些服务良好，居住地及运营商网络质量堪忧请自己想办法解决。
    * 相关介绍请见:https://developer.apple.com/cn/support/prepare-your-network-for-icloud-private-relay/
    * 出口IP列表:https://mask-api.icloud.com/egress-ip-ranges.csv

## 激活方式
  * 因为目前没有稳定触发`专用代理`当前地区可用性检测的方法，所以建议重新开机来手动触发检测
  * 未装有SIM卡或设置了SIM卡PIN的iOS/iPadOS/macOS设备，可省略`✈️飞行模式`相关步骤
  1. 在充当网关的`Surge for macOS`上启用`Apple_iCloud_Private_Relay.getaway.sgmodule`模块
  2. 在`Surge for macOS`中指定相关代理线路为🇺🇸美国或其他可用地区,或者`全局模式`
  3. 打开终端设备的`✈️飞行模式`后`关机`
  4. 重新将终端设备`开机`,解锁屏幕但不关闭`✈️飞行模式`或不输入SIM卡PIN，等待设备连接`Wi-Fi`或`有线网络`通过`专用代理可用性`验证
  5. 此时应在`Surge for macOS`的`请求查看器`中观察到:
     1. 检测iCloud中是否包含`专用代理订阅(networking.privacy.subscriber)`的链接`p*-acsegateway.icloud.com`，且请求头`X-MMe-Country`是`TW`
     2. 包含可用性检测的`获取专用代理验证令牌`链接：`https://mask-api.icloud.com/v*/fetchAuthTokens`
     3. 包含代理服务器分配的`获取专用代理配置文件`链接：`https://mask-api.icloud.com/v*_*/fetchConfigFile`(非必需、首次启用`专用代理`或周期性更新)
  6. 关闭终端设备`✈️飞行模式`或输入SIM卡PIN
  7. 打开终端设备`设置`-`Apple ID`-`iCloud`-`专用代理（Beta版）`，此时应是[解锁状态说明](#解锁状态说明-1)中的`解锁成功`状态
  8. 正常使用

## 解锁状态说明
|  不支持  |  可用  |  暂不可用  |  流量审核  |  关闭  |
| :---: | :---: | :---: | :---: | :---: |
| 未通过地区检测 | 已成功通过地区检测 | 与iCloud的QUIC连接被阻止 | 与iCloud专用代理的连接被阻止 | 此网络的专用代理已关闭 |
| 请重新启动设备，在`✈️飞行模式`或SIM卡锁定下，通过`Wi-Fi`或`有线网络`再次执行解锁步骤 | 可以正常使用 | 请检查当前网络对QUIC(UDP,443)流量的Block、QoS或Drop情况 | 请检查至`mask.icloud.com`与`mask-h2.icloud.com`的连接情况 | 请在此`Wi-Fi`或`有线网络`的设置中打开`iCloud专用代理` |
|<p> **此国家或地区尚不支持专用代理。** <br> {国家或地区}尚不支持专用代理。当您在支持的国家或地区联网时，可将其打开。</p>|<p> 无说明 </p>|<p> **由于技术问题，专用代理暂时不可用。** <br> 问题解决时将自动恢复工作。 </p>|<p> **专用代理已对“{当前网络}”关闭** <br> 专用代理不受此网络支持或已在Wi-Fi设置中关闭。专用代理关闭时，此网络可监控您的互联网活动，且您的IP地址将不会对已知跟踪器或网站隐藏。</p>|<p> **专用代理已对“{当前网络}”关闭** <br> 使用“{当前网络}”时，网站和跟踪器可获取您的互联网地址。</p>|
|![🔒不支持截图](./ScreenShots/iCloud%20Private%20Relay%20-%20Not%20Supported%20-%20iOS.jpeg?raw=true "iCloud Private Relay - Not Supported - iOS")|![🔓可用截图](./ScreenShots/iCloud%20Private%20Relay%20-%20Avaliable%20-%20iOS.jpeg?raw=true "iCloud Private Relay - Avaliable - iOS")|![🔒暂不可用截图](./ScreenShots/iCloud%20Private%20Relay%20-%20Temporarily%20Unavaliable%20-%20iOS.jpeg?raw=true "iCloud Private Relay - Temporarily Unavaliable - iOS")|![🔒流量审核截图](./ScreenShots/iCloud%20Private%20Relay%20-%20Network%20Traffic%20Audits%20-%20iOS.jpeg?raw=true "iCloud Private Relay - Network Traffic Audits - iOS")|![🔒关闭截图](./ScreenShots/iCloud%20Private%20Relay%20-%20Turned%20Off%20-%20iOS.jpeg?raw=true "iCloud Private Relay - Turned Off - iOS")|

## 功能列表
  * 在以下位置及功能中可用: 
    - [x] 邮件(Mail)
    - [x] Safari浏览器(Safari)
      - [x] WebKit(WebKit Networking)
    - [x] DNS查询(DNS resolution queries)
      - [x] https://doh.dns.apple.com/dns-query
      - [x] https://mask.icloud.com/dns-query
      - [x] https://oblivious.r15.doh.dns.akasecure.net/dns-query
      - [x] https://odoh.cloudflare-dns.com/dns-query
    - [x] 不安全的 http app 流量(insecure http app traffic)

## 安装链接
### `Surge for macOS`with`网关模式`
  * Surge:
  * 不含规则集的模块:[iCloud_Private_Relay_Gateway.sgmodule](./sgmodule/iCloud_Private_Relay_Gateway.sgmodule?raw=true " Enable iCloud Private Relay on gateway")
    * 域名集:
      * QUIC代理流量:[iCloud_Private_Relay_QUIC.list](./RuleSet/iCloud_Private_Relay_QUIC.list?raw=true "iCloud Private Relay QUIC")
      * 检测与配置流量:[iCloud_Private_Relay_Configs.list](./RuleSet/iCloud_Private_Relay_Configs.list?raw=true "iCloud Private Relay Configs")
  * 预置策略组的模块:
    * 针对策略组为`PROXY`的模块:[iCloud_Private_Relay_Gateway_for_Uppercase_PROXY.sgmodule](./sgmodule/iCloud_Private_Relay_Gateway_for_Uppercase_PROXY.sgmodule?raw=true " Enable iCloud Private Relay on gateway")
    * 针对策略组为`Proxy`的模块:[iCloud_Private_Relay_Gateway_for_Proxy.sgmodule](./sgmodule/iCloud_Private_Relay_Gateway_for_Proxy.sgmodule?raw=true " Enable iCloud Private Relay on gateway")
    * 针对策略组为`🌑Proxy`的模块(如:DivineEngine):[iCloud_Private_Relay_Gateway_for_DivineEngine.sgmodule](./sgmodule/iCloud_Private_Relay_Gateway_for_DivineEngine.sgmodule?raw=true " Enable iCloud Private Relay on gateway")
    * 针对策略组为`Apple`的模块:[iCloud_Private_Relay_Gateway_for_Apple.sgmodule](./sgmodule/iCloud_Private_Relay_Gateway_for_Apple.sgmodule?raw=true " Enable iCloud Private Relay on gateway")
    * 针对策略组为`🍎Apple`的模块:[iCloud_Private_Relay_Gateway_for_Apple_icon.sgmodule](./sgmodule/iCloud_Private_Relay_Gateway_for_Apple_icon.sgmodule?raw=true " Enable iCloud Private Relay on gateway")
    * 针对策略组为`🍎 Apple`的模块(如:Surgio):[iCloud_Private_Relay_Gateway_for_Surgio.sgmodule](./sgmodule/iCloud_Private_Relay_Gateway_for_Surgio.sgmodule?raw=true " Enable iCloud Private Relay on gateway")
    * 针对策略组为`🍎 苹果服务`的模块(如:ACL4SSR):[iCloud_Private_Relay_Gateway_for_ACL4SSR.sgmodule](./sgmodule/iCloud_Private_Relay_Gateway_for_ACL4SSR.sgmodule?raw=true " Enable iCloud Private Relay on gateway")
### `Clash`
  * Clash:
    * 规则组:[iCloud_Private_Relay.yaml](./RuleSet/iCloud_Private_Relay.yaml?raw=true "iCloud Private Relay")

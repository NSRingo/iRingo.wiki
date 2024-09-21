```
⚠️注意，Apple 于 2024 年 5 月 13 日升级了 TestFlight API 鉴权方式，多账户保存及切换 功能已失效
```

# 简介
  * 全面自定义「TestFlight」。

  * 注:
    * 

# 使用说明
## 🆕V3版
* 🚧施工中

# 功能列表
## 🆕V3版
  * 自定义TestFlight登录商店地区
  * ~~多账户保存及切换~~（默认关闭，需要在[🧰 BoxJs](./🧰-BoxJs)中保存和切换账号信息）
  * 强制启用通用应用支持（测试中，默认开启，解除开发者对TF中app的iOS/iPadOS/macOS(AppleSilicon)平台限制）

# 安装链接
## 🆕V3版
  * Loon:
    * 🆕点击一键安装: [TestFlight.plugin](https://api.boxjs.app/loon/import?plugin=https://github.com/VirgilClyne/iRingo/raw/main/plugin/TestFlight.plugin " iRingo: ✈ TestFlight") 
    * `插件`链接: [TestFlight.plugin](../raw/main/plugin/TestFlight.plugin " iRingo: ✈ TestFlight")
  * Quantumult X:
    * 🆕点击一键安装: [TestFlight.snippet](https://api.boxjs.app/quanx/add-resource?remote-resource=%7B%22rewrite_remote%22%3A%5B%22https%3A%2F%2Fgithub.com%2FVirgilClyne%2FiRingo%2Fraw%2Fmain%2Fsnippet%2FTestFlight.snippet%2Ctag%3D%EF%A3%BF%20iRingos%3A%20TestFlight%22%5D%7D " iRingo: ✈ TestFlight")
    * `重写`链接: [TestFlight.snippet](../raw/main/snippet/TestFlight.snippet " iRingo: ✈ TestFlight")
  * Surge (Shadowrocket):
    * 🆕点击一键安装(Shadowrocket): [TestFlight.sgmodule](https://api.boxjs.app/shadowrocket/install?module=https://github.com/VirgilClyne/iRingo/raw/main/sgmodule/TestFlight.sgmodule " iRingo: ✈ TestFlight")
    * 🆕点击一键安装(Surge): [TestFlight.sgmodule](https://api.boxjs.app/surge/install-module?url=https://github.com/VirgilClyne/iRingo/raw/main/sgmodule/TestFlight.sgmodule " iRingo: ✈ TestFlight")
    * `模块`链接: [TestFlight.sgmodule](../raw/main/sgmodule/TestFlight.sgmodule " iRingo: ✈ TestFlight")
  * Stash:
    * 🆕点击一键安装: [TestFlight.stoverride](https://link.stash.ws/install-override/github.com/VirgilClyne/iRingo/raw/main/stoverride/TestFlight.stoverride " iRingo: ✈ TestFlight")
    * `覆写`链接: [TestFlight.stoverride](../raw/main/stoverride/TestFlight.stoverride " iRingo: ✈ TestFlight")

# 更新日志
  * v3.0.0
    * 优化与修复
      1. 重构代码
      2. 修复Bug
  * v1.4.6-request
  * v1.2.3-response
    * 优化与修复
      1. 增加兑换邀请链接(ru)支持
      2. 增加消息推送链接(messages)支持
      3. 分离headers与data缓存路径
      4. 兼容HTTP/2与HTTP/1.1
  * v1.3.12-request
  * v1.1.4-response
    * 优化与修复
      1. 增加邮件邀请链接(invite)支持
  * v1.3.11-request
  * v1.1.3-response
    * 功能更新
      1. 强制启用通用应用支持（测试中，默认开启，解除开发者对TF中app的iOS/iPadOS/macOS(AppleSilicon)平台限制）
  * First Released
  * v1.3.10-request
  * v1.0.8-response
    * 功能更新
      1. 自定义TestFlight登录商店地区
      2. 多账户保存及切换（默认关闭）
  * v1.3.0-request
  * v1.0.0-response
    * 功能更新
      1. 暂时移除保存并替换iTunes Store Cookie
      2. 增加保存和替换账户UUID和重放验证信息
  * v1.2.1-request
    * 功能更新
      1. 支持自定义TestFlight安装app时商店地区
    * 优化与修复
      1. 增加日志输出
  * v1.1.0-request
    * 功能更新
      1. 支持保存并替换iTunes Store Cookie
  * v1.0.0-request
    * 功能更新
      1. 支持自定义TestFlight登录商店地区

## 简介
  * 保持模块启用，即可自定义TV app功能与语言支持。

  * 注:
    * 🇨🇳CN区账号无效
    * 使用Apple_TV模块时如账号所在地区不提供简体中文(zh-Hans)元数据，将按照账号所在区提供的语言回退
    * 「体育节目」及「儿童」直接调用US地区页面及功能
    * macOS版Apple TV app不支持第三方流媒体平台关联及媒体库调用及播放记录同步，故调用iPad版，关联操作请在iOS/iPadOS/tvOS设备上完成。
    * macOS版Apple TV app不支持「体育节目」相关功能，故调用iPad版。
    * tvOS等设备，非本机运行`Loon`、`Quantumult X`、`Surge`的情况下，需要安装与代理设备相同的`CA证书`以进行MitM。

## 使用说明
  * 如启用本模块后重新打开`Apple TV`未生效，可按照下列步骤激活:
    1. 打开`TV app`(`TV`或`视频`)
    2. 点击右上角头像
    3. 点击`退出登录`
    4. 重新输入`Apple ID`与`密码`登入（🇨🇳CN地区账号无效）
    5. 此时应在`Surge`的`最近请求`或`Quantumult X`的`网络活动`中观察到:
      1. `TV app`的`https://uts-api.itunes.apple.com/uts/v3/configitions`链接
    6. 查看`TV app`的`立即观看`页面是否有`儿童`一个二级入口(iOS/iPadOS)
    7. 查看`TV app`的标签栏是否有`立即观看`、`原创内容`、`商店`、`体育节目`、`资料库`五个标签页按钮(iOS/iPadOS)
    8. 查看`TV app`的标签栏是否有`立即观看`、`tv+`、`商店`、`体育节目`、`儿童`、`资料库`六个标签页按钮(macOS/tvOS)
    9. 如没有请完全重开一次app
    10. Enjoy

## 功能列表
  * 混合区域支持
    * 默认混合账号所在区(`立即观看`、`电影`)，新加坡(`tv+`、`原创内容`、`搜索`、`人物`)，`美国(`电视节目`、`体育节目`、`儿童`)三个地区的内容
  * 多语言支持
    * 影片详情页语言自动回退
    * 可自定义语言优先级，默认顺序为`简体中文（新加坡）` => `繁体中文（台湾）` => `英语（美国）`
  * 解除客户端平台限制
    * 为macOS、Android TV、Web版`TV app`启用第三方供应商(如: Disney+,Prime Video等)影片库和服务集成
  * 硬件及平台
    - [x] macOS
    - [x] iPad
    - [x] iPhone
    - [x] Apple TV (需Surge for macOS的`网关模式`或Loon的`代理服务器`等) 
    - [ ] Android TV (需Surge for macOS的`网关模式`或Loon的`代理服务器`等) (Android TV效果待测试，不确定是否可用)
    - [ ] Web(待测试，不确定是否可用)
  * 分类页面
    - [x] 立即观看
    - [x] TV+（iOS/iPadOS版客户端为`原创内容`）
    - [x] 商店 (`电影`、`电视节目`为`商店`二级菜单)
    - [x] 体育节目 (macOS版客户端无关注「喜爱的球队」功能和显示比分功能)
    - [x] 儿童 (iOS版客户端为`立即观看`二级菜单)
    - [x] 资料库
    - [x] 搜索

## 安装链接
### 🆕V2版
  * Loon:
    * 🆕[TV.plugin](../blob/main/plugin/TV.plugin?raw=true " iRingo for TV app") 
  * Quantumult X:
    * 🆕[TV.qxrewrite](../blob/main/qxrewrite/TV.qxrewrite?raw=true " iRingo for TV app")
  * Surge (Shadowrocket):
    * 🆕[TV.sgmodule](../blob/main/sgmodule/TV.sgmodule?raw=true " iRingo for TV app")
  * Stash:
    * 🆕[TV.stoverride](../blob/main/stoverride/TV.stoverride?raw=true " iRingo for TV app")

### V1版
  * 已归档，不再更新
  * Loon:
    * [Apple_TV.plugin](../blob/main/Archive/plugin/Apple_TV.plugin?raw=true " Enable Apple TV app") 
  * Quantumult X:
    * [Apple_TV.qxrewrite](../blob/main/Archive/qxrewrite/Apple_TV.qxrewrite?raw=true " Enable Apple TV app")
  * Surge (Shadowrocket):
    * 语言为简体中文(zh-Hans):[Apple_TV.sgmodule](../blob/main/Archive/sgmodule/Apple_TV.sgmodule?raw=true " Enable Apple TV app")
    * 语言为英语(EN):[Apple_TV_EN.sgmodule](../blob/main/Archive/sgmodule/Apple_TV_EN.sgmodule?raw=true " Enable Apple TV app")
  * Stash:
    * [Apple_TV.stoverride](../blob/main/Archive/stoverride/Apple_TV.stoverride?raw=true " Enable Apple TV app")
## 简介
  * 保持模块启用,即可在全设备平台解锁TV app全部已知功能，Apple_TV模块优先使用简体中文(zh-Hans)，Apple_TV_EN模块使用英语(EN)。

  * 注:
    * 🇨🇳CN区账号无效
    * 使用Apple_TV模块时如账号所在地区不提供简体中文(zh-Hans)元数据，将按照账号所在区提供的语言回退
    * 「体育节目」及「儿童」直接调用US地区页面及功能
    * macOS版Apple TV app不支持第三方流媒体平台关联及媒体库调用及播放记录同步，故调用iPad版，关联操作请在iOS/iPadOS/tvOS设备上完成。
    * macOS版Apple TV app不支持「体育节目」相关功能，故调用iPad版。
    * tvOS等设备，非本机运行`Loon`、`Quantumult X`、`Surge`的情况下，需要安装与代理设备相同的`CA证书`以进行MitM。

## 使用说明
  * 如启用本模块后重新打开`Apple TV`未生效，可按照下列步骤激活:
    1. 打开`Apple TV`app
    2. 点击右上角头像
    3. 点击`退出登录`
    4. 重新输入`Apple ID`与`密码`登入（🇨🇳CN地区账号无效）
    5. 此时应在`Surge`的`最近请求`或`Quantumult X`的`网络活动`中观察到:
      1. `Apple TV`的`https://uts-api.itunes.apple.com/uts/v3/configitions`链接
    6. 查看`Apple TV`app的`立即观看`页面是否有`儿童`一个二级入口(iOS/iPadOS)
    7. 查看`Apple TV`app的标签栏是否有`立即观看`、`原创内容`、`商店`、`体育节目`、`资料库`五个标签页按钮(iOS/iPadOS)
    8. 查看`Apple TV`app的标签栏是否有`立即观看`、`tv+`、`商店`、`体育节目`、`儿童`、`资料库`六个标签页按钮(macOS/tvOS)
    9. 如没有请重开一次app
    10. 正常使用

## 功能列表
  * 硬件及平台
    - [x] macOS
    - [x] iPad
    - [x] iPhone
    - [x] Apple TV (需Surge for Mac`网关模式`或Quantumult X`代理服务器`等) (Quantumult X效果待测试，不确定是否可用)
    - [ ] Android TV (需Surge for Mac`网关模式`或Quantumult X`代理服务器`等) (Android TV效果待测试，不确定是否可用)
    - [ ] Web(待测试，不确定是否可用)
  * 分类页面
    - [x] 立即观看
    - [x] TV+
    - [x] 商店 (电影、电视节目为`商店`二级菜单)
    - [x] 体育节目 (macOS无关注「喜爱的球队」功能和显示比分功能)
    - [x] 儿童 (iOS/iPadOS为`立即观看`二级菜单)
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
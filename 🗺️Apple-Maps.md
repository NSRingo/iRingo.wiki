## 简介
  * 保持模块启用,即可强制「Apple Maps」始终为特定版本。

  * 注:
    * iOS 15.1起，Apple Maps为🇨🇳CN时，`指南针`无经纬度与海拔

## 激活方式
* 如启用本模块后重新打开`地图`未生效，可按照下列步骤激活:
  * 未装有SIM卡的iOS/iPadOS/macOS设备，可省略`✈️飞行模式`相关步骤
  1. 保持`Wi-Fi`或`有线网络`连接
  2. 启用`Apple_Maps_*.sgmodule`模块
  3. 开启`✈️飞行模式`
  4. 重新打开一次`地图`应用
  5. 此时应在`Surge`的`最近请求`或`Quantumult X`的`网络活动`中观察到:
     1. `基于网络的地区检测`的`gspe1-ssl.ls.apple.com`链接
     2. 设置`地图`区域的`gspe35-ssl.ls.apple.com`链接
  6. 查看地图角标是否有`高德地图`
  7. 关闭`✈️飞行模式`
  8. 正常使用

## 安装链接
  * Loon:
    * 修改Apple Maps为🇺🇸US:[Apple_Maps.plugin](./plugin/Apple_Maps.plugin?raw=true " Redirect Apple Maps to 🇺🇸US")
    * 修改Apple Maps为🇨🇳CN:[Apple_Maps_CN.plugin](./plugin/Apple_Maps_CN.plugin?raw=true " Redirect Apple Maps to 🇨🇳CN")
  * Quantumult X:
    * 修改Apple Maps为🇺🇸US:[Apple_Maps.qxrewrite](./qxrewrite/Apple_Maps.qxrewrite?raw=true " Redirect Apple Maps to 🇺🇸US")
    * 修改Apple Maps为🇨🇳CN:[Apple_Maps_CN.qxrewrite](./qxrewrite/Apple_Maps_CN.qxrewrite?raw=true " Redirect Apple Maps to 🇨🇳CN")
  * Surge (Shadowrocket):
    * 修改Apple Maps为🇺🇸US:[Apple_Maps.sgmodule](./sgmodule/Apple_Maps.sgmodule?raw=true " Redirect Apple Maps to 🇺🇸US")
    * 修改Apple Maps为🇨🇳CN:[Apple_Maps_CN.sgmodule](./sgmodule/Apple_Maps_CN.sgmodule?raw=true " Redirect Apple Maps to 🇨🇳CN")

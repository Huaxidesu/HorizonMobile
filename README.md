# HorizonMobile

面向 Minecraft 1.7.10（GTNH / Thermos）服务端的 AE 网络监控与手机端连接模组，配套 HorizonApp 使用。HorizonMobile 是 Horizon 系列的后端组件，原项目名为 AEMobile。

## 功能

- 查询 AE 网络中的物品、流体与神秘时代源质。
- 提交合成计划并查看合成 CPU 进度。
- 提供自定义 TCP 服务供 HorizonApp 连接。
- 导出物品、流体、源质图标供图标库工具构建分发。
- 可选渲染 ServerUtilities 现代 TAB 页眉页脚，文案由 HorizonBridge 下发。

## 指令

- 主入口：`/horizon`
- 长期兼容别名：`/aemobile`
- 客户端图标导出主入口：`/horizonicons`
- 旧图标导出别名：`/aemobileicons`

新旧入口共用处理逻辑与配置。为保持既有服务器、配置和客户端兼容，Forge mod id 仍为 `aemobile`，配置名称、历史主指令 `/horizon`、图标导出指令 `/horizonicons` 与手机端连接协议均沿用；这些内部标识不代表产品名称。

## 配置

首次启动生成服务端配置。主要配置包括 TCP 监听端口、手机聊天、代理桥联动、运行统计与调试开关；正式部署保持调试关闭。

## 构建

需要 Java 8，使用仓库内 Gradle Wrapper：

```bash
./gradlew build -x test --offline
```

产物位于 `build/libs/`。

## 相关项目

- [HorizonApp](https://github.com/Huaxidesu/HorizonApp)：手机端。
- [HorizonChat](https://github.com/Huaxidesu/HorizonChat)：聊天格式化、跨服转发与服务端公告。
- [HorizonBridge](https://github.com/Huaxidesu/HorizonBridge)：代理命令桥、TAB 下发与维护提示。
- [HorizonSkin](https://github.com/Huaxidesu/HorizonSkin)：可选的客户端皮肤渲染扩展，复用 HorizonChat 的本地 SkinCache。
- [HorizonIcoOutput](https://github.com/Huaxidesu/HorizonIcoOutput)：图标库构建与分发工具。

本项目修改自 [koiNoCirculation/AEMobile](https://github.com/koiNoCirculation/AEMobile)。原版通过 HTTP 与 WebUI 提供监控；HorizonMobile 移除了 Tomcat 与 WebUI，改为自定义 TCP 协议供手机端直接连接。

## 产物

- `horizonmobile-1.7.10-<版本>.jar`：服务端完整包，也可作为客户端完整包。
- `horizonmobile-client-1.7.10-<版本>.jar`：精简客户端包，由完整包移除服务端协议依赖生成，不用于服务端。

## 许可
MIT。

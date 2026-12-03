<div align="center">

![LOGO](http://bot.ziyi.asia/VanBot_logo.png)

</div>

# VanBot

多平台机器人方案，Node.js 实现。业务代码只面对统一的事件、消息段和会话能力，各平台的协议差异由适配器承担。

整个项目按职责拆成七个仓库：

| 仓库 | 内容 | 状态 |
| --- | --- | --- |
| **VanBot** | 本仓库。总体说明、市场清单、问题分流 | — |
| [VanBot.Core](https://github.com/Van-Zone/VanBot.Core) | 框架内核：事件流水线、能力体系、插件与适配器管理、网页控制台、Windows 桌面端 | 可用 |
| [VanBot.Adapter](https://github.com/Van-Zone/VanBot.Adapter) | 公开协议适配器 | 迁移中，当前随 Core 分发 |
| [VanBot.Plugin](https://github.com/Van-Zone/VanBot.Plugin) | 官方插件 | 迁移中，当前只有示例 |
| [mcif-host](https://github.com/Van-Zone/mcif-host) | 萌尘（mcif）DLL 插件宿主，独立进程，可脱离本框架用 | 可用 |
| [xlz-host](https://github.com/Van-Zone/xlz-host) | 小栗子（xlz）C# 插件宿主，独立进程，可脱离本框架用 | 可用 |
| [txt-lexicon](https://github.com/Van-Zone/txt-lexicon) | 手机 txt 词库引擎，解析/执行/持久化 | 可用 |

三个工具仓是独立工具，不依赖本框架，只是附带一份可选的接入代码；运行时需要的第三方插件与运行库自备，各自的授权条件自行确认。

## 快速开始

```bash
git clone https://github.com/Van-Zone/VanBot.Core.git
cd VanBot.Core/app
npm install
cp config.example.json config.json     # Windows: copy config.example.json config.json
npm start
```

打开 `http://127.0.0.1:8888/`，首次访问设置控制台密码。示例配置只启用 sandbox，不连任何平台就能在模拟器里试插件。

需要 Windows 桌面端的，在 `VanBot.Core` 目录下执行：

```powershell
powershell -ExecutionPolicy Bypass -File desktop-shell\build.ps1
```

产物是 `dist/VanBotDesktop.exe`。详细说明见 [Core 仓库](https://github.com/Van-Zone/VanBot.Core) 和文档站。

## 市场清单

`market/` 下是两份静态清单，Core 的 `config.json` 里把 `adapterApi`、`pluginApi` 指向它们的地址就能开启在线安装：

```json
{
  "adapterApi": "https://raw.githubusercontent.com/Van-Zone/VanBot/main/market/adapters.json",
  "pluginApi": "https://raw.githubusercontent.com/Van-Zone/VanBot/main/market/plugins.json"
}
```

清单格式、文件路径规则和风险扫描见 [market/README.md](market/README.md)。留空就是关闭，框架不会去任何默认地址找东西。

## 问题反馈

| 问题 | 提到哪里 |
| --- | --- |
| 启动失败、插件加载、控制台、桌面端 | [VanBot.Core/issues](https://github.com/Van-Zone/VanBot.Core/issues) |
| 某个平台连不上、消息收不到 | [VanBot.Adapter/issues](https://github.com/Van-Zone/VanBot.Adapter/issues) |
| 插件行为、功能建议 | [VanBot.Plugin/issues](https://github.com/Van-Zone/VanBot.Plugin/issues) |
| 萌尘 / 小栗子插件挂不上、词库跑不对 | 对应工具仓的 issues |
| 文档、清单、仓库本身 | 本仓库 issues |

提之前先看一遍日志：`app/data/logs/` 里的报错比“用不了”有用得多。

## 不包含什么

读取本机聊天客户端数据库、抓取登录凭证、逆向私有协议这一类适配器不在开源范围。它们依赖特定客户端版本、需要在本机抓凭证，分发和长期维护都不适合公开。框架不依赖它们，接口对所有平台一视同仁。

## 社区

- 文档站：http://bot.ziyi.asia
- QQ 群：1019070322

## 许可

AGPL-3.0，见 [LICENSE](LICENSE)。

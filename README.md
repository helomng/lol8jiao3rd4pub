# 八角笼助手 (LOL8Jiao)

[![Latest Release](https://img.shields.io/github/v/release/helomng/lol8jiao3rd4pub?label=Latest%20Release&color=38bdf8)](https://github.com/helomng/lol8jiao3rd4pub/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0284c7)](#下载与校验)
[![License & Safety](https://img.shields.io/badge/Architecture-Offline--First%20%7C%20LCU%20Read--Only-10b981)](#安全与隐私承诺)

> **官方网站**：[https://lol8jiao.pinzhuozhuo.fun](https://lol8jiao.pinzhuozhuo.fun)（GitHub Pages 纯静态发布站：`lol8jiao.github.io`）  
> **官方发行仓**：[helomng/lol8jiao3rd4pub](https://github.com/helomng/lol8jiao3rd4pub/releases/latest)

**八角笼助手**是一款专为《英雄联盟》自定义大乱斗 / 海克斯大乱斗（八角笼模式）打造的 **Windows 绿色单文件离线优先智能裁判与信誉助手**。无需安装、不写注册表、零内存注入，仅基于官方本地 LCU 与 LiveClient `2999` 端口标准接口运行。

---

## 核心特性

- **毫秒级秒退归因 & 生死局警报**：底层 LCU WebSocket (WAMP) 0ms 实时探针 + 本地日志四级容灾，红蓝阵营独立计次抓现行，双秒触发「生死局」警报；内置选人「好人卡」自动表彰。
- **LiveClient 2999 纯肉出装裁判**：实时校验八角笼「前三件必纯肉」房规，前三件成装未齐前偷出输出装或小件立即触发语音告警与 **60 秒限时出售倒计时**；对局结束附带紧凑 `20×20` 符文 / 海克斯 / 装备图标结算卡。
- **4+1 级混合语音播报**：本地缓存 + 内置 39 条经典语音 + 动态语音池 + Edge-TTS + Windows 原生离线语音兜底，房主免切屏掌控全局。
- **房主治理与极速寻房**：一键 **Re-host 换房重开**破解 50 人邀请上限锁死、**3.0s 严格频控**防禁言房规广播、贪心算法自动寻房抢进、全员在麦自动倒计时开局。
- **多端信誉共识 & 私标物理隔离**：进房瞬时渲染 `[🚨黑]` / `[✅白]` / `[🔒私]` 微徽章，支持基础单机功能永久免费（邀请 1 位好友注册即可免费激活全套高级功能）。

---

## 下载与校验

请前往本仓库 [Releases 页面](https://github.com/helomng/lol8jiao3rd4pub/releases/latest) 下载最新版 Windows 绿色单文件程序（`LOL8Jiao-v*-win64.exe` 或 `.zip` 压缩包），或访问官网 [lol8jiao.pinzhuozhuo.fun](https://lol8jiao.pinzhuozhuo.fun)。

下载完成后，可使用同页附带的 `SHA256SUMS.txt` 校验文件完整性（PowerShell）：

```powershell
Get-FileHash .\LOL8Jiao-v3.10.0-win64.exe -Algorithm SHA256
```

---

## 安全与隐私承诺

1. **零封号风险**：严禁修改任何游戏内存与网络封包，仅调用官方 LCU 本地接口与 LiveClient `2999` 端口，公屏播报严格遵循 3.0s 防刷屏频控。
2. **彻底离线优先**：秒退归因、出装裁判、本地 SQLite 名单与离线语音均在单机进程内闭环，断网或未登录状态下核心功能 100% 可用。
3. **私人标记物理隔离**：标记为 `[🔒私]` 的个人备忘绝不进入公共信誉共识池、绝不向游戏公屏发送、绝不出现在公开接口视图中。

---

## 反馈与声明

- 问题排查与建议反馈请提交至 [GitHub Issues](https://github.com/helomng/lol8jiao3rd4pub/issues)。
- *League of Legends and all related properties are trademarks or registered trademarks of Riot Games, Inc. This project is not affiliated with or endorsed by Riot Games.*
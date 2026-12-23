# VPN / 代理客户端兼容对照表（2026 中文版）

> 来源：星辰VPN 帮助中心 · https://xchvpn.top/guide/clients.html
> 可自由转载，请保留出处。具体支持以客户端当前版本为准。

## 各平台推荐

| 平台 | 首选 | 备选 | 订阅格式 |
|---|---|---|---|
| Windows 10/11 | Clash Verge Rev | v2rayN、FlClash | Clash YAML / 分享链接 |
| macOS (Apple 芯片) | Clash Verge | ClashX Meta、sing-box | Clash YAML |
| macOS (Intel) | Clash Verge (x64) | V2RayU | Clash YAML |
| Android 8+ | v2rayNG | FlClash、Clash Meta for Android | 分享链接 / Clash YAML |
| iOS / iPadOS | Shadowrocket | Stash、sing-box（需非大陆区 Apple ID） | 通用订阅 |
| Linux | mihomo | sing-box | Clash YAML / JSON |
| 路由器 (OpenWrt) | OpenClash | homeproxy、PassWall | Clash YAML |

## 订阅格式识别

| 打开订阅链接看到 | 格式 | 适用客户端 |
|---|---|---|
| `proxies:` / `proxy-groups:` | Clash YAML | Clash 系 |
| `vmess://` `vless://` `ss://` `trojan://` | 分享链接列表 | v2rayN / v2rayNG 系 |
| `{"outbounds":[...]}` | sing-box JSON | sing-box |
| Base64 编码一长串 | 编码的链接列表 | 多数客户端可解码 |

## 选择要点

| 需求 | 推荐 | 原因 |
|---|---|---|
| 只想能上网 | Clash Verge Rev | 图形界面，配置简单 |
| 玩游戏 | 任意客户端 + TUN | 游戏不走系统代理 |
| iOS 免费 | 无 | App Store 大陆区无此类应用 |
| 命令行/开发 | mihomo + 环境变量 | 可精确控制 |
| 全屋设备 | OpenWrt + OpenClash | 路由器层接管 |

## 常见坑

1. 同一设备同时开两个客户端 → 端口冲突
2. iOS 应用需要非大陆区 Apple ID
3. 路由器刷机前备份原厂固件
4. Linux 命令行要设置 `http_proxy` / `https_proxy` 环境变量
5. Clash Verge 开 TUN 需要管理员权限并安装虚拟网卡

---
详细安装与配置教程（分平台）：
https://xchvpn.top/guide/clients.html

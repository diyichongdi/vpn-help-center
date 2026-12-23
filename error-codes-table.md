# 代理客户端常见错误码与日志关键词对照表

> 来源：星辰VPN 帮助中心 · https://xchvpn.top/guide/error-codes.html
> 可自由转载，请保留出处。

## 连接层

| 日志关键词 | 实际含义 | 常见原因 | 处理 |
|---|---|---|---|
| `dial tcp ... i/o timeout` | 连不到节点服务器 | 节点挂了/本地网络不通 | 换节点，换 Wi-Fi/移动网络对比 |
| `connection refused` | 目标端口拒绝连接 | 节点端口变更或服务未启动 | 更新订阅 |
| `no route to host` | 路由不可达 | 本机防火墙/路由异常 | 关防火墙试，切网络 |
| `network is unreachable` | 无可用网络路径 | 断网或路由表异常 | 检查本机网络 |
| `EOF` | 连接被对端关闭 | 线路被干扰/节点过载 | 换线路 |
| `connection reset by peer` | 连接被重置 | GFW 干扰或服务端异常 | 换协议或节点 |

## TLS / 证书层

| 日志关键词 | 实际含义 | 常见原因 | 处理 |
|---|---|---|---|
| `TLS handshake timeout` | TLS 握手超时 | 系统时间偏差大/干扰 | 校准时间 |
| `certificate has expired` | 证书过期 | 节点证书到期或时间错 | 更新订阅，校准时间 |
| `x509: unknown authority` | 证书链不受信任 | 中间人/时间错 | 校准时间，查安全软件 |
| `sslv3 alert` | 协议版本不匹配 | 客户端/服务端 TLS 版本不兼容 | 升级客户端 |

## DNS 层

| 日志关键词 | 实际含义 | 常见原因 | 处理 |
|---|---|---|---|
| `dns resolve failed` | 域名解析失败 | DNS 配置错/上游不通 | 换 DNS（223.5.5.5 / 1.1.1.1） |
| `no such host` | 域名不存在 | 域名拼错或被污染 | 检查域名，换 DoH |
| `i/o timeout` (DNS) | DNS 查询超时 | 上游 DNS 被墙 | 换 DoH/DoT |

## HTTP / 代理层

| 日志关键词 | 实际含义 | 常见原因 | 处理 |
|---|---|---|---|
| `proxyconnect tcp: ...` | 连接代理失败 | 端口冲突/二次代理 | 只留一个客户端 |
| `http: server gave HTTP response to HTTPS client` | 协议不匹配 | 混淆参数错 | 核对配置 |
| `403 Forbidden` | 订阅被拒 | 订阅失效/IP 被限 | 重置订阅 |
| `404 Not Found` | 订阅路径错 | 链接不完整 | 重新复制 |
| `429 Too Many Requests` | 请求过频 | 订阅更新太频繁 | 拉长更新间隔 |

## 目标站层

| 关键词 | 实际含义 | 常见原因 | 处理 |
|---|---|---|---|
| `Access denied 1020` | Cloudflare 拦截 | IP 信誉差 | 换节点 |
| `unusual traffic` | 风控 | 共享 IP 被标记 | 换 IP、清 Cookie |
| `Not available in your country` | 地区限制 | 出口 IP 地区不符 | 换支持地区 |
| `Sign in to confirm you're not a bot` | 人机验证 | IP 信誉差 | 换节点 |
| `account disabled` | 账号被封 | 与代理无关 | 走官方申诉 |

---
完整排错流程（五层排查法）：
https://xchvpn.top/guide/troubleshoot.html

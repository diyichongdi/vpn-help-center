# VPN / 代理连接排错速查表

> 来源：星辰VPN 帮助中心 · https://xchvpn.top/guide/troubleshoot.html
> 转载请保留本行出处。

## 一、先定位在哪一层（顺序固定，不要跳层）

| 层 | 判断方法 | 典型现象 |
|---|---|---|
| 1. 订阅 | 浏览器打开订阅链接 | 乱码/一串字符=有效；403/404=失效 |
| 2. 节点 | 客户端切换 2–3 个节点 | 全部超时=查网络；个别超时=记节点名 |
| 3. 代理 | 看系统代理是否被设为客户端端口 | 关了软件却没网/端口冲突 |
| 4. DNS | 测试解析与节点所在地 | 能连节点但网页打不开 |
| 5. 目标站 | 换别的网站测试 | 只有某站打不开=不是线路问题 |

## 二、高频报错对照

| 关键词/报错 | 含义 | 处理 |
|---|---|---|
| `i/o timeout` | 连不到节点 | 换节点、换网络 |
| `connection refused` | 端口未开放 | 确认节点在线 |
| `no route to host` | 路由不可达 | 切网络，查本机防火墙 |
| `TLS handshake timeout` | 握手失败 | 校准系统时间 |
| `certificate has expired` | 证书过期或时间错 | 开启自动校时 |
| `EOF` / `connection reset` | 连接被中断 | 换线路 |
| `dns resolve failed` | 解析失败 | 检查 DNS 设置 |
| `context deadline exceeded` | 请求超时 | 降低并发，换节点 |
| `proxyconnect tcp` | 二次代理/端口冲突 | 只留一个客户端 |
| `Access denied 1020` | Cloudflare 拦截 | 换节点、清 Cookie |
| `unusual traffic` | 风控 | 换 IP、关插件 |

## 三、平台命令速查

**Windows**
```cmd
ipconfig /flushdns          :: 清 DNS 缓存
netsh winhttp show proxy    :: 看系统代理
netstat -ano | findstr :7890 :: 查端口占用
```

**macOS**
```bash
sudo dscacheutil -flushcache   :: 清 DNS
scutil --proxy                 :: 看系统代理
lsof -i :7890                  :: 查端口占用
```

**Linux**
```bash
resolvectl flush-caches        :: 清 DNS
env | grep -i proxy            :: 看代理环境变量
ss -tlnp | grep 7890           :: 查端口
```

## 四、完整排查清单（照着走）

1. 订阅链接浏览器打开是否返回内容？
2. 客户端更新订阅，节点列表有没有出现？
3. 切换不同地区节点，是否只有个别节点不通？
4. 系统代理是否指向客户端端口？
5. 是否同时开了两个客户端？
6. 全局模式能开、规则模式不能开 → 分流规则问题
7. 清 DNS 缓存后重试
8. 系统时间是否自动同步？
9. TUN 模式是否需要管理员权限？
10. 还不行 → 带上报错原文和已试步骤提工单

---
更多分场景排查（ChatGPT / YouTube / Telegram / Google / 游戏 / 流媒体）：
https://xchvpn.top/guide/

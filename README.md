
# 下载链接

>百度网盘：https://pan.baidu.com/s/13M9D5111Wg5Wo7JKyLQgHQ?pwd=6666

>夸克网盘: https://pan.quark.cn/s/28bdc91e3cbf?pwd=YerY

>兄弟项目:TRAE破甲+反代:https://github.com/3529869821qqcom-lgtm/Trae-Relay2
<div align="center">


# WorkBuddy Relay

**把一台设备上闲置的 WorkBuddy 模型额度，变成局域网里人人可用的 OpenAI 兼容接口**

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows)
![Language](https://img.shields.io/badge/language-C-555555?style=flat-square&logo=c)
![API](https://img.shields.io/badge/API-OpenAI%20Compatible-10A37F?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

</div>

---

## 这是什么

一个**单文件、零依赖**的 Windows 小工具。它在你已登录 WorkBuddy 客户端的电脑上启动一个本地 HTTP 服务，把 WorkBuddy 的模型能力包装成标准的 `/v1/chat/completions` 接口。

于是，同一局域网内的其他设备、其他编辑器、其他 AI 客户端，只要填一个地址和一个 Key，就能用上这台机器的模型额度。

> 核心动机很朴素：**订阅额度用不完是浪费，分给身边人用才是价值。**

---
## 运行效果
<img width="800" alt="3" src="https://github.com/user-attachments/assets/a5a54f64-b577-4d4b-9191-bd0836d71af3" />




## 项目目的

| 想解决的问题 | 这个项目的做法 |
| --- | --- |
| 多台设备，额度只买了一份 | 有额度的那台做「服务端」，其余设备走局域网调用 |
| 不同 AI 客户端接口不统一 | 统一输出 OpenAI 兼容格式，任何支持自定义模型的客户端都能接 |
| 不想装 Python / Node / Docker | 纯 C 编译，单 exe，双击即用 |
| 命令行配置太劝退 | 原生 Win32 图形界面，托盘常驻，参数可视化修改 |

**它不做的事**：不破解、不绕过鉴权、不伪造身份、不修改客户端。它只是把你**已经合法登录**的客户端会话，转发给同一网络内的其他设备。

---

## 风险说明（请务必阅读）

> 使用前请理解：这个工具会**复用你本机的登录凭证**。凭证即身份，身份即责任。

**1. 凭证风险**

程序会从 WorkBuddy 客户端读取登录 token，并保存在同目录的 `token.json` 中。

- `token.json` **等于你的账号钥匙**，请勿上传到 GitHub、网盘、群聊或任何公开位置
- 本仓库的 `.gitignore` 已默认忽略该文件，但请你自己也确认一遍
- 若怀疑泄露，请在 WorkBuddy 客户端退出登录，使旧 token 立即失效

**2. 额度与账号风险**

所有通过本代理发出的请求，**都记在你的账号名下**。

- 别人用你的代理，消耗的是你的额度
- 请求内容与你账号绑定，若被用于违规用途，风险由账号持有人承担
- 请**不要**把它暴露到公网，请**不要**分享给不信任的人

**3. 服务条款风险**

「共享账号额度给其他设备」这一行为，可能**不符合 WorkBuddy 的用户协议**。

- 本项目仅用于个人学习、家庭内网自用等场景
- 因使用本项目导致的封号、限流、额度清零等后果，**由使用者自行承担**
- 作者不对任何直接或间接损失负责

**4. 稳定性风险**

依赖客户端内部接口，**随时可能失效**。

- 客户端更新后，接口路径、请求头、字段名都可能改变
- token 有有效期，过期后需要重新打开客户端获取
- 这不是官方支持的功能，没有兼容性承诺

**5. 安全建议（强烈推荐）**

- ✅ 只监听 `127.0.0.1` 或局域网地址，**绝不**做公网端口映射
- ✅ 使用随机生成的强 Key，不要用简单密码
- ✅ 定期更换 Key，用完即关
- ✅ 只分享给家人、同事等可信任的小范围对象

---

## 功能特性

- **纯 C 实现** — 无运行时依赖，单 exe 约 5 MB，启动即用
- **OpenAI 兼容** — `/v1/models`、`/v1/chat/completions`，支持流式与非流式
- **自动取 token** — 首次运行自动从客户端提取，无需手动复制粘贴
- **图形界面** — 原生 Win32 界面，四个页面：运行总览 / 偏好设置 / 怎么破甲 / 使用记录
- **托盘常驻** — 关闭窗口不退出，托盘图标随时唤回
- **实时面板** — 浏览器打开 `http://127.0.0.1:8321` 查看运行状态
- **积分显示** — 顶栏直接显示账号昵称、积分余额、服务状态
- **并发控制** — 限制同时在处理的请求数，避免打爆上游
- **日志落盘** — 请求记录、错误信息全部写文件，方便排查
- **端口可改** — 端口、Key、并发数都能在界面里改，即时写入配置

---

## 快速开始

### 1. 准备工作

- Windows 10 / 11
- 已安装并**登录** WorkBuddy 客户端
- 首次运行前，**客户端必须处于打开状态**（用于获取 token）

### 2. 启动

双击 `WorkBuddyRelay.exe`。首次启动会自动完成三件事：

1. 从客户端提取登录凭证 → 写入 `token.json`
2. 生成随机 API Key → 写入 `relay_config.json`
3. 在 `127.0.0.1:8321` 启动服务

界面顶栏出现 `● 正常` 即表示服务已就绪。

### 3. 在别的设备上接入

在目标设备的 AI 客户端里添加「自定义模型」，填写：

| 配置项 | 值 |
| --- | --- |
| API 地址 / Base URL | `http://<服务端局域网IP>:8321/v1` |
| API Key | `relay_config.json` 里的 `api_key` |
| 模型名称 | 界面上「刷新模型」后列出的任意一个 |

> 提示：服务端默认只监听 `127.0.0.1`。若要局域网内其他设备访问，请把 `relay_config.json` 中的 `listen_host` 改为 `0.0.0.0`，并在防火墙放行该端口。

---

## 配置说明

`relay_config.json`：

```json
{
  "api_key": "wb-xxxxxxxxxxxxxxxxxxxx",
  "port": 8321,
  "listen_host": "127.0.0.1",
  "max_concurrent": 2,
  "default_model": "hy4flash-free"
}
```

| 字段 | 说明 |
| --- | --- |
| `api_key` | 客户端调用时需携带的 Key，建议随机生成 |
| `port` | 监听端口，默认 `8321` |
| `listen_host` | `127.0.0.1` 仅本机；`0.0.0.0` 允许局域网 |
| `max_concurrent` | 最大并发请求数，按需调大 |
| `default_model` | 请求未指定模型时使用的默认值 |

`token.json`：登录凭证缓存，**含敏感信息，切勿提交到仓库**。

---

## API 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `GET` | `/` | 浏览器可视化管理面板 |
| `GET` | `/health` | 健康检查 |
| `GET` | `/v1/models` | 获取可用模型列表 |
| `POST` | `/v1/chat/completions` | 对话补全，兼容 OpenAI 格式 |

调用示例：

```bash
curl http://127.0.0.1:8321/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <你的 api_key>" \
  -d '{
    "model": "hy4flash-free",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": false
  }'
```

---

## 文件结构

```
WorkBuddyRelay.exe     主程序，双击运行
relay_config.json      配置文件，可手动编辑或界面修改
token.json             登录凭证缓存，敏感，勿外传
logs/                  运行日志目录
源码/                  完整 C 源码
```

---

## 常见问题

**Q：提示「token 文件不可用」？**
A：先打开 WorkBuddy 客户端并确认已登录，再重启本程序。

**Q：其他设备连不上？**
A：检查三件事 —— `listen_host` 是否为 `0.0.0.0`、防火墙是否放行端口、IP 是否填对。

**Q：模型列表是空的？**
A：点击界面上的「刷新模型」，并确认客户端处于登录状态。

**Q：会不会封号？**
A：见上方「风险说明」第 3 条。**没人能给你保证**，请自行评估是否值得。

---

## 免责声明

本项目仅供**技术学习与个人内网自用**。

使用者应自行确保其行为符合 WorkBuddy 用户协议及所在地法律法规。因使用本项目产生的任何账号处罚、数据丢失、额度损失或其他后果，**均由使用者自行承担**，作者不承担任何责任。

**如果你不认同以上任何一条，请不要使用本项目。**

---

<div align="center">

如果这个项目帮你省下了一份订阅，点个 ⭐ 就是最好的支持

</div>

<p align="center">
  <img src="docs/banner.svg" alt="桌面 AI 悬浮助手" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square" alt="Windows">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/PySide6-Qt%206-41CD52?style=flat-square" alt="PySide6">
  <img src="https://img.shields.io/badge/login-not%20required-22C55E?style=flat-square" alt="No login">
  <img src="https://img.shields.io/badge/license-not%20specified-9CA3AF?style=flat-square" alt="License">
</p>

# 桌面 AI 悬浮助手

把 WorkBuddy / 豆包 / DSH 变成桌面上的一个常驻悬浮球。**装好即用，不用登录，不用配密钥。**

点悬浮球展开，聊天内容和输入框是两个独立窗口；输入框平时透明地贴在角落、点击穿透，双击才醒；空输入连按两次 Enter 收回小球，AI 继续在后台跑。

## 目录

- [30 秒看懂](#30-秒看懂)
- [为什么不用登录](#为什么不用登录)
- [跑起来](#跑起来)
- [三个客户端怎么接的](#三个客户端怎么接的)
- [作为技能安装](#作为技能安装)
- [操作](#操作)
- [结构](#结构)
- [故障排查](#故障排查)
- [已验证 / 边界](#已验证--边界)

## 30 秒看懂

| 你想知道 | 答案 |
|---|---|
| 它解决什么问题 | 每次用 AI 都要切窗口、找输入框；它把「唤起 → 输入 → 收回复」压成一个悬浮球 |
| 为什么不用登录 | 它接管你**已经登录、正在用**的客户端窗口，不新建会话、不复用密钥 |
| 支持哪些客户端 | WorkBuddy、豆包、DSH；统一走 `overlay/windowbridge.py` |
| 会不会误发 | 粘贴后重新读输入框校验，目标不在前台直接拒绝；失败会 `Ctrl+Z` 撤销 |
| 支持哪些系统 | 仅 Windows；依赖 UI Automation，macOS/Linux 不适用 |
| 怎么启动 | `python run.py`，或双击 `安装并启动.bat` |

---

## 为什么不用登录

因为**不新建会话**。

悬浮层接管的是你已经登录、正在用的那个客户端窗口——读它渲染出来的对话，往它的输入框里写。原来的登录态、原来的会话、原来的上下文，一个都不动。

这也是唯一能做到"装完直接能用"的方式：任何"新起一个引擎"的方案，都必然要再登录一次。

---

## 跑起来

```bash
python run.py
```

或者双击 `安装并启动.bat`（自动装依赖，无控制台窗口）。

首次运行会在屏幕左侧出现一个圆形悬浮球。右键 → 目标软件 切换客户端。

---

## 三个客户端怎么接的

| 客户端 | 接法 | 需要准备什么 |
|---|---|---|
| **WorkBuddy** | 接管运行中的窗口 | 无 |
| **豆包** | 接管运行中的窗口（复用豆包自己的悬浮球入口） | 无 |
| **DSH** | 接管运行中的窗口 | 无 |

统一走 `overlay/windowbridge.py`：

- **读**：UIA `TextPattern` 取整页文本，比对前后差异得到新回复，实时流进展示窗
- **写**：切前台 → 点输入区 → 粘贴 → **写后校验** → 回车
- **校验**：粘贴后重新读文本，确认这句话真的落进了输入框；没落进去就 `Ctrl+Z` 撤销并报错，绝不误发
- **安全阀**：目标窗口不在前台就拒绝操作，不会把点击打到别的程序上

---

## 作为技能安装

仓库根目录有 `SKILL.md`，可以直接对 WorkBuddy 说：

> 帮我安装 GitHub 上的 LastTrainKing/desktop-ai-overlay

装完它会知道怎么启动、怎么排错。豆包同理（把仓库放到它的技能目录）。

---

## 操作

| 操作 | 效果 |
|---|---|
| 单击悬浮球 | 展开 / 收起 |
| 拖动悬浮球 | 换位置（自动记忆） |
| 右键悬浮球 | 切换客户端 / 连接状态 / 重置位置 / 清空对话 / 退出 |
| 双击输入框 | 唤醒并获得焦点 |
| Enter | 发送（Shift+Enter 换行） |
| 空输入连按两次 Enter | 收起 |
| Esc | 输入框回到透明待命 |
| `Ctrl+Alt+Space` | 全局唤起 / 收起 |
| `Ctrl+Alt+H` | 全局收起 |

---

## 结构

```
desktop-ai-overlay/
├─ SKILL.md                技能清单（给智能体看的安装/启动说明）
├─ 安装并启动.bat           一键装依赖并启动
├─ run.py                  入口
├─ overlay/
│  ├─ windowbridge.py      窗口接管：读文本 / 写输入 / 写后校验
│  ├─ adapters.py          统一适配器 + 三通道装配
│  ├─ core.py              状态持久化 + 全局钩子 + 穿透控制
│  ├─ ui.py                悬浮球 / 展示窗 / 输入框 / 连接状态
│  ├─ credbridge.py        读取运行中客户端的启动环境（高级用途）
│  └─ app.py               控制器
├─ docs/可行性调研报告.md
└─ tests/                  端到端验证脚本
```

状态文件：`%APPDATA%\DesktopAIOverlay\state.json`

---

## 故障排查

| 现象 | 先查什么 | 处理 |
|---|---|---|
| 启动后没有悬浮球 | 是否用 `python run.py` 前台启动并看到报错 | 先用前台方式跑，按 traceback 装依赖；`pythonw` 会吞掉异常 |
| 读不到客户端回复 | 客户端是否已登录、对话是否已渲染 | 切到对应客户端，确认窗口标题/进程名匹配 `adapters.py` 里的配置 |
| 发送后没有落到输入框 | 目标窗口是否在前台 | 悬浮球会拒绝后台发送；先把客户端切到前台再试 |
| 输入区位置变了 | 客户端是否刚更新 | 改 `windowbridge.py` 的 `PROFILES` 中的输入区定位规则 |
| 粘贴成功但发错内容 | 写后校验是否通过 | 校验失败会自动 `Ctrl+Z`；检查剪贴板是否被其他程序抢占 |
| 高权限客户端接管失败 | 客户端是否以管理员运行 | Windows UIPI 限制下，悬浮助手需要同等级权限才能注入 |

前置条件：Windows 10/11、Python 3.10+、已安装并登录至少一个支持的客户端。项目不修改客户端安装目录，也不读取账号密码。

---

## 已验证 / 边界

**已验证（真机）**
- 三窗口分离、独立几何、位置记忆、多屏回退
- 输入框透明穿透 + 全局双击唤醒 + 自动聚焦（真实 `SendInput` 注入）
- 空输入双击 Enter 收起（真实按键注入）
- 收起后会话存活、展开还原消息与窗口
- WorkBuddy 对话文本读取（3861 字符实测）
- 豆包对话文本读取（870 字符实测）
- 非前台时拒绝发送，不误点

**边界**
- 只支持 Windows
- 读的是窗口里已渲染的文本，图片/卡片只能拿到占位符
- 客户端大改版可能挪动输入区，改 `windowbridge.py` 的 `PROFILES` 即可
- 发送会占用客户端前台，别在全屏游戏时用

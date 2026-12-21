<div align="center">

<img src="logo.png" alt="九方星耀" width="180">

# 九方星耀 · JFXY

**九方星耀的本地 API 聊天工具 —— 单文件、免安装、打开即用**

[![版本](https://img.shields.io/badge/JF-1.0.0-gold?style=flat-square)](https://jiufang0219.github.io/JFXY/)
[![在线使用](https://img.shields.io/badge/GitHub_Pages-在线打开-blue?style=flat-square)](https://jiufang0219.github.io/JFXY/)
[![单文件](https://img.shields.io/badge/单文件-HTML-green?style=flat-square)](#快速开始)
[![数据本地](https://img.shields.io/badge/数据-仅存本地浏览器-purple?style=flat-square)](#隐私)

[**🚀 立即打开 JFXY**](https://jiufang0219.github.io/JFXY/)

</div>

---

## ✨ 这是什么

JFXY 是九方星耀的个人 AI 聊天前端，调用你自己的 API（默认 DeepSeek）对话。
整个工具就是一个 `index.html`：不用装软件、不用注册账号、没有服务器，
浏览器打开就能聊，设置和对话全部存在你自己设备的浏览器里。

## 🧠 思考强度滑块

JF 1.0.0 起，快速回复 / 深度思考双选改为**思考强度滑块**，按 DeepSeek 最新调用方式
（`thinking` 开关 + `reasoning_effort` 强度）拖动选择：

| 档位 | 调用方式 | 适合 |
| :---: | :--- | :--- |
| **关闭** | `thinking: disabled`，走快速模型 | 日常闲聊、秒回 |
| **低** | `reasoning_effort: low` | 简单问题，轻思考 |
| **高** | `reasoning_effort: high`（默认） | 大多数问题 |
| **极高** | `reasoning_effort: max` | 难题、长推理 |

- 档位按对话分别记住，切换对话自动跟随
- 思考开启时温度等采样参数自动禁用（DeepSeek 思考模式下不生效）
- 非 DeepSeek 的 OpenAI 兼容接口自动不带思考字段，只切换快速 / 深度模型，不报错

## 🌟 功能一览

- 💬 **多对话管理**：新建、切换、长按删除，长对话分页渲染、上滑加载历史
- 🎚️ **每对话独立设置**：系统提示词、温度、Top P、惩罚参数、思考档位互不干扰
- 📝 **Markdown 渲染**：代码高亮、表格、引用，流式输出逐字呈现
- 🤔 **思考过程展示**：深度思考的推理内容单独折叠显示
- 💰 **省钱模式**：限制上下文长度，控制 token 消耗
- 🔒 **隐私模式**：对话不落盘，关掉即走
- 🌙 **深色模式**：一键切换，logo 随主题更换
- 📱 **手机优先**：为手机浏览器优化，流式渲染节流、毛玻璃降级，不卡顿

## 🚀 快速开始

1. 打开 [**jiufang0219.github.io/JFXY**](https://jiufang0219.github.io/JFXY/)，
   或下载本仓库的 `index.html` 用浏览器打开
2. 点右上角设置，填入你的 API 地址和 API Key（默认 DeepSeek）
3. 填快速模型与深度模型名称，保存
4. 拖动输入框上方的思考滑块，开始聊天

> [!TIP]
> 在手机浏览器里把页面「添加到主屏幕」，就能像 App 一样使用。

## ⚙️ 设置说明

| 设置项 | 说明 |
| :--- | :--- |
| API 地址 | OpenAI 兼容的 chat completions 接口，默认 DeepSeek |
| API Key | 只存在本地浏览器，不上传任何服务器 |
| 快速模型 | 思考关闭时使用 |
| 深度模型 | 思考开启（低 / 高 / 极高）时使用 |
| 系统提示词 | 定义九方星耀的人设与回答风格 |
| 省钱 / 隐私模式 | 控制上下文长度 / 对话是否保存 |

## 🔒 隐私

- API Key、设置、对话记录全部保存在浏览器 `localStorage`，**不经过任何中间服务器**
- 请求由你的浏览器直连你填写的 API 地址
- 清除浏览器数据即清除全部记录，请自行备份重要对话

## 📁 仓库结构

```
JFXY/
├── index.html     # 工具本体（单文件，全部功能都在这里）
├── logo.png       # 九方星耀 logo（浅色）
├── logo2.png      # 九方星耀 logo（深色）
├── favicon.png    # 网站图标
└── webapp.json    # 打包 App 的配置
```

## 📜 版本

- **JF 1.0.0** —— 思考强度滑块（DeepSeek 新调用方式）+ 性能优化
- JF 0.0.12.11 —— 上一稳定版

---

<div align="center">

©️ 九方科技（2026 · 九方中央版权局）

</div>

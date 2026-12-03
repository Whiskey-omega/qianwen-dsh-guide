<div align="center">

# 300 元学生券 · 千问 AI 平台 · DSH

**领券 → 建 API Key → 接进 DSH，十分钟，零现金支出**

[![Live Demo](https://img.shields.io/badge/Live_Demo-whiskey--omega.github.io-4d6bfe?style=flat-square&logo=githubpages&logoColor=white)](https://whiskey-omega.github.io/qianwen-dsh-guide/)
[![Single File](https://img.shields.io/badge/Build-Single_HTML-111827?style=flat-square&logo=html5&logoColor=white)](./index.html)
[![License](https://img.shields.io/badge/License-MIT-3ddc97?style=flat-square)](#说明)

<img src="./cover.png" width="100%" alt="页面预览：深色界面，斜向 WHISKEY 水印，标题为 300 元学生券用满，让 DSH 跑上千问" />

</div>

---

## 这是什么

一份可以照着点的操作手册：把阿里云**云工开物**的 300 元高校学生抵扣金领到手，在**千问 AI 平台**建一个按量付费 API Key，再填进 **DSH（DeepSeek Harness）** 的模型设置里，让 DSH 直接跑千问系模型。

不是概念介绍，是逐屏截图级的步骤：第几步点哪个按钮、输入框里填什么、填错了会报什么错。

## 三段流程

| 阶段 | 你要做的事 | 拿到什么 |
| :--- | :--- | :--- |
| **① 领券** | 云工开物 → 学生认证 → 领取 | ¥300 无门槛抵扣金，有效期 1 年 |
| **② 建 Key** | 千问 AI 平台 → API Keys → 创建 | `sk-ws-…` 按量付费密钥 |
| **③ 接入** | DSH → 设置 → 模型 → 添加提供商 | 模型选择器里多出「千问AI平台」分组 |

## 页面里有什么

- **12 个步骤**，每步都标了「点哪里」和「填什么」
- **一键复制**：Base URL、Provider ID、模型 ID 全部可复制
- **模型条目怎么填**：上下文窗口、最大输出、输入类型（文本 / 图片）、推理等级
- **Key 失效先查额度**：DSH 报密钥失效时，多半是免费额度用尽且「用完即停」开着，不是 Key 坏了
- **报错对照表**：401 / 403 / 404 / 400 分别对应哪一段的问题
- **官方入口合集**：只收 aliyun.com 与 qianwenai.com 域名

## 在线看

```text
https://whiskey-omega.github.io/qianwen-dsh-guide/
```

深色界面，支持手机浏览，打印样式会反转为白底，可直接存 PDF。

## 自己部署

1. 把 `index.html` 放进任意静态托管（GitHub Pages、Netlify、Vercel 都行）
2. GitHub Pages：仓库 **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**
3. 等一分钟，地址即 `https://<用户名>.github.io/<仓库名>/`

页面是**单文件**：两张截图已内联成 base64，不依赖任何外部资源，断网也能打开。

## 文件说明

| 文件 | 说明 |
| :--- | :--- |
| `index.html` | 全部内容，单文件，约 127 KB |
| `cover.png` | README 封面图 |
| `README.md` | 本文件 |

## 说明

- 非官方文档，按钮文案与活动规则以阿里云、千问平台控制台实时显示为准
- 页面内**不含任何 API Key 或账号信息**，可安全公开
- 学生券不可提现、不可转赠；Key 转售与代充代付属于违规行为

<div align="center">
<sub>如果这份手册帮你省下了第一笔调用费，给个 Star 就好 ⭐</sub>
</div>
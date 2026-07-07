# 剧管家原型归档

> 过往 4 个 session 的所有原型(HTML + 截图)打包

## 内容清单

- **HTML 原型页面**: 23 个(`html/` 目录)
  - 主页、详情、日历、标签、编辑、搜索、空态、onboarding 等基础页面
  - landing、mini-app、actor-detail、contract-admin、compare、venue-library 等扩展页面
- **截图**: 57 张(`screenshots/` 目录)
  - v2 ~ v13 各版本的列表 / 详情 / landing / hover 状态
- **总览页**: `index.html`(本文件根目录,打开就能搜 + 浏览所有原型)

## 目录结构

```
juguanjia-prototypes/
├── index.html              ← 打开这个
├── README.md
├── html/                   ← 23 个 HTML 原型
│   ├── 27ee11c64__prototype_pages_home.html
│   ├── 85489b62__prototype_mini-app.html
│   └── ...
└── screenshots/            ← 57 张截图
    ├── 94c9e28f__prototype_screenshots_landing-03-data-api.png
    └── ...
```

文件名前 8 位 hex 是 session ID 缩写,可用于区分来源。

## 本地访问方式

### 方式 1:双击 `index.html`(简单)

直接在文件管理器双击 `index.html`,浏览器会打开。

> ⚠️ Chrome / Safari 在 `file://` 协议下可能限制部分功能(比如复制按钮)。Firefox 通常没问题。

### 方式 2:起一个本地静态服务(推荐)

**macOS / Linux**:

```bash
cd juguanjia-prototypes
python3 -m http.server 8080
```

浏览器打开 <http://localhost:8080>

**Windows (PowerShell)**:

```powershell
cd juguanjia-prototypes
python -m http.server 8080
```

**用 Node.js(任选其一)**:

```bash
npx http-server juguanjia-prototypes -p 8080
# 或
npx serve juguanjia-prototypes -p 8080
```

## 给同事的建议

把压缩包直接发过去(或丢网盘 / 微信文件助手),同事解压后:
1. 双击 `index.html`,或者
2. 在解压目录跑 `python3 -m http.server 8080` 然后浏览器访问

## 配套公网访问

如果你或同事想要**关电脑也能访问**,可以使用 GitHub Pages 或 CDN 镜像,链接会另行同步。
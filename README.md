# nircikt hub

一个单文件的个人项目展示页：把 [nircikt](https://github.com/nircikt) 的公开仓库收在一页里，按插件 / 技能 / 工具分类，每张卡可展开看 README、复制安装命令。

**在线地址**：https://nircikt.github.io/

## 特点

- **单文件**：整个站点就是一个 `index.html`，图标、README 全文、Markdown 解析器全部内嵌，不依赖任何 CDN，离线可开（双击 `file:///` 也能用）
- **零后端**：纯静态，没有服务端、没有数据库、没有埋点
- **密钥不上传**：所有配置只留在浏览器 `localStorage`，同步用的 GitHub token 也只存本机
- **收录全部公开仓库**：magpie 插件、DSH 技能、逆向工具，按类型分组

## 本地打开

```bash
git clone https://github.com/nircikt/nircikt.github.io.git
cd nircikt.github.io
# 直接双击 index.html，或用任意静态服务器
python -m http.server 8000
```

## 结构

```
index.html     ← 整个站点（含数据、样式、脚本、图标）
.nojekyll      ← 让 GitHub Pages 原样输出，不走 Jekyll
```

页面数据来源：GitHub REST API（仓库元信息）+ 各仓库 README。构建脚本不在此仓库，此处只放生成后的成品。

## 链接

- DSH 官网：https://www.dshdesktop.com/
- magpie 官网：https://usemagpie.ai/
- 我的 GitHub：https://github.com/nircikt

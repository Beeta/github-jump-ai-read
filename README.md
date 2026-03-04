# GitHub Jump AI Read

> 在 GitHub 仓库页面一键跳转到 AI 代码阅读网站的油猴脚本

## 效果预览

在任意 GitHub 仓库的 **About** 区域下方，自动注入三个外链按钮：

| 按钮 | 跳转目标 |
|------|----------|
| **DeepWiki** | `https://deepwiki.com/{owner}/{repo}` |
| **CodeWiki** | `https://codewiki.google/github.com/{owner}/{repo}` |
| **Zread** | `https://zread.ai/{owner}/{repo}` |

## 安装

1. 安装浏览器扩展 [Tampermonkey](https://www.tampermonkey.net/) 或 [Violentmonkey](https://violentmonkey.github.io/)
2. 新建脚本，将 `github-jump-ai-read.js` 的全部内容粘贴进去
3. 保存后刷新任意 GitHub 仓库页面即可

## 功能特性

- **自动识别仓库路径** — 从 URL 中提取 `owner/repo`，非仓库页面（设置、探索、登录等）不注入
- **兼容新旧版 GitHub UI** — 多重策略定位 About 区域，适配 GitHub 频繁的页面改版
- **SPA 导航支持** — 监听 `turbo:render`、`pjax:end` 及 `title` 变化，页面无刷新切换后按钮依然正确更新
- **幂等注入** — 同一页面不重复插入，切换仓库后自动重建
- **原生风格按钮** — 使用 GitHub 的 CSS 变量，完美适配亮色/暗色主题

## 使用场景

遇到感兴趣的开源项目，不用手动复制 URL 再去各 AI 阅读网站粘贴，一键直达，大幅提升代码探索效率。

## 兼容性

- Chrome / Firefox / Edge（需配合油猴类扩展）
- 支持 GitHub.com 所有公开仓库页面

## License

MIT

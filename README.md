Mineradio Distribute

一个轻量级的 Mineradio 版本发布与加速下载镜像站，专为解决国内网络环境下 GitHub 资源下载缓慢、连接不稳定等问题而设计。

🌟 项目特点

自动同步：直接调用 GitHub API，实时获取 XxHuberrr/Mineradio 的最新发布版本。

极速下载：通过自定义 Cloudflare Worker 代理节点，绕过 GitHub 对国内 IP 的限流与干扰，实现安装包满速下载。

毛玻璃质感：采用现代化的 Glassmorphism 设计风格，界面简洁、响应式友好。

轻量化：单文件 HTML 实现，无需复杂的构建流程，部署至 Netlify 等平台即刻上线。

🚀 如何部署

本站基于静态 HTML 和原生 JavaScript，无需后端数据库支持。

Fork 本仓库：将代码克隆到你自己的 GitHub 账号下。

部署至平台：

推荐使用 Netlify 或 Vercel。

直接将项目文件夹拖入部署面板即可。

配置代理节点 (可选但推荐)：

建议使用 Cloudflare Workers 搭建专属代理。

将 index.html 中的 PROXY_PREFIX 修改为你自己绑定的代理域名地址。

💡 技术栈

前端框架: HTML5 + Tailwind CSS (通过 CDN 引入)

数据解析: Marked.js (用于渲染 GitHub Release 的 Markdown 更新日志)

部署环境: Netlify

加速方案: Cloudflare Workers

☕ 为爱发电

如果您觉得这个镜像站对您有帮助，欢迎请作者喝杯咖啡，这将激励我更好地维护这个项目。

支付宝收款码
<img width="1080" height="1620" alt="qr" src="https://github.com/user-attachments/assets/771e615c-9bde-4f2c-a8df-e9035932ff19" />


📝 开源许可

本项目完全开源。欢迎提交 Issue 或 Pull Request 共同完善！

Powered by Mineradio Distribute & Cloudflare Workers.

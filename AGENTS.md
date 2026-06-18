# 项目协作说明

## 生产部署

当用户在本项目里要求“部署到生产环境”“把硬件选型助手部署到生产”“发布最新硬件选型助手”等，默认执行：

- 使用 `docs/production-deploy.md` 的流程。
- 部署源文件默认是 `outputs/2026-06-02-hardware-advisor/costrict-fastgpt-hardware-advisor.html`。
- 生产入口是 `http://192.82.63.218:3000/hardware-advisor.html`。
- 只更新 `/Users/chrisnian/localcode/insurance/frontend/public/hardware-advisor.html` 并只重建生产 `frontend` 服务。
- 不要重建或修改 backend、数据库、FastGPT 配置、生产 `.env`。
- 不要把 SSH 密码、sudo 密码、`.env` 或任何密钥打印到对话或日志摘要里。

如果认证信息没有可用的本机凭据或交互式输入能力，先说明被认证阻塞；不要把密码写入项目文件。

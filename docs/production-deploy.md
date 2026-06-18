# 硬件选型助手生产部署手册

本手册用于把本项目产出的硬件选型助手 HTML 部署到生产环境。后续新会话里，用户只需要说“帮我把它部署到生产环境”，即可按本文执行。

## 部署对象

- 本地源项目：`/Users/chrisnian/Documents/硬件选型表`
- 保险演示项目：`/Users/chrisnian/localcode/insurance`
- 默认源 HTML：`/Users/chrisnian/Documents/硬件选型表/outputs/2026-06-02-hardware-advisor/costrict-fastgpt-hardware-advisor.html`
- 本地目标 HTML：`/Users/chrisnian/localcode/insurance/frontend/public/hardware-advisor.html`
- 生产服务器 SSH alias：`scpdemo`
- 生产项目目录：`/opt/insurance`
- 生产目标 HTML：`/opt/insurance/frontend/public/hardware-advisor.html`
- 生产访问地址：`http://192.82.63.218:3000/hardware-advisor.html`

## 安全边界

- 只部署前端静态 HTML，并只重建生产 `frontend` 服务。
- 不要改动或重启 backend、数据库、FastGPT 配置。
- 不要读取、打印或同步生产 `.env` 内容。
- 不要把 SSH 密码、sudo 密码或任何密钥写入本项目文件、commit、对话总结或日志摘要。
- 如 SSH/sudo 需要密码，使用用户提供的交互式凭据；如果当前环境不能安全输入凭据，停止并说明认证被阻塞。

## 标准流程

先确认源文件存在：

```bash
ls -l /Users/chrisnian/Documents/硬件选型表/outputs/2026-06-02-hardware-advisor/costrict-fastgpt-hardware-advisor.html
```

复制源 HTML 到保险演示项目：

```bash
cp /Users/chrisnian/Documents/硬件选型表/outputs/2026-06-02-hardware-advisor/costrict-fastgpt-hardware-advisor.html \
  /Users/chrisnian/localcode/insurance/frontend/public/hardware-advisor.html
```

在本地项目里构建前端：

```bash
cd /Users/chrisnian/localcode/insurance
npm run build:frontend
```

记录本地 hash：

```bash
cd /Users/chrisnian/localcode/insurance
shasum -a 256 frontend/public/hardware-advisor.html
```

同步 HTML 到生产机：

```bash
cd /Users/chrisnian/localcode/insurance
rsync -av -e "ssh -o StrictHostKeyChecking=accept-new" \
  frontend/public/hardware-advisor.html \
  scpdemo:/opt/insurance/frontend/public/hardware-advisor.html
```

只重建生产前端容器：

```bash
ssh -tt -o StrictHostKeyChecking=accept-new scpdemo \
  "cd /opt/insurance && sudo docker compose -f docker-compose.prod.yml --env-file .env up -d --build --no-deps frontend"
```

如果 sudo 需要从标准输入接收密码，可使用 `sudo -S`，但不要把密码写入命令历史、脚本文件或说明文件。

## 部署后验证

确认公网返回 200：

```bash
curl -fsSI --connect-timeout 8 http://192.82.63.218:3000/hardware-advisor.html
```

预期包含：

```text
HTTP/1.1 200 OK
Content-Type: text/html
```

校验线上内容 hash 和本地一致：

```bash
cd /Users/chrisnian/localcode/insurance
shasum -a 256 frontend/public/hardware-advisor.html
curl -fsS --connect-timeout 8 http://192.82.63.218:3000/hardware-advisor.html | shasum -a 256
```

两个 SHA-256 值必须一致。

## 已验证记录

2026-06-03 曾按上述流程成功部署：

- 本地构建命令：`npm run build:frontend`
- 生产重建范围：`docker compose ... up -d --build --no-deps frontend`
- 公网验证：`HTTP/1.1 200 OK`
- 当次本地与线上 hash 一致：`0e2483c61f24a61c7c9739c3a294501e696967e150e8cbd5f8f577a9e8f5da60`

后续部署应重新计算 hash，不要假设仍是上述值。

# baimo Studio 前端

baimo Studio 的 Web 前端：Next.js 16（App Router）+ React 19 + Tailwind CSS v4，静态导出（`output: "export"`）后由后端托管。

## 本地开发

```bash
npm install
npm run dev        # 开发服务器，http://localhost:5188
```

后端 API 地址通过环境变量 `NEXT_PUBLIC_API_BASE` 配置（见 `src/lib/api.ts`、`src/lib/ws.ts`），未设置时走同源相对路径。本地联调时先按仓库根 README 启动后端（Python `backend/` 或 Rust `rust-backend/`）。

## 常用命令

| 命令 | 说明 |
|------|------|
| `npm run dev` | 开发服务器（端口 5188） |
| `npm run build` | 生产构建，静态导出到 `out/` |
| `npm run start` | 以生产模式启动（端口 5188） |
| `npm run lint` | ESLint 检查 |

## 目录结构

```
frontend/
├── src/
│   ├── app/          # 页面（App Router）：image / video / workflow / history / favorites / settings / login / register
│   ├── components/   # React 组件（生成布局、上传器、结果展示等）
│   ├── hooks/        # 自定义 Hooks（如 useVideoGeneration）
│   └── lib/          # API 客户端（api.ts）、WebSocket（ws.ts）、下载与工具函数
├── public/           # 静态资源
├── next.config.ts    # Next.js 配置（静态导出）
└── package.json
```

## 部署

`npm run build` 后把 `out/` 拷贝到后端静态目录（Python 后端为 `backend/static`），或使用仓库根目录的 Docker Compose 部署，详见根 README。

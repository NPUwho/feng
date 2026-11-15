# 本地运行

## 准备

需要 Python 3.11、Node.js 18+ 和 Git。在仓库根目录参考 `.env.example` 创建本地配置；不要提交实际密钥。模型服务为可选配置，相关功能需要你自己的凭据。

Windows 用户可运行根目录的 `启动风调预顺.bat`。以下为手动启动方式。

## 后端

从仓库根目录进入后端，建议使用独立 Python 环境：

```bash
cd backend
pip install -r requirements.txt
python -m scripts.seed_data
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

`seed_data` 用于准备演示数据库，应在新的本地开发数据库上执行，不要对生产数据库直接运行。

## 前端

另开终端，从仓库根目录运行：

```bash
cd frontend
npm install
npm run dev -- --host 127.0.0.1 --port 5173
```

访问 <http://127.0.0.1:5173>。本地种子账号为 `admin` / `admin123`，仅供演示使用。

- API 文档：<http://127.0.0.1:8000/api/docs>
- 健康检查：<http://127.0.0.1:8000/api/health>

前端也可使用 `npm run build` 构建，再由后端托管。

## 部署前

不要将默认账号、示例密钥或开发服务直接暴露到公网。更换凭据，检查授权与网络边界，并确认数据的使用许可。服务只提供辅助分析，不直接操作工业设备。

# 风调预顺

风电设备预测性维护项目，将监测、故障分析和工单处理放在同一个系统中。

[本地运行](docs/local-development.md) · [后端代码](backend/) · [前端代码](frontend/) · [许可证](LICENSE)

## 项目内容

- 查看风机状态、SCADA 时序数据和振动频谱。
- 结合数据与知识库分析故障，提供维护建议。
- 记录巡检证据、审批、工单和维修后的验证结果。
- 用三维风场展示设备与巡检路径。

后端使用 Python / FastAPI，前端使用 React / TypeScript / Vite。开发环境使用 SQLite，也可通过配置切换到 PostgreSQL。

## 运行

需要 Python 3.11 和 Node.js 18+。完整步骤见[本地运行说明](docs/local-development.md)。Windows 用户也可以从仓库根目录运行 `启动风调预顺.bat`。

AI 功能需要自行配置模型服务；未配置密钥时，不应将演示结果理解为真实模型诊断。

## 验证

后端：

```bash
cd backend
python -m pytest tests/ -v --tb=short
```

前端：

```bash
cd frontend
npm run build
```


## 使用边界

这是开发与演示项目，不是经过现场验证的工业控制系统。诊断与预测只用于辅助分析，不直接控制设备，也不替代专业人员判断。

示例数据和默认账号仅用于本地演示。部署前应更换账号与密钥、检查访问权限，并遵守所用数据集的许可条件。

## 许可证

代码使用 [Apache License 2.0](LICENSE)。第三方依赖见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 和 [NOTICE](NOTICE)；第三方数据仍受各自条款约束。

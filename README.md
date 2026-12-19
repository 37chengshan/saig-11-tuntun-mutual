# SAIG #11 · 豚豚帮我找人带饭：A2A 互助单全流程（独立运行仓库）

## 快速启动
```bash
./start.sh
# 访问 http://127.0.0.1:4180/studio?agent=11&order=11
```

## 自动化验收测试
```bash
npm test
```

环境变量模板见 `./env.example`（零硬编码密钥，默认 100% 本地确定性运行，配置 `OPENDESIGN_API_KEY` 可叠加在线对话）。

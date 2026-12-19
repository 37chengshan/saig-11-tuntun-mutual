<p align="center"><img src="docs/icon.svg" width="64" alt=""></p>
<h1 align="center">豚豚互助 · 帮我带份饭</h1>

说清想吃什么、几点送到，豚豚只问几位顺路的同学，接不接、何时放款都由双方决定。

[▶ 在线体验](https://tuntun.citygenius.top/) · [🏠 数命平台总站](https://hub.citygenius.top/) · 演示视频：待补

## 对照赛题

### #11 · 要做什么

| 要求 | 实现方式 | 状态 |
| --- | --- | :---: |
| 我的豚豚把一句话拆成任务卡（要什么、送到哪、几点前、愿意付多少跑腿费） | `parse` 提取品类、公共交接点、截止时间和积分；缺项不能发单。 | ✅ |
| 按协议发给附近同学的豚豚；对方豚豚按主人预设规则先筛，再问主人愿不愿意接 | 按时段、起接积分和黑名单筛选，在浏览器模拟 24 个同学的收件箱，每轮至多邀请 3 人。 | ✅ |
| 双方豚豚确认价格、时间、地点，完成后互评 | 帮忙方接受条件后，求助方再确认；送达、签收后双方各评一次。 | ✅ |
| 写一份豚豚之间的消息格式（JSON）文档，可参考开放的 A2A 协议 | 下方给出 `engine.js` 实际生成的邀请和后续事件约定。 | ✅ |

### 验收标准

| 标准 | 分值 | 实测证据 |
| --- | ---: | --- |
| 一句话到完成一单全流程跑通 | 35 | `npm test` 的 #11 用例从一句话走到互评，3 个收件箱各收到 1 条邀请，最终评分为 4、5 星。 |
| 每一步花钱、见面的决定都经过主人确认 | 20 | 缺授权、冒用角色、提前签收、重复放款均被拒绝；5 积分结算后帮忙方余额 205。 |
| 消息格式文档清楚、别人能照着接 | 20 | 测试逐条检查 JSON-RPC 版本、订单号、消息编号唯一性和邀请载荷。 |
| 对话自然、主人随时看得到进度 | 15 | 可在协议或进度记录面板核对发单、接单与送达；自然度留给现场体验。 |
| 说明完整 | 10 | `test/tuntun-11to16.test.mjs` 共 8 项通过，含异常分支。 |

### 豚豚之间怎么传消息

输入「中午十二点半前帮我带份饭，送到二号楼门口，跑腿费 5 积分」。勾选三项授权，发单，再切换角色完成接单与签收。首条邀请如下：

```json
{
  "jsonrpc": "2.0", "id": "T1-1", "method": "message/send",
  "params": {"message": {
    "kind": "message", "role": "user", "messageId": "T1-1", "contextId": "T1",
    "parts": [{"kind": "data", "data": {
      "event": "invite", "from": 0, "to": 17,
      "kind": "带饭", "due": "12:30", "fee": 5, "place": "二号楼门口"
    }}]
  }}
}
```

`contextId` 串起一单，`id` 与 `messageId` 相同，为订单号加消息序号。`from` / `to` 是角色编号，0 表示求助方。只有 `invite` 携带任务卡；后续依次为 `offer` → `confirm` → `deliver` → `settled` → `rated`，互评通知不带星级。拒接用 `decline`，其余邀请关闭用 `close`，退回用 `cancel`，争议用 `dispute`。这是本地 A2A 风格报文，不是公网消息端点。

## 架构

![豚豚互助 · 帮我带份饭架构图](docs/architecture.png)

- 前端：React 19 + Vite，`src/Studio.jsx` 负责会话，`agents/11-tuntun-mutual/Canvas.jsx` 展示互助 · 帮我带份饭。
- 后端：Node.js + Hono，`server/main.mjs` 接收 `POST /api/hub/agents/11/chat`；`engine.js` 的互助规则在浏览器执行。
- 存储：画布和会话保存在当前浏览器的 `localStorage`，不是跨设备共享账户。
- 模型：OpenDesign 的 `deepseek-v4.1-flash-eco` 可辅助理解求助并填写任务卡，不替主人授权、接单或结算。

[下载交互架构图](docs/architecture.html)（保存后用浏览器打开）

## 快速开始

使用 Node.js 24 和 npm，在仓库根目录执行：

```bash
npm install --no-audit --no-fund
npm run build
npm test
bash start.sh
```

打开 [本地工作台](http://127.0.0.1:4180/studio?agent=11&order=11)。端口可用 `PORT` 调整。

环境变量见 [.env.example](.env.example)。在启动前通过终端设置 `OPENDESIGN_API_KEY` 才能使用在线对话；不配置也能操作本地画布。

## 目录结构

<details>
<summary>展开两层源码目录（省略依赖、缓存和构建产物）</summary>

```text
.
├── .env.example
├── .gitignore
├── Kubai-LICENSE
├── README.md
├── agents/
│   └── 11-tuntun-mutual/
├── docs/
│   ├── architecture.html
│   ├── architecture.png
│   └── icon.svg
├── env.example
├── hub/
│   └── portal.manifest.json
├── index.html
├── package.json
├── public/
│   ├── mascot/
│   └── photos/
├── server/
│   ├── guard.mjs
│   ├── main.mjs
│   ├── portal.mjs
│   ├── provider.mjs
│   ├── review.mjs
│   └── runtime.mjs
├── src/
│   ├── KubaiIcon.tsx
│   ├── Machine.jsx
│   ├── Mascot.jsx
│   ├── ObjectIcon.jsx
│   ├── Penguin.jsx
│   ├── Portal.jsx
│   ├── Resizer.jsx
│   ├── Sidebar.jsx
│   ├── StepsCard.jsx
│   ├── Studio.jsx
│   ├── Think.jsx
│   ├── Welcome.jsx
│   ├── clean-orb.jsx
│   ├── common.jsx
│   ├── data/
│   ├── hub.css
│   ├── icons.jsx
│   ├── kubai-data.ts
│   ├── main.jsx
│   ├── portal.css
│   ├── privacy.mjs
│   ├── sidebar.css
│   ├── single.jsx
│   ├── steps.css
│   ├── studio.css
│   ├── think.css
│   └── welcome.css
├── start.sh
├── test/
│   └── tuntun-11to16.test.mjs
└── vite.config.mjs
```

</details>

## 合规与红线

- **不使用任何真实学生信息**：使用 24 个虚构角色和 14 处公共交接点；演示请勿填写真实个人信息。
- **比赛中不接真实支付，用虚拟积分**：每人初始 200 积分，签收前冻结；没有充值、提现或支付通道。

## 截图

当前仓库未收录演示截图。可按上面的步骤在本地工作台复现。

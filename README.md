<p align="center"><img src="docs/icon.svg" width="64" alt=""></p>
<h1 align="center">豚豚互助 · 帮我带份饭</h1>

说出想请人帮忙的事，豚豚先找顺路的同学。双方确认时间、地点和积分后，才开始这次互助。

[▶ 在线体验](https://tuntun.citygenius.top/studio?agent=11&order=11) · [🏠 数命平台总站](https://hub.citygenius.top/) · [演示视频](https://c.wss.ink/f/9sprvo2ocv5)（至 12 月 26 日）

## 发出请求

例如「中午十二点半前帮我带份饭，送到二号楼门口，跑腿费 5 积分」。豚豚把带饭、二号楼门口、12:30 和 5 积分填进任务卡。求助人逐项同意花费、见面和公开交接点后才能发出。

## 找到顺路的同学

演示中有 24 位虚拟同学，每位都有独立收件箱。先按空闲时段、起接积分和个人设置筛选，再向最多 3 位同学发送邀请。对方可以拒绝，所有人都谢绝后，由求助人决定是否继续找人。

## 确认与交接

有人愿意接单后，其他邀请关闭。求助人再确认一次约定，接单人送达，求助人签收，冻结的积分才转给对方。双方各评一次，进度记录保留每一步。

本项目使用虚拟同学和虚拟积分，单笔最多 50 积分，不接入真实支付。

[消息协议与 JSON 示例](docs/protocol.md)

多人同时访问：单独体验请在各自的浏览器中开启 Demo；要协作完成同一笔订单，请关闭 Demo，在不同设备或独立浏览器配置中分别登录求助方和接单方账号，订单进度会实时同步。

## 本地体验

运行 `bash start.sh` 后打开[本单工作台](http://127.0.0.1:4180/studio?agent=11&demo=1&order=11)。从对话整理需求，本人确认三项授权后才发单。右上角 Demo 使用虚拟同学和积分，关闭后登录可用实时订单。在线对话需要配置 OpenDesign，详见运行指南。

## 使用画面

[![任务卡](docs/screenshots/01.png)](docs/screenshots/01.png) [![同学响应](docs/screenshots/02.png)](docs/screenshots/02.png) [![交接记录](docs/screenshots/03.png)](docs/screenshots/03.png) [![互评](docs/screenshots/04.png)](docs/screenshots/04.png) [![手机端](docs/screenshots/05.png)](docs/screenshots/05.png)

[一页说明](docs/overview.md) · [系统架构](docs/architecture.png) · [运行指南](docs/guide.md)

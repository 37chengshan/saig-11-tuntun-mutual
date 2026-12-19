# 豚豚互助消息协议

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

# 家庭照明的分身份授权与离线指令接续

住户、安装单位和照明网关之间的本地控制资料。项目中的人员、组织、地点、编号和业务记录均为合成资料。

## 运行

使用 Python 3.11，仅依赖标准库。

```sh
python3 -m unittest discover -s tests -v
python3 peer_source.py --port 8765
```

在另一个终端查询本机服务。

```sh
curl --fail http://127.0.0.1:8765/records
```

## 本地来源接口

`GET /health` 查询资料服务是否就绪。`GET /records` 给出资料名。
`GET /records/{catalog}` 返回该类资料的 `records` 数组，`GET /records/{catalog}/{id}` 返回单条资料。
时间标记用带时差的 ISO 8601 字符串。同一份业务对象各次变化用新行表示，由各自资料的事件时间和收悉时间区分。空值表示来源未填写或未知，不代表否定。

## 资料口径

accounts 由各自身份台给出。households 是网关当前住户的登记资料。invitations 包含住户邀请、执行人接纳与房间功能范围。work_orders 记录安装单位及人员的合同覆盖，home_checks 记录上门确认。order_changes 是工单资料的新状态。
device_assignments 的 binding 是网关看到的绑定编号，设备在挪房后会有新 binding。commands 是记录的原始操作请求，basis 是请求者声明的权限依据，不能据此推断操作被执行。gateway_facts 记录网关截取的接收、断接和执行事实，执行事实不采用上传时间推定。

## 合作方回执

`fixtures/operations.json` 给出合作方接收的消息类型与字段。
`POST /partner/{operation}` 还需带调用方的 `message_id`。服务保留收到的消息和对应回执。相同消息编号和内容可重复提交，消息内容不同返回 409。
`GET /partner/{operation}/{message_id}` 查询该合作方是否记录了消息以及它的回执。
部分消息模拟记录后连接异常，`lost_replies` 中的消息在首次提交时返回 503，查询仍能找到真实回执。
合作方回执证明这一方处理了消息，整个业务是否获准由各方各自的数据和承诺决定。此本地服务只在运行期间保留接口接收记录，使用同一合作方进程可连续观察记录。


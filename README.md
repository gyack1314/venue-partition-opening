# 活动空间的实体隔断与开放确认

隔断状态中的 locked 表示到达开端或闭端时对应锁栓锁止。同一隔断只有端位与锁止都有效时具备确定物理状态。facilities 描述设备覆盖空间。`layout` 为场馆编制的布局代号。时钟为分钟，活动区间左闭右开。

## 合成设备记录

场地与设备声明保存在 `inputs/site.json`。现场和操作台事件保存在 `inputs/devices.jsonl`，每行一个 JSON 对象，键 `received`、`kind`、`source`、`data` 分别是接收时间、消息类别、发送方、该类消息内容。文件行序保留接收先后，同一时刻使用文件中的顺序。消息内的观察时间可以早于接收时间。发送方或事件关联的标识按现场记录保留。资料可以逐行送入本机另一进程。

## 本机复放

使用 Python 3.11 或兼容版本，所需库均由标准库提供。按接收先后把日志送到标准输出：

```sh
python3 device_feed.py inputs/devices.jsonl
```

外部接收进程在本机监听 TCP 时，可以把端口指定为 `--port`，发送格式仍是一行一个 JSON。复放按已有顺序送出，不按记录时钟等待。

```sh
python3 -m unittest discover -s tests -v
```

# 雪地摩托编队的分段续航与拖回办理

## 现场口径

fleet 的 kwh 是合成数，aux 仅新车能报。route 的 reserve 是试验给的最低可证余量。guide 的 accepted 已实际发给车端，arrived 表示站点见证。hitch 的 attached 是物理挂上，returned 是双方实际接回。未停库不可释放。

parking 以实际从现场回到库位为准。保留区间 low/high 已记在 kwh。独立回撤使用各自装备。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 下一次办理的合成资料

handover-scenario.json 中 before 是共用前序。每次单独选一组后续，和已有历史资料分开回放。at 为同一合成时钟。值岗只能按已证范围使用车与拖具。另一队请求使用同一牵引设备时须实际确认原队已有安排且不会重复占用。接驳车到场和已经接走旅客为独立来件。

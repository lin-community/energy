# energy

[English](README.md) | 简体中文

纯 Lin 实现的电力与能源遥测协议套件，采用可移植 Sans-IO 协议核心（支持 `native`、`x86_64-linux`、`wasm32-wasi`、`js-none`）与 `@file:When(BuildTarget.HAS_NET)` 隔离的 `smart-socket` TCP 传输适配器。

## 支持协议

- **IEC 60870-5-104**：APCI（`0x68` 起始帧、I 帧模 32768 `k`/`w` 滑动窗口、S 帧监控确认、U 帧 `STARTDT`/`STOPDT`/`TESTFR`）、ASDU 编解码（单/双点遥信、标度化/浮点遥测、带 `CP56Time2a` 时标遥信/遥测、单/双点遥控、总召唤 `C_IC_NA_1`）与 Sans-IO 主站/子站状态机 `Iec104Station`。
- **DL/T 645-2007 智能电表**：支持 `0xFE` 前导字节与 `0x68`..`0x16` 帧格式、6 字节 BCD 表号、数据域 `+0x33`/`-0x33` 偏移编解码、模 256 CS 校验和、4 字节数据标识（`DI0..DI3`）以及电量/电压/有符号电流 BCD 数值解码与 `Dlt645MeterCore`。
- **OCPP 1.6J / 2.0.1 充电桩 JSON-RPC**：基于 `std.json` 实现带深度与长度上限保护的 `CALL`/`CALLRESULT`/`CALLERROR` 帧解析及 `OcppChargePoint` / `OcppCentralSystem` 状态机（`BootNotification`、`Heartbeat`、`Authorize`、`StartTransaction`、`MeterValues`、`StopTransaction`）。
- **IEC 61850 MMS-lite**：严格定长 BER/TLV 编解码（拒绝不定长与超限/深嵌套炸弹），支持 `Initiate`、`Read`、`ConfirmedError` 与 `InformationReport` 以及 `MmsServerCore`。
- **`smart-socket` 适配器**：直接提供 `Iec104Protocol`、`Dlt645Protocol`、`OcppProtocol`、`MmsProtocol`（`smart_socket.Protocol[T]`）及 `Iec104TcpServer` / `Iec104TcpClient`。

## 安装

在 `lin.toml` 中添加依赖（需要 Lin `>=0.22.0`）：

```toml
[dependencies]
energy = { pkg = "lin-community/energy", version = "^0.1.2" }
```

## 快速开始

```lin
import energy

pub fun Main() {
	var client = energy.Iec104Station.NewClient(1u16)
	_ = client.BuildStartDt()
}
```

## 性能基准

基于 Apple Silicon 实测（`aarch64-macos`，`Lin 0.22.0-rc.1`，`lin bench --opt speed --samples 5 --time 200ms .`）：

| 基准用例 | 0.1.1 | 0.1.2 | 提速 | 吞吐 | B/op | allocs/op |
|---|---:|---:|---:|---:|---:|---:|
| `BenchIec104ApduDecode` | 420.5 ns | **313.9 ns** | **1.34x** | 60.8 MB/s | 81 B | 2 |
| `BenchDlt645FrameDecode` | 316.1 ns | **302.9 ns** | **1.04x** | 50.4 MB/s | 64 B | 2 |

## 许可证

[Apache-2.0](LICENSE)

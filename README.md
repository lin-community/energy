# power-grid

English | [简体中文](README.zh-CN.md)

Pure-Lin power and energy telemetry protocol suite combining portable Sans-IO protocol cores (`native`, `x86_64-linux`, `wasm32-wasi`, `js-none`) with `HAS_NET`-gated `smart-socket` TCP framing adapters.

## Protocols

- **IEC 60870-5-104**: APCI (`0x68`, I-frame mod-32768 `k`/`w` windowing, S-frame supervisory ack, U-frame `STARTDT`/`STOPDT`/`TESTFR`), ASDU codec (`M_SP_NA_1`, `M_DP_NA_1`, `M_ME_NB_1`, `M_ME_NC_1`, `M_SP_TB_1`, `M_ME_TF_1`, `C_SC_NA_1`, `C_DC_NA_1`, `C_IC_NA_1`), `CP56Time2a` timestamps, and Sans-IO Client/Server `Iec104Station`.
- **DL/T 645-2007**: Smart meter `0xFE` preamble & `0x68`..`0x16` framing, 6-byte BCD meter addresses, `+0x33`/`-0x33` data-field offset encoding, mod-256 CS checksum verification, 4-byte `DI0..DI3` identifiers, BCD energy/voltage/signed-current decoders, and Sans-IO `Dlt645MeterCore`.
- **OCPP 1.6J / 2.0.1 JSON-RPC**: Bounded `CALL` / `CALLRESULT` / `CALLERROR` framing built on `std.json`, plus `OcppChargePoint` and `OcppCentralSystem` state machines (`BootNotification`, `Heartbeat`, `Authorize`, `StartTransaction`, `MeterValues`, `StopTransaction`).
- **IEC 61850 MMS-lite**: Strict definite-length BER/TLV framing with anti-bomb depth and length caps for `Initiate`, `Read`, `ConfirmedError`, and `InformationReport`, plus `MmsServerCore`.
- **`smart-socket` Adapters**: Direct `Iec104Protocol`, `Dlt645Protocol`, `OcppProtocol`, and `MmsProtocol` implementations (`smart_socket.Protocol[T]`) plus `Iec104TcpServer` / `Iec104TcpClient` gated behind `@file:When(BuildTarget.HAS_NET)`.

## Installation

Add `power-grid` to your `lin.toml` (requires Lin `>=0.22.0`):

```toml
[dependencies]
power_grid = { pkg = "lin-community/power-grid", version = "^0.1.0" }
```

## Quick Start

```lin
import power_grid

pub fun Main() {
	var client = power_grid.Iec104Station.NewClient(1u16)
	_ = client.BuildStartDt()
}
```

## License

[Apache-2.0](LICENSE)

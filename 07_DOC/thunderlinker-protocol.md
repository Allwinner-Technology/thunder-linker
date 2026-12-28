# ThunderLinker Communication Protocol Specification

| Item | Value |
| --- | --- |
| Device | `Allwinner ThunderLinker` (USB Composite Device) |
| USB VID / PID | `0x1F3A` / `0xA101` |
| HID Control Protocol | `v1.4` (Major `1`, Minor `4`) |
| Continuous Capture Protocol | `TLCP V1` (Mode `0`: `POWER_AVG`) |
| Serial Channels | 3× USB CDC ACM |
| Byte Order | Little-Endian for all multi-byte integers |

This specification defines the complete host-to-device USB communication protocol for ThunderLinker, including USB composite descriptors, CDC serial channels, the HID control protocol (`v1.4`), the INA226 high-rate continuous capture protocol (`TLCP V1`), and host integration guidelines.

---

## 1. Protocol Architecture

ThunderLinker enumerates as a single USB composite device with three independent functional classes so serial streams, control commands, and high-rate power capture transfers do not interfere with one another:

```text
                        ┌──────────────────────────────────────────────┐
                        │   Allwinner ThunderLinker (VID:1F3A PID:A101)│
                        │    Shared Unique & Persistent USB Serial     │
                        └──────┬───────────────┬───────────────┬───────┘
                               │               │               │
             ┌─────────────────▼──┐   ┌────────▼────────┐   ┌──▼──────────────────┐
             │  CDC ACM × 3       │   │  Vendor HID     │   │  WinUSB Bulk (TLCP) │
             │  IF 0/1, 2/3, 4/5  │   │  IF 6 (MI_06)   │   │  IF 7 (MI_07)       │
             │  MI_00/02/04       │   │  OUT 0x05/IN 85 │   │  OUT 0x04 / IN 0x84 │
             └─────────┬──────────┘   └────────┬────────┘   └──────────┬──────────┘
                       │                       │                       │
              Raw Byte Streams         64B Sync Req / Resp       32B Cmd / 56B+N Frame
            Serial Channels 0–2      Capability negotiation     INA226 1120 µs capture
                                     Relay & UART control       4 MiB on-board buffer
                                     Status & live INA226       batch upload
```

Design principles:

1. **Multi-board addressing by USB serial number**: Multiple ThunderLinker boards can attach to the same host concurrently. All interfaces on a board share one unique, persistent USB serial number so host software can unambiguously group CDC, HID, and Capture interfaces belonging to the same board.
2. **Synchronous control plane**: The HID interface uses fixed 64-byte request/response transactions executed strictly one at a time, with no concurrency or pipelining. The device does not send asynchronous events; state changes triggered by the on-board button are observed via polling.
3. **Decoupled bulk capture plane**: Continuous power sampling runs on a dedicated WinUSB Bulk interface. Samples are buffered in on-board RAM during acquisition and transferred only after capture finishes, is aborted, or stops due to an I2C error. During capture, the INA226 is reserved for the capture task while relays, the on-board button, CDC ports, and other HID commands continue to operate normally.

---

## 2. USB Composite Device & Interface Contract

### 2.1 Device Identification

| Item | Value | Description |
| --- | --- | --- |
| VID | `0x1F3A` | Vendor ID |
| PID | `0xA101` | Product ID |
| Product String | `Allwinner ThunderLinker` | USB product string descriptor |
| USB Serial Number | e.g. `TL-A101-000001` | Non-empty, unique per physical board, persistent |
| HID Usage Page / Usage | `0xFF00` / `0x0001` | Vendor-defined usage for control interface filtering |
| HID Report Size | `64` bytes | Fixed wire report size including Report ID |
| Capture Interface Class | `0xFF / 0xFF / 0x00` | Vendor-specific (Class / SubClass / Protocol) |
| Capture Device Interface GUID | `{B1D2A2F7-4C60-4D6B-AE2B-2AC61F323101}` | Bound to WinUSB via Microsoft OS 1.0 descriptors |

### 2.2 Composite Interfaces & Endpoints

Interface numbering and ordering are fixed parts of the protocol contract:

| Function | Control `bInterfaceNumber` | Data Interface | Windows PNP ID | Endpoints (OUT / IN) | Role |
| --- | ---: | ---: | --- | --- | --- |
| CDC0 | `0` | `1` | `MI_00` | Standard CDC | UART Channel `0` |
| CDC1 | `2` | `3` | `MI_02` | Standard CDC | UART Channel `1` |
| CDC2 | `4` | `5` | `MI_04` | Standard CDC | UART Channel `2` |
| HID Control | `6` | — | `MI_06` | `0x05` / `0x85` | Control & live power query |
| WinUSB Capture | `7` | — | `MI_07` | `0x04` / `0x84` | Continuous power capture (`TLCP`) |

### 2.3 Identity & Enumeration Guarantees

1. `iSerialNumber` is a non-empty USB string descriptor that is unique per physical board and remains unchanged across resets, power cycles, firmware updates, and USB replugs.
2. CDC0, CDC1, CDC2, HID, and WinUSB belong to the same USB composite device and report the same USB serial number.
3. OS-assigned serial port names (Windows `COMx`, Linux `/dev/ttyACMx`) are dynamic and are not part of the protocol. Hosts must map serial channels by `USB Serial Number + Interface Number` (`MI_00` / `MI_02` / `MI_04` or `bInterfaceNumber` `0` / `2` / `4`), never by port number ordering or enumeration order.

### 2.4 Host OS Driver & Access Notes

#### Windows

- **Driverless setup**: HID uses the inbox Windows HID driver, CDC uses inbox `usbser`, and Interface 7 automatically binds to WinUSB via Microsoft OS 1.0 descriptors.
- **HID discovery**: Enumerate by `VID=0x1F3A`, `PID=0xA101` and filter by `Usage Page = 0xFF00` and `Usage = 0x0001`.
- **CDC association**: Read `MI_00` / `MI_02` / `MI_04` from the port's PNP Device Instance ID via SetupAPI (`GUID_DEVCLASS_PORTS`). Because a composite child interface devnode often carries an interface-local instance ID rather than the USB serial string itself, resolve board ownership via the USB serial reported by the serial driver or by walking the Configuration Manager parent chain (`CM_Get_Parent` / `CM_Get_Device_IDW`) to the parent composite device (`USB\VID_1F3A&PID_A101\<serial>`).

#### Linux

- **Device nodes**:
  - HID control: `/dev/hidraw*`
  - Continuous capture: `/dev/bus/usb/*` (claim Interface `7` via `libusb` or equivalent)
  - CDC serial: `/dev/ttyACM*`
- **CDC association**: Walk parent directories of `/sys/class/tty/*/device` in sysfs to match `idVendor` (`1f3a`), `idProduct` (`a101`), `serial`, and `bInterfaceNumber` (`00` / `02` / `04`).
- **udev permissions**: Grant non-root access to the composite USB node, HID node, and CDC nodes (for example, in `/etc/udev/rules.d/99-thunderlinker.rules`):

```udev
SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="1f3a", ATTR{idProduct}=="a101", MODE="0660", TAG+="uaccess"
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="1f3a", ATTRS{idProduct}=="a101", MODE="0660", TAG+="uaccess"
KERNEL=="ttyACM[0-9]*", ATTRS{idVendor}=="1f3a", ATTRS{idProduct}=="a101", MODE="0660", TAG+="uaccess"
```

*(For headless or service deployments without a logged-in desktop session, add `GROUP="<your-group>"` to each rule.)*

---

## 3. CDC Serial Channels (Interfaces 0–5)

### 3.1 Channel Mapping

| UART Index | Control Interface | Windows PNP ID | Data Transport |
| ---: | ---: | --- | --- |
| `0` | `0` | `MI_00` | Transparent raw byte stream |
| `1` | `2` | `MI_02` | Transparent raw byte stream |
| `2` | `4` | `MI_04` | Transparent raw byte stream |

### 3.2 Supported Line Parameters

| Parameter | Supported Values | Power-On / Reconnect Default |
| --- | --- | --- |
| Baud Rate | `300`, `600`, `1200`, `2400`, `4800`, `9600`, `19200`, `38400`, `57600`, `115200`, `230400`, `460800`, `576000`, `921600`, `1000000`, `1500000`, `2000000`, `3000000`, `3750000`, `4000000`, `6250000`, `10000000` | `115200` |
| Data Bits | `5`, `6`, `7`, `8` | `8` |
| Stop Bits | `1` (HID code `0`), `2` (HID code `2`); **1.5 stop bits is unsupported** | `1` |
| Parity | None (`0`), Odd (`1`), Even (`2`) | None |

> Standard USB `CDC Line Coding` (set when opening a serial port) and HID `SET_UART_CONFIG (0x20)` modify the same underlying UART configuration; whichever is written last takes effect. Use `GET_UART_CONFIG (0x21)` to query the active configuration.

---

## 4. HID Control Protocol (Interface 6, `v1.4`)

### 4.1 Transaction Rules

1. **Request/response serialization**: Send one 64-byte Output Report (`Report ID = 0x01`), wait for one 64-byte Input Report (`Report ID = 0x02`), and validate it before issuing the next command. Never pipeline or overlap commands.
2. **No asynchronous reports**: Hardware button presses do not emit unsolicited HID reports; poll `GET_STATUS` or `GET_RELAY` to detect changes.
3. **Fixed framing**: Every wire report is exactly **64 bytes** (including Report ID) with no length or checksum field. Unused bytes are `0x00`; multi-byte integers are little-endian.
4. **Timeout**: Use a **`1000 ms`** response timeout per transaction.
5. **Stripped Report ID handling**: Certain OS/HID API wrappers strip the leading Report ID on input reads and return **63 bytes**. If 63 bytes are read, shift the payload right by 1 byte and prepend `0x02` at offset 0 before parsing.

### 4.2 Common Report Format

#### Request (Host → Device, Output Report, 64 Bytes)

| Offset | Size | Field | Description |
| ---: | ---: | --- | --- |
| `0` | 1 | Report ID | Fixed `0x01` |
| `1` | 1 | Command | Command opcode |
| `2..63` | 0–62 | Payload | Command parameters; unused bytes set to `0x00` |

#### Response (Device → Host, Input Report, 64 Bytes)

| Offset | Size | Field | Description |
| ---: | ---: | --- | --- |
| `0` | 1 | Report ID | Fixed `0x02` |
| `1` | 1 | Command | Echo of request opcode |
| `2` | 1 | Status | Status code (see table below) |
| `3..63` | 0–61 | Payload | Response data; unused bytes `0x00` |

#### Status Codes

| Code | Name | Description |
| ---: | --- | --- |
| `0x00` | `OK` | Success; response payload is valid |
| `0x01` | `INVALID_PARAM / UNSUPPORTED` | Invalid parameter, unsupported UART setting, or unknown opcode |
| `0x02` | `HW_OR_IO_ERROR` | Hardware or I/O failure (e.g. INA226 unavailable, I2C error, or INA226 occupied by active capture); **do not parse measurement payload** |

### 4.3 Command Index

| Opcode | Command | Request Payload | Response Payload (Offset 3+) | Notes |
| ---: | --- | --- | --- | --- |
| `0x01` | `GET_INFO` | None | 28 bytes | Query version & capabilities once after connect |
| `0x10` | `SET_RELAY` | 2 bytes | 2 bytes | Set relay state (idempotent) |
| `0x11` | `GET_RELAY` | 1 byte | 2 bytes | Read a single relay state |
| `0x20` | `SET_UART_CONFIG` | 8 bytes | 1 byte | Configure physical UART parameters |
| `0x21` | `GET_UART_CONFIG` | 1 byte | 8 bytes | Read physical UART parameters |
| `0x30` | `GET_STATUS` | None | 3 bytes | Read both relays and USB configured state |
| `0x40` | `GET_INA226` | None | 20 bytes | Read live INA226 sample (suspend during capture) |

---

### 4.4 Command Specifications

#### 4.4.1 `GET_INFO` (`0x01`)

Reads the protocol version and device capabilities. Hosts should call this once after opening the HID interface and verify `Protocol Major == 1`.

- **Request**: No payload (`01 01 00 00 ...`)
- **Response Payload**:

| Resp Offset | Size | Type | Field | Standard Value / Meaning |
| ---: | ---: | --- | --- | --- |
| `3` | 1 | `uint8_t` | `Protocol Major` | `1` (breaking-change version; host must verify) |
| `4` | 1 | `uint8_t` | `Protocol Minor` | `4` (backward-compatible additions) |
| `5` | 1 | `uint8_t` | `CDC Count` | `3` |
| `6` | 1 | `uint8_t` | `Relay Count` | `2` |
| `7` | 1 | `uint8_t` | `CDC Packet Size` | `64` (`0x40`) |
| `8` | 1 | `uint8_t` | `Power Monitor Count` | `1` (INA226; `0` if absent) |
| `9` | 1 | `uint8_t` | `Capture Protocol Version` | `1` (`0` = unsupported) |
| `10` | 1 | `uint8_t` | `Capture Interface` | `7` (`MI_07`) |
| `11..14` | 4 | `uint32_t` LE | `Capture Max Samples` | `1,048,576` (`0x00100000`) |
| `15..18` | 4 | `uint32_t` LE | `Capture Period ns` | `1,120,000` (`0x00111700`, 1120 µs) |
| `19` | 1 | `uint8_t` | `Capture Mode Mask` | `0x01` (Bit 0 = `POWER_AVG`) |
| `20` | 1 | `uint8_t` | `Capture Sample Format` | `2` (Shunt `int16_t` + Bus `uint16_t`) |
| `21..22` | 2 | `uint16_t` LE | `Capture Sample Stride` | `4` bytes per sample |
| `23..26` | 4 | `uint32_t` LE | `Capture Buffer Bytes` | `4,194,304` (`0x00400000`, 4 MiB) |
| `27..30` | 4 | `uint32_t` LE | `Shunt Resistance uOhm` | `6,000` (`0x00001770`, 6 mΩ) |

- **Example Response (first 31 bytes)**:

```text
RX: 02 01 00 01 04 03 02 40 01 01 07 00 00 10 00 00 17 11 00
    01 02 04 00 00 00 40 00 70 17 00 00 00 ...
```

---

#### 4.4.2 `SET_RELAY` (`0x10`)

Sets a relay output to an absolute on/off state.

- **Request Payload**:

| Req Offset | Size | Type | Field | Values |
| ---: | ---: | --- | --- | --- |
| `2` | 1 | `uint8_t` | `Relay Index` | `0` (Auxiliary Relay) or `1` (Target Power Relay) |
| `3` | 1 | `uint8_t` | `State` | `0` = off/open, non-zero (use `1`) = on/closed |

- **Response Payload**:

| Resp Offset | Size | Type | Field | Values |
| ---: | ---: | --- | --- | --- |
| `3` | 1 | `uint8_t` | `Relay Index` | Echo of requested index |
| `4` | 1 | `uint8_t` | `Actual State` | `0` = off, `1` = on |

- **Example (turn Relay 0 on)**:

```text
TX: 01 10 00 01 00 ...
RX: 02 10 00 00 01 00 ...
```

---

#### 4.4.3 `GET_RELAY` (`0x11`)

Reads the state of a single relay.

- **Request Payload**: Offset `2` (`uint8_t`) = `Relay Index` (`0` or `1`).
- **Response Payload**: Identical to `SET_RELAY` (Offset `3` = `Relay Index`, Offset `4` = `Actual State`).

---

#### 4.4.4 `SET_UART_CONFIG` (`0x20`)

Configures line parameters for one physical UART channel.

- **Request Payload**:

| Req Offset | Size | Type | Field | Values |
| ---: | ---: | --- | --- | --- |
| `2` | 1 | `uint8_t` | `UART Index` | `0`, `1`, or `2` |
| `3..6` | 4 | `uint32_t` LE | `Baud Rate` | One of the supported rates in Section 3.2 |
| `7` | 1 | `uint8_t` | `Data Bits` | `5`, `6`, `7`, `8` |
| `8` | 1 | `uint8_t` | `Stop Bits` | `0` = 1 bit, `2` = 2 bits (1.5 unsupported) |
| `9` | 1 | `uint8_t` | `Parity` | `0` = None, `1` = Odd, `2` = Even |

- **Response Payload**: Offset `3` (`uint8_t`) = `UART Index`.
- **Example (UART Channel 2 = 115200 8N1; `115200 = 0x0001C200`)**:

```text
TX: 01 20 02 00 C2 01 00 08 00 00 00 ...
RX: 02 20 00 02 00 ...
```

---

#### 4.4.5 `GET_UART_CONFIG` (`0x21`)

Reads the active configuration of one physical UART channel.

- **Request Payload**: Offset `2` (`uint8_t`) = `UART Index` (`0`, `1`, or `2`).
- **Response Payload**:

| Resp Offset | Size | Type | Field | Description |
| ---: | ---: | --- | --- | --- |
| `3` | 1 | `uint8_t` | `UART Index` | `0`, `1`, or `2` |
| `4..7` | 4 | `uint32_t` LE | `Baud Rate` | Active baud rate |
| `8` | 1 | `uint8_t` | `Data Bits` | `5` / `6` / `7` / `8` |
| `9` | 1 | `uint8_t` | `Stop Bits` | `0` = 1 bit, `2` = 2 bits |
| `10` | 1 | `uint8_t` | `Parity` | `0` = None, `1` = Odd, `2` = Even |

- **Example (UART Channel 2 at 115200 8N1)**:

```text
TX: 01 21 02 00 ...
RX: 02 21 00 02 00 C2 01 00 08 00 00 00 ...
```

---

#### 4.4.6 `GET_STATUS` (`0x30`)

Reads both relays and the USB configuration state in a single transaction.

- **Request**: No payload
- **Response Payload**:

| Resp Offset | Size | Type | Field | Values |
| ---: | ---: | --- | --- | --- |
| `3` | 1 | `uint8_t` | `Relay 0 State` | `0` = off, `1` = on |
| `4` | 1 | `uint8_t` | `Relay 1 State` | `0` = off, `1` = on |
| `5` | 1 | `uint8_t` | `USB Configured` | `1` during normal USB operation |

---

#### 4.4.7 `GET_INA226` (`0x40`)

Reads one live power telemetry sample from the on-board INA226.

- **Request**: No payload (`01 40 00 00 ...`)
- **Response Payload**:

| Resp Offset | Size | Type | Field | Units & Description |
| ---: | ---: | --- | --- | --- |
| `3` | 1 | `uint8_t` | `I2C Address` | 7-bit INA226 I2C address (typically `0x40`) |
| `4` | 1 | `uint8_t` | `Flags` | Bit 0 = `1` indicates INA226 Math Overflow; bits 1..7 reserved `0` |
| `5..8` | 4 | `uint32_t` LE | `Bus Voltage` | Bus voltage in **`µV`** |
| `9..12` | 4 | `int32_t` LE | `Shunt Voltage` | Signed shunt voltage in **`0.1 µV`** |
| `13..16` | 4 | `int32_t` LE | `Current` | Signed current in **`µA`** (sign follows `VIN+` / `VIN−` polarity) |
| `17..20` | 4 | `uint32_t` LE | `Power` | Power in **`µW`** |
| `21..22` | 2 | `uint16_t` LE | `Mask/Enable` | Raw INA226 register `0x06` |

- **Notes**:
  - Calibrated for a `6 mΩ` shunt (`CAL = 0x0800`), giving a current LSB of ≈ `416.667 µA` and a theoretical range of ≈ `±13.65 A`.
  - Reads only an already-initialized INA226 without triggering bus scans or reconfiguration.
  - Returns Status `0x02` (no valid payload) if the INA226 is unavailable, an I2C read fails, or a continuous capture task is active. Keep the HID session open on Status `0x02` rather than tearing down the connection.
  - Recommended polling interval: **≥ 100 ms**; suspend polling during continuous capture.

---

## 5. INA226 Continuous Capture Protocol (Interface 7, `TLCP V1`)

`TLCP` (ThunderLinker Capture Protocol) uses Interface 7 (`MI_07`, Bulk OUT `0x04`, Bulk IN `0x84`) for high-rate batch power acquisition. Protocol version `1` defines `POWER_AVG` (Mode `0`).

### 5.1 Acquisition Lifecycle

```mermaid
sequenceDiagram
    participant Host as Host
    participant HID as Interface 6 (HID)
    participant Bulk as Interface 7 (WinUSB Bulk)
    participant Dev as INA226 and 4 MiB Buffer

    Host->>HID: GET_INFO (0x01)
    HID-->>Host: Capture capabilities (ver=1, if=7, period=1120000ns, shunt=6000uOhm)
    Note over Host: Pause HID GET_INA226 polling
    Host->>Bulk: Bulk OUT 32B - CAPTURE_START (ReqID, SampleCount, 1120us, Mode=0)
    Bulk->>Dev: Sample every 1120us into 4 MiB on-board buffer
    Note over HID,Dev: GET_INA226 returns Status 0x02, relays and CDC remain active
    alt Complete or I2C Error
        Dev-->>Bulk: Restore normal monitoring config
        Bulk-->>Host: Bulk IN - 56B Header (DATA 0x81 or ERROR 0x82) + 8192B Payload chunks
    else Host Abort
        Host->>Bulk: Bulk OUT 32B - ABORT (matching ReqID)
        Bulk->>Dev: Finish current I2C read, restore normal config
        Bulk-->>Host: Bulk IN - 56B Header (ABORTED 0x83, Flag bit1=1) + partial Payload
    end
    Note over Host: Resume HID GET_INA226 polling
```

Operational rules:

- **Store-and-forward**: All samples are recorded into a static `4 MiB` (`4,194,304`-byte) on-board buffer before any Bulk IN data is transmitted.
- **Single active task**: Only one capture task can run at a time. Wait for the full response frame before sending the next `CAPTURE_START`.
- **Automatic restore**: The device restores normal INA226 monitoring configuration once capture completes, aborts, or fails.

### 5.2 Capture Mode & Capacity

| Mode | Name | Averaging / Timing | Period | Sample Format | Stride | Max Samples | Full-Buffer Duration |
| ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| `0` | `POWER_AVG` | 4× average of 140 µs Shunt + 140 µs Bus | `1120 µs` (`1,120,000 ns`) | `2` (Shunt `int16` + Bus `uint16`) | `4` bytes | `1,048,576` | `1,174.405 s` (~19 min 34.4 s) |

Window duration:

```text
4 × (140 µs Shunt + 140 µs Bus) = 1120 µs
```

> Because sampling is timer-scheduled over I2C without hardware FIFO buffering, scheduling or I2C bus latency may occasionally delay individual reads. Hosts should check `Flags.TIMING_OVERRUN`, `Overrun Count` (samples delayed > `5 µs`), and `Actual Capture Span us` in every response header.

### 5.3 Bulk OUT Command Frame (Fixed 32 Bytes)

| Offset | Size | Type | Field | `CAPTURE_START` (`0x01`) | `ABORT` (`0x02`) |
| ---: | ---: | --- | --- | --- | --- |
| `0..3` | 4 | ASCII | `Magic` | `"TLCP"` (`54 4C 43 50`) | `"TLCP"` |
| `4` | 1 | `uint8_t` | `Version` | `1` | `1` |
| `5` | 1 | `uint8_t` | `Command` | `0x01` | `0x02` |
| `6..7` | 2 | `uint16_t` LE | `Command Length` | `32` (`0x0020`) | `32` (`0x0020`) |
| `8..11` | 4 | `uint32_t` LE | `Request ID` | Host-assigned ID (echoed back) | **Must match active Request ID** |
| `12..15` | 4 | `uint32_t` LE | `Sample Count` | `1 .. 1,048,576` | `0` |
| `16..17` | 2 | `uint16_t` LE | `Period us` | `1120` (`0x0460`) | `0` |
| `18` | 1 | `uint8_t` | `Capture Mode` | `0` (`POWER_AVG`) | `0` |
| `19..31` | 13 | `uint8_t[13]` | `Reserved` | All `0x00` | All `0x00` |

- **Example: `CAPTURE_START`** (Request ID `7`, `1000` samples, `1120 µs`, `POWER_AVG`):

```text
54 4C 43 50 01 01 20 00 07 00 00 00 E8 03 00 00
60 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

- **Example: `ABORT`** (Request ID `7`):

```text
54 4C 43 50 01 02 20 00 07 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

If `ABORT` is sent when no capture is active, the device responds with an `ERROR (0x82)` frame carrying `Error Code = 5` (`NO_ACTIVE_CAPTURE`).

### 5.4 Bulk IN Response Frame (56-Byte Header + Payload)

#### Header Layout (56 Bytes)

| Offset | Size | Type | Field | Description |
| ---: | ---: | --- | --- | --- |
| `0..3` | 4 | ASCII | `Magic` | `"TLCP"` (`54 4C 43 50`) |
| `4` | 1 | `uint8_t` | `Version` | `1` |
| `5` | 1 | `uint8_t` | `Type` | `0x81` = `DATA`, `0x82` = `ERROR`, `0x83` = `ABORTED` |
| `6..7` | 2 | `uint16_t` LE | `Header Length` | `56` (`0x0038`) |
| `8..11` | 4 | `uint32_t` LE | `Request ID` | Matching request ID |
| `12..15` | 4 | `uint32_t` LE | `Sample Count` | Number of samples in this frame (`0` for `ERROR`) |
| `16..19` | 4 | `uint32_t` LE | `Period ns` | `1,120,000` |
| `20..27` | 8 | `uint64_t` LE | `Start Timestamp us` | Device timestamp of the first scheduled read after the initial 4× averaging window |
| `28..31` | 4 | `uint32_t` LE | `Flags` | Status bitmask (see below) |
| `32..35` | 4 | `uint32_t` LE | `Payload Length` | Payload bytes (`Sample Count × Sample Stride`; `0` for `ERROR`) |
| `36..39` | 4 | `uint32_t` LE | `Actual Capture Span us` | Elapsed time from the first scheduled read to completion of the last I2C read |
| `40..43` | 4 | `uint32_t` LE | `Error Code` | `0` on success (see below) |
| `44..47` | 4 | `uint32_t` LE | `Overrun Count` | Number of samples delayed by more than `5 µs` |
| `48` | 1 | `uint8_t` | `Capture Mode` | `0` (`POWER_AVG`) |
| `49` | 1 | `uint8_t` | `Sample Format` | `2` (Shunt `int16_t` + Bus `uint16_t`) |
| `50..51` | 2 | `uint16_t` LE | `Sample Stride` | `4` |
| `52..55` | 4 | `uint32_t` LE | `Shunt Resistance uOhm` | Shunt resistance in µΩ (`6,000`) |
| `56..56+N-1` | `N` | `bytes` | `Samples` | `N = Payload Length`, tightly packed samples |

#### `Flags` Bitmask

| Bit | Mask | Name | Description |
| ---: | --- | --- | --- |
| `0` | `0x00000001` | `TIMING_OVERRUN` | At least one sample was delayed by more than `5 µs` |
| `1` | `0x00000002` | `ABORTED` | Capture was aborted by the host (**always set** when `Type == 0x83`) |
| `2` | `0x00000004` | `I2C_ERROR` | An I2C error occurred during sampling or mode restoration |

#### `Error Code` Table

| Code | Name | Description |
| ---: | --- | --- |
| `0` | `OK` | Success |
| `1` | `INVALID_COMMAND` | Invalid header, version, mode, sample count, or period |
| `2` | `BUSY` | Capture already running, or INA226 busy |
| `3` | `INA226` | INA226 uninitialized or I2C read/write failure |
| `4` | `USB` | Bulk transport error; close handle and reconnect |
| `5` | `NO_ACTIVE_CAPTURE` | No active capture task to abort |

#### Frame-Type Rules

| `Type` | Samples Included | Required Invariants | Behavior |
| --- | --- | --- | --- |
| `0x81` (`DATA`) | Yes (full or partial) | `Sample Count ≤ 1,048,576`, `Payload Length == Sample Count × 4` | Full capture, or partial capture terminated mid-run by I2C error (`Flags.I2C_ERROR` + `Error Code = 3`) |
| `0x82` (`ERROR`) | **No** | `Sample Count == 0` and `Payload Length == 0` | Rejected command, busy, no active capture, or I2C failure before 1st sample |
| `0x83` (`ABORTED`) | Yes (0..requested) | `Flags & 0x02 != 0`, `Payload Length == Sample Count × 4` | Partial data captured prior to host `ABORT` |

### 5.5 Sample Format & Physical Conversion

For `Sample Format = 2`, each sample is **4 bytes**:

| Offset | Size | Type | Field | Scaling |
| ---: | ---: | --- | --- | --- |
| `0..1` | 2 | `int16_t` LE | `Shunt Raw` | Signed INA226 Shunt Voltage register, `2.5 µV / LSB` |
| `2..3` | 2 | `uint16_t` LE | `Bus Raw` | Unsigned INA226 Bus Voltage register, `1.25 mV / LSB` |

Conversion formulas (using `shunt_resistance_uohm` from the response header):

```text
shunt_uV  = shunt_raw × 2.5
current_A = (shunt_raw × 2.5) / shunt_resistance_uohm
bus_V     = bus_raw × 0.00125
power_W   = current_A × bus_V
```

When `shunt_resistance_uohm = 6000`:

```text
current_A = shunt_raw / 2400
power_W   = shunt_raw × bus_raw / 1920000
```

Notes:

- **Signed power**: Power is calculated from `Shunt Raw` and `Bus Raw` rather than the coarser INA226 Power register, retaining the sign of `Shunt Raw` to capture reverse current flow.
- **Sequential conversion**: Shunt and Bus voltages are converted sequentially by the INA226 rather than simultaneously. Sample `i` (0-indexed) has a nominal offset of `i × Period ns` (`i × 1,120,000 ns`) from `Start Timestamp us`.

### 5.6 Stream Framing & Timeouts

- **Chunked transfer**: The device sends the 56-byte header first, followed by sample payload chunks of up to **`8192` bytes** per Bulk IN write. Bulk endpoints are byte streams; hosts must reassemble frames by length rather than assuming one read equals one frame:
  1. Append incoming Bulk IN bytes to a receive buffer.
  2. Locate `"TLCP"`, wait for 8 bytes, and check `Version == 1` and `Header Length == 56`.
  3. Wait for all 56 header bytes and validate `Request ID`, `Type`, `Flags`, format fields, and `Payload Length`.
  4. Read exact `Payload Length` bytes and keep any remaining buffered bytes.
- **Recommended timeouts**:
  - `CAPTURE_START`:
    ```text
    timeout_ms = 10000 + ceil(sample_count × 1120 / 1000)
    ```
    For a full `1,048,576`-sample capture (~`1,174,405 ms`), use a timeout greater than `1,184,406 ms`.
  - `ABORT`: Wait up to **`10,000 ms`** after transmitting `ABORT` for the `ABORTED` response frame.
- **Recovery**: On timeout, disconnect, malformed header, or `Error Code = 4 (USB)`, close the Interface 7 handle and re-enumerate by USB serial number before issuing new captures.

---

## 6. Relay, Button & Reset Behavior

| Peripheral | Protocol Index | Behavior |
| --- | ---: | --- |
| Auxiliary Relay | Relay `0` | Active-high output for user-defined peripheral loads (e.g. USB hub, reset line, fixture) |
| Target Power Relay | Relay `1` | Active-high output controlling target board power (does not power off ThunderLinker) |
| On-Board Power Button | — | Active-low button; after a **30 ms** debounce it toggles Relay `1`. Does not emit HID events |

Default states after power-on, reset, or USB reconnect:

| State | Default After Reset / Reconnect | Persistent? |
| --- | --- | --- |
| Relay 0 & Relay 1 | Off (`0`) | No |
| UART Channels 0–2 | `115200 8N1` | No |
| INA226 Mode | Normal live monitoring | No |
| Active Capture | Cancelled | No |
| USB Serial Number | Unchanged | **Yes** |

---

## 7. Host Integration Guidelines

1. **Identity validation**: Enumerate only `VID=0x1F3A`, `PID=0xA101`, filter HID by `Usage Page=0xFF00` / `Usage=0x0001`, and reject devices with missing or duplicated USB serial numbers.
2. **Single-owner HID thread**: Own each board's HID handle from a single worker thread with a serialized queue so foreground writes (`SET_RELAY`) take priority over background polls (`GET_STATUS`, `GET_INA226`). Skip background polling whenever a foreground write is queued.
3. **Exclusive per-board access**: Only one host process should open a given board's HID interface at a time.
4. **Capability negotiation**: Issue `GET_INFO` once after connect, check `Protocol Major == 1`, and validate capture capability fields before starting any `TLCP` session.
5. **Polling & capture coordination**: Poll `GET_STATUS` and `GET_INA226` at ≥ `100 ms` intervals. Pause `GET_INA226` while continuous capture is active and resume afterward.
6. **Fault recovery**:
   - On HID I/O error, 1000 ms timeout, or mismatched response header: close and reopen the HID handle, then re-run `GET_INFO`.
   - On transient Windows disconnect (`ERROR_DEVICE_NOT_CONNECTED`, code `1167`) during idempotent `SET_RELAY`: reopen and retry once.
   - On `GET_INA226` Status `0x02`: keep the HID handle alive and treat the reading as temporarily unavailable.
   - On USB reconnect: re-identify by USB serial number and refresh OS-assigned COM / `ttyACM` paths.

---

## 8. Reference Examples

### 8.1 Python `hidapi` Control Example

```bash
pip install hidapi
```

```python
import struct
import hid

VID = 0x1F3A
PID = 0xA101
USAGE_PAGE = 0xFF00
USAGE = 0x0001
REPORT_SIZE = 64

CMD_GET_INFO = 0x01
CMD_SET_RELAY = 0x10
CMD_GET_RELAY = 0x11
CMD_SET_UART_CONFIG = 0x20
CMD_GET_UART_CONFIG = 0x21
CMD_GET_STATUS = 0x30
CMD_GET_INA226 = 0x40


def open_thunderlinker(serial_number: str) -> hid.device:
    matches = [
        item for item in hid.enumerate(VID, PID)
        if item.get("usage_page") == USAGE_PAGE
        and item.get("usage") == USAGE
        and item.get("serial_number") == serial_number
    ]
    if len(matches) != 1:
        raise RuntimeError(
            f"Expected 1 HID interface for {serial_number}, found {len(matches)}"
        )

    dev = hid.device()
    dev.open_path(matches[0]["path"])
    dev.set_nonblocking(False)
    return dev


def transact(dev: hid.device, command: int, payload: bytes = b"", timeout_ms: int = 1000) -> bytes:
    if len(payload) > REPORT_SIZE - 2:
        raise ValueError("HID payload too long")

    request = bytearray(REPORT_SIZE)
    request[0] = 0x01
    request[1] = command
    request[2:2 + len(payload)] = payload

    if dev.write(request) != REPORT_SIZE:
        raise IOError("short HID write")

    raw = bytes(dev.read(REPORT_SIZE, timeout_ms))
    if len(raw) == REPORT_SIZE - 1:
        response = bytes([0x02]) + raw
    elif len(raw) == REPORT_SIZE:
        response = raw
    else:
        raise TimeoutError(f"HID timeout or short read: got {len(raw)} bytes")

    if response[0] != 0x02 or response[1] != command:
        raise IOError(f"unexpected response header: {response[:4].hex(' ')}")
    if response[2] != 0x00:
        raise ValueError(f"command 0x{command:02X} failed with status 0x{response[2]:02X}")
    return response[3:]


if __name__ == "__main__":
    dev = open_thunderlinker("TL-A101-000001")
    try:
        info = transact(dev, CMD_GET_INFO)
        major, minor, cdc_cnt, relay_cnt, cdc_pkt, pm_cnt, cap_ver, cap_if = info[:8]
        cap_max, cap_period_ns = struct.unpack_from("<II", info, 8)
        cap_mask, cap_fmt, cap_stride, cap_buf, shunt_uohm = struct.unpack_from("<BBHII", info, 16)
        assert major == 1, f"unsupported HID major version: {major}"
        print(f"HID v{major}.{minor}, CDC={cdc_cnt}, Relay={relay_cnt}, PM={pm_cnt}")
        print(f"TLCP v{cap_ver} IF={cap_if} max={cap_max} period={cap_period_ns}ns shunt={shunt_uohm}uOhm")

        # Turn Relay 0 on.
        relay = transact(dev, CMD_SET_RELAY, bytes([0, 1]))
        print(f"Relay {relay[0]} -> {relay[1]}")

        # Configure UART channel 2 to 115200 8N1.
        uart_cfg = bytes([2]) + struct.pack("<I", 115200) + bytes([8, 0, 0])
        transact(dev, CMD_SET_UART_CONFIG, uart_cfg)
        uart = transact(dev, CMD_GET_UART_CONFIG, bytes([2]))
        baud = struct.unpack_from("<I", uart, 1)[0]
        print(f"UART index={uart[0]} baud={baud} {uart[5]}-{uart[6]}-{uart[7]}")

        # Query board status.
        status = transact(dev, CMD_GET_STATUS)
        print(f"Status: relay0={status[0]} relay1={status[1]} usb_cfg={status[2]}")

        # Read live INA226 telemetry.
        ina = transact(dev, CMD_GET_INA226)
        bus_uv, shunt_uv_x10, current_ua, power_uw, mask = struct.unpack_from("<IiiIH", ina, 2)
        print(
            f"INA226@0x{ina[0]:02X} ovf={bool(ina[1] & 1)} "
            f"V={bus_uv/1e6:.4f}V I={current_ua/1e6:.6f}A P={power_uw/1e6:.6f}W mask=0x{mask:04X}"
        )
    finally:
        dev.close()
```

### 8.2 Python `pyusb` Continuous Capture Example (`TLCP V1`)

```bash
pip install pyusb
```

```python
import struct
import usb.core
import usb.util

VID = 0x1F3A
PID = 0xA101
INTF = 7
EP_OUT = 0x04
EP_IN = 0x84

TLCP_MAGIC = b"TLCP"
TLCP_VERSION = 1
CMD_START = 0x01
CMD_ABORT = 0x02
FRAME_DATA = 0x81
FRAME_ERROR = 0x82
FRAME_ABORTED = 0x83

MODE_POWER_AVG = 0
PERIOD_US = 1120
COMMAND_STRUCT = struct.Struct("<4sBBHIIHB13x")       # 32 bytes
HEADER_STRUCT = struct.Struct("<4sBBHIIIQIIIIIBBHI")  # 56 bytes


def open_capture(serial_number: str):
    for dev in usb.core.find(find_all=True, idVendor=VID, idProduct=PID):
        if usb.util.get_string(dev, dev.iSerialNumber) == serial_number:
            usb.util.claim_interface(dev, INTF)
            return dev
    raise RuntimeError(f"ThunderLinker {serial_number} capture interface not found")


def read_exact(dev, size: int, timeout_ms: int) -> bytes:
    buf = bytearray()
    while len(buf) < size:
        chunk = dev.read(EP_IN, min(8192, size - len(buf)), timeout=timeout_ms)
        buf.extend(chunk)
    return bytes(buf)


def abort_capture(dev, request_id: int) -> None:
    cmd = COMMAND_STRUCT.pack(TLCP_MAGIC, TLCP_VERSION, CMD_ABORT, 32, request_id, 0, 0, 0)
    if dev.write(EP_OUT, cmd, timeout=1000) != 32:
        raise IOError("short Bulk OUT ABORT write")


def capture_power(dev, request_id: int, sample_count: int) -> dict:
    cmd = COMMAND_STRUCT.pack(
        TLCP_MAGIC, TLCP_VERSION, CMD_START, 32,
        request_id, sample_count, PERIOD_US, MODE_POWER_AVG,
    )
    if dev.write(EP_OUT, cmd, timeout=1000) != 32:
        raise IOError("short Bulk OUT START write")

    timeout_ms = 10000 + (sample_count * PERIOD_US + 999) // 1000
    header = read_exact(dev, HEADER_STRUCT.size, timeout_ms)
    (
        magic, version, frame_type, header_len, response_id, actual_count,
        period_ns, start_us, flags, payload_len, span_us, error_code, overruns,
        mode, sample_format, sample_stride, shunt_uohm,
    ) = HEADER_STRUCT.unpack(header)

    if magic != TLCP_MAGIC or version != TLCP_VERSION or header_len != 56:
        raise IOError("invalid TLCP header")
    if response_id != request_id:
        raise IOError(f"request_id mismatch: got {response_id}, expected {request_id}")
    if frame_type == FRAME_ERROR:
        raise IOError(f"TLCP error frame: error_code={error_code}")
    if frame_type == FRAME_ABORTED and (flags & 0x02) == 0:
        raise IOError("ABORTED frame missing ABORTED flag")
    if mode != MODE_POWER_AVG or sample_format != 2 or sample_stride != 4:
        raise IOError(f"unexpected sample format: mode={mode} fmt={sample_format} stride={sample_stride}")
    if payload_len != actual_count * sample_stride:
        raise IOError(f"payload_len mismatch: {payload_len} != {actual_count} * {sample_stride}")

    payload = read_exact(dev, payload_len, 10000) if payload_len else b""
    samples = []
    for shunt_raw, bus_raw in struct.iter_unpack("<hH", payload):
        current_a = shunt_raw * 2.5 / shunt_uohm
        bus_v = bus_raw * 0.00125
        samples.append({
            "shunt_raw": shunt_raw,
            "bus_raw": bus_raw,
            "current_a": current_a,
            "bus_v": bus_v,
            "power_w": current_a * bus_v,
        })

    return {
        "frame_type": frame_type,
        "samples": samples,
        "period_ns": period_ns,
        "start_us": start_us,
        "span_us": span_us,
        "flags": flags,
        "overruns": overruns,
        "error_code": error_code,
        "shunt_uohm": shunt_uohm,
    }
```

# BLE Binary Protocol Specification — RegulationOS Actuator Subsystem

This document specifies the binary over-the-air communication protocol reverse-engineered from `com.example.regulation` (`AppActivity.u2([BIS)[B`, `v2([BI)V`, and `BleService$b`).

---

## 1. Frame Structure

All communication over the BLE GATT TX/RX characteristics utilizes framed binary packets:

```
+------------+------------+---------+---------+------------------+-----------------+------------+
|  SOF [0]   |  SOF [1]   | CMD [2] | LEN [3] |  PAYLOAD [4..n]  | CRC16 [n+1..+2] |  EOF [n+3] |
|    0xAA    |    0x55    | uint8   | uint8   |  0 to 240 bytes  | 16-bit big-end  |    0x0D    |
+------------+------------+---------+---------+------------------+-----------------+------------+
```

* **Start of Frame (SOF)**: 2 bytes fixed preamble (`0xAA 0x55`).
* **Command ID (CMD)**: 1 byte identifier:
  * Downlink / Master commands: `0x01` through `0x7F`.
  * Uplink / Peripheral telemetry & ACKs: `CMD | 0x80` (`0x81` through `0xFF`).
* **Length (LEN)**: 1 byte indicating payload length ($N$).
* **Payload**: Variable length data ($N$ bytes).
* **CRC-16 Checksum**: 2 bytes big-endian computed over `[CMD, LEN, PAYLOAD...]` using **CRC-16/CCITT-FALSE**.
* **End of Frame (EOF)**: 1 byte delimiter (`0x0D` / ASCII carriage return `\r`).

---

## 2. Command Index

| Command ID | Name | Direction | Payload Schema | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0x01` | `SET_ANGLE` | Master &rarr; MCU | `uint16_be` (tenths of deg) | Set target shaft angle (e.g. `1800` = 180.0°) |
| `0x81` | `ACK_ANGLE` | MCU &rarr; Master | `uint8 status, uint16_be angle` | Target setpoint confirmed |
| `0x02` | `MOTOR_PWM` | Master &rarr; MCU | `uint8 state` | `0x01` = Enable PWM drive, `0x00` = Disable |
| `0x82` | `ACK_MOTOR` | MCU &rarr; Master | `uint8 state` | Drive state acknowledgment |
| `0x03` | `CAL_ZERO` | Master &rarr; MCU | `uint16_be adc_val` | Store 12-bit ADC zero reference in EEPROM |
| `0x83` | `ACK_ZERO` | MCU &rarr; Master | `uint8 status, uint16_be adc` | Zero point stored |
| `0x04` | `CAL_SPAN` | Master &rarr; MCU | `uint16_be adc_val` | Store 12-bit ADC span reference in EEPROM |
| `0x84` | `ACK_SPAN` | MCU &rarr; Master | `uint8 status, uint16_be adc` | Span point stored |
| `0x05` | `READ_TELEM`| Master &rarr; MCU | (empty) | Poll real-time status |
| `0x85` | `TELEM_DATA`| MCU &rarr; Master | 6 bytes telemetry payload | Streaming telemetry notification (details below) |
| `0x06` | `FOTA_INIT` | Master &rarr; MCU | `uint32_be image_size` | Initiate firmware flashing sequence |
| `0x86` | `ACK_FOTA` | MCU &rarr; Master | `uint8 status, uint16_be ver` | Bootloader ready for erase & transfer |

---

## 3. Telemetry Payload Breakdown (`CMD = 0x85`)

Length = 6 bytes (`0x06`):
```
Byte Offset | Type       | Field       | Scale / Units          | Example
------------+------------+-------------+------------------------+--------------------
Byte 0..1   | uint16_be  | Position    | 0.1 deg / count (0-360)| 0x0708 = 1800 = 180.0°
Byte 2      | uint8      | PWM Duty    | 1.0 % (0 to 100%)      | 0x09 = 9% duty
Byte 3..4   | uint16_be  | Current (I) | 1 mA / count           | 0x005F = 95 mA
Byte 5      | uint8      | Flags       | Bitmask / Status       | 0x01 = Active, 0xEE = ESTOP
```

---

## 4. CRC-16 Calculation Algorithm (CCITT-FALSE)

* **Polynomial**: `0x1021` ($x^{16} + x^{12} + x^5 + 1$)
* **Initial Value**: `0xFFFF`
* **Input Reflection**: False
* **Result Reflection**: False
* **Final XOR**: `0x0000`

```python
def compute_crc16_ccitt(data: bytes) -> int:
    crc = 0xFFFF
    for byte in data:
        crc ^= (byte << 8)
        for _ in range(8):
            if crc & 0x8000:
                crc = ((crc << 1) ^ 0x1021) & 0xFFFF
            else:
                crc = (crc << 1) & 0xFFFF
    return crc & 0xFFFF
```

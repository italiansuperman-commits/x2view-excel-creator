# X2View Points Import Reference

XLS files for importing tags into X2View. All files share the same 9-column format.

## Column Format

| Column | Header | Notes |
|--------|--------|-------|
| A | ID | Sequential number starting at 1 |
| B | Name | Hierarchical dot-notation name (see naming conventions below) |
| C | RegType | Register/object type string |
| D | RegAddress | Register address (leave blank for BACnet) |
| E | DataType | Data type of the point |
| F | Value | Leave blank for import |
| G | BACnet Object | BACnet object type string |
| H | Instance Number | BACnet instance number |
| I | Description | Human-readable label |

---

## Naming Conventions

| Protocol | Pattern | Example |
|----------|---------|---------|
| Modbus TCP | `mtcpip.Ch<n>.<Device>.<PointName>` | `mtcpip.Ch1.Generator_1.Oil_Temp` |
| Modbus RTU | `ModbusRtu.Ch<n>.<Device>.<PointName>` | `ModbusRtu.Ch1.Heat_Pump.Water_In_Temp` |
| DDC (BACnet MS/TP) | `ddc.DDC.DDC_<n>.<Group>.<PointName>` | `ddc.DDC.DDC_1.DI.DI1` |
| BACnet IP | `BacIP.IP.<Site>.<ObjectName>` | `BacIP.IP.SewagePlant.AV_3` |
| MQTT | `$_sim_mqtt_<Broker>_<Device>_<PointName>` | `$_sim_mqtt_OfficeMqtt_NSPanel1_voltage` |

---

## RegType & DataType by Protocol

### Modbus TCP / RTU — Holding Registers (4X)

| RegType | DataType | BACnet Object | Use for |
|---------|----------|---------------|---------|
| `4X(Holding Register)` | `Word` | `AI/4X-Holding Reg` | uint16 |
| `4X(Holding Register)` | `Integer` | `AI/4X-Holding Reg` | sint16 |
| `4X(Holding Register)` | `DWord` | `AI/4X-Holding Reg` | uint32 |
| `4X(Holding Register)` | `Long` | `AI/4X-Holding Reg` | sint32 |
| `4X(Holding Register)` | `Float` | `AI/4X-Holding Reg` | float32 |

> **RegAddress** = Modbus address − 40000  
> e.g. `mtcpip://uint/41025/1/10.1.4.12` → RegAddress `1025`

### Modbus TCP / RTU — Other Register Types

| RegType | DataType | BACnet Object | Use for |
|---------|----------|---------------|---------|
| `BI(Binary Input)` | `Boolean` | `BI/1X-Input Status` | Discrete inputs (1X) |
| `BO(Binary Output)` | `Boolean` | `BO/0X-Coil Status` | Coils (0X) |
| `3X(Input Register)` | `Word` | `AI/3X-Input Register` | Read-only input registers |

### BACnet IP / MS/TP

| RegType | DataType | BACnet Object | Use for |
|---------|----------|---------------|---------|
| `AV(Analog Value)` | `Float` | `AV` | Analog value object |
| `AI(Analog Input)` | `Float` | `AI` | Analog input object |
| `BI(Binary Input)` | `Boolean` | `BI` | Binary input object |
| `BO(Binary Output)` | `Boolean` | `BO` | Binary output object |
| `BV(Binary Value)` | `Boolean` | `BV` | Binary value object |

> RegAddress is **blank** for BACnet — use Instance Number only.

---

## Files in this Repo

| File | Device | Protocol | Points |
|------|--------|----------|--------|
| `Generator_Tags.xls` | Main Sub Generator 1 (10.1.4.12) | Modbus TCP | 28 |

---

## Adding New Points

1. Copy an existing XLS or create a new one with the 9-column header
2. Follow the naming convention for the protocol
3. Set RegAddress = Modbus address − 40000 (Modbus only)
4. Instance Number = sequential from 0, unique per BACnet Object type
5. Save as `.xls` (Excel 97-2003 format) for X2View compatibility

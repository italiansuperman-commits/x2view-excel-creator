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

## Choosing a DataType from a vendor register table

Every vendor Modbus manual states this per register, in one form or another —
that's all the information needed to pick a row from the table above:

| Manual says... | DataType | Registers consumed |
|-----------------|----------|---------------------|
| 16-bit, unsigned range (e.g. `0~25000`) | `Word` | 1 |
| 16-bit, range includes negative values (e.g. `-100~1100`) | `Integer` | 1 |
| 32-bit / "long" / "double", unsigned (e.g. diagnostic bitmask, kWh totalizer) | `DWord` | 2 |
| 32-bit / "long" / "double", signed (e.g. real power in W that can go negative) | `Long` | 2 |
| IEEE-754 float32 | `Float` | 2 |

Notes learned from doing this twice:
- A 32-bit point occupies **two consecutive registers**. Its `RegAddress` is the
  *first* register; skip the second register number entirely (don't give it its
  own row) — see `Error_Code` in `LevelTransmitter_Tags.xls` (0x2005 covers
  0x2005–0x2006, so the next point starts at 0x2007, not 0x2006).
- Scale factors (e.g. "value ×0.001 = m", "×0.01 = °C") and enums (e.g.
  "0=Off, 1=High Alarm, 2=Low Alarm") have no dedicated column — put them in
  **Description**. X2View points are raw register values; scaling/enum
  interpretation happens on the X2View side, not in the import file.
- If a vendor packs two fields into one register (high byte / low byte, as
  MP-C does for `Condition` and `Data_Version_Device_Type`), it's still one
  row/one register — explain the packing in Description rather than splitting
  it into two rows.
- Vendors don't always number registers in the order you'll want to read
  them. Keep the XLS row order matching the vendor's register address order
  (ascending), not the manual's narrative order — makes cross-checking against
  the datasheet much faster later.

---

## Files in this Repo

| File | Device | Protocol | Points |
|------|--------|----------|--------|
| `Generator_Tags.xls` | Main Sub Generator 1 (10.1.4.12) | Modbus TCP | 28 |
| `LevelTransmitter_Tags.xls` | MP-C Ultrasonic Level Transmitter (Supmea) | Modbus RTU | 32 |

---

## Adding New Points for a New Product

1. Find the vendor's Modbus register table (usually a "Communication" or
   "Modbus register address" section of the product manual).
2. Pick the naming prefix from the **Naming Conventions** table based on the
   product's actual wire protocol (TCP gateway vs. direct RTU vs. BACnet vs.
   MQTT) — don't assume TCP by default.
3. Copy an existing XLS with the closest-matching protocol as a starting
   point, or create a new one with the 9-column header.
4. For each register in the vendor table, add one row:
   - `RegAddress` = Modbus address − 40000 (Modbus only; native register
     address, e.g. `0x2001` → `8193`)
   - `DataType` = per the table above, based on the sign/width the manual
     states
   - `Instance Number` = sequential from 0, unique per file
   - `Description` = human-readable label + any scale factor/enum from the
     manual
5. Save as `.xls` (Excel 97-2003 format) — X2View does not import `.xlsx`.
6. Add a row to **Files in this Repo** above.
7. Commit and push so the pattern is available for the next product.

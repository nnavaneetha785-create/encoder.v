#

## 🔧 Design Specifications

| Parameter   | Description         |
| ----------- | ------------------- |
| Inputs      | 4-bit `D`           |
| Outputs     | 2-bit `Y`           |
| Design Type | Combinational Logic |
| HDL         | Verilog             |

## 📊 Truth Table

Only one input should be HIGH at a time.

| D3 | D2 | D1 | D0 | Y1 | Y0 |
| -- | -- | -- | -- | -- | -- |
| 0  | 0  | 0  | 1  | 0  | 0  |
| 0  | 0  | 1  | 0  | 0  | 1  |
| 0  | 1  | 0  | 0  | 1  | 0  |
| 1  | 0  | 0  | 0  | 1  | 1  |

## ⚙️ Working Principle

The encoder converts the active input into a binary code.

```text
D0 = 1 → Y = 00
D1 = 1 → Y = 01
D2 = 1 → Y = 10
D3 = 1 → Y = 11
```

Only one input is assumed to be HIGH at a time.

The simulation tests:

* `D0 = 1`
* `D1 = 1`
* `D2 = 1`
* `D3 = 1`

## 📈 Simulation Result

The simulation waveform demonstrates that the encoder produces the correct binary output for each active input.

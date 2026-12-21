# Arduino mega 2560 CAN Bus – Two-Way LCD Communication (`LCD_Rx_Tx`)

![Platform](https://img.shields.io/badge/Platform-Arduino%20Mega%202560-00979D?logo=arduino) ![Protocol](https://img.shields.io/badge/Protocol-CAN%20Bus%20\(500%20kbps\)-007EC6) ![Controller](https://img.shields.io/badge/Controller-MCP2515%20\(8%20MHz\)-E05D44) ![Display](https://img.shields.io/badge/Display-16x2%20LCD-green)

---

## 📌 Project Overview

**`LCD_Rx_Tx`** is a standalone **bidirectional (two-way) CAN Bus communication system** built with **Arduino Mega 2560** boards, **MCP2515 CAN Bus Modules**, and **16×2 LCD displays**. Instead of relying on a PC Serial Monitor, both nodes display initialization status, sender/receiver IDs, message counters, and incoming/outgoing messages directly on their local 16×2 LCD screens.

Each press of the debounced push button increments a message counter and sends a compact **3-byte CAN frame** containing the receiver node ID, message counter, and message type identifier.

---

## ✨ Features

* **Standalone 16×2 LCD Interface:** Eliminates the need for a Serial Monitor—all startup, TX/RX, and error states appear directly on the LCD.
* **Two-Way (Bidirectional) Communication:** Node 1 (`0x101`) and Node 2 (`0x102`) can both send and receive messages.
* **Debounced Push-Button Trigger:** Uses `INPUT_PULLUP` on Pin `2` with a `40 ms` software debounce to prevent accidental double-sends.
* **Built-In Message Counter:** Tracks the number of button presses (`pushCounter`) and transmits the count with every frame.
* **Bus Error Feedback:** Displays `CAN INIT FAILED` or `SEND FAILED / CHECK CAN BUS` on the LCD when communication issues occur.

---

## 🛠️ Hardware Requirements

| Sr. No. | Component | Quantity | Function |
| :---: | :--- | :---: | :--- |
| 1 | Arduino Mega 2560 (or compatible) | 2 | Main microcontroller for Node 1 and Node 2 |
| 2 | MCP2515 CAN Bus Module | 2 | SPI-to-CAN controller and transceiver |
| 3 | 16×2 Alphanumeric LCD | 2 | Standalone display for status and messages |
| 4 | 10kΩ Potentiometer | 2 | Adjusts LCD contrast (`V0` pin) |
| 5 | Push Button | 2 | Triggers outgoing CAN message on press |
| 6 | 120Ω Termination Resistor | 2 | Bus impedance matching at both ends of the CAN bus |
| 7 | USB Cables / 5V Power Supply | 2 | Power for both nodes |
| 8 | Jumper & Connecting Wires | As required | SPI, LCD, button, and CANH/CANL interconnections |

---

## ⚙️ Communication Parameters

| Parameter | Node 1 Configuration | Node 2 Configuration |
| :--- | :--- | :--- |
| **CAN Controller** | MCP2515 | MCP2515 |
| **CAN Speed** | `500 kbps` | `500 kbps` |
| **Crystal Frequency** | `8 MHz` | `8 MHz` |
| **My Node ID (`MY_NODE_ID`)** | `0x101` | `0x102` |
| **Peer ID (`PEER_ID`)** | `0x102` | `0x101` |
| **Button Pin (`BUTTON_PIN`)** | `Pin 2` (`INPUT_PULLUP`) | `Pin 2` (`INPUT_PULLUP`) |
| **Debounce Delay** | `40 ms` | `40 ms` |
| **CAN Frame Length** | `3 Bytes` | `3 Bytes` |

---

## 🔌 Circuit Connections

### Arduino Mega 2560 ↔ MCP2515, Push Button & 16×2 LCD (Both Nodes)

| Component Pin | Arduino Mega 2560 Pin | Description |
| :--- | :--- | :--- |
| **MCP2515** `VCC` / `GND` | `5V` / `GND` | Module power & ground |
| **MCP2515** `CS` | `Pin 53` | SPI Chip Select (`CAN_CS`) |
| **MCP2515** `SCK` | `Pin 52` | SPI Serial Clock |
| **MCP2515** `SI` (MOSI) | `Pin 51` | SPI Master Out Slave In |
| **MCP2515** `SO` (MISO) | `Pin 50` | SPI Master In Slave Out |
| **16×2 LCD** `RS` | `Pin 22` | Register Select |
| **16×2 LCD** `E` | `Pin 23` | Enable |
| **16×2 LCD** `D4` – `D7` | `Pin 24` – `Pin 27` | 4-bit parallel data lines |
| **16×2 LCD** `VSS` / `VDD` / `RW` | `GND` / `5V` / `GND` | Power & write-only mode |
| **16×2 LCD** `V0` | 10kΩ Potentiometer | Contrast adjustment |
| **Push Button** (Terminal 1) | `Pin 2` | Configured as `INPUT_PULLUP` (active `LOW`) |
| **Push Button** (Terminal 2) | `GND` | Connects pin to `LOW` when pressed |

### CAN Bus Interconnection

| Node 1 (MCP2515) | Node 2 (MCP2515) | Note |
| :--- | :--- | :--- |
| `CANH` | `CANH` | High-level differential bus line |
| `CANL` | `CANL` | Low-level differential bus line |
| `GND` | `GND` | Shared ground reference |

> **Important Notes:**
>
> * Both MCP2515 modules must use matching **500 kbps** and **8 MHz** settings.
> * Enable or connect **120Ω termination resistors** across `CANH` and `CANL` at both ends of the bus.
> * Ensure both Arduino Mega boards share a **common ground (`GND`)**.

---

## 🔄 Frame Format & Working Principle

Each transmitted CAN frame uses a fixed **3-byte payload**:

| Byte Index | `data[0]` | `data[1]` | `data[2]` |
| :--- | :--- | :--- | :--- |
| **Contents** | Receiver ID LSB (`PEER_ID & 0xFF`) | Message Counter (`pushCounter`) | Message Type (`1` = Node 1, `2` = Node 2) |

1. **Initialization:** Both nodes initialize the 16×2 LCD (`NODE 1 STARTING`), configure SPI and the MCP2515 at `500 kbps` (`MCP_8MHZ`), and display `NODE 1 READY / ID: 0x101` once online.
2. **Button Press (Transmit):** `checkButton()` monitors Pin `2` with a `40 ms` debounce. On a valid press (`LOW`), `pushCounter` increments and `sendMessage()` transmits the 3-byte frame.
3. **Message Reception:** `receiveMessage()` verifies that `receivedID == PEER_ID`, `rxLen == 3`, and `rxData[0] == (MY_NODE_ID & 0xFF)`. It then checks `rxData[2]` (`1` or `2`) and displays the corresponding message and counter on the LCD.

---

## 📟 Example LCD Output

### Startup (Node 1)

```text
NODE 1 READY
ID: 0x101
```

### After Node 1 Button Press #1 (Node 1 LCD)

```text
S:101 R:102
#1 Hey N2
```

### When Received on Node 1 from Node 2 (Message #1)

```text
S:102 R:101
#1 Hey N1
```

### Transmission Failure

```text
SEND FAILED
CHECK CAN BUS
```

---

## 📂 Suggested Repository Structure

```text
arduino-can-lcd-tx-rx/
├── node1/
│   └── node1.ino       # Node 1 firmware (MY_NODE_ID: 0x101, PEER_ID: 0x102)
├── node2/
│   └── node2.ino       # Node 2 firmware (MY_NODE_ID: 0x102, PEER_ID: 0x101)
├── docs/
│   └── wiring.png      # Wiring & LCD connection diagram
└── README.md
```

---

## 🚀 How to Run

1. Open the **Arduino IDE** and install the **`mcp_can`** library (`coryjfowler/MCP_CAN_lib`). The `LiquidCrystal` and `SPI` libraries are built into the Arduino IDE.
2. Wire both **Arduino Mega 2560** boards to their **MCP2515** modules, **16×2 LCDs**, and **push buttons** as listed above.
3. Upload the **Node 1** sketch (`MY_NODE_ID 0x101`, `PEER_ID 0x102`, message type `1`) to the first Arduino Mega.
4. For **Node 2**, swap the IDs (`MY_NODE_ID 0x102`, `PEER_ID 0x101`), set the transmitted message type to `2`, and listen for message type `1`, then upload to the second Arduino Mega.
5. Power both nodes (no PC Serial Monitor needed), adjust the 10kΩ LCD contrast pots if text is faint, and press either push button to test two-way LCD communication.

---

## 🔮 Future Improvements

* Add automatic acknowledgment (ACK) frames and retry handling on `SEND FAILED`.
* Support arbitrary text messages instead of fixed message types (`1` / `2`).
* Switch to an I2C 16×2 LCD backpack to reduce wiring to just 4 pins (`VCC`, `GND`, `SDA`, `SCL`).
* Store `pushCounter` and bus error logs in EEPROM so counts persist across power cycles.

---

## 📄 License

This project is open-source and intended for educational and academic use.
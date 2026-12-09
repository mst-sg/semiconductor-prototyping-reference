# SECS/GEM PLC Gateway & Legacy Fab Equipment Interface Checklist

Engineering reference for bridging PLC-controlled and serial-interface semiconductor tools to fab EAP / MES hosts over **SEMI E4 (SECS-I)**, **SEMI E5 (SECS-II)**, **SEMI E30 (GEM)**, and **SEMI E37 (HSMS)**.

Compiled from public integration guides and interface hardware listings at [mstchip.com/store/secs-gem-interface-hardware](https://mstchip.com/store/secs-gem-interface-hardware).

## 1. Legacy Equipment-to-Host Architecture Layers

| Layer | Typical Equipment Side | Host / Fab Side | Key Verification Check |
|---|---|---|---|
| **Physical / Serial Link** | RS-232 / RS-485 / RS-422 controller ports | 10/100 Mbps Industrial Ethernet (VLAN-isolated) | Confirm baud rate, parity, framing, ESD/surge isolation, and DIN-rail power rail |
| **Fieldbus / PLC Protocol** | Modbus RTU/TCP, Siemens S7, Mitsubishi MC, Omron FINS, EtherNet/IP, OPC UA | SECS/GEM edge gateway or IPC bridge | Map PLC register addresses to SVIDs, ECIDs, CEIDs, and ALIDs without blocking PLC scan cycles |
| **SEMI Protocol Stack** | SECS-I (serial) or custom PLC tags | HSMS (SEMI E37) + SECS-II (E5) + GEM (E30) | Validate S1F1/S1F2 Are You There, S1F13 Establish Comm, S6F11 Event Reports, S5F1 Alarms, and S7 recipe upload/download |
| **Commissioning Scope** | Existing tool firmware / PLC logic | EAP / MES host test script | Define hardware supply, protocol driver software, and on-site/remote commissioning scope separately |

## 2. Interface & Serial-to-Ethernet Hardware Reference (`5` published SKUs)

| SKU Code | Hardware Model | Interface / Role | Spec Page |
|---|---|---|---|
| `GWY-MODBUS` | USR-IOT USR-N510 | 1-port RS-232/485/422 serial device server with Modbus RTU/TCP gateway mode | [View](https://mstchip.com/store/secs-gem-interface-hardware/GWY-MODBUS) |
| `GWY-2P-ETH` | USR-IOT USR-N520 | 2-port RS-232/485/422 to Ethernet serial device server | [View](https://mstchip.com/store/secs-gem-interface-hardware/GWY-2P-ETH) |
| `GWY-232-ETH` | USR-IOT USR-DR301 | DIN-rail RS-232 to Ethernet serial device server | [View](https://mstchip.com/store/secs-gem-interface-hardware/GWY-232-ETH) |
| `GWY-485-ETH` | USR-IOT USR-DR302 | DIN-rail RS-485 to Ethernet serial device server | [View](https://mstchip.com/store/secs-gem-interface-hardware/GWY-485-ETH) |
| `GWY-USB-485` | Waveshare USB-to-RS485/422 | Isolated USB to RS-485/422 converter (15 kV ESD, 600 W TVS protection) | [View](https://mstchip.com/store/secs-gem-interface-hardware/GWY-USB-485) |

## 3. Pre-RFQ Technical Intake Checklist

Before requesting a SECS/GEM PLC gateway hardware or integration quote, prepare:

1. **Tool & PLC model** (e.g., Siemens S7-1200/1500, Mitsubishi FX/Q/iQ-R, Omron NJ/CJ, Keyence, or serial ASCII controller).
2. **Physical port & network topology** (RS-232/485 pinout, Ethernet VLAN isolation, DIN-rail vs. IPC mounting).
3. **Required GEM capabilities** (equipment constants, status variables, collection events, alarms, remote commands, recipe management).
4. **Target host standard** (HSMS TCP/IP port, Device ID, T3/T5/T6/T7/T8 timeouts, and fab EAP acceptance script).

Related links: [SECS/GEM PLC Gateways & Interface Hardware](https://mstchip.com/store/secs-gem-interface-hardware) · [SECS/GEM Equipment Integration Inquiry](https://mstchip.com/services/secs-gem-integration).

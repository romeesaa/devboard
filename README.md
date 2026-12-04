# devboard
a cute little devboard made with the hackclubs blueprint guide.

# everything i learnt
i was able to learn abt routing, and alot of other theory as mentioned in my journal

# The project in its glory
* <img width="584" height="731" alt="Screenshot 2026-12-04 215737" src="https://github.com/user-attachments/assets/d184975b-390c-4403-bab9-9001675c36ad" />


* <img width="292" height="607" alt="image" src="https://github.com/user-attachments/assets/8bcde09d-9c4f-452a-8eb1-1ccc2e4b8f58" />


# 3d view

<img width="435" height="612" alt="image" src="https://github.com/user-attachments/assets/05c2ede0-311e-433c-9264-a9ea27cc6859" />

# schematic

<img width="557" height="386" alt="Screenshot 2026-11-30 at 9 59 24 PM" src="https://github.com/user-attachments/assets/c59af1dd-733c-47c9-91c0-865a6f80834a" />


## Bill of Materials (BOM)

| Ref | Qty | Value / Part | Package / Footprint | Supplier (Pakistan) | Est. Cost (PKR) |
| :--- | :---: | :--- | :--- | :--- | :---: |
| **C1–C8, C10, C11, C17** | 11 | `0.1uF` (100nF) MLCC | `0402` (1005 Metric) | [Daraz.pk (0402 Capacitors)](https://www.daraz.pk/tag/smd-capacitor-0402/) / [Ewall.com.pk](https://ewall.com.pk/products/0402/187) | Rs. 50 *(pack)* |
| **C9, C12** | 2 | `1uF` MLCC | `0402` (1005 Metric) | [Daraz.pk (0402 Capacitors)](https://www.daraz.pk/tag/smd-capacitor-0402/) / [Robochacha.pk](https://www.robochacha.pk/product-category/components/smd/) | Rs. 50 *(pack)* |
| **C13, C14** | 2 | `10uF` (106) 50V MLCC | `0603` (1608 Metric) | [EVE-eVision (evselectro.com)](https://www.evselectro.com/10uf-106-50v-0603-mlcc-smd-multilayer-ceramic-capacitor-563) *(min qty 5 @ Rs. 13)* | Rs. 65 *(5 pcs)* |
| **C15, C16** | 2 | `33pF` MLCC | `0402` (1005 Metric) | [Daraz.pk (0402 Capacitors)](https://www.daraz.pk/tag/smd-capacitor-0402/) | Rs. 50 *(pack)* |
| **J1** | 1 | `USB-C Receptacle` (14P/16P) | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | [Digilog.pk](https://digilog.pk/products/connector-usb-3-1-type-c-connector-16-pin-female-socket) / [Daraz.pk](https://www.daraz.pk/tag/type-c-port-pin/) | Rs. 80 |
| **J2, J3** | 2 | `Conn_01x20` Male Header | `PinHeader_1x20_P2.54mm` *(cut 1x40)* | [Digilog.pk](https://digilog.pk/products/40-pin-male-header-in-pakistan) / [Electrobes.com](https://electrobes.com/product/2-54mm-40-x-1-male-row-single-headers/) | Rs. 30 *(1x40 strip)* |
| **J4** | 1 | `Conn_01x03` Male Header | `PinHeader_1x03_P2.54mm` *(cut 1x40)* | [Digilog.pk](https://digilog.pk/products/40-pin-male-header-in-pakistan) | Rs. 30 *(1x40 strip)* |
| **R1, R2** | 2 | `5.1K` Resistor | `0402` (1005 Metric) | [Ewall.com.pk (0402)](https://ewall.com.pk/products/0402/187) / [Robochacha.pk](https://www.robochacha.pk/product/0402-smd-resistor-1005-metric-chip-resistor-all-values/) | Rs. 30 *(pack)* |
| **R3, R4** | 2 | `27Ω` Resistor | `0402` (1005 Metric) | [Ewall.com.pk (0402)](https://ewall.com.pk/products/0402/187) / [Robochacha.pk](https://www.robochacha.pk/product/0402-smd-resistor-1005-metric-chip-resistor-all-values/) | Rs. 30 *(pack)* |
| **R5, R6** | 2 | `1K` Resistor | `0402` (1005 Metric) | [Ewall.com.pk (0402)](https://ewall.com.pk/products/0402/187) / [Robochacha.pk](https://www.robochacha.pk/product/0402-smd-resistor-1005-metric-chip-resistor-all-values/) | Rs. 30 *(pack)* |
| **R7** | 1 | `10K` Resistor | `0402` (1005 Metric) | [Ewall.com.pk (0402)](https://ewall.com.pk/products/0402/187) / [Robochacha.pk](https://www.robochacha.pk/product/0402-smd-resistor-1005-metric-chip-resistor-all-values/) | Rs. 30 *(pack)* |
| **SW1** | 1 | `SW_Push` Tactile Button | `SMD Push Button` *(Alps SKRK / 3x6mm)* | [EVE-eVision (evselectro.com)](https://www.evselectro.com/tact-switch-push-button-2pin-3x6x4.3mm-spst-n0-smd-114) / [Daraz.pk](https://www.daraz.pk/tag/smd-tactile-push-button/) | Rs. 15 |
| **U1** | 1 | `RP2040` Microcontroller | `QFN-56_7x7mm_P0.4mm` | [Daraz.pk (RP2040)](https://www.daraz.pk/tag/pi-pico-rp2040/) *(or LCSC / AliExpress)* | Rs. 450 |
| **U2** | 1 | `W25Q128JVS` (16MB Flash) | `SOIC-8_5.3x5.3mm_P1.27mm` | [MegaEshop.pk](https://megaeshop.pk/p/winbond-w25q128-flash-memory-chip-128mbit-16mb/) / [Daraz.pk](https://www.daraz.pk/tag/w25q128/) | Rs. 250 |
| **U3** | 1 | `MCP1700x-330xxTT` *(or `XC6206P332MR`)* | `SOT-23` (3-Pin 3.3V LDO) | [MegaEshop.pk (XC6206 3.3V)](https://megaeshop.pk/p/xc6206p332mr-662k-3-3v-0-5a-sot23-3-smd/) / [Daraz.pk (MCP1700)](https://www.daraz.pk/tag/mcp1700/) | Rs. 15 |
| **Y1** | 1 | `12 MHz` Crystal | `SMD_3225-4Pin_3.2x2.5mm` | [ElectronicStore.pk](https://electronicstore.pk/product-category/crystal-oscillator/) / [Orwintech.com](https://orwintech.com/ProductDetail/CX3225CA12000P0HSTC1-TO4) | Rs. 60 |

### Estimated Total Cost
* **Components Subtotal:** `~Rs. 1,265 PKR` *(including spare passives from minimum pack quantities)*
* **Estimated Local Delivery Charges (2–3 vendors @ ~Rs. 200–250 each):** `~Rs. 600 – 750 PKR`
* **Grand Total:** **`~Rs. 1,865 – 2,015 PKR`** *(excluding custom PCB fabrication)sessions:


check out my lapse here !
https://lapse.hackclub.com/user/@mesa (uh sorry reviewer, u will need to find them but they are there trust)
p.s i struggled alot with the routing and stuff, like i re-routed 5 times smth and it took me around hmmm alot of time

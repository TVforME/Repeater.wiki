## Repeater Server Hardware

The VK3RGL DATV repeater relies on robust server-grade hardware, utilising AMD's architecture over Intel® Xeon® primarily due to the significant number of PCIe lanes AMD architecture provides. With up to 128 PCIe lanes available, this architecture allows for an expanded array of PCIe slots on the motherboard—essential for accommodating numerous hardware components. Notably, these lanes are shared with other onboard features such as M.2 slots, USB 3.2 controllers, 2 x miniSASHD, and network controllers, yet the capacity remains impressive. ❤

### 👀 Trends in Consumer Motherboards
Since 2022, there has been a noticeable shift in consumer-grade motherboards where PCIe slots have been reduced in favour of additional M.2 slots. This trend doesn't align with the needs of our repeater, which depends heavily on PCIe throughput, hence our preference for motherboards with more PCIe options with added cost.

### Hardware Details

#### AsRock Rome8-2T Motherboard
- **PCIe Lanes:** 128 lines, ensuring ample throughput for multiple devices.
- **Remote Management:** Onboard BMC for complete remote operation, including OS management.
- **Memory:** Supports Registered DDR4 DIMM RAM.
- **Network:** Dual 10Gb Ethernet interfaces.
- **Display:** Basic 512MB VGA, minimising unnecessary features like WiFi and sound hardware on the motherboard. Think Server grade NOT consumer grade here.

[More about the AsRock Rome8-2T](https://www.asrockrack.com/general/productdetail.asp?Model=ROMED8-2T#Specifications), including a detailed review of its capabilities and performance [here](https://www.servethehome.com/asrock-rack-romed8-2t-review-an-atx-amd-epyc-platform/).

#### CPU
- **Model:** [AMD EPYC 7F52](https://www.amd.com/en/products/cpu/amd-epyc-7f52) - Balancing speed and cores, it offers 3.9 GHz turbo with 16 cores/32 threads, available in the second-hand market for approximately AUD $500-$550.

#### RAM
- **Configuration:** [2 x 32GB 32000 RDIMM](https://www.skycomp.com.au/micron-32gb-ddr4-3200-rdimm-1rx4-cl22-ecc-registered-server-memory-3yr-wty-926439.html) at AUD $160 each, totalling $320.

#### GPU
- **Model:** NVIDIA Tesla P4 GPUs **X2**
Hardware-Accelerated Video Engine 1x Decode Engine, 2x Encode Engines utilising a total of 32 PCIe lanes to handle H.264 video decode and encode processing tasks. [NVIDIA Tesla P4](https://images.nvidia.com/content/pdf/tesla/184457-Tesla-P4-Datasheet-NV-Final-Letter-Web.pdf) As of 2024, once can bag a Tesla P4 for AUD $175.00 through eBay.

#### Additional PCIe Hardware
- **TBS 6522 Quad Receiver:** Uses 4 PCIe lanes.
- **Blackmagic Design Decklink Duo 2:** Utilises 8 PCIe lanes.
- **[DekTec DTA-2116 All-Standard 0-3GHz Modulator](https://www.dektec.com/products/PCIe/DTA-2116/):** Requires 4 PCIe lanes.

This configuration underlines the repeater's heavy reliance on advanced server hardware to manage and amount of GStreamer pipelines and high-quality digital video buffers and streams efficiently.


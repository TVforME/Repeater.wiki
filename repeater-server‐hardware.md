## Repeater Server Hardware

The VK3RGL DATV repeater uses some impressive hardware to get the job done.
Despite 2019 hardware, AMD is the choice primarily for AMD's amount of PCIe lines and slots available on the motherboard. Have you noticed, later consumer motherboards are limited with available PCIe slots, opting to provide users with additional M.2 slots?  Since the repeater is reliant on PCIe throughput, the AsRock Rome8-2t was selected.

-  x128 PCIe lines.
- Onboard BMC (allowing complete remote operation of the board and running OS)
- Use Registered DDR4 DIMM RAM.
- 2 x 10Gb Ethernet interfaces
- Basic Display 512M VGA
- Minus gimics, Wifi and sound etc

## PCIe (hardware)

2 x NVIDIA Tesla P4's  each having x16 lines (x32 lanes)
1 x TSB 6522 (x4 lanes)
1 x Decklink Duo2 (x8 lanes)
1 x [DekTec DTA-2116 All-Standard 0-3GHz Modulator](https://www.dektec.com/products/PCIe/DTA-2116/) (x4 Lanes)


## Motherboard
[AsRock Rome8-2T](https://www.asrockrack.com/general/productdetail.asp?Model=ROMED8-2T#Specifications)
 The AsRock motherboard is elite in performance. Despite its AUD $1300 AUD, the Rome8 has good reviews with remote management and visualisation of performance through the BMC without needing to connect to the OS.  Here's a Link to the BMC review.  [AsRock Rome8-2t Review] (https://www.servethehome.com/asrock-rack-romed8-2t-review-an-atx-amd-epyc-platform/#:~:text=Overall%2C%20the%20ASRock%20Rack%20ROMED8,of%20chassis%20engineering%20behind%20it.)

## CPU
[AMD EPYC 7F52](https://www.amd.com/en/products/cpu/amd-epyc-7f52)
Compromise on Speed and cores 3.9Ghz turbo,16 cores/32 threads
These are available in the S/H market for AUD $500-$550

## RAM  (Registered)
[2 x 32Gb 32000 RDIMM](https://www.skycomp.com.au/micron-32gb-ddr4-3200-rdimm-1rx4-cl22-ecc-registered-server-memory-3yr-wty-926439.html)
2 x AUD $160ea Totalling $320.00

## GPU
2 x NVIDIA Tesla P4's 

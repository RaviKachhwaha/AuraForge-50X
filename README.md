<h1 align="center">
  <br>
  <img src="https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/3d_top_render.png" alt="docs/images/3d_top_render.png">

  <br>
  AuraForge-50X
  <br>
</h1>
<h3 align="center">
A fully open-sourced complete wireless sound computer. 
</h3>

| Front Render | Back Render | 
| --- | --- |
| ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/3d_top_render.png) | ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/3d_bottom_render.png) | 

## Schematics  

Here are the schematic design,

![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/schematic_preview.png)

## Features
- **ESP32-WROOM-32E MCU** - Dual-core Xtensa LX6, adjustable from 80 MHz to 240 MHz.
- **A 50Hz Wi-Fi CSI radar and real time DSP**.
- **TPA3116D2 Class-D amp**.
- **3A fast charging with BMS and Li-ion/LiPo both Battery support**.
- Power and battery indicator LED.
- Cyberpunk Web HUD.
- **USB C** - for programming.
- A 12-21V DC jack for power.

## PCB Design 
| ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/pcb_layout_2d.png) |
|--- |  


 ### The PCB is 4 layers with dimensions 100x80mm, made to be easily useable for anyone.  

 ### All the PCB files are [here](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/hardware) 

| Front Layer | Inner Layer 1 |
| --- | --- |
| ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/pcb_layout_top_layer.png) | ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/pcb_layout_2nd_layer.png) |
| Inner Layer 2 | Bottom layer |
| ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/pcb_layout_3nd_layer.png) | ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/pcb_layout_bottom_layer.png) |

## Pinout  

This is a general pinout 

| ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/Pin_Outs.png) | 
| --- | 

## 3D image of board case 

This is a 3D view screenshot of case for board.

| ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/Board_3D_Case.png) | 
| --- | 

3D files are [here](https://cad.onshape.com/documents/1353a88c09e2f3f04dcebd95/w/42708214a35901e25b6ffea0/e/29e8912c1085b25bc9971c18?renderMode=0&uiState=6b0ae6b323af340b3775f6cb) on Onshape.

## 3D image of speakers case 

This is a 3D view screenshot of case for speakers.

| ![](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/docs/images/image.png) | 
| --- | 

Note :- I not use 3D printing for case of speakers and not added to BOM list due to the cost is very high but if any one want to get this 3D they will get files in 3D files folder.

(Credits to the KiCad EDA for KICAD 10, Espressif Systems for the MCU, RuView for CSI processing and Hack Club for fund to make this possible.) 

(Thanks to Madhav, tty7 to review my Design and tell me some mistakes like the antenna is pleased on board without open air due to that the range of it is low after the review from them I places the antenna in open air to get full range of Bluetooth and correct Wi-Fi CSI) 

## Why was it made?  

While using the normal Bluetooth amp for my many projects and in daily need, I realised it doesn't have Wi-Fi and high power support and I couldn't use it, unfortunately I had to think to buy a different high power amp then I see that those have high power but not Wi-Fi support and use very low price components which give low quality, but now I designed one with the simplicity of ESP32-WROOM-32E with being able to use Wi-Fi and Bluetooth both and also Programing support in a same board with high quality audio support for amp IC and have too many features.

## How you can get one for yourself? 

That is pretty easy, you have all the files you will need in the production folder, order the development  
board from any PCB fab ( I chose PCB Power cause its cheap in India and has good quality and also made in India ) and BINGO! You will have it to use for any purpose you want!  

## How do you use it?  
You can use it as any normal amp board but first want to flash the firmware which is given in firmware folder, for flashing you need to first enter the boootloader mode by holding the BOOT buttom and one time press and release the RESET button while connecting to your device, flash it with firmware and after all flashing done press the RESET button one time and you are good to go!
I have attached a simple firmware to start with prebuild firmware available in the firmware folder.  

## BOM  
|Name|Purpose          |Quantity|Total Cost (USD)|Link               |Distributor|
|----|-----------------|--------|----------------|-------------------|-----------|
|PCBA|Board and Assembly|2       |62.12           |[Lion Circuits](lioncircuits.com)|Lion Circuits     |
|Electronic Components|BOM Component Sourcing|2       |117.00           |[Lion Circuits](lioncircuits.com)|Lion Circuits     |
|2 Components|2 BOM Component Sourcing which is not got from Lion Circuits|2       |2.59           |[Sharvi Electronics](sharvielectronics.com)|Sharvi Electronics     |
|Battery|18650 3.7V 3000mAh Li-ion Battery with Connector for testing|1       |5.00          |[18650 Battery](https://www.amazon.in/gp/product/B0HBPWY1CS/ref=ox_sc_act_title_3?smid=AJWV8HAM5L3YL&psc=1)|Amazon India     |
|Speaker|5 Inch 4 Ohm 25W Full-Range Woofer Speaker (Stereo Pair) for testing|1       |5.48           |[5 Inch Speaker](https://www.amazon.in/gp/product/B0D8CVNZVK/ref=ox_sc_act_title_2?smid=A3C7Z4RVM9A3G1&psc=1)| Amazon India     |
|Data & Power Cable|100W USB-C to USB-C Silicone Cable (3ft / 1.0m) for uploading firmware|1       |5.00           |[USB-C Cable](https://www.amazon.in/gp/product/B0F316KC1Q/ref=ox_sc_act_title_4?smid=AJ6SIZC8YQDZX&psc=1)| Amazon India     |
|Speaker connection Cable|20 Meter speaker wiring Cable (64ft / 20.0m) for connecting the speakers and testing|1       |3.10           |[20 Meter Wire](https://www.amazon.in/gp/product/B0CHBFB5H2/ref=ox_sc_act_title_1?smid=A2LH9DQUAZIHP2&psc=1)| Amazon India     |
|Aux Cable|5 Meter Aux Cable for testing the 3.5 mm Aux jack and wired audio input system|1       |2.70           |[5 Meter Aux Cable](https://www.amazon.in/gp/product/B08XBFV4VR/ref=ox_sc_act_title_2?smid=A2LH9DQUAZIHP2&psc=1)| Amazon India     |
|Power Supply|20 Volt Power supply to run the board on its high power to test all things is working on its full power|1       |5.55           |[20V Power Supply](https://www.amazon.in/gp/product/B0D22W62W9/ref=ox_sc_act_title_1?smid=A2QFGJBWFSGOIU&psc=1)| Amazon India     |
|Cable to give power to power supply|1.5 Meter Power Cable to give power to power supply adapter due to it not have cable with it|1       |1.60           |[Main Power cable](https://www.amazon.in/gp/product/B0F9VD5NC5/ref=ox_sc_act_title_1?smid=AJ6SIZC8YQDZX&psc=1)| Amazon India     |
|3D Printing|3D printing of cases of board only|2       |17.00           |[3D Printing Service](https://3ding.in)|3Ding    |
|MDF Board |MDF board to make speakers cases|1       |2.65           |[MDF Board](https://www.amazon.in/gp/product/B09PLC82L1/ref=ox_sc_act_image_3?smid=A1URIIGAKCXMM9&psc=1)| Amazon India    |
|Fevicol|Fevicol to joint the MDF boards and make cases|1       |1.10           |[Fevicol](https://www.amazon.in/gp/product/B0FR92PQHL/ref=ox_sc_act_image_1?smid=AJ6SIZC8YQDZX&psc=1)| Amazon India    |
|Soldering Iron |Temperature controlled soldering iron to solder the 2 IC's come from Sharvi Electronics on both boards with Flux paste and extra soldering bits tips to get SMD level small tip and tweezers to hold the IC over its place without burning fingers and some other small needed items|1       |5.10           |[Soldering Iron](https://www.amazon.in/gp/product/B09Q1DNJMH/ref=ox_sc_act_image_2?smid=A1ABQHFG9A1NPH&psc=1)| Amazon India    |
|Paint |Paint is needed to paint the MDF board cases and making its life long and best quality|1       |2.25           |[Paint](https://www.amazon.in/gp/product/B08G54WH1J/ref=ox_sc_act_image_1?smid=AJ6SIZC8YQDZX&psc=1)| Amazon India    |
|Breathable Knitted Air Mesh Polyester Fabric |Net to place over the speaker case front to cover the speaker and making the case best and complete| 1       |3.10           |[Speaker Front Net](https://www.amazon.in/gp/product/B0GX12PGCJ/ref=ox_sc_act_image_2?smid=A3B565BTI4IG0&psc=1)| Amazon India    |
|24V DC RS795 Large Torque High Power Universal Motor |This is needed to cut the MDF board in required size and for hole's in MDF speaker case| 1       |3.75           |[RS795](https://www.amazon.in/gp/product/B0DVSYSMTV/ref=ox_sc_act_image_7?smid=A3C7Z4RVM9A3G1&psc=1)| Amazon India    |
|Drill Chuck For 775 Motor |This is needed to connect the cutter blades and drill bits to the RS795 motor| 1       |4.25           |[Drill Chuck](https://www.amazon.in/gp/product/B09FSN8MWR/ref=ox_sc_act_image_8?smid=AGBMZOA8TJT82&psc=1)| Amazon India    |
|HSS Circular Saw Blade/Cutting Discs Set |This is to connect in Motor and cut the MDF board in needed shape's| 1       |2.25           |[Cutting Discs](https://www.amazon.in/gp/product/B07BT39DQT/ref=ox_sc_act_image_6?smid=A14ZM8X9CLFWBZ&psc=1)| Amazon India    |
|0.3-1.6mm Shank Twist Drill Bit Set |This Drill bits is to make holes for speaker screws to fit speaker in case's| 1       |2.50           |[Drill Bit's](https://www.amazon.in/gp/product/B09CGPJSRG/ref=ox_sc_act_image_5?smid=A22JYHMKEZ67RF&psc=1)| Amazon India    |
|Adjustable Wood Hole saw Circle drill bit |This is a adjustable wood cutter (30-200mm) to cut 5 inch speaker circle hole in MDF board for speakers case's| 1       |3.65           |[Circle drill bit](https://www.amazon.in/gp/product/B0GV7VG341/ref=ox_sc_act_image_4?smid=AVW5MVBH0F2Y1&psc=1)| Amazon India    |
|5-piece CYL-1 Masonry Drill Bit Set |These are big size drill bit's to make big holes for wires and etc. in MDF speaker case's| 1       |2.75           |[Big Drill Bit's](https://www.amazon.in/gp/product/B00863NRHQ/ref=ox_sc_act_image_3?smid=AJ6SIZC8YQDZX&psc=1)| Amazon India    |
|Safety Gloves |These are for heavy duty cutting and drilling time safety and also safety from spray paint during MDF speaker cases painting and coating| 1       |3.85           |[Safety Gloves](https://www.amazon.in/gp/product/B0CHFP47WB/ref=ox_sc_act_image_2?smid=AB4PAYFSMOP1X&psc=1)| Amazon India    |
|Safety Mask with Respirator |This is for safety of eyes during spray paint and cutting and drilling and also safety of respiratory system from spray paint gas's and small particles of MDF during cutting and drilling| 1       |5.75           |[Safety Mask](https://www.amazon.in/gp/product/B0GCSJ1299/ref=ox_sc_act_image_1?smid=A2X8WL6YI17S5T&psc=1)| Amazon India    |
|2 components |Some hours ago I got Mail form Lion Circuits and in it they tell me 2 components MPN and footprint is mismatched and then I tell them to assemble all other components and send to me and I will buy and assemble them So I need this to buy those both components (3.5MM Jack and DMN2016UTS-13 IC)| 2       |3.00           |[DMN2016UTS-13 IC](https://robu.in/product/dmn2016uts-13-diodes-incorporated-20v-8-58a-11m%25cf%25894-5v9-4a-880mw-400mv-2-n-channel-tssop-8-mosfets-rohs/) [3.5MM Jack](https://www.amazon.in/gp/product/B0DVC35422/ref=ox_sc_act_image_1?smid=A2YFKM42Q0HTNB&psc=1)| Robu.in, Amazon India    |
| | | Total | 273.80 |

LCSC & DigiKey BOM for the components on board is [here](https://github.com/RaviKachhwaha/AuraForge-50X/blob/main/components_bom.csv)

!!Thanks to ALL!!

# Official CinePI V2 Build Log. 
![cinepi_guide_0001](https://user-images.githubusercontent.com/25234407/233950799-9827b794-1eb3-401a-b9ce-c9fa065dc022.jpg)

# UPDATE: 11/28/2023 | To better reflect the written contents of this page, I have decided to change this document from a Build "Guide" into a Build "Log", this is to address the number of missing aspects ( schematics for example ) that would better qualify this as a true Build "Guide." I advise future readers of this to consider this document as an in depth exploration of the build I made for myself and to use it as inspiration for their own build, but NOT to copy step-by-step and reproduce exactly as seen. I am currently focused on the software side of CinePI and do not have time to address the needs of this document to turn it into a Build "Guide". 
 
## Introduction:
CinePI V2 was designed with a blend of custom parts and off the shelf / readily available components; some of which will require further modification for the purposes of integration into the final build. Those with a knack for DIY will enjoy the possibilities of this design; and it is highly encouraged that this design be used as the basis / starting point for your own camera design that meets your own unique needs. 

In the interest of time, many of the final design decisions were made based on the parts / tools I had available or could source quickly. For this reason, I will emphasize this disclaimer: **I do not recommend you replicate this camera design EXACTLY**. **Proceed at your own risk when modifying parts, I am not responsible for any damages to your components. 

Future designs will expore the use of more highly refined processes, such as consolodating many of the external components onto a single custom designed PCB in the familliar Raspberry Pi HAT form factor. 

## Tools Required:
The assembly of the CinePI V2 will require the use of fairly common tools such as: screwdriver, side cutters, wire strippers, etc... Proficiency / access to a soldering iron will be required to perform hardware modifications to some of the off the shelf components ( soldering wires will be as complicated as it gets. ) Depending on the parts you decide to use in your build, you may be able to completely avoid soldering all together. 

#### 3D printing
The body is designed to be 3D printed, you can choose any material of your liking; some recommendations would be PLA/ABS/ASA/PETG( I printed using Prusa Galaxy Black PLA on an Ender5 Plus. ) A 3D printer is not required, as an alternative you can research for local 3D printing services or choose out of the many online services available. 

## Parts List:
Below is list of the parts and some links to where they can be found. Feel free to use alternatives where applicable: if you cannot find a PCF8523 RTC, feel free to use one of many other i2c based RTC's such as DS1307 for example. 

The Raspberry Pi 4B, HQ Camera are the only hard requirements.

The Hyperpixel 4.0" Square is considered a "firm" requirement, if you chose another display as an alternative; you will most likely need to modify the camera body design to accomodate for it. 

| Item                                   | Quantity | Link                                                                                       | Price   |
|----------------------------------------|----------|--------------------------------------------------------------------------------------------|---------|
| Raspbery Pi 2/4/8GB                    | 1        | https://www.digikey.com/en/products/detail/raspberry-pi/RASPBERRY-PI-4-MODEL-B-8G/12159401 | $35-$75 |
| Raspberry Pi HQ Camera                 | 1        | https://www.digikey.com/en/products/detail/raspberry-pi/SC0818/12339164                    | $50.00  |
| Pimoroni Hyperpixel Square 4.0"        | 1        | https://www.digikey.com/en/products/detail/pimoroni-ltd/PIM470/10329005                    | $76.50  |
|  Zero2GoOmini R2                       | 1        | https://www.digikey.com/en/products/detail/pimoroni-ltd/zero2go-omini-r2/15851372          | $22.00  |
|                                        |          |                                                                                            |         |
| PCF8574                                | 1        | https://amz.run/6bhj                                                                       | $1.57   |
| PCF8523                                | 1        | https://www.digikey.ca/en/products/detail/adafruit-industries-llc/3295/6238007             | $6.95   |
| CR1220                                 | 1        | https://amz.run/6bhs                                                                       | N/A     |
|                                        |          |                                                                                            |         |
| Dupont Wires                           |          | https://www.aliexpress.com/item/1005002000655439.html                                      |         |
| 40-pin FFC Cable                       | 1        | https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4933/14291405            |         |
| 40-pin GPIO FFC Extender Angled Male   | 1        | https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4904/14205155            |         |
| 40-pin GPIO FFC Extender Angled Female | 1        | https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4905/14205159            |         |
| SparkFun QWIC Breakout                 | 2        | https://www.digikey.ca/en/products/detail/sparkfun-electronics/DEV-14495/7942483           |         |
| QWIC Cables                            |          | https://www.digikey.ca/en/products/detail/sparkfun-electronics/PRT-17260/13629028          |         |
|                                        |          |                                                                                            |         |
| Notcua NF-A4x10 5V 3-pin               | 1        | https://amz.run/6bht                                                                       |         |
| 12mm Blue LED Button                   | 1        | https://www.aliexpress.com/item/33014419878.html                                           |         |
| 12mm Red LED Button                    | 1        | https://www.aliexpress.com/item/33014419878.html                                           |         |
| 7-pin LEMO Female                      | 1        | https://www.aliexpress.com/item/1005004949203075.html                                      |         |
|                                        |          |                                                                                            |         |
| NCR18650B                              | 4        | https://www.18650batterystore.com/en-ca/products/panasonic-ncr18650b                       |         |
| Micro JST connector/cable              |          | https://www.aliexpress.com/item/32704408939.html                                           |         |
| PVC Shrink                             |          |                                                                                            |         |
| 4S BMS                                 | 1        | https://www.aliexpress.com/item/1005005389852465.html                                      |         |
|                                        |          |                                                                                            |         |
|                                        |          |                                                                                            |         |
|                                        |          |                                                                                            |         |





## Pre-Assembly:

Many of the parts used in the CinePI V2 build require further modifications / additional steps to prepare them for final assembly. 

#### Raspberry Pi HQ Camera
![cinepi_guide_0025](https://user-images.githubusercontent.com/25234407/233951953-5cdcfe8c-60a3-4d99-b058-0adc77427c88.jpg)

1. Assemble

#### Raspberry Pi 4B 
![cinepi_guide_0006](https://user-images.githubusercontent.com/25234407/233950892-5fbcda23-84c4-4fe6-9063-5d9295f1b7df.jpg)
![cinepi_guide_0008](https://user-images.githubusercontent.com/25234407/233950896-f46e03f6-d9d2-4dd5-a0f9-d96f7fd4a0ef.jpg)

1. Secure 2x 20mm M2.5 Standoffs into the holes closest to the 40 GPIO pins using an M2.5 nut and 6mm M2.5 Standoff/Spacer. 
2. Secure 2x 15mm M2.5 Standoffs into the holes closest to the 40 GPIO pins using an M2.5 nut and 6mm M2.5 Standoff/Spacer. 
3. Insert MicroSD Card with 64-bit PiOS Lite flashed. 


#### Hyperpixel Square 4.0"
![cinepi_guide_0002](https://user-images.githubusercontent.com/25234407/233951057-629c4220-a147-43fb-af7f-1ea196b94d14.jpg)
![cinepi_guide_0004](https://user-images.githubusercontent.com/25234407/233951060-bca1cfbc-80f9-43a9-9a1a-ebb9ac43f161.jpg)
![cinepi_guide_0005](https://user-images.githubusercontent.com/25234407/233951062-62f4959a-126d-4e3b-a90a-aae6d15862e8.jpg)

1. Solder 4 wires to the external i2c port on the side of the display and connect to a QWIC breakout board for easy connection to other i2c peripherals / devices. 
2. Attach to the hyperpixel bracket using M2 Screws. 

#### Zero2GoOmini
![cinepi_guide_0010](https://user-images.githubusercontent.com/25234407/233951274-767689b7-108d-4fb9-ae25-58caa027b0e9.jpg)

1. Solder 2-pin Lipo cable to the VOUT/GND connections on the side. 
2. Solder 2-pin MicroJST cable to the 5V/GND pins found on the GPIO connector on the top of the board. 
3. Solder 2-pin MicroJST cable to INPUT B +/- pads on the bottom of the board. 
4. Solder 2 out of the 4 pins from a QWIC cable to the SDA/SCL pins of the board. 
5. Reinforce / insulate connections with kapton tape. 

#### 40-pin Angled Female GPIO Extender
![cinepi_guide_0015](https://user-images.githubusercontent.com/25234407/233951345-d2f63fc5-d8f0-4084-abe3-2e04c731bc8b.jpg)
![cinepi_guide_0016](https://user-images.githubusercontent.com/25234407/233951347-f254248d-a910-46cb-8a86-2d5d86d3e5cf.jpg)

1. Solder 2 ends of a 2-pin Lipo connector to the 5V / GND pads, use glue/resin to insulate/secure the connection. 

#### 40mm Fan
![cinepi_guide_0023](https://user-images.githubusercontent.com/25234407/233951439-48c1bdcc-28d8-4cf1-b1ea-f63d10b9da20.jpg)

1. Cut and replace the 4-pin PWM header and replace with smaller 2-pin MicroJST connector. 

#### Battery
![cinepi_guide_0009](https://user-images.githubusercontent.com/25234407/233951470-d892d77a-d4f4-43e7-b45a-eb8f69f9ff27.jpg)

1. Tab weld the 4x 18650 Batteries into a 4-series connection, solder wires at positive and negative ends ( including inbetween for balance monitoring. ) and connect to the BMS. Use PVC shrink wrap, kapton tape and fish paper for insulation.  

#### Body ( body_003.stl )
![cinepi_guide_0022](https://user-images.githubusercontent.com/25234407/233951526-655265fc-edc1-44c4-80f9-0efa6cf17221.jpg)
![cinepi_guide_0021](https://user-images.githubusercontent.com/25234407/233952049-2e118b52-b04d-43e4-8acf-a6febc864cdd.jpg)
![cinepi_guide_0026](https://user-images.githubusercontent.com/25234407/233952124-70864b78-3102-45f5-82a8-573892c3fbc1.jpg)
![cinepi_guide_0027](https://user-images.githubusercontent.com/25234407/233952146-823bc4a5-9d4b-469a-8047-d5c360a3a08e.jpg)

1. Place 10x M2.5 heatset inserts along both sides of interior wall that will support the display. 
2. Place 2x 1/4-20" heatset inserts along the bottom of the body. 
3. Secure the 40mm fan to body using 4x 16mm M3 Screws and Nuts. 
4. Secure the 7-pin LEMO connector to the body with the nut. 

#### Top Plate ( top_plate_001.stl )
![cinepi_guide_0013](https://user-images.githubusercontent.com/25234407/233951579-b722f292-8dab-498d-84e9-b58d55321533.jpg)
![cinepi_guide_0014](https://user-images.githubusercontent.com/25234407/233951585-4a35db52-f4ba-48d9-b896-4a0ce44a50ea.jpg)
![cinepi_guide_0012](https://user-images.githubusercontent.com/25234407/233951589-6b121f2a-6280-40a1-90d1-ad5cc67141ab.jpg)

1. Place 6x M3 heatset inserts along the inner wall. 
2. Place 3x 1/4-20" heatset inserts along the top of the plate. 
3. Solder wires/connectors to power and record button. 
4. Route the 2 buttons through the holes in the top plate and secure with the nut. 

#### Battery Retention Plate ( battery_retention_plate_002.stl )
![cinepi_guide_0011](https://user-images.githubusercontent.com/25234407/233951621-6481a886-6ad7-4b3e-81b3-302dcde18c07.jpg)

1. Secure the PCF8523 to the plate using M2 Screws / Nuts. 
2. Secure the PCF8574 to the plate by pressure fitting into the gap on the side. 

## Assembly:
![cinepi_guide_0029](https://user-images.githubusercontent.com/25234407/233952620-f24eaf1e-9b02-4c26-8b75-4456ba4c080a.jpg)
![cinepi_guide_0028](https://user-images.githubusercontent.com/25234407/233952630-7c81e97e-32e2-4cac-9f38-dce74ab3594f.jpg)
1. Place the Raspberry Pi into the body, secure using 4x M2.5 Screws. Connect the CSI-2 15-pin FFC to the Raspberry Pi ( be careful not to make extreme bends in the FFC; for maximum space route the CSI-2 camera FFC beneath the Raspberry Pi. )

![cinepi_guide_0032](https://user-images.githubusercontent.com/25234407/233952713-a7199d4d-cee4-42b1-b24e-b1357271fa18.jpg)
![cinepi_guide_0030](https://user-images.githubusercontent.com/25234407/233952716-f75eb877-2644-43a8-a606-e2ab14182574.jpg)
![cinepi_guide_0031](https://user-images.githubusercontent.com/25234407/233952718-87b7e7e7-c344-4763-be4e-849ae9566295.jpg)
2. Attach the 40-pin GPIO Extender to the Raspberry Pi, route the 40-pin FFC through the ribbon retention bracket. Secure to the standoffs using 2x M2.5 Screws.

![cinepi_guide_0036](https://user-images.githubusercontent.com/25234407/233952912-964109c7-55b1-4dc9-abbc-887337fab556.jpg)
![cinepi_guide_0033](https://user-images.githubusercontent.com/25234407/233952919-835a9401-4a59-4b6d-a641-bc5e9942875e.jpg)
![cinepi_guide_0034](https://user-images.githubusercontent.com/25234407/233952921-fad9f7eb-b829-460c-b5bd-91a4d255bcce.jpg)
![cinepi_guide_0035](https://user-images.githubusercontent.com/25234407/233952923-f31623b5-9823-4e06-8993-50bef39fe0e1.jpg)
3. Connect the 2-pin Lipo connector between the Zero2GoOmini and the 40-pin FFC, the 2 pin MicroJST to the 40mm fan and the 2-pin MicroJST to the 7-pin LEMO port. Secure the Zero2GoOmini to the standoffs. 

![cinepi_guide_0039](https://user-images.githubusercontent.com/25234407/233953013-7f3835f2-6dc8-439d-9380-e3b945942f11.jpg)
![cinepi_guide_0038](https://user-images.githubusercontent.com/25234407/233953019-ede505e6-b792-421b-9cba-7e049ae9a379.jpg)
4. Place the battery into the rescessed portion of the body, making sure to leave enough room for the BMS / wires. Secure the battery retention plate above the battery using 4x 8mm M3 Screws, placing a thin piece of foam insulation between the battery and the battery retention plate ( this will give extra mounting pressure and hold the battery in securely. )

![cinepi_guide_0042](https://user-images.githubusercontent.com/25234407/233953066-129178e2-4e69-4d4f-80c3-412c84f9d490.jpg)
![cinepi_guide_0040](https://user-images.githubusercontent.com/25234407/233953075-c9b6ae6c-89bc-4606-8b3e-c64cec7573a0.jpg)
![cinepi_guide_0041](https://user-images.githubusercontent.com/25234407/233953076-8ce9dbb4-1fb1-4bb0-92d4-704f3e56f22e.jpg)
5. Connect the 40-pin FFC to the 40-pin Angled Male GPIO Extender. Connect the small QWIC connectors to the QWIC breakout board attached to the Hyperpixel ( this will become difficult  in the later steps as space to work with your fingers becomes limited. )

![cinepi_guide_0044](https://user-images.githubusercontent.com/25234407/233953181-24928de6-5e2a-4282-801c-1075a29900fa.jpg)
![cinepi_guide_0043](https://user-images.githubusercontent.com/25234407/233953182-55b0ef10-8654-44ff-8027-e3379452db22.jpg)
6. Connect the power button to the Zero2GoOmini using the USB-C connection and connect the record button using the 4 dupont cables to the PCF8574. 

![cinepi_guide_0046](https://user-images.githubusercontent.com/25234407/233953220-d3e79cd3-71e9-49a9-bd90-a2746bed16f5.jpg)
![cinepi_guide_0045](https://user-images.githubusercontent.com/25234407/233953223-eed690ed-7633-4fc9-bf72-5b83e6ffff43.jpg)
7. Secure the display bracket to the body using 4x 8mm M2.5 Screws.

![cinepi_guide_0048](https://user-images.githubusercontent.com/25234407/233953256-e30ded3d-2337-4d01-8ede-15af543c802d.jpg)
![cinepi_guide_0047](https://user-images.githubusercontent.com/25234407/233953263-b3619157-a53d-4d3c-986b-4b9b66c9c22e.jpg)
8. Insert the top plate and secure using 6x 8mm M3 Screws. 

![cinepi_guide_0049](https://user-images.githubusercontent.com/25234407/233953279-8a91486b-bf4d-4d28-9f4e-dcdda5084ab8.jpg)
9. Secure the display bezel to the body using 6x 8mm M2.5 Screws.

![cinepi_guide_0050](https://user-images.githubusercontent.com/25234407/233953296-aa648741-4a16-4c31-a7b0-5076d4ce4fdb.jpg)
10. The camera is now assembled! 


## Support:
Feel free to open an issue for any help/questions or join and get help through official CinePI discord: https://discord.gg/Wz9sQU3skC
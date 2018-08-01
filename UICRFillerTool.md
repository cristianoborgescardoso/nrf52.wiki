## Introduction

The [UICRFillerTool](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/release/UICRFillerTool.jar) is a tool, implemented in Java, to fill, or set, information about the devices, usually sensors and relays, connected to an NRF52 SDK or NRF52832 board. 

The information configurated by UICRFillerTool will be parsed and stored on the UICR registers (User information configuration registers), these registers corresponds to a memory area, or a memory range, separated from the memory range used by an application running on the NRF52 boards. So you can flash a new application on the NRF52 board and it will not change the information stored in the UICR and vice-versa.

More information about UICR can be found on [[Write and read data at UICR]].

## Development Environment

This tool was developed using the NetBeans 8.2 and JDK 8 on Windows OS, to keep the compatibility the same installation file used during the development is stored in google drive and can be downloaded using the following link: [jdk-8u111-nb-8_2-windows-x64](https://drive.google.com/open?id=11sJU0HvNBOC6TOL7yo-psUUZ_wN5LVrm)

The reason to use the Windows OS is that there are too many tools used to program, configure and profiling the NRF52 boards are avaliable to Windows OS, acctually, by my experience in Widows is fast to start the development on that boards. I tryed many times using Ubunt, but some problems that I faced make me forget that idea.

## Running the UICRFillerTool

run the file [UICRFillerTool.jar](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/release/UICRFillerTool.jar)

To run the **UICRFIllerTool**, just run the following command line in a terminal, or Cygwin on Windows:

```sh
$ java -jar release/UICRFillerTool.jar
```
## Searching the file [devices.xml](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/xmlParser/devices.xml)

The **UICRFillerTool** require the file [devices.xml](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/xmlParser/devices.xml) to be configurated. You have to specify the path of that file, to do it click at the button **Search**, browse and select that file.

[[https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/images/UICRFillerTool_2.PNG|alt=octocat]]

## Opening the file [devices.xml](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/xmlParser/devices.xml)

To open the file [devices.xml](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/xmlParser/devices.xml), just click on the button **Open**, so **xml** file will be loaded, the **UICRFillerTool** will be configurated, and the comboboxes will be shown.

Each combobox correspond to a GPIO port on the NRF52 SDK.

[[https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/images/UICRFillerTool_3.PNG|alt=octocat]]

## Configuring the devices on GPIO ports of the NRF52 SDK

The configuration of the GPIO ports of the NRF52 SDK is so intuitive as it looks like. Each combobox in the UICRFillerTool correspond to a GPIO port, so just turn **Enable** the first combobox to enable the configuration of that port on the NRF52 SDK. When a GPIO port is enabled, and now you can select the type of the device that will be attached on this port.

The device can be a **input device**, like a sensor, or a **output device** like a relay. Again, just select the description correspondent to the sensor attached on that GPIO port.


[[https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/images/UICRFillerTool_4.PNG|alt=octocat]]

## Visualising GPIO ports

[[https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/images/UICRFillerTool_5.PNG|alt=octocat]]

## Flashing Board

[[https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/images/UICRFillerTool_6.PNG|alt=octocat]]

Log Example: 

```
Encoding devices configuration...
Generating command lines...
Number of configurated devices: '4'
P.3 |function='0'|name='2'|  = 0x03000200

P.22 |function='0'|name='0'|  = 0x16000000

P.26 |function='0'|name='7'|  = 0x1a000700

P.13 |function='0'|name='5'|  = 0x0d000500

Adding the number of configurated devices in the first registry: '4'
P.3 |function='0'|name='2'|  = 0x03000204

Erasing UICR...
Running command: '$ nrfjprog -f NRF52 --eraseuicr'

Erasing UICR flash area.
Applying system reset.
Writing UICR Registers...
Running command: '$ nrfjprog  -f NRF52  --memwr 0x10001080 --val 0x03000204'

Parsing parameters.
Writing.
Running command: '$ nrfjprog  -f NRF52  --memwr 0x10001084 --val 0x16000000'

Parsing parameters.
Writing.
Running command: '$ nrfjprog  -f NRF52  --memwr 0x10001088 --val 0x1a000700'

Parsing parameters.
Writing.
Running command: '$ nrfjprog  -f NRF52  --memwr 0x1000108c --val 0x0d000500'

Parsing parameters.
Writing.
Reading UICR Registers...
Running command: '$ nrfjprog -f NRF52 --memrd 0x10001080 --n 4'

0x10001080: 03000204                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x10001084 --n 4'

0x10001084: 16000000                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x10001088 --n 4'

0x10001088: 1A000700                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x1000108c --n 4'

0x1000108C: 0D000500                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x10001090 --n 4'

0x10001090: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x10001094 --n 4'

0x10001094: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x10001098 --n 4'

0x10001098: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x1000109c --n 4'

0x1000109C: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010a0 --n 4'

0x100010A0: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010a4 --n 4'

0x100010A4: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010a8 --n 4'

0x100010A8: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010ac --n 4'

0x100010AC: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010b0 --n 4'

0x100010B0: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010b4 --n 4'

0x100010B4: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010b8 --n 4'

0x100010B8: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010bc --n 4'

0x100010BC: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010c0 --n 4'

0x100010C0: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010c4 --n 4'

0x100010C4: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010c8 --n 4'

0x100010C8: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010cc --n 4'

0x100010CC: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010d0 --n 4'

0x100010D0: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010d4 --n 4'

0x100010D4: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010d8 --n 4'

0x100010D8: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010dc --n 4'

0x100010DC: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010e0 --n 4'

0x100010E0: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010e4 --n 4'

0x100010E4: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010e8 --n 4'

0x100010E8: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010ec --n 4'

0x100010EC: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010f0 --n 4'

0x100010F0: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010f4 --n 4'

0x100010F4: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010f8 --n 4'

0x100010F8: FFFFFFFF                              |....|
Running command: '$ nrfjprog -f NRF52 --memrd 0x100010fc --n 4'

0x100010FC: FFFFFFFF                              |....|
Wrinting file 'writeUICR.sh'
```
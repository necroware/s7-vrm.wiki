# Welcome to the s7-vrm wiki!

## Tested mainboards

Following mainboards were tested with S7-VRM. All of those have a VRM header, or at least a place to solder one. Some of the boards work out of the box, some work with limitations and/or need additional mods and fixes. Please see details for each mainboard below. If a mainboard is not listed here, it is potentially not compatible. If you want to add a mainboard to the list of tested models, please open an issue and supply the required information there.

- [Asus P/I-P55TP4XE](https://github.com/necroware/s7-vrm/wiki/Asus--P-I%E2%80%90P55TP4XE)
- [Gigabyte GA-586ATE](https://github.com/necroware/s7-vrm/wiki/Gigabyte--GA%E2%80%90586ATE)
- [Intel Advanced/ATX (Thor)](https://github.com/necroware/s7-vrm/wiki/Intel--Advanced-ATX-(Thor))
- [Shuttle HOT-541](https://github.com/necroware/s7-vrm/wiki/Shuttle--HOT%E2%80%90541)
- [IBM Aptiva 2168-931](https://github.com/necroware/s7-vrm/issues/6)
- [IBM PC 330 (type 6577, 6587)](https://github.com/necroware/s7-vrm/issues/9)

## How to test a board which is not yet listed?

Check the VRM header pins as following (see the pinout below):
- Groups of pins for Ground, +5V and +3.3V, VI/O and VCORE
- +12V is not connected to anything 
- VI/O is not connected to anything
- VCORE is connected only to SENSE
- A9 is connected to VSS
- PWRGOOD is not connected to VSS
- DISABLE is floating or at least not connected to VSS

<img width="800" alt="image" src="https://github.com/user-attachments/assets/16ad6f2f-1a9f-4641-85f8-5f08ae8fbbd9" />
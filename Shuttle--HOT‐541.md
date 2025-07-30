**_Attention:_** So far only revision 2.3 of the board was tested. Other revisions could be different. The board which was used for testing turned out to be very unstable with Intel and AMD CPUs above 166MHz. Probably the stability issues could be due to dried out capacitors.

## Summary
- S7-VRM doesn't work out of the box, the board needs multiple modifications
- Faulty VRM implementation at least on rev 2.3 of the board
- DISABLE pin of the VRM is directly connected to POWERGOOD signal
- 3.3V pins are not connected to the on-board linear regulator
- VI/O pins power the 3.3V pins instead the other way around
- Needs BF0 multiplier mod and patched BIOS
- With mods the board was tested with Pentium-MMX/200 and K6-2/400
- [Retro Web Entry](https://theretroweb.com/motherboards/s/shuttle-hot-541-ver-2-3)

## Mods required
- Disconnect the DISABLE pin in the VRM socket from POWERGOOD by cutting the trace
<img width=480 alt="image" src="https://github.com/user-attachments/assets/69dfb4bb-5d68-4e7d-8f63-f20b0a8a6201"/>

- Remove JP51, JP56 and JP57 and bridge the connections as shown on the picture. Don't forget to isolate underlying contacts.
- (Optional) Remove JP50 to avoid accidental shorting of the voltages when S7-VRM is in use.
<img width=800 alt="image" src="https://github.com/user-attachments/assets/70139c3d-a82c-49bf-9c8d-b69dad3d3b59"/>

- Add 10K pull-up resistor from BF0 to VI/O to fix multiplier on MMX and K6-2. There are two ways to do this.
<img width=480 alt="image" src="https://github.com/user-attachments/assets/96d59750-c0e6-4ec7-bba8-86c4ab8e0bd2"/>

- Patch BIOS for proper MMX/K6-2 support (available on the retro web)



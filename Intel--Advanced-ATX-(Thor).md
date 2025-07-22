## Summary
- S7-VRM is fully supported in any revision
- Board is fully working with Pentium MMX
- Board works with K6-2 at up to 400MHz with limitations
- [Retro Web Entry](https://theretroweb.com/motherboards/s/intel-advanced-atx-thor)

## Good
- Completely correct VRM specs implementation (Plane-Separation, Sense-Pin etc.)
- If the VRM header is not populated, some resistors have to be removed to separate the Core and I/O voltage planes
- Switching on-board voltage regulator which is used for single-voltage CPUs and/or I/O
- Multipliers correctly implemented, no need for pull-ups required
- Multiplier 3x is hidden behind RSVD jumper settings
- Much better MR.BIOS is available as alternative to the original AMI BIOS

## Bad
- AMI BIOS doesn't POST with unknown CPUs like K6-2
- MR.BIOS is able to POST with K6-2, but doesn't correctly detect the CPU
- L2 Cache is only available for Intel Pentium/MMX CPUs

## Mods required
- The VRM header has to be soldered.
- Following 0 Ohm resistors have to be removed:
  - R2M5, R3M4, R3M2, R3M5, R3M6, R4K3, R5L1

The silk layer is somewhat hard to read, but I hope I got the names right. See the image:
<img width=480 alt="image" src="https://github.com/user-attachments/assets/887c6c1d-4c89-4f1a-bbfb-c116e8e3f6ca" />

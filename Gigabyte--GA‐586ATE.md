## Summary
- S7-VRM is partially supported at any revision
- Works with Pentium MMX and K6-2 at up to 400MHz
- Needs multiplier and BIOS mods
- [Retro Web Entry](https://theretroweb.com/motherboards/s/gigabyte-ga-586ate)

## Good
- Mostly correct VRM specs implementation

## Bad
- VI/O and +3.3V are hardwired, so single voltage doesn't work with S7-VRM
- Multiplier doesn't work properly out of the box

## Mods required
- 10K pull-up resistor from BF0 to VI/O needed to fix multiplier on MMX and K6-2
- Patched BIOS for K6-2 support (available on the retro web)

![IMG_20250723_194331014_HDR](https://github.com/user-attachments/assets/d491cca9-cecb-426d-9ea7-8ffc98e62b54)


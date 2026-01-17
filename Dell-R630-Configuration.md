## Reset

0. If necessary set jumper documented under case to reset BIOS / iDRAC if necessary \
   (or remove the coin cell battery near RAM slot B11, across from the PERC for a few minutes)
1. F2 to enter system BIOS
2. System BIOS
   - tab over to the _Default_ button
   - _Finish_, confirm
3. iDRAC Settings
   - down arrow to Reset iDRAC configurations to defaults
   - wait several minutes
4. Device Settings
   - Go into each device
   - Select the _Defaults_ button
   - You may have to reboot and clear the PERC RAID controller and each drive

## BIOS Update

2.19.0 (Mar 2024) is the latest as of Jan 2025

- Download the EFI https://www.dell.com/support/product-details/en-us/product/poweredge-r630/drivers
  - Copy to FAT32 MBR USB drive 
- Put BIOS in EFI mode
- F11 to BIOS Boot Menu
- One-shot EFI
- Boot form file
  - Select USB, EFI
- Continue BIOS update

## Troubleshooting

### Lifecycle Controller Boot Loop

Use the reset pins or remove the coin cell battery.
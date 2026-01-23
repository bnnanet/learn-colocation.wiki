Solidigm Storage Tool SST

Solidigm bought Intel's SSD division and they maintain the "Intel Solid State Drive Toolbox" as `sst`. It's the same toolset with different branding, but works for the older drives just fine.

- KB Article: https://www.solidigm.com/support-page/drivers-downloads/ka-00085.html
- Firmware Tool Download: https://sdmsdfwdriver.blob.core.windows.net/files/kba-gcc/drivers-downloads/ka-00085/sst--2-7/sst-cli-linux-deb--2-7.zip
- Manual: https://sdmsdfwdriver.blob.core.windows.net/files/kba-gcc/drivers-downloads/ka-00085/sst--2-7/solidigm-storage-tool-user-guide-727329-017us.pdf
- Installer: sst_2.7.337-0_amd64.deb
- Command: `sst`

## Install Intel / Solidigm SST

0. Use an Ubuntu 24.04 LTS Live Boot usb
1. Install the tool:
   ```sh
   dpkg -i ./sst_2.7.337-0_amd64.deb
   ```

## Usage

0. Your PERC / RAID Controller probably needs to be in IT / HBA mode for this to work at all - otherwise the tools will see virtual RAID devices
1. List SSDs
   ```sh
   sst show -ssd
   ```
   Generally you'll just see something like this:
   ```text
   Index : 0
   DeviceStatus : Healthy
   Firmware : G201DL2B
   FirmwareUpdateAvailable : No known update for SSD. If an update is expected, please contact your SSD Vendor representitive about firmware update for this drive.
   ProductFamily : Intel SSD DC S3610 Series
   ```
2. Upgrade Firmware \
   If a firmware update is available it will say so - unless it's vendor-flashed in a way that the firmware version isn't recognized (like some HP drives). \
   You can update it by its index (seen above).
   ```sh
   # sst load [-force|-f] [-help|-h] [-output|-o (text|nvmxml|json)] -ssd (Index|SerialNumber|PhysicalPath)
   sst load -ssd 0
   ```
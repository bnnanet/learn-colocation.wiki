Because end-of-life Mac hardware is cheap, and really, _really_ good for the price.

Test with
- 2015 MacBook Pro

## How to Install via Bootcamp and skip requirements

0. Update to the latest supported macOS (Monterey)
1. Download the Windows 10 ISO (likely named similar to `Win10_22H2_English_x64v1.iso`)
   - <https://www.microsoft.com/en-us/software-download/windows10ISO>
2. Install Windows 10 through Bootcamp
3. Create a "Lab Config" in the newly installed Windows 10 registry that ignores TPM, Secure Boot, and other Windows 11 "requirements". \
   **Important**: This must entered in `cmd.exe` _Run as Administrator_
   ```
   reg add "HKLM\SYSTEM\Setup\MoSetup" /v AllowUpgradesWithUnsupportedTPMOrCPU /t REG_DWORD /d 1
   reg add "HKLM\SYSTEM\Setup" /v LabConfig /t REG_SZ /d ""
   reg add "HKLM\SYSTEM\Setup\LabConfig" /v BypassTPMCheck /t REG_DWORD /d 1
   reg add "HKLM\SYSTEM\Setup\LabConfig" /v BypassSecureBootCheck /t REG_DWORD /d 1
   reg add "HKLM\SYSTEM\Setup\LabConfig" /v BypassRAMCheck /t REG_DWORD /d 1
   reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags" /v HwReqChk /t REG_SZ /d ""
   reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\HwReqChk" /v HwReqChkVars /t REG_MULTI_SZ /d "SQ_SecureBootCapable=TRUE\0SQ_SecureBootEnabled=TRUE\0SQ_TpmVersion=2\0SQ_RamMB=8192"
   ```
   If you read without letting your eyes glaze over from the slashes, you can see what each command does.
4. "Download Windows 11 Disk Image (ISO) for x64 devices" on the Windows 10 installation
   - <https://www.microsoft.com/en-us/software-download/windows11> \
     `Win11_24H2_English_x64.iso`
5. Double-click the ISO file and run `setup.exe`

## Trackpad Support

### 2015 MacBook Pro

The You'll need Trackpad++ in order to get _Natural Scroll_ and gesture support: \
(the _FlipFlopScrollWheel_ registry tweak won't work)

- http://trackpad.forbootcamp.org/#download

## Command Key Support

You can use the Power Toys Keyboard Manager to swap Command and Control keys:

- https://learn.microsoft.com/en-us/windows/powertoys/install
- https://github.com/microsoft/PowerToys/releases/

## Resources

- https://github.com/reformatcomputer/Windows-11-Registry-Bypass/blob/master/windows11registrybypass.bat
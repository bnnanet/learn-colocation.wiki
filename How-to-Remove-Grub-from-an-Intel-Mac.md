1. Find the Hidden EFI volume
   ```sh
   diskutil list
   ```
2. Mount it (fat32)
   ```sh
   sudo diskutil mount disk0s1
   ```
3. DO NOT delete the `APPLE` folder
4. Delete the `BOOT`, `ubuntu`, `debian`, `fedora`, or whatever folders
5. Unmount or eject the EFI volume
   ```sh
   diskutil unmount disk2s1
   ```

See <https://apple.stackexchange.com/questions/402858/remove-grub-from-macos-catalina>
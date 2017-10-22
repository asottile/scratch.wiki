- [Make a bootable USB](https://business.tutsplus.com/tutorials/how-to-create-a-bootable-ubuntu-usb-drive-for-mac-in-os-x--cms-21253)
    - `hdiutil convert -format UDRW -o ubuntu.img ubuntu.iso`
    - (figure out which disk is your usb disk with `disutil list`, mine was `/dev/disk2`)
    - `diskutil unmountDisk /dev/disk2`
    - `sudo dd if=ubuntu.img.dmg of=/dev/disk2 bs=1M`

- Reboot and hold `[alt]` (option)
    - Select the EFI boot for the usb disk, in my case there were two and either of them worked?

- Follow installation instructions, when it gets to the step for erasing disk and installing choose the "Something else" option to manually set up partitions
    - Create 1 EFI partition, following some guide I picked a 210MB partition for this
    - Create 1 partition for /boot (ext4, 400MB)
    - Create another partition for the OS ("physical volume for encryption", rest of the space)

- Once that is done, it should restart and boot into ubuntu

- Restart and hold `[alt]` (option)
    - Select "Macintosh HD" to boot into osx

- Follow [this guide](https://askubuntu.com/questions/836988/installing-ubuntu-on-mac-with-macos-and-windows-already-installed) to set up the EFI partition we created earlier for usage with macos "Startup Disk".  This will enable you to boot Ubuntu using the `[alt]` (option) menu
    - Find your two efi partitions using `diskutil list disk0`
    - `diskutil mount disk0s1 && diskutil mount disk0s4` (in my case, yours may vary)
    - Open both in finder: `open /Volumes/EFI &`, `open /Volumes/NO\ NAME &`
    - copy the `EFI` folder from `EFI` (mac efi) to `NO NAME` (ubuntu efi)
    - Remove `EFI/ubuntu` from the mac EFI
    - Make an `EFI/Boot` folder in the ubuntu efi
    - Copy `EFI/ubuntu/grubx64.efi` to `EFI/Boot/bootx64.efi`
    - Optional: set an icon for your volume by copying an `icns` file to `/Volumes/NO\ NAME/.VolumeIcon.icns`

`apt install macfanctld`

To be continued!

TODO: https://support.rackspace.com/how-to/create-a-linux-swap-file/
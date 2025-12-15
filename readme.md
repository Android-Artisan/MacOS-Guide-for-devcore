How to Boot macOS (Guide)

What You Need
- A Windows desktop PC
- An 8GB or larger USB flash drive
- A functioning brain
- Patience

Required Downloads
- EFI folder (the one I made):
(yet to make it)
- macOS Recovery
  - You must use this specific recovery
  - Unsigned recoveries will not boot
  - You must be logged into GitHub to download it
https://github.com/ArtisanROM/tahoe-recovery/actions/runs/20241269275/artifacts/4875099438

Preparing the USB with Rufus
1. Download Rufus
2. Open Rufus and set:
   - Boot selection: Not bootable
   - File system: Large FAT32
3. Click Start
4. After formatting, open the USB drive and delete any autorun files

Adding macOS Recovery
1. Go to the root of the USB drive
2. Copy the folder named com.apple.recovery.boot to the USB
3. Make sure both files exist inside the folder:
   - .dmg
   - .chunklist

Adding the EFI Folder
1. Extract EFI.zip
2. Copy the EFI folder to the root of the USB drive

macOS 12 and Newer Important
Recent macOS versions changed how USB works. It is strongly recommended to map your USB ports using USBToolBox before installing macOS.

If you skip this step, USB devices such as external drives and peripherals may not work in macOS.

Adding Your USB Map If Available
1. Copy UTBMap.kext to:
   /USB/EFI/OC/Kexts
2. Delete UTBDefault.kext

Updating config.plist with ProperTree
1. Download ProperTree
https://github.com/corpnewt/ProperTree/archive/refs/heads/master.zip
3. Extract the ZIP
4. Run ProperTree.bat
5. Drag and drop /USB/EFI/OC/config.plist into ProperTree
6. Press Ctrl + R to add the USB map
7. Press Ctrl + S to save

Backup Your Windows Install
Before continuing, back up your Windows installation. Installing macOS can corrupt your Windows setup.

USB Completed
Your USB installer is now ready.

BIOS / UEFI Settings
Shut down your PC and enter BIOS or UEFI.

Intel BIOS Settings
Some options may not exist on your system. Match as closely as possible.

Disable
- Fast Boot
- Secure Boot
- Serial / COM Port
- Parallel Port
- VT-d (can be enabled if DisableIoMapper is set to YES)
- Compatibility Support Module CSM
- Thunderbolt (initial install only)
- Intel SGX
- Intel Platform Trust
- CFG Lock MSR 0xE2 write protection
  - If unavailable, enable AppleXcpmCfgLock under Kernel > Quirks

Enable
- VT-x
- Above 4G Decoding
  - On Z490 and newer boards, Resizable BAR may appear
  - If enabled, set ResizeAppleGpuBars to 0
- Hyper-Threading
- Execute Disable Bit
- EHCI/XHCI Hand-off
- OS Type Windows 8.1/10 UEFI Mode or Other OS
- DVMT Pre-Allocated iGPU Memory 64MB or higher
- SATA Mode AHCI

Booting the USB
1. Insert the USB drive
2. Power on your PC
3. Open the boot menu (Esc, F2, F10, or F12)
4. Select OpenCore

Press Space if the installer is hidden.

Boot Options
1. Windows
2. macOS Base System External or Install macOS External
3. OpenShell.efi
4. Reset NVRAM

Select option 2.

macOS Installer
If you encounter a stop sign, reboot and boot from the USB again. Record the verbose boot text until the stop sign appears.

Installer Notes
- Target drive must use GUID Partition Scheme
- Target drive must be formatted as APFS
- Drive must include a 200MB EFI partition

After First Reboot
- Boot OpenCore again
- Select the macOS installer on the internal drive

The system may reboot multiple times. This is normal.

Important Warnings After Installation
- Do NOT enable FileVault
- Do NOT sign into an Apple ID

Post-Install EFI Setup
1. Download EFI Agent
https://github.com/benbaker76/EFI-Agent/releases/download/1.3.6/EFI.Agent.zip
3. Download ProperTree
https://github.com/corpnewt/ProperTree/archive/refs/heads/master.zip
5. Run EFI Agent
   - If blocked, go to Settings > Privacy & Security and select Open Anyway
6. Mount the EFI partition
7. Copy the EFI folder from the USB to the mounted EFI partition

Final Steps
Follow the OpenCore post-install guide:
https://dortania.github.io/OpenCore-Post-Install/#opencore-post-install

You can skip the GUI cosmetic section since it is already configured.

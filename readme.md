## 🍎 How to Boot macOS (Hackintosh Guide)

This guide provides step-by-step instructions for preparing a USB installer and configuring your PC's BIOS/UEFI to boot macOS using OpenCore.

---

## 📝 What You Need

* A Windows desktop PC
* An 8GB or larger USB flash drive
* Patience

## ⬇️ Required Downloads

* **EFI folder (Your Custom Configuration):** (To be created)
* **macOS Recovery:**
    * **Crucial Note:** You must use this specific, signed recovery. Unsigned recoveries will not boot. You must be logged into **GitHub** to download it.
    * **Link:** `https://github.com/ArtisanROM/tahoe-recovery/actions/runs/20241269275/artifacts/4875099438`
* **Rufus:** (For USB preparation)
* **ProperTree:** (For configuring the `config.plist`)
    * **Link:** `https://github.com/corpnewt/ProperTree/archive/refs/heads/master.zip`
* **EFI Agent:** (For post-install EFI management in macOS)
    * **Link:** `https://github.com/benbaker76/EFI-Agent/releases/download/1.3.6/EFI.Agent.zip`

---

## 🛠️ Preparing the USB Installer

### 1. Preparing the USB with Rufus

1.  Download and open **Rufus**.
2.  Set the following options:
    * **Boot selection:** **Not bootable**
    * **File system:** **Large FAT32**
3.  Click **Start**.
4.  After formatting, open the USB drive and **delete any autorun files**. 

### 2. Adding macOS Recovery

1.  Go to the **root** of the USB drive (the main directory).
2.  Copy the folder named `com.apple.recovery.boot` to the USB.
3.  Verify that both required files exist inside this folder:
    * `.dmg` (the macOS disk image)
    * `.chunklist`

### 3. Adding the EFI Folder

1.  Extract the `EFI.zip` file (once it is available).
2.  Copy the entire **EFI** folder to the **root** of the USB drive.

---

## 🔌 macOS 12 and Newer: USB Port Mapping (Strongly Recommended)

Recent macOS versions have changed how USB works. It is strongly recommended to map your USB ports using a tool like **USBToolBox** *before* installing macOS.

> ⚠️ **Warning:** If you skip this step, USB devices such as external drives and peripherals may not work correctly in macOS.

### Adding Your USB Map (If Available)

1.  Copy your custom USB map (`UTBMap.kext`) to: `/USB/EFI/OC/Kexts`
2.  **Delete** the default map file: `UTBDefault.kext`

### Updating config.plist with ProperTree

1.  Download and extract the **ProperTree** ZIP file.
2.  Run **`ProperTree.bat`**.
3.  Drag and drop the configuration file from your USB into ProperTree: `/USB/EFI/OC/config.plist` 
4.  Press **Ctrl + R** to add the required ACPI/Kext entries (including the new USB map).
5.  Press **Ctrl + S** to save the changes.

---

## 🛑 Backup Warning

> **IMPORTANT:** Before continuing, **back up your Windows installation**. Installing macOS can potentially corrupt your existing Windows setup or boot configuration.

**Your USB installer is now ready.**

---

## ⚙️ BIOS / UEFI Settings

Shut down your PC and enter your BIOS or UEFI settings utility.

### Intel BIOS Settings

Match these settings as closely as possible. Some options may not exist on your specific system.

| Setting Category | Action | Option | Notes |
| :--- | :--- | :--- | :--- |
| **Disable** | Fast Boot | Disable | |
| **Disable** | Secure Boot | Disable | |
| **Disable** | Serial / COM Port | Disable | |
| **Disable** | Parallel Port | Disable | |
| **Disable** | VT-d | Disable | Can be enabled if `DisableIoMapper` is set to `YES` in OpenCore. |
| **Disable** | Compatibility Support Module (CSM) | Disable | |
| **Disable** | Thunderbolt | Disable | (Initial install only) |
| **Disable** | Intel SGX | Disable | |
| **Disable** | Intel Platform Trust | Disable | |
| **Disable** | CFG Lock MSR 0xE2 write protection | Disable | If unavailable, enable `AppleXcpmCfgLock` under `Kernel > Quirks` in OpenCore. |
| **Enable** | VT-x | Enable | |
| **Enable** | Above 4G Decoding | Enable | On Z490+ boards, this may appear as Resizable BAR. |
| **Check** | Resizable BAR | Set to $\mathbf{0}$ | If Resizable BAR is enabled, set `ResizeAppleGpuBars` to 0 in OpenCore. |
| **Enable** | Hyper-Threading | Enable | |
| **Enable** | Execute Disable Bit | Enable | |
| **Enable** | EHCI/XHCI Hand-off | Enable | |
| **Set** | OS Type | Windows 8.1/10 UEFI Mode or Other OS | |
| **Set** | DVMT Pre-Allocated iGPU Memory | 64MB or higher | (For systems with iGPUs) |
| **Set** | SATA Mode | AHCI | **Critical** for hard drives. |

---

## 🚀 Booting the USB

1.  Insert the prepared USB drive.
2.  Power on your PC.
3.  Open the **boot menu** (typically Esc, F2, F10, or F12).
4.  Select the **OpenCore** option to boot. 

> **Tip:** If the installer options are hidden, press **Space** to show all boot entries.

### OpenCore Boot Options

You will see a list of options:

1.  Windows
2.  **macOS Base System External** or **Install macOS External**
3.  OpenShell.efi
4.  Reset NVRAM

Select option **2** to begin the installer.

### macOS Installer Notes

* If you encounter a **stop sign** (a circle with a slash through it), reboot and boot from the USB again. **Record the verbose boot text** until the stop sign appears for troubleshooting.
* **Target Drive Preparation:**
    * Target drive must use **GUID Partition Scheme**. 
    * Target drive must be formatted as **APFS**.
    * The drive must include a **200MB EFI partition** (Disk Utility handles this automatically when formatting APFS).

### After First Reboot

* The system may reboot multiple times—this is normal.
* Each time it reboots, you must select **OpenCore** again from your PC's boot menu.
* In the OpenCore menu, select the **macOS installer on the internal drive** (usually named after your internal drive).

---

## ⚠️ Important Post-Installation Warnings

* Do **NOT** enable **FileVault**.
* Do **NOT** sign into an **Apple ID** until you have performed the Post-Install EFI Setup.

## 💾 Post-Install EFI Setup

After the macOS installation is complete and you have booted into the desktop:

1.  Download **EFI Agent** and **ProperTree** (if not done already).
    * EFI Agent Link: `https://github.com/benbaker76/EFI-Agent/releases/download/1.3.6/EFI.Agent.zip`
2.  Run **EFI Agent**.
    * If blocked, go to **Settings > Privacy & Security** and select **Open Anyway**.
3.  Use EFI Agent to **Mount the EFI partition** on your internal macOS drive.
4.  Copy the working **EFI folder** from the USB drive to the **mounted EFI partition**. This makes your internal drive bootable without the USB.

## ✅ Final Steps

Follow the official OpenCore post-install guide to finalize your setup:

* **OpenCore Post-Install Guide:** `https://dortania.github.io/OpenCore-Post-Install/#opencore-post-install`

> **Note:** You can skip the **GUI cosmetic section** as your provided EFI is already configured.

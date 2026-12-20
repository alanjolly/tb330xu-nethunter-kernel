# Lenovo TB330XU — Android 15 GKI 6.6 NetHunter Kernel Builder

GitHub Actions workflow to compile a custom **Android 15 GKI `6.6`** kernel with **Kali NetHunter** wireless, Bluetooth, and IPC support for the **Lenovo TB330XU** (`MT8786V/CT` / `mt6768`).

## Device Baseline
* **Model:** Lenovo TB330XU (`TB330XU_ROW_OPEN_USER_V5_V_ZUI_17.0.549_ST_261016`)
* **Stock Kernel:** `6.6.118-android15-8-gf9c84f40b6ba-ab14657223-4k`
* **Active Slot:** `_a` (`boot_a`, `init_boot_a`, `vendor_boot_a`, `dtbo_a`, `vbmeta_a`)
* **Already enabled on stock kernel:** `CONFIG_USB_F_HID=y`, `CONFIG_USB_CONFIGFS_F_HID=y` (BadUSB/HID), `CONFIG_USB_CONFIGFS_ECM=y`, `CONFIG_USB_CONFIGFS_NCM=y`, `CONFIG_WIREGUARD=y`, `CONFIG_TUN=y`, `CONFIG_OVERLAY_FS=y`, `NETFILTER_XT_*`.
* **Added by `nethunter.fragment`:** `CONFIG_SYSVIPC`, `CONFIG_POSIX_MQUEUE`, `CONFIG_CFG80211`, `CONFIG_MAC80211`, `CONFIG_RTL8XXXU` + `CONFIG_RTL8XXXU_UNTESTED` (for your **Realtek RTL8192EU `0bda:818b`**), external USB Wi-Fi drivers (`ATH9K_HTC`, `RT2800USB`, `RTL8187`, `MT7601U`, `MT76x0U`, `MT76x2U`), and `CONFIG_BT_HCIBTUSB`.

## External USB Wi-Fi Adapter Detected
* **Model:** Realtek RTL8192EU Wireless LAN 802.11n USB 2.0 (`USB\VID_0BDA&PID_818B`)
* **Linux 6.6 driver:** `rtl8xxxu` (built in via `CONFIG_RTL8XXXU=y` + `CONFIG_RTL8XXXU_UNTESTED=y`)
* **Firmware:** `rtlwifi/rtl8192eu_nic.bin` (downloaded automatically by the workflow and included in the artifact)
* **Note on monitor mode vs. packet injection:** `rtl8xxxu` supports `mac80211` monitor mode on Linux `6.6`, though packet injection on `RTL8192EU` can be unreliable without a kernel-6.6-patched out-of-tree `8192eu` driver. For rock-solid monitor mode + packet injection on Linux 6.6, adapters using **MT7612U** (e.g. Alfa AWUS036ACM) or **AR9271** (e.g. Alfa AWUS036NHA) work seamlessly in-tree.

## Stock Partition Backups (Keep Safe!)
Backed up locally under `C:\Users\contr\tb330xu-nethunter\backup\`:

| Partition | Size | SHA-256 |
| :--- | :--- | :--- |
| `boot_a.img` | 32 MB | `B64A576D5D9FA588CE42418B5E0DA3EDCE8A4455874B94CC5815CBE9FD6C2024` |
| `init_boot_a.img` | 8 MB | `2DAEB1F36095B44B318410B3F4E8B5D989DCC7BB023D1426C492DAB0A3053E74` |
| `vendor_boot_a.img` | 64 MB | `459BA439BE8873C03DADFBC1D421B0115DD686FCCA2CAD3BAB5286B40C5B4C33` |
| `dtbo_a.img` | 8 MB | `3CCCB2ADBA6C5CCB150CB36E1ED7DEAAF8379860A72DC4345F17B1D2237D6FEB` |
| `vbmeta_a.img` | 8 MB | `5CA4BFD1392E541354B98D885AB0F7EE3C94DFBF8CCD389435997A1BF52447C3` |

## How to Build on GitHub Actions
1. Create a new GitHub repository and push the contents of this `kernel-builder/` folder (including `.github/workflows/build-tb330xu-nethunter-gki.yml`).
2. Open the **Actions** tab → **Build TB330XU NetHunter GKI 6.6 Kernel** → **Run workflow**.
3. Wait for the build to complete (~35–60 min), then download the `TB330XU-NetHunter-android15-6.6` artifact containing:
   * `TB330XU-NetHunter-android15-6.6.zip` (AnyKernel3)
   * `Image` / `boot.img`

## Safe Testing & Recovery
> **Warning:** Custom GKI kernels can break MediaTek vendor `.ko` modules if the KMI ABI changes. **Always test with `fastboot boot` before permanently flashing!**

1. Boot into fastboot:
   ```powershell
   adb -s HA21LVT5 reboot bootloader
   ```
2. **Temporary test boot (safe — reboot restores stock if it fails):**
   ```powershell
   fastboot boot boot.img
   ```
3. Only if Wi-Fi, touch, display, sound, and Magisk all work properly, flash permanently (via `fastboot flash boot_a boot.img` or flashing the AnyKernel3 zip in a custom recovery / Kernel Flasher).
4. **Restore stock `boot_a.img` anytime if needed:**
   ```powershell
   fastboot flash boot_a C:\Users\contr\tb330xu-nethunter\backup\boot_a.img
   fastboot reboot
   ```

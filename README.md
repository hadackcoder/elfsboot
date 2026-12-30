
================================================================================
  ETFSBOOT TOOLS v0.1 beta (by hadack)
  Bootloader utility for MediaTek (MTK) smartphones only
================================================================================

WARNING
-------
This utility is intended only for devices powered by MediaTek
(MTK) processors. Do not use it on smartphones with Qualcomm,
Unisoc/Spreadtrum, Exynos, Kirin, or other chipsets.

Unlocking the bootloader and modifying partitions are done at
your own risk. Support for a specific model depends on MTKClient
compatibility and bootloader protection (SLA / DAA / V6).

Before making any changes, back up critical partitions (the
exact list depends on your model and partition layout):
  seccfg, nvram, nvdata, proinfo, lk, vbmeta

Keep these backups in a safe place off the phone (corrupting
nvram/nvdata can cause loss of IMEI and cellular signal).
Unlocking the bootloader may wipe user data.

ARCHIVE CONTENTS
----------------
  drivers\         - USB / MediaTek VCOM / UsbDk drivers
  Install Python\  - Python installer
  mtkclient\       - MTKClient files for BROM mode operations
  start.bat        - main menu launcher script
  README.txt       - this guide

SETUP (WINDOWS)
---------------
1. Extract the archive to a short path without spaces or
   non-ASCII characters, for example: C:\etfsboot-tools\
2. Install the drivers from the "drivers" folder (reboot your PC
   if the installer asks you to).
3. Install Python from the "Install Python" folder.
   Make sure to check "Add Python to PATH" during installation.
4. Install MTKClient dependencies (if not installed yet):
   open Command Prompt inside the "mtkclient" folder and run:
     pip install -r requirements.txt

USAGE AND BROM MODE CONNECTION
------------------------------
1. Run start.bat (run as Administrator if you have port access
   issues).
2. Power off the phone completely.
3. Choose the desired action in the script menu.
4. Hold the BROM mode key combination (usually both Volume keys
   or one of them, depending on the model) and connect the USB
   cable to your PC while holding it.
   Use a reliable cable and a rear USB 2.0 port.
5. Once the device is detected in BROM mode, release the buttons
   and wait for the operation to finish.

IF THE DEVICE IS NOT DETECTED
-----------------------------
- Check Windows Device Manager: MediaTek USB Port or Preloader
  should appear when you connect the phone.
- Make sure no other tools are holding the COM port (such as
  SP Flash Tool or similar utilities).
- Try another Volume button combination for your MTK model
  (Volume +, Volume -, or both together).
- Reinstall the drivers from the "drivers" folder and try a
  different USB port.
- Verify that Python was installed with PATH enabled.

Version: v0.1 beta
Author:  hadack

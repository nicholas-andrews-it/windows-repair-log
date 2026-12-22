# Windows Repair Log

A real troubleshooting record from my own PC: fixing a corrupted Windows 11 installation and getting WSL 2 ready for Docker.

## The problem
- Windows system files were corrupted, and WSL (Windows Subsystem for Linux) failed to install with **error 14098**.
- Docker Desktop needs WSL 2, so Docker couldn't be set up.

## Steps taken
1. **Checked the system image** with DISM:
   ```powershell
   DISM /Online /Cleanup-Image /RestoreHealth
   ```
2. **Scanned and repaired system files** with System File Checker:
   ```powershell
   sfc /scannow
   ```
3. **Ran a repair reinstall** of Windows (keeps files and apps, replaces system files). Let driver updates and the feature update finish without powering off.
4. **Checked WSL** after the update:
   ```powershell
   wsl --status
   ```
   Result: the 14098 error was gone, but WSL 2 reported that **virtualization was not enabled** (the Virtual Machine Platform component was missing).
5. **Enabled the Virtual Machine Platform** and restarted:
   ```powershell
   wsl.exe --install --no-distribution
   ```
6. **Checked again:** the virtualization error was gone and the default version was WSL 2. The only message left was about WSL 1, which isn't needed.

## Result
WSL 2 is working, and the PC is ready for Docker Desktop.

## What I learned
- Read the full error message: it usually names the fix (here, the exact command to run).
- Fix in order: system files first (DISM, then SFC), then features, then apps.
- If a feature still won't start, check that virtualization is on in Task Manager (Performance → CPU) and in the BIOS (Intel VT-x or AMD SVM).
- Never power off during updates, even when the percentage looks stuck.

# Chrome Browser Hijack — Full Remediation Write-Up

> **Persistent Chrome hijack resolved without OS reinstall.**  
> Registry policy injection + MSI corruption + TrustedInstaller permission locks + malware footprint.

---

## Overview

A Windows system was compromised after a user ran a fake `GoogleChromeBundle.exe` from their Downloads folder. The infection presented as a broken Chrome install but was deeply embedded across the registry, Windows Installer, NTFS permissions, and the file system.

**Reinstalling Chrome did not fix it.** This write-up documents what was actually happening and how it was fully resolved.

---

## Symptoms

- Chrome MSI installer failing repeatedly (Error 1721 / 1722)
- `"Managed by your organization"` displayed on a personal, non-domain-joined device
- Forced extension **NexusKryonor** (`cnkijckmpiddegmcjaejiebkilnpdcga`) installed and undeletable
- Default search engine silently replaced with **nextgreeker.com** — invisible inside Chrome's settings UI, enforced via OS-level policy
- Every Chrome reinstall attempt failed or reproduced the same state

---

## Root Cause

The fake bundle operated across multiple layers simultaneously:

| Layer | What it did |
|---|---|
| Registry | Injected Chrome enterprise policy keys under `HKLM\Software\Policies\Google\Chrome` |
| Extension | Force-installed NexusKryonor via `ExtensionInstallForcelist` policy |
| Search | Enforced nextgreeker.com as default search via policy — not visible in Chrome settings |
| MSI | Corrupted the Chrome ProductCode GUID registration, pointed InstallSource to a malicious path |
| File system | Chrome folder protected by TrustedInstaller — blocked deletion even as Administrator |
| Persistence | LocalNetSolutions adware family spread across Program Files and AppData |

---

## Indicators of Compromise (IOCs)

### Malicious Extension
```
Extension ID:   cnkijckmpiddegmcjaejiebkilnpdcga
Extension name: NexusKryonor
```

![Registry Editor showing injected Chrome extension key under HKLM\SOFTWARE\Google\Chrome\Extensions](01-registry-injected-extension.jpeg)
*Registry Editor showing the force-installed NexusKryonor extension key injected under HKLM\SOFTWARE\Google\Chrome\Extensions*

### Hijacked Search Engine
```
nextgreeker.com
```

### Malicious InstallSource Path (MSI corruption)
```
C:\Users\[username]\AppData\Roaming\LocalNetSolutionsFour18.1\LocalNetServiceFour18.1\
```

### Malicious Folder Names (found in Program Files and AppData)
```
LocalNetSolutionsFour18.1
LocalNetSolutionsFour18.2
LocalNetSolutionsFive25
LocalNetSolutionsSix28
```

### Orphaned Chrome ProductCode GUID
```
{D58F65B8-E0D5-336F-BC2C-E54DEE8503F4}
```

### Registry Policy Paths (injected)
```
HKLM\Software\Policies\Google\Chrome
HKCU\Software\Policies\Google\Chrome
```

### Malwarebytes Threat Detections
```
Trojan.PowerShell.EDP
Adware.SpecialSearchOffer.EDP
Adware.BrowserExtension
PUP.Optional.PushNotifications.EDP
PUP.Optional.DragonBossSolutions
```

### Scheduled Tasks (malicious)
```
StartupHelper
OneChecker
```

---

## Event Viewer Errors

Both errors appeared in **Application Log → MsiInstaller**:

| Event ID | Error | Meaning |
|---|---|---|
| 11721 | Error 1721 | Program required for install could not be run |
| 11722 | Error 1722 | Setup program did not finish as expected |

The error detail referenced `C:\Program Files\Google\Chrome\Application\145.0.7632.117\Installer\setup.exe` with a `--force-uninstall` flag — pointing to an installer that was either missing or broken due to the corrupted MSI registration.

![Event Viewer showing MsiInstaller Error 11722 with tampered InstallSource path visible](03-eventviewer-error-11722.jpeg)
*Event Viewer Application Log showing MsiInstaller Error 11722 — the full tampered InstallSource path is visible in the error detail*

---

## Remediation Steps

### 1. Registry Policy Removal

Navigate to and delete:
```
HKLM\Software\Policies\Google\Chrome
HKCU\Software\Policies\Google\Chrome
```

> **Note:** These keys were protected. Ownership had to be taken before deletion was possible.  
> Right-click key → Permissions → Advanced → Change Owner → Administrators → Apply full control → Delete.

---

### 2. MSI Registration Cleanup

Used **Revo Uninstaller** to:
- Uninstall Chrome
- Scan for leftover registry items
- Remove the orphaned ProductCode GUID `{D58F65B8-E0D5-336F-BC2C-E54DEE8503F4}`
- Clear the corrupted `InstallSource` reference

Manual path in registry:
```
HKLM\Software\Microsoft\Windows\CurrentVersion\Uninstall\{D58F65B8-E0D5-336F-BC2C-E54DEE8503F4}
```

![Revo Uninstaller showing orphaned Chrome ProductCode GUID with malicious InstallSource path](02-revo-malicious-installsource.jpeg)
*Revo Uninstaller revealing the orphaned ProductCode GUID with InstallSource pointing to LocalNetSolutionsFour18.1 — the smoking gun*

---

### 3. NTFS Permission Repair & Folder Deletion

The Chrome folder in `C:\Program Files\Google\Chrome` was owned by **TrustedInstaller**. Even as Administrator, direct deletion was blocked.

Steps taken:
1. Took ownership of the folder
2. Granted Administrators full control
3. Removed DENY entries
4. Deleted the folder

```cmd
takeown /f "C:\Program Files\Google" /r /d y
icacls "C:\Program Files\Google" /grant Administrators:F /t
icacls "C:\Program Files\Google" /remove:d Everyone /t
```

Same ownership process was applied to protected registry keys.

---

### 4. Security Descriptor Reset

To restore Windows baseline ACL configuration after permission manipulation:

```cmd
secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose
```

This reset default NTFS permissions, registry security descriptors, and system service security settings.

---

### 5. Task Scheduler & Services Cleanup

Checked and removed:
- `StartupHelper` scheduled task
- `OneChecker` scheduled task
- GoogleUpdaterService (leftover)
- Chrome Elevation Service (leftover)

---

### 6. Malware Removal

Full system scan with **Malwarebytes** detected and removed:
- `Trojan.PowerShell.EDP` (multiple instances in AppData and System32\Tasks)
- `Adware.SpecialSearchOffer.EDP` (LocalNetSolutions folders in Program Files)
- `Adware.BrowserExtension` (Microsoft Edge extension entries — infection had spread to Edge as well)
- `PUP.Optional.PushNotifications.EDP`
- `PUP.Optional.DragonBossSolutions`

![Malwarebytes scan report showing Trojan.PowerShell.EDP, Adware.SpecialSearchOffer and LocalNetSolutions detections](04-malwarebytes-scan.jpeg)
*Malwarebytes Threat Scan Report showing the full infection scope — Trojan.PowerShell.EDP, Adware.SpecialSearchOffer.EDP, and the LocalNetSolutions adware family across Program Files and AppData*

---

### 7. Clean Reinstall

Chrome was reinstalled **without administrator privileges** — per-user installation to:
```
C:\Users\[username]\AppData\Local\Google\Chrome
```

Result:
- No policies applied
- No forced extensions
- No hijacked search engine
- No MSI errors
- No "Managed by your organization"

---

## Technical Domains Involved

- Windows Installer (MSI architecture) — ProductCode GUID registration, InstallSource path validation
- NTFS ACL inheritance and TrustedInstaller ownership
- Registry policy enforcement (Chrome enterprise policy structure)
- Security descriptor restoration (`secedit`)
- Endpoint malware remediation

---

## Key Takeaway

Browser hijacks don't always live inside the browser.

This one persisted through **registry policy injection**, **MSI corruption**, and **TrustedInstaller-level permission locks** — three layers that all survive a standard Chrome reinstall because the reinstall never touches them.

The search engine hijack (`nextgreeker.com`) was completely invisible inside Chrome's settings UI because it was enforced at the OS policy level. Most users would never know where to look.

---

## Tools Used

| Tool | Purpose |
|---|---|
| Revo Uninstaller | Orphaned MSI/registry cleanup |
| Malwarebytes | Threat detection and removal |
| Registry Editor (regedit) | Policy key inspection and removal |
| Event Viewer | MSI error investigation |
| takeown / icacls | NTFS permission repair |
| secedit | Security descriptor reset |

---

*No OS wipe. No factory reset.*

# Revert RDP Security Warning

<img width="400" height="308" alt="screenshot-new" src="https://github.com/user-attachments/assets/6bf9fec2-0d95-4cce-99b9-b7b5d2b47e0e" />

Microsoft's April 2026 security update introduced a newer, more detailed security warning for unknown RDP connections. This is good.

They also removed the ability to remember trusted connections, so you get the security warning prompt EVERY TIME. This is dumb.

This repo contains a .reg file that will revert the change in the registry and bring back the classic security warning for RDP connections, so that you can remember trusted connections and avoid the extra clicks every time you open an .rdp file:

<img width="400" height="212" alt="screenshot-old" src="https://github.com/user-attachments/assets/8656cce3-1e45-4704-a30e-8696c8e3e8a5" />

## How to Use

1. Download the `rdp-old-security-dialog.reg` file in the repo.
2. Double click the file.
3. Click **Yes** on the UAC prompt.

## How to Undo

1. Download the `rdp-old-security-dialog-undo.reg` file in the repo.
2. Double click the file.
3. Click **Yes** on the UAC prompt.

## Notes

- This change is machine-wide and affects all RDP files.
- Tested and working as of December 2026. Microsoft says "A future Windows update might remove support for this setting", so enjoy it while it lasts.

# Config Rollback

Open a device and click **Roll back** next to any saved version.

1. Opsmith reads the live configuration and works out the exact commands needed to return to that version.
2. You see the full command list first. Nothing is changed yet.
3. Type the device name to confirm. The commands are sent in configuration mode (approval rules apply for operators).
4. An automatic backup follows so the result is recorded.

Supported for Cisco IOS/NX-OS/ASA, Arista EOS, Ruckus FastIron and Dell OS10. Banner text is not changed by a rollback.

**Test on a non-critical device first.** Rollback is computed from indentation-based configurations and has been tested against a simulated Cisco switch. Always read the preview before you apply it.

# Troubleshooting

| Problem | Fix |
|---|---|
| Service won't start under SELinux | `ausearch -m avc -ts recent`, then `semanage fcontext -a -t bin_t '/opt/opsmith/venv/bin(/.*)?' && restorecon -R /opt/opsmith` |
| `sshpass` errors | `dnf install sshpass` (EPEL) |
| Windows: `winrm or requests is not installed` | `/opt/opsmith/venv/bin/pip install pywinrm requests-ntlm` |
| Windows: connection refused | WinRM isn't enabled on that PC |
| Windows: no route to host | the PC is off or on another network |
| Windows: timeout | a firewall is blocking port 5985 or 5986 |
| Linux: Python not found | set host variable `ansible_python_interpreter: /usr/bin/python3` |
| AD sync: "Set the service account" | add the bind user and password in *Settings → Directory* |
| Network backup fails | check the credential, the enable password and the device type; try `Other` with a Netmiko `device_type` |
| S3 backup error about boto3 | `/opt/opsmith/venv/bin/pip install boto3` |
| Page looks unstyled after upgrade | hard-refresh with Ctrl+Shift+R |

Logs: `journalctl -u opsmith -f` (or `docker logs opsmith`).

If you open an issue, include the Opsmith version (bottom of the sidebar), what you clicked, and the relevant log lines with passwords removed.

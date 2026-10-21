# Preparing Your Machines

## Linux
Needs SSH and Python 3. Add a credential (password or private key) and tick **Become (sudo)** when a job needs root.

If a host uses an unusual Python path, set the host variable `ansible_python_interpreter: /usr/bin/python3`.

## Windows
Enable WinRM once on each PC, either with the helper script on the in-app *Help* page or with a Group Policy.
- HTTPS on port **5986** is recommended. Port **5985** also works on a trusted network.
- Use `ntlm` for local accounts, or `user@DOMAIN` with `ntlm` or `kerberos` for domain accounts.

| Symptom | Likely cause |
|---|---|
| connection refused | WinRM is not enabled on that PC |
| no route to host | the PC is off or on another network |
| timeout | a firewall blocks port 5985/5986 |

## Network devices
Create an SSH credential (put the enable password in *become password* for Cisco/Arista/ASA) and add the device with OS **Network device**. See [[Network Devices]].

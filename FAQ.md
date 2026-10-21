# FAQ

**Is it really free?** Yes. MIT licence, no telemetry, no cloud account.

**Does it replace Ansible?** No. It is a web front end that calls the open-source `ansible` tools.

**How many hosts can it manage?** Hundreds, comfortably. It uses SQLite and one worker (keep `--workers 1`).

**Does it support high availability or PostgreSQL?** Not by design.

**Where is my data?** In `/opt/opsmith/data` (or the Docker volume). Back it up, together with `secret.key`.

**Can I use it without Windows machines?** Yes. Linux-only and network-only setups work fine.

**Which network vendors work?** See [[Network Devices]]. Anything Netmiko supports can be set as `Other`.

**Has it been tested on real hardware?** The network features were developed and tested against simulated devices. Real-hardware reports are very welcome: please open an issue with your vendor and model.

**How do I add a language?** Add a column to the `DATA` table in `i18n.py` and send a pull request.

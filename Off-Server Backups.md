# Off-Server Backups

*Integrations → Off-server backup* copies a backup bundle (database, encryption key, playbooks and network configs) to another place, on a schedule.

**Destinations:** a folder or mounted NAS share, an SFTP server, or S3-compatible storage (AWS, MinIO, Wasabi, ...).

The bundle contains your encryption key, so a **passphrase is required for SFTP and S3**. The file is encrypted before it leaves the server. Keep the passphrase safe: without it the backup cannot be opened.

Settings: how often, how many copies to keep, and whether to include network configs. Use **Test connection** and **Run now** to check.

## Restore or open a backup
```bash
/opt/opsmith/venv/bin/python /opt/opsmith/app.py decrypt-backup opsmith-20260101-020000.zip.enc backup.zip
```
Then restore the zip from *Settings → Backups*, or unzip it to read files.

S3 needs `boto3`, which is included in `requirements.txt` (`pip install boto3` if you installed an older version).

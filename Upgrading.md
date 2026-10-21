# Upgrading

## Rocky, Alma or RHEL
Download or `git pull` the new version, then from its folder:
```bash
sudo ./install.sh
```
Your data and credentials are kept and the database migrates itself. Hard-refresh the browser afterwards (Ctrl+Shift+R).

If you ran the earlier "Ansible UI" build, the installer moves it to `/opt/opsmith` automatically.

## Docker
```bash
docker pull venkatasaimanduva/opsmith:latest
docker stop opsmith && docker rm opsmith
docker run -d --name opsmith -p 8080:8080 -v opsmith-data:/data --restart unless-stopped venkatasaimanduva/opsmith:latest
```
The `/data` volume keeps everything.

Before a big upgrade, make a backup from *Settings → Backups*.

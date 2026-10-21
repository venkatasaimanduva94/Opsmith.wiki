# Installation

Opsmith needs a Linux server (Rocky, Alma or RHEL 9 are tested), 1 CPU and 1 GB RAM for a few hundred hosts, and network access to the machines you manage.

## Rocky, Alma or RHEL 9
```bash
unzip opsmith.zip && cd opsmith      # or: git clone https://github.com/venkatasaimanduva94/Opsmith.git && cd Opsmith
sudo ./install.sh
```
The script installs to `/opt/opsmith`, creates the `opsmith` service, and prints the address and a generated admin password.

Options:
```bash
PORT=9000 ADMIN_PASSWORD='YourPassword' WITH_KERBEROS=no sudo -E ./install.sh
```

Useful commands:
```bash
systemctl status opsmith
systemctl restart opsmith
journalctl -u opsmith -f
```
Settings file: `/etc/opsmith.env`. Data: `/opt/opsmith/data`.

## Docker
```bash
docker run -d --name opsmith -p 8080:8080 -v opsmith-data:/data --restart unless-stopped venkatasaimanduva/opsmith:3.2.0
docker logs opsmith        # shows the first admin password
```
Or with compose from the repo:
```bash
docker compose up -d --build
docker compose logs
```
Set `OPSMITH_SECURE_COOKIE=1` when it is behind HTTPS and `ADMIN_PASSWORD` to choose the first password.

## HTTPS
```bash
sudo ./enable-https.sh 8443                          # self-signed certificate
sudo CERT=/path/cert.pem KEY=/path/key.pem ./enable-https.sh 8443
```
Then browse to `https://<server>:8443`.

## Try it locally (no install)
```bash
python3 -m venv venv && . venv/bin/activate
pip install -r requirements.txt
python app.py adduser admin --password 'ChangeMe123' --role admin
python app.py run --port 8080
```

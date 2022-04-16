# Install

Install Linux (In this case Ubuntu 20.04 Desktop) on a computer.

Setup the computer with a static IP in the 220 VLAN, add a DNS record, and configure IPA login. Here are pages for [[static IPs]] and [[setting up an IPA client]]. Add the cifadmin account with the password stored in the password manager.

Once the printer is plugged in over USB, it should auto connect. If not, add the printers.

Install ssh, git, and pip:

```bash
sudo apt install ssh git python3-pip
```

Change to the root user: `sudo -i`

Create a folder in `/home` called print-server

Clone the Github repo for the print server into the print-server folder:
```bash
git clone https://github.com/joshua-coppola/print-server
```

Add the python libraries:
```bash
pip install streamlit
pip install --update protobuf
```

Create a systemd service to start the process
```bash
sudo nano /etc/systemd/system/print-server.service
```
```
[Unit]
Description=Print server
Wants=network.target

[Service]
Type=simple
WorkingDirectory=/home/print-server/print-server
ExecStart=/usr/local/bin/streamlit run main.py --theme.base light --server.port 80

[Install]
WantedBy=multi-user.target
```
```bash
systemctl start print-server
```
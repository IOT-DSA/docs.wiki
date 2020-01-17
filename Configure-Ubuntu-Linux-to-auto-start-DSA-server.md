This instruction assumes that your Ubuntu Linux is using **systemd** service to manage applications.

### 1. Create a system service for DSA
```bash
sudo nano /etc/systemd/system/dsa.service
```

### 2. Copy and paste the following script into this file.
```ini
[Unit]
Description=DSA
After=syslog.target network.target

[Service]
LimitNOFILE=65535
Type=forking
ExecStart=/opt/dsa/dsa-server/bin/daemon.sh start
ExecReload=/opt/dsa/dsa-server/bin/daemon.sh restart
ExecStop=/opt/dsa/dsa-server/bin/daemon.sh stop

[Install]
WantedBy=multi-user.target
``` 
**/opt/dsa/dsa-server** is where you installed the DSA server.
Save the file and continue.

### 3. Enable auto-start
```bash
sudo systemctl enable dsa
```
### 4. Start DSA service
```bash
sudo service dsa start
```
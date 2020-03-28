```
[Unit]
Description=My Python Script
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/pi/scripts/my_script.py

[Install]
WantedBy=multi-user.target
```
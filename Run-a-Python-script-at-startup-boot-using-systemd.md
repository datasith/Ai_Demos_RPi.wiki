When using a Raspberry Pi, this often comes up. For running a python script at startup (during boot) in Raspbian, follow these instructions.

* Create a file using your favorite text editor (in my case, I'll use Vim):

`sudo vi /lib/systemd/system/my_script.service`

* Add the following contents to it:

```
[Unit]
Description=My Python Script
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/pi/scripts/my_script.py > /home/pi/my_script.log 2>&1

[Install]
WantedBy=multi-user.target
```

* Reload the daemon:

`sudo systemctl daemon-reload`

* Enable the service to run on startup:

```
sudo systemctl enable dummy.service
sudo systemctl start dummy.service
```

* Reboot the system, and you're good to go. HTH!

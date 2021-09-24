* https://mikewilliamson.wordpress.com/2015/08/26/running-a-rails-app-with-systemd-and-liking-it/
* https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs

```
vi /etc/systemd/system/niga.service
```

```
[Unit]
Description=MyApp
Requires=network.target

[Service]
Type=simple
User=vagrant
Group=vagrant
WorkingDirectory=/home/vagrant/repos/foodora
ExecStart=/bin/bash -lc 'rails s -b0'
TimeoutSec=30
RestartSec=15s
Restart=always

[Install]
WantedBy=multi-user.target
```

```
systemctl daemon-reload
systemctl status niga.service
systemctl enable niga.service
systemctl start niga.service
```

## check logs, issues

```
sudo journalctl -u niga.service
```

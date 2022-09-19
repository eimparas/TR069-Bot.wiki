**Installation Instructions for the ModemBot**

Instructions TBA , 
Services used: 
` /etc/systemd/system/ModemBot.service`
```
[Unit]
Description=Modem Discord bot
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=vaggelis
Group=vaggelis
WorkingDirectory=/bot/TR069-Bot
ExecStart=/usr/bin/python3 /bot/TR069-Bot/modemBot.py

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/ModemInfluxDBFeeder.service`
```
[Unit]
Description=Script to populate InfluxDB with modem stats
Wants=ModemInfluxDBFeeder.service

[Service]
Type=oneshot
User=vaggelis
Group=vaggelis
WorkingDirectory=/bot/
ExecStart=/usr/bin/python3 /bot/routerStatsInfluxDB.py

[Install]
WantedBy=multi-user.target
```
`/etc/systemd/system/ModemInfluxDBFeeder.timer`
```
[Unit]
Description=Timer for InfluxDB Feeder service
Requires=ModemInfluxDBFeeder.service

[Timer]
Unit=ModemInfluxDBFeeder.service
OnCalendar=*:0/5

[Install]
WantedBy=timers.target
```

More info TBA
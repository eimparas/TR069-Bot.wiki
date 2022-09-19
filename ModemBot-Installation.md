**Installation Instructions for the ModemBot**


This bot , uses a seconady internet conenction (this could be a ADSL line , a cellular connection , even starlink) to comunicate back to discord's servers Then we perform some Vlan Tagging within our infastracture , to connect the 3 networs to the computer that will run this bot. 

I chose to run it on a LattePanda i had laying around, you could run it on a raspberryPi or on any machine that can run python , influx DB have a ethernet port and be vlan-Aware.

The connection diagram used is the following: 

![Network Diagram](https://github.com/finos2/TR069-Bot/blob/main/IMG/network_Diagram.jpg?raw=true)

The lattePanda in this case "sees" 3 Vlans, 
* Vlan0 that carys the secondary internet connection from the backupISP 
* Vlan1 Connects the lattePanda to The modem , creating a connection `eth0.1` that gets an IP address from the Technicolor's DHCP server. 
* Vlan2 Connects  the lattePanda to the main network ,creating a connection `eth0.2` that gets an IP address from the PFsense's DHCP server. Allowing us to connect the grafana instance runing on my lan , to the influxDB runing on the latte.

# lattePanda preperation 
On the lattePanda's root create a folder named bot 
```
sudo mkdir bot
```
place on this folder the contents of `ModemBot` folder 

## ModemBot Service 

create a text file at the path 

` /etc/systemd/system/ModemBot.service`

then paste the following 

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
# InfluxDB 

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
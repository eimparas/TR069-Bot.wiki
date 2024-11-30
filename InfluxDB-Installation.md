# Installation Instructions for Grafana Modem Dashboard
This guide provides step-by-step instructions to prepare a Debian (or Debian-based) system to host the Grafana Modem Dashboard.

---

## Step 0: Installation Prerequisites

Ensure the following are in place:

1. **Updated System**:
   ```bash
   sudo apt update && sudo apt upgrade
   ```
2. **Python3**:
   ```bash
   sudo apt install python3
   ```
3. **Pip**:
   ```bash
   sudo apt install python3-pip
   ```
4. **Docker Engine**:  
   Follow [these instructions](https://docs.docker.com/engine/install/debian/) to install Docker.
5. **Docker Compose Plugin**:
   ```bash
   sudo apt-get install docker-compose-plugin
   ```
   Alternatively, you can use [Portainer](https://docs.portainer.io/start/install/server/docker/linux).


## Step 0.1: Install Python Dependencies

The script requires several Python libraries. Use the following steps to install them:

1. **Install required libraries**:  
   Create a `requirements.txt` file with the following content:
   ```plaintext
   influxdb-client
   paramiko
   beautifulsoup4
   requests
   nextcord
   toml
   ```

2. **Install dependencies using pip**:
   ```bash
   pip3 install -r requirements.txt
   ```
   This command ensures all required dependencies are installed.
 


## Step 1: Install & Setup InfluxDBv2 on Docker

1. **Create a Docker Compose File**:  
   Save the following content as `influxdb.yaml`:
   ```yaml
   version: "2.1"
   services:
     InfluxDB:
       image: influxdb:latest
       container_name: influxdb
       environment:
         - PUID=998
         - PGID=100
         - TZ=Europe/Athens
       volumes:
         - {VolumeMountPoint}/data:/var/lib/influxdb2
         - {VolumeMountPoint}/config:/etc/influxdb2
       ports:
         - 8086:8086
       restart: unless-stopped
   ```
   Replace `{VolumeMountPoint}` with your preferred directory for data storage.

2. **Run the InfluxDB Container**:
   ```bash
   docker-compose -f influxdb.yaml up -d
   ```

---

## Step 2: Create a Bucket Named `modem`

1. Open the InfluxDB web interface (`http://<server-ip>:8086`).
2. Navigate to **Data (Load Data) > Buckets**.
3. Click **Create Bucket** and name it `modem`.
4. Choose data retention:
   - `Never`: Retain data indefinitely (not recommended).
   - `Older than`: Define a specific retention period.
5. Click **Create**.

For detailed steps, refer to [the official documentation](https://docs.influxdata.com/influxdb/cloud/organizations/buckets/create-bucket/).

---

## Step 3: Obtain an API Key

1. Navigate to the **API Tokens** management page.
2. Click **Generate API Token** and select **All Access API Token**.
3. Copy the token and store it securely.  
   > ⚠️ You cannot retrieve the token again if lost.

At this stage, you should have:
- The **organization name** (set during Step 1).
- The **bucket name** (`modem` from Step 2).
- The **API token** (from this step).

---

## Step 4: Configure the InfluxDB Feeder

### Place the Script
1. Copy the contents of the `Grafana Dashboard` folder from the repository into `/bot`.

### Edit Configuration
1. Edit the provided `config.cfg.sample` file:
   - Under `[Database_Config]`, enter your InfluxDB token, organization, and bucket details.
   - Populate `[Modem_config]` with your modem details:
     - **`CpeModel`** can be `technicolor`, `zteh267a`, or `openwrt`.

2. Save the file as `config.cfg`.

### Test the Configuration
Run the feeder script:
```bash
python3 /bot/InfluxdbFeeder.py
```
If successful, you’ll see:
```
Influx database got successfully updated!
```

---

## Step 5: Setup Systemd for Automation

### Create the Service File
1. Create `/etc/systemd/system/ModemInfluxDBFeeder.service`:
   ```ini
   [Unit]
   Description=Script to populate InfluxDB with modem stats
   Wants=ModemInfluxDBFeeder.service

   [Service]
   Type=oneshot
   User={Username}
   Group={Username}
   WorkingDirectory=/bot/
   ExecStart=/usr/bin/python3 /bot/InfluxdbFeeder.py

   [Install]
   WantedBy=multi-user.target
   ```
   Replace `{Username}` with the user who owns the `/bot` directory.

### Create the Timer File
2. Create `/etc/systemd/system/ModemInfluxDBFeeder.timer`:
   ```ini
   [Unit]
   Description=Timer for InfluxDB Feeder service
   Requires=ModemInfluxDBFeeder.service

   [Timer]
   Unit=ModemInfluxDBFeeder.service
   OnCalendar=*:0/5

   [Install]
   WantedBy=timers.target
   ```
   - The `OnCalendar=*:0/5` setting runs the feeder every 5 minutes. Adjust as needed.

### Enable and Start the Service
3. Reload systemd to apply changes:
   ```bash
   sudo systemctl daemon-reload
   ```
4. Enable and start the timer:
   ```bash
   sudo systemctl enable ModemInfluxDBFeeder.timer
   sudo systemctl start ModemInfluxDBFeeder.timer
   ```
5. Verify the timer is active:
   ```bash
   systemctl list-timers | grep ModemInfluxDBFeeder
   ```

---

### Final Notes
- Monitor InfluxDB storage size; large databases can degrade performance.
- Customize polling intervals based on your use case.

By following these steps, your Grafana Modem Dashboard should be set up and running efficiently.
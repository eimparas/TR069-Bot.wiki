> Instalation instructions for Grafana modem dashboard.
> Documentation and a step-by-step guide on how to prepare a debian/debian like machine to host this dashboard
# Step 0: Installation prerequisites
	
*  fully updated system `sudo apt update && sudo apt upgrade`
* `python3` on the system `sudo apt install python3`
* `pip` on the system `sudo apt install pip`
*  Docker engine installed and runing on the machine (Debian instructions [here](https://docs.docker.com/engine/install/debian/))
* install Compose plugin `sudo apt-get install docker-compose-plugin` or use [portainer](https://docs.portainer.io/start/install/server/docker/linux)

# Step 1:  Install & setup InfluxDBv2 on Docker

Use the following Docker-Compose:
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
      - {VolumeMountPoint}:/root/.influxdb2
    ports:
      - 8086:8086
    restart: unless-stopped
```
Replace `{VolumeMountPoint}` with the location on your machine that you want to mount the container's data, that the DB will live . 

to run it , copy the above to a file named `influxdb.yaml` and run 

```
docker-compose -f influxdb.yaml up
```

or use portainer & stacks. 

On a browser tab open `https://{DockerHostIP}:8086`
to enter InfluxDB Web UI and follow setup instructions. 



# Step 2: create a bucket named `modem`


1. In the navigation menu on the left, select`Data (Load Data) > Buckets`.

2. Click  `Create Bucket` in the upper right.

3. Enter `modem` as a name for the bucket.

4. Select when to Delete Data:

    `Never` to retain data forever.
    
    `Older than` to choose a specific retention period.

Click *Create* to create the bucket.

More info about the bucket creation prosses [here](https://docs.influxdata.com/influxdb/cloud/organizations/buckets/create-bucket/)

# Step 3: Obtain API key 

> For ease of setup we will create an all-access token . if you want a token specific for the bucket created at [Step 2](#step-2-create-a-bucket-named-modem), its beyond the scope of this guide and you should consult the official documentation . 

1. From the `API Tokens` management page, click the  `GENERATE API TOKEN button`.

    Select `All Access API Token`.

2. Copy the token , and store it to a safe place. 

You wont be able to view it again and you will have to re-create it should you lose it ... 

You should now have the values :
The organisation , Set at [Step 1](#step-1-install--setup-influxdbv2-on-docker). 
`Token` , created on [Step 3](#step-3-obtain-api-key). A Bucket  created on [Step 2](#step-2-create-a-bucket-named-modem) and its name. 

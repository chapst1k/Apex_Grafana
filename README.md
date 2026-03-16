Reef Tank Monitoring with Grafana, Telegraf, and Neptune Apex

This project collects and visualizes data from a Neptune Apex aquarium controller using Telegraf, InfluxDB, and Grafana.

The goal is to make it easy to monitor critical reef tank parameters like temperature and pH in real time and view historical trends in a clean dashboard.

The system polls the Apex controller’s XML status endpoint and sends that data into InfluxDB, where Grafana dashboards can visualize it.

What This Monitors

Currently the dashboard focuses on the most important reef stability metrics:

Temperature

pH

24-hour temperature swing

24-hour pH swing

Historical graphs for both values

Min / Max / Average values over 24 hours


The idea is to quickly answer questions like:

Is my temperature stable?

How large is my daily pH swing?

Did anything drift overnight?

Are parameters trending in the wrong direction?


-----------------------------------------------------

Architecture

The stack looks like this:

Apex Controller
↓
Telegraf (polls XML endpoint)
↓
InfluxDB (time-series storage)
↓
Grafana (dashboard + visualization)

Data flow:

Apex status.xml
     │
     ▼
Telegraf input plugin
     │
     ▼
InfluxDB bucket
     │
     ▼
Grafana dashboard

-------------------------------------------
Requirements

You will need:

Neptune Apex controller

InfluxDB 2.x

Grafana

Telegraf

Network access to the Apex controller

Example Apex endpoint used by this project:

http://apex.local/cgi-bin/status.xml
Telegraf Configuration

The system uses the Telegraf Neptune Apex input plugin.

----------------------------------------------------------

Example configuration:

[[inputs.neptune_apex]]
  servers = ["http://apex.local"]

Output to InfluxDB:

[[outputs.influxdb_v2]]
  urls = ["http://influxdb:8086"]
  token = "YOUR_TOKEN"
  organization = "YOUR_ORG"
  bucket = "fragtank"

Once Telegraf starts, data will begin flowing into the bucket.
----------------------------------------------------------------------

Grafana Dashboard

The repository includes a dashboard JSON that visualizes:

Current temperature

Current pH

Temperature history

pH history

Daily swing values

24-hour statistics

To import:

Open Grafana

Go to Dashboards

Click Import

Upload the JSON file

Select your InfluxDB datasource

Why This Exists

Most Apex dashboards focus on equipment state, but for reef tanks the most important signals are:

stability

trends

daily swings

This dashboard intentionally strips away most outlet data and focuses on tank health metrics instead.

Example Use Cases

Things this setup helps catch quickly:

Heater failures

Night pH crashes

Large temperature swings

Gradual drift over days

Unexpected parameter spikes

Future Improvements

Possible additions:

Alkalinity tracking

ORP monitoring

salinity monitoring

automated alerts

Prometheus exporter

multi-tank dashboards


Thanks to @chvvkumar for the telegraf config file.. 

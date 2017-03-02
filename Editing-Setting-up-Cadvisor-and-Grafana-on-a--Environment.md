## Notes before starting:
- this example runs through the cadvisor setup running on snowdon, but can be changed to any environment
- Adding a grafana app is **optional**, the dashboards and datasources can be added to any grafana instance, but having a local instance was nice for test purposes
- Each microservice needs a `label` section to its docker parameters section
- if using a JSON pretty print plugin you will want to disable it or use a private browser otherwise the JSON will be formatted without quotes

## Steps to get this running on the snowdon test machine:

**1.)** Create a `cadvisor` DB and user for influxdb. 

This can be done using the following POST requests with basic auth using the influxdb `influxAdmin` username credentials (can be done using postman):
```
create db:
https://influxdb.marathon.example.com/query?q=create database cadvisor

alter retention policy (24 hours with 8 hour shards):
https://influxdb/query?q=ALTER RETENTION POLICY 'autogen' ON 'cadvisor' DURATION 24h REPLICATION 1 SHARD DURATION 8h DEFAULT

create user:
https://influxdb.marathon.example.com/query?q=create user cadvisor with password 'cadvisor'

grant privledges:
https://influxdb.marathon.example.com/query?q=grant all on cadvisor to cadvisor
```

**NOTE:** Can be automatic if done during the creation of influxdb container

**2.)** Copy the cadvisor marathon json into the marathon UI of the test environment as a new app.

[cadvisor-marathon.json](files/cadvisor-marathon.json)

**Note:** The `storage_driver_host` value in the json needs to be updated to the proper test environments influxdb route (should be able to be done as environment variable when deploying).

Example: 
```
    "-storage_driver_host",
    "influxdb:8086",
```

**3.)** Copy the grafana marathon json into the Marathon UI for the test environment as a new app (**optional**, not needed if using a different grafana instance already)

[grafana-marathon.json](files/grafana-marathon.json)

**4.)** Go to the grafana instance URL on the test environment and add a new `cadvisor-snowdon` datasource.

Example url: https://grafana.marathon.example.com

**Note:** The default credentials are admin/admin and a datasource is added by clicking the sun icon in the upper left corner --> Data Sources --> + Add Data Source 

Image of example settings I used for the data source:
![image](files/dataSourceScreenShot.png)

**5.)** Then import a new dashboard
 
 Sun logo --> Dashboards --> Import --> paste the contents of [snowdon-grafana-dashboard.json](files/snowdon-grafana-dash.json) --> Load

**Note:** The json in the link relies on the DS being called `cadvisor-snowdon`. Change the `label` value under `__inputs` section to use your desired DB name and the `title` name at the bottom to change the dashboard title.

**Everything should now be set up, running, and being monitored!** 👍 

## TODO's: 
- [ ] enable monitoring alerts for when any of the statistics being monitored break the desired threshold
- [ ] ensure each microservice has a label key:
```
      "parameters": [
        {
          "key": "label",
          "value": "application=cadvisor"
        }
      ]
```

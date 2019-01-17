1. Connect to influx, create new db for metrics:
    1. `bosh -e prod -d concourse-metrics ssh influxdb`
    1. run influx shell at `/var/vcap/packages/influxdb/influx`
    1. `create database <your db name>`
1. Log in as Grafana admin (in LastPass), add datasource for your cluster:
    * Copy the settings from any of the existing sources, replacing the
      database name with the you created in the first step
1. Open 'Templating' submenu > 'Variables' tab on the 'Concourse' dashboard,
   click Edit and add your datasource name to the 'Instance name filter'
   field on the 'Data source options' section.
1. Save the 'Concourse' dashboard (with a note about your changes).
1. Configure your web node(s) so that `--influxdb-database` is the one you
   set in the first step, and `--influxdb-url`, `--influxdb-username`
   and `--influxdb-password` are consistent with the configuration used
   in the second step.
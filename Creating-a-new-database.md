1. In the wizard frontend, go to the _Client Overview_
2. Write the token of your db, e.g. `db-awesome-system` in the filter
3. Click on the plus before _Create an empty configuration for the token "db-awesome-system" instead?_
4. Edit the JSON of the new configuration, adding the base configuration (keep the "_ref" as is):
```
{
  "_rev": "...(keep this as is)...",
  "type": "file",
  "path": "/var/hta/awesome",
  "threads": 4,
  "metrics": {}
}
```
5. Deploy a [metricq-db-hta](https://github.com/metricq/metricq-db-hta) on any system with access to the provided "path" and the MetricQ network using the given token, e.g. `db-awesome-system`.
6. Start your instance

Now you can use it as is, just add metrics to store in the wizard.
## Find resources that appear to be stuck checking

```sql
select r.pipeline_id, p.name, r.id, r.name, r.resource_config_id, r.last_checked, extract(epoch from now() - r.last_checked)/60 as time_stuck from resources r inner join pipelines p on p.id = pipeline_id and not p.paused where active and not r.paused and now() - last_checked > '5 minutes' and check_error is null order by last_checked;
```

## Useful links
Couple of useful scripts: https://github.com/pivotal-cf/wings.pivotal.io
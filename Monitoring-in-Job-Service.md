# **Prometheus and Grafana Monitoring**: 

#### We have enabled Monitoring for Job Service, The following are the metrics:

| Metric Name | description |
| --- | --- |
| schedule_job | Whenever a job is scheduled/running it will be logged here as (JobName, Status)|
| delete_job | Whenever a job gets deleted it will be logged in this metric |
| update_job | Whenever update_job API is called the (JobName, status, message) is logged here | 
| get_counter_requests_seconds_count | (outcome, status, exception) counts of All APIs will be logged here |

In general, there is no such API/Service for delete_job, but whenever a job gets updated, it will first delete the existing job which might be scheduled and schedule the new job.


#### For example, The query Inspectors used for the schedule_job metrics in the stage environment:
```
floor(sum without(appName)(increase(schedule_job_total{​AppName=~"JobmanagerService-Stage.*"}​[3m])))
[3m]    -> Defines the duration of a bar in the histogram
floor() -> converts decimal count to Integer
```

### Individual occurrences of metrics:

#### schedule_job_total
```
1) When the job service is started initially, all active jobs will be scheduled with status as SCHEDULED and will be logged.
2) And at the scheduled time based on cron_expression, the Job status will be changed to RUNNING and will be logged.
3) After that new Job will be scheduled for the next cron time with status as SCHEDULED and will be logged.
```

#### update_job_total
```
When we hit the update_job API, the Jobname, status, and message(success/error) will be logged either in case of success/failure.
```

#### delete_job_total
```
When the job is updated Successfully then the old job will get deleted and delete_job will be logged
```

#### get_counter_requests_seconds_count
```
This will get called whenever an API is configured with get.counter.requests, In this status outcome and Exception if any will be logged
```
 
# **API to Update Job**:  

EndPoint:  */job_service/v1/jobs*   
Method: **PUT**
Header:
|Name| Value | description |
| --- | --- | --- |
|content-type| application/json | content_type |
|request_id| unique UUID | request id to track the request |
|api_key| 64 bit String | update_job API Key of respective Environment |

### **BODY**:
| Name | type | required | description |
| --- | --- | --- | --- |
| $.job_name | String | required | Job Name that needs to be updated |
| $.active | boolean | optional | boolean to make job active/inactive |
| $.cron_expression | String | optional | cron expression value for scheduling the job |

```
JSON Structure:  
{
    job_name: Job Name for which we need to update,
    active: boolean to make job active,
    cron_expression: cron expression value for scheduling the job,
}
```

Example:  
```
{
  "job_name": "ElasticSearchArticlesMigrationJob",
  "active": true,
  "cron_expression": "0 0/10 * 1/1 * ? *"
}
```

### **Response**:   
**Header**:   
|Name| Value | description |
| --- | --- | --- |
|content-type| application/json | content_type |

### **Body**:
Response Code: 200  
|Name| type | description |
| --- | --- | --- |
| status | String | success |
| message | String | Updated the Job {job_name} successfully with active: {active} and cron_expression: {cron_expression} |

**Example in case of success** :  
{
    "message": "Updated the Job ElasticSearchArticlesMigrationJob successfully with active: true and cron_expression: 0 0/10 * 1/1 * ? *"
}

**Other Success scenarios**:
|S.No| Description | Message |
| --- | --- | --- |
| 1 | No optional parameters passed(active/cron_expression) | No Job Updation performed as no parameters passed. The current values for {job_name} are active: {active} and cron_expression: {cron_expression} |
| 2 | Values passed are already same currently  | Job {job_name} is currently running with given parameters active: {active} and cron_expression: {cron_expression}, No updation required. |

Response Code: 4**
|Name| type | description |
| --- | --- | --- |
| status | String | failure |
| message | String | Failed to update the Job {job_name} with Exception: {exception_message} |  

**Failure scenarios**:
|S.No| Description | code | Message |
| --- | --- | --- | --- |
| 1 | JobName doesn’t exist | 404 | Job {job_name} not found. |
| 2 | JobName == TrackJobUpdates  | 406 | Not allowed to update {job_name} Job |
| 3 | "active" parameter is not a boolean  | 400 | active parameter should be a boolean |
| 4 | Cron expressed is not valid  | 400 | Invalid Cron Expression |
| 5 | Cron Interval is less than equal 30 mins  | 406 | Cron Interval must be greater than 30 mins |


**Example in case of failure** :  
{
    "message": "Failed to update the Job ElasticSearchArticlesMigrationJob with Exception: Invalid Cron Expression"
}

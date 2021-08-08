# **API to get Jobs List**:  

EndPoint:  */job_service/v1/jobs*   
Method: **GET**
Header:
|Name| Value | description |
| --- | --- | --- |
|content-type| application/json | content_type |
|request_id| unique UUID | request id to track the request |
|api_key| 64 bit String | get_job API Key of respective Environment |

### **BODY**:
| Name | type | required | description |
| --- | --- | --- | --- |
| $.active | boolean | optional | boolean to fetch active/inactive jobs |
| $.cron_expression | String | optional | returns all jobs with this cron_expression |

```
JSON Structure:  
{
    active: boolean to fetch active/inactive jobs,
    cron_expression: returns all jobs with this cron_expression,
}
```

Example:  
```
{
  "active": true,
  "cron_expression": "0 0/15 * 1/1 * ? *"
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
| name | String | name of the Job |
| active | boolean | Status of the Job |
| cron_expression | String | Cron Expression of the Job |
| description | String | Description of the Job |

**Example in case of success** :  
[
    {
        "name": "ElasticSearchGovtSchemeDeltaIndexingJob",
        "active": true,
        "cron_expression": "0 0/15 * 1/1 * ? *",
        "description": "Job to perform delta indexing migration of govt scheme"
    },
    {
        "name": "ElasticSearchArticlesMigrationJob",
        "active": true,
        "cron_expression": "0 0/15 * 1/1 * ? *",
        "description": "Job to perform one time migration of articles"
    }
]

**All scenarios**:
|S.No| Description | Response |
| --- | --- | --- |
| 1 | No optional parameters passed(active/cron_expression) | Returns all Jobs with name, active, cron_expression and description |
| 2 | Only active boolean parameter is passed  | Returns all active jobs if active = true and inactive jobs if active = false, with name, active, cron_expression and description |
| 3 | Only cron_expression is passed | Returns all Jobs with cron_expression = $.cron_expression |
| 4 | Both active parameter and cron_expression are passed | Returns (active jobs if active = true and inactive jobs if active = false) && (cron_expression = $.cron_expression) |


**Other Possible scenarios**:
|S.No| Description | Response |
| --- | --- | --- |
| 1 | We can Include another parameter called search_job | If we want to search for any Jobs which contain this search_job string, those jobs will be returned |

Response Code: 4**
|Name| type | description |
| --- | --- | --- |
| status | String | failure |
| message | String | Failed to update the Job {job_name} with Exception: {exception_message} |  

**Failure scenarios**:
|S.No| Description | code | Message |
| --- | --- | --- | --- |
| 1 | "active" parameter is not a boolean  | 400 | active parameter should be a boolean |
| 2 | Cron expressed is not valid  | 400 | Invalid Cron Expression |

**Example in case of failure** :  
{
    "message": "Failed to update the Job ElasticSearchArticlesMigrationJob with Exception: Invalid Cron Expression"
}
## Load test data

Create test data in the DB.

```
POST /rest/loader/load
```

BODY

```json
{
    "ehr": 1000,
    "healthcareFacilities":5,
    "bulkSize": 20000,
    "ehrsPerBatch": 100,
    "modes": ["MATRIX","LEGACY"]
}
```

Response
```
Status: 200 OK
```

## Manually resume interrupted run

Resumes the last run. If nothing is running it will start a new one with the last parameters.

```
POST /rest/loader/resume
```

BODY

```json
{}
```

Response
```
Status: 200 OK
```

## Get current status

Shows the current phase, whether a job is running and whether it was successful

```
GET /rest/loader/status
```

BODY

```json
{
    "done": true,
    "phase": "FINISHED",
    "success": true
}
```

Response
```
Status: 200 OK
```


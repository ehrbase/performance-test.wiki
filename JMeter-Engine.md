## Get status

Get the current status of the JMeter Enging (if it is running or not).

```
GET /rest/jmeter
```

Response
```
Status: 200 OK
```
```json
{
  "active": false
}
```

## Stop running test

Stop the current running test execution if any.

```
POST /rest/jmeter/stop
```

Query Parameters
Name | Description
---- | -----------
`immediate` | Boolean that tell whether stop is immediate or wait for current sample end. Default: `false`.


Response
```
Status: 204 No Content
```
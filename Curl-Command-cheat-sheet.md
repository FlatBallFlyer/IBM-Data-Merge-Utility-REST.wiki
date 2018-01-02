# Sample curl commands

## Delete a group of templates
```
curl -X DELETE localhost:9090/idmu/Group/groupName 
```

## Load a group of templates
```
curl -X POST -d @yourtemplates.json localhost:8090/idmu/Group 
```

## Update a group of templates
```
curl -X PUT -d @yourtemplates.json localhost:8090/idmu/Group 
```

## Merge a template
```
curl -X GET -d @somePayload.txt localhost:9080/idmu/Merge/someTemplate?someParameters
```


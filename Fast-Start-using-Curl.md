## Step1: Install Docker [Instructions Here](https://www.docker.com/community-edition#/download)
## Step2: Get a Json Template Editor 
Until we have a Web-UI for viewing and editing templates you will need to use a desktop JSON editor.You can use what ever editor you like, for Mac I like [Power JSON Editor](https://tickplant.com) 
I'm still looking for recommendations on a Windows JSON Editor []()

## Step3: Run the IDMU Docker Container
```
docker run -d -p 9080:9080 -p 9443:9443 --name idmu flatballflyer/idmu:latest
```
## Step4: Get the Intro Templates and Open with JSON Editor
You can review the templates as you work through the examples below.
```
curl localhost:9080/idmu/Group/intro -o intro.json
```
## Step5: Get Template Options and Open with JSON Editor
This JSON will contain valid values for the "if" options of Directives. For a more detailed explanation
of the options, see the [Directives section of the User Guide](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#directives)
```
curl localhost:9080/idmu/Config -o config.json
```
## Step6: Merge the Templates and review output
### Replace Example
Uses a replace directive to replace tags from the request parameters
```
curl localhost:9080/idmu/Merge/intro.replace.html?NAME=Mike
```
### Insert Example
Inserts a sub-template for each value of the "list" parameter
```
curl 'localhost:9080/idmu/Merge/intro.insert.html?list=one&list=two&list=three'
```
### Parse Example
Parses the JSON object from the request payload and add replace values from that object
```
curl -X GET -d '{"name":"Mike","home":"Asheville"}' localhost:9080/idmu/Merge/intro.parse.html
```
### Enrich Example
Get a list of Template Groups using the idmu/Group api and show the list.
```
curl localhost:9080/idmu/Merge/intro.enrich.html
```
### Save Example
Get the intro templates using the idmu/Group API and parse each template into it's on JSON in a tar archive.
```
curl -o archive.tar localhost:9080/idmu/Merge/intro.save.html
```
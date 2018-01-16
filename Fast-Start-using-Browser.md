## Step1: Install Docker [Instructions Here](https://www.docker.com/community-edition#/download)
## Step2: Get a Json Template Editor 
Until we have a Web-UI for viewing and editing templates you will need to use a desktop JSON editor. You can use what ever editor you like, for Mac I like [Power JSON Editor](https://tickplant.com) 
I'm still looking for recommendations on a Windows JSON Editor []()

## Step3: Run the IDMU Docker Container
```
docker run -d -p 9080:9080 -p 9443:9443 --name idmu flatballflyer/idmu:latest
```
## Step4: Get the Intro Templates and Open with JSON Editor
You can review the templates as you work through the examples. Use the curl command to get the templates
```
curl localhost:9080/idmu/Group/intro -o intro.json
```
## Step5: Get Template Options and Open with JSON Editor
This JSON will contain valid values for the "if" options of Directives. Use this curl command to get the Options
```
curl localhost:9080/idmu/Config -o config.json
```
## Step6: Merge the Templates and review output
Inspect the hyperlinks below to see the template that is used. Template Names are provided as the URL in the form of "Group.Template.Variant" - In the examples below are all intro.XXX.html. Review the template content, and directive, and click the link to execute the merge and see the output.

### Replace Example
[Uses a replace directive to replace tags from the request parameters](http://localhost:9080/idmu/Merge/intro.replace.html?NAME=Mike)

### Insert Example
[Inserts a sub-template for each value of the "list" parameter](http://localhost:9080/idmu/Merge/intro.insert.html?list=one&list=two&list=three)

### Parse Example
Parse the JSON object from the request payload and add replace values from that object

Requires a JavaScript Example - sorry this is still a curl example
```
curl -X GET -d '{"name":"Mike","home":"Asheville"}' localhost:9080/idmu/Merge/intro.parse.html
```
### Enrich Example
[Get a list of Template Groups using the idmu/Group api and show the list.](http://localhost:9080/idmu/Merge/intro.enrich.html)

### Save Example
[Get the intro templates using the idmu/Group API and parse each template into it's on JSON in a tar archive.](http://localhost:9080/idmu/Merge/intro.save.html)
## Step1: Install Docker [Instructions Here](https://www.docker.com/community-edition#/download)
## Step2: Get a Json Template Editor 
You can use what ever editor you like, for Mac I like [Power JSON Editor](https://tickplant.com) 
I'm still looking for recommendations on a Windows JSON Editor []()

## Step3: Run the IDMU Docker Container
```
docker run -d -p 9080:9080 -p 9443:9443 --name idmu flatballflyer/idmu:4.0.0.Beta2
```
## Step4: Get the Intro Templates and Open with JSON Editor
```
curl localhost:9080/idmu/Group/intro -o intro.json
```
## Step5: Get Template Options and Open with JSON Editor
This JSON will contain valid values for the "if" options of Directives
```
curl localhost:9080/idmu/Config -o config.json
```
## Step6: Merge the Templates to see the output
### Replace Example
```
curl localhost:9080/idmu/Merge/intro.replace.html?NAME=Mike
```
### Insert Example
```
curl 'localhost:9080/idmu/Merge/intro.insert.html?list=one&list=two&list=three'
```
### Parse Example
```
curl -X GET -d '{"name":"Mike","home":"Asheville"}' localhost:9080/idmu/Merge/intro.parse.html
```
### Enrich Example
```
curl localhost:9080/idmu/Merge/intro.enrich.html
```
### Save Example
```
curl localhost:9080/idmu/Merge/intro.save.html?idmuArchiveName=test
curl -O localhost:9080/idmu/Archive/test.tar
```

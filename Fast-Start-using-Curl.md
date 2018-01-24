## Step1: Install Prerequisites 
- Docker [Instructions Here](https://www.docker.com/community-edition#/download)
- curl - this is built-in on Mac and Linux, for windows [Download Here](http://www.curl.com/release/2015/20151113.html)

## Step2: Get a Json Template Editor 
Until we have a Web-UI for viewing and editing templates you will need to use a desktop JSON editor.You can use what ever editor you like, for Mac I like [Power JSON Editor](https://tickplant.com) 
I'm still looking for recommendations on a Windows JSON Editor []()

## Step3: Run the IDMU Docker Container
```
docker pull flatballflyer/idmu:latest
docker run -d -p 9080:8080 --name idmu flatballflyer/idmu:latest
```
## Step4: Get the Intro Templates and Open with JSON Editor
You can review the templates as you work through the examples below.
```
curl localhost:9080/idmu/Group/intro -o intro.json
```
or [click here](http://localhost:9080/idmu/Group/intro) to download the file.

## Step5: Get Template Options and Open with JSON Editor
This JSON will contain valid values for the "if" options of Directives. For a more detailed explanation
of the options, see the [Directives section of the User Guide](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#directives)
```
curl localhost:9080/idmu/Config -o config.json
```
or [click here](http://localhost:9080/idmu/Config) to download the file.

## Step6: Merge the Templates and review output
The intro templates are all simple HTML templates that demonstrate each of the 5 directive types. You can use the curl command line tool to see the output, or click the link to see the output rendered in your browser. You might want to right-click and "Open in new Tab" so that you don't loose your place.

### Replace Example
The template intro.replace.html has this content:
```
<html>
	<head>
	</head>
	<body>
		<h1>IDMU Introduction</h1>
		<p>A Simple Template with a Replace Directive</p>
		<p>Hello {NAME}</p>
	</body>
</html>
```
and a [Replace directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#replace) to replace tags from idmuParameters. To merge this template use this command:
```
curl localhost:9080/idmu/Merge/intro.replace.html?NAME=Mike
```
or [click here](http://localhost:9080/idmu/Merge/intro.replace.html?NAME=Mike)

### Insert Example
The template intro.insert.html has this content:
```
<html>
	<head>
	</head>
	<body>
		<h1>IDMU Introduction</h1>
		<p>A Simple Template with a Insert Directive</p>
		<p>The List</p>
		<ul>{bookmark="batch" group="intro" template="twoSub"}
		</ul>
	</body>
</html>
```
and a [Insert Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#insert) that inserts from the idmuParameters-list data. 
The Sub-Template intro.twoSub. has this Content:
```

			<li>{idmuContext}</li>
```
and a [Replace Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#replace) that replaces from the idmuContext value. To merge this template use this command:
```
curl 'localhost:9080/idmu/Merge/intro.insert.html?list=one&list=two&list=three'
```
or [click here](http://localhost:9080/idmu/Merge/intro.insert.html?list=one&list=two&list=three)


### Parse Example
The template intro.parse.html has this content:
```
<html>
	<head>
	</head>
	<body>
		<h1>IDMU Introduction</h1>
		<p>A Simple Template with a Parse and Replace Directive</p>
		<p>Hello {name} from {home}</p>
	</body>
</html>
```
and a [Parse Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#parse) that parses idmuPayload, and a [Replace Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#replace) that uses that parsed data. To merge this template use this command:
```
curl -X GET -d '{"name":"Mike","home":"Asheville"}' localhost:9080/idmu/Merge/intro.parse.html
```

### Enrich Example
The intro.enrich.html template has this content
```
<html>
	<head>
	</head>
	<body>
		<h1>IDMU Introduction</h1>
		<p>A Simple Template with a Enrich Directive</p>
		<p>The List</p>
		<ul>{bookmark="batch" group="intro" template="twoSub"}
		</ul>
	</body>
</html>
```
and an [Enrich Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#enrich) that uses the [Rest Provider](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#default-providers) to get a List of Template Groups using localhost:9080/idmu/Group followed by an [Insert Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#enrich) that inserts the same sub-template from the Insert example above. To merge this template, use this command:
```
curl localhost:9080/idmu/Merge/intro.enrich.html
```
or [click here](http://localhost:9080/idmu/Merge/intro.enrich.html)

### Save Example
The intro.save.html template has this content
```
<html>
	<head>
	</head>
	<body>
		<h1>IDMU Introduction</h1>
		<p>A Simple Template that creates an Archive</p>
		<p>The List</p>
		<ul>{bookmark="save" group="intro" template="save"}
		</ul>
	</body>
</html>
```
with an [Enrich Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#enrich) that gets a list of templates using the idmu/Group api, and an [Insert Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#enrich) that inserts the intro.save. sub-template for each template in the list. The intro.save. template has this content:
```
{idmuContext}
```
with a [Replace Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#replace) that adds the context as a JSON string, and a [Save Directive](https://flatballflyer.github.io/IBM-Data-Merge-Utility/USERS_GUIDE#save) that writes the output to the output Archive. To merge this template and get the archive output run this command:

```
curl -o archive.tar localhost:9080/idmu/Merge/intro.save.html
```

or [click here](http://localhost:9080/idmu/Merge/intro.save.html)


---

### Fun With Word
For a fun example, we will use the intro.word. template, which simply has this content:
```
{idmuPayload parseFirst}
```
and a replace directive from idmuPayload and another from idmuParameters. Now to use this template, first create a word document with replace tags like {first} and {last} in the document. You can use whatever tags you like, but you should make sure they are not misspelled words, or formatted in any way. The best way to do this is to select the tags and choose "Edit-Clear-All Formats" from the word menu. Now save that document as a Word 2013 XML Format document and run this command. NOTE: This curl command provides parameters for the {first} and {last} tags, if you used different tags, make sure you pass a value for them in the curl parameters. 
```
curl -X GET -d @./inputDoc.xml 'localhost:9080/idmu/Merge/intro.word.?first=Mike&last=Storey' -o output.doc
```
Now when you open the output.doc with Word you should have the merged Word document.
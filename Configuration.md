### Global Configuration(config.json)

path : `./config.json`
```json
{
    "PORT"               : 8888,
    "TITLE"              : "API Document", 
    "LOGO_TITLE"         : "API Document",
    "SEARCH_ON"          : true, 
    "SUPPORT_LANG"       : ["shell", "python"],
    "API_DOC_PATH"       : "./document",
    "API_DOC_INDEX_PATH" : "index.json",
    "COPYRIGHT"          : "© 2014 plate", 
    "FAVICON"            : "favicon.ico",
    "CLIPBOARD"          : true,  
    "STATIC" : {
        "DIR" : "./plate_static",
        "HTML" : "index.html"
    }
}
```
|KEY                  |DESCRIPTION   |
|:--------------------|:--------------|
|PORT                 | Server Port  |
|TITLE                | <head><title>Title String</title></head>|
|LOGO_IMG             | Image path, Display at left top      |
|LOGO_TITLE           | Logo Title, Display at left top<br/> If you set **LOGO_IMG**, do not display LOGO_TITLE|
|SEARCH_ON            | true or false, if true available searching |
|SUPPORT_LANG         | List Type, Programming Language to display example tabs|
|API_DOC_PATH         | Directory Path include markdown API document files. |
|API_DOC_INDEX_PATH   | JSON format have Markdown file list.|
|COPYRIGHT            | copy right string   |
|FAVICON              | favicon file name in <code>/static/images</code>  |
|CLIPBOARD            | Display copy button below codes |
|STATIC               | Making Static HTML Section   |
|&nbsp;&nbsp;DIR      | Directory Path for saving static html.  |
|&nbsp;&nbsp;HTML     | Static html file name.   |


### Document Configuration(index.json)
 
path : ./document/index.json
```json
{
    "ORDER":
    [
        "Introduction.md",
        "Signup.md",
        "Signin.md", 
        "Notice.md"
    ]
}
```

TOC(Table of content) appears as written order. 

![plate](https://farm1.staticflickr.com/597/21701121331_01a93bcce4.jpg)

**If <code>index.json</code> path is not equal API document file(*.md) path, must write file path.**



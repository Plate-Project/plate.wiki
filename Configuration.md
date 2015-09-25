### config.json(configuration file)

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
    "COPYRIGHT"          : "© 2014 plate"
}
```
|KEY                  |DESCRIPTION   |
|---------------------|--------------|
|PORT                 | Server Port  |
|TITLE                | Title String |
|LOGO_TITLE           |              |
|SEARCH_ON            | true or false, if true available searching |
|SUPPORT_LANG         | List Type, Programming Language to display example tabs|
|API_DOC_PATH         | Directory Path include markdown API document files. |
|API_DOC_INDEX_PATH   | JSON format have Markdown file list.|
|COPYRIGHT            | copy right string   |

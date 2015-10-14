###Convert markdown to Static HTML###

By default, Plate show API Document written markdown format on web using python-flask. If use converting mode, you can make static html and then use by uploading another server or github.io([plate-project.github.io](http://plate-project.github.io/)) or local computer. To make static html, must set <code>DIR</code>, <code>HTML</code> at <code>STATIC</code> in ***config.json***.

```json
{
    "STATIC" : {
        "DIR" : "./plate_static",
        "HTML" : "index.html"
    }
}
```

After settings, use <code>-m convert</code>, converting markdown to specific html file at specific directory.

<img src="https://farm6.staticflickr.com/5790/21912260868_161aba10d1_o.png" style="float: center;"/>
<img src="https://farm1.staticflickr.com/754/22073972306_50bbd6f853_o.png" style="float: center;"/>
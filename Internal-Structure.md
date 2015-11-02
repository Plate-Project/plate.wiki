![](https://farm1.staticflickr.com/766/22723449391_5d8b94111a_o.png)

Internally, Plate have **3 steps**:
- [Get API Document](https://github.com/Plate-Project/plate/wiki/Internal-Structure/_edit#1-get-api-document)
- [Convert markdown to HTML](https://github.com/Plate-Project/plate/wiki/Internal-Structure/_edit#2-convert-markdown-to-html-)
- [Highlight code according to programming languages](https://github.com/Plate-Project/plate/wiki/Internal-Structure/_edit#3-highlight-code-according-to-programming-languages-)

***

<h3>1. Get API Document</h3>

- Read markdown from API Document based on markdown format using <code>API_DOC_PATH</code> and <code>API_DOC_INDEX_PATH</code> in <code> config.json</code>. 
- Sort by <code>index.json</code> of <code>API_DOC_INDEX_PATH</code>.

<h3>2. Convert markdown to HTML </h3>
- Convert markdown to HTML using [markdown python module](https://pypi.python.org/pypi/Markdown)
- Use markdown extensions : 
  - fence_codes : markdown code block to html pre tag 
  - tables : markdown table syntax to html table tag

```python
def conv_md2html(md_text):
    import markdown
    return markdown.markdown(md_text, extensions=["fenced_code", "tables"])
```

<h3>3. Highlight code according to programming languages </h3>
- Use [pygemnts](http://pygments.org/) for highlighting codes
- Support various programming languages and markup. 

```python

from pygments import highlight
from pygments.lexers import PythonLexer
from pygments.lexers import JavaLexer
from pygments.formatters import HtmlFormatter

highlighted = highlight(code, PythonLexer(), HtmlFormatter())
highlighted = highlight(code, JavaLexer(), HtmlFormatter())
```

### Support Python Version 
  - **Python, version 2.7**
  - **Python, version 3.4 or newer**

### Prerequisites
 
 - **requirements.txt** have all libraries for running plate

```
Flask==0.10.1
Jinja2==2.7.2
Markdown==2.6.2
Pygments==1.6
Werkzeug==0.9.4
tornado==3.2.2
watchdog==0.8.1
beautifulsoup4==4.3.2
```

``` 
pip install -r requirements.txt
```

 - If you install using `install.py`, automatically install all libraries. 


### Quick Start 

 1. Clone plate to your hard drive with `git clone https://github.com/Plate-Project/plate.git`
 2. `cd plate`
 4. Install your API document webpagse using `install.py`. 
 5. Start the server: `python plate.py`

    ```shell
    > git clone https://github.com/Plate-Project/plate.git
    > cd plate 
    > python install.py 
    ...
    Welcome plate v0.2
    Start your API Document system.
    
    Typing API document name :<Typing your project>
    what is API document name? is "<yout project>"
    
    Rename plate to  "<your project>" ...
    Complete. Enjoy developing.
    
    > cd ../<your project>
    > python plate.py
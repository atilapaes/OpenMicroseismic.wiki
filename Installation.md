# Topics in Python installation:

1) Go to python.org and download the latest version of Python 3.5.

2) Install Conda http://conda.pydata.org/docs/download.html
(Conda is a pack manager for Python. We can install tons of python packs using very simple Conda commands.)

Follow this instructions to finish Conda installation http://conda.pydata.org/docs/test-drive.html

3) Make sure you have installed all the following packs:
The command is "conda install packname"
In case conda cannot find the pack, try to find it in anaconda.org

* anaconda-client
* clyent
* cycler
* decorator
* flake8
* freetype
* future
* libgfortran
* libpng
* libxml2
* libxslt
* llvmlite
* lxml
* matplotlib
* mccabe
* mkl
* mpmath
* nose
* numba
* numpy
* obspy
* openssl
* pandas
* pep8
* pip
* proj.4
* pyflakes
* pyparsing
* pyproj
* pyqt
* python
* python-dateutil
* pytz
* pyyaml
* qt
* readline
* requests
* scipy
* setuptools
* sip
* six
* sqlalchemy
* sqlite
* sympy
* tk
* wheel
* xz
* yaml
* zlib
* django


4-1)Directories:<br />
`myproject/`<br />
 &#160;&#160;&#160;&#160;`manage.py`<br />
    &#160;&#160;&#160;&#160;&#160;&#160;&#160;`myproject/`<br />
        &#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;`__init__.py`<br />
        &#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;`settings.py`<br />
        &#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;`urls.py`<br />
        &#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;&#160;`wsgi.py`<br />

4-2) Runing Django Server:
Let’s verify your Django project works. Change into the outer _myproject_ directory, if you haven’t already, and run the following commands:

`$  python manage.py runserver`

You’ll see the following output on the command line:

_Performing system checks..._

_System check identified no issues (0 silenced)._

_You have unapplied migrations; your app may not work properly until they are applied._
_Run 'python manage.py migrate' to apply them._

_August 26, 2016 - 15:50:53_
_Django version 1.10, using settings 'myproject.settings'_
_Starting development server at http://127.0.0.1:8000/_
_Quit the server with CONTROL-C._


GO: http://127.0.0.1:8000/admin/ to start using the system.
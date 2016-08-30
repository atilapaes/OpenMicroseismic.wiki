# Topics in Python installation:

1) Go to python.org and download the latest version of Python 3.5.

2) Install Conda http://conda.pydata.org/docs/download.html
(Conda is a pack manager for Python. We can install tons of python packs using very simple Conda commands.)

Follow this instructions to finish Conda installation http://conda.pydata.org/docs/test-drive.html

3) Make sure you have installed all the following packs:
The command is "conda install packname"
In case conda cannot find the pack, try to find it in anaconda.org

anaconda-client
clyent
cycler
decorator
flake8
freetype
future
libgfortran
libpng
libxml2
libxslt
llvmlite
lxml
matplotlib
mccabe
mkl
mpmath
nose
numba
numpy
obspy
openssl
pandas
pep8
pip
proj.4
pyflakes
pyparsing
pyproj
pyqt
python
python-dateutil
pytz
pyyaml
qt
readline
requests
scipy
setuptools
sip
six
sqlalchemy
sqlite
sympy
tk
wheel
xz
yaml
zlib
django


4) Runing Django Server:
Let’s verify your Django project works. Change into the outer _project_ directory, if you haven’t already, and run the following commands:

$ python manage.py runserver

You’ll see the following output on the command line:

Performing system checks...

System check identified no issues (0 silenced).

You have unapplied migrations; your app may not work properly until they are applied.
Run 'python manage.py migrate' to apply them.

August 26, 2016 - 15:50:53
Django version 1.10, using settings 'project.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.


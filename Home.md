# Getting Started

```
<WinPython>
├── notebooks
├── scripts
    └── env.bat
    └── cmd.bat
	└── spyder.bat
└── settings
    └── winpython.ini
└── tools
└── python-3.4.3
    └── notebook_cookie_secret
```	

PYTHONHOME

PYTHONHOME: 	Alternate prefix directory (or prefix:exec_prefix). The default module search path uses prefix/lib
PYTHONSTARTUP: If this is the name of a readable file, the Python commands in that file are executed before the first prompt is displayed in interactive mode (no default).
PYTHONHOME


PyScripter
-- -------------------------------
PyScripter.ini : lookup under
a) Exe directory
b) %APPDATA% (environment varaible)
c) %APPDATA%\Pyscripter

Using PySCripter with Unregistered Python
```
SET PYTHONHOME=E:\PortablePython
PyScripter --PYTHON25 --PYTHONPATHDLL "E:\PortablePython" %1 %2 %3 %4 %5
```
The %PYTHONHOME% environment variable is not used by PyScripter directly but by Python to find the installed libraries.

:: <WinPython>\scripts
```
@echo off
env.bat
set WINPYDIR=%~dp0..\python-3.4.3
set WINPYVER=3.4.3.5
set HOME=%WINPYDIR%\..\settings
set WINPYARCH="WIN32"
if  "%WINPYDIR:~-5%"=="amd64" set WINPYARCH="WIN-AMD64"
```

--> WINPYDIR=T:\PortableApps\Python\WinPython-32bit-3.4.3.5\scripts\..\python-3.4.3
-->          T:\PortableApps\Python\WinPython-32bit-3.4.3.5\python-3.4.3


https://github.com/winpython/winpython/issues/351
```
@echo off
set WINPYDIR=C:\Program Files\WinPython-3.4.4.2\python-3.4.4.amd64
set WINPYVER=3.4.4.2
set HOME=%APPDATA%\WinPython\env3.4.4.2
set PATH=%WINPYDIR%\Lib\site-packages\PyQt4;%WINPYDIR%\;%WINPYDIR%\DLLs;%WINPYDIR%\Scripts;%WINPYDIR%\..\tools;%WINPYDIR%\..\tools\mingw32\bin;%PATH%
cd %WINPYDIR%\Scripts
spyder.exe %*

rem force default Qt kit for Spyder
set QT_API=pyqt
```


import sys
if "C:\\My_Python_Lib" not in sys.path:
    sys.path.append("C:\\My_Python_Lib")


# Run a script
```
"T:\PortableApps\Python\Portable Python 3.2.5.1\App\Python" -i "G:\SW Dev\Python\Projects\Hanoi\hanoi_gui.py"
```
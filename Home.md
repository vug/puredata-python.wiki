# Mac Setup

- Get 64-bit version (Intel/64bit) of Pure Data https://puredata.info/downloads/pure-data
- Extract `pd-0.48-1.mac.tar.gz`
- Copy app to Applications folder
- When run first time, it creates a folder in users: `/Users/ugur/Documents/Pd` and `externals` folder under it, for user patches and externals


# Windows Setup

## Install C Compiler, MinGW

- http://www.mingw.org/
  - http://www.mingw.org/wiki/Getting_Started
- Run `mingw-get-setup.exe`
- "Mark for installation" `mingw32-base`
  - It looks like for our purposes just this package is enough. I did not need `mingw-developer-tool` or `msys-base`
- Installation > Apply Changes > Apply
- After installation, type "environment variables" in "Cortana search bar" choose "edit environment variables for your account"
- In "User variables for USERNAME" section "Edit..." "Path"
- Add "c:\mingw\bin"
  - Now `gcc` should work from everywhere

## Get vanilla Pure Data

- https://puredata.info/
- get the latest zipped version
- Extract the zip

## Hello World external

Create external

- create a project folder
- copy [helloworld.c](https://github.com/pure-data/externals-howto/blob/master/example1/helloworld.c) from `pure-data/externals-howto` git repo
- copy `m_pd.h` from `pd/src`
- copy `pd.dll` from `pd/bin`
- open terminal
- `cd PROJECT_FOLDER`
- `gcc -c helloworld.c -o helloworld.o` create object file
  - or don't copy `m_pd.h` and run `gcc -I $(PDPATH)/src -c helloworld.c -o helloworld.o`
  - See Makefile example at [Problem compiling external on Windows \| PURE DATA forum~](https://forum.pdpatchrepo.info/topic/967/problem-compiling-external-on-windows/6)
- `ld -shared -o helloworld.dll helloworld.o pd.dll` (`--export-all-symbols`)
  - or don't copy pd.dll and run `ld -shared -o helloworld.dll helloworld.o "C:\Users\veliu\Downloads\pd\bin\pd.dll"`
  - it give me `ld: warning: cannot find entry symbol xport_dynamic; defaulting to 10001000` warning but generates `helloworld.dll` anyway.
- additionally `strip --strip-unneeded helloworld.dll` can be used to reduce file size

Use external

- Run Pd
- Create a new patch in PROJECT_FOLDER, say `helloworld_test.py`
- Create a new object named `helloworld`
  - Observe `Hello world !!` in Pd console
- Connect a bang to it
- Bang, bang. Viola!

---

# Python

prepare following `python_test.c`

```c
#include "Python.h"

int main(int argc, char *argv[]) {
    Py_Initialize();
    PyRun_SimpleString("from time import time,ctime\n"
                       "print('Today is',ctime(time())\n)");
    Py_Finalize();
    return 0;
}
```

- Either install 64-bit MinGW and link against 64-bit python
- or install a 32-bit Python and use "regular" 32-bit MinGW
  - i686 is 32-bit, x86_64 is 64-bit

### 64-bit path

- https://mingw-w64.org
- https://sourceforge.net/projects/mingw-w64/files/mingw-w64/
- get MinGW-W64-install.exe
- Choose: architecture=x86_64 (keep the rest)
- install into `C:\mingw-w64`

To start mingw environment shell: `C:\mingw-w64\mingw-w64.bat`

```
cd C:\Users\veliu\Dropbox\Pure Data\external\piton
gcc -I c:\Users\veliu\Anaconda3\include -L c:\Users\veliu\Anaconda3\libs -o python_test.exe python_test.c -lpython35
```

### 32-bit path

- https://conda.io/miniconda.html
- Download and install 32-bit Python 3.6 Miniconda distribution


32-bit MinGW with 32-bit python:

```
gcc -I c:\Users\veliu\Miniconda3\include -L c:\Users\veliu\Miniconda3\libs -o python_test.exe python_test.c -lpython36
```

Miniconda is not in path, hence `python36.dll` can't be found. Try activate (?). (apparently activation does not change path. gives "Fatal Python error: Py_Initialize: unable to load the file system codec ModuleNotFoundError: No module named 'encodings'" error, this time. Instead of dll not found.)

```
cd C:\Users\veliu\Miniconda3
"C:\Users\veliu\Dropbox\Pure Data\external\piton\python_test.exe"
```

returns -> `Today is Wed Mar 28 02:47:18 2018`

# Makefile

- Start MingGW-64 console: `C:\mingw-w64\mingw-w64.bat`
  - Now `mingw32-make` is globally available

---

# Python in PD

Use something like

```
import random
print(random.randint(0, 6))
```

in `PyRun_SimpleString`.


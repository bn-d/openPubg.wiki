#### Run from binary
The pre-built binary can be run in Linux systems without any pre-installation. The user can simply download the binary files from the [release page](https://github.com/Erebuxy/openPubg/releases).

#### Run from source code
The user can also choose to run the server from Python source code. The server requires Python 3 (3.5 or above) and Google Gmail Python API. The user can either manually install all the requirements or run the automatic installation script that is included in the repository:
```shell
./install.sh
```

#### Build from source code
For more advanced usages, the user can also build openPubg from source. The Python binary is built through [`pyinstaller`](http://www.pyinstaller.org/). So, the user needs install `pyinstaller` first and then build openPubg:
```shell
pip3 install pyinstaller
pyinstaller ./src/openPubg.py

```
This commands will generate a `dist` folder, and the bundled app can be found in the folder.

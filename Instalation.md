## Windows

### x3270
In order to use this library you need to install the [x3270 project](http://x3270.bgp.nu/index.html) and put the directory on your PATH. 

The default folder is "C:\Program Files\wc3270" and this needs to be in the PATH of the Environment Variables.

### Mainframe3270 Library
To use the library, you can make a clone or download and put the folder "Robot-Framework-Mainframe-3270-Library-master" inside the site-packages of your PYTHONPATH. in order to make it easier to import the library in the Robot Framework we suggest renaming the folder to "Mainframe3270", ex: C:\Python27\Lib\site-packages\Mainframe3270

your directory should look like this:<br>
>C:\Python27\Lib\site-packages\Mainframe3270<br>
├── doc<br>
├── source<br>
├── tests<br>
├── \_\_init__.py<br>
├── Dockerfile<br>
├── entrypoint.sh<br>
├── LICENSE.md<br>
├── README.md


## Unix

### x3270
You can install the x3270 project from [their instructions page](http://x3270.bgp.nu/Build.html#Unix). Or if it is available in your distribution through the `sudo apt-get install x3270`

### Mainframe3270 Library
To use the library, you can make a clone or download and put the folder "Robot-Framework-Mainframe-3270-Library-master" inside the dist-packages of your PYTHONPATH. in order to make it easier to import the library in the Robot Framework we suggest renaming the folder to "Mainframe3270", ex: /usr/local/lib/python2.7/dist-packages/Mainframe3270/

your directory should look like this:<br>
>/usr/local/lib/python2.7/dist-packages/Mainframe3270/<br>
├── doc<br>
├── source<br>
├── tests<br>
├── \_\_init__.py<br>
├── Dockerfile<br>
├── entrypoint.sh<br>
├── LICENSE.md<br>
├── README.md
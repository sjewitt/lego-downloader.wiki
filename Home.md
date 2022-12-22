# LEGO Plans Downloader

## Summary
A python3 web application for LEGO plans downloading. Comprised of a user inteface running under cherrypy and a fetcher running from a looping shell file driving a command-line python script.

## Starting up

Assuming MongoDB is local (127.0.0.1), and the python executable is accessible from the LEGO downloader root folder, start the python script `server.py` with no arguments:

`>python3 server.py`

The default IP address and port for the server is 127.0.0.1 and 8081. Therefore, the default view shows the currently retrieved list of LEGO plans that have not been retrieved. The following image shows an already populated list:

![image](https://user-images.githubusercontent.com/6630247/209150648-5fe10832-b5c8-4208-89a0-d2f84c2db4dd.png)
*LEGO Plans downloader - Start screen*


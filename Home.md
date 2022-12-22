# Summary
A python3 web application for LEGO plans downloading. Comprised of a user inteface running under cherrypy and a fetcher running from a looping shell file driving a command-line python script.

# Starting up

Assuming MongoDB is local (127.0.0.1), and the python executable is accessible from the LEGO downloader root folder, start the python script `server.py` with no arguments:

`>python3 server.py`

The default IP address and port for the server is 127.0.0.1 and 8081. Therefore, the default view shows the currently retrieved list of LEGO plans that have not been retrieved. The following image shows an already populated list:

![image](https://user-images.githubusercontent.com/6630247/209150648-5fe10832-b5c8-4208-89a0-d2f84c2db4dd.png)

*LEGO Plans downloader - Start screen*

# Display control
There are a few interface controls to assist with viewing the plans list.

## Set number filter
Allows filtering of the list by a full or partial set number [_Note: this is a regex filter anchored to the start of the set number field_].

This setting persists across the filters, until the server is restarted, or the field is cleared.

## Pagination status

The pagination status information shows the current page, the number of pages (dependent on page length of course), and jump links. These last are active only if the target page is available (i.e. is not outside of the limit)

## Jump to page nn

Allows you to set and jump to a given page number. Enter a page number and press the Go button.

## Set page length
Allows you to specify how many entries are displayed per page. This will of course affect how many pages there are. The default is 50.

Select a page length and press the Set button. This setting also persists across the filters, until the server is restarted.
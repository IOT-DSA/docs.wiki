## How can I access the server's log file?
### Using DGLux designer
1. Open **Data** tab.
1. Right-click **sys** -> **Server Log** -> **Get**
1. Enter 500 and then **Invoke**.
1. Expand the text window.
1. Copy log records and save them as a text file.

<img src="https://raw.githubusercontent.com/IOT-DSA/docs/master/images/server%20log.png" width="500" alt="Server Log">

### Using ftp/ssh access to the file system
1. Open the DGLux server directory.
1. Go to **logs**
1. Download **dglux_server.log**.

## How can I access dslink's log file?
### Using DGLux designer
1. Open **Data** tab.
1. Expand **sys** -> **links**.
1. Right-click on the dslink name -> **Log** -> **Get**
1. Enter 500 and then **Invoke**.
1. Expand the text window.
1. Copy log records and save them as a text file.

<img src="https://github.com/IOT-DSA/docs/raw/master/images/dslink%20log.png" width="500" alt="DSLink Log">

### Using ftp/ssh access to the file system
1. Open the DGLux server directory.
1. Go to **logs**
1. Download **\<dslink name\>.log**.

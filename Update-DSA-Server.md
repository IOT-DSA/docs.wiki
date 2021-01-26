# Update From Repository

The standard way to update DSA Server to the latest version is to use DGLux UI and `/sys` node on the **Data** tab.
1. Open DGLux UI and switch to the **Data** tab.
1. Right-click `/sys` node -> **Update** -> **Server from Repository** -> **Invoke**
1. After update is completed successfully, restart server with right-click `/sys` -> **Restart Server**.

In order to check server build click on `/sys` node and look for **Server Build** value on the **Metrics** panel.

<img src="https://github.com/IOT-DSA/docs/raw/master/images/server_build.png" width="250" alt="Server Build">

# Update From Zip

Another way to update the Server to a specific version is to update from a zip file.
1. Download DSA Server zip from [distribution repository](https://github.com/IOT-DSA/dists/tree/gh-pages/dsa_server) on GitHub.
1. Open DGLux UI and switch to the **Data** tab.
1. Right-click `/sys` node -> **Update** -> **Server from Zip** -> Select file and **Invoke**
1. After update is completed successfully, restart server with right-click `/sys` -> **Restart Server**.
1. Verify your Server build is correct.



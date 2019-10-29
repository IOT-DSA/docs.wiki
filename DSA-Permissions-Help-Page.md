

Root level or Global permissions and Node level permissions can be set from the server.json file. Project permissions can be set from the UI part of the solution Builder.

## Permission structure:

This is the general permission structure which is to be added in server.json file.

**[permissionGroup, permissionValue]**

Permission group could have one of the following values: username, dsId, custom-group-name or ‘default’.

Permission value could have one of the following values: config, write, read, list, none.

## Permission in Root level or Global

This is for setting permissions for users defined in users.json for the whole DSA instance.

Following structure has to be set in **server.json**

   "defaultPermission": [

      [":config","config"],

      [":write","write"],

      [":read","read"],

      [":user","read"],

      [":trustedLink","write"],

      ["default","none"]

   ]

<span class="wysiwyg-underline">**Important Note:**</span>

Setting the global permission in server.json is mandatory to play around the permission on nodes. Otherwise broker will ignore the permission settings.

## Permission in node level – DSLink, Metrics

**How to set permission for node level:**

Following list of users available in the system

 ![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip0.png)

Logged in as **UserA** who don’t  have any write permission. Trying to add a param, which is not working.

 ![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip1.png)

Login as superUser (e.g., dgSuper)

 ![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip2.png)

Now set the following permission for the MySQL DSLink -> DGLuxDG (DB connection)

DB Connection details:

 ![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip3.png)

<u>Permission Details:</u>

**Path**: /downstream/MySQL/DgluxDB

**Permission:**

[["userA","write"],

["default","none"]]

Right Click on sys -> Update Permissions

Provide the above details and Invoke

 ![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip4.png)

The same permission could be verified using sys -> Get Permissions for the same **Path**

 ![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip5.png)

Restart the server:

 ![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip6.png)

Check the updated permission in dsa-server -> conns.json file

![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip7.png)

Now logged in as UserA for which the permission has been set and try to add attribute on the node.

 ![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip8.png)

That is success, due to write permission for this userA on this node.

The same user level permission could be achieved for Group as well.

## Project Permissions:

This allows specific users to view/edit a particular project. This is for users in the list in data>sys>users.

In the solution Builder, go to Project > Project Properties

![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip_proj1.png)

One can assign a User either to view or edit the project.

![](https://raw.githubusercontent.com/IOT-DSA/docs/master/images/permission/mceclip_proj0.png)

## Referrence:
https://github.com/IOT-DSA/docs/wiki/DSA-Permission-Model
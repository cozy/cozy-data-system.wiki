## Authentication

Applications are authenticated with a unique token. This token is genrated by [Home](https://github.com/mycozycloud/cozy-home). Token is transmited to application thanks to [Controller](https://github.com/mycozycloud/cozy-controller) and to [Data-System](https://github.com/mycozycloud/cozy-data-system).

Initialization of application authentication during installation:


<center>![Cryptage](https://raw.github.com/poupotte/cozy-data-system/feature/docs/docs/authentication_installation.png)</center> 


Thus, data-system checks application authentication for each request.


## Permissions
Application reports all docTypes that it needs in package.json.

Initialization of application permissions during installation:
<center>![Cryptage](https://raw.github.com/poupotte/cozy-data-system/feature/docs/docs/permissions_installation.png)</center> 


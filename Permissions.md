## Description

Application can declare a description of itself. Description of application is declared in package.json in field "description".

As an example :

    "description": "This application allows ..."

## Permissions

To acces to documents with docTypes, applications should declare used docTypes.

DocTypes are also declared in package.json, in field "permissions". In this field, all used docTypes are declared with a description.

As an example, if you want use docTypes Note and Task, you add in package.json :

     "permissions":{
           "Note":{
                 "description": "This application uses Note because ..." },
           "Task":{    
                 "description": "This application uses Task because ..."}
           }

Thus, when user installs an application :
   * Home shows application description 
   * Home requests user agreement to give acces to some docTypes to application.

If you want use all docTypes, you can put in package.json :

    
     "permissions":{
           "All":{
                 "description": "This application uses all docTypes because ..." }
           }

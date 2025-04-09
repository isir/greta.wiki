## Add dependent module as a java project, not .jar file

You should add dependent module as a java project as long as possible. This controls compilation order.

Right-click on a module in Projects pane in Netbeans, and select properties. 

In Libraries category, select "Add Project", not "Add Library" or "Add JAR/Folder".

Only for external JAR packages which you cannot edit inside of the libraries, you can add by "Add JAR/Folder" or "Add Library".

![image](https://github.com/user-attachments/assets/24645a0e-122f-4b4e-ab7a-15d0bc497131)

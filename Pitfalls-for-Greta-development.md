[[_TOC_]]

## Add dependent module as a java project, not .jar file

You should add dependent module as a java project as long as possible. This controls compilation order.

Right-click on a module in Projects pane in Netbeans, and select properties. 

In Libraries category, select "Add Project", not "Add Library" or "Add JAR/Folder".

Only for external JAR packages which you cannot edit inside of the libraries, you can add by "Add JAR/Folder" or "Add Library".

![image](https://github.com/user-attachments/assets/24645a0e-122f-4b4e-ab7a-15d0bc497131)

## Do not select "Compile on Save"

How to find this function: 
1. right-click on a module in Projects pane in Netbeans, and select properties
2. in Libraries category, select "Add Project", not "Add Library" or "Add JAR/Folder"

Since I observed that unstable behaviors of this function, I personaly recommend not to enable this function. 

But please note by disabling this function, you need to wait longer when you launch "Modular.jar" application.

![image](https://github.com/user-attachments/assets/f57b0e26-47c8-4d62-b376-ac1d029a22c2)

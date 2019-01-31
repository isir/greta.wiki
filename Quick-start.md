- [Prerequisite](#heading-1)
- [How to start](#heading-1)
- [Problem can face during platform installation and solutions](#heading-1)

# Prerequisite
- java SE 1.8 and Netbeans 8.2 --> https://www.oracle.com/technetwork/java/javase/downloads/jdk-netbeans-jsp-3413139-esa.html
- Visual C++ Redistributable for Visual Studio 2013(if doesn't work try with 2015):
 https://www.microsoft.com/it-it/download/details.aspx?id=40784.
- Speech synthesizer (see page **Installing the speech synthesizer**)

Greta is a Java modular software designed to run on Java 1.8 only and mainly on Windows, it is not ready for Java 1.9 yet. All parts of Greta/VIB are licensed under the GNU GPL v3.

Greta depends on external software for Speech Synthesis, Cereproc or OpenMary, and 3D Rendering, Ogre or Unity. Therefore, some configuration is required once you retrieve the source files of the project before being able to start it.

# How to start

Navigate to [https://github.com/gretaproject/greta](https://github.com/gretaproject/greta) and clone the repository to retrieve all files from the GRETA project. In the repository you there are 3 branches: master, gaze and multiCharacters. **I suggest to use the multiCharacters code**. This is the the most up-to-date code and contains all the recent developed models, multi-agent and the gaze models.  

In the image below, at the left of the page you can find the button **Branch master**. Clicking on it you can choose the branch you want to download or just look into. Once selected the branch, to download the code, at the right you can see a green button **Clone or download**. Via the green button you can choose to **Open in Desktop** or **Download ZIP**

<p align="center">
  <img alt="drawing" width="700" src="https://user-images.githubusercontent.com/39828750/51596950-5f3cfb00-1efa-11e9-87ca-c2fd4016ae9b.png">
</p>



- Open the downloaded file and go to the folder ``\bin\Player\Lib\External\{your platform}``.
- You need to edit the plugins configuration files Plugins\_DX9.cfg and Plugins\_OpenGL.cfg. Change the PluginFolder variable so it uses the absolute path (starting from ``C:/...``) instead of the relative path, as in the following example.

``PluginFolder=C:\greta-multiCharacters\bin\Player\Lib\External\Win64\DLL``

Greta is composed of several **Java projects**, you need to open them in your favorite Java IDE and **to build** them.
In order to build the projects, open Netbeans and select File --> Project Groups... --> New Group... -->Folder of Project --> Browse... to find and open the folder just downloaded from Github --> Create a Group.

Once open all the projects, select all of them except for the Modular once and with the right button of the mouse select Build

<p align="center">
  <img alt="drawing" width="700" src="https://user-images.githubusercontent.com/39828750/52046882-1fa08f80-2548-11e9-96ec-f9b676778f57.png">
</p>

Done that, you can select **Modular** project and in the same way **Clean and Build** it.
Now you can run the modular.jar from the ``greta-multiCharacters/bin`` to launch GRETA virtual agent.
This action would launch the start window

<p align="center">
  <img alt="drawing" width="500" src="https://user-images.githubusercontent.com/39828750/51598717-68c86200-1efe-11e9-82aa-2bd3b30512fd.png">
</p>

- Then go to **File**, **Open** and choose one of the .xml configuration file to open it;

<p align="center">
  <img alt="drawing" width="1000" src="https://user-images.githubusercontent.com/39828750/51599234-674b6980-1eff-11e9-8f32-7c1906e3c83c.png">
</p>

In **Modular Application** page you will find also a tutorial on how to create a basic configuration (the video will show you all the steps).

# Problem could face during platform installation and related solutions

If you try to run one of the already existent configuration and the system crush, usually the problem is the Ogre3D. To solve the problem you should:

- check that the path you changed in the Plugins\_OpenGL.cfg file is correct;
- check you have installed Visual C++ Redistributable for Visual Studio 2013(if doesn't work try with 2015):
 https://www.microsoft.com/it-it/download/details.aspx?id=40784 .

Once you did these you can try to run again the Modular.jar and open one of the configuration. 

If the platform still crush you can open the file .\bin\Player\Lib\External\Win64\Plugins_OpenGL.cfg and comment the line where you have “Plugin=Plugin_CgProgramManager” (to comment the line you just have to put # at the beginning of the row).
 
- [How to start](#heading-1)
- [Problem can face during platform installation and solutions](#heading-1)

Greta is a Java modular software designed to run on Java 1.8 only and mainly on Windows, it is not ready for Java 1.9 yet. All parts of Greta/VIB are licensed under the GNU GPL v3.

Greta depends on external software for Speech Synthesis, Cereproc or OpenMary, and 3D Rendering, Ogre or Unity. Therefore, some configuration is required once you retrieve the source files of the project before being able to start it.

# How to start

- Navigate to [https://github.com/gretaproject/greta](https://github.com/gretaproject/greta) and clone the repository to retrieve all files from the GRETA project. In the repository you there are 3 branches: master, gaze and multiCharacters. **I suggest to use the multiCharacters code**. This is the the most up-to-date code and contains all the recent developed models, multi-agent and the gaze models.  
![image](https://user-images.githubusercontent.com/39828754/47734241-465dda00-dc6a-11e8-8eae-f3b08fcc3a41.png)

Greta is composed of several Java projects, you need to open them in your favorite Java IDE and to build them.
- Open the downloaded file and go to the folder ``\bin\Player\Lib\External\{your platform}``.
- You need to edit the plugins configuration files Plugins\_DX9.cfg and Plugins\_OpenGL.cfg. Change the PluginFolder variable so it uses the absolute path (starting from ``C:/...``) instead of the relative path as follows.

``PluginFolder=C:\greta-multiCharacters\bin\Player\Lib\External\Win64\DLL``

- Run the modular.exe from the ``greta-multiCharacters/bin`` to launch GRETA virtual agent.
- This action would launch the player window, configuration window, FML reader and BML reader windows.
![image](https://user-images.githubusercontent.com/39828754/47734359-7a38ff80-dc6a-11e8-93e6-14f0a33688f4.png)

# Problem can face during platform installation and solutions

If you try to run one of the already existent configuration and the system crush, usually the problem is the Ogre3D. To solve the problem you should:

- check that the path you changed in the Plugins\_OpenGL.cfg file is correct;
- check you have installed Visual C++ Redistributable for Visual Studio version you have on your computer.

Once you did these you can try to run again the Modular.jar and open one of the configuration. 

If the platform still crush you can open the file .\bin\Player\Lib\External\Win64\Plugins_OpenGL.cfg and comment the line where you have “Plugin=Plugin_CgProgramManager” (to comment the line you just have to put # at the beginning of the row).
 
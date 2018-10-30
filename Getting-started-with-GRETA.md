# OVERVIEW

Greta is a Java modular software designed to run on Java 1.8 only and mainly on Windows, it is not ready for Java 1.9 yet. All parts of Greta/VIB are licensed under the GNU GPL v3.

Greta depends on external software for Speech Synthesis, Cereproc or OpenMary, and 3D Rendering, Ogre or Unity. Therefore, some configuration is required once you retrieve the source files of the project before being able to start it.

# Quick start

- Navigate to [https://github.com/gretaproject/greta](https://github.com/gretaproject/greta) and clone the repository to retrieve all files from the GRETA project.

Greta is composed of several Java projects, you need to open them in your favorite Java IDE and to build them.
- Open the downloaded file and go to the folder &quot;\bin\Player\Lib\External\{your platform}.
- You need to edit the plugins configuration files Plugins\_DX9.cfg and Plugins\_OpenGL.cfg. Change the PluginFolder variable so it uses the absolute path (starting from &quot;C:/...&quot;) instead of the relative path as follows.

PluginFolder=C:\greta-master\greta-master\bin\Player\Lib\External\Win64\DLL

- Run the modular.exe from the greta-master/bin to launch GRETA virtual agent.
- This action would launch the player window, configuration window, FML reader and BML reader windows.
# Installing the speech synthesizer

- Two speech synthesizers are compatible with Greta so far, OpenMary and Cereproc. If you plan on using Cereproc, you need to acquire a license and place the voices and their respective license files in the &quot;bin\Common\Data\Cereproc&quot; folder. If you plan on using OpenMary, you need to have an OpenMary server running. For this tutorial we will focus on using Openmary for speech.
- Go to [http://mary.dfki.de/download/index.html](http://mary.dfki.de/download/index.html) and install MARY TTS.
- After the installation, navigate to the foldermarytts-5.2\marytts-5.2\bin and run the marytts-server.bat file to start the MaryTTS server. Once the server is up and running, you will be able to see the port number.

- You can change and verify the address and the port number of your server in the file &quot;\greta-master\greta-master\bin\vib.ini&quot;. You can also check the character files in &quot;bin\Common\Data\characters&quot; to verify which voices are needed and used.
- Now we have to add the OpenMary Client module to the agent in the configuration window. Add the module from &#39;TTS&#39; category under &#39;ADD&#39; tab and connect it to the TTS module.

# Quick demo

- Short and simple interaction episodes of GRETA can be played by launching the examples in \greta-master\bin\Examples\DemoEN folder.
- Open \greta-master\bin\Examples\DemoEN\1-Welcome.xml using the FML file reader window and click on send to see the interaction.
- Open the 1-Welcome.xml file in text editor and try to understand how the fml and bml components are defined. You can also try changing the speech dialogue and fml/bml parameters to understand the interaction-flow.

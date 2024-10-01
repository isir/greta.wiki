This page explains how to:
- integrate Greta Furhat Interface module to the existing configurations of Greta plateform
- run kotlin-coded Furhat Skills from Intellij 
- run the skills on the physical Furhat robot

# Installation

Assuming you can run Greta plateform correctly, make sure the following requirement are satisfied:
- Have the [SDK](https://furhat.io/) running if you are going to use virtual Furhat 
- have [Java 8 JDK](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) or [OpenJDK 8](https://adoptopenjdk.net/) installed on your system.
- have a configured microphone.
- have [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) installed and running. Community edition is enough

# Usage

- Step 1: Launch Greta Furhat Interface module from modular in Netbeans:
1. Run main project Modular.jar 
2. In Greta configurations folder, choose a config that has module "Face KeyFrames Performer", or simply "Face". Ex: Greta-Demo configuration - CereProc.xml
3. In Modular.jar, add Greta Furhat Interface from [Add -> Network Connections -> Greta Furhat Interface -> GretaFurhatAUSenderGui]
4. Add the following Connectors: 
  4.a. "Face" (or any Face keyframes performers) -> GretaFurhatAUSenderGui
  4.b. "Face Viewer Library" -> GretaFurhatAUSenderGui. Note that this connection is necessary only if 
        you are going to use the AUs slider to modify the facial expression of the character
5. Once the module added, click on it to see the User Interface. Then select "Activate" and "Send" to send the AUs on the ActiveMQ topic.
Do not change the default values of the server!!! If you do so, make sure to update in Furhat Skills kotlin code  

Note: 
In Greta Furhat Interface, the head movement rotation angles and speech text are directly sent on their respective topic without any need to do something. Their code are integrated in MPEG4Agent.java  at [auxiliary/OgrePlayer](https://github.com/isir/greta/tree/master/auxiliary/OgrePlayer/src/greta/auxiliary/player/ogre/agent) and CereProcTTS.java at [auxiliary/TTS/CereProc](https://github.com/isir/greta/tree/master/auxiliary/TTS/CereProc/src/greta/auxiliary/tts/cereproc)

- Step 2: Launch Furhat Skills in Intelli J
1. Open up IntelliJ IDEA and import the skill by going to File->New->Project from Existing Sources. Find the skill GretaMimic at [bin/Common/Data/GretaFurhatInterface](https://github.com/isir/greta/tree/master/bin/Common/Data/GretaFurhatInterface/)
2. run Main.kt
   2.a. If you are using SDK, simply click on run 
   2.b. For Furhat robot: 
      - do "Edit Run Configurations" in IntelliJ and copy the created Run configuration
      - Add the JVM argument -Dfurhatos.skills.brokeraddress=<IP-ADDRESS-OF-ROBOT> with the IP of your 
        robot

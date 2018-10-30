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

# Generating New Facial expressions

- The Face Library Viewer module allows to create a facial expression, using configurable Action Units. These AUs are classified as follows :

- ❖❖Upper Face AUs (eyebrows and eyelids...)
- ❖❖Lower Face - Up / Down / Horizontal (Mouth openness or stretch...)
- ❖❖Lower Face - Oblique / Orbital (Smile and other mouth configuration...)
- ❖❖Misc (nose and cheek...)

- By varying the values for different combinations of Action Units, we can create new facial expressions in the virtual agent. For example, to create the expression for &#39;surprise&#39;, the action units involved are 1,2,5 and 26. Refer to the following table to create any of these emotions in the virtual character&#39;s face.

- To compose a new facial expression, add the FaceLibrary Viewer module to the agent configuration window. You can find it in the configuration window under the &#39;ADD&#39; tab inside &#39;Tools&#39; category.
- Connect it to the &quot;Simple AU Performer&quot; (Add / AU Performers / Simple AU Performer). In the off-the-shelf module, it is already available with as the &quot;AU to FAP&quot; node
- You can start editing the FaceLibraryViewer by changing the AU values. Don&#39;t forget to save your modification. You can also create new ones.
- The new facial expression will be saved in BehaviorRealizer/facelibrary.xml.
- You can also specify the intensity for each AU manually by modifying the file.

\&lt;expression class=&quot;faceexp&quot; instance=&quot;new\_expression1&quot;\&gt;

        \&lt;action name=&quot;AU1&quot;/\&gt;

        \&lt;action name=&quot;AU2&quot;/\&gt;

        \&lt;action name=&quot;AU5&quot;/\&gt;

        \&lt;action intensity=&quot;0.5&quot; name=&quot;AU25&quot;/\&gt;

    \&lt;/expression\&gt;

- Whenever you do a change in a Library, you need to reload the GRETA-Platform to be able to manipulate it. Libraries are loaded into the system only when it is first run.

# Generating New Gestures

- In GRETA, gestures are the movements executed with the arms.
- To create a new gesture, use the Gesture editor module in the &#39;Tools&#39; category.
- Connect it to the Behavior Realizer (Add / Behavior Realizer). The node is already available in the off-the-shelf module
- You can start editing the existing gesture. You can also create new ones.

- The newly created gesture will be save in BehaviorRealizer/gestuary.xml file. New gestures can be defined in this file using an xml description of the gestures.

In GretaModular, a naming convention is followed when creating gestures. A gesture is referenced by its category and its name/id.

The category is a single word, like performative or iconic for instance. The name contains several informations :

- The actual name of the gesture
- The type if it uses one (a position) or several (a complete gesture) phases
- If it uses one or both hands
- An (optional) adjective to differentiate similar gestures

#!xml

\&lt;gesturecategory=&quot;\&lt;categoryName\&gt;&quot;id=&quot;\&lt;actualName\&gt;\_\&lt;Ges/Pos\&gt;\_\&lt;B/R/L\&gt;%\_\&lt;adjective\&gt;%&quot;\&gt;

\&lt;/gesture\&gt;

**Phases**

A gesture is composed of one or many phases. These phases describe the stroke of the gesture. If a gesture is composed of only one phase, it is considered as a position. A phase is referenced with a type :

STROKE-START if it is the first or the only phase of the gesture
STROKE-END if it is the last phase of the gesture
STROKE for every phase between STROKE\_START and STROKE-END

Examples :

\&lt;gesture

category=&quot;iconic&quot; id=&quot;count\_Ges\_R&quot;\&gt;
   \&lt;phase type=&quot;STROKE-START&quot;\&gt;
   \&lt;/phase\&gt;
   \&lt;phase type=&quot;STROKE&quot;\&gt;
   \&lt;/phase\&gt;
   \&lt;phase type=&quot;STROKE&quot;\&gt;
   \&lt;/phase\&gt;
   \&lt;phase type=&quot;STROKE&quot;\&gt;
   \&lt;/phase\&gt;
   \&lt;phase type=&quot;STROKE-END&quot;\&gt;
   \&lt;/phase\&gt;
\&lt;/gesture\&gt;

- To add strokes for various phases during the gesture from the GestureEditor window, go to Gesture \&gt; Add Keyframe. This will add a new stroke between the STROKE START and STROKE END.
- You can also specify the arms which are active during the gesture by selecting the checkboxes provided.

**Structure**

- Arm position defines the gesture arm position by Symbolic value in gesture space.
- Hand Shape defines the hand shape key frame which is already defined in library.
- Hand Orientation defines the hand orientation by using different combination of directions.
- Curve Trajectory defines the trajectory for arm gesture by adding new key frames on the path.
- Expressive parameter defines the expressivity that can influence the variation of a whole gesture.

# Generating new hand configurations

In each phase, a hand configuration has to be described. Both hands (left and right) can be described or only one. Hand configurations are composed of the actual position of the wrist in the space and the orientation of the hand. For now the wrist positions can be described using two different kinds of position:

- The SymbolicPosition
- The TouchPosition

The hand orientation is described by defining the orientation of the palm and the fingers.

Example:

\&lt;phase type=&quot;STROKE&quot;\&gt;

            \&lt;hand distanceFixed=&quot;true&quot; fingersOrientationRatio=&quot;1.0&quot;

                handShapeFixed=&quot;true&quot; horizontalFixed=&quot;true&quot;

                palmOrientationRatio=&quot;0.0&quot; side=&quot;Right&quot; verticalFixed=&quot;true&quot;\&gt;

                \&lt;verticalLocation\&gt;YUpperC\&lt;/verticallocation\&gt;

                \&lt;horizontalLocation\&gt;XC\&lt;/horizontallocation\&gt;

                \&lt;locationDistance\&gt;ZNear\&lt;/locationdistance\&gt;

                \&lt;handShape\&gt;form\_fist\&lt;/handshape\&gt;

                \&lt;palmOrientation\&gt;INWARD\&lt;/palmorientation\&gt;

                \&lt;fingersOrientation\&gt;AWAY\&lt;/fingersorientation\&gt;

                \&lt;palmOrientationSupplementary\&gt;DOWN\&lt;/palmorientationsupplementary\&gt;

                \&lt;fingersOrientationSupplementary\&gt;AWAY\&lt;/fingersorientationsupplementary\&gt;

            \&lt;/hand\&gt;

\&lt;/phase\&gt;

- To edit the handshape graphically, add the HandShape Editor module from the &#39;Tools&#39; category and connect it to the  MPEG4 Animatable block .
- The hand shape, in this case, refers only to the finger positions. For whatever reason, the editor can edit an existing shape, but it cannot create a new shape. So, to create  new shape, do the following:
- Open bin/BehaviorRealizer/AnimationLexicon/HandShape.xml
- Copy one of the hand shape, paste it after the last hand shape, give it a new name, and save the XML file and restart the GRETA.
- Back to the Hand Shape Editor, choose the hand shape you have created, and start playing around with the joints there.

# Creating a new instance for interaction

- Now we can use the newly created expression and gesture to create a new sample interaction. To use the newly added gestures and expressions, we have to define the lexicon pair (Communicative act, multimodal behavior) in BehaviorPlanner/IntentionLexicon/lexicon\_Camille.xml.
- Open bin/BehaviorPlanner/IntentionLexicon/lexicon{\_\&lt;character\&gt;}.xml, manually add the gesture as follows:

-
  -

|         \&lt;behaviorset name=&quot;{type}-{name}&quot;\&gt;                \&lt;signals\&gt;                        \&lt;signal id=&quot;1&quot; name=&quot;{type}={name}&quot; modality=&quot;gesture&quot;\&gt;                        \&lt;/signal\&gt;                \&lt;/signals\&gt;                \&lt;constraints\&gt;                        \&lt;core\&gt;                                \&lt;item id=&quot;1&quot;/\&gt;                        \&lt;/core\&gt;                \&lt;/constraints\&gt;        \&lt;/behaviorset\&gt; |
| --- |

-
  - Here is an example:
  -

|         \&lt;behaviorset name=&quot;deictic-new\_gesture1&quot;\&gt;                \&lt;signals\&gt;                        \&lt;signal id=&quot;1&quot; name=&quot;deictic=new\_gesture1&quot; modality=&quot;gesture&quot;\&gt;                        \&lt;/signal\&gt;                \&lt;/signals\&gt;                \&lt;constraints\&gt;                        \&lt;core\&gt;                                \&lt;item id=&quot;1&quot;/\&gt;                        \&lt;/core\&gt;                \&lt;/constraints\&gt;        \&lt;/behaviorset\&gt; |
| --- |

- Whenever you do a change in a Library, you need to reload the GRETA-Platform to be able to manipulate it. Libraries are loaded into the system only when it is first run.
- Reload the GRETA platform to access the newly added gesture and expression.
- Now, to create a new interaction, create a copy of the 1-Welcome.xml file and try changing the existing gesture and emotion to the newly created ones.

Here is an example,

|         \&lt;fml\&gt;                \&lt;performative id=&quot;p1&quot; type=&quot;new\_gesture1&quot; start=&quot;s1:tm1&quot; end=&quot;s1:tm2&quot; importance=&quot;1.0&quot;/\&gt;                \&lt;deictic id=&quot;d1&quot; type=&quot;selftouch&quot; start=&quot;s1:tm2&quot; end=&quot;s1:tm3&quot; importance=&quot;1.0&quot;/\&gt;                \&lt;emotion id=&quot;e1&quot; type=&quot;new\_expression1&quot; start=&quot;s1:tm2&quot; end=&quot;s1:tm3&quot; importance=&quot;1.0&quot;/\&gt;                \&lt;performative id=&quot;p2&quot; type=&quot;propose&quot; start=&quot;s1:tm3&quot; end=&quot;s1:tm5&quot; importance=&quot;1.0&quot;/\&gt;        \&lt;/fml\&gt;  |
| --- |

# OVERVIEW

Greta is a Java modular software designed to run on Java 1.8 only and mainly on Windows, it is not ready for Java 1.9 yet. All parts of Greta/VIB are licensed under the GNU GPL v3.

Greta depends on external software for Speech Synthesis, Cereproc or OpenMary, and 3D Rendering, Ogre or Unity. Therefore, some configuration is required once you retrieve the source files of the project before being able to start it.

# Quick start

- Navigate to [https://github.com/gretaproject/greta](https://github.com/gretaproject/greta) and clone the repository to retrieve all files from the GRETA project.
![image](https://user-images.githubusercontent.com/39828754/47734241-465dda00-dc6a-11e8-8eae-f3b08fcc3a41.png)

Greta is composed of several Java projects, you need to open them in your favorite Java IDE and to build them.
- Open the downloaded file and go to the folder &quot;\bin\Player\Lib\External\{your platform}.
- You need to edit the plugins configuration files Plugins\_DX9.cfg and Plugins\_OpenGL.cfg. Change the PluginFolder variable so it uses the absolute path (starting from &quot;C:/...&quot;) instead of the relative path as follows.

PluginFolder=C:\greta-master\greta-master\bin\Player\Lib\External\Win64\DLL

- Run the modular.exe from the greta-master/bin to launch GRETA virtual agent.
- This action would launch the player window, configuration window, FML reader and BML reader windows.
![image](https://user-images.githubusercontent.com/39828754/47734359-7a38ff80-dc6a-11e8-93e6-14f0a33688f4.png)
# Installing the speech synthesizer

- Two speech synthesizers are compatible with Greta so far, OpenMary and Cereproc. If you plan on using Cereproc, you need to acquire a license and place the voices and their respective license files in the &quot;bin\Common\Data\Cereproc&quot; folder. If you plan on using OpenMary, you need to have an OpenMary server running. For this tutorial we will focus on using Openmary for speech.
- Go to [http://mary.dfki.de/download/index.html](http://mary.dfki.de/download/index.html) and install MARY TTS.
- After the installation, navigate to the foldermarytts-5.2\marytts-5.2\bin and run the marytts-server.bat file to start the MaryTTS server. Once the server is up and running, you will be able to see the port number.
![image](https://user-images.githubusercontent.com/39828754/47734454-a48abd00-dc6a-11e8-9ce9-5aaaca5a9d83.png)

- You can change and verify the address and the port number of your server in the file &quot;\greta-master\greta-master\bin\vib.ini&quot;. You can also check the character files in &quot;bin\Common\Data\characters&quot; to verify which voices are needed and used.
- Now we have to add the OpenMary Client module to the agent in the configuration window. Add the module from &#39;TTS&#39; category under &#39;ADD&#39; tab and connect it to the TTS module.

# Quick demo

- Short and simple interaction episodes of GRETA can be played by launching the examples in \greta-master\bin\Examples\DemoEN folder.
![image](https://user-images.githubusercontent.com/39828754/47734473-ab193480-dc6a-11e8-9ba2-25d6b2fb2ee6.png)
- Open \greta-master\bin\Examples\DemoEN\1-Welcome.xml using the FML file reader window and click on send to see the interaction.
- Open the 1-Welcome.xml file in text editor and try to understand how the fml and bml components are defined. You can also try changing the speech dialogue and fml/bml parameters to understand the interaction-flow.

# Generating New Facial expressions

- The Face Library Viewer module allows to create a facial expression, using configurable Action Units. These AUs are classified as follows :

- ❖❖Upper Face AUs (eyebrows and eyelids...)
- ❖❖Lower Face - Up / Down / Horizontal (Mouth openness or stretch...)
- ❖❖Lower Face - Oblique / Orbital (Smile and other mouth configuration...)
- ❖❖Misc (nose and cheek...)
![image](https://user-images.githubusercontent.com/39828754/47734494-b2404280-dc6a-11e8-8a39-134dfe322a68.png)

- By varying the values for different combinations of Action Units, we can create new facial expressions in the virtual agent. For example, to create the expression for &#39;surprise&#39;, the action units involved are 1,2,5 and 26. Refer to the following table to create any of these emotions in the virtual character&#39;s face.
![image](https://user-images.githubusercontent.com/39828754/47734502-b8362380-dc6a-11e8-9e6b-a8ecb66451c6.png)

- To compose a new facial expression, add the FaceLibrary Viewer module to the agent configuration window. You can find it in the configuration window under the &#39;ADD&#39; tab inside &#39;Tools&#39; category.
- Connect it to the &quot;Simple AU Performer&quot; (Add / AU Performers / Simple AU Performer). In the off-the-shelf module, it is already available with as the &quot;AU to FAP&quot; node
- You can start editing the FaceLibraryViewer by changing the AU values. Don&#39;t forget to save your modification. You can also create new ones.
- The new facial expression will be saved in BehaviorRealizer/facelibrary.xml.
- You can also specify the intensity for each AU manually by modifying the file.
```xml
<expression class="faceexp" instance="new_expression1">
    <action name="AU1"/>
    <action name="AU2"/>
    <action name="AU5"/>
    <action intensity="0.5" name="AU25"/>
</expression>
```

- Whenever you do a change in a Library, you need to reload the GRETA-Platform to be able to manipulate it. Libraries are loaded into the system only when it is first run.
![image](https://user-images.githubusercontent.com/39828754/47734518-be2c0480-dc6a-11e8-9e4b-b524eda76aac.png)

# Generating New Gestures

- In GRETA, gestures are the movements executed with the arms.
- To create a new gesture, use the Gesture editor module in the &#39;Tools&#39; category.
- Connect it to the Behavior Realizer (Add / Behavior Realizer). The node is already available in the off-the-shelf module
- You can start editing the existing gesture. You can also create new ones.
![image](https://user-images.githubusercontent.com/39828754/47734538-c5531280-dc6a-11e8-932a-9d7896b2b0ca.png)

- The newly created gesture will be save in BehaviorRealizer/gestuary.xml file. New gestures can be defined in this file using an xml description of the gestures.

In GretaModular, a naming convention is followed when creating gestures. A gesture is referenced by its category and its name/id.

The category is a single word, like performative or iconic for instance. The name contains several informations :

- The actual name of the gesture
- The type if it uses one (a position) or several (a complete gesture) phases
- If it uses one or both hands
- An (optional) adjective to differentiate similar gestures
```xml
<gesture category="<categoryName>" id="<actualName>_<Ges/Pos>_<B/R/L>%_<adjective>%">
</gesture>
```
#!xml

\&lt;gesturecategory=&quot;\&lt;categoryName\&gt;&quot;id=&quot;\&lt;actualName\&gt;\_\&lt;Ges/Pos\&gt;\_\&lt;B/R/L\&gt;%\_\&lt;adjective\&gt;%&quot;\&gt;

\&lt;/gesture\&gt;

**Phases**

A gesture is composed of one or many phases. These phases describe the stroke of the gesture. If a gesture is composed of only one phase, it is considered as a position. A phase is referenced with a type :

STROKE-START if it is the first or the only phase of the gesture
STROKE-END if it is the last phase of the gesture
STROKE for every phase between STROKE\_START and STROKE-END

Examples :
```xml
<gesture category="iconic" id="count_Ges_R">
   <phase type="STROKE-START"></phase>
   <phase type="STROKE"></phase>
   <phase type="STROKE"></phase>
   <phase type="STROKE"></phase>
   <phase type="STROKE-END"></phase>
</gesture>
```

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
![image](https://user-images.githubusercontent.com/39828754/47734550-cc7a2080-dc6a-11e8-9109-827cc4164e07.png)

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
```xml
<phase type="STROKE">
    <hand distanceFixed="true" fingersOrientationRatio="1.0"
      handShapeFixed="true" horizontalFixed="true"
      palmOrientationRatio="0.0" side="Right" verticalFixed="true">
        <verticalLocation>YUpperC</verticallocation>
        <horizontalLocation>XC</horizontallocation>
        <locationDistance>ZNear</locationdistance>
        <handShape>form_fist</handshape>
        <palmOrientation>INWARD</palmorientation>
        <fingersOrientation>AWAY</fingersorientation>
        <palmOrientationSupplementary>DOWN</palmorientationsupplementary>
        <fingersOrientationSupplementary>AWAY</fingersorientationsupplementary>
    </hand>
</phase>
```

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
```xml
<behaviorset name="{type}-{name}">
    <signals>
        <signal id="1" name="{type}={name}" modality="gesture">
        </signal>
    </signals>
    <constraints>
        <core>
            <item id="1"/>
        </core>
    </constraints>
</behaviorset>
```

-
  - Here is an example:
  -
```xml
<behaviorset name="deictic-new_gesture1">
    <signals>
        <signal id="1" name="deictic=new_gesture1" modality="gesture"></signal>
    </signals>
    <constraints>
        <core>
            <item id="1"/>
        </core>
    </constraints>
</behaviorset>
```

- Whenever you do a change in a Library, you need to reload the GRETA-Platform to be able to manipulate it. Libraries are loaded into the system only when it is first run.
- Reload the GRETA platform to access the newly added gesture and expression.
- Now, to create a new interaction, create a copy of the 1-Welcome.xml file and try changing the existing gesture and emotion to the newly created ones.

Here is an example,
```xml
<fml>
    <performative id="p1" type="new_gesture1" start="s1:tm1" end="s1:tm2" importance="1.0"/>
    <deictic id="d1" type="selftouch" start="s1:tm2" end="s1:tm3" importance="1.0"/>
    <emotion id="e1" type="new_expression1" start="s1:tm2" end="s1:tm3" importance="1.0"/>
    <performative id="p2" type="propose" start="s1:tm3" end="s1:tm5" importance="1.0"/>
</fml>
```
![image](https://user-images.githubusercontent.com/39828754/47734592-ddc32d00-dc6a-11e8-976b-d5e278a82c9d.png)
**Designing a new multimodal interaction episode**

Let&#39;s try to build a more complex instance for multimodal interaction that involves hand gestures, hand shapes, speech and facial expressions together. For a reference, go and watch the video on &#39;Common french gestures&#39; and try to make GRETA character do one of the gestures while speaking in French.

Here&#39;s the link to the video : [https://youtu.be/tn2kew1FiWw](https://youtu.be/tn2kew1FiWw)

**GRETA feeling GREAT !!**

Let&#39;s go with the &#39;feeling great&#39; gesture and try to build a better interaction involving this gesture.

We will create an instance where GRETA asks the user to count from one to three together and ends the interaction with the &#39;great&#39; gesture.

Here&#39;s the dialogue for the speech:

**Hello,**

**Let&#39;s count together from one to three.**

**Okay?**

**One , two, Three**

**Great**

To design the interaction, it is better to break down the script into blocks that convey specific intents, gestures and emotions.

1. **[**Greeting**] Hello**
2. **[**Instruction**] We will count together from one to three.**
3. **[**Question**] Okay?. Let&#39;s start.**
4. **[**Performance**] One . Two. Three**
5. **[**Response**] Great!**

**Making GRETA count**

For the instances from 1 - 3 you can find predefined gestures in the GRETA platform.So let&#39;s try to create few new gestures in GRETA that involves both gesture and handshape manipulations with multiple strokes.

To make GRETA do the counting gesture, we will have to make use of strokes in the GestureEditor. For this, first define the handshapes with one, two and three fingers respectively using the handshape editor.

- To edit the handshape graphically, add the HandShape Editor module from the &#39;Tools&#39; category and connect it to the  MPEG4 Animatable block .
- The hand shape, in this case, refers only to the finger positions. For whatever reason, the editor can edit an existing shape, but it cannot create a new shape. So, to create  new shape, do the following:
- Open bin/BehaviorRealizer/AnimationLexicon/HandShape.xml
- Copy one of the hand shape, paste it after the last hand shape, give it a new name, and save the XML file and restart the GRETA.
- Back to the Hand Shape Editor, choose the hand shape you have created, and start playing around with the joints there.
![image](https://user-images.githubusercontent.com/39828754/47734571-d56af200-dc6a-11e8-94d2-5eb3c0f86d1d.png)

After creating the handshapes, make sure you reload GRETA to make the changes effective.

Now, open the GestureEditor window and start editing the gesture. To make the character count using fingers, the gesture should be broken down into three strokes:

1. Stroke START : Counting one
2. Mid-stroke : Counting two
3. Stroke END : Counting three

To add the mid-stroke, go to Gesture\&gt; Add Keyframe. Select the appropriate handshapes for each stroke and complete the gesture editing.

- The newly created gesture will be save in BehaviorRealizer/gestuary.xml file. New gestures can also be defined in this file using an xml description of the gestures.

Here&#39;s the XML equivalent for the gesture :
```xml
<gesture category="performative" id="Count_Ges_R">
	<phase>
		<hand side="RIGHT">
			<uniformPosition>
				<horizontalLocation fixed="false"
					overridable="false" value="0.6"/>
				<verticalLocation fixed="false" overridable="false" value="0.6"/>
				<frontalLocation fixed="false" overridable="false" value="0.6"/>
			</uniformPosition>
			<handShape overridable="false" value="COUNT_ONE"/>
			<wristOrientation global="false" overridable="false"
				w="0.7325260639190674" x="0.10509379208087921"
				y="0.6643162965774536" z="0.10509379208087921"/>
		</hand>
	</phase>
	<phase>
		<hand side="RIGHT">
			<uniformPosition>
				<horizontalLocation fixed="false"
					overridable="false" value="0.6"/>
				<verticalLocation fixed="false" overridable="false" value="0.6"/>
				<frontalLocation fixed="false" overridable="false" value="0.6"/>
			</uniformPosition>
			<handShape overridable="false" value="COUNT_TWO"/>
			<wristOrientation global="false" overridable="false"
				w="0.7325260639190674" x="0.10509379208087921"
				y="0.6643162965774536" z="0.10509379208087921"/>
		</hand>
	</phase>
	<phase>
		<hand side="RIGHT">
			<uniformPosition>
				<horizontalLocation fixed="false"
					overridable="false" value="0.6"/>
				<verticalLocation fixed="false" overridable="false" value="0.6"/>
				<frontalLocation fixed="false" overridable="false" value="0.6"/>
			</uniformPosition>
			<handShape overridable="false" value="COUNT_THREE"/>
			<wristOrientation global="false" overridable="false"
				w="0.7325260639190674" x="0.10509379208087921"
				y="0.6643162965774536" z="0.10509379208087921"/>
		</hand>
	</phase>
</gesture>
```

**Creating the &#39;Great&#39; gesture**

Let&#39;s start with the Handshape editor first and try to create the &#39;thumbs up&#39; shape needed for the gesture.

- To edit the handshape graphically, add the HandShape Editor module from the &#39;Tools&#39; category and connect it to the  MPEG4 Animatable block .
- The hand shape, in this case, refers only to the finger positions. For whatever reason, the editor can edit an existing shape, but it cannot create a new shape. So, to create  new shape, do the following:
- Open bin/BehaviorRealizer/AnimationLexicon/HandShape.xml
- Copy one of the hand shape, paste it after the last hand shape, give it a new name, and save the XML file and restart the GRETA.
- Back to the Hand Shape Editor, choose the hand shape you have created, and start playing around with the joints there.

Here&#39;s the XML equivalent of the handshape;
```xml
<HandShape id="thumbs_up">
	<r_index0 x="0.000" y="0.000" z="1.000"/>
	<r_index2 x="0.000" y="0.000" z="100.000"/>
	<r_index1 x="12.000" y="10.000" z="76.000"/>
	<r_middle1 x="6.000" y="0.000" z="86.000"/>
	<r_index3 x="0.000" y="0.000" z="90.000"/>
	<r_middle0 x="0.000" y="0.000" z="2.000"/>
	<r_thumb3 x="17.000" y="0.000" z="0.000"/>
	<r_pinky3 x="0.000" y="0.000" z="90.000"/>
	<r_thumb2 x="8.000" y="0.000" z="0.000"/>
	<r_pinky2 x="0.000" y="0.000" z="110.000"/>
	<r_thumb1 x="8.000" y="0.000" z="0.000"/>
	<r_pinky1 x="-8.999" y="-15.999" z="87.000"/>
	<r_pinky0 x="0.000" y="0.000" z="5.000"/>
	<r_middle2 x="0.000" y="0.000" z="110.000"/>
	<r_ring3 x="0.000" y="0.000" z="90.000"/>
	<r_middle3 x="0.000" y="0.000" z="90.000"/>
	<r_ring2 x="0.000" y="0.000" z="110.000"/>
	<r_ring1 x="-2.000" y="0.000" z="89.000"/>
	<r_ring0 x="0.000" y="0.000" z="4.000"/>
</HandShape>
```

Once you have created the handshape, now start creating the gesture using the arms.

- Open the GestureEditor and create new gesture by adjusting the position and orientation parameters for both arms.
- The newly created gesture will be save in BehaviorRealizer/gestuary.xml file. New gestures can also be defined in this file using an xml description of the gestures.

Example:
```xml
<gesture category="performative" id="Great">
	<phase>
		<hand openness="1.9399999999999995" side="LEFT">
			<uniformPosition>
				<horizontalLocation fixed="true" overridable="false" value="0.4"/>
				<verticalLocation fixed="true" overridable="false" value="0.2"/>
				<frontalLocation fixed="true" overridable="false" value="0.8"/>
			</uniformPosition>
			<handShape overridable="false" value="THUMBS_UP"/>
			<wristOrientation global="false" overridable="false"
				w="0.77570920759845" x="0.229371150580855"
				y="0.5638008304865397" z="-0.16671149951604317"/>
		</hand>
		<hand openness="2.0" side="RIGHT">
			<uniformPosition>
				<horizontalLocation fixed="false"
					overridable="false" value="0.4"/>
				<verticalLocation fixed="false" overridable="false" value="0.2"/>
				<frontalLocation fixed="false" overridable="false" value="0.8"/>
			</uniformPosition>
			<handShape overridable="false" value="THUMBS_UP"/>
			<wristOrientation global="false" overridable="false"
				w="0.7693592285450751" x="0.24984450549157042"
				y="-0.5591855398224663" z="0.1815919397485926"/>
		</hand>
	</phase>
</gesture>
```

**Creating the XML file**

Go on and create a new blank xml file for the new interaction. The XML file contains of both the BML and FML descriptions. Let&#39;s start with the BML part that deals with the speech content and parameters.

```xml
<bml>
	<speech id="s1" start="0.0" language="english" voice="openmary" type="SAPI4" text="">
		<description level="1" type="gretabml">
			<reference>tmp/from-fml-apml.pho</reference>
		</description>
			
		<tm id="tm1"/>
			Hello. Lets count together from one to three. 
		<tm id="tm2"/>
			Okay. Lets start.
		<tm id="tm3"/>
			One Two Three.
		<tm id="tm4"/>
			Great.
		<tm id="tm5"/>
			
		
		<pitchaccent id="pa1" type="HStar" level="medium" start="s1:tm2" end="s1:tm3" importance="1"/>
		<boundary type="LL" id="b1" start="s1:tm5" end="s1:tm5+0.5"/>
	</speech>
</bml>
```

Now let&#39;s move on to the FML part that specifies the gestures and expressions for each time instances.

We will use the following gestures and facial expressions for creating the interaction.

1. **[**Greet\_Ges\_R**]** [joyStrong] **Hello**
2. **[**Suggest\_Ges\_B**] Let&#39;s count together from one to three.**
3. **[**Ask\_Ges\_R**] Okay?. Let&#39;s start.**
4. **[**Count\_Ges\_R**] One. Two. Three**
5. **[**Great\_Ges\_B**][**surprise-happy] **Great!**

Now, let&#39;s write the fml for the same.
```xml
<fml>
	<performative id="p1" type="Greet_Ges_R" start="s1:tm1" end="s1:tm2" importance="1.0"/>	
	<performative id="p2" type="Ask_Ges_R" start="s1:tm2" end="s1:tm3" importance="1.0"/>
	<performative id="p3" type="Counting_Ges_R" start="s1:tm3" end="s1:tm4" importance="1.0"/>
	<performative id="p4" type="Great" start="s1:tm4" end="s1:tm5" importance="1.0"/>
	<emotion id="e1" type="surprise-happy" start="s1:tm2" end="s1:tm5" importance="1.0"/>
</fml>
```

**Defining the lexicon pair**

Now let us define the lexicon pair (Communicative act, multimodal behavior) in BehaviorPlanner/IntentionLexicon/lexicon\_Camille.xml.
```xml
<behaviorset name="performative-Greet_Ges_R">
		<signals>
			<signal id="1" name="faceexp=joyStrong" modality="face" repetitivity="0" min="1" max="2"  probability_start="1.0" probability_end="0.0"/>
			<signal id="2" name="performative=Greet_Ges_R" modality="gesture"/>
		</signals>
	</behaviorset>
	
	<behaviorset name="performative-Ask_Ges_R">
		<signals>
			<signal id="1" name="performative=Ask_Ges_R" modality="gesture"/>
		</signals>
	</behaviorset>
	
	<behaviorset name="performative-Counting_Ges_R">
		<signals>
			<signal id="1" name="performative=Counting_Ges_R" modality="gesture"/>
		</signals>
	</behaviorset>
	
	<behaviorset name="performative-Great">
		<signals>
			<signal id="1" name="faceexp=surprise-happy" modality="face" repetitivity="0" min="1" max="2"  probability_start="1.0" probability_end="0.0"/>
			<signal id="2" name="performative=Great" modality="gesture"/>
		</signals>
</behaviorset>
```

Now that everything is defined, you can go send the newly created XML to GRETA and see the output.

Here&#39;s the sample of how the final result: [https://www.youtube.com/watch?v=nLjXgHLidsM](https://www.youtube.com/watch?v=nLjXgHLidsM)

**Misc**

- To record a video: Go to capture controller: press &#39;video&#39;. It starts recording right away. You then need to run the FML file from FML File reader. Once the FML file is over, press Stop on the Capture Controller. An AVI file is saved in the main directory of the software.
- Do version the code. There is no undo function and most of the settings are saved in the project as text files. The easiest way to restore your project after you do something bad is by having it versioned in the first place, and then wiping out your destructive changes.
- Sample videos of GRETA

[https://www.youtube.com/watch?v=nLjXgHLidsM](https://www.youtube.com/watch?v=nLjXgHLidsM)

[https://www.youtube.com/watch?v=QFLlEhoD600](https://www.youtube.com/watch?v=QFLlEhoD600)

[https://www.youtube.com/watch?v=svzUD1aHVf4](https://www.youtube.com/watch?v=svzUD1aHVf4)

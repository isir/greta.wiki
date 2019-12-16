- The Face Library Viewer module allows to create a facial expression, using configurable Action Units. These AUs are classified as follows :

- ❖❖Upper Face AUs (eyebrows and eyelids...)
- ❖❖Lower Face - Up / Down / Horizontal (Mouth openness or stretch...)
- ❖❖Lower Face - Oblique / Orbital (Smile and other mouth configuration...)
- ❖❖Misc (nose and cheek...)
![image](https://user-images.githubusercontent.com/39828754/47734494-b2404280-dc6a-11e8-8a39-134dfe322a68.png)

- By varying the values for different combinations of Action Units, we can create new facial expressions in the virtual agent. For example, to create the expression for 'surprise', the action units involved are 1,2,5 and 26. Refer to the following table to create any of these emotions in the virtual character's face.

![image](https://user-images.githubusercontent.com/39828754/47734502-b8362380-dc6a-11e8-9e6b-a8ecb66451c6.png)

- To compose a new facial expression, add the FaceLibrary Viewer module to the agent configuration window. You can find it in the configuration window under the 'ADD'; tab inside 'Tools' category.
- Connect it to the "Simple AU Performer" (Add / AU Performers / Simple AU Performer). In the off-the-shelf module, it is already available with as the "AU to FAP" node
- You can start editing the FaceLibraryViewer by changing the AU values interactively. Don't forget to save your modification. You can also create new ones.
- The new facial expression will be saved in <code><GRETA_DIR>/bin/BehaviorRealizer/facelibrary.xml</code>.
- You can also specify the intensity for each AU manually by modifying the file.
```xml
<expression class="faceexp" instance="new_expression1">
    <action name="AU1"/>
    <action name="AU2"/>
    <action name="AU5"/>
    <action intensity="0.5" name="AU25"/>
</expression>
```

- Whenever you do a change in a Library, you need to reload the Greta-Platform to be able to manipulate it. Libraries are loaded into the system only when it is first run.
![image](https://user-images.githubusercontent.com/39828754/47734518-be2c0480-dc6a-11e8-9e4b-b524eda76aac.png)

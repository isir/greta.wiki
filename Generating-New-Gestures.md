- In GRETA, gestures are the movements executed with the arms.
- To create a new gesture, use the Gesture editor module in the 'Tools' category.
- Connect it to the Behavior Realizer (Add / Behavior Realizer). The node is already available in the off-the-shelf module
- You can start editing the existing gesture. You can also create new ones.
![image](https://user-images.githubusercontent.com/39828754/47734538-c5531280-dc6a-11e8-932a-9d7896b2b0ca.png)

- The newly created gesture will be saved in ``BehaviorRealizer/gestuary.xml`` file. New gestures can be defined in this file using an xml description of the gestures.

In GretaModular, a naming convention is followed when creating gestures.
For the naming of gestures the rules are:

-          Category: the name of the category is always in LOWER letters

-          Name of gesture: nameofgesture_Pos_Hand_Adjective

A gesture is referenced by its category and its name/id.
The category is a single word, like performative or iconic for instance. The name contains several informations :

- The actual name of the gesture
- The type if it uses one (a position) or several (a complete gesture) phases. (POS= position, GES= gesture )
- If it uses one or both hands ( R= Right, L= Left, B= Both hands)
- An (optional) adjective to differentiate similar gestures ( eg: Strong, Medium, Low etc) 
```xml
<gesture category="<categoryName>" id="<actualName>_<Ges/Pos>_<B/R/L>%_<adjective>%">
</gesture>
```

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

- To add strokes for various phases during the gesture from the GestureEditor window, go to Gesture &gt; Add Keyframe. This will add a new stroke between the STROKE START and STROKE END.
- You can also specify the arms which are active during the gesture by selecting the checkboxes provided.
![image](https://user-images.githubusercontent.com/39828754/47734550-cc7a2080-dc6a-11e8-9109-827cc4164e07.png)

**Structure**

- Arm position defines the gesture arm position by specifying interactively X,Y,Z positions of the wrist in gesture space or by indicating touch point on the body.
- Hand Shape defines the hand shape key frame which is already defined in library.
- Hand Orientation defines the hand orientation by using different combination of directions.
- Curve Trajectory defines the trajectory for arm gesture by adding new key frames on the path.
- Expressivity parameters defines the expressivity that can influence the variation of a whole gesture. They are better explained in the page **Expressivity Parameters** 
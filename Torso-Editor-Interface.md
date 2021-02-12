Torso Editor Interface:
- create new torso keyFrame
- visualize the animation of torso movement predefined in TorsoGesture.xml

To visualize a predefined torso movement:
1)Open Greta

2)Open a configuration -> File->Open->Greta configurations : Basic configuration or others

3)Click on Character Manager

4)Click on Ajouter->Tools->Torso Editor

4.1) Connect Torso Editor with Behavior Realizer and MPEG4 Animatable

5)Click Reload on the Torso Editor Interface

6)To visualize a Torso Movement :

6.1) Select from the scroll menu one predefined Torso movement

6.2) Click on sendTorso


To create new Torso movement:
1)Change vertebras position: vt2,vt5,vt12,vl5  - It creates a KeyFrame
2) the ‘send’ button displays this KeyFrame. It does not create an animation.
3) to visualize the animation, this KeyFrame has to be stored in the TorsoGesture.xml as a torso movement
4) Since there is no save button, copy the whiteboard content (values of vt2..vl5) into the file TorsoGesture.xml
5) Follow the template of the other Torso Movement, change id and lexeme (those should be unique names)
6) to visualize the animation (and no longer only the KeyFrame), you need to quit Greta and start it again
7) If you select the torso movement from the scroll menu and select ‘sendTorso’ you can visualize the animation
8) It is possible to create more complex torso animation by adding keyframes for: strokeStart and strokeEnd 




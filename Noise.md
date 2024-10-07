# CAUTION: THIS PAGE IS OLD ENOUGH
# Please check [Idle behavior](https://github.com/isir/greta/wiki/Idle-behavior) for the updated version**

## Content

- [Blinking](#heading-1)
- [Standing Balance](#heading-1)

## [Blinking](#heading-1)

Blinking is a normal and physiologically important phenomenon. Blinking is the quick action of closing and opening your eyelid. It plays an essential role in keeping the eye moist and healthy, by spreading the tear film over the whole eye.

The agents of Greta platform blink their eyes. This signal is automatically introduced when the FaceKeyFramePerformer module is added in the modular configuration.
Once saved the created configuration, in the correspondent **.XML file** (`<GRETA_DIR>/bin/Configurations/` folder), it is possible see that the <element> FaceKeyframePerformer contain a **parameter** called **blinking** that is setted at **true** value automatically. If you want to **remove the eyes' blinking** will be necessary to set the parameter value to false and restart the platform and the related configuration.

<p align="center">
	<img alt="drawing" width="700" src="https://user-images.githubusercontent.com/39828750/51127864-d8678e80-1826-11e9-8262-9caffbfb9cc2.png">
</p>

## [Standing Balance](#heading-1)

Quiet standing appears to be static but there is actually a process of rocking from the ankle in the sagittal plane. The sway of quiet standing is often likened to the motion of an inverted pendulum [3].

To simulate this movement you can add the BodyHeadNoise module. You will find it in the input menu. (see figire below)

<p align="center">
	<img alt="drawing" width="700" src="https://user-images.githubusercontent.com/39828750/51129212-26ca5c80-182a-11e9-9778-b04b6d76d4ce.png">
</p>

Once added the module, it need to be connected to the MPEG4 module. Through a interface (you can see it once connect the module and select it) can be possible control the movement of the agent. You can decide to move head, torso or lower body. To enable one of these part or all of them will be necessary to check the correspondent box. Next to the each check box there is a box where can be possible set the movement intensity of the body part enabled with a positive double value ( starting from 0).

<p align="center">
	<img alt="drawing" width="700" src="https://user-images.githubusercontent.com/39828750/51129480-dbfd1480-182a-11e9-948d-eada69be15fc.png">
</p>
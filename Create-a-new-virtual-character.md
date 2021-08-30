## Content
- [Prerequisite](#heading-2)
- [1. Create the character](#heading-2)
- [2. Make the Autodesk character compatible with Ogre3D](#heading-2)
- [3. Add a character in Greta platform](#heading-2)
- [4. Add an agent in the Unity scene](#heading-2)

## [Prerequisite](#heading-2)

* Account Autodesk Character Generator: https://charactergenerator.autodesk.com/
* 3ds Max: https://www.autodesk.com/products/3ds-max/free-trial
* plugin to export the file in Ogre format: http://wiki.ogre3d.org/Easy+Ogre+Exporter
* NetBeans [How to use NetBeans with Greta](https://github.com/gretaproject/greta/wiki/How-to-use-NetBeans-with-Greta)

## [1. Create the character](#heading-2)

Via Autodesk Character Generator it is possible to chose the agent aspect. When a new character is created, make sure that the following parameter are set:

* **Name** : just give the name you want
* **Character Heigth** : chose the height
* **Poly Resolutions** : the highest resolution - High
* **Geometry** : Triangles
* **Textures** : Clothes
* **Facial Expressions** : Facial bone rig
* **Generate** : Generic .fbx
* **Skeleton Resolution** : High
* **Character Orientation** : Y-up

Once generate the character design, you can download the .fbx file.

## [2. Make the Autodesk character compatible with Ogre3D](#heading-2)

Import the fbx file in 3DS Max and make sure to set these parameters:

Include --> Animation --> Bone creation --> Bone conversion --> Leave as bones
Include --> Geometry --> select: "Smoothing Grooups"

<p align="center">
	<img alt="drawing" width="600" src="https://user-images.githubusercontent.com/39828750/58470293-a4d83180-8141-11e9-8d02-01de46b85261.png">
</p>

Select "OK" and you will see the agent on 3ds max scene. Go head and export the virtual agent.
Before export the agent create a folder with the character name in `<GRETA_DIR>/bin/Player/Data/media/<agent name>`. Inside this folder create a new folder that has to be called "export".

Now the agent can be export in the created "export" folder.
Make sure that when you export, in the option "Save as type", "OGRE Scene (*.SCENE)" has been selected (see figure below).

<p align="center">
	<img alt="drawing" width="600" src="https://user-images.githubusercontent.com/39828750/58470784-ba019000-8142-11e9-870b-092729b9c14d.png">
</p>

Select "OK" and set these parameters:

* **Ogre version**: Ogre 1.7
* **Ressources prefix**: empty
* **Material sub dir**: material
* **Texture sub dir**: bitmap
* **Mesh sub dir**: mesh
* **Program sub dir**: program
* **Y up axis**: select
* **Use shared deometry**: not select
* **Generate LOD**: not select
* **Build edges list**: not select
* **Build tangent**: not select

<p align="center">
	<img alt="drawing" width="300" src="https://user-images.githubusercontent.com/39828750/58471202-9a1e9c00-8143-11e9-9261-53f896621033.png">
</p>

## [3. Add a character in Greta platform](#heading-2)

Inside the folder https://github.com/gretaproject/greta/tree/master/tools there is "CorrectionMesh" project. Open the project with NetBeans and edit the java class "AutodeskCharacter":
* find the line: `static private String characterName = "francois"` and change the charactername with the name of the folder created at the previous step with inside the export folder;
* find the line: `static private String baseName = <type>`. When a new character is created, "body" should be used. But when a character can have several appearances (usually different outfits) then the name must be changed to not overwrite other meshes (including "body"). For example for Camille, three meshes were made: a "body" by default, a "football" (in football uniform) and a "patient" (in hospital patient's outfit).

Once these changes have been made the AutodeskCharacter.java class can be Run. When it stop check that in the folder `<GRETA_DIR>/bin/Player/Data/media/<agent name>` there are:
* <type></type>.material
* <type></type>.mesh
* <type></type>.skeleton
* some textures

The folder "export" is not useful anymore so it can be deleted.

It is then strongly recommended to copy the contents of the file .material without the first line in the file `<GRETA_DIR>/bin/Player/Data/media/autodesk.material`. You have to put the copied content before the last material named _Eye_trans.
We must also pay attention to duplicates. Especially in the case of characters with multiple appearances, the hair is in materials always having the same name. Also the .material file is no longer useful for you. You can delete it.

The last steps to add successfully the new agent in Greta are:
* in the Greta.ini file (`<GRETA_DIR>/bin/Greta.ini`) the Character definition has to be added:

`<AGENT NAME>= ./Common/Data/characters/<Agent name>.ini` (Example: `CAMILLE = ./Common/Data/characters/Camille.ini` )
* create the <Agent name>.ini file in the folder `<GRETA_DIR>/bin/Common/Data/characters/`.

 Replace <aspect> (ASPECT = <aspect>) with the folder name you create at the step 2 (`<GRETA_DIR>/bin/Player/Data/media/<agent name>`).

<p align="center">
	<img alt="drawing" width="500" src="https://user-images.githubusercontent.com/39828750/58476913-7adb3b00-8152-11e9-9013-d5149d49e18a.png">
</p>

* in the `<GRETA_DIR>/bin/Player/Data/agentList.xml` add the following lines:
```xml
<agent name="<aspect>" type="autodesk" scale="1">
	<all mesh="<nom du personnage>/<type>.mesh" />
</agent>
```

## [4. Add an agent in the Unity scene](#heading-2)

After the step 1. you will have a fbx file and some textures. To add the created agent in a Unity scene:
* create a folder with the character name inside the "Asset" folder;
* in the folder just creatd "Import a new asset" and select the .fbx file
* once added the asset, select it and go to the inspector. In the Materials section click on Extract textures and select the folder with the agent texture downloaded at the step 1 (1. Create the character).

<p align="center">
	<img alt="drawing" width="500" src="https://user-images.githubusercontent.com/39828750/58483401-8897bd00-8160-11e9-82f3-4bb4c41b3199.png">
</p>

To make the Unity and Greta comunicate see the page [GretaUnity](https://github.com/gretaproject/greta/wiki/GretaUnity).

For a more customized and realistic look in Unity, read the [following instructions](https://github.com/isir/gretaUnity/wiki/Create-a-new-virtual-character).
(author: Donatella Simonetti)

# Content
- [How to create a flat object](#heading-1)
  - [Pre requirements](#heading-2)
  - [How add the object in Greta Environment](#heading-2)
- [Blender2Ogre plugin](#heading-1)

# How to create a flat object

## Pre requirements

OgreXMLConverter: can convert a xml file in mesh and vice versa. Download XML converter for Windows this link: http://wiki.ogre3d.org/OgreXmlConverter 

  - Open CommandPrompt and write the following line:
    - cd ‘path folder OgreCommandLineTool’
    - OgreXMLConverter
    - OgreXMLConverter [options] sourcefile [destfile]
      - If you want just to convert, you can write: OgreXMLConverter sourcefile [destfile]

Note that each file you want to convert has to be in the same folder of OgreXMLConverter.exe.

## How add the object in Greta Environment

<code><GRETA_DIR>/bin/Player/Data/objectList.ini</code> --> every object (file .mesh) you want to create has to be put inside the environment and so has to be add in this list, giving it an id (i.e. object.chair) and write its path.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39828750/48547342-ac816880-e8ca-11e8-8c9c-2795e0bf8b18.png">
</p>
 
Once put the mesh file in the folder you mentioned in the file objectlist.ini, take into account that the mesh file need a file .material where it stored the information about the texture and color of the object. If the texture is made by an image, remember to put the image in format .png or .jpg.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39828750/48547390-c4f18300-e8ca-11e8-9d56-98aa3f697970.png">
</p>
 
Once created the file .mesh, the related file .material, add the object in objectlist.ini file. 
The last step is add the object in the xml environment:

<node id="Poster_elab">
<position x="-6.0" y="0.0" z="-1.8"/>
<orientation x="0.0" y="0.0" z="90.0"/>
<leaf id="Poster_elab" reference="object.Poster">
<size x="1.0" y="1.0" z="1.0"/>
</leaf>
</node>

The “reference” is the identifier you put in the list of the object while the "id" is a name you create for that object. 

# Blender2Ogre plugin
Pre-requirements: Blender
Steps to follow: 
* OgreXMLConverter: can convert a xml file in mesh and vice versa. Download XML converter for Windows this link: http://wiki.ogre3d.org/OgreXmlConverter ;
* Download Bleder3ogre file .zip: https://github.com/OGRECave/blender2ogre ;
* Export the file zip and copy the io_ogre folder in $BLENDER_DIR/scripts/addons folder;
* To set the correct path to OGRETOOLS_XML_CONVERTER config.py (in $BLENDER_DIR/scripts/addons/io_ogre); the path has to be the path of the folder you download in the first step where you have the .exe files;
* Open Blender. Go to: File/User Preferencies/Add-ons. At the bottom you find “install Add-on from File”. Click and find the io_ogre folder you copied in blender and click on config.py file to install the addon;
* Find the ogre addon just installed and enable it. Make sure that the path of OgreTools_xml_converter is the same you putted in the config.py file. If different change it.

<p align="center">
  <img src="https://user-images.githubusercontent.com/39828750/48547408-d5096280-e8ca-11e8-98e8-191f17fbd31c.png">
</p>
 
Now it is done and you can create the object in Blender and export them in .mesh format.

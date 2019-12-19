Greta is composed of several **Java projects**, you need to open them in your favorite Java IDE and **to build** them.
In this page we propose two different ways to build the java projects:
- via NetBeans
- via build script

The easiest solution for the general user can be via script, but if you are using the platform and you want to develop other modules I suggest to use NetBeans. 

- [Build via NetBeans](#heading-1)
- [Build via script](#heading-1)
  - [ANT Installation and Setup (in Windows)](#heading-2)
  - [Running the ANT Build Scripts](#heading-2)
  - [Basic](#heading-2)
  - [Conventions](#heading-2)
    - [JAR Output Name](#heading-3)
    - [JAR Output Directory](#heading-3)
    - [Java Version](#heading-3)
    - [Source Directory Name](#heading-3)
    - [Build Script File Name](#heading-3)
    - [Default Build Task](#heading-3)
    - [Directory of Class Files](#heading-3)
    - [Hygiene](#heading-3)
- [Not So Basic](#heading-1)

# Build via NetBeans
In order to build the projects, open NetBeans and select File --> Project Groups... --> New Group... -->Folder of Project --> Browse... to find and open the folder just downloaded from GitHub --> Create a Group.

Once open all the projects, select all of them and with the right button of the mouse select Build

<p align="center">
  <img alt="drawing" width="700" src="https://user-images.githubusercontent.com/39828750/52046882-1fa08f80-2548-11e9-96ec-f9b676778f57.png">
</p>

Now you are ready to run the Modular application.

# Build via script

## ANT Installation and Setup (in Windows)

You can download ANT from [https://ant.apache.org/](https://ant.apache.org/). Download the binary distribution, unzip it, and move it to a directory of your choice. After that, set these environment variables (if don't know how to do it, you can try to see this example video: https://www.youtube.com/watch?v=83SccoBYSfA ) all in the user variables section:
1. ANT_HOME: \<the-unzipped-ANT-directory\>
2. Path: add the \<the-unzipped-ANT-directory\\bin\>
3. JAVA_HOME: \<your-default-JDK-directory\> (you might already have this set)

You are ready to use ANT! (don't forget to close the existing command line windows, though)

## Running the ANT Build Scripts

To build from a clean state, open the command prompt, go to the <code><GRETA_DIR>/</code> directory on your pc and run this command: <code>ant build</code>

## Running the ANT Clean Scripts

To clean from a compiled state, open the command prompt, go to the <code><GRETA_DIR>/</code> directory on your pc and run this command: <code>ant clean</code>
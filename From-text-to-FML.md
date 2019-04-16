The **FMLAnnotator** module allows to write a simple text, or open a file where this text is stored, and translate it in an FML file that can be sent to the virtual agent and performed by it. 

<p align="center">
  <img alt="drawing" width="600" src="https://user-images.githubusercontent.com/39828750/56216802-650e2c80-6062-11e9-84a0-d26eddb7be96.png">
</p>

The only **connection** required is from the FMLAnnotator to the **BehaviorPlanner**.

From the figure below can be possible to see the interface of the FMLAnnotator module. 
<p align="center">
  <img alt="drawing" width="500" src="https://user-images.githubusercontent.com/39828750/56216053-01373400-6061-11e9-823a-835bc75b4eb9.png">
</p>

The text can be written directly on the textbox at the left or opening a file (Open Button to select the file). Then select the language(EN or FR) and push the Annotate button to have the FML message.

<p align="center">
  <img alt="drawing" width="500" src="https://user-images.githubusercontent.com/39828750/56217792-19f51900-6064-11e9-8f9e-9f05a81401f7.png">
</p>

**Note**
* chose the language before push the annotate button
* the text can be changed how many times wanted as well pushing the Annotate button to change the text in the FML 

The interface contains:
* **Open** button: to select the file with the text
* **Annotate** button: to translate the text in the textbox at the left in the FML file displayed in the textbox at the right
* **Language** combobox: the agent can speak in english or in french
* **show TM** (not implemented)
* **show pause** (not implemented)
* **show boundaries** (not implemented)
* **show DA** (not implemented)




The easiest way is to copy the folder "auxiliary/SampleModule" into new folder for exemple "auxiliary/**MyModule**".


It contains two module that takes input data from another module to forward it to the connected ones.

![image](https://user-images.githubusercontent.com/16133942/108232538-2b694980-7143-11eb-8cee-1967229b56d0.png)

To interact with other pre-existing modules, you have to think at what kind of data they give you or what kind of data you want to send.
A lot of pre-existing data format exist, and it's better to re-use them.

For exemple [the Intention interface](https://github.com/isir/greta/blob/master/core/Intentions/src/greta/core/intentions/Intention.java) is defined in the Intentions.jarn and this two interfaces define the communication : 
* [IntentionPerformer](https://github.com/isir/greta/blob/master/core/Intentions/src/greta/core/intentions/IntentionPerformer.java)
* [IntentionEmitter](https://github.com/isir/greta/blob/master/core/Intentions/src/greta/core/intentions/IntentionEmitter.java)

This connection is defined in the Modular.xml file.
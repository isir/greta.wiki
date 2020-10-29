##  (Under construction)

This page explains the integration of [ASR](https://github.com/isir/greta/wiki/Speech-Recognizer),  [Flipper2](https://github.com/hmi-utwente/Flipper-2.0)  and [Meaning Miner](https://github.com/isir/greta/wiki/Automatic-gestures-(MeaningMiner)) inside Greta.

### ASR
The Automatic Speech Recognizer (ASR) component identifies full phrase in the spoken language as a person is speaking, and converts them into machine-readable format.

### Flipper2.0 
Flipper2.0 (Flipper) is a dialogue engine that aims to help developers of embodied conversational agents (ECAs) to quickly and flexibly create dialogues. Flipper provides a technically stable and robust dialogue management system to integrate with other components of ECAs such as behaviour realisers.

### Meaning Miner
Meaning Miner focuses on representational gestures which are gestures used to accompany and illustrate the content of the speech. In particular, this component automatically produces metaphoric gestures that are aligned with the speech of the agent in terms of timing and meaning.


# Integration Demo
Asr-Flipper2.0-MeaningMiner demo can be launched using <code>"Greta - ASR Flipper2 and Meaning Miner.xml"</code> configuration file.
Flipper receives the input from speech recognizer, evaluates its templates, finds appropriate rules to fire, executes chosen rule, update information state, and finally sends generated FML messages (FML-APML message) to MeaningMiner component to be played with Greta. 
The interaction between different components (FlipperDemo, SpeechRecognizer, and MeaningMiner) happen using ActiveMQ messages at the port `61616` at localhost. These modules subscribe to or publish the messages using ActiveMQ topic as shown in the following three figures.

### Flipper2.0 Configuration in Greta

![flipperDemoConfig](https://user-images.githubusercontent.com/318607/97530671-ec0bc700-19b2-11eb-8567-1446d0504bef.png)

### ASR configuration in Greta 

![speechReco config](https://user-images.githubusercontent.com/318607/97531566-ba93fb00-19b4-11eb-9c96-e99ecec2f037.png)


### Meaning Miner Configuration 

![MeaningMinerConfig](https://user-images.githubusercontent.com/318607/97530973-81a75680-19b3-11eb-8267-86c182b3ef3c.png)



### Class Diagram 

![flipper Demo Class diagram](https://user-images.githubusercontent.com/318607/97475378-77eb0800-194d-11eb-9854-f9f4a3d5818c.png)






## Adapting Flipper2.0 for Greta 
The original Flipper uses the absolute path of the ClassLoader to read the specified files (e.g., templates, behaviors etc.). It results in an issue to use this as a library (jar) inside Greta. 
Thus we have modified the original Flipper code a little bit in order to replace the absolute path of the classLoader, with the relative path using fileInputStream. 

For example, 

	InputStream libStream  = this.getClass().getClassLoader().getResourceAsStream(libPath);

is replaced by 

         InputStream libStream = null;
                    try {
                        libStream = new FileInputStream(libPath);
                    } catch (FileNotFoundException ex) {
                        Logger.getLogger(TemplateController.class.getName()).log(Level.SEVERE, null, ex);
                    }


This change is affected in the following flipper source files: `TemplateController.java` and `Database.java`.
The newly generated Flipper2  jar library is compatible to be used as a library.

## More about Flipper2.0 Dialogue Manager		

Different functionalities and an example to explain how the flipper templates work is described in the following paper.

       @inproceedings{flipper2_IVA18_VanEtAl, 
        author = {van Waterschoot, Jelte and Bruijnes, Merijn and Flokstra, Jan and Reidsma, Dennis and Davison, Daniel and Theune, Mari\"{e}t and Heylen, Dirk},
        title = {Flipper 2.0: A Pragmatic Dialogue Engine for Embodied Conversational Agents},
        year = {2018},
        publisher = {Association for Computing Machinery},
        doi = {10.1145/3267851.3267882},
        pages = {43–50},
        numpages = {8},
        series = {IVA '18}
        }

The Flipper2.0 enables the user to specify XML-Templates which, based on an Information State (IS) of the current situation, can modify this Information State and execute behaviour. The Templates specify what to do and when.

The documentation about flipper templates can be found at: https://github.com/ARIA-VALUSPA/Flipper/wiki/manual 

This document first describes the structure of the Templates, and how to create new templates. Then it describes how the system works, and it will describe the general structure of the system. 


###  Behaviour Selection 
The most important task of the Flipper is to select the templates to execute. This selection is done each time the Templates are evaluated. How often this is done depends on the user. When evaluating the Templates, the flipper will take the Information State and check the preconditions of all stored Templates. Based on the results, it will take the following actions:
*	Templates without a Behaviour element (which only update the IS) are always executed.
*	If there are 0 Templates with a Behaviour:
*	Templates with a Behaviour that fulfill all preconditions except a trigger will be prepared.
*	No behaviour is executed at this moment.
*	If there are multiple Behaviours with the highest quality-value, then 1 is chosen randomly.

### Integrating the system
When integrating this system into your own project, the following steps have to be taken:
* 	Write your templates in XML, and put those files in the 'templates' directory.
*	Write the functions you specified in the Templates. 
	
### 	In your project:
*	Write BehaviourClasses in your project that perform the behaviours you specified in the Templates
*	Create a new TemplateController, give it the names of the Template-files
*	Create an InformationState and keep it up-to-date.

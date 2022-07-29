# Overview

This module is the result of the ongoing implementation of an incremental approach in GRETA. The end goal is to give the agent the opportunity to react and adapt during a conversation, given specific event such as an interuption or an emotional response. 

# Content

The Incrementality package is composed of the following new modules:
* __Incremental Realizer V2__: Modified version of the basic realizer that takes in a list of signals, generate keyframes and separate them into chunks (groups based on keyframe starting time). It then uses a dedicated thread to send keyframes chunks one by one according to their temporality.
* __Incremental Realizer Interaction__: Module that allows to interact with the realizer by sending interuption command.

It also contained the following discontinued modules, created as part of the devolpment but not used anymore:
* __Signal Scheduler__: Interfaces between the realizer and the planner. First, it will take the list of Signals sent by the Planner and parse it into groups (bursts) of signals based on their starting time. Then it will schedule the bursts and send them to the realizer according to their starting time.
* __Incremental Realizer__: Takes in bursts of signal and generates keyframes (it does not make modifications to the signals).
* __Incremental Realizer Feedback__: Feedback between Incremental Realizer and Scheduler signaling when the Realizer is available, assured by two interfaces (Emitter and Receiver)

# How to use

Add the two modules that can be found under the _Add > Incrementality_: <br>
![Incrementality module menu](https://user-images.githubusercontent.com/19309307/181706165-2a77ce7e-15f6-4cf6-94e9-f2bcf651d534.png)

Connect the module like so: _Behavior Planner -> Incremental Realizer V2_ <- Incremental Realizer Interaction <br>
![Incrementality module connexion](https://user-images.githubusercontent.com/19309307/181708618-12c47c09-853a-495c-8967-7863079d3b9a.PNG)

You can also use the configuration file under _File > Open > Greta - Incrementality Testing.xml_ <br>
![Incrementality config file](https://raw.githubusercontent.com/sgraux/greta/incrementality/Wiki%20pictures/Config%20file.png)


Once the two modules are set and linked as shown in the pictures above, you can send FML files like you would do normaly.

# Feedback Architecture

In the following illustration, you can see how the relation between the Scheduler and the Incremental Realizer works as well as a basic step by step representation of the processing they do:

![Feedback Architecture](https://user-images.githubusercontent.com/19309307/167425874-9e2a2a6c-5716-4a67-bb89-b03ec11d9c05.png)

# Current Keyframe Retrieving Method

In order to try and get better links between keyframe, the retrieving method in the Incremental Realizer for the current keyframes had to be changed to account for possible stored gesture signals. For that, we had to move away from the older method using stored previous keyframes, because adding stored gesture signals would throw off the retrieving method.<br><br>
Therefor, the new method uses ID stored in keyframes letting us know what signal they originated from. With that, we can retrieve all keyframes that originated from the current burst of signals. The illustration below shows how that retrieving method works:

![Current Keyframe Retrieving method based on ID](https://user-images.githubusercontent.com/19309307/167428269-25015ef0-2a39-4db3-a2f8-7eba8ce61206.png)

# Dev Log

In this section will be briefly presented what has been tried or tested in past version of the implementation and what future tests will be. The goal is to provide a better understanding and some information for further development. 

## Past version

* Signal scheduler parser version 1: used to treat signals without making sure they are temporized resulting in gesture signals having a starting time of 0.00. That lead to moving the step 1 from the realizer to the Signal Scheduler. 
* Individualized threads for signal bursts: used threads to manage signal bursts resulting in each signal burst having its own thread. The use would have been to be able to synchronize sending bursts using threads. Since threads weren't vital to achieve that, they have been deprecated. 
* Saved generated keyframes to test the impact of realizer sorting: tested how the sorting on keyframes in the realizer impacted the fluidity between keyframes. Deprecated because fluidity seams to come from the treatment of signals resulting in the creation of keyframes.
* Retrieving current keyframe method: used to generate keyframe once for Previous + Current + Next bursts and once for Current alone in order to retrieve Current keyframes linked with Previous and Next. Changed to only Current keyframes and retrieving based on ID to make it easier to process and to account for possibly saved gesture signals. (cf illustration bellow)

![Old Current Keyframe Retrieving Method](https://user-images.githubusercontent.com/19309307/167427740-78b64645-6e22-463c-ad16-cda231d1f437.png)

## Future tests

* Comparing frames between normal execution and incremental execution searching for differences
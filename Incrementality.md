# Overview

This module is the result of the ongoing implementation of an incremental approach in GRETA. The end goal is to give the agent the opportunity to react and adapt during a conversation, given specific event such as an interuption or an emotional response. 

# Content

The Incrementality package is composed of two new modules:
* __Signal Scheduler__: Interfaces between the realizer and the planner. First, it will take the list of Signals sent by the Planner and parse it into groups (bursts) of signals based on their starting time. Then it will schedule the bursts and send them to the realizer according to their starting time.
* __Incremental Realizer__: Takes in bursts of signal and generates keyframes (it does not make modifications to the signals).

# How to use

Add the two modules that can be found under the _Add > Incrementality_: <br>
![Incrementality module menu](https://raw.githubusercontent.com/sgraux/greta/incrementality/Wiki%20pictures/ajouter%20incrementality%20module.png)

Connect the module like so: _Behavior Planner -> Signal Scheduler -> Incremental Realizer_ <br>
![Incrementality module connexion](https://raw.githubusercontent.com/sgraux/greta/incrementality/Wiki%20pictures/Module%20connexion.PNG)

You can also use the configuration file under _File > Open > Greta - Incrementality Testing.xml_ <br>
![Incrementality config file](https://raw.githubusercontent.com/sgraux/greta/incrementality/Wiki%20pictures/Config%20file.png)


Once the two modules are set and linked as shown in the pictures above, you can send FML files like you would do normaly.

# Dev Log

In this section will be briefly presented what has been tried or tested in past version of the implementation and what future tests will be. The goal is to provide a better understanding and some information for further development. 

## Past version

* Signal scheduler parser version 1: used to treat signals without making sure they are temporized resulting in gesture signals having a starting time of 0.00. That lead to moving the step 1 from the realizer to the Signal Scheduler. 
* Individualized threads for signal bursts: used threads to manage signal bursts resulting in each signal burst having its own thread. The use would have been to be able to synchronize sending bursts using threads. Since threads weren't vital to achieve that, they have been deprecated. 
* Saved generated keyframes to test the impact of realizer sorting: tested how the sorting on keyframes in the realizer impacted the fluidity between keyframes. Deprecated because fluidity seams to come from the treatment of signals resulting in the creation of keyframes.

## Future tests

* Feedback mechanism between the Realizer and the Scheduler
* Testing the use of feedback based timing method for the Scheduler
* Using neighboring signals to try and generate smoother links between keyframes
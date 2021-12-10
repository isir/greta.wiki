# Overview

This module is the result of the ongoing implementation of an incremental approach in GRETA. The end goal is to give the agent the opportunity to react and adapt during a conversation, given specific event such as an interuption or an emotional response. 

# Content

The Incrementality package is composed of two new modules:
* __Signal Scheduler__: Interfaces between the realizer and the planner. First, it will take the list of Signals sent by the Planner and parse it into groups (bursts) of signals based on their starting time. Then it will schedule the bursts and send them to the realizeraccording to their starting time.
* __Incremental Realizer__: Takes in bursts of signal and generates keyframes (it does not make modifications to the signals).

# How to use

Add the two modules that can be found under the _Add > Incrementality_: <br>
/* Image of add module menu */

Connect the module like so: _Behavior Planner > Signal Scheduler > Incremental Realizer_ <br>
/* Image of modules connection */

You can also use the configuration file under _File > Open > Greta - Incrementality Testing.xml_ <br>
/* Image of configuration file */
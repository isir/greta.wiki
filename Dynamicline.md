## Content
- [Dynamicline](#heading-2)
- [How to use the Dynamicline in Greta](#heading-2)
- [References](#heading-2)

In contrast, there can be some events or situations in which one’s general tendencies change, and one gestures in a greatly diﬀerent way. For example a person that never makes hand/arm gestures while talking may change their behavior if they are very angry at someone. This is why it is not enough to build ECAs which have only general behavior tendencies. 
The agent’s **general behavior tendencies should be modulated by other factors**.   

the concept of **Dynamicline** embodies the concept of **agent’s local behavior tendencies**.
 
The Dynamicline is a set of parameters that derives both from the agent’s Baseline and current communicative intention. 
Both Baseline and Dynamicline are deﬁned on the same set of parameters but the concepts is diﬀerent, because the **Baseline is a static global parameter** while the **Dynamicline is a dynamically changing element**. They can be modeled in exactly the same way.

<p align="center">
  <img lt="drawing" width="500" src="https://user-images.githubusercontent.com/39828750/52059553-6acb9a00-256a-11e9-9161-de3b75313e7d.png">
</p>

The Dynamicline is computed from the Baseline at runtime. This process is executed by the Behavior Quality Computation (BQC) module. The input of the system is the agent’s Baseline, which is a constant, and its current communicative intention. Each time the communicative intention varies the BQC module computes a new Dynamicline for the agent.

The computation of the agent’s **Dynamicline consists in “applying”** some behavior qualiﬁers to the agent’s Baseline. These behavior qualiﬁers allow us to deﬁne **mathematical operations** (Addition - ADD, subtraction - SUB, multiplication - MULT, division, scaling ) to be performed **over the parameters contained in the agent’s Baseline each time a certain intention must be communicated**.

## How to use the Dynamicline in Greta

The Dynamicline xml file is stored in the folder <code><GRETA_DIR>/bin/BehaviorPlanner/Qualifier/</code>. In the file can be added the matematical operations to perform over the parameters for a specific intention.

Below an example of behavior qualifier for an intention:

<p align="center">
  <img lt="drawing" width="700" src="https://user-images.githubusercontent.com/39828750/52061930-cd736480-256f-11e9-89ac-ec094b25f8ab.png">
</p>  

When this intention (_belief-relation-enumerate_) is performed, the repetition parameter (_REP_) is set to _1_ and the gesture, head, gaze, face and torso signals will be repeted more times.

The behavior qualifier below allow to _ADD_ a value of _100_ to the exixting baseline _SPC_ value but just for the gesture signals in that intention (_certainty-certain_)  

<p align="center">
  <img lt="drawing" width="700" src="https://user-images.githubusercontent.com/39828750/52063252-88046680-2572-11e9-97cc-96500b7fd3fd.png">
</p> 

In the character .ini files (<code><GRETA_DIR>/bin/Common/Data/characters/</code>) can be possible the qualifier file to consider for the dinamicline. In these file should be the attribute QUALIFIER. If the QUALIFIER isn't in the character specific ini file, it will be in default.ini file. So for all the characters is take the default qualifier. 

But if you want to specify a different qualifier you can add the attribute QUALIFIER to the character .ini file and assign to it the qualifier the file path, like in the example below

`QUALIFIER=./BehaviorPlanner/Qualifier/qualifier_camille `

Remember that when you modify the qualifier file or the ini files, to actually see the modification in the performing intention you must close and restart the application. 

## References
* M. Mancini and C. Pelachaud, _Dynamic behavior qualiﬁers for conversational agents_, Proceedings of the 7th International Conference on Intelligent Virtual Agents, 17-19 September 2007, Paris, France
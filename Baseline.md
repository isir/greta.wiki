## Content
- [Baseline](#heading-2)
- [How to change Baseline in Greta](#heading-2)

The Baseline of an agent is deﬁned as a set of ﬁxed parameters (**Expressivity Parameters**) that represent the agent’s general, underlying behavior tendencies. It is a static global parameter. 

A Baseline (or Dynamicline) is a list of modalities. A modality is composed of a preference value and a list of expressivity parameters.

We report two examples of Baseline. 
The ﬁrst represents an agent that has a tendency to equally use its modalities and that is highly activated on each modality:

<p align="center">
  <img alt="drawing" width="450" src="https://user-images.githubusercontent.com/39828750/52051578-449aff80-2554-11e9-9004-32192ef01e27.png">
</p>

Lines 2, 11 and 20 deﬁne the modality preference, while lines 03-07, 12-16 and 21-25 contain the values of the expressivity parameters for each modality. 

The Baseline below instead refers to an agent which is less active. This can be deduced from the OAC parameter for each modality: they are all equal to 0.2 which is quite a low value. Moreover, the agent’s expressivity is diﬀerent: movements are more contracted (the SPC parameter is lower on each modality), slower (TMP is lower), smoother (FLD is higher), weaker (PWR is lower).

<p align="center">
  <img alt="drawing" width="450" src="https://user-images.githubusercontent.com/39828750/52051612-5bd9ed00-2554-11e9-90db-a5df374824ab.png">
</p>

## How to change Baseline in Greta

The Baseline .xml files are stored in the folder <code><GRETA_DIR>/bin/BehaviorPlanner/Baseline/</code>. 
Below an example of a generic baseline:

<p align="center">
  <img alt="drawing" width="800" src="https://user-images.githubusercontent.com/39828750/52052667-65b11f80-2557-11e9-9e9e-ef8c0b2744ac.png">
</p>

In the Baseline the expressivity parameters are specified for each type of non-verbal behavior.

The Baseline used for each character is specified in the character .ini file (in the folder <code><GRETA_DIR>/bin/Common/Data/characters/</code>). In these files there is an attribute BASELINE that has the path of the file took as baseline. You can change the value of this attribute with the path of the baseline file that you want to use. 
If you change the value of this attribute when the platform is running, to see the modification you should stop and restart the platform. 

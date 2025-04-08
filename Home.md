# Greta: Embodied Conversational Agent

[![Greta Agent](https://github.com/user-attachments/assets/d2908e0a-59f9-45fa-9f30-34c4af1d8aaa)](https://github.com/user-attachments/assets/d2908e0a-59f9-45fa-9f30-34c4af1d8aaa)

## What is Greta

***Greta*** is a real-time three dimensional embodied conversational agent with a 3D model of a woman compliant with MPEG-4 animation standard. It is able to communicate using a rich palette of verbal and nonverbal behaviours. Greta can talk and simultaneously show facial expressions, gestures, gaze, and head movements.

Two standard XML languages FML and BML allows the user to define her communicative intentions and behaviours based on standard architecture.

For architecture detail (FML, BML, SAIBA architecture):
- https://doi.org/10.1007/11821830_17
- https://scholar.google.com/scholar_url?url=https://www.academia.edu/download/51949075/w16.pdf%23page%3D13&hl=en&sa=T&oi=gsb-gga&ct=res&cd=0&d=14132882964660174058&ei=-fl7Z5ufKtXEy9YPhYqRoAY&scisig=AFWwaebbuUf7wJClz7itk5NNB4DdSAIBA

Greta can be used with different external TTS softwares. Currently she can speak various languages: English, Italian, French, German, Swedish and Polish.

Greta is used in various projects: [ANIMATAS](https://www.animatas.eu), [ARIA-VALUSPA](https://aria-agent.eu), [Council-of-Coaches](https://council-of-coaches.eu), [ILHAIRE](https://cordis.europa.eu/project/id/270780/results/fr), [REVERIE](https://cordis.europa.eu/project/id/287723/fr), [SSPNet](https://cordis.europa.eu/project/id/231287/fr), [TARDIS](https://cordis.europa.eu/project/id/288578), [VERVE](http://gv2.scss.tcd.ie/VERVE/), and national French projects: A1:1, [Acorformed](http://www2.lpl-aix.fr/~acorformed/), Anipev, CECIL,IMMEMO, GV-LEX, [Impressions](https://anr.fr/Projet-ANR-15-CE23-0023), [MOCA](https://anr.fr/Projet-ANR-12-CORD-0019), [Social-touch](https://socialtouch.hds.utc.fr/), TAPAS ([French/English](https://anr.fr/Projet-ANR-19-JSTS-0001), [Japanese](https://projectdb.jst.go.jp/grant/JST-PROJECT-19203499/)). It is integrated in several open-source architectures for human-agent interaction: [ARIA-VALUSPA/AVP](https://github.com/ARIA-VALUSPA/AVP), [SEMAINE](https://github.com/SEMAINE), [Agents United Plateform](https://www.agents-united.org/), and lately in [IAVA](https://github.com/jieywoo/IAVA).

## Demonstration

1. [Demo video](https://user-images.githubusercontent.com/49474878/132516042-2bdfc9a5-8414-4589-88fd-bf3186221f43.mp4)
2. [Slides on functionalities and video (Jan 2025)](https://drive.google.com/drive/folders/1NP0qg26Ro5nJN6Eft1ZpDutv16-gxils?usp=drive_link)

## Content of the wiki pages

The wiki is structured in order to give you enough knowledge to use the Greta platform. As you can see in the sidebar at right the wiki is divided in 2 areas:
* ***Getting started with Greta***: here you will find tutorials about how install the platform and getting start with it. It will give you a guide in the installation's steps and also examples to how use the platform, generate gestures, facial expressions, hand shapes and instances for interacion;
* ***Functionalities***: in this section you will have more details about the modules of the platform, what are thier functionalities and how to use them;

We have another repo: [greta-lgpl](https://github.com/isir/greta-lgpl) which is the LGPL version, the version before September 2024. Some of the latest functionalities might not be included.

## Communication ports (Last updated: 8 April, 2025)

### List of ports

| Port   | Connection (left: server, right: client) | Comment                                   |
| ------ | ----------------------------------------- | ----------------------------------------- |
| 1234   | LM-studio - Mistral.py                    | when you run LLM locally                   |
| 3150   | meaning_miner_adapter_server.py - meaning_miner_adapter_client.py | MeaningMiner                               |
| 4000   |                  | Conflict: Mistral, ASAP                               |
| 4040   | DeepGramFrame.java - DeepGram.py           | DeepGram ASR                              |
| 4444   | opensmile_greta.py - realtime_PerceptNGen.py | ASAP, send/receive OpenSmile features                                      |
| 5000   | OpenFaceOfflineZeroMQ.exe - any          | send user's AU by OpenFace                    |
| 5560   | OpenFaceOutputStreamReader.java - RealTimePipeFinal.py      | MODIFF, transmit user's AU by OpenFace to python                   |
| 5561   | RealTimePipeFinal.py - MODIFFFrame.java      | MODIFF, send generated AU to java from python                    |
| 5960   | turnManagement.java - turnManager.py      | TurnManagement, receive feedback from java in python                   |
| 5961   | turnManagement.java - turnManager.py      | TurnManagement, send turn-taking behaviors from python to java             |
| 8087   | SpeechRecognizerFrame.java - nothing      | GoogleASR receiver                         |
| 8088   | SpeechRecognizerFrame.java - nothing      | GoogleASR receiver                         |
| 9000   | mic_server.py - any                       | Microphone                                  |
| 50200   | RealTimePipeFinal.py - "MICounselorIncrementalDA - Drinking.py"      | MODIFF, ExternalTensorClient for DA, server1                    |
| 50201   | RealTimePipeFinal.py - "MICounselorIncrementalDA - Drinking.py"      | MODIFF, ExternalTensorClient for DA, server2                    |
| 61616  | Broker.java - any                         | ActiveMQ                                  |

### Note

* MODIFF-MI: adaptive facial expression
* MI: motivational interview
* MM: meaning miner

## Previous project

- Psyclone: [http://www.mindmakers.org/projects/Psyclone/](http://www.mindmakers.org/projects/Psyclone/)
- Semaine: [http://sourceforge.net/projects/semaine/](http://sourceforge.net/projects/semaine/)

### Others

* [https://greta-github.readthedocs.io/en/latest/](https://greta-github.readthedocs.io/en/latest/)
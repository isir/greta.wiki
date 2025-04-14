## List of contents

- [Animation](https://github.com/isir/greta/wiki/Technical-Specifications/#animation)
  - [Face](https://github.com/isir/greta/wiki/Technical-Specifications#face)
  - [Body](https://github.com/isir/greta/wiki/Technical-Specifications#body)
  - [Hand](https://github.com/isir/greta/wiki/Technical-Specifications#hand)
  - [Body topology](https://github.com/isir/greta/wiki/Technical-Specifications#body-topology)
- [Communication port](https://github.com/isir/greta/wiki/Technical-Specifications#communication-ports)
- [Abbreviations](https://github.com/isir/greta/wiki/Technical-Specifications#abbreviations)

## Animation

| Component    | value |
| -------- | ------- |
| Coordinate system  | [MPEG-4 FBA](https://visagetechnologies.com/uploads/2012/08/MPEG-4FBAOverview.pdf) |

### Face

| Component    | value |
| -------- | ------- |
| Number of parameters | 66 |

### Body

| Component    | value |
| -------- | ------- |
| Number of parameters | 196 |

### Hand

| Component    | value |
| -------- | ------- |
| Digrees of freedom (for each hand) | 29 |

### Body topology

![image](https://github.com/user-attachments/assets/afd41d88-b749-4c40-b956-e865cc963c04)

## Communication ports

(Last updated: 8 April, 2025)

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

## Abbreviations

| Abbreviation | full name | comment |
| -------- | ------- | ------- |
| FAP | face animation parameter | from MPEG-4 FBA |
| BAP | body animation parameter | from MPEG-4 FBA |
| MODIFF-MI | | adaptive facial expression |
| MI | motivational interview | |
| MM | meaning miner | module for gesture generation |
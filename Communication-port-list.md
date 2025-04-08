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
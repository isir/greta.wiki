Microphone module to stream audio signals from one microphone to many modules.

# Installation
- Install conda or anaconda from [[https://www.anaconda.com/]]
- Install python3 (usually installed with anaconda but not for some reasons [e.g. Path to "python.exe" is not set globally])
- You can test it by loading [Greta - Microphone - backchannel.xml](https://github.com/isir/greta/blob/master/bin/Configurations/Greta/Advanced/Greta%20-%20Microphone%20-%20backchannel.xml) from Modular.jar. If it is correctly installed, Greta will do some nodding to your utterance.

# Usage
- In Modular.jar, add Microphone module from Add->Input->Microphone
- Once you added the Microphone module, stream server is ready to connect (default protocol is TCP at port 9000 of localhost)
- You can modify the port number by replacing with your favorite number at the Microphone module in Modular.jar and press update button
- For more details, please check the following sources
  - Microphone java project at https://github.com/isir/greta/tree/master/auxiliary/Microphone
  - Python source code at https://github.com/isir/greta/tree/master/bin/Common/Data/microphone

# Screenshot
![Screenshot 2024-09-27 122242](https://github.com/user-attachments/assets/4ae6b7fd-c1f6-4ee3-b93e-cab5b6681160)
![Screenshot 2024-09-27 122137](https://github.com/user-attachments/assets/1992d7e0-924d-4124-8861-9cb4c31c0f7d)


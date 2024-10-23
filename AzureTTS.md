## About

AzureTTS module is a multilingual TTS module of Greta platform, powered by [Microsoft Azure Speech Service](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/).

Please refer the supported languages from [here](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=tts).

There are still several technical limitations, please check known issue section of this page.

## Installation

0. Make sure you have installed python3 and conda. Usually you can install both at once by installing [anaconda](https://www.anaconda.com/).

1. You need to create [Azure account](https://azure.microsoft.com/en-us/get-started/azure-portal) and [create a Speech resource](https://portal.azure.com/#create/Microsoft.CognitiveServicesSpeechServices). Please refer prerequisite of [this webpage](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/get-started-text-to-speech?tabs=windows%2Cterminal&pivots=programming-language-python)

2. Create 'SPEECH_KEY.txt' and 'SPEECH_REGION.txt' in [bin/Common/Data/AzureTTS](https://github.com/isir/greta/tree/master/bin/Common/Data/AzureTTS) and put your credential information into the corresponding text files.

## Usage

1. Place AzureTTS module from the menu bar of the Modular.jar (Add -> TTS -> AzureTTS) and connect to TTS module as shown in the screenshot bellow.

2. From the AzureTTS window, select your favorite voice (You can add other choices by the additional steps explained later in this page).

3. If you want to use language which is not competible with UTF-8 encoding (e.g. French), you need to select Greta's character language as well. You can change it from CharacterManager window. At this moment, we added exception handling only for French (ISO-8859-1). If you want to add other exception handlings, please check and modify [this file](https://github.com/isir/greta/blob/master/auxiliary/TTS/AzureTTS/src/greta/auxiliary/tts/azuretts/AzureTTS.java).

4. Now, you can send any message as same as other TTS modules, but with your favorite language!

## Known issues

- Voice generation time is longer than other TTS (minimum about 1 second)
- Small pause might be inserted at the point of each TimeMarker (especially troublesome for word-level TimeMarkers)
- Some voices don't support mouth shape (viseme) generation, which resulted in no mouth movement (please check [here](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=tts#viseme))

## Technical reference

- [Frame implementation file](https://github.com/isir/greta/blob/master/auxiliary/TTS/AzureTTS/src/greta/auxiliary/tts/azuretts/AzureTTSFrame.java)
- [Main implementation file](https://github.com/isir/greta/blob/master/auxiliary/TTS/AzureTTS/src/greta/auxiliary/tts/azuretts/AzureTTS.java)
- Actual call is based on python programs [here](https://github.com/isir/greta/tree/master/bin/Common/Data/AzureTTS)


![AzureTTS](https://github.com/user-attachments/assets/d67791aa-06b5-462b-a181-a2285e6999f4)

![AzureTTS2](https://github.com/user-attachments/assets/48a10bf1-f788-4a5b-b207-6727aae06dae)

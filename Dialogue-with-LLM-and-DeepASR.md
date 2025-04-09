A Full demo configuration is available at Greta - Mistral - NVBG - MM - DeepGram(ASR) - Cereproc.yaml

![Capture d’écran 2024-11-07 153752](https://github.com/user-attachments/assets/679a5d0e-1050-404a-ba54-474231dd6d33)


This demo allows us to communicate with Mistral through Greta; the ASR module automatically listens and sends the request to the Mistral module (see below).
If you want to use functionality of automatic gesture generation, please modify the configuration refering [here](https://github.com/isir/greta/wiki/Automatic-gestures)

# ASR integration

- A DeepASR module can be linked to an LLM module, in this case, the transcribed speech is automatically sent to the LLM module and processed by it
- A DeepASR module can be linked to a Feedback module; in this case, if automatic speech is enabled, then the DeepASR module will automatically listen until Great starts talking and start listening again when Great is done talking.
 - The Feedback module can be replaced by any turn-tacking module

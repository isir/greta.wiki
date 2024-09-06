A Full demo configuration is available at Greta - Mistral - NVBG - MM - DeepGram(ASR) - Cereproc.yaml

![image](https://github.com/user-attachments/assets/9bdae0bc-0a5d-4971-a5df-31baa366a42e)


This demo allows us to communicate with Mistral through Greta; the ASR module automatically listens and sends the request to the Mistral module (see below).
This demo can be used with automatic gestures by enabling NVBG or Mistral.

# ASR integration

- A DeepASR module can be linked to an LLM module, in this case, the transcribed speech is automatically sent to the LLM module and processed by it
- A DeepASR module can be linked to a Feedback module; in this case, if automatic speech is enabled, then the DeepASR module will automatically listen until Great starts talking and start listening again when Great is done talking.
 - The Feedback module can be replaced by any turn-tacking module

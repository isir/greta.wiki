A Full demo configuration is available at Greta - Demo - Mistral incremental - MM - ASR - Cereproc.yaml

![demoCongif](https://github.com/user-attachments/assets/859a322f-f49f-44c6-83e1-019c2b278d30)

This demo allows us to communicate with Mistral incrementally (sentence by sentence) through Greta; the ASR module automatically listens and sends the request to the Mistral module (see below).
This demo can be used with automatic gestures by enabling NVBG or Mistral.

# ASR integration

- A DeepASR module can be linked to an LLM module, in this case, the transcribed speech is automatically sent to the LLM module and processed by it
- A DeepASR module can be linked to a Feedback module; in this case, if automatic speech is enabled, then the DeepASR module will automatically listen until Great starts talking and start listening again when Great is done talking.
 - The Feedback module can be replaced by any turn-tacking module

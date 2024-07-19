A Full demo configuration is available at Greta - Demo - Mistral - MM - ASR - Cereproc.yaml

![demoConfig](https://github.com/user-attachments/assets/2d5d5f75-c5c3-4560-bc8b-a6a072bc72ce)

This demo allows us to communicate with Mistral through Greta; the ASR module automatically listens and sends the request to the Mistral module (see below).
This demo can be used with automatic gestures by enabling NVBG or Mistral.

# ASR integration

- A DeepASR module can be linked to an LLM module, in this case, the transcribed speech is automatically sent to the LLM module and processed by it
- A DeepASR module can be linked to a Feedback module; in this case, if automatic speech is enabled, then the DeepASR module will automatically listen until Great starts talking and start listening again when Great is done talking.
 - The Feedback module can be replaced by any turn-tacking module

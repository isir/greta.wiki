
# WARNING!!!: THIS PAGE IS UNDER CONSTRUCTION


Configuration example with ASR, LLM, VAP-based turn management, MODIFF facial expression generator.

[Screen shot of Configuration]

## Installation

- [ASR (DeepGram)](https://github.com/isir/greta/wiki/DeepGram#installation).
- [LLM (Mistral)](https://github.com/isir/greta/wiki/Mistral-incremental#installation)
- [Turn management (VAP)](https://github.com/isir/greta/wiki/Turn-Management#common-installation).

## Usage

1. In Modular.jar, add the following modules:
> - Feedbacks module from [Add -> Feedbacks -> Feedbacks]
> - Capture Controller module from [Add -> Player -> Capture Controller]
> - DeepGramContinuous module from [Add -> Dialogue -> DeepASR -> DeepGramContinuous]
> - Variant of incremental LLM module (Mistral Incremental, MI Counselor Incremental) from [Add -> Dialogue -> LLM -> ...]
> - Microphone module from [Add -> Input -> Microphone]
> - TurnManagementContinuous module from [Add -> Input -> Dialogue -> TurnManagementContinuous]
2. Create the following connections in Modular.jar: 
> - Capture Controller -> Ogre Player
> - Behavior Realizer -> Feedbacks
> - Feedbacks -> TurnManagementContinuous
> - Feedbacks -> DeepGramContinuous
> - DeepASR -> TurnManagementContinuous
> - TurnManagementContinuous -> BehaviorPlanner
> - TurnManagementContinuous -> Incremental LLM
3. In Incremental LLM module, select "Online" model, click "enable" checkbox
4. In DeepGramContinuous module, click "enable" checkbox, click "Listen" button
5. In Capture Controller module, click "fixed index" checkbox, select "real-time" checkboxt, click "Video" button
6. In TurnManagementContinuous module, select model to run (e.g. audio only, audio/faceEmbed), click "activate" checkbox
7. Wait for a while, until you observe "[TurnManagement Greta] Generator started" in the output log in the Netbeans.
> - If you select audio/faceEmbed model, you can also observe clipped faces of the user and the agent for inspection.
8. Now, you can start the conversation (the initial turn is always from you)
> - Since the model is VAP based neural network, the prediction is not perfect all the time. You may need to repeat the word sometime.
> - The VAP model based on audio and face image embedding requires more time to start up, so wait for a while


## License for pretrained models for the turn management module

- A pre-trained CPC model, located at encoders/cpc/60k_epoch4-d0f474de.pt, is from the original CPC project and please follow its specific license. Refer to the original repository at (https://github.com/facebookresearch/CPC_audio) for more details.
- A pre-trained FormerDFER model, located at encoders/FormerDFER/DFER_encoder_weight_only.pt, is the simplified (from model_set_1.pt, eliminated temporal transformer and linear layer) version of the original pre-trained model from the original Former-DFER project. Please follow its specific license. Refer to the original repository at (https://github.com/zengqunzhao/Former-DFER) for more details.
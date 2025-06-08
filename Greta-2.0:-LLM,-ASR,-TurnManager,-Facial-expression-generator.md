
# WARNING!!! THIS PAGE IS UNDER CONSTRUCTION

Configuration example with ASR, LLM, VAP-based turn management, and MODIFF facial expression generator.

If the following images are difficult to view, please try opening them in a new tab from the right-click menu.

<img width="501" alt="image" src="https://github.com/user-attachments/assets/6bc32343-437f-430f-830e-a91367aceb88" />
<img width="1433" alt="image" src="https://github.com/user-attachments/assets/cd423276-0d7e-482b-a1ed-a297110835fc" />

## Installation

Please complete the installation steps for the components.

- [ASR (DeepGram)](https://github.com/isir/greta/wiki/DeepGram#installation).
- [LLM (Mistral)](https://github.com/isir/greta/wiki/Mistral-incremental#installation)
- [Turn management (VAP)](https://github.com/isir/greta/wiki/Turn-Management#common-installation).
- [[MODIFF]]
- [[Open Face 2 integration]]

## Prerequisite

- You should complete beforehand: [[Quick start]]
- Two webcams for the VAP-based turn-taking module and the MODIFF module
- One shared microphone for the VAP-based turn-management module, DeepGramContinuous ASR module
- Get and set API keys into each api_key.txt for DeepGram for ASR module, Mistral for LLM module, and Mistral for MODIFF module

## Usage

### Case 1: Use the existing configuration file

#### OpenFace 2.0

1. Open OpenFaceOfflineZeroMQ.exe
2. Go to "Record" tab, enable "Broadcast with ZeroMQ (port 5000)"
3. Go to the "File" tab, open the webcam
4. Once you see the analyzed facial features on the screen, you are ready to connect to the Greta platform.

#### Grata platform: common

1. Launch Modular.jar
2. Go to "File" tab, "Open" and choose "Greta_2_0.xml" configuration file (bin/Configurations/Greta/Advanced/Greta_2_0.xml).
> - You may need to wait several minutes for the first launch, as Python conda environments are being created.
3. Once all the system start-up is complete, you'll see the cockpit as shown in the screenshot (recommended to use the largest screen possible).

#### Grata platform: MODIFF

1. In the "OpenFace2 OutputStream Reader" window, in the "Stream to read" section, select the "ZeroMQ" tab and click the "Connect" button (Host: localhost, Port: 5000).
2. Once you receive the AU features from OpenFace, you can see the received feature list in the bottom section.
3. Click the "Select all" button, and then "Set".
4. In the "MODIFF" tab, enable the "Launch" checkbox and wait until the prompt screen displays that the model is waiting for connections.
5. Enable the "Connect" checkbox.
6. Check the "Enable" checkbox in the "Socket parameters" section in the "MODIFF" window.
7. Enable the "Perform" checkbox at the bottom.

#### Greta platform: DeepGramContinuous

1. Check the "Enable" checkbox
2. Click the "Listen" button

#### Greta platform: MICounselorIncreametalDA (Motivational Interview Counselor Incremental with Dialog Act)

1. Select one of the themes from the candidates.
2. In the "Socket Parameters" section, select "Online" for the "Model" parameter
3. Check the "Enable" checkbox

#### (Optional) Microsaccade, Body Head Noise, and Blink

You can add these modules to realize human-like unconscious behaviors.
- Microsaccade: check the "enable" checkbox
- Body Head Noise: check the "Enable" checkboxes (you can modify the intensity values if you want)
- Blink: check [here](https://github.com/isir/greta/wiki/Blinking)

For more information, please check [[Idle behavior]]

#### Greta platform: TurnManagementContnuous

1. Select one of the models from the candidates at the bottom
> - In addition to one microphone, you need one webcam if you want to use the "audio/face embed VAP" model
2. Once you enable the "Activate" checkbox, you are now ready to speak with the agent. (You can start first.)

### Case 2: create the configuration by yourself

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
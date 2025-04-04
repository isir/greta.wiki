# CAUTION: UNDER CONSTRUCTION!!

Turn management module based on voice activity projection (VAP) model. 

This module considers both of signals from the user and the agent.

Currently, there are two mode
- audio VAP
- audio and face embed VAP

# Installation

Please follow [common installation](https://github.com/isir/greta/wiki/Turn-Management#common-installation)

# Download models

1. Download and uncompress dlib face detection models from [here](https://dlib.net/files/mmod_human_face_detector.dat.bz2) and [here](https://dlib.net/files/shape_predictor_5_face_landmarks.dat.bz2), then place them into bin/Common/Data/TurnManagement/dlib_models
1. Download all VAP models in model/VAP from [here](https://drive.google.com/drive/folders/10_MTPkRyJCoFLDt4LO_M9kRgoreh6gEF?usp=sharing) and place it into bin/Common/Data/TurnManagement/models/

# Usage

1. In Modular.jar, add Microphone module from [Add -> Input -> Microphone]
2. In Modular.jar, add TurnManagement module from [Add -> Input -> Dialogue -> TurnManagement]
3. Create the following connections in Modular.jar: Feedback -> TurnManagement, TurnManagement -> BehaviorPlanner
4. When you are speaking something and Greta is not talking, the module randomly picks one XML file from [bin/Examples/DemoEN/backchannel](https://github.com/isir/greta/tree/master/bin/Examples/DemoEN/backchannel) upon several rules written in [/bin/Common/Data/TurnManagement/turnManager.py](https://github.com/isir/greta/blob/master/bin/Common/Data/TurnManagement/turnManager.py)
5. Some rules were based on [the previous backchannels module](https://github.com/isir/greta/wiki/Back-channels)

# Note

- For more details, please check the following sources
  - Microphone java project at [auxiliary/Microphone](https://github.com/isir/greta/tree/master/auxiliary/Microphone)
  - Python source code at [bin/Common/Data/microphone](https://github.com/isir/greta/tree/master/bin/Common/Data/microphone)

# License for pretrained models

- A pre-trained CPC model, located at encoders/cpc/60k_epoch4-d0f474de.pt, is from the original CPC project and please follow its specific license. Refer to the original repository at (https://github.com/facebookresearch/CPC_audio) for more details.
- A pre-trained FormerDFER model, located at encoders/FormerDFER/DFER_encoder_weight_only.pt, is the simplified (from model_set_1.pt, eliminated temporal transformer and linear layer) version of the original pre-trained model from the original Former-DFER project. Please follow its specific license. Refer to the original repository at (https://github.com/zengqunzhao/Former-DFER) for more details.

# Screenshot

![スクリーンショット 2025-04-04 180110](https://github.com/user-attachments/assets/d95f90da-323e-4931-be0e-be29c58e0274)
![スクリーンショット 2025-04-04 180348](https://github.com/user-attachments/assets/5d6c7198-ce27-4864-88fb-fbf3eefe4c89)

2 paths:
A. Reconstruction path
- Receives features from the shadow-aware encoder.
- Tries to reconstruct the original ultrasound image from its shadow-imitation version.
- Uses unlabeled ultrasound images too.
- Encourages the encoder to learn anatomical information that can help infer missing structures.
B. Segmentation path
- Uses the learned features to predict segmentation labels.
- Processes original and shadow-imitation images.
- Supports semi-supervised segmentation using labelled and unlabelled data.
The two branches share the encoder but have separate decoding tails.
The three important contributions
Component	Purpose
Shadow imitation	Creates artificial shadow regions during training.
Shadow-Masked Transformer (SMT)	Uses adaptive shadow attention to reason from valid surrounding features.
Boundary Refinement (BR)	Corrects unreliable segmentation boundaries.
The adaptive shadow attention is particularly interesting: it assigns very low attention to invalid shadow-region tokens and allows information from valid tokens to contribute to feature inference.

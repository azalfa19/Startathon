# Startathon
Deep learning semantic segmentation project for off-road desert scene understanding using a DINOv2 Vision Transformer backbone. The model was trained on synthetic digital twin data and evaluated on unseen environments using IoU and loss metrics.
Project: Off-Road Scene Segmentation using DINOv2

Description:
This project performs semantic segmentation of off-road environments using a DINOv2 backbone with a custom segmentation head.

Training:
- Dataset: Provided Offroad Segmentation Training Dataset
- Epochs: 10
- Device: GPU
- Final Validation IoU: ~0.29
- Final Test Mean IoU: ~0.22

Outputs:
- Raw prediction masks
- Colorized segmentation maps
- Per-class evaluation metrics
- Comparison visualizations

Conclusion:
The trained model successfully segments off-road scenes and produces meaningful predictions. Further improvements can be achieved using GPU training, hyperparameter tuning, and data augmentation.

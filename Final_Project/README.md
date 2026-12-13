# DSCI552 Final Project: Scene Classification

**Author:** Rohith Sathiya

Classifies images into seven categories: buildings, desert, forest, glacier, mountain, sea, and street.

## Method
- ImageNet-pretrained ResNet50, ResNet101, EfficientNetB0, and VGG16.
- Frozen backbones with cached features and augmented training images.
- An 80/20 training-validation split and a separate test set.
- Classifier heads trained for up to 50 epochs with early stopping.

## Running
Open the notebook in Google Colab, select a GPU runtime, and set `DATA_DIR` to the folder containing `seg_train` and `seg_test`. Run the cells in order. Generated results and head checkpoints are saved under `OUTPUT_DIR`.

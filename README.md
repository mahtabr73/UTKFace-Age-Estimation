# UTKFace Age Estimation

This project was developed as the third assignment of the Deep Learning course.

The goal is to estimate a person's age from a facial image using transfer learning on the UTKFace dataset.

## Dataset

The UTKFace dataset contains facial images with age information encoded in the image filenames.

The data is divided into separate training, validation, and test sets.

To reduce the effect of age imbalance, weighted sampling is applied only to the training set.

## Model

A pretrained ResNet18 is used as the backbone for age regression.

The training process is performed in two stages:

* Training the regression head while keeping the backbone frozen
* Fine-tuning the final ResNet block together with the regression head

Batch normalization layers remain frozen during fine-tuning.

## Training

The model is trained using:

* Smooth L1 Loss
* AdamW optimizer
* Transfer learning
* Fine-tuning of the final backbone block
* Validation MAE for selecting the best model

The test set remains independent during training and model selection.

## Evaluation

The final model is evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score
* Predicted vs. actual age plots
* Error analysis across age groups
* Sample age predictions

## Tools

* Python
* PyTorch
* Torchvision
* ResNet18
* Scikit-learn
* Pandas
* NumPy
* Matplotlib

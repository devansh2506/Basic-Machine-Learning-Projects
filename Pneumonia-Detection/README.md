# Pneumonia-Detection
This project implements a convolutional neural network (CNN) to automatically detect pneumonia from chest X-ray images. I trained the model on the Kaggle Chest X-Ray Images (Pneumonia) dataset, which contains labeled X-ray scans of healthy and pneumonia-affected patients. Using TensorFlow and Keras, the CNN learns hierarchical features from the input images and outputs a probability of pneumonia. The overall workflow involves preprocessing the images, augmenting the training set, defining the CNN architecture, and training with suitable hyperparameters.

## Dataset
https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia

The Kaggle Chest X-Ray (Pneumonia) dataset is a publicly available collection of chest radiographs labeled as “Normal” or “Pneumonia”. Key details of this dataset include:

Size: 5,863 images total

Classes: 2 (Normal vs. Pneumonia)

Splits: 5,216 images in the training set, 624 for testing, and 16 reserved for validation

## Data Augmentation

To improve generalization and reduce overfitting, I applied on-the-fly data augmentation to the training images using Keras’s ImageDataGenerator. Augmentation applies random transformations so the model sees a wider variety of examples each epoch, effectively increasing the dataset’s diversity

In my pipeline I included:

Rotation Range: Random rotation up to ±30 degrees

Zoom Range: Random zooming up to 20%

Width & Height Shift: Random translation of images by 10% of width/height

Horizontal Flip: Random flipping of images horizontally

Normalization: No feature-wise or sample-wise centering or standardization was applied

Vertical Flip: Disabled (as vertical inversion of X-rays is not meaningful in this context)

These transformations make each training epoch present the network with slightly altered copies of images, which helps prevent the model from memorizing the training data
In practice, this technique has been shown to improve CNN accuracy on image classification tasks by making the training set appear richer and more varied.

## Model Architecture

The CNN model follows a series of convolutional blocks that extract image features, culminating in a dense classifier. The key layers and structure are:
Convolutional Blocks: The network starts with a Conv2D layer followed by BatchNormalization and MaxPooling. Subsequent blocks each have Conv2D + Dropout + BatchNormalization + MaxPooling, with the number of filters doubling in each block (e.g. 32 → 64 → 128 → 256). Batch normalization helps stabilize and accelerate training, while max-pooling reduces spatial dimensions between blocks. Dropout layers are added between some blocks to reduce overfitting. This stacking of Conv2D and pooling layers builds increasingly abstract feature maps (similar to the Keras pneumonia example that used conv filters up to 256)

Flatten and Dense: After the final pooling layer, the feature maps are flattened into a vector. This is followed by a fully connected (Dense) layer with ReLU activation and dropout. The final output layer is a single neuron with a sigmoid activation that predicts the probability of pneumonia.

Overall, the model architecture can be summarized as a sequence of Conv2D → BatchNorm → MaxPool blocks, interleaved with Dropout, ending with a Flatten → Dense → Dropout → Sigmoid classifier

## Training Details

The model was compiled and trained with the following specifications:

Optimizer: Adam (learning rate = 0.001). I used the default Adam optimizer settings, which adapt learning rates during training for efficient convergence.

Loss Function: Binary crossentropy, appropriate for two-class (0/1) classification.Binary crossentropy measures the difference between the true labels and predicted probabilities.

Metrics: I monitored accuracy on training and validation data as the primary performance metric.

I also employed callback functions to improve training:
ReduceLROnPlateau: This callback monitors validation accuracy and reduces the learning rate when performance plateaus. Lowering the learning rate when progress stalls can lead to better convergence.In our case, the learning rate is multiplied by a factor (e.g. 0.5) if validation accuracy does not improve for several epochs.

ModelCheckpoint: I configured a checkpoint to save the model weights (to Google Drive) whenever the validation accuracy improved. This ensures that I preserve the best-performing model during training

## Results

After training, the best model achieved a validation accuracy of 91.18% on held-out data. This high accuracy indicates that the CNN has learned to distinguish pneumonia from normal X-rays effectively. For context, other similar models on this dataset have reported comparable performance (for example, one CNN achieved ~94.56% accuracy on its test set.This result shows the model generalizes well to unseen data.

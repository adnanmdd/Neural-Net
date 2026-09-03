<h2>Brain Tumor Detection Using CNN</h2>

<h3>About CNN</h3>
<p>
    A Convolutional Neural Network (CNN) is a deep learning algorithm commonly
    used for image classification and computer vision tasks. CNNs automatically
    learn important features from images using convolutional filters. Pooling
    layers reduce the spatial size of the extracted features, while fully
    connected layers use these features to perform classification.
</p>

<h3>CNN in This Project</h3>
<p>
    This project uses a CNN to classify brain MRI images into two categories:
    <strong>Tumor</strong> and <strong>No Tumor</strong>. The input MRI images
    are resized to 128 × 128 pixels and provided to the CNN as RGB images.
</p>

<p>
    The model consists of convolutional layers that extract features from the
    MRI images, followed by Batch Normalization, Max Pooling, and Dropout layers
    to improve learning and reduce overfitting. The extracted features are then
    passed through a fully connected layer. Finally, a Softmax output layer
    produces the probabilities for the two classes.
</p>

<h3>Prediction</h3>
<p>
    After training, the model can process a new MRI image and predict whether
    it belongs to the Tumor or No Tumor class. 
</p>
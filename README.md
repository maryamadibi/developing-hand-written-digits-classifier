#Handwritten Digit Recognition with PyTorch (MNIST)
This project demonstrates a proof-of-concept Optical Character Recognition (OCR) system using deep learning. The goal was to classify handwritten digits using the MNIST dataset, simulating an early prototype of a more complex handwritten character recognition system.

The entire process—from data preprocessing to model design, training, evaluation, and saving the trained model—was implemented using PyTorch in a Jupyter Notebook environment.

Project Objectives
Load and preprocess the MNIST dataset.

Build a neural network with at least two hidden layers using PyTorch.

Train the model using an appropriate loss function and optimizer.

Evaluate the model using a separate test set.

Tune hyperparameters to reach at least 90% accuracy.

Save the trained model for future use.

Data Preprocessing
The MNIST dataset was loaded using torchvision.datasets.MNIST.

Images were transformed into tensors using transforms.ToTensor().

Data was normalized to ensure faster and more stable training.

DataLoader objects were created for both the training and test sets.

A sample of the data was visualized using matplotlib.pyplot.imshow() to confirm proper formatting.

Dataset dimensions and class distributions were explored to guide network design.

Model Design and Training
A feedforward neural network was implemented using PyTorch.

The network consisted of:

An input layer that flattens the 28x28 pixel images.

Two hidden layers with ReLU activation.

An output layer with 10 units corresponding to digit classes (0–9).

The CrossEntropyLoss function was used, which combines LogSoftmax and NLLLoss for multi-class classification.

An optimizer (such as torch.optim.Adam or SGD) was used to update model parameters based on the computed loss.

The model was trained over multiple epochs, and loss/accuracy were tracked.

Model Evaluation
The trained model was evaluated on the test dataset using DataLoader.

Accuracy was computed by comparing predicted labels to ground-truth labels.

The final model achieved over 90% accuracy on the test set.

Various hyperparameters (learning rate, batch size, number of hidden units) were tuned to optimize performance.

Saving the Model
The trained model’s parameters were saved using torch.save() for future inference or continued training.

Files
MNIST_OCR_Project.ipynb: Jupyter Notebook containing all code, visualizations, and explanations.

model.pth: Saved model parameters after training.

README.md: Project overview and instructions.

requirements.txt: List of dependencies (optional, if provided).

## Introduction
This is a machine learning pipeline for beginners. In the project, a model is defined to complete a binary facial expression classification task. The model can identify whether the characters in the input images are smiling. 
The pipeline envisions the complete process of solving a binary classification problem, from data preprocessing, dataset partition, and model definition, to training, validation, and testing. To help analyze the model's quality, various metrics can be shown during and after training or testing.
Furthermore, the project runs on a Jupyter notebook, so that learners can have a straightforward understanding of the workflow by running each code block.

## Reuse Guidance
### Prerequisites
Having Anaconda and Jupyter Notebook installed on your machine.
### Environment Setup
After creating a new directory on your machine and cloning the project to the local directory, you should open either the Anaconda Prompt console or your Command Line terminal, and change the working directory to your project's directory.</br>
First, build and set up a **Conda virtual environment** by running: 
``` conda create -n <your venv's name> python==<specify a Python version> ```. </br>
Next, you can either run ``` pip install -r requirements.txt ``` or ``` conda env create -f environment.yml ``` to install the required libraries and complete the setup.</br>
Then, activate your Conda virtual environment by running: ``` conda activate <your venv's name> ```, and open Jupyter Notebook by running ``` jupyter notebook --notebook-dir="<your project directory>" ```.
## Do it your own
In Jupyter Notebook, you can run the provided code blocks to train the provided lightweight CNN model, or edit the hyperparameters and even change the model to explore models' different performances.

## Description

The main script prepares the **CIFAR-10 dataset** for training with PyTorch.  
It calculates the dataset’s mean and standard deviation, defines normalization transforms, loads the training and test sets, and creates data loaders for batching. Finally, it prints out a sample batch of images and labels to confirm the setup is working.


## Create a Virtual Environment
# Create a 3.11 x64 venv using the Python launcher
py -3.11 -m venv .venv

# Activate it
.\.venv\Scripts\Activate

# Download the library
pip install -r requirements.txt

# Starts the jupyter lab
jupyter lab
Python scripts

In this folder you find:

* **[Music_Emotion_Recognition Network.ipynb](https://github.com/ammlyy/festivalle21/blob/main/py/Music_Emotion_Recognition%20Network.ipynb)** : the script that we used to create, train and export our deep neural network. Since it is a jupyter notebook, we added some comments to it to guide you to the process and describe what do the main functions do.
* **Osc receiver/sender .py** : two simple scripts to check the client/server flux of data using OSC protocol from our VST to external software.
* **time_measurePy.py**: a script to measure execution time of model predictions. The average value is calculated using the avg.py script.


## How to setup?
For the machine learning notebook, we suggest to download it and load it on Google Colab, in order to have access to their GPU's.
For the training, we rent a machine on Microsoft Azure.
Raw audio is super heavy, so a lot of RAM is suggested to avoid bottlenecks.
If you prefer to run it locally, we suggest to create a virtual environment with these lines of prompt commands:

`py -m venv VENV_NAME`

`.\VENV_NAME\Scripts\Activate.ps1`

`pip install -r .\VENV_NAME\requirements.txt `


All the above code was tested in Windows.

## How did you convert your .hdf5 model to JSON?
We used this beautiful library called [frugally-deep](https://github.com/Dobiasd/frugally-deep). You have to clone it inside this folder using the git clone command, and follow their documentation in order to obtain a json file that can be loaded in C++. 


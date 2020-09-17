# 1.2 Python Setup on Windows (Anaconda) #

## Installation ##

Install [Python](https://www.python.org/) by e.g. using [Anaconda](https://anaconda.org/) on Windows: 
Follow the instructions of the official [Anaconda Documentation](https://docs.anaconda.com/anaconda/install/windows/)

## Configuration ##

Create a new Python environment following the [official instructions](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html), with the following versions (those were tested during the development of the Evaluation Framework):
* **[Python](https://www.python.org/) 3.7.7**
* **[tkinter](https://docs.python.org/3/library/tkinter.html) 8.6**
* **[pandas](https://pandas.pydata.org/) 1.0.3**
* **[NumPy](https://numpy.org/) 1.18.1** 
* **[Matplotlib](https://matplotlib.org/) 3.1.3**

## Usage ##

The GUI of the Evaluation Framework developed in Python can be found [here](https://github.com/siemens/evaluation-framework/tree/master/VisualizationGUI).  
To launch the GUI, [activate the Python environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment), navigate to the [VisualizationGUI](https://github.com/siemens/evaluation-framework/tree/master/VisualizationGUI) folder and in the command line type 

``python point_cloud.py [NameOfTheEvaluationToVisualize]``

For further instructions on how to use the Python environment to launch the [GUI](https://github.com/siemens/evaluation-framework/tree/master/VisualizationGUI) please have a look at this [application example](https://github.com/siemens/evaluation-framework/wiki/Demonstration-Project).

---

© Siemens AG, 2020

Author: Michael Dyck (m.dyck@gmx.net)
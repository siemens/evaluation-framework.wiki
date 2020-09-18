# Visualization of Evaluation Results #

The [GUI](https://github.com/siemens/evaluation-framework/tree/master/VisualizationGUI) of the Evaluation Framework serving as a decision support system is based on [Python's tkinter](https://docs.python.org/3/library/tkinter.html) library. The GUI mainly uses existing widgets of tkinter. However, some of them were customized to match the exact needs of this specific use case.

Parsing the .txt-file containing the results of the evaluation of all simulations is done by means of [Python's pandas](https://pandas.pydata.org/) library.

Plotting the results is achieved through [Python's matplotlib](https://matplotlib.org/) library.

---

© Siemens AG, 2020

Author: Michael Dyck (m.dyck@gmx.net)
Currently, a GTK interface deployed via Python is being considered. It can be accessed (as of <time datetime="2023-03-14">2023-03-14</time>) by running `python pviz.py` in the _gui_ branch:

![image](https://user-images.githubusercontent.com/4408242/225030447-2d46f0ea-2fe9-4c05-af79-9e21dea99c22.png)

-----

Glade is being used to prototype the window contents. The table graphic is generated as a preview in OpenSCAD. The other resources still need to be generated.

-----

One method of visualizing data using **pandas** and **seaborn** can be seen by running `python stats.py` in the _gui_ branch:

![image](https://user-images.githubusercontent.com/4408242/225032402-4a536141-2ef5-4fad-bb51-dab7890d8cae.png)

-----

These two implementations suffer from a segmentation fault sometimes when they are run using WSLg. If this thrust of the project continues, the cause of these errors would need to be investigated.

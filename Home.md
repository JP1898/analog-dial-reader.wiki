### **Reading a Pressure Gauge with Python**

Before proceeding to use the meter reading file it is important that OpenCV and numpy are installed and that the user is running a distribution of linux. 

Installation instructions for OpenCV and numpy can be found here: 

https://scipy.org/install.html (for numpy) and
https://docs.opencv.org/trunk/d2/de6/tutorial_py_setup_in_ubuntu.html (for opencv).

The meter reading file was originally created by Evefg4It is available to be used and modified by anyone: https://github.com/intel-iot-devkit/python-cv-samples/tree/master/examples/analog-gauge-reader

In order to get a reading it is important that reader.py as well as get_reading.py and get_get_reading are in the same directory as the gauge images. 

An explanation of the workings behind the reader file itself is provided in the above GitHub link. 

The reason for there being three files is to make it easier for one to diagnose, locate the source of, and fix any problems that arise in running the files. They are linked together as follows: get_get_reader runs get_reading which runs reader. This three-file setup is designed to sequentially loop through a list of images of a dial with the needle at different positions. For images of actual dials it is absolutely essential that the gauge being photographed be well lit. 

After all the files have been set up one need only run get_get_reading to get readings from all the files in the directory. 

Also included are 12 test images to test with. 
 
	




 




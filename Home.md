Welcome to the Semillero-IA-EAFIT wiki!

How to run organize_data.py

1. You have to install the requirements, to do it you can type the following command:

`pip install -r requirements.txt # For Windows`

`pip3 install -r requirements.txt # For Linux`

2. To run the script you have to include the path to the dataset, for example:

`python organize_data.py waste-classification-data\DATASET # For Windows`

`python3 organize_data.py waste-classification-data/DATASET # For Linux`

3. Then you have to choose whether to organize train data or test data.

4. Then you have to choose whether to organize organic images or recyclable images. 

5. After this, you have to choose the index of the image to start. For example, the organic folder in the test data has images from the index 12568 to 13968, so you have to choose an index in this range. This is the way to work in teams, for example, someone will start from the index 12568, and someone else in the index 12668.

6. Now we can start to classify the data, first, you'll look at an image to classify. After that, you can close it using **ctrl + w**, and then you have to type the number that corresponds with the label you want to choose.  **This will be repeated until you press -1, then the index of the last image you saw will be printed, this index could be useful in the future to restart  from that one.**

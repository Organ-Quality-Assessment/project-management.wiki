Random forest regression (RFR)
It is based on Lab colour space, which is also known as CIELAB. The lab is a colour model designed to approximate human vision and perceptual uniformity. It separates the colour information into three channels: L for luminosity, a for the green-red colour component, and b for the blue-yellow colour component. 
To calculate the luminosity, green-red, and blue-yellow components of an image in Python, you can convert the image to the Lab colour space and extract the respective channels.

Use cv2.cvtColor() to convert the image to the Lab colour space and then split that into L, a, and b channels using cv2.split(). The L channel represents the luminosity component.
We calculate the average luminosity by taking the mean of the L channel using the .mean() method
The number of images used to build the model was 75 images.

Building a model RFR
************ training************ 
Mean absolute error = 0.58
Mean squared error = 0.57
Median absolute error = 0.4
Explain variance score = 0.71

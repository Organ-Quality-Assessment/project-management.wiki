This page contains documentation of functions developed for use in the Oracle Notebook sessions to facilitate the machine learning work.

# Calling the functions

Currently, these functions are contained in the python module `ml_utils_ncl` and can be called by including this module at the beginning of a notebook or script, using the syntax:

```python
import ml_utils_ncl`
```

It is recommended to use the 'as' option to allow you to call the functions more easily:

```python
import ml_utils_ncl as ml
```
These functions can then be called using just the ml identifier, e.g.
```python
ml.strapi_login()
```


# Functions for obtaining image data and scores

### strapi_login
`strapi_login(db='prod')`
 
This function logs in to the strapi database, it has an optional input that is set to prod for the production database by default, but can be passed 'dev' to login to dev if required for testing.
The function returns a formatted header with an access token which can be passed to future strapi calls to authenticate.

### parse_strapi_imgdata
`parse_strapi_imgdata(img_list, scoreopt = 'avrgRound')`

This function takes a json list of image ids, names and scores extracted from the strapi database. 
The function converts the json into a series of lists that are more easily parsable in python.
In cases where there are multiple scores, the code will take the mode of the boolean transplantable values and will take the mean of the steatosis scores.

The optional scoreopt argument determines how the scores are collated and returned. 
The default is to average and round up to 0.5dp. 
Other options:
* 'avrg' - this will take the mean but not round it, giving a float
* 0 - this will select only the first scores ('CWs' for NORIS) as python indexes from zero.
* 1 - this will select only the second scores ('MCN' for NORIS)
* 2 - the third scores, for NORIS this will not work as there are currently only two scorers in the prod database. 
etc. - You can continue with integers but will only get data so long as there are that many scorers.

NB: there is an issue for strapi in the pipeline to allow us to query by clinician involved in scoring, or by experience of the scorer which will make some of this obsolete when implemented. This is a temporary solution.

### get_bucket_imgs
`get_bucket_imgs(img_names,bucket_name = "TrainingImageStorage")`

This function calls oci inbuilt functions to access a bucket and pull the image data. 
This function takes one essential argument - the list of image names that the user requires, and an optional bucket name argument which is set to TrainingImageStorage by default.

### extract_bucket_images
`extract_bucket_images(bucket_imgs,img_names)`
This function takes the bytestream data from an oci bucket and converts them into readable images.

# Utility functions for machine learning applications

### resize_images
`resize_images(images,imheight,imwidth)`
This function pads an image to make it square and then resizes. This is set up for use with image net trained models which expect square images, might want some modifying if it is to be used more generically for any rectangular shape. The function expects a list of images and a desired height and width to resize to.

### test_train_split
`test_train_split(imgs,img_ids,img_steatosis,img_transplantable,split=0.8)`

This function takes in a list of images, image ids and labels (in this case expecting steatosis values and transplantability).
There is an optional split argument, set to a default of 0.8 which indicates an 80% assignment to training, leaving 20% to test.
The imputted lists are then divided into train and test sets, based on a random split, by default with an 80:20 ratio.
The function outputs the sorted test and train sets for each input.

### convert_to_tensorflow_ds
`convert_to_tensorflow_ds(trainimgs, trainlabels, testimgs, testlabels)`
This function is designed to convert generic training/ test datasets to a tensorflow recognised format, for use with tensorflow based ml models.
The required inputs are training images and training labels, test images and test labels, these are expected to be python lists.
The function returns a tensorflow ready train dataset (train_ds) and testing dataset (test_ds).
To Add: Optional validation dataset inputs and returns.

### train_tf_model
`train_tf_model(model_name,class_names,train_ds,validation_ds,trainimgs,NUM_EPOCHS=10)`
This function takes a tensorflow model and tensorflow formatteed validation and training datasets (see 'convert_to_tensorflow_ds' for a function to obtain these).
Additionally, the function asks for class names for the classes that the model is trying to identify, and for the training images.
There is an optional argument for defining the number of epochs.
The function sets up and trains the passed model, printing the loss from an evaluated validation set and returning the trained model.

### test_tf_model
`test_tf_model(model,test_ds,class_names,testlabels)`
This function is set up to take a tensorflow model as an input and to evaluate this with a test dataset.
The model requires a tensorflow formatted test dataset (test_ds), the class names that the model was seeking and the testlabels.
The function returns the accuracy and the predicted labels for each item of test data.

### plot_prediction_results
`plot_prediction_results(testimgs,predicted_labels)`
This function takes in the testimages and the predicted labels returned from a model evaluation of the test data.
The function plots the test images and puts the predicted labels as titles over the top to allow a visual evaluation of the results of a model test.

# Functions for recording results

### save_training_results
`save_training_results(image_ids,traininds,testinds,model_name,accuracy,headers,model_version=0)`
This function is intended to post the results of model training to the orqa database to keep a record of progress over time.
The function takes in the image ids and the indexes for the test and training datasets, the model name, accuracy and the strapi headers for authenticating a request.
Finally, the function also has an optional model version argument which is set to 0 by default, but is recommended to be included.
The function posts the results to strapi, and to ensure this has worked successfully prints out the output of the post request to allow a user to check this has worked.

# Dependencies

1. ads
1. pandas
1. PIL
1. oci.object_storage   
1. io
1. requests
1. json
1. datetime
1. statistics
1. tqdm
1. numpy
1. tensorflow
1. tensorflow_hub
1. matplotlib


 

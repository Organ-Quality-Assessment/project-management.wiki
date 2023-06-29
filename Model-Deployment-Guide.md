# Model Deployment Guide

After you store a model in the model catalog, it can be deployed as an HTTP endpoint using the model deployments resource. 

Ensure that you have created the necessary [policies, authentication, and authorization](https://docs.oracle.com/en-us/iaas/data-science/using/model-dep-policies-auth.htm#model_dep_policies_auth) for model deployments.

Consider using a [custom container](https://docs.oracle.com/en-us/iaas/data-science/using/mod-dep-byoc.htm#construct-container) when creating a model deployment.

You can create and run model deployments using the OCI Console, OCI Python SDK, or the OCI CLI.

## Create bucket for conda environment

Navigate to Buckets in the Oracle cloud menu and create a new bucket under the Data Science compartment to host your conda environment.

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/e15a91cb-d417-403b-826f-2963a8479414)

Save your environment to the newly created bucket:

`odsc conda init -b <your-bucket-name>  -n <your-tenancy-namespace> # replace with your values. 
odsc conda publish -s <env-slug> # use the slug name of the environment you want to publish. `

You can find the tenancy namespace by clicking on the bucket and looking at the Bucket Information.

The slug defines the conda environment you are using, e.g. tensorflow28_p38_cpu_v1.

## Create model artefact

Dump model to a joblib file:

`from joblib import dump

dump(clf, os.path.join(path_to_rf_artifact, "rf.joblib"))`

A model artefact must contain a "score.py" file which includes a load_model() function and a predict() function.

You can use the following code to create the model artefact:

`%%writefile {path_to_rf_artifact}/score.py

import json
import os
from joblib import load
import pandas as pd
import io
import logging 

# logging configuration - OPTIONAL 
logging.basicConfig(format='%(name)s - %(levelname)s - %(message)s', level=logging.INFO)
logger_pred = logging.getLogger('model-prediction')
logger_pred.setLevel(logging.INFO)
logger_feat = logging.getLogger('input-features')
logger_feat.setLevel(logging.INFO)

"""
   Inference script. This script is used for prediction by scoring server when schema is known.
"""


def load_model():
    """
    Loads model from the serialized format

    Returns
    -------
    model:  a model instance on which predict API can be invoked
    """
    model_dir = os.path.dirname(os.path.realpath(__file__))
    contents = os.listdir(model_dir)
    model_file_name = "rf.joblib"
    # TODO: Load the model from the model_dir using the appropriate loader
    # Below is a sample code to load a model file using `cloudpickle` which was serialized using `cloudpickle`
    # from cloudpickle import cloudpickle
    if model_file_name in contents:
        with open(os.path.join(os.path.dirname(os.path.realpath(__file__)), model_file_name), "rb") as file:
            model = load(file) # Use the loader corresponding to your model file.
    else:
        raise Exception('{0} is not found in model directory {1}'.format(model_file_name, model_dir))
    
    return model


def predict(data, model=load_model()) -> dict:
    """
    Returns prediction given the model and data to predict

    Parameters
    ----------
    model: Model instance returned by load_model API
    data: Data format as expected by the predict API of the core estimator. For eg. in case of sckit models it could be numpy array/List of list/Panda DataFrame

    Returns
    -------
    predictions: Output from scoring server
        Format: { 'prediction': output from `model.predict` method }

    """
    assert model is not None, "Model is not loaded"
    X = pd.read_json(io.StringIO(data)) if isinstance(data, str) else pd.DataFrame.from_dict(data)
    preds = model.predict(X).tolist()
    # to logging service: 
    logger_pred.info(preds)
    logger_feat.info(X)
    return { 'prediction': preds }`

Now save the model artefact to the model catalogue:

`catalog_entry = artifact.save(display_name='sklearn-rf-2', 
              description='A model to test model deployment')`

## Deploy the model


![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/43308350-6e98-468a-97a6-28881ceddbd1)

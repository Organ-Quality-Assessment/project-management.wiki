The 'ml-function gateway' in the Data Science compartment on Oracle contains the endpoints that point to various models housed in serverless functions.

This Gateway has a route `model` which houses all currently added functions using this url: `https://kmc33du52vxqslprtxgc3vsc3q.apigateway.uk-london-1.oci.customer-oci.com/model/`

Add the following paths to access individual models:
* `klr` (the old model based on the initial code Ali and Brian had worked on, linear regression)
* `lrfrt`  (liver random-forest-regression texture features)
* `lrfrc` (liver random-forest-regression colour features)
* `krfrc` (kidney random-forest-regression colour features)
* `b_colour` (brian's colour feature extraction code)

Add the following paths to access combined models:
* `livmodels` (liver models)

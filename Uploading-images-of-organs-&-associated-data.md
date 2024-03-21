A dataset of images of organs is collected from various sources:
* NHSBT
* Newcastle
* Oxford
* NORIS

These are jpeg images stored in AWS S3 buckets, one bucket per data source. Each bucket may contain images of different types of organs.

# S3 Buckets

## Viewing buckets

From the console of the "scoring" AWS account you can see the S3 buckets:

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/b041b667-7c32-41a5-997e-e8469d171a1c)

Or you can list them from the command line:

`aws s3 ls`

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/ca1ec787-2f48-40a0-9fa8-fcadcccdb8d4)

## Viewing bucket contents

You can also see the contents of the bucket (the list of jpeg images) from the console, but you cannot view the images themselves. 

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/b14de8f3-b55f-4b68-8fb0-5d870924197c)

# MySQL database

The data accosiated with each image is stored in a mysql database table. The schema has been designed to handle all oragn types and all data sources.
A dataset of images of organs is collected from various sources:
* NHSBT
* Newcastle
* Oxford
* NORIS

These are jpeg images stored in AWS S3 buckets, one bucket per data source. Each bucket may contain images of different types of organs.

![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/b041b667-7c32-41a5-997e-e8469d171a1c)


The data accosiated with each image is stored in a mysql database table. The schema has been designed to handle all oragn types and all data sources.
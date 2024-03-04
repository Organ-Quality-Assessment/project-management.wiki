# Purpose of this Wiki

This wiki describes the tools and practices used to manage technical development within the OrQA project. 

# Contributing

To contribute, clone the wiki and start adding content. Note, there is a known issue with cloning wiki's using GitHub Desktop, please clone using the command line. You can then use GitHub Desktop for commits etc if you want to.

# Project Background

The aim of the project is to do organ quality assessment to assist surgeons with transplantation decisions. The organ types in scope are: Liver, Kidney and Pancreas. The application shows an orqa score when the user uploads an image of an organ taken with a phone camera.

The improved decision making through using the orqa score would save money for the NHS and save the lives of more patients.

# Images of organs & associated data

A dataset of images of organs is collected from various sources:
* NHSBT
* Newcastle
* Oxford
* NORIS

These are jpeg or png images stored in AWS S3 buckets, one bucket per data source. Each bucket may contain images of different types of organs.

The data accosiated with each image is stored in a mysql database table. The schema has been designed to handle all oragn types and all data sources.

# Scoring

To train a model to predict the score, we need to know what the "correct" score is for each organ in the dataset. This is obtained by asking surgeons and other medical professionals to use their judgement to score the images.



# Cloud infrastructure

![orqa scoring](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/179c22c9-6f24-4423-8f6a-b2341132873d)


![image](https://github.com/Organ-Quality-Assessment/project-management/assets/770039/e639d800-d772-4cc3-aad5-aa9c5b6336e8)


# Model Training

# Model deployment

# Orqa client


# Uploading data to Oracle

This page will cover uploading images to buckets and uploading data to the databases. In all cases, interacting with oracle requires a login and the appropriate permissions, so if you encounter any issues with permissions errors please contact the Newcastle team to ensure that your user account has the authority to take the action you are trying.

## Stripping exif metadata from images pre-upload

There may be personally identifiable information attached to the organ images in the metadata, so we need to strip this before use and particularly before the images can be displayed by the angular frontend tool to potential markers. 
This can be done quickly on linux, using exiftool.
Install on unix systems in the terminal using apt with:
`sudo apt install libimage-exiftool-perl` 
Then change directory into the folder containing your images and run:
`exiftool -all= *.jpg`
Changing the file ending for whatever your image file format is. This will strip the exif data from all image files in the current folder with the jpg format (or whatever format specified). The tool does preserve the original files too, renaming them as <filename>.jpg_original where filename is the original filename without the file type extension.

## Reducing file size for displaying on the web application and mobile app
Install [ImageMagick](https://imagemagick.org/index.php). 

This command seems to be good at reducing file size without losing quality:

```
mogrify -path resized -filter Triangle -define filter:support=2 -thumbnail 800 -unsharp 0.25x0.25+8+0.065 -dither None -posterize 136 -quality 82 -define jpeg:fancy-upsampling=off -define png:compression-filter=5 -define png:compression-level=9 -define png:compression-strategy=1 -define png:exclude-chunk=all -interlace none -colorspace sRGB -strip ./*.jpg
```
You can read more about what's going on [here](https://www.smashingmagazine.com/2015/06/efficient-image-resizing-with-imagemagick/).

## Uploading a single (or a small number) of files to a bucket

For small numbers of images or small file sizes, the easiest way to upload images to an oracle cloud bucket is via the oracle cloud user interface. Once you have logged into the oracle cloud web interface, navigate to Buckets via the top left burger menu, selecting storage. Make sure you are in the correct compartment for the bucket if you are struggling to find it. Once you have found the bucket you are wanting to upload to, select the upload button and then choose the file you are interested in to upload. 

## Bulk uploading multiple files to an oracle bucket

For large numbers of files the user interface in the oracle cloud can be very slow, so the oracle command line interface is a way to do this far more efficiently. 

In order to do this, you need to install the oracle command line interface. On linux, this can be done on the command line via: 
`bash -c "$(curl -L https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh)"`
followed by `oci setup config`. For other operating systems follow instructions at: https://help.okta.com/oag/en-us/Content/Topics/Access-Gateway/deploy-oci-cli.htm 

Once you have the oracle command line interface installed, open up a terminal on your machine and run the following command, replacing the namespace, bucket name and filepath with your own names and path. Bucket name and namespace can be checked via the oracle cloud web interface if you are unsure, and you do need to have created a bucket on the oracle cloud for this to work.

`oci os object bulk-upload -ns <namespace> -bn <bucket_name> --src-dir /filepath/image_folder --overwrite`

for example:
`oci os object bulk-upload -ns lrrho0j0b1ox -bn 'images' --src-dir /filepath/image_folder --overwrite`

This can be tested first with a single image upload using the 'put' command, eg.:
`oci os object put -ns lrrho0j0b1ox -bn 'images' --file /filepath/image14.jpg`

(To find the namespace run the command `oci os ns get).

## Uploading single (or small number) of data entries to the database

For small numbers of entries, it is possible to upload data via strapi. You can upload data to strapi via the admin web interface, reaching this through http://<IP_address>:1337/admin/auth/login, e.g. for the development strapi: http://130.162.168.182:1337/admin/auth/login

Login with your credentials (you may need to contact Kate or David in the Newcastle team to get admin access), and you are then able to add entries via the content manager and the 'create new entry' button on the top right. 

## Bulk uploading data to the oracle hosted mysql database

Strapi has a plugin installed which allows you to upload a CSV. You can find this within each collection. There's a few useful things to know - to enter a true/false value use 1/0, and to create a relation include a column containing the ID e.g. to add a user have a columncalled 'users_permissions_user' and set to whatever user IDs you want to use. 

The NORIS images are assigned IDs through a CSV so that they reflect the filenames, but if you don't include an id column, strapi will set that for you.
1.)
    Deployment Environment: 3.17.206.109

2.)
    Technical Requirements

### Use Case 1
The user can upload images to the site
The user can select what category these images are

Functional Requirement 1: Uploading Images
The system must be able to recognize .jpg images
The system should be able to access these images for processing
The images must be able have additional meta information tagged to them
The system should return an error if the user tries to upload a non recognized file format
The system should be able to take in multiple files per upload submission

Functional Requirement 2: Category Select
The site will display all of the categories the system can process
The user must only be able to select 1 category for these images to be
The default category will be other


### Use Case 2
The user shall be able to download photos

Functional Requirement 1: View Photo Details
Photos are passed to the display as a JSON array
Array contains file path, file name, technical rating, and aesthetic rating of each image
The system will display the submitted images in a grid fashion on the photo gallery page after they have been rated by the neural net image assessment system
Ratings are displayed as a small overlay on the images
User can click on each photo to see all info on the photo in a list

Functional Requirement 2: Download Photos
On large batches, more photos are dynamically loaded as the user scrolls further down the page via ajax calls to the backend with javascript
By clicking the download button of each photo, the user can download each photo individually
The user also has the option to download all of the images at once via a select all checkbox
They can specify which directory the files will be downloaded to as well


### User Case  3
The user will be able to go through the images that meet the minimum specified rating after they have been submitted and rated before the user chooses which images will be downloaded.

Functional Requirement 1: Display images
After the user submits the photos, the system will show all of the photos that were submitted along with the rating that the system gave them

Functional Requirement 2: Set Minimum rating 
The user will be able to specify a rating that each image must have, in an input text box that the system will use to compare with every image’s quality rating.

Functional Requirement 3: Remove/Hide images that did not achieve minimum rating
The system will compare the rating that each image received with the rating that was specified by the user and it will hide images that failed to achieve the minimum rating. 


3.)
![ERD Diagram](https://raw.githubusercontent.com/mas2g2/RJI-CS4320-Project/master/PhotoFilterSystem(2).jpg)

4.) 


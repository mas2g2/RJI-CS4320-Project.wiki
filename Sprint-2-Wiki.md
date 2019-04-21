# Sprint 2 Wiki
## For Use Case 1, uploading/submitting images to the server:

Input: folder of images or single image file

Output: new record created in database and file saved to server

The user needs to submit an image into the system from the system homepage, since we are implementing our project as a web application we would need to use a form HTML element which will collect the image. This file is then submitted to the ‘/rating/’ route via POST method. The python flask backend verifies it has received a post request and reads the files submitted to the form, if any exist. The submitted photos are appended with a random integer at the end to avoid files with the same name and the photos are moved to specified storage on the server. Photo records are then saved to the database that take the filename and filepath inputs.

    def allowed_file(filename):
        return '.' in filename and \
           filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSION
           
System requirements include: Flask, Python, HTML

## For Use Case 2, rating images:
 USE CASE 2

 input: image or image folder

 output: json array with technical and aesthetic rating of each picture

 These .jpg photos are then submitted to the neural network image assessment system after the user uploads the image in the home page and clicks Rate Photos.   The rating system outputs a json array that contains the aesthetic rating of each photo. These ratings are then added to the Photo records in the database and a JSON array that contains the file path, filename, and ratings of each file is passed to the ‘/photoGallery/’ template. 

    def rating_photos():

    // TODO set interval action that will check how old a photo is and delete old ones
    try:
        user_id = request.cookies.get('loggedInUser')
        if user_id:
            if request.method == "POST":

                // delete user's previous photos from server
                userPhotosQuery = "SELECT * FROM Photo WHERE user_id="+ user_id
                mycursor.execute(userPhotosQuery)
                userPhotosQueryResults = mycursor.fetchall()
                for photo in userPhotosQueryResults:
                    removeCmd = "rm " + photo[1]
                    subprocess_cmd(removeCmd)

                // delete all photo records previously in the database for this user
                sql = "DELETE FROM Photo WHERE user_id = " + user_id
                mycursor.execute(sql)
                mydb.commit()

                // check if the post request has the file part
                if 'file[]' not in request.files:

                    return redirect(request.url)

                filePathList = list()

                // TODO handle files with same name
                uploaded_files = request.files.getlist("file[]")
                if uploaded_files is None:
                    return redirect('/')
                for file in uploaded_files:
                    if file and allowed_file(file.filename):
                        filename = secure_filename(file.filename)
                        absoluteFilepath = app.config['UPLOAD_FOLDER'] + filename
                        file.save(absoluteFilepath)
                        try:
                            user_id = request.cookies.get('loggedInUser')
For this task, the system will require: HTML, Python, MySQL, an image or a folder, a web server  and Flask.

## For Use Case 3, download images:
Every Image will have a download button around it which will  allow the user to download the image

input: mousedown

output: download to client's machine

The photo gallery template will dynamically load the images that are passed to it from the json object created on the backend after receiving the photo ratings. In the case of a large number of files being submitted, batches of files are loaded to the page via AJAX. The photos are displayed in a grid fashion. From here, the user will be be
able to download images. A user can click an image to view more details about it or click each photo’s download button to download individually. The user also has the optio
n to select all the photos to download via a checkbox. 
   
    @app.route('/photoGallery/')
    def photo_gallery():
        user_id = request.cookies.get('loggedInUser')
        if user_id:
    // run each file individually, batch too slow        

        userPhotosQuery = "SELECT * FROM Photo WHERE user_id="+ user_id
        mycursor.execute(userPhotosQuery)
        userPhotosQueryResults = mycursor.fetchall()


        

        return render_template("photoGallery.html", userPhotos =userPhotosQueryResults)
    else:
        return redirect("/login/")

For this task the system will require: JavaScript, HTML, Python, an image or an image folder, and a web server

## For Use Case 4 filtering and sorting through images based on rating:
Detects which fashion to filter/sort, such as descending/ascending rating, rating zone, etc.

 input: filter options

 output: updates displayed photo order

 The user will be able to filter the images based on their ratings. The user can sort by aesthetic and technical ratings in descending and ascending order. Additionally, the user can filter the displayed results by selecting an image rating range 1-10 on both measures. 
For this task the system will require HTML and JavaScript.

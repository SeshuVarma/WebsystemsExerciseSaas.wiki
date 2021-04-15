# WebSystemsExerciseSaaS

In this application Users must first upload an image, which is then sent to the Google Cloud Vision API, which recognizes and classifies multiple objects within the image as labels.

### Contents:

1. Create Java Maven Project
2. Configuration Set up in Google Cloud Console
3. Create Application Access Page and its corresponding servlets


# 1. Create Java Maven Project

Create a Maven Java project in eclipse. Add the necessary dependencies in the pom.xml.
google-cloud-vision - artifact is necessary for detecting labels.

# 2. Configuration Set up in Google Cloud Console

### 1. Create a new project.
 <image url>

### 2. Enable Vision API.
<image url>

### 3. Grant Service account to access the project.
<image url>

### 4. Authenticating with Service account.
<image url>

### 5. Verify the Service Account status.
<image url>

### 6. create a key to request the vision api from your application.
<image url>

# 3. Create Application Access Page and its corresponding servlets
**Home.jsp** - Allows you to upload an image.
**Upload.java** - It's a servlet which recieves the request. Upon receiving the request, the image is converts as blobbytes and is processed in the method getImageLabels() to fetch its labels using the google cloud vision api. The fetched results are redirected to the view - Labels.jsp

<image url>

**Labels.jsp** - Returns the view of the image with its corresponding labels

<image url>

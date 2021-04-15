# App running url

https://alert-autumn-309403.df.r.appspot.com/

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
![](https://github.com/SeshuVarma/WebsystemsExerciseSaas/blob/main/WebSystemsSaas/1.create%20project.PNG)

### 2. Enable Vision API.
![](https://github.com/SeshuVarma/WebsystemsExerciseSaas/blob/main/WebSystemsSaas/2.Enable%20Vision%20Api.PNG)

### 3. Grant Service account to access the project.
![](https://github.com/SeshuVarma/WebsystemsExerciseSaas/blob/main/WebSystemsSaas/3.Create%20Vision%20Service.PNG)

### 4. Authenticating with Service account.
![](https://github.com/SeshuVarma/WebsystemsExerciseSaas/blob/main/WebSystemsSaas/4.Credentials.PNG)

### 5. Verify the Service Account status.
![](https://github.com/SeshuVarma/WebsystemsExerciseSaas/blob/main/WebSystemsSaas/5.Service%20Account%20Status.PNG)

### 6. create a key to request the vision api from your application.
![](https://github.com/SeshuVarma/WebsystemsExerciseSaas/blob/main/WebSystemsSaas/6.Create%20Request%20Vision%20Api%20Key.PNG)

# 3. Create Application Access Page and its corresponding servlets
**Home.jsp** - Allows you to upload an image.
**Upload.java** - It's a servlet which recieves the request. Upon receiving the request, the image is converts as blobbytes and is processed in the method getImageLabels() to fetch its labels using the google cloud vision api. The fetched results are redirected to the view - Labels.jsp

![](https://github.com/SeshuVarma/WebsystemsExerciseSaas/blob/main/WebSystemsSaas/deployed.PNG)

**Labels.jsp** - Returns the view of the image with its corresponding labels

![](https://github.com/SeshuVarma/WebsystemsExerciseSaas/blob/main/WebSystemsSaas/labeldetection.PNG)
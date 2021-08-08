We are archiving android app builds to AWS s3 for future reference. 

When a new change is pushed to master branch, deploy script will look for "versionName" inside ./app/build.gradle file and create a folder structure inside AWS s3 and store builds.

Jenkins [job](https://jenkins.farmrise.com/view/Farmrise-Mobile-Apps/job/Download-APK/) created to help folks to download older builds from s3.

- Go to https://jenkins.farmrise.com/view/Farmrise-Mobile-Apps/job/Download-APK/
- Click on Build with Parameters
- Select appaName from the dropdown list
- Enter versionName (example : 2.13.0 or 2.14.6 ...)
- Click on Build Icon

Once the build is executed successfully, we can download apk's from the workspace folder.

###  Note: 
No need to use this method to get the latest build, which will be available from the build pipeline.

------


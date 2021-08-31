## 1. Firebase Setting

* go to firebase console and create a new project, 
* register app on web
* npm install firebase
* initialize Firebase in your app and create a Firebase App object

ref: https://firebase.google.com/docs/web/setup#available-libraries

#### const firestore=firebase.firestore(); ==> gives database access/feature
#### firestore.collections(<name of collection>) ==>creates files storing objects called collections
#### const storage = firebase.storage(); ==> gives storage features for big files like images & videos & pdfs
#### const auth = firebase.auth();==> gives auth feature 
#### firebase.firestore.FieldValue.serverTimestamp ==> to get current time stamp


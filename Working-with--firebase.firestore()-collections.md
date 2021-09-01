## Two ways to add document to collections
1. Set the data of a document within a collection, **explicitly specifying a document identifier**:
**done by using set method**
<pre>
<code>
  await database.'collectionName'.doc(uid).set({
                    email: Email,
                    userId: uid,
                    username: name,
                    createdAt: database.getCurrentTimeStamp(),
                    profileUrl: downloadUrl,
                    postIds: []
   })
</pre>
</code>

2. Add a new document to a collection. In this case, Cloud Firestore automatically generates the document identifier.
**done by using add method**
<pre>
<code>
         // Add a new document with a generated id
       const res = await database.'collectionName'.add({//obj goes here
                 name: 'Tokyo',
                 country: 'Japan'
         });
       console.log('Added document with ID: ', res.id);
</pre>
</code>

3. Update a document in firebase.firestore() i.e. database
**done by update method**
<pre>
<code>
         // update doc
       await database.'collectionName'.doc('docNamegoesHere/doc id').update({
            keyToUpdate: [...spreadPrev, updatedValue]
         });
       console.log('Added document with ID: ', res.id);
</pre>
</code>
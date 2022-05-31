# Database
In this project I used a database. A database ensures that data can be stored online and that users can request the same data. For this project I used MongDB as my database. The reason for that is because school asked us to use MongoDB. MongoDB is an open-source NoSQL database management program. NoSQL is a non-relational database. That means that this database does not use the relational way with schema of rows and columns like SQL databases do. For me it was the first time to work with a database. So, it was sometimes a hard to understand how everything works.

## My Database Structure
In my MongoDB database I add two collections. One collection is "hondenmaatjes" and the other is "honden". 

### Hondenmaatjes
In the collection "Hondenmaatjes" I put the data of the dog buddies who are available in the parks. You will find 5 documents written in JSON in this collection. Every document has an "id", a "slug", the names of the owner and the dog("name"), the ages of the owner and the dog ("years"), The "park" where they are, and the "keywords" with information about them.  With this collection a add a find operation in my server. With this operation I made it possible to filter the data. So when the client click on the park where they want to go, they only see the data out of this collection with the right park. 
<img src="./Photos/collection-hondenmaatjes.jpg" width="500">
<img src="./Photos/document-hondenmaatjes.jpg" width="500">
<img src="./Photos/hondenmaatjes-vondelpark.jpg" width="500">

#### The Code
This is the code that includes the find operation. I go to my collection "hondenmaatjes with this code:`db.collection("hondenmaatjes")`. With the query I asked to filter on the park the client clicked on:`const query = { park: req.query.park };`. A database event always needs a `async` and an `await` so data has time to be retrieved from the database. 
```js
app.get('/overzicht', async (req, res) =>
{
  if (req.query && req.query.park)
  {
    const query = { park: req.query.park };
    const hondenmaatjes = await db.collection("hondenmaatjes").find(query).toArray();
    res.render('overzicht2', { hondenmaatjes: hondenmaatjes });
  }
  else
  {
    const hondenmaatjes = await db.collection("hondenmaatjes").find({}, {}).toArray();
    res.render('overzicht2', { hondenmaatjes: hondenmaatjes });
  }
});

app.get('/blokjesoverzicht', (req, res) =>
{
  res.render('includes/blokjesoverzicht', { hondenmaatjes: hondenmaatjes });
});
```

### Honden
The collection "honden" is connected to my form in my web application. In this form it is possible to add a dog, remove a dog, and to update a dog. To make it possible to add, remove and update dogs I used three operations in my server. The insert operation, the delete operation and the update operation.  
<img src="./Photos/collection-honden.jpg" width="500">
<img src="./Photos/bijwerken-verwijderen.jpg" width="500">
<img src="./Photos/toevoegen.jpg" width="500">

#### The Code
this code include the three operations. with `db.collection("honden")` I connected to the right collection in my database. I need `const filter = { _id: new ObjectId(req.body.id) };` to make it possible to delete a dog, but also to update a dog.  That's why it stand above the if statements. with `deleteOne`I delete the dog. If I want to insert a dog I can add a name and a age. This will be insert with `insertOne(toevoegen)`. Update the information the hardest one to understand. I did this with `updateOne(filter, updateDoc, { upsert: false });`
```js
app.get('/formulier', async (req, res) =>
{
  const query = {};
  const honden = await db.collection("honden").find(query).toArray();
  res.render('formulier', { honden: honden });
});

app.post('/formulier', async (req, res) =>
{
  const filter = { _id: new ObjectId(req.body.id) };
  if (req.body.flow == "verwijderen")
  {
    //delete dog, unwoof the woof :)
    await db.collection("honden").deleteOne(filter);
  }
  else if (req.body.flow == "toevoegen")
  {
    //add new dog to databsae, moooooor woofs :)
    let toevoegen = {
      naam: req.body.naam,
      leeftijd: req.body.leeftijd
    };
    await db.collection("honden").insertOne(toevoegen);
  }
  else if (req.body.flow == "bijwerken")
  {
    //update existing dog, woof-improvement :)
    const updateDoc = {
      $set: {
        naam: req.body.naam,
        leeftijd: req.body.leeftijd
      }
    };
    await db.collection("honden").updateOne(filter, updateDoc, { upsert: false });
  }
  //redirect back to formulier with get to update on-screen info
  res.redirect('/formulier');
});
```

---

#### Resources
* Usage examples.css-134mg1q{-webkit-align-self:center;-ms-flex-item-align:center;align-self:center;padding:0 10px;visibility:hidden;}.css-6vrlzm{border-radius:0!important;display:initial!important;margin:initial!important;}.css-1l4s55v{margin-top:-175px;position:absolute;padding-bottom:2px;}. Usage Examples - Node.js. (n.d.). Retrieved May 2022, from https://www.mongodb.com/docs/drivers/node/current/usage-examples/ 
* Google. (n.d.). Google search. Retrieved May 2022, from https://www.google.com/search?q=what%2Bis%2Bmongodb&amp;oq=what%2Bis%2Bmongodb&amp;aqs=chrome..69i57j0i512l9.3696j0j7&amp;sourceid=chrome&amp;ie=UTF-8 
* Google. (n.d.). Google search. Retrieved May 2022, from https://www.google.com/search?q=what%2Bis%2Ba%2Bdatabase&amp;oq=what%2Bis%2Ba%2Bdatabase&amp;aqs=chrome..69i57j0i512l9.3248j0j7&amp;sourceid=chrome&amp;ie=UTF-8 
* Template literals (template strings) - javascript: MDN. JavaScript | MDN. (n.d.). Retrieved May 2022, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals?retiredLocale=nl 
* Insert a document.css-134mg1q{-webkit-align-self:center;-ms-flex-item-align:center;align-self:center;padding:0 10px;visibility:hidden;}.css-6vrlzm{border-radius:0!important;display:initial!important;margin:initial!important;}.css-1l4s55v{margin-top:-175px;position:absolute;padding-bottom:2px;}. Insert a Document - Node.js. (n.d.). Retrieved May 2022, from https://www.mongodb.com/docs/drivers/node/current/usage-examples/insertOne/ 
* Update a document.css-134mg1q{-webkit-align-self:center;-ms-flex-item-align:center;align-self:center;padding:0 10px;visibility:hidden;}.css-6vrlzm{border-radius:0!important;display:initial!important;margin:initial!important;}.css-1l4s55v{margin-top:-175px;position:absolute;padding-bottom:2px;}. Update a Document - Node.js. (n.d.). Retrieved May 2022, from https://www.mongodb.com/docs/drivers/node/current/usage-examples/updateOne/ 
* Delete a document.css-134mg1q{-webkit-align-self:center;-ms-flex-item-align:center;align-self:center;padding:0 10px;visibility:hidden;}.css-6vrlzm{border-radius:0!important;display:initial!important;margin:initial!important;}.css-1l4s55v{margin-top:-175px;position:absolute;padding-bottom:2px;}. Delete a Document - Node.js. (n.d.). Retrieved May 2022, from https://www.mongodb.com/docs/drivers/node/current/usage-examples/deleteOne/ 
* $and.css-134mg1q{-webkit-align-self:center;-ms-flex-item-align:center;align-self:center;padding:0 10px;visibility:hidden;}.css-6vrlzm{border-radius:0!important;display:initial!important;margin:initial!important;}.css-1l4s55v{margin-top:-175px;position:absolute;padding-bottom:2px;}. $and - MongoDB Manual. (n.d.). Retrieved May 2022, from https://www.mongodb.com/docs/manual/reference/operator/query/and/#mongodb-query-op.-and 
* Query and projection operators.css-134mg1q{-webkit-align-self:center;-ms-flex-item-align:center;align-self:center;padding:0 10px;visibility:hidden;}.css-6vrlzm{border-radius:0!important;display:initial!important;margin:initial!important;}.css-1l4s55v{margin-top:-175px;position:absolute;padding-bottom:2px;}. Query and Projection Operators - MongoDB Manual. (n.d.). Retrieved May 2022, from https://www.mongodb.com/docs/manual/reference/operator/query/ 
* $exists.css-134mg1q{-webkit-align-self:center;-ms-flex-item-align:center;align-self:center;padding:0 10px;visibility:hidden;}.css-6vrlzm{border-radius:0!important;display:initial!important;margin:initial!important;}.css-1l4s55v{margin-top:-175px;position:absolute;padding-bottom:2px;}. $exists - MongoDB Manual. (n.d.). Retrieved May 2022, from https://www.mongodb.com/docs/manual/reference/operator/query/exists/#mongodb-query-op.-exists 

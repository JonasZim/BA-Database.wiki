This is about the structure and functionalities of the server where the database is located.

When a case model is deployed in Chimera and there is a DataClass that is to be stored in the database the server is called with '/autoCreate'. In the body of the HTTP request is a JSON with SchemaName, Attributes and a DB (which db should be used).

Then two tables or collections (in MongoDB) are created. One for automatic savings during a case instance and for you can call manually.

FindOne/FindAll: you can request to find one or all documents. All you need is your collection name and a query of your language.

Update is the same as FindOne/FindAll.

And of course you can insert documents in the database. If it happens automatically when the DataObject is updated in the case model instance the table DataClassName + 'Auto' is used. If you want to manually insert data i recommend to use the DataClassName as the table name.

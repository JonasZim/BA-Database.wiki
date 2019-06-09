Currently there are two major points in Chimera for the database integration.

The first one is in the deployment phase of a new case model. By deploying the case model every DataClass is parsed and the Boolean DBType is read and saved. If it is true the database server is notified about this. In the the notification there are currently three attributes in form of a JSON:
* SchemaName: which is the name of the DataClass
* Attributes: this is a JSON with the AttributeName as the key and the Datatype as the value
* db: which describes the database which is used such as a PostgreSQL-DB or a MongoDB (currently the two you can use)

The second change:
When in an instance of a case model a DataObject is updated, Chimera checks if it was a DataObject that should be persisted in the database. If it is the same is checked for the attributes of the DataObject. After this the database is called with the DataClassName of the DataObject and the attributes as parameter.

The Link sends you to the branch of Chimera where these changes are implemented:
* [Chimera](https://github.com/bptlab/chimera/tree/190/db-integration)

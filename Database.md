## Source
We used the Edmunds Vehicle API to gather data for american made vehicle.

Since the API is RESTful, we were given JSON objects that highlight different attributes for different types of vehicles.

_insert code here_


We used Python to convert the JSON objects into dictionaries. From there, we extracted key components from the JSON objects that we wanted to use for the database.

![](https://github.com/CharlesMcquade/cs373-IDB1/blob/master/UML.png)


***
## SQLAlchemy Database
At the core of MurikinMade.us is a MySQL database running under the [SQLAlchemy](http://www.sqlalchemy.org/) engine and Object Relational Mapper(ORM). Using SQLAlchemy enables vehicle information represented within Python objects to be added, deleted, and retrieved from the database by passing the objects to SQLAlchemy functions which interact with the database through the SQLAlchemy engine. All transactions are performed within "sessions" and must be committed for any changed to a table to be permanent. <br>
The SQLAlchemy object 'db' is created using the SQLAlchemy extension provided by flask in the initialization file. 

### Database Models in Detail
This section aims to describe the intricate details of the model classes, namely the relationships that exist between them and how they can be used to reference each other. Code snippets will include a <em>db</em> object. This is an instance of the SQLAlchemy flask extension instantiated using the Flask app object. This allows all SQLAlchemy functions to be performed through the db object. 
<br>
#### Make Class:
The Make class is used to store vehicle manufacturer details. It shares a one to many relationship with the <b>Model Class</b>, meaning each make can be a parent of multiple models, but every model can only belong to one make. A database relationship is used to represent the pairing of the two:
`models = db.relationship('Model', backref="make", lazy='dynamic')`
<em>models</em> is a relationship to the Model class. This allows a make object to retrieve a query object (because of the <em>dynamic</em> statement) of any models that it is a parent of. Since the relationship contains a <em>backref</em>, all models can access their make class parent via model.make, even though the model class does not have a make variable. 

####


<br><br>
Previous Page: [[Data Models]]  |  Next Page: [[Back End]]
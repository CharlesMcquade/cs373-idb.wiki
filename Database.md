## Source
We used the Edmunds Vehicle API to gather data for american made vehicle. The [[Edmunds API|http://developer.edmunds.com/]] is a RESTful API which allows, after signing up on their website,  two queries a second with a maximum of five thousand queries per day. Below is the basic class created to interface with the API: 
    
    class EdmundsAPI() :
	def __init__(self) :
		pass
	def get_makes(self):
		r = requests.get("{BASE_URL}/makes?fmt=json&api_key={API_KEY}".format(BASE_URL, API_KEY=API_KEY))
		get = json.loads(r.text)
		return get 

	def get_car_engine(self, style_id):
		r = requests.get("{BASE_URL}/styles/{style_id}/engines?fmt=json&api_key={API_KEY}".format(BASE_URL=BASE_URL, style_id=style_id, API_KEY=API_KEY))
		get = json.loads(r.text)
		return get 

	def get_car_style(self, style_id):
		r = requests.get("{BASE_URL}/styles/{style_id}?fmt=json&api_key={API_KEY}".format(BASE_URL=BASE_URL, style_id=style_id, API_KEY=API_KEY))
		get = json.loads(r.text)
		return get 


	def get_styles(self, make, model, year) :
		r = requests.get("{BASE_URL}/{make}/{model}/{year}/styles?fmt=json&api_key={API_KEY}&view=full".format(BASE_URL=BASE_URL, API_KEY=API_KEY, **locals()))
		get = json.loads(r.text) 
		return get 
 **get_makes()** returns with a response which has all makes, with each _make_ containing a list of all _models_ belonging to that make, and then each _model_ contains a list of each _year_ in which that model was produced. Finally, each year comes with an _id_, identifying it as the specific make/model/year combo. 

The id can be used to query the database for the numerous styles that specific make/model/year comes in, but it is also possible to query the API for the make/model/year by name (which is what is done in the class above). For this project, we are looking at American-made vehicles, so we chose three models for the first iteration of the project from three different makes and found their newest year. We then made a request to the API asking for their styles. The request returns a json which contains a list of the numerous styles available.  In order to not saturate our database with too much information on every specific model, we elected to choose the style of every model which had the most complete set of information- as some styles lack extra information like price, MPG, etc. If a style didn't exist with complete information on every category (which is common, especially for newer vehicles which haven't had their prices or MPG data released yet), we simply chose the first style in the list that was returned. 

Finally, with each style returned, we chose information that we believed would most completely convey the overall summary of the vehicle without saturating the potential user with too much information. Among the data chosen, a pseudo-model was created called 'Type', consisting of each possible combination of:
*  vehicle's size (compact, midsize, large), 
*  its submodel (consists of the number of doors concatenated with the specific body type of the vehicle), *  the fuel type(electric, gas, hybrid, flex-fuel, diesel), and 
*  how many driven wheels it has (4WD, AWD, FWD, RWD) 
This extra model was created for the future iteration of the website, so that when more vehicles are included it will be easy to find very similar vehicles by their type. 

Another pseudo-model was created for the transmission which dictates whether it is automatic or manual and how many speeds/gears it has. 

All of this data was processed into our own json files to be put into the database for the next iteration of the project. However, the data is also used currently to populate the website directly from the jsons. 

![](https://github.com/CharlesMcquade/cs373-IDB1/blob/master/UML.png)

***
## SQLAlchemy Database
At the core of MurikinMade.us is a MySQL database running under the [SQLAlchemy](http://www.sqlalchemy.org/) engine and Object Relational Mapper(ORM). Using SQLAlchemy enables vehicle information represented within Python objects to be added, deleted, and retrieved from the database by passing the objects to SQLAlchemy functions which interact with the database through the SQLAlchemy engine. All transactions are performed within "sessions" and must be committed for any changed to a table to be permanent. <br>
The SQLAlchemy object 'db' is created using the SQLAlchemy extension provided by flask in the initialization file. 

### Database Models in Detail
This section aims to describe the intricate details of the model classes, namely the relationships that exist between them and how they can be used to reference each other. Code snippets will include a <em>db</em> object. This is an instance of the SQLAlchemy flask extension instantiated using the Flask app object. This allows all SQLAlchemy functions to be performed through the db object. 
<br>
#### Make Class:
The Make class is used to store vehicle manufacturer details. It shares a <b>one to many relationship with the Model Class</b>, meaning each make can be a parent of multiple models, but every model can only belong to one make. A database relationship is used to represent the pairing of the two:<br>
`  models = db.relationship('Model', backref="make", lazy='dynamic')`<br>
<br>
<em>models</em> is a relationship to the Model class. This allows a make object to retrieve a query object (because of the <em>dynamic</em> statement) of any models that it is a parent of. Since the relationship contains a <em>backref</em>, all models can access their make class parent via model.make, even though the model class does not have a make variable. 

#### Model Class:
The Model Class is used to store vehicle model information. Each model instance contains information such as name, year, price, etc. Model contains a foreign key which links it to the Make relationship:<br>
`  make_id = db.Column(db.Integer, db.ForeignKey('make.id')`<br>
<br>
The Model Class has a <b>many to many relationship with the Engine Class and the Type Class</b>. This means that each model instance can be associated with multiple engines, types, and vice-versa. A real world example of this is the Ford Focus. The vehicle can have a 2.0L and 2.3L engine as well as come in the hatchback and sedan types. Similarly, the engines it uses are also used in other vehicle models, and other models come in sedan and hatchback types. To map this complicated relationship the Model Class contains two relationships that link to engines and types and uses association tables declared as metadata to the database:<br>
```
#models <-> engines relationship
engines = db.relationship("Engine", secondary=model_engine, backref="models", lazy="dynamic")
#models <-> types relationship
types = db.relationship("Type", secondary=model_type, backref="models", lazy="dynamic")
#association tables for model<>engine, and model<>type 
model_engine = db.Table('model_engine', db.metadata, db.Column('model_id', db.Integer, db.ForeignKey('model.id')), db.Column('engine_id', db.Integer, db.ForeignKey('engine.id')))
model_type = db.Table('model_type', db.metadata, db.Column('model_id', db.Integer, db.ForeignKey('model.id')), db.Column('type_id', db.Integer, db.ForeignKey('type.id')))
```
<br>
Using the association tables we can find all models, engines, and types mapped to each other via their id’s using join statements. This structure is used to avoid duplication in the model, engine, and type classes so that each entry can be unique. <br>
#### Engine Class:
The Engine Class is used to store engine statistics such as the number of cylinders, torque, fuel type, etc. Even though it shares a <b>many to many relationship to the Model Class</b> , the structure is much more simple. Since the Model Class creates the relationship between the two and links to an association table which uses the engine.id as a foreign key, SQLAlchemy automatically uses the engine.id primary key to tie the two together. 

#### Type Class:
The Type Class is used to store very basic type information. Although much more information is available through the [Edmunds API](http://developer.edmunds.com/api-documentation/overview/), the most intuitive information to use when describing a vehicle type is the name or style (SUV, sedan) and the number of doors. Like the Engine Class, the type shares a <b> many to many relationship to the Model Class</b>. Since the Model Class creates the relationship between the two and links to an association table which uses the type.id as a foreign key, SQLAlchemy automatically uses the typ.id primary key to tie the two together. 

#### Transmission Class:
The Transmission class is used to store transmission information. It is modeled very closely to the Engine class and also shares a <b>many to many relationship to the Model Class</b>. The transmission id and model id are both used in the model_transmission metadata table to link the two together. With this construct it is easy to request all models containing this transmission by querying transmission_object.models.all().



<br><br>
Previous Page: [[Data Models]]  |  Next Page: [[Back End]]
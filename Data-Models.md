![](https://github.com/CharlesMcquade/cs373-IDB1/blob/master/UML.png)

***

## Models 

The design principle behind the MurikinMade data model is fairly simple. The most intuitive way to search vehicles is by make, model, engine, and type. Our models are designed to encapsulate the key elements that make up each of these categories. <br>

### Make
Make refers to the manufacturer of the vehicle. For example Ford, Dodge, and Chevrolet are all makes. This class contains useful information about the manufacturer, such as its headquarters and CEO, although this information is not a part of the Edmunds API.

<em>Attributes</em>:
* Name - Brand
* Headquarter Location - City and State
* CEO - Current
* Year Established - Date
* Manufacturing Countries - Count
These attributes were chosen to represent a make simply because they are key points of interest when searching for information about a brand. A user would not have to spend time researching elsewhere for basic company information. <br>

###Model
Model represents a specific vehicle within a vehicle make. Examples include Challenger, Mustang, Explorer, etc. This data model is the most critical because it is a collection of all other models and data into one unique entity. Vehicle models contain multiple pieces of data that serve as links to other data models that are critical to our system and abstract data mapping. That can be seen in the UML.pdf file in the website public repository. This diagram clearly illustrates the Vehicle Model model's importance to the structure of the site because it is the center of the diagram that serves as a sort of pivot point in the website flow that links all of the information together.

<em>Attributes</em>:
* Name - The name of the vehicle model
* Make ID - An Id number that represents a vehicle make
* Year - The year the vehicle model was manufactured
* Price - The sales price of the vehicle model
* Engine ID - An Id number that represents a vehicle engine
* Type ID - An Id number that represents a vehicle type
* Transmission ID - An Id number that represents a vehicle transmission

<br>

###Engine
The 'Engine' model represents a particular engine and a collection of relevant data that characterize its features and capabilities. Every engine is contained within one or more cars, and a given car can have sub-models which use different engines, making it a many-to-many relationship with the 'Model' model. 

<em>Attributes</em>:
* Name - what the engine is called
* Cylinders - Number of Cylinders in the Engine
* Horsepower - The Documented Horsepower of the Engine
* Fuel Type - Type of Fuel Consumed by the Engine (Gas, Electricity, etc.)
* Torque - The Torque of the Engine
* Size - The Size of the Engine

We chose these attributes to represent the 'Engine' model because they are the key points of interest when discussing what makes an engine unique from other engines. In turn, the engines are what make different vehicle models unique, therefore the relevance of these points extends to the vehicle models and serves to differentiate them from one another. <br>

###Type
The 'Type' model 

<br><br>
Previous Page: [[Overview]]  |  Next Page: [[Database]]
![](https://github.com/CharlesMcquade/cs373-IDB1/blob/master/UML.png)

***

## Models 

The design principle behind the MurikinMade data model is fairly simple. The most intuitive way to search vehicles is by make, model, engine, and type. Our models are designed to encapsulate the key elements that make up each of these categories. <br>

### Make
Make refers to the manufacturer of the vehicle. For example Ford, Dodge, and Chevrolet are all makes.<br> 
<em>Attributes</em>:
* Name - Brand
* Headquarter Location - City and State
* CEO - Current
* Year Established - Date
* Manufacturing Countries - Count
These attributes were chosen to represent a make simply because they are key points of interest when searching for information about a brand. A user would not have to spend time researching elsewhere for basic company information. <br>

###Model

<br>

###Engine
The 'Engine' model represents a particular engine and a collection of relevant data that characterize its features and capabilities. Every engine is contained within at least one car and therefore shares a one-to-many relationship with the 'Model' model. 
<em>Attributes</em>:
* Name - what the engine is called
* Cylinders - Number of Cylinders in the Engine
* Horsepower - The Documented Horsepower of the Engine
* Fuel Type - Type of Fuel Consumed by the Engine (Gas, Electricity, etc.)
* Torque - The Torque of the Engine
* Size - The Size of the Engine

We chose these attributes to represent the 'Engine' model because they are the key points of interest when discussing what makes an engine unique from other engines. In turn, the engines are what make different vehicle models unique, therefore the relevance of these points extends to the vehicle models and serves to differentiate them from one another. <br>

<br><br>
Previous Page: [[Overview]]  |  Next Page: [[Database]]
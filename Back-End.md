# The Server
The server we use is provided by [[Rackspace|http://www.rackspace.com/]], and runs [[Ubuntu 14.04 LTS|http://releases.ubuntu.com/14.04/]]. There were a few slight hiccups at first with getting python's virtualenv to behave on Ubuntu due to a problem with the distribution, [[this|http://stackoverflow.com/questions/27573710/where-is-the-ensurepip-module-source-code-pyvenv-returned-non-zero-exit-status]] stackoverflow post fixed it for us. Another slight issue came about with Flask's logging disliking our port. We found that, upon inspecting Flask's source code, changing 
    app.run(host='0.0.0.0', port='80') 
to 
    app.run(host='0.0.0.0', port=80)
Fixed the logging issue- it was due to the port being a string rather than an int. 

## The Setup
With the aforementioned issues covered, we'll go into a little more detail as to how we set up the server on Rackspace. Upon creation of the virtual machine that is to run our server, Rackspace gives you a randomly generated root password to initially ssh into the server with. The first thing we did following the first ssh in was to change the root password to improve security. 

Next, we ran [[Everett Toew's|https://github.com/everett-toews]] [[secure.sh|https://github.com/everett-toews/rackspace-developer-doubleplusgood/blob/gh-pages/scripts/secure.sh]] script, after we made some slight modifications to it for our liking. The modifications and scripts derived from Everett's can be viewed [[here|https://github.com/CharlesMcquade/serversetup]].

Primarily, our rendition of Everett's secure.sh removes the adding of a default user and separates that functionality into another bash script (the one named add_user.sh on the repo), in order to add multiple users. add_user.sh also asks for a file containing the public key of the user so that they may ssh in. It also doesn't disable root login, this was disabled because we lost a few virtual machines to incorrect configurations at first, but it is recommended that you disable it as soon as you can confirm that you can ssh in on other accounts. The accounts have sudo access.

In order for everyone in the project group to be able to modify files on the server that may not be owned by them, we [[created a group|http://linux.die.net/man/8/groupadd]] under linux and added all of the users to that group (projgrp), subsequently ensuring that all files added to the server for the purpose of being used on the website were [[owned by that group|http://linux.die.net/man/1/chown]]. This allows everyone in the group an equal amount of power over the server, while also protecting it from those not in the project group. 

After all of the users had been created and it was confirmed we could all login, we [[cloned the repo|https://help.github.com/articles/cloning-a-repository/]] into a directory on the machine and verified we could all modify data within that directory (after adding that directory and all subsequent files to be owned by the projgrp group). Once this was confirmed, we proceeded to make an isolated [[python3 virtual environment|https://docs.python.org/3/library/venv.html]] for development on the server and agreed on a shared name/group of packages to be installed through [[pip|https://docs.python.org/3/installing/]] so that we could also work on the website from our local machines. The packages we used were:

* [[requests|http://docs.python-requests.org/en/latest/]]
* [[Flask|http://flask.pocoo.org/]]
* [[Flask-SQLAlchemy|https://pythonhosted.org/Flask-SQLAlchemy/]]

# The backend
## Flask
As per the project specifications, **Flask** is used as our website's backend. [[Flask|http://flask.pocoo.org/]] is "is a microframework for Python based on Werkzeug, Jinja 2 and good intentions.", it utilizes the view-model relation to render pages and query data, with a heavy emphasis on [[Jinja 2|http://jinja.pocoo.org/docs/dev/]] for templating. 

In order to render a page, or _view_, a function must be assigned to that page. Then, a decorator specifying the route to that function must be wrapped around that function. For example: 

    @app.route('/models/<make>/<model>')
    def single_model(make, model):
	    try :
		    return render_template('single_model.html', make_name=make, model_name=model, model=models_dict[make][model])
	    except TemplateNotFound:
		    abort(404) 
The above function is responsible for rendering the html page for a specific model. Notice the arguments in the wrapper function enclosed by '<>':

    @app.route('/models/<make>/<model>')

This tells the wrapper that we are expecting two arguments, namely make and model, to be specified in the url path. This is shown in the parameter list of the function: 

    def single_model(make, model):

When navigating to the webpage for a specific model, one could type, for example '<url-here>/models/chevrolet/camaro'. Subsequently, 'chevrolet' and 'camaro' will be passed as the _make_ and _model_ variables to the function, respectively. Now we can examine the next bit of code, where we return the rendered template: 

    try:
        return render_template('single_model.html', make_name=make, model_name=model, model=models_dict[make][model])
    except TemplateNotFound:
        abort(404)

We are defining the function to return the rendered template and pointing it toward the html page 'single_model.html'. We are also supplying the render_template() function named arguments. The named arguments are required by Jinja 2 to format the webpage prior to being sent to the client. Finally, this statement is enclosed within a try/except clause. This is, in essence, a reflex response to inquiries which are not valid due to either the make, model, or both not being in the database of vehicles. The _TemplateNotFound_ is an error raised by Jinja 2 if it cannot find the template specified, and we tell the function to abort and return the client a generic **404 - File Not Found** error if this is the case. 

## Jinja 2
[[Jinja 2|http://jinja.pocoo.org/docs/dev/]] is a powerful [[template processor|https://en.wikipedia.org/wiki/Template_processor]] packaged with Flask which allows inheritance and in-line python. In summary, each _.html_ page can be related to a class and broken up into blocks. A page can extend another, wherein it inherits all of the code from the parent's page, unless it dictates its own block with the same name, in which case it will take on its own code for each specified block. Furthermore, declarations, statements and expressions can be included in pages using Jinja 2's syntax which subsequently interpreted and processed by the processor prior to serving the fully formatted page. 

In the above example, we covered the function in _views.py_ used to return a webpage populated with the information on a specific model. We said that Jinja 2 is passed the page and named arguments (which it must be expecting) and then handles rendering the page. We'll further use this example to expand on the Jinja 2's capabilities utilized by this project. Here is the html code for _single_model.html_

    {% extends "index.html" %}
    {% block extra_head %}
    <link href="{{ url_for('static', filename='stylesheets/details-page.css') }}" rel="stylesheet">
    {% endblock %}

        {% block content %}
            <div class="jumbotron content-section-a">
                <div class="container">
                    <div class="col-lg-6">
                        <h1>{{ make_name.title() }} {{ model_name.title() }}</h1>
                        <a href="#">Media</a>
                    </div>
                    <div class="col-lg-6">
                        <ul class="list-unstyled">
                            {% for k, v in model.items() %} 
                            {% if k == 'engine_id' %}
                            <li><h3>{{ k.title() }}</h3> <p><a href="/engines/{{ v }}">{{ v }}</a></p></li>
                            {% elif k == 'make_id' %}
                            <li><h3>Make</h3> <p><a href="/makes/{{ make_name }}">{{ make_name }}</a></p></li>
                            {% elif k == 'type_id' %}
                            <li><h3>{{ k.title() }}</h3> <p><a href="/types/{{ v }}">{{ v }}</a></p></li>
                            {% elif k == 'transmission_id' %}
                            <li><h3>{{ k.title() }}</h3> <p><a href="/transmissions/{{ v }}">{{ v }}</a></p></li>
                             {% elif k != 'id' %}
                            <li><h3>{{ k.title() }}</h3> <p>{{ v }}</p></li>
                            {% endif %}
                            {% endfor %}
                        </ul>
                    </div>
                </div>


            </div>
      {% endblock %}

Not your typical _.html_ source! At the very beginning, on line one, we can see inheritance being exercised as _single_model.html_ _extends_ _index.html_, here it is again: 
   
    {% extends "index.html" %}

For our project, _index.html_ acts as the _base_ page for all of our pages, and is formatted in such a way that every other page need only specify what elements of _index.html_ it would like to change or add, greatly reducing redundancy and improving overall efficiency and organization of the .html code. The next line of code exercises the ability to add code to the base page: 

    {% block extra_head %}
    <link href="{{ url_for('static', filename='stylesheets/details-page.css') }}" rel="stylesheet">
    {% endblock %}

In index.html, this block is declared and then immediately ended in order for other pages which extend index.html to add extra references to the \<head\> element if it needs to- like, for example, each of the tables needing reference to their respective javascript and css files. This page adds its style page and ends the block. Inside, we see double curly-brackets ({{ and }}) which tell jinja2 to evaluate that line, with url_for being a jinja2 function which evaluates the path to the specified filename, given the specified directory. We see another extension with 

    {% block content %}
    ...

Which is declared in index.html. Each .html file in our project uses this block for its primary content. A few interesting lines are inside the block as well, the first one: 
    
    ...
    <h1>{{ make_name.title() }} {{ model_name.title() }}</h1>
    ...

Here, make_name and model_name are two variables passed in by the render_template() function call in _views.py_. These are self-explanatory: the make and model name, respectively. The .title() after each is simply a string python function to capitalize each word in the string. The next clause demonstrates how the data from the json files (which are loaded into memory in the form of a dict) populate the information that will be displayed to the user. 

    {% for k, v in model.items() %} 
       ...
    {% endfor %}

The {% and %} enclose a for loop which loops through the keys/values of the model dict passed in by render_template(). This iterates over each data field for the specific model and populates the list of data. The 

    {% if k == 'engine_id' %}
        ...
    {% endif %}
and other fields are just specific conditions to correctly format each list item. 

The power of jinja 2 is clearly demonstrated through our site. We have a massive amount of data being served by the backend, with each vehicle belonging to a make, a type, and references to specific pages with more details on their type, engine, and transmission. This is all done easily with jinja 2, and allows a very organized, minimalistic structure to the code for each page. 

<br><br>
Previous Page: [[Database]]  |  Next Page: [[Front End]]
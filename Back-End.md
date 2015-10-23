# The Server
The server we use is provided by [[Rackspace|http://www.rackspace.com/]], and runs [[Ubuntu 14.04 LTS|http://releases.ubuntu.com/14.04/]]. There were a few slight hiccups at first with getting python's virtualenv to behave on Ubuntu due to a problem with the distribution, [[this|http://stackoverflow.com/questions/27573710/where-is-the-ensurepip-module-source-code-pyvenv-returned-non-zero-exit-status]] stackoverflow post fixed it for us. Another slight issue came about with Flask's logging disliking our port. We found that, upon inspecting Flask's source code, changing 
    app.run(host='0.0.0.0', port='80') 
to 
    app.run(host='0.0.0.0', port=80)
Fixed the logging issue- it was due to the port being a string rather than an int. 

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
[[Jinja 2|http://jinja.pocoo.org/docs/dev/]] is a powerful [[template processor|https://en.wikipedia.org/wiki/Template_processor]] packaged with Flask which follows an object-oriented design. In summary, each _.html_ page can be related to a class and broken up into blocks. A page can extend another, wherein it inherits all of the code from the parent's page, unless it dictates its own block with the same name, in which case it will take on its own code for each specified block. Furthermore, declarations, statements and expressions can be included in pages using Jinja 2's syntax which subsequently interpreted and processed by the processor prior to serving the fully formatted page. 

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

Not your typical _.html_ source! At the very beginning, on line one, we can see the class analogy being exercised as _single_model.html_ _extends_ _index.html_, here it is again: 
   
 {% extends "index.html" %}

For our project, _index.html_ acts as the _base_ page for all of our pages, and is formatted in such a way that every other page need only specify what elements of _index.html_ it would like to change or add, greatly reducing redundancy and improving overall efficiency and organization of the .html code. 


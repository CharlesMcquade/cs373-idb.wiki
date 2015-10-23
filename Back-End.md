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

We are defining the function to return the rendered template and pointing it toward the html page 'single_model.html'. We are also supplying the render_template() function named arguments. The named arguments are required by Jinja 2 to format the webpage prior to being sent to the client. Finally, this statement is enclosed within a try/except clause. This is, in essence, a reflex response to inquiries which are not valid due to either the make, model, or both not being in the database of vehicles. The _TemplateNotFound_ is an error raised by Jinja 2 if it cannot find the template specified, and we tell the function to abort and return the client a generic 404 - File Not Found error if this is the case. 

## Jinja 2
 
## Splash page:

The Splash Page was based on the Landing Page bootstrap template by IronSummitMedia. We heavily modified the available files to tailor the splash page to our needs. Our idea was to create a minimal design splash page to maximize appearance and also to connect the background of the splash page to the theme of our web application. 

The buttons were modified with the aid of the Font-Awesome icons to add a more pleasing appearance. 

The Navbar was tailored to stay fixed to the top of the splash page. The Home and About buttons were modified so that there were no unnecessary paddings. The footer contained the logo of Edmunds.com which was the source of our data.

##About page:

The About Page was based on the Agency Template, again by IronSummitMedia. Once again, the source files were modified, but not as heavily to suit to our needs. Instead of the single row in the original file, we created 2 rows, so that all the team-members images can be viewed clearly. Each team-member has a bio, their responsibilities, the number of commits, issues and unit tests that they participated in. At the end of the About page, there is a list which details the total number of commits, issues, unit tests as well as the links to the Github repo, issues tracker and the wiki page. 

We used Jinja2 to extend the design of the navigation bar and the footer on the splash page and incorporated that design across all our pages. 

##Model List Pages:

The Model List Pages are reached from the links in the three buttons in the center of the home page. Each data model has its own Model List Page that displays a table filled with every instance of that data model along with all of its relevant information that was discussed on the [[Data Models]] page. 

The tables have the ability to have the rows sorted based on column values. This feature can be used by simply clicking the column title of the column that the user desires the order of the rows to be dependent on. Once clicked, a JavaScript function is called in sortable.js that quickly reorders the rows of the table to be in ascending or descending order based on the current state of the title cell that was clicked. When the rows are sorted in ascending order, a small arrow will appear next to the column title that will be pointing upward. On the other hand, when there is an arrow pointing downward next to the column title it is an indication that the rows are currently being sorted in descending order. We were able to implement this feature quickly using some source code implemented by Kryogenix Consulting, found at http://www.kryogenix.org/code/browser/sorttable/sorttable.js. The styling of the table was found at https://www.freshdesignweb.com/free-css-tables/.

The tables are populated with data by the templating engine Jinja 2, using the json files which emulate the models of our data. 

##Model Instance Pages:

The model instance pages showcase information about a particular instance of our American vehicle models. On the left side of the page, it displays the name of a particular model (Vehicle Make, Engine, Vehicle Model). On the right side of the page, the attributes for that model is shown. These attributes displayed on the page are derived from our vehicle model architecture. All the model instance information is also populated using Jinja 2. 

Embedded media includes an image of the particular model. Examples include a Ford Mustang, an Engine, and the Ford logo. In attempt to embed media across linkable pages on the table, theres also a template image of a transmission machine. For phase 1, these images are static for now. In the next phase, the embedded media will be populated by referencing the Edmunds API to obtain the image associated with a particular JSON object result. It goes without saying that these results should pertain to the structure of our vehicle data model.

From a design standpoint, the colors chosen on this page aims to conform to the overarching template outlined by the splash page. As with the rest of the pages on the site, basic Bootstrap templates were used to assist in designing the basic structure of the page.

##Animations

For phase 3, we integrated animations to the website in order to enhance the presentation. Animsition (http://git.blivesta.com/animsition/) was used to create fade transitions while navigating between pages. An obvious advantage of using this jQuery plugin is that it does display fairly nice animations that could be leveraged in the future. A disadvantage is the load time that the plugin inccurs, where the website would always show a loading circle whenever the page is loaded for the first time.


<br><br>
Previous Page: [[Back End]]  |  Next Page: [[Search Engine]]
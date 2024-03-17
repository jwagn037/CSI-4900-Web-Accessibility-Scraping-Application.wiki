# Preamble
To get WASA up and running on your machine, you will need to clone this repository. Then, follow the rest of the steps herein.

The Angular project contained in WASA -> Frontend uses only CSR (Client Side Rendering) for now, as opposed to SSR and SSG which are superior for SEO.

# Postgres configuration

For the Flask API to scrape the web politely, you need to configure a Postgres database. **If you do not do this, then every query you make will be a new request to a target URL, even if you have queried that URL before.** Instructions for this are forthcoming.

# API configuration
## Flask Configuration

Install Python on your machine. You will need Pip!

Navigate to the backend folder of the project and install virtualenv with the command:
> pip install virtualenv

Create your new environment with the command:
> virtualenv venv

One Windows devices, start the virtual environment with:
> venv\Scripts\activate.bat

Install the included dependencies:
> pip install -r requirements.txt

To run the API within your newly installed virtual environment, run Flask with the command:
> flask run

You can navigate to the default port 500 at http://localhost:5000/ to see the API's status. 

## PostgreSQL Database
To begin making requests to the API, you will need to configure a PostgreSQL database.
1. Install PostgreSQL.
2. Create a new database.
3. Use the query provided at ./backend/wasa_db_config.txt to construct the database.
4. Set up a service user for the database with appropriate permissions.
5. Go to ./backend/app.py and configure this section of code with your service user's login credentials (**Note:** this isn't a secure way to do this, but it's the easiest way. You might prefer e.g. using an environment variable or a secrets file to store and pull your credentials so that your username and password don't end up on GitHub):

Now that you are ready to make a request, there are two options. First, you could continue to configuring the frontend in the following section. Second, you could submit a request using an API testing tool like Insomnia. If you choose the second option, you will get a result like this:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/5f035955-84d2-4362-9b73-22f5776dcac0)

Congrats! You have configured the Flask API.

**Note:** If you are using Visual Studio Code like I am, sometimes you will need to manually set the Python interpreter path to run the virtual environment needed for the flask API. To do this: 
1. open VS Code 
2. press CTRL + shift + p
3. search "Python Interpreter"
4. set path to: .\backend\env\Scripts\python.exe

# Angular Configuration
See [1] for detailed Angular installation instructions.

Install https://nodejs.org/en from their downloads page.

Verify that node.js is installed correctly with the command:
`npm -v`

Install the Angular CLI globally:
`npm install -g @angular/cli`

Navigate to the frontend Angular project folder. This is at /frontend/WASA-frontent/

Start the project:
`ng serve --open`

Navigate to http://localhost:4200/ in a web browser. You will see the light or dark theme version of the project depending on your computer's theme settings. The following is an example of the light theme:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/35f5b46c-cd92-416f-9a6e-2c3bc38133ae)

Dependencies for this Angular project are located at frontend -> WASA-frontend -> src -> package.json and can be installed by navigating the project folder and running:
`npm install`

# Sources

[1] https://angular.io/guide/setup-local
# Preamble
To get WASA up and running on your machine, you will need to clone this repository. Then, follow the rest of the steps herein.

The Angular project contained in WASA -> Frontend uses only CSR (Client Side Rendering) for now, as opposed to SSR and SSG which are superior for SEO.

# API configuration
## Flask Configuration

Install Python on your machine. You will need Pip!

Navigate to the backend folder of the project and install virtualenv with the command:
> pip install virtualenv

Create your new environment with the command:
> python -m virtualenv venv

One Windows devices, start the virtual environment with:
> venv\Scripts\activate.bat

Install the required dependencies:
> pip install -r requirements.txt

To run the API within your newly installed virtual environment, run Flask with the reload option using the command:
> flask run --reload

You can navigate to the default port 5000 at http://localhost:5000/ to see the API's status. **You should get an error! You need to set up your database to resolve this error:**
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/cee5f260-995e-44e2-83e4-ed089f90508a)

## PostgreSQL Database
For the Flask API to scrape the web politely, you need to configure a Postgres database. **The API will not function without this!** This is intentional: you should not be scraping the internet without caching the results to prevent unnecessary queries.

To begin making requests to the API, you will need to configure a PostgreSQL database.
1. [Install Postgres.](https://www.postgresql.org/download/) I used the defaults, but you shouldn't need to install anything from Stack Builder.
2. Create a new database. In pgAdmin:
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/54c8bd7b-1bda-438f-8958-3137c1db3fd6)
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/93a88d33-95aa-4d7e-b357-401a5f68457b)

3. Open the query tool on the database. Use the query provided at ./backend/wasa_db_config.txt to construct the database:
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/7bcd7ec6-b245-47a1-b6d3-288edfeda727)

4. Set up a service user for the database with appropriate permissions. First, create a user with superuser permissions:
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/2b9f16b9-188e-4b84-82bf-16c12b2d4aa8)

Then, grant the service user CTc permissions on the database:
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/316c77f7-cabf-4919-be75-3f955f99aba1)

5. Go to ./backend/app.py and configure this section of code with your service user's login credentials (**Note:** this isn't a secure way to do this; it is the easiest way. You might prefer e.g. using an environment variable or a secrets file to store and pull your credentials so that your username and password don't end up on GitHub):
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/b8435469-8ad0-4559-a497-972abc1d6e75)

Now you are ready to make a request. There are two options you can choose from:
1. (**discouraged**) You could continue to configuring the frontend in the following section. Then, you can use the provided form to try to make a query. I suggest you **don't** do this, because if something goes wrong, it won't be clear what the problem is.
2. (**recommended**) You could submit make a request through your browser, or using an API testing tool like Insomnia. The advantage of this approach is that you will know right away if something is wrong with your API configuration. Using the sample query `http://localhost:5000/url?data=https://www.cbc.ca/arts/q/r-l-stine-says-writing-from-your-heart-is-overrated-1.7083973` you should get a JSON response in-browser:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/ce7d89ad-5cde-4fb8-8843-5e879b5cfe8f)

Congrats! You have configured the Flask API. Proceed to configure the frontend API.

### Troubleshooting tips
* If you can't install dependencies, you need to install Python. Verify that you have a valid Python installation in command line. Also verify that you have Pip. You NEED Pip.

* If Flask doesn't run, you should double-check which Python interpreter you have selected. If you are using Visual Studio Code like I am, sometimes you will need to manually set the Python interpreter path to run the virtual environment needed for the flask API. To do this: 
1. open VS Code 
2. press CTRL + shift + p
3. search "Python Interpreter"
4. set path to: .\backend\env\Scripts\python.exe

* If you succeed in running Flask but you can't resolve the internal error, re-visit the steps for configuring your database. 99% of my issues with this were syntactic where either my database name or service user credentials in app.py did not match the settings I had for that user on pgAdmin.

* If your credentials match between your database and app.py, restart Flask. The reload option should do this for you, but it's good to double check.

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
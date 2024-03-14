# General notes
This project uses:
* Python 3.12.1
* Flask 3.0.0
* Beautiful Soup 4.12.2 (requires Python version 3.6 or greater)

If you are using Visual Studio Code like I am, sometimes you will need to manually set the Python interpreter path. To do this follow these steps: open VS Code -> press CTRL + shift + p -> search "Python Interpreter" -> set path to: .\backend\env\Scripts\python.exe

The Angular project contained in WASA -> Frontend uses only CSR (Client Side Rendering) for now, as opposed to SSR and SSG which are superior for SEO.

# Postgres configuration

For the Flask API to scrape the web politely, you need to configure a Postgres database. **If you do not do this, then every query you make will be a new request to a target URL, even if you have queried that URL before.** Instructions for this are forthcoming.

# Flask API configuration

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

You can navigate to the default port 500 at http://localhost:5000/ to see the API's status. Alternatively, if you want to submit a request, you can do this in 2 ways. The first way is to follow the instructions in the following section, _Angular Configuation,_ and submit a query through the submission form. The second way is to use an API testing tool like Insomnia:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/5f035955-84d2-4362-9b73-22f5776dcac0)

Congrats! You have configured the Flask API.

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
# General notes
This project uses:
* Python 3.12.1
* Flask 3.0.0
* Beautiful Soup 4.12.2 (requires Python version 3.6 or greater)

If you are using Visual Studio Code like I am, sometimes you will need to manually set the Python interpreter path. To do this follow these steps: open VS Code -> press CTRL + shift + p -> search "Python Interpreter" -> set path to: .\backend\env\Scripts\python.exe

# Backend virtual environment (using requirements.txt)
These are the **recommended steps** for setting up the virtual environment.

**In the backend folder,** install virtualenv with the command:
> pip install virtualenv

Create your new environment with the command:
> virtualenv venv

Set up the virtual environment:
> env\Scripts\activate.bat

Install dependencies:
> pip install -r requirements.txt

# Backend virtual environment (Manual steps)
Flask should be run within a virtual environment. To create a virtual environment in Visual Studio Code, we run the commands:
> pip install virtualenv

> virtualenv venv

(We can technically use any name for the virtual environment, but "venv" is conventional.)

On Windows devices, we can activate the environment with the command:
> venv\Scripts\activate.bat

(This command is different on macOS.)

Now that we have a virtual environment for our project, we want to install Flask, the Python requests library, and Beautiful Soup 4 within that environment with the commands:
> pip install flask

> pip install requests

> pip install beautifulsoup4

To run our app, we configure app.py in the same folder, save it, and run Flask with the command:
> flask run

The Flask API can be navigated to with a web browser at http://127.0.0.1:5000/ to show its status, but a better approach is to use an API testing tool such as Insomnia or Postman to make queries:
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/5f035955-84d2-4362-9b73-22f5776dcac0)

During development we might optionally start Flask using the following command so that Flask tries to reload when it detects changes to its code:
> flask run --reload

To *stop* the virtual environment, use the command:
> deactivate

Sample app.py that rips a webpage's HTML and prints it to a web browser. By default, this is on port 5000.
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/53a7a0b3-91f9-4ba0-b9ec-6fb20dbbd167)

# Frontend (Angular) installatio
See [1] for detailed Angular installation instructions. These are what worked on my machine:

Install https://nodejs.org/en from their downloads page.

Verify that node.js is installed correctly with the command:
`npm -v`

Install the Angular CLI globally:
`npm install -g @Angular/cli`

Start the project locally:
`ng serve --open`

Navigate to http://localhost:4200/ in a web browser:

![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/261b14cc-144e-4091-b038-952e4b860c40)

Dependencies for this Angular project are located at frontend -> WASA-frontend -> src -> package.json and can be installed by navigating the the WASA-frontend directory and running:
`npm install`

The project contained in WASA -> Frontend will use only CSR (Client Side Rendering) for now, as opposed to SSR and SSG which are superior for SEO.

# Sources

[1] https://angular.io/guide/setup-local

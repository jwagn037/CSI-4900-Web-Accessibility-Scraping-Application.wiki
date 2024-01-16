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

During development we might optionally start Flask using the following command so that Flask tries to reload when it detects changes to its code:
> flask run --reload

To *stop* the virtual environment, use the command:
> deactivate

Sample app.py that rips a webpage's HTML and prints it to a web browser. By default, this is on port 5000.
![image](https://github.com/jwagn037/CSI-4900-Web-Accessibility-Scraping-Application/assets/123516567/53a7a0b3-91f9-4ba0-b9ec-6fb20dbbd167)


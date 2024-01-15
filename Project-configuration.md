# General notes
This project uses:
* Python 3.12.1

# Backend installation (steps on my machine)
Flask should be run within a virtual environment. To create a virtual environment in Visual Studio Code, we run the commands:
> pip install virtualenv

> virtualenv env

(We can use any name for the virtual environment, but by convention "env" is the most popular.)

On Windows devices, we can activate the environment with the command:
> env\Scripts\activate.bat

(This command is different on macOS.)

Now that we have a virtual environment for our project, we want to install Flask with the command:
> pip install flask
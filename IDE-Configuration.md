If you want to develop on game-board, here is how to setup your development environment in some common IDEs
#Intellij
## Import the project
- File -> Open
- Select the top level directory for this repository
- Project settings
	- Project
		- Project SDK should be set to python env set up before. If not, click new > python SDK. Select existing environment, which should be in your home directory in the .virtualenvs directory.
	- Modules
		- Select the `+` sign > New Module
		- Python
			- Select the checkbox next to Django
			- Application name: Game Board, Next
			- Module Name: Game Board, Finish
		- Click on the new module
			- Change project root to src directory
			- Change settings to point at gameboardapp/settings.py
			- Point manage script to the manage.py file
	- Apply and OK
## Setup a configuration
- Add Configuration
	- Host: localhost
	- Environment Variables: Click on the right side of the text box
		- Add `DJANGO_SETTINGS_MODULE` with its value being `gameboardapp.settings`
	- Apply and OK
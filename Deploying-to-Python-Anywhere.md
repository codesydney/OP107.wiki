1. Copy all your working Python programs to your GITHub repository.<br/>
2. Login to Python Anywhere.<br/>
From PA environment, click ‘$ Bash’ button from New Console section.
Just to check your current working directory, enter pwd in the command line (optional).
Enter this statement in command line, to make Virtual Environment.
mkvirtualenv --python=/usr/bin/python3.4 env
Enter this statement in command line, to install Flask
pip install flask
Copy or clone your Project GIT hub directory using this command git clone https://github.com/MyUsername/FlaskIntro.git 
Go to PA dashboard, then click ‘Web’ from the main menu.
Click ‘Add a New Web App’ button, ignore the upgrade option, click ‘Next’.
Select ‘Manual Configuration'. 
Select ‘Python 3.4’ 
Enter this directory location and the main controller file, then click ‘Next’ 
/home/MyUsername/flaskintro/app.py
Note: Your web application is now published live.
Check the WSGI configuration file, be sure that these statements exist. 
import sys

project_home = '/home/myUsername/flaskintro'
if project_home not in sys.path:
sys.path = [project_home] + sys.path

from app import app as application

Your website is now live, go to your browser to check.
http://myUsername.pythonanywhere.com
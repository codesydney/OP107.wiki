1. Copy all your working Python programs to your GITHub repository.<br/>
2. Login to Python Anywhere.<br/>
3. From PA environment, click ‘$ Bash’ button from New Console section.<br/>
4. Enter this statement in command line, to make Virtual Environment.<br/>
mkvirtualenv --python=/usr/bin/python3.6 env (note: assuming you are using python3.6)<br/>
5. Install prerequisites<br/>
* pip3 install Flask<br/>
* pip3 install chatterbot<br/> 
* pip3 install SQLAlchemy<br/>
5. Clone your Project GIT hub directory using this command<br/> 
git clone https://github.com/MyUsername/projectname.git(eg. https://github.com/codesydney/OP107.git)<br/>





6.Go to PA dashboard, then click ‘Web’ from the main menu.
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
1. Copy all your working Python programs to your GITHub repository.<br/>
2. Login to Python Anywhere.<br/>
3. From PA environment, click ‘$ Bash’ button from New Console section.<br/>
4. Set Virtual Environment.<br/>
mkvirtualenv --python=/usr/bin/python3.4 env<br/>
5. Install prerequisites<br/>
* pip3 install Flask<br/>
* pip3 install chatterbot<br/> 
* pip3 install SQLAlchemy<br/>
6. Clone your Project GIT hub directory using this command<br/> 
git clone https://github.com/MyUsername/projectname.git(eg. https://github.com/codesydney/OP107.git)<br/>
7. Go to PA dashboard, then click ‘Web’ from the main menu.<br/>
8. Click ‘Add a New Web App’ button, ignore the upgrade option, click ‘Next’.<br/>
9. Select ‘Manual Configuration'.<br/> 
10. Select ‘Python 3.6’.<br/>
11. Web app will be set up.<br/>
12. Under Virtualenv,type 'env' and tick.<br/>
13. Under Code -> WSGI Configuration file, put the below. <br/>
import sys<br/>
path = '/home/codesydneychatterbot/OP107'<br/>
if path not in sys.path:<br/>
    sys.path.append(path)<br/>
from app import app as application<br/>

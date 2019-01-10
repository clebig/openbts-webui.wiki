**Installation of WebUI**

Install Python 2.7

`sudo apt-get install python`

Install Django:

`svn co http://code.djangoproject.com/svn/django/trunk/`

`cd trunk`

`sudo python setup.py install`

Copy WebUI sources to some folder:

`git clone https://github.com/datsideofthemoon/openbts-webui/`

`cd openbts-webui`

This will create openbts-webui folder with sources.

**Configuring**

Edit settings.py file:

`gedit settings.py`

Change SQLite database name to OpenBTS database file:

>DATABASES = {

>     'default': {

>         'NAME': '/etc/OpenBTS/OpenBTS.db',                

You also need to chroot OpenBTS folder and OpenBTS.db file for Django access.

Change MEDIA_ROOT to folder media (inside openbts-webui/webgui) containing the application:

> MEDIA_ROOT = '/home/user/openbts-webui/webgui/media'

Change TEMPLATE_DIRS to folder html (inside openbts-webui/webgui) containing html templates:

> TEMPLATE_DIRS = (
>   "/home/user/openbts-webui/webgui/html", )

Now its ready for the run.

**Running**

You need to start developer server to serve django pages:

`cd home/user/openbts-webui`

`sudo python manage.py runserver`

Thats all! Now you can access webui from browser with [http://localhost:8000/webgui/main](http://localhost:8000/webgui/main)

If you want to make server public:

`sudo python manage.py runserver 0.0.0.0:8000`

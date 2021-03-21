Python 3 Installation on Windows

	1. Step 1: Select Version of Python to Install
1. 	Step 2: Download Python Executable Installer from 	“https://www.python.org/downloads/windows/”
1. 	Step 3: Run Executable Installer
1. 	Step 4: Verify Python Was Installed On Windows.
1. 		Open the CMD as administrator and type-
1. 		python --version
1. 	Step 5: Verify Pip Was Installed.
1. 		Open the CMD as administrator and type-
1. 		pip --version

1. 	Step 6: Add Python Path to Environment Variables


Installing the Django 
	Installation instructions are slightly different depending on whether you’re installing a 	distribution-specific package, downloading the latest official release, or fetching the 	latest development version.
	Open the CMD as administrator and type-
python -m pip install Django
 
 If your distribution already has pip installed, you might need to update it if it’s outdated. If it’s               outdated, you’ll know because installation won’t work.
     Once Django is installed check the version-
Python –m django –version
 

Installing the Pycharm IDE and Creating first Django project

Step 1: Go to the website and download pycharm community edition as it is free and open source.
  https://www.jetbrains.com/pycharm/download/#section=windows
Step 2: Install pycharm and create new project
Step 3: After creating project select your existing python interpreter and click on create.
Step 4: Open CMD as administrator and locate to the project you just created.
Type-
django-admin startproject myproject

Now you can see some files are generated.
 





Step 5: Locate to the manage.py in our cmd and type-
python manage.py runserver
 


Step 6: Copy the starting development server  and paste it in the browser.
Step 7: Congratulation. You just created your first Django app successfully.


 


documenting our Django project using the Sphinx tool

Installing Sphinx
First we should enter the virtual environment for our Django project.
Installing Sphinx is quite straightforward using pip3 (pip for Python 3):
pip3 install sphinx

Creating a documentation directory
Once we’ve installed Sphinx, we will need to create the document root folder. This folder will hold our documentation and other files we will need (images, about pages, and so on…).Create our document root folder in our project main folder and name it /docs.To start Sphinx, we run this command inside our /docs folder:
sphinx-quickstart
then we need to   connect our Django with it .

about sphinx 
a documentation system ,or tool through which  a plain text can  be translated from source file to various output format  basically created for  documentation of python language .there are many features of sphinix.. 
benefits of sphinx___
•	Effortless documentation of objects for any domain.
•	converts a set of plain text source files into various output formats, automatically producing cross-references, index, etc
•	a bunch of markdown documents, can be converted into a series of HTML files, a PDF file (via LaTeX), and much more.
A process  of documentation using sphinix___ https://www.youtube.com/watch?v=MeaDUypDAoI

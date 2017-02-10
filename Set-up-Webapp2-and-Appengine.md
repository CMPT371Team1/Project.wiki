# Tian Suggested Method
1. download google app engine: https://cloud.google.com/appengine/docs/python/download, choose the option `Or, you can download the original App Engine SDK for Python.` follow the instruction of installing it.
2. you can find the code at folder `371server-gae`. go to `main.py`. run it.

#In case that doesn't work for you guys ( Try this )
Couple of commands ( works both on Linux and OS X )

`curl https://sdk.cloud.google.com | bash`

`gcloud components install app-engine-python`

`gcloud components install app-engine-python-extras`

Make sure you are using python version 2.7 and also pip you using is for python 2.7 ( `python -v` and `pip -v` ) can be used.

`sudo pip install webapp2`

`sudo pip install webob`

`sudo pip2 install pyyaml`

Now I used pyCharm to setup it ( I tried using IntelliJ, But couldn't make it work, I will look more into it later)

Somehow google app engine wasn't on PATH for me, so either you can modify PYTHON_PATH variable or 
In pyCharm,
Preferences
   Search for interpreter
      Project structure
      Add content root
      locate where google_appengine was installed

Now to run the server, run the command
Open Terminal on in pyCharm
`dev_appserver.py app.yaml`
 







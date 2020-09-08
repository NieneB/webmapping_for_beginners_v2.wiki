### Running a local server

When developing a website, a web designer needs to be able to see his webpages the same way the end user would. Sometimes simply clicking on and viewing your HTML files in the web browser is enough, but if you want to test dynamic content, you will need to set up a local web server. Doing this is quite simple and can easily be accomplished on Windows, Mac, and Linux. There are many types of web servers available, but we will be using the Python's SimpleHTTPServer as it is very easy to set up.

Easy ways of doing this include running Python's SimpleHTTPServer in your map directory. 

:exclamation: 1. Install Python.


* Go to python.org
* Under the Download section, click the link for Python "3.xxx".
* When it has downloaded, run it.
* On the first installer page, make sure you check the "Add Python 3.xxx to PATH" checkbox.
* Click Install, then click Close when the installation has finished.


Next parts are divided in 2, for windows and MacOS/Linux.

----------------------------

## Windows.

:arrow_forward: On Windows open a Cmnd terminal. `Menu > cmnd.exe`

If you have never done this before it might look a bit scary.. But don't worry. There is nothing we will do that will ruin your computer! 

Let's start by checking if you installed python. 

:arrow_forward: 2. Check if python is installed. Open a command prompt(windows) and enter this command:

```
python -V
```

This just returns the python version number. That's it! Did it not show the python version? Try:

```
py -V
``` 

Nothing? Let me know. 

### Navigating the command prompt.

We will start with the 3 most important navigation tools for the Terminal. Just image the Terminal is like your File Browser, but then without the interface.

:information_source: `echo %cd%` echo's the Current Directory. It will answer with the location that we are currently in. Try it:

:arrow_forward: Type `echo %cd%` in the terminal and press enter! 

Probably you are in your home directory.
 
:information_source: `dir` will show all the files in your current DIRectory. 

:arrow_forward: Type `dir` in the terminal and press enter! Do you see all the files and folders of your current working directory?

:information_source: `cd [directory]` stands for Change Directory and will navigate you to the next directory you told it to. 

:arrow_forward: If you have a folder named `Documents`, (check with `dir`) then type `cd Documents\` in the terminal and press enter! 

If we would type 'cd' again, you can see that you changed from your home directory to you Documents directory. 
If you want to go back up the working tree we can use `cd ..` to move 1 folder up.

:arrow_forward: Type `cd ..` and press enter. Check with `cd` where you are now. 



:arrow_forward: 3. Navigate to your working directory. 


Using all this information we can browse to `YourDirectory` where the `index.html` and the GeoJSON file is.

:arrow_forward: Using `cd` go to `Yourdirectory`. 


:arrow_forward: 4. Start a HTTP server on port 8000 (which is the default port). 


run" 

```
C:\pathToIndexfile\python -m http.server
```

or 

```
C:\pathToIndexfile\python -m SimpleHTTPServer
```

or


```
C:\pathToIndexfile\python.exe -m SimpleHTTPServer
```


:arrow_forward: 5. Now you can go to `localhost:8000/index.html` in your browser. 

:arrow_right: Return to [[Leaflet step 4]].



-----------------------------
## Linux / MacOS 

:arrow_forward: On Linux open a Terminal. `Menu > Terminal`

If you have never done this before it might look a bit scary.. But don't worry. There is nothing we will do that will ruin your computer! 

Let's start by checking if you installed python. 

:arrow_forward: 2. Check if python is installed. Open a Terminal and enter this command:

```
python -V
```

This just returns the python version number. That's it! Did it not show the python version? Try:

```
py -V
``` 

Nothing? Let me know. 

### Navigating the command prompt.

We will start with the 3 most important navigation tools for the Terminal. Just image the Terminal is like your File Browser, but then without the interface.

:information_source: `pwd` means Print Working Directory. It will answer with the location that we are currently in. Try it:

:arrow_forward: Type `pwd` in the terminal and press enter! 

Probably you are in your home directory.

:information_source: `ls` will LiSt all the files in your current directory. (`dir` will do the same in Windows)

:information_source: `cd [directory]` stands for Change Directory and will navigate you to the next directory you told it to. 

:arrow_forward: If you have a folder named `Documents`, (check with `ls`) then type `cd Documents/` in the terminal and press enter! 

If we would type 'pwd' again, you can see that you changed from your home directory to you Documents directory. 

If you want to go back up the working tree we can use `cd ..` to move 1 folder up.

:arrow_forward: Type `cd ..` and press enter. Check with `pwd` where you are now. 


:arrow_forward: 3. Navigate to your working directory. 


Using all this information we can browse to `YourDirectory` where the `index.html` and the GeoJSON file is.

This is where we will run our local server! 

:arrow_forward: Start a HTTP server on port 8000 (which is the default port).

run:

```
python -m SimpleHTTPServer
```

:arrow_forward: 5. Now you can go to `localhost:8000/index.html` in your browser. 

:arrow_right: Return to [[Leaflet step 4]]



https://developer.mozilla.org/en-US/docs/Learn/Common_questions/set_up_a_local_testing_server
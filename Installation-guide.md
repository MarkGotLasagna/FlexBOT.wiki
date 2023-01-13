# Installing on Linux
Linux is _the easiest_ to install "FlexBOT 💽" into, as _most dependencies are already satisfied_.

This section will assume `apt` as the _package manager_, and `kali` as the _Linux distribution_.

1) **Check** for "Python3.10" with `python3`, if not installed, `sudo apt install python3`
2) **Check** for "Git" with `git`, if not installed, `sudo apt install git`
3) **Install** "[_Pipenv_](https://pipenv.pypa.io/en/latest/)" with `pip install --user pipenv`
4) **Clone** the repository with `git clone https://github.com/MarkGotLasagna/FlexBOT` and `cd` into it
5) `python3 -m pipenv install` to **install the virtual environment** and `python3 -m pipenv shell` to **run a subshell**
6) **Add** your `TOKEN` in the `.env` file
7) **Start** your BOT with `python3 main.py`

# Installing on MacOS

1) **Check** for "Python3.10". Most likely, "Python2.7" is already installed, but for "pip" and "pipenv" to work as a whole, you need the latest stable release (or 3.10 to the least). If not present, or some errors are encountered when following the steps below, install it from the [Official releases by python.org](https://www.python.org/downloads/macos/)
2) **Install** "pip" with the following `curl https://bootstrap.pypa.io/get-pip.py | python3`
3) **Install** "Pipenv" with `python3 -m pip install pipenv`
4) **Clone** the repo with `git clone https://github.com/MarkGotLasagna/FlexBOT` and `cd` into it
5) `python3 -m pipenv install` to **install the virtual environment** and `python3 -m pipenv shell` to **run a subshell**
6) **Add** your `TOKEN` in the `.env` file
7) **Start** your BOT with `python3 main.py`

# Installing on Windows
1) **Install** "Python3.10" from the Microsoft Store by clicking this [_link_](https://www.microsoft.com/store/productId/9PJPW5LDXLZ5).
> Installing Python from the store will ensure all environment variables to be installed and set accordingly; as much as I don't like the store, installing from there is painless.
2) **Install** "Git" by clicking this [_link_](https://git-scm.com/download/win) and following the menus presented by the installer.
3) **Open** your "Command prompt" by **pressing** "⊞ Win + X" and **selecting** "Windows Terminal" in the context menu that opens.
4) **Try out** both `python3` and `git` commands to check if everything has been installed correctly.
> to exit Python, write `exit()`
5) **Install** "[_Pipenv_](https://pipenv.pypa.io/en/latest/)" with `pip install --user pipenv`
6) **List** the files in your directory and make sure to navigate to the "Desktop" with `cd .\Desktop\`
7) **Clone** the repository with `git clone https://github.com/MarkGotLasagna/FlexBOT` and navigate into it using `cd .\FlexBOT\`

**If everything worked as intended, the output for `dir` should look somewhat like this**
```
    Directory: C:\Users\march\Desktop\FlexBOT

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        08/01/2023     15:05                .github
d-----        08/01/2023     15:05                .pics
d-----        08/01/2023     15:05                audio
-a----        08/01/2023     15:05          14707 main.py
-a----        08/01/2023     15:05            333 Pipfile
-a----        08/01/2023     15:05          57907 Pipfile.lock
```
**Now that everything is ready, we just need to set up a virtual environment**:
1) **Run** the command `python3 -m pipenv install` to install all dependencies from `Pipfile.lock`
2) **Run** the command `python3 -m pipenv shell` to activate the virtual environment
3) **Add** the `.env` file with your bot's `TOKEN`
4) **Run** `python3 .\main.py`
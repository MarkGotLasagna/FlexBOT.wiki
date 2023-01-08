# Welcome to the FlexBOT wiki!
Here I'll guide you through the steps to install a "FlexBOT 💽" instance for the most common platforms.

## Installing "FlexBOT 💽" on Windows
Here I'll guide you through the steps required to install a "FlexBOT 💽" instance on your Windows machine.

### Steps
1) **Install** Python3.10 from the Microsoft Store by clicking this [_link_](https://www.microsoft.com/store/productId/9PJPW5LDXLZ5).
> Installing Python3.10 from the store will ensure all environment variables to be installed and set accordingly; as much as I don't like the store, installing from there is painless.
2) **Install** Git by clicking this [_link_](https://git-scm.com/download/win) and following the menus presented by the installer.
3) **Open** your "Command prompt" by **pressing** "⊞ Win + X" and **selecting** "Windows Terminal" in the context menu that opens.
4) **Try out** both `python` and `git` commands to check if everything has been installed correctly.
> to exit Python, write `exit()`
5) **Install** [_Pipenv_](https://pipenv.pypa.io/en/latest/) with `pip install --user pipenv`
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
1) **run** the command `python -m pipenv install` to install all dependencies from `Pipfile.lock`
2) **run** the command `python -m pipenv shell` to activate the virtual environment
3) **add** the `.env` file with your bot's `TOKEN`
4) **run** `python .\main.py`
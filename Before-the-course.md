
To ensure that all runs smoothly on the day, please read and follow this advice on how to prepare for the course and install the necessary software.

## I - Create a GitHub Account

If you don't yet have one, create a free personal account on [GitHub](https://github.com/). This will allow you to create private or public repositories of your own code.

### Account settings
GitHub now requires all users who contribute code to use two-factor authentication (2FA), to improve security on your account. New users are likely to be prompted to set this up when creating your account. However, if you created an account prior to 2023, you may need to activate this option within your account settings.  

The easiest way to configure 2FA with GitHub is to use an authenticator app, as described [here](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication#configuring-two-factor-authentication-using-a-totp-mobile-app). 

## II - Installing git

Please make sure you install [git](https://git-scm.com/) **_before_** the course.

If you are using Linux or a Mac, git may already be preinstalled. If not, open a terminal and install it using an appropriate package manager (e.g. see [here](https://git-scm.com/install/mac)). For Mac users the simplest approach is probably to run `xcode-select --install`, although other options are available for more advanced users, and may allow installation of slightly more recent versions of git. 

If you are using Windows please read our advice [here](https://github.com/CefasRepRes/Git_Training/wiki/Before-the-course/#installing-on-windows-devices) before you install git. 

### Token Authentication

To manage your GitHub repositories from the command line, you will need to use token authentication. This essentially works as a password, but one which has more limited access to your account and which is unique to each device you use to access GitHub. For more details see [here](https://github.blog/2020-12-15-token-authentication-requirements-for-git-operations/).

If you install [git for windows](https://git-scm.com/download/win), you should be automatically prompted to create a token when you access a private repository for the first time, as long as git was installed after January 2023. 

Linux or Mac computers will need to manually create a token:

* Log into GitHub

* Click on the icon in the top right hand corner of the website to open the drop down menu.

* Click on Settings

* On the left hand side of the website click on 
  * Developer Settings > Personal Access Tokens > Tokens (classic)

* Select 'Generate new token (classic)' from the drop down menu.

* Add a note to say what computer will be using the access token (e.g. HPC, Workstation or Laptop)

* Set expiration to 'Never' (or a date)

* Tick the box which says 'repo' (and nothing else)

* Click on 'Generate Token'

* Copy the token which is displayed on the webpage.

* You will need the token at some point during the workshop, so please save it somewhere safe.

### Installing on Windows devices 
You shouldn't need administrator rights for installing on Windows.

In the Windows installation wizard accept all the default settings, except for:

* **Choosing the default text editor** 
  * If you are not familiar with any of the editors, _*choose notepad*_. 

<img src="https://github.com/CefasRepRes/Git_Training/blob/main/images/git_install_editor.png" height="400" />

* Override the default branch name for new repositories
  * We recommend you set your default branch name to: **main** 

<img src="https://github.com/CefasRepRes/Git_Training/blob/main/images/git_install_initial_branch.png" height="400" />

### Using git on UEA HPC

If you plan to use git on HALI, you should access their most recent installation using: 
```module add git```


## III - Test the installation

1. Start the command line. In Windows this is done by starting "git Bash" from the start menu. In macOS or linux, just start your terminal.

2. Issue the commands below (copy+paste) 
```
git --version
``` 
If git is working correctly, you should see something like this:
```
git version x.y.z
```
where x.y.z is the version you installed.

3. Check your editor of choice is correctly setup by running the following on the command line (copy+paste).

```
git config -- core.editor
```
The response should match the editor you chose on startup. 

If the response is not what you expected, you can choose a different editor as follows e.g., on windows: 
```
git config --global core.editor "notepad"
```
You can replace notepad with whatever editor you prefer, as suggested [here](https://help.github.com/en/articles/associating-text-editors-with-git).

NB. The editor chosen here is only for simple/short "commit" messages, so you do not need anything fancy - the simpler the better! *Your choice will not determine the editor you use for regular day-to-day coding work.*  

#### Aside: Default editor

If you do not set an editor, the default will be [**vi**](https://www.thegeekdiary.com/basic-vi-commands-cheat-sheet/). This is a great editor to work with, _*if you are familiar with it*_! If you are not familiar with this editor, it is not intuitive to work with. 

Make sure you choose an editor that is quick, simple and easy for you to work with! 

## VI - Bring code/projects you want to track

At the end of the day, you will have the chance to organise some of your existing code into a repository and to put it online into a GitHub repository. So, think ahead about what might be your first repository, or if you would like any advice on how to manage a particular project ...


## Optional: GUIs

This course will focus on using git from the command line. 

After the course, if you'd prefer to use a graphical interface, there are a number of options you could consider. More information is available in the links provided [here](https://github.com/CefasRepRes/Git_Training/wiki/Help#git-clients-with-graphical-user-interface-gui).

If you are an RStudio user it is possible to use many basic git operations from the IDE. See these instructions on [how to integrate git with RStudio](https://support.rstudio.com/hc/en-us/articles/200532077-Version-Control-with-Git-and-SVN).

If you are a python user, it is possible to use many basic git operations from the [pycharm IDE](https://www.jetbrains.com/help/pycharm/version-control-integration.html).

[GitHub Desktop](https://desktop.github.com/) also provides a graphical user interface specifically designed to interface with repositories hosted on GitHub.com (macOS and Windows versions only).  
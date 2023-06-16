
To ensure that all runs smoothly on the day, please read and follow this advice on how to prepare for the course and install the necessary software.

## I - Create a GitHub Account

If you don't yet have one, create a free personal account on [GitHub](https://github.com/). This will allow you to create private or public repositories of your own code.

#### Account settings
For Cefas users, please choose two-factor authentication (2FA) for your GitHub account. For UEA attendees, we *strongly* recommend choosing this option as well, to improve security on your account. 

The easiest way to configure 2FA with GitHub is to use an authenticator app, as described [here](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication#configuring-two-factor-authentication-using-a-totp-mobile-app). 

## II - Install git software

**Please make sure you install the [git software](https://git-scm.com/download/) before the course.** 

You shouldn't need administrator rights on Windows.

#### Token Authentication

To manage your GitHub repositories from the command line, you will need to use token authentication. This essentially works as a password, but one which has more limited access to your account and which is unique to each device you use to access GitHub. For more details see [here](https://github.blog/2020-12-15-token-authentication-requirements-for-git-operations/).

If you have installed ['git for windows'](https://gitforwindows.org/) you should be automatically prompted to create a token when you access a private repository for the first time (requires v2.29.0 or greater). 

We have written some instructions for installing the latest version of git on [Mac](https://github.com/CefasRepRes/Git_Training/wiki/Installing-git-on-Macs) and [Linux](https://github.com/CefasRepRes/Git_Training/wiki/Installing-git-on-Linux) devices, which includes setting up git with access to your GitHub account. 

If you decide to install git using a different method, or you already have an older version of git installed on your Windows, Linux or OS X device, you may have to manually create a token, which is described [here](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token). 

#### Installing on Windows devices 
In the Windows installation wizard accept all the default settings **except for the default text editor**. 

If you are not familiar with any of the editors, **choose notepad**. 

#### Installing on Linux or Mac devices

There are many, many ways of installing git on Linux and Mac devices. If you are already familiar with a given package manager, try installing the git and gh packages before the workshop. Otherwise, instructions are provided for installing git using mamba, a cross platform package manager which supports installing a large number of up to date, open source packages for scientific programming and analysis across a wide range of different software environments. 

Click here for instructions on how to install git on [Linux](https://github.com/CefasRepRes/Git_Training/wiki/Installing-git-on-Linux) or [Mac](https://github.com/CefasRepRes/Git_Training/wiki/Installing-git-on-Macs) devices.

## III - Test the installation

1. Start the command line. In Windows this is done by starting "git Bash" from the start menu. In macOS or linux, just start your terminal.

2. Issue the command 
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

If the response is not what you expected, you can choose a different editor as follows e.g.: 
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


## Optional: GitHub Desktop or RStudio

This course will focus on using git from the command line. 

After the course, if you'd prefer to use a graphical interface, there are a number of options you could consider. More information is available in the links provided [here](https://github.com/CefasRepRes/Git_Training/wiki/Help#git-clients-with-graphical-user-interface-gui).

[GitHub Desktop](https://desktop.github.com/) provides a graphical user interface specifically designed to interface with repositories hosted on GitHub.com (macOS and Windows versions only). 

If you are an RStudio user it is possible to use many basic git operations from the IDE. See these instructions on [how to integrate git with RStudio](https://support.rstudio.com/hc/en-us/articles/200532077-Version-Control-with-Git-and-SVN).

If you are a python user, it is possible to use many basic git operations from the [pycharm IDE](https://www.jetbrains.com/help/pycharm/version-control-integration.html). 
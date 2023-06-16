#### OS X Installation using mambaforge 

Please note, this should work on any Mac running OS 10.9 or later, with an intel or silicon processor. 

1. Open 'Terminal' (which is an app included with every copy of OS X).

2. Download mambaforge:

`curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-MacOSX-x86_64.sh`

3. Install mambaforge:

`sh Mambaforge-MacOSX-x86_64.sh`

4. Agree to continue with the installation, if you are warned about the computer not being 64-bit, agree to the license, and when the installer offers to intialize Mambaforge type 'yes'.

5. Close the terminal and then open it again (using the menu or '⌘' + 'N' shortcut).

6. Create an environment with the latest version of git and gh installed:

`mamba create --name=git git gh`

7. Activate the environment.

`mamba activate git`

8. Authenticate git using your GitHub credentials:

`gh auth login`

9. Keep pressing the return key.

10. Eventually a tab on your internet browser should open a page from GitHub's website.

11. Login, enter the one-time code output by gh, and then click the 'Authorize github' button to grant git access to your GitHub credentials.

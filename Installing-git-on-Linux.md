#### Linux Installation using mambaforge

This should work on any 64-bit Intel or AMD computer running any Linux distribution which includes glibc 2.12 or higher (around 2010)

1. Open a terminal.

2. Download mambaforge:

`curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh`

3. Install mambaforge:

`sh Mambaforge-Linux-x86_64.sh`

4. Agree to the license, agree to the default location for installing mamba, and when the installer offers to intialize Mambaforge type 'yes'.

5. Close the terminal and then open it again.

6. Create an environment with git and gh installed:

`mamba create --name=git git gh=2.24.1`

7. Activate the environment.

`mamba activate git`

8. Authenticate git using your GitHub credentials:

`gh auth login`

9. Keep pressing the return key.

10. Eventually a tab on your internet browser should open a page from GitHub's website.

11. Login, enter the one-time code output by gh, and then click the 'Authorize github' button to grant git access to your GitHub credentials.

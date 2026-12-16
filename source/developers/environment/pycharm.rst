:orphan:

.. _contrib_pycharm:

PyCharm
====================

PyCharm is a dedicated Python Integrated Development Environment (IDE), which includes code assistance, visual debugging and version control integration (jetbrains.com, December 2021).

Below you will find step-by-step guidance on how to install PyCharm and accessing the PsychoPy source code. Before you get started, you will first need to install PyCharm onto your computer. The version of PyCharm used in this tutorial is PyCharm Community as it is also free and open-sourced. You will also need a Github account. **Finally, we do not recommend running your studies via PyCharm but instead use it only for debugging and development purposes.**

|
Getting Started: Creating a new project
---------------------------------------

Once you have downloaded and installed PyCharm, when you open it for the first time, you will be shown a Welcome Screen and be prompted to create a new project, open or check out an existing project.

.. image:: ./pycharm_create_project.png
    :alt: PyCharm's Create Project dialog with three numbered arrows: 1 points to the base interpreter, set to Python 3.8, 2 to the project name at the end of the Location field, and 3 to the Create button.

After selecting new project:

1) Check that the base interpreter (i.e. which version of python you're using) is the one you want to use - currently should be set to python 3.8).
2) Click on create once you have named your project.

Connect PyCharm to Github
----------------------------

The PsychoPy source code is located at Github. To access it, you would need to connect PyCharm to Github.

.. image:: ./pycharm_vcs_1.png
    :alt: PyCharm with two numbered arrows: 1 points to the VCS menu, and 2 to its first item, "Enable Version Control Integration".

.. image:: ./pycharm_vcs_2.png
    :alt: PyCharm's Enable Version Control Integration dialog with two numbered arrows: 1 points to the version control drop-down, set to Git, and 2 to the OK button.

#. At the top ribbon, select VCS > Enable Version Control Integration.
#. From the dropdown button, select Git and click OK.
#. If a message pops up saying that Git is not installed, install Git now.

Share project to Github
------------------------

When you sync your PsychoPy experiment to Pavlovia, you are pushing or sharing it onto Gitlab. It is the same principle here when you have made some edits to the source code or documentation. When you are happy with your changes, you can share it to Github, similar to syncing your studies to Pavlovia. And when you open Github, you will see the project you just shared in your branch, like when you see your studies in Dashboard -> Experiments on Pavlovia.   

.. image:: ./pycharm_git.png
    :alt: PyCharm with three numbered arrows: 1 points to the Git menu, 2 to its GitHub item, and 3 to "Share Project on GitHub" in the submenu.

.. image:: ./pycharm_share_git.png
    :alt: PyCharm's Share Project On GitHub dialog with two numbered arrows: 1 points to "Log In via GitHub" in the "Add account" drop-down, and 2 to the Share button.

#. To share your project to Github, click Git > Github > Share Project on Github.
#. Click on the Add account dropdown to login to Github.
#. An additional window might appear to share/add the project on Github.

|
Clone from Github
------------------

To have local access to the PsychoPy source code on your computer, you need to clone it from Github. This is similar to how we would fork a demo from Pavlovia.

.. image:: ./pycharm_git_clone_1.png
    :alt: PyCharm with two numbered arrows: 1 points to the Git menu, and 2 to its Clone item.

.. image:: ./pycharm_git_clone_2.png
    :alt: PyCharm's Get from Version Control dialog with numbered arrows: 1 points to the GitHub account on the left, 2 to both the search box and the psychopy repository in the list, and 3 to the Clone button.

.. image:: ./pycharm_release_branch.png
    :alt: PyCharm with an arrow pointing to the current branch name, "release", at the bottom right of the window. A pop-up above it lists the local and remote Git branches.


#. Click Git > Clone.
#. Click on psychopy or enter the URL.
#. Click on release at the bottom right to see all the different versions of PsychoPy.

Running different versions of PsychoPy
--------------------------------------

To have a sneak peek at the newest version of PsychoPy or even access previous versions, you can do so by following the instructions below.


.. image:: ./pycharm_psychopy_app.png
    :alt: PyCharm with numbered arrows: 1 points to the path psychopy, app, psychopyApp.py at the top of the window, 2 to psychopyApp.py in the project panel, and 3 to "Run 'psychopyApp'" in the menu opened by right-clicking the script.

#. At the left side panel, click on psychopy > app > psychopyApp.py.
#. It will open as a python script. Right click anywhere at the script or click on the green play button at the top right panel to run the script.

Installing modules
----------------------------

For first time users, most modules to run PsychoPy not as a standalone version will have not been installed and therefore an error message would appear.

To install modules:

.. image:: ./pycharm_settings.png
    :alt: PyCharm with two numbered arrows: 1 points to the error "ModuleNotFoundError: No module named 'astunparse'" in the Run panel, and 2 to Settings in the File menu.

.. image:: ./pycharm_python_interpreters_1.png
    :alt: PyCharm's Settings dialog with two numbered arrows: 1 points to "Project: psychopy" in the left-hand list, and 2 to the "Python Interpreter" link.

.. image:: ./pycharm_python_interpreters_2.png
    :alt: PyCharm's Python Interpreters dialog with two numbered arrows: 1 points to the selected Python 3.8 interpreter, and 2 to the plus button at the top of the list.

.. image:: ./pycharm_psychopy_module.png
    :alt: PyCharm's Available Packages dialog with numbered arrows: 1 points to both the search term "psychopy" and the PsychoPy package in the results, and 2 to the Install Package button.


#. Install modules from File > Settings > Project: psychopy > Python Interpreter.
#. On a Mac, click on PyCharm > Preferences to open up your Settings.
#. After choosing the python interpreter you want, click on the + at the top panel.
#. At the search bar, search psychopy to install.
#. After installing, re-run the script to open PsychoPy.

Accessing specific component from developer version
----------------------------------------------------

We are always taking note of feedback from users and aim to develop and improve components to make better experiments. Therefore, if you would like to try out a specific new feature, you can do so by following the steps below.

.. image:: ./pycharm_remote_1.png
    :alt: PyCharm with two numbered arrows: 1 points to the Git menu, and 2 to its "Manage Remotes" item.

.. image:: ./pycharm_remote_2.png
    :alt: PyCharm's Git Remotes and Define Remote dialogs with numbered arrows: 1 points to the plus button, 2 to the Name and URL fields, 3 to OK in the Define Remote dialog, and 4 to OK in the Git Remotes dialog.

.. image:: ./pycharm_fetch.png
    :alt: PyCharm with two numbered arrows: 1 points to the Git menu, and 2 to its Fetch item.

.. image:: ./pycharm_new_component.png
    :alt: PyCharm's Git Branches pop-up, filtered by the word "release". The local release branch is selected, and an arrow points to Checkout in its submenu.

#. To access the developer version, select Git > Manage Remotes.
#. A window will appear showing the developers we can currently access. For first time users, there would only be origin, which is our own repository.
#. Click on the + and at the Define Remote window, add the name of the developer you want to add and their Github URL.
#. Click on Git > Fetch to sync the developer's repository.
#. To access a new component of PsychoPy, search from the release at the bottom of the right screen.
#. Click on the component name > Checkout.
#. Return to psychopyApp.py and run the script to use the component in PsychoPy.

.. redirect-from:: /tutorials/contributing/pycharm.rst
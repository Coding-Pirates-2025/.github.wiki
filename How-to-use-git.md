In this guide we will show you how to use git.

## Install git
In order to use git you need to install it. You can download it from [git-scm.com](https://git-scm.com/).

## Clone a repository
To work on a repository you need to clone it. Cloning a repository means that you download the repository to your computer.
Before you clone a repository it is a good idea to create a folder where you keep all of your repositories. After creating this folder, navigate to the folder through your terminal. If you don't know how to use the terminal you can follow this [guide](https://github.com/Coding-Pirates-2025/.github/wiki/Basic-terminal-commands).

You can clone a repository by running the following command in your terminal:
```bash
git clone <repository-url>
```
Replace `<repository-url>` with the url of the repository you want to clone. You can find the url of the repository on the repository page on GitHub. Click on the green "Code" button and select "HTTPS" to get the url. 

You might also need to set up your git username and email before you can push changes to the repository. You can do this by running the following commands:
```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@email.dk"
```

## Check status
After you have cloned the repository you can check the status of the repository by running the following command in your terminal:
```bash
git status
```
This command shows you the current status of the repository. It shows you which files have been changed and which files are staged for the next commit. In order to stage and commit changes you need to add the changes to the staging area. This is shown in the next section.


## Make changes
After you have cloned the repository you can start making changes to the code. You can do this by opening the files in your favorite code editor and making changes directly in the files.

### Add changes
After you have made changes to the code you need to add the changes to the staging area. You can do this by running the following command in your terminal:
```bash
git add .
```
This command adds all changes to the staging area. If you only want to add specific files you can replace `.` with the file name.

### Commit changes
After you have added the changes to the staging area you need to commit the changes. You can do this by running the following command in your terminal:
```bash
git commit -m "Your commit message"
```
When you commit changes you publish all the changes you have staged into one update on the timeline on your local copy of the repository.

### Push changes
After you have committed the changes you need to push the changes to the repository. You can do this by running the following command in your terminal:
```bash
git push
```

Only after you have pushed the changes to the remote repository the changes will be visible to others.

## Pull changes
If someone else has made changes to the repository you need to pull the changes to get the latest version of the code. You can do this by running the following command in your terminal:
```bash
git pull
```
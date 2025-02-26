# How to use git
Git is a version control system that allows you to keep track of changes in your code. In this guide we will show you how to use git.

## Install git
In order to use git you need to install it. You can download it from [git-scm.com](https://git-scm.com/).

## Clone a repository
To work on a repository you need to clone it. Clonening a repository means that you download the repository to your computer.
You can do this by running the following command in your terminal:
```bash
git clone <repository-url>
```
Replace `<repository-url>` with the url of the repository you want to clone. You can find the url of the repository on the repository page on GitHub. Click on the blue "Code" button and select "HTTPS" to get the url.

You might also need to set up your git username and email before you can clone a repository. You can do this by running the following commands:
```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@email.dk"
```

## Make changes
After you have cloned the repository you can start making changes to the code. You can do this by opening the files in your favorite code editor and making changes to the code.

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

### Push changes
After you have committed the changes you need to push the changes to the repository. You can do this by running the following command in your terminal:
```bash
git push
```

Only after you have pushed the changes to the repository will the changes be visible to others.

## Pull changes
If someone else has made changes to the repository you need to pull the changes to get the latest version of the code. You can do this by running the following command in your terminal:
```bash
git pull
```
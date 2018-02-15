### Github Repository for maintaining the AOSP/Vendor Code Changes

#### 1. Install & Confiure GIT
```
Ignore these steps if they were already done while setting up Android Source Code
$ sudo apt-get update
$ sudo apt-get install git
$ git config --global user.name "Eximius_Name"
$ git config --global user.email "Eximius_Mail"
$ vim ~/.gitconfig --> Check if the user.name and user.email are set correctly

```
#### 2. Cloning/Syncing the Repository from Github to a local server/pc
```
$ git init
$ git clone https://github.com/Sathish-Chandrasekaran-Pinayour/Eximius_Android_Training_Batch1.git
Will sync the latest code from the master branch

```
#### 3. Committing changes from a local branch to remote branch
```
$ cd Eximius_Android_Training_Batch1 --> cd to the working directory
$ git pull --> Align the local workspace with Github master
$ git checkout -b <branch_name> --> Create a local branch and checkout to the same. Give a proper branch name.
After making the necessary changes,
$ git add <file_name> --> Use git add . to add all the changes
$ git commit --> Brief description of the issue, root-cause and fix.
$ git push -u origin <branch_name> --> Will ask Github credentials and push the changes to remote branch. Don't push directly to master branch!

```

#### 4. Creating a Pull Request in GitHub
```
1. Go to the Github console and create a pull request from the branch you created.
2. Add your team members as reviewers.
3. Once it is reviewed, the changes can be merged from the branch to master. DO NOT DELETE the branch once the changes are merged to master. The GitHub Repository Owner (Sathish) will monitor the branches and take a call.

```

#### 5. Questions
```
https://github.com/Sathish-Chandrasekaran-Pinayour/Eximius_Android_Training_Batch1/wiki/Questions

```
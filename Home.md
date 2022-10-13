Welcome to the Gr-affable wiki!
# How to Contribute?

Gr-affable | Hello FOSS 2022 | Web and Coding Club

Clone → Commit → Push → Repeat!

## Forking a Repository

- Forking creates a copy of the original repository so that you can make changes to it, without affecting the original Project. After you have done a significant amount of work or you have fixed an issue, you can send a **Pull Request** to the owner of repository to accept your changes.
- For Forking a Repository, simple click on the fork button as shown below

![fork.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/80c58d1f-70f0-4471-ac43-5df20487e8a1/fork.png)

## Clone the Repository

- You have successfully forked the Repository, and now it would be present under **Your repositories** on the your GitHub profile. But for working on the project, you need to clone it to your device. Cloning will create a copy of a Git Remote repository to your local machine.
- For Cloning follow these steps :
    1. Navigate to the forked repository on your GitHub profile and click on **Code** button
    
    ![clone.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/acb466ad-05a7-43ae-bc18-fc2af8606f06/clone.png)
    
    1. Copy the URL given there. 
    2. Create a New Folder on your device and open terminal in that folder. If you are on Windows, open powershell terminal *OR* right click in the folder and select `Git bash here`
    3. Type `git clone` and paste the URL that you copied
    
    ```jsx
    git clone <url of repository to be cloned>
    ```
    
    1. Hit Enter and clone will be created

## Commit and Push your changes

- Now, you have a local copy of the project on your device. Go ahead, open any IDE of your choice and start coding & working on the project
- After you have made some changes in your local repository and want to push them to the  remote repository at GitHub, use following commands to commit and push your local changes -
    1. Stage your changes into staging area, using `git add` command. This means that now files are being tracked by version control. Do this before committing any file
    
    ```jsx
    git add <filename of files to be staged>
    ```
    
    1. Commit your changes using `git commit` command. This will commit that changes that you have done and git will take snapshots of these changes. Whenever you commit, you have to provide a very short description of your commit. It may be what you have changed, what is the purpose of this commit, etc; `-m` tag is used for it
    
    ```jsx
    git commit -m "<Short Description of commit>"
    ```
    
    1. Changes have been tracked by version control now but exist on your local device only. To push local committed changes to the forked repository hosted on GitHub, use `git push` command. Now, all your changes will be visible on the forked repository on your GitHub account
    
    ```jsx
    git push
    ```
    
- **Syncing Fork** - `git pull` is used to make changes in your fork sync with the local copy on your device. For example, if you make some changes to your fork (adding new files, modifying files) directly on [github.com](http://github.com/), then you can get those changes to apply to the local repo on your device using it.

```jsx
git pull <link of the repository that you cloned>
```

## Creating a Pull Request

- Once you have made significant changes or solved any issues and want to contribute to the Original repository that you forked initially, you have to create a **Pull Request** to the owner of that repository
- Since you are allowed to make changes to your forked repository and do not have access to original repo, your changes will not be affect original one. So, you have ask the owner of that repository by initiating pull request
- This is the final and very important step. If you feel that you have made contributions that benefit the community and the project, definitely consider contributing to the original project
- For creating a Pull request -
    1. Go to your forked repository and click on **Contribute**
    
    ![pull.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/746be959-1f5d-44fd-b84c-39c5c93b3321/pull.png)
    
    1. Click on **Open a pull request**
    2. Give a suitable title and description about your pull request to let the owner know about your contribution. Finally click on **Create pull request**

### If you face any other difficulty or problem, do reach out to any of us on Hello FOSS MS Teams!
There are many ways to contribute to the project: logging [bugs](https://github.com/flow-thru/flowthru/issues/new?assignees=&labels=&template=bug_report.md&title=), submitting [pull requests](https://github.com/flow-thru/flowthru/pulls), reporting [issues](https://github.com/flow-thru/flowthru/issues), and creating [suggestions](https://github.com/flow-thru/flowthru/issues/new?assignees=&labels=&template=feature_request.md&title=).

Before you contribute code, please read through [GitHub's Guide on Open Source contributions](https://opensource.guide/how-to-contribute/), flowthru's [CONTRIBUTING.md](https://github.com/flow-thru/flowthru/blob/master/CONTRIBUTING.md), and the Project Management section of the wiki. 

Once you have read through the links mentioned above, check out the [list of issues](https://github.com/flow-thru/flowthru/issues) and fork the repository to address an issue (see below for instructions on getting the project running). 

# Contributing Code
If you want to understand how flowthru works or want to debug an issue, you'll want to get the source, run it, and make modifications. 

## Dependencies 
- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/download)
- [Node.js](https://nodejs.org/en/)
- [Go](https://golang.org/)
- [pgAdmin](https://www.pgadmin.org/)

## Setting Up Your Git Repository
First, [fork](https://help.github.com/en/articles/fork-a-repo) the flowthru repository. You can fork using [this link](https://github.com/flow-thru/flowthru/fork). 

Clone your forked repository by running the command:  
`git clone https://github.com/<USER_NAME>/flowthru.git`   
where <USER_NAME> is replaced with your GitHub username

Configure your git repository to have access to the official repository by running:  
`git remote add upstream https://github.com/flow-thru/flowthru.git`  
In this command we created an alias, named 'upstream', to the official repository. 

If you ever need to sync your forked repository with the official repository, run the commands:
  1. `git fetch upstream` (checks to see if anything from the official repository has changed)
  2. `git merge upstream/master` (merges those changes, if any)

You are now set to make changes to the codebase. If you plan on contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue. 

## Submitting Your Changes
Once you have applied changes locally, you'll have to push your changes to your fork and submit a pull request for a code review. Mention the issue number and link it when creating a pull request.

#### 1. To push your changes to your fork, first you'll have to ensure you have you changes committed locally.  

You can do this by first staging the file(s) you made changes using the command `git add <FILE_NAME>`.  

Next you'll want to commit your staged changes. Do this by running the command `git commit -m "replace this with a brief description of the changes that were made"`.  

Finally, you can push (sync) your local changes with your remote fork by running `git push origin master`.

#### 2. Once you have your local changes synced up with your remote fork, now you have to submit a pull request.  

You can submit a pull request by navigating to your forked repository on your browser and clicking the `Pull request` button  
  
<img src="https://i.imgur.com/y5sS2YN.png" alt="alt text" width="400">   
  
You then are greeted with a page that allows you to create the pull request. Ensure that the base repository is `flow-thru/flowthru` and its base is `master`. Additionally ensure that the head repository is your fork and the compare is the branch you made changes on.   
  
<img src="https://i.imgur.com/YZRG5FI.png" alt="alt text" width="600">  
  
Once you are done, click `Create pull request` and fill the description box with any necessary information.


#### 3. Now that you're pull request is open, we'll review it, apply any changes if needed, and merge it to master  
You can track progress of you pull request any time by visiting [flowthru's pull request section](https://github.com/flow-thru/flowthru/pulls)

If you are having difficulties, please read through [GitHub's workflow tutorial](https://help.github.com/en/articles/git-workflows) to gain a better understanding.

## Running the Application
Open the cloned repository in VS Code by clicking **File** > **Open...**  

### Back End
Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run `cd server` to change to the server directory.

Start the server application with the command `go run main.go`

The server application will be running on http://localhost:3000

### Front End
Create a new terminal by clicking **Terminal** > **New Terminal**

In the Terminal, run `cd client` to change to the client directory.

Run the command `npm install` to install all of the Node dependencies.  

Start the client application with the command `npm start`.  

The client application will be running on http://localhost:5000

### Database
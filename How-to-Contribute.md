There are many ways to contribute to the project: logging [bugs](https://github.com/flow-thru/flowthru/issues/new?assignees=&labels=&template=bug_report.md&title=), submitting [pull requests](https://github.com/flow-thru/flowthru/pulls), reporting [issues](https://github.com/flow-thru/flowthru/issues), and creating [suggestions](https://github.com/flow-thru/flowthru/issues/new?assignees=&labels=&template=feature_request.md&title=).

Before you contribute code, please read through [GitHub's Guide on Open Source contributions](https://opensource.guide/how-to-contribute/), flowthru's [CONTRIBUTING.md](https://github.com/flow-thru/flowthru/blob/master/CONTRIBUTING.md), and the Project Management section of the wiki. Once you have done so, check out the [list of issues](https://github.com/flow-thru/flowthru/issues) and fork the repository.

After forking the repository, clone your fork and build the current milestone's branch (see below for instruction on getting the project running). If you plan on contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue. 

Once you have committed and pushed your changes to your fork, submit a pull request for a code review. Mention the issue number and link it when creating a pull request.

## Running the Application

If you want to understand how flowthru works or want to debug an issue, you'll want to get the source, run it, and make modifications locally. 

### Dependencies 
- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/download)
- [Docker](https://www.docker.com/)
- [Node.js](https://nodejs.org/en/)
- [Go](https://golang.org/)

### Front End
Clone the repository by running the command `git clone https://github.com/flow-thru/flowthru.git`  

Open the cloned repository in VS Code by clicking **File** > **Open...**  

Create a new terminal by clicking **Terminal** > **New Terminal**  

In the Terminal, run the command `npm install` to install all of the Node dependencies.  

...

### Back End
go mod init server  
go run main.go  
go test ./...
...
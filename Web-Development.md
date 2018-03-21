# setting up the environment

In order to be up and running to do web development for Softozor, you have to download the following tools:
1. visual studio code (VSCode) [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
2. NodeJS [https://nodejs.org/](https://nodejs.org/)
3. Git [https://git-scm.com/download/win](https://git-scm.com/download/win) you can tweak the installation so get the Git Bash which is really awesome to work in VSCode.

You may have to reboot the computer for npm to work properly in vscode.
install both of these, make sure to select the "add to PATH" option for Node, this will allow you to use the npm command conveniently. 

## installing Typescript
Open a command line terminal and type `npm -g install typescript`

## installing server-lite
Open a command line terminal and type `npm install lite-server`

# making a new project
create a folder that will contain your files, e.g. c:/webstuff/typescript

Open up VSCode and open this folder.

## making npm control this project
use the following command: `npm init`
press enter for every question unless you know what you're doing.

This creates a package.json file. Edit it and change the "scripts" part like so:
`
"scripts": {
  "test": "echo \"Error: no test specified\" && exit 1",
  "start": "lite-server"
}
`

now when you type `npm start` lite-server will be started.

# git commands
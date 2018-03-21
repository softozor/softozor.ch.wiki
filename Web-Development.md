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

Open up VSCode and open this folder in it.

## making npm control this project
use the following command (from the VSCode terminal): `npm init`
press enter for every question unless you know what you're doing.

This creates a package.json file. Edit it and add the "start" section to "scripts" part, it should look like so:
`
"scripts": {
  "test": "echo \"Error: no test specified\" && exit 1",
  "start": "lite-server"
}
`

now when you type (from the VSCode terminal) `npm start` lite-server will be started.

## making typescript also control this project

run (from the VSCode terminal) `tsc --init`
this creates a tsconfig.json file.

now when you type `tsc` it will compile all ts files in the project.

# git commands
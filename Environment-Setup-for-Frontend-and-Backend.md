# Editor

I would highly recommend Visual Studio Code, but you can use anything as long as you get it working with the code base.

[Visual Studio Code](https://code.visualstudio.com/)

# NPM and NVM

Javascript was originally created to be run only on the browser. However in 2008, Node.js was created, which allows Javascript to be run anywhere. Node.js is the basis for pretty much every Javascript project in modern development.

NPM is a package manager for Node.js, which allows us to download Javascript packages from the NPM repository. These packages include the React Native package and Typescript package, which are fundamental to our project.

The easiest way to get Node and NPM on your computer is through NVM (Node Version Manager).

For Windows: [Link](https://github.com/coreybutler/nvm-windows)

For Mac or Linux: [Link](https://github.com/nvm-sh/nvm)

Through the installer/github documentation, you should be able to get a working instance of node and npm on your computer.

## Installing Node and NPM on Your Machine

1. Open up the command line on your computer (or Windows powershell or Git Bash, whatever you like).

2. Run the command `nvm version` and make sure you get the version number back and not an error.

3. RUn the command `nvm install 18.3.0` to install the version of node and npm for this project.

4. Run the command `nvm use 18.3.0` to activate the npm/node installation on your machine.


# Git 

Git is version management and allows you to pull projects from Github and save changes back to Github so that the project stays up to date.

Git Download: [Link](https://git-scm.com/downloads)

# Get the Project on Your Computer

1. Open command line (or Powershell, Git Bash, etc.) and go to the directory where you want to store the project on your computer. 

2. Run the command `git clone https://github.com/cs-utulsa/Courtside-App.git` which will download the project onto your computer.

3. Run the command `cd Courtside-App`, which will move you into the project directory.

## Frontend Setup
4. Run the command `cd frontend` to navigate to the frontend directory.

5. Run the command `npm install` to install all of the necessary packages for use in the project.

6. From here you should be able to start coding! In the Courtside-App directory run the command `code .` to open up the Visual Studio Code editor (other editors have their won commands) so you can edit the code. 

## Backend Setup

4. Ask Riley?? I don't know Python??
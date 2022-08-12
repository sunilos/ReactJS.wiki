# React JS Installation and configuration 

## Install Node 

You can download and install node JS from https://nodejs.org/. After installation, you can verify Node JS installation by opening command prompt and run the command:

1. C:\test>  node –v 

You can update a package using the following command:
1. npm update <package name>

You can uninstall a package using the following command:
1. npm uninstall <package name>

### Node Package Manager (NPM) 

It is a command line tool to install, update or uninstallNode.js packages in your application. It is an online repository for open-source Node.js packages. Node community around the world creates useful modules and publishes them as packages in this repository.
NPM is part of Node.js installation. After you install Node.js, verify NPM installation by writing the following command in the terminal or command prompt.

1. C:\> npm -v 

## Install react js modules 
1.	npm install -g create-react-app
1.	npm install -g react-router-dom


## IDE Editor: Vidual Studio Code

You can develop React JS applications using simple text editors or you may use Visual Studio Code editor to develop React JS applications. It is easy to use.  It can be installed and used on Windows, macOS, and Linux.

You can download it from https://code.visualstudio.com/.

## Create a Project 

Create a project using following command 

1. npx create-react-app myapp

> Start the project 

1. cd myapp
1. npm start

> Create build of the project
1. npm run build

## CDN Library

### React 17

`<script src="https://unpkg.com/react@17/umd/react.development.js" crossorigin></script>`

`<script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js" crossorigin></script>`

`<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>`

### React 18

`<script src="https://unpkg.com/react@18umd/react.development.js" crossorigin></script>`

`<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>`

`<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>`



# React JS Installation and configuration 

## Install Node 

You can download and install node JS from https://nodejs.org/. After installation, you can verify Node JS installation by opening command prompt and run the command:
```sh
C:\test>  node –v 
```
You can update a package using the following command:
```sh
npm update <package name>
```
You can uninstall a package using the following command:
```sh
npm uninstall <package name>
```
### Node Package Manager (NPM) 

It is a command line tool to install, update or uninstallNode.js packages in your application. It is an online repository for open-source Node.js packages. Node community around the world creates useful modules and publishes them as packages in this repository.
NPM is part of Node.js installation. After you install Node.js, verify NPM installation by writing the following command in the terminal or command prompt.

```sh
C:\> npm -v 
```

## Install react js modules 

```sh
npm install -g create-react-app
npm install -g react-router-dom
```

## IDE Editor: Vidual Studio Code

You can develop React JS applications using simple text editors or you may use Visual Studio Code editor to develop React JS applications. It is easy to use.  It can be installed and used on Windows, macOS, and Linux.

You can download it from https://code.visualstudio.com/.

## Create a Project 

### Method 1: Create a project using the following command 

```sh
npx create-react-app myapp
```

#### Start the project 

```sh
cd myapp
npm start
```
#### Create build of the project

```sh
npm run build
```

### Method 2: Using Vite (Faster and Lightweight) 

Vite is faster than CRA and is recommended for modern React projects.

#### 👉 Run this command:
```sh
npm create vite@latest my-app --template react
```

#### 👉 Move into the project folder:
```sh
cd my-app
```

#### 👉 Install dependencies:
```sh
npm install
```

#### 👉 Start the server:
```sh
npm run dev
```

Your React project will run at [http://localhost:5173](http://localhost:5173) 🚀

## CDN Library

### React 17

`<script src="https://unpkg.com/react@17/umd/react.development.js" crossorigin></script>`

`<script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js" crossorigin></script>`

`<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>`

### React 18

`<script src="https://unpkg.com/react@18umd/react.development.js" crossorigin></script>`

`<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>`

`<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>`



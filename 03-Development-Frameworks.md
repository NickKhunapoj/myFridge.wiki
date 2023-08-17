# Development Framework

**We use our own tech stack, DAMN.**
* D -> Django as a back-end web framework
* A -> Angular as a front-end framework
* M -> MongoDB as No SQL Database
* N -> Node.js as an open-source cross-platform server

For the front end, we use **Angular CLI**. For the back end, we use **Django**.
## How to install and run Angular CLI
> Node.js and npm (Node Package Manager) should be installed on your system. If you didn't do it yet, you can download and install it from the [Node.js official website](https://nodejs.org/).

**Prerequisites:**
- Node.js and npm (Node Package Manager) should be installed on your system. You can download them from the official Node.js website: https://nodejs.org/

1. Open your system's terminal (Command Prompt on Windows or Terminal on macOS/Linux) and run the following command to install Angular CLI globally on your system:

   ```bash
   npm install -g @angular/cli
   ```

   The `-g` flag indicates that Angular CLI should be installed globally so that you can access it from anywhere in the terminal.

2. After the installation is complete, you can verify that Angular CLI is installed correctly by running:

   ```bash
   ng version
   ```

   This command should display the installed Angular CLI version along with other relevant details.

3. Now that Angular CLI is installed, you can use it to create a new Angular project. Navigate to the directory where you want to create your project using the terminal and run:

   ```bash
   ng new your-project-name
   ```

   Replace `your-project-name` with the desired name for your project. This command will prompt you to choose options like whether to include Angular routing and which stylesheet format to use (CSS, SCSS, etc.). Once you've made your selections, Angular CLI will scaffold the project for you.

4. Change your terminal's current directory to the newly created project folder:

   ```bash
   cd your-project-name
   ```

5. You can use Angular CLI to serve your application locally for development. Run the following command:

   ```bash
   ng serve
   ```

   This command will compile your Angular app and start a development server. By default, you can access your app in a web browser at `http://localhost:4200/`.

6. With your application up and running, you can start coding! Open your preferred code editor and navigate to the `src/app` directory to begin building your Angular components, services, and other parts of your application.

## How to install and run the Django program
> Django can be run on VS Code program (Visual Studio Code) so we have to download VS code first. If you didn't do it yet you can click here [Visual Studio Code](https://github.com/NickKhunapoj/myFridge/wiki/04-Software-Tools-and-Library/#visual-studio-code)

1. After we finish the VS Code path we continue to install the Django program and its package on the command prompt on your window by searching the search bar on the bottom left of your screen by opening a command prompt and then typing the command as in the pictures below.

   ```bash
   pip install django
   ```
2. Press Enter, and then the program will show the downloading progress.
<img align="left" src="https://github.com/NickKhunapoj/myFridge/assets/141995852/6e68eea1-bfa1-4a5e-bf01-cac6034860d6">

3. After the download is finished, we can check for the version of a program that we downloaded by using `pip list`.
<img src="https://github.com/NickKhunapoj/myFridge/assets/141995852/ae9c6514-7d92-4bc2-8bd6-36473d30545f">

Congratulations! Now you can continue to make progress on your work by using Django!
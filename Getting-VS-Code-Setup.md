# Downloads
Download and install the following software:
* [Arduino IDE](https://www.arduino.cc/en/main/software) (Make sure it installs under C:\Program Files (x86)\Arduino)
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Docker](https://hub.docker.com/editions/community/docker-ce-desktop-windows/) (Note: see [here](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v) if you need to enabe Hyper-V and [here](https://docs.docker.com/docker-for-windows/install-windows-home/) if you need to install on Windows 10 Home)

# Setup
1. Checkout the 'Code' or 'Report' branch (right click on branch name under LOCAL on the left panel in GitKraken and select Checkout)

![Annotation 2020-07-18 090937](https://user-images.githubusercontent.com/14899798/87856838-9f562180-c8d6-11ea-89a1-9bef2c372ed2.png)

2. Open the project folder in VS Code (Ctrl+O then select the ECE299DesingProject folder)
3. A pop up should appear at the bottom right of the screen that says 'This Workspace has extension recommendations', click 'Install All'

![image](https://user-images.githubusercontent.com/14899798/87856911-36bb7480-c8d7-11ea-91f6-f146fc00a0bf.png)

If the pop up does not appear the same list can be found by pressing 'Ctrl+Shift+x' and typing '@recommended' in the extensions search bar, then install all under 'Workplace Recommendations'.

![image](https://user-images.githubusercontent.com/14899798/87857010-0cb68200-c8d8-11ea-9320-41510e109e29.png)

4. **vs code should now be configured**



# Writing Arduino Code
* The Arduino Code can be complied by pressing the verify button at the top right or by pressing 'Ctrl+Alt+R'

![image](https://user-images.githubusercontent.com/14899798/87857090-d4fc0a00-c8d8-11ea-8b43-f63504e04248.png)
* 'Ctrl + Click'ing on any symbol (variable, function, macro) will take you to it's definition in the code
* All functions can be collapsed by pressing 'Ctrl+K+0'
* Typing a comment that starts //TODO: will add a todo entry on the file explorer

![image](https://user-images.githubusercontent.com/14899798/87857207-c8c47c80-c8d9-11ea-833e-74015cd9eeff.png)

* Functions and other objects can be quickly documented by typing '/** + Enter', this will create a comment template that can be filled in to give a brief description of the function and all of it's parameters and return value
* GitHub pull requests can be reviewed by clicking on the GitHub tab on the left bar, signing in, going to pull requests->All or Assigned to me. The changed files can be seen by expanding the pull request and opened as a diff in vscode by clicking. Right clicking on a file will allow you to view the original or modified file in VS Code. Comments can be added by clicking on the white vertical bar beside the line numbers.

# Latex in VS Code
* First ensure docker is running (it's used to manage the Latex compiler so it does not need to be installed locally)
* Opening a *.tex document should cause a TEX panel to appear on the left bar, opening the panel will give some options
* Build the project by clicking on 'COMMANDS->Build LaTeX project->Recipe: latexmk" or by pressing 'F1' and typing latex build, selecting build with recipe and then latexmk. The project will also rebuild when saving the *.tex file.

![image](https://user-images.githubusercontent.com/14899798/87857390-1ee5ef80-c8db-11ea-88da-1967bf8e76c2.png)
* The PDF can be viewed by clicking on the view latex pdf button in the top right corner

![image](https://user-images.githubusercontent.com/14899798/87857424-55bc0580-c8db-11ea-84a3-1aa7aa0efd9c.png)
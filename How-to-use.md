# How It works
It's really simple to use CadeMeuMouse. All You have to do is to make circular movements. Note that the speed needed to get It working, is relative to the "interval between scans" (100 by default) and "sensitivity mode" (normal by default) you choose in the settings, so keep trying in different speeds and circle sizes. The cursor _will_ get zoomed in eventually!
If You're clicking any of the main mouse buttons (Left, middle or right), the cursor won't get resized.

# Installation
_**Warning**_: First of all, download the program from the <a href="https://github.com/Gustavo-Kuze/CadeMeuMouse/releases">releases</a> tab.

1. After downloading and extracting the zip file, double click It to open the installer
2. In the next screen, You'll have the option to choose the installation directory, as You can see below:

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/3.PNG" width="900"/>;

3. Click in "install", and wait until the process is finished
4. Double click [CadeMeuMouse](https://github.com/Gustavo-Kuze/CadeMeuMouse) and open It up.

_**Obs**_: If any errors ocurr, please restart the program as _administrator_

***


# Settings window
### How to access

1. When You open the program, It'll be automatically enabled (green icon),

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/6.PNG" width="430"/>

if You wish to disabled It, so You can have access to the context menu, double click the icon on the system tray. The icon will turn red, as you can see in the image 

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/7.PNG" width="430"/>

2. Now You have access to the program's context menu and can bring up the settings window

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/8.png" width="900"/>


3. Your settings window will look similar to the one shown below, and will be translated to Portuguese in case your system is set up to work with "pt-BR" localization

<img src="https://github.com/Gustavo-Kuze/CadeMeuMouse/blob/master/git_resources/imgs/9.PNG" width="900"/>

## How CadeMeuMouse's settings work
The first time you open CadeMeuMouse, It will create a Json file at `[instalação]\resources\settings\cademeumouse.json` directory, with the default configuration set, and load this data to the memory, for a quicker access at the runtime. This loading process will _always_ happen, even after You have changed the settings.

- **Sensitivity mode**: The difference between the sensitivity modes, is the number of times You have to shake the mouse until It gets amplified. This number varies according to the speed you are doing the circular moviments.
- **Interval between scans**: CadeMeuMouse's motion detection, waits a predefinied milliseconds (100 by default), so It can compare the mouse points variation. This settings is the definition of that time.
- **Initial animation size** e **final animation size**: It's the pointer image size before and after the animation. The maximum size is 600, due to the way CadeMeuMouse works with the window.
- **Start CadeMeuMouse at Windows startup**: When enabled(checked), the program gets open at boot time.
- **Cursor image**: Here You can choose a custom image to appear when the mouse is shaken! 
_**Obs**_: Note that, the bigger color density of the image, the longer It will take to the animation be completed. So It's advised that You choose a simple PNG with low coloring variation, so You can have a better experience.
    
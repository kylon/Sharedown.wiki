Download latest YT-dlp from [here](https://github.com/yt-dlp/yt-dlp/releases)

### Linux / MacOS
Follow [YT-dlp README](https://github.com/yt-dlp/yt-dlp/blob/master/README.md) instructions

### Windows
two options available to install it:

#### using winget
run the following commands in an elevated (admin) powershell terminal

```
winget install YT-dlp
winget install -e --id Python.Python.3.10 --scope machine
```

_thanks sabo-fx for the tip_

#### from release package

Go to **Settings** -> **System** -> **About**

Open **Advanced System Settings**

![](openEnvVars.jpg)


Open **Environment Variables...**

![](sysprops.jpg)

Edit **Path** variable in **User variables**

![](envvars.jpg)

Add a new path and select the folder where the **YT-dlp.exe** resides

![](editenvvars.jpg)


Sign out from Windows and sign in again, or reboot your pc, to apply the changes
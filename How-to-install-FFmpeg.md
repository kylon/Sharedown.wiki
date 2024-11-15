### Linux

Install FFmepg with your package manager

eg.

```
apt-get install ffmpeg
```

### MacOS

You can easily install FFmpeg with **[Homebrew](https://brew.sh/index_it)**

```
brew install ffmpeg
```

### Windows

two options available to install it:

#### using winget

run the following command in an elevated (admin) powershell terminal

```
winget install --id=Gyan.FFmpeg -e
```

_thanks to sabo-fx for the tip_

#### from release package

Download FFmpeg release build from [here](https://www.gyan.dev/ffmpeg/builds/) (full or essentials)

Unpack FFmpeg somewhere (for example: _C:\ffmpeg_)

Go to **Settings -> System -> About**

Open **Advanced System Settings**

![](openEnvVars.jpg)

Edit **Path** variable in **User variables**

![](envvars.jpg)

Add a new path and select the FFmpeg **bin** folder, for example

![](ffmpegenv.png)


Sign out from Windows and sign in again, or reboot your pc, to apply the changes
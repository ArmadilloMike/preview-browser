# Preview Browser

This is an app to quickly preview links before fully opening them.

## How it works

In the background a link handler is always running checking when you click on a link. 
Once you click on a link it checks which app it came from. 
If it came from an app you set to route to it opens a preview window which is a full browser.

### Link Handler Features

By right-clicking the system tray icon and clicking 'Configuration' it opens a settings menu.
In the settings menu you can set your default browser and apps to route from.

### Preview Browser Features

It has buttons to go back, go forward, reload, open in browser, and copy url. 
Pressing the escape key quickly exits the preview window.

## Install

In the Github release there are 3 files. The zip files hold each of the individual files. The exe file is the windows installer. 
Running the installer copies the files and sets the registry to allow it to be used as the default browser.

## Developing

First you need to setup the venv with uv
```shell
uv sync
```

The file named `browser.py` holds the code for just the preview browser.
The `link_handler.py` and `link_handler_ui.py` hold the code for the link handler with the _ui file holding the config window.

The .spec files (`link-handler.spec` & `preview-browser.spec`) are for pyinstaller, instructions on how to run are below

The .iss file (`preview-browser.iss`) is the Inno Setup Script that is used to make the installer using Inno Setup

### Packaging

You can generate the exe's for each of the files with these commands
```shell
pyinstaller preview-browser.spec
pyinstaller link-handler.spec
```

You can generate the installer inside of Inno Setup. You must need the exe's made to generate the installer.

## License
Preview Browser - Quickly preview links before opening
Copyright (C) 2026  ArmadilloMike

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/).
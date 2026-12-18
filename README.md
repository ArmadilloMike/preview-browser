got icons from: [https://fonts.google.com/icons?icon.size=24&icon.color=%23e3e3e3](https://fonts.google.com/icons?icon.size=24&icon.color=%23e3e3e3)
set svg icon fill to #1a1a1a

generate exes with pyinstall link-handler.spec/prevew-browser.spec

generate the installation script inside the inno setup desktop app

## License
Preview Browser - Quickly Preview Links before opening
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

## Developing

First you need to setup the venv with uv
```shell
uv sync
```

Then you can generate the exe's for each of the files with these commands
```shell
pyinstaller preview-browser.spec
pyinstaller link-handler.spec
```

You can generate the installer inside of Inno Setup. You must need the exe's made to generate the installer.
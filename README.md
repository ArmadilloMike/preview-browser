got icons from: [https://fonts.google.com/icons?icon.size=24&icon.color=%23e3e3e3](https://fonts.google.com/icons?icon.size=24&icon.color=%23e3e3e3)
set svg icon fill to #1a1a1a

generate exes with pyinstall link-handler.spec/prevew-browser.spec

generate the installation script inside the inno setup desktop app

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
This page shows how to install the client in order to be able to play Source of Tales.

## Binary Packages

No binary packages are available at this time.

## Compiling with the Qt SDK

* Install the [Qt SDK](http://qt-project.org/downloads) for your operating system. The "Qt Online Installer" is recommended because it makes updating easier. Install at least the 'Essential modules' of the most recent Qt version for your target platform. The installer always includes the Qt Creator IDE that we will use to compile & run the client.

* Clone the [tales-client](https://github.com/tales/tales-client) using [GitHub for Mac](http://mac.github.com/), [GitHub for Windows](http://windows.github.com/) or from the command line: `git clone https://github.com/tales/tales-client.git`

* Launch Qt Creator and open `manamobile.pro`. It should automatically suggest to configure the project with the installed Qt version and a location for building the project. When everything looks good, accept these settings.

* Press the Run button in the bottom-right to compile & launch the game!

## Compiling from the command line

Perform the following commands:

```bash
sudo apt-get install --yes build-essential qt5-default qtdeclarative5-dev qtdeclarative5-qtquick2-plugin qtdeclarative5-window-plugin libqt5qml-quickcontrols

Note, On recent versions of debian wheezy: sudo apt-get install --yes build-essential qt5-default qtdeclarative5-dev qml-module-qtquick-controls qml-module-qtquick2 qml-module-qtquick-window2

mkdir -p ~/sourceoftales
cd ~/sourceoftales
git clone https://github.com/tales/tales-client.git
cd tales-client
qmake && make
cd example
../bin/tales --server 127.0.0.1
```
It is currently important that the client is run from the "example" folder.

# Problems?

When you have problems following these instructions, [[contact]] us!

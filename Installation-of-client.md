This page shows how to install the client in order to be able to play
Source of Tales.

# Binary Packages
We offer binary packages for some systems. Is your system missing?
[[Contact]] us if you can help us providing packages for more systems.

## Windows
Download the client from here **(Recent version follows soon)**: [http://manasource.org/files/windows/mana-0.6-lpc2012-win32.exe](http://manasource.org/files/windows/mana-0.6-lpc2012-win32.exe)

## Fedora
Follow these instructions **(Recent version follows soon)**: [http://software.opensuse.org/download/package?project=home:Ablu&package=mana-lpc2012](http://software.opensuse.org/download/package?project=home:Ablu&package=mana-lpc2012)

## Arch Linux
You can find the package in the AUR: [https://aur.archlinux.org/packages.php?ID=61388](https://aur.archlinux.org/packages.php?ID=61388)

# Compiling from source

Make sure you have all the [client depencencies](http://doc.manasource.org/dependencies) installed. Then:

```bash
    # Clone the repository
    git clone git://github.com/mana/mana.git
    cd mana
    # Switch to the lpc tag
    git checkout lpc2012
    # configure make and install. When error occurs it stops
    cmake . && make && sudo make install

    # Done :)
```

# Problems?
When you have problems with installing [[Contact]] us!

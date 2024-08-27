# Installation

To get started using OpenFitnessPal, first you'll need to install it.

Most of the time, you'll want to go to the [releases](https://github.com/OpenFitnessPal/OpenFitnessPal/releases) page and select the latest release. Each release contains several builds:

- Linux (Binary) -- for packages i.e. AUR
- Linux (AppImage) -- contains all necessary libraries and files.
- Windows (portable) -- Good for running off a flash drive or just testing.
- Windows (setup) -- Good for when you are sure you want to keep using OpenFitnessPal.
- macOS -- A self-contained `.app` for MacOS users. To my knowledge, this only works on Intel Macs. Note that it's unsigned, so you'll need to go to Settings -> Privacy & Security -> scroll down and allow OpenFitnessPal to open.

For portable/AppImage/macOS releases, simply move the executable and related folders to your Applications directory. For setup releases, run the self-contained installer and follow its instructions.

## Building
If you wish to build OpenFitnessPal yourself, you will need a suitable Qt 6 installation and CMake (ensure you have Qt Quick and Qt Shader Tools). When these are properly installed, simply run:

```
git clone https://github.com/OpenFitnessPal/OpenFitnessPal.git
cd OpenFitnessPal
cmake -S . -B build -j$(nproc)
```

Once this is done, if you're on Linux you can run the install step:

```
sudo cmake --install build --prefix /usr/local
```

Or set it to e.g. ${PKGDIR} for AUR packages.

For users wishing to develop and for all Windows and MacOS users, you are recommended to use Qt Creator from Qt's online installer to build this app.

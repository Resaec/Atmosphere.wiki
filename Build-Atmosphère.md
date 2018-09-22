# Building Atmosphère
Building Atmosphère is similar to building other Fusée Gelée payloads. 

## Linux
### preparation
* Install DevkitA64 for Switch homebrew and custom sysmodules. This can be done via Docker, or the standard installation method.
* Run `dkp-pacman -S devkitARM` to install DevkitARM if it is not already. If you did this, run `echo export DEVKITARM=/opt/devkitpro/devkitARM/ >> ~/.bashrc`.
* Clone the Atmosphère repo.
### building it
* In the Atmosphere directory, run `make`.
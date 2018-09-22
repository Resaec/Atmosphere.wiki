# Thermosphère
Thermosphère is code that runs at an elevated execution level (EL2). It runs above the Horizon (Switch OS) kernel (EL1) and thus can observe and manipulate its actions.

Its most important task is to enable [[EmuNAND]] support, i.e. backing up and using virtualized/redirected NAND images, but that is currently not available.
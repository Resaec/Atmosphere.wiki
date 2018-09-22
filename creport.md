# creport
Creport is a module that replaces Nintendo's report manager.

It's purpose is to catch error reports that would usualy get saved into NAND and send to Nintendo at the next occasion.
To do this, it completely replaces the original error reporter and manages incoming reports. It will then write them to the SD card for debugging.

With this module, any error occuring while using CFW will be kept from Nintendo. This includes system errors, crashing games and homebrew.
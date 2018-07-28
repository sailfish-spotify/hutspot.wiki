The list of devices to play a track on is given by Spotify (web-api /me/player/devices). Spotify needs to know the device exists.

The official apps and applications discover new devices using zeroconf. I had added functionality to hutspot that discovered all devices on your network. It uses avahi and some http stuff. But when found there is no way to tell Spotify the device exists. Some encrypted info (blob) needs to be send to the Spotify servers but I could not find how to produce that info.

Librespot can store and reuse the credentials (see the [wiki](https://github.com/sailfish-spotify/hutspot/wiki/Librespot)) but this is not ideal.

If you know of a way to register a device at the Spotify servers so it appears on the devices list please do tell me.
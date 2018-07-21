The package of hutspot can be installed or downloaded from my [OBS repository]( https://api.merproject.org/package/binaries/home:wdehoog:hutspot/hutspot?repository=sailfish_latest_armv7hl). 

### Install from rpm file
Download the latest rpm and install it for example with:

```
curl http://repo.merproject.org/obs/home:/wdehoog:/hutspot/sailfish_latest_armv7hl/armv7hl/hutspot-0.1+master.20180721212814.979dd1a-1.24.1.armv7hl.rpm -o hutspot-0.1+master.20180721212814.979dd1a-1.24.1.armv7hl.rpm

devel-su pkcon install-local hutspot-0.1+master.20180721212814.979dd1a-1.24.1.armv7hl.rpm
```

### Install from repository
To add this repository:

```
devel-su ssu ar wdehoog-hutspot http://repo.merproject.org/obs/home:/wdehoog:/hutspot/sailfish_latest_armv7hl/
```

Then install with

```
devel-su pkcon refresh wdehoog-hutspot
devel-su pkcon install hutspot
```

### Uninstall

```
devel-su pkcon remove htspot
```

Remove the repository
```
devel-su ssu dr wdehoog-hutspot
devel-su ssu rr wdehoog-hutspot
```

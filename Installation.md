The package of hutspot can be installed or downloaded from my [OBS repository]( https://api.merproject.org/package/binaries/home:wdehoog:hutspot/hutspot?repository=sailfish_latest_armv7hl). 

### Install from rpm file
Download the latest rpm and install it for example with:

```
curl -o librespot-master_20180518-1.16.1.armv7hl.rpm http://repo.merproject.org/obs/home:/wdehoog:/librespot/sailfishos_armv7hl/armv7hl/librespot-master_20180518-1.16.1.armv7hl.rpm

devel-su pkcon install-local librespot-master_20180518-1.16.1.armv7hl.rpm
```

### Install from repository
To add this repository:

```
devel-su ssu ar wdehoog-librespot http://repo.merproject.org/obs/home:/wdehoog:/hutspot/sailfish_latest_armv7hl/
```

Then install with

```
devel-su pkcon ref wdehoog-librespot
devel-su pkcon install librespot
```

### Uninstall

```
devel-su pkcon remove librespot
```

Remove the repository
```
devel-su ssu dr wdehoog-librespot
devel-su ssu rr wdehoog-librespot
```

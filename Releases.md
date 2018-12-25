Wine-3.x / Wine-2.x
--------------------

Prebuild packages are available for download here:

## Fedora 
* [openSUSE download server : Fedora_25](https://download.opensuse.org/repositories/home:/siro:/fedora/Fedora_25/)
* [openSUSE download server : Fedora_26](https://download.opensuse.org/repositories/home:/siro:/fedora/Fedora_26/)
* [openSUSE download server : Fedora_27](https://download.opensuse.org/repositories/home:/siro:/fedora/Fedora_27/)
* [openSUSE download server : Fedora_28](https://download.opensuse.org/repositories/home:/siro:/fedora/Fedora_28/)
* [openSUSE download server : Fedora_29](https://download.opensuse.org/repositories/home:/siro:/fedora/Fedora_29/)
* [openSUSE download server : Fedora_Rawhide](https://download.opensuse.org/repositories/home:/siro:/fedora/Fedora_Rawhide/)

## OpenSUSE 

* [openSUSE download server : openSUSE_Leap_42.2](https://download.opensuse.org/repositories/home:/siro:/suse/openSUSE_Leap_42.2/)
* [openSUSE download server : openSUSE_Leap_42.3](https://download.opensuse.org/repositories/home:/siro:/suse/openSUSE_Leap_42.3/)

# Usage

Instead of downloading packages, you can add the repo and receive automatic updates using you package manager.

*Example for Fedora 27*

    dnf config-manager --add-repo https://download.opensuse.org/repositories/home:/siro:/fedora/Fedora_27/home:siro:fedora.repo
    dnf update
    dnf install wine-nine

# How to use

1. Install the package.
2. Run `wine ninewinecfg` and enable d3d9-nine (it creates a symlink from d3d9.dll to d3d9-nine.dll.so)
3. Run any D3D9 enabled application

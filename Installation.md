# Installation

Anbox is generally able to run on any Linux distribution but we offer support only for those which are able to run applications coming from [snap packages](https://snapcraft.io). Snaps give us the ability to control exactly how a application is delivered and installed on a user device.

In general installing Anbox is done with the following command

```
$ snap install --edge --devmode anbox
```

**NOTE:** We need to use the *edge* channel for now as Anbox is alpha software and not beta or stable release is yet available. Also we need to run without any security / confinement as we're not yet ready for that.

If your Linux kernel doesn't have the *binder* and *ashmem* kernel modules builtin, you also have to install additional packages for your distribution. At the moment we only support Ubuntu based distributions. If you run one of these based on an official Ubuntu release (14.04, 16.04, 16.10, 17.04) you can install the `anbox-modules-dkms` package from our PPA:

```
$ sudo apt install -y software-properties-common linux-header-generic
$ sudo add-apt-repository -y 'ppa:morphis/anbox-support'
$ sudo apt update
$ sudo apt install -y anbox-modules-dkms
```

Once the package is installed your computer is ready and you can launch the *Anbox Application Launcher* or any other Android application from the application menu of your desktop environment.

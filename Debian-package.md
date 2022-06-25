# Requirements

In order to build the Freenet's debian package you'll need a number of tools installed depending on how you wanna build the package.

## Clone freenet/fred repository

Before anything you'll need to clone the `freenet/fred` repository. In this repository it's located the required configuration to build the debian package. We'll explore this configuration later in this guide.

## Building locally

If you want to build the package on your machine you'll need the following:
- OS: Debian/Ubuntu
- Packages:
 - build-essential
 - debhelper
 - devscripts
 - equivs
 - debhelper (>= 9)
 - javahelper
 - quilt
 - adduser (>= 3.11)
 - git-core
 - default-jdk
 - wget
 - service-wrapper
 - git-buildpackage

You can install the main dependencies with the following code:

```
$ apt update
$ apt install build-essential debhelper devscripts equivs -y
```
Note: You may need to run with `sudo`.

Additional dependencies are declared via `debian/control` file (I'll explain this file later in this document). In order to install these dependencies you can use this command:

```
$ install_tool="apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends --yes"
$ mk-build-deps --install -r --tool="${install_tool}" debian/control
```

Note: Be sure to run this command in the project's root directory.

## Building with Docker

You can use a docker image with all the dependencies already in place for working with the package build. This way you don't risk breaking your system or having unnecessary packages installed.


To work inside the docker image do the following:
```
$ docker run -it -v "$PWD:/pkg" desyncr/fred-pkg-builder
$ cd /pkg
```

The commands would run locally and inside docker should be the same.

At this point you'll be setup to start hacking on the debian package.

# Setup & directory structure

Having installed the required dependencies 

- Building locally
- Building on Docker
- Building using act (for GH actions)
- Testing package installation
- Setup local repository
- Testing on VM
- Common errors
- Package cloud
- Updating package
- File structure & important files
- Installation directory setup
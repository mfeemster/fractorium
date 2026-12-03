Fractorium
==========

A free Qt-based GPU-accelerated editor for creating images and animations using the fractal flames algorithm.

# Installing

## Windows

- Download: [Fractorium_26.26.10.1.msi](https://drive.google.com/file/d/1n7Y-6KhFkwdz-KiffjtSVkg-swiEovbA/view?usp=drive_link)

## Mac

- Download: [Fractorium_26.26.10.1.dmg](https://drive.google.com/file/d/1byG5_XSTiNSIk3Q_kcP4o6N9eo8HrU7S/view?usp=drive_link)

## Linux

- Fractorium is supported on Ubuntu and Red Hat linux distributions, however the AppImage may work on Arch.

### Run AppImage directly

- Download: [Fractorium-26.26.10.1.x86_64.AppImage](https://drive.google.com/file/d/1gdvb5rAeNmc-2ZlirrneCmiUhX1N9tgH/view?usp=drive_link)

- Allow running the file as an executable and double click to run.

- Run on the command line to see any error output.

### Install AppImage from .deb

- Install ubuntu 20 or greater.

- Download: [Fractorium-26.26.10.1.x86_64.deb](https://drive.google.com/file/d/1dOjSj9rWQ9DwIjpMY5EHZ9JyYXsuYhEK/view?usp=drive_link)

```
cd ~/Downloads
sudo dpkg -i Fractorium-26.26.10.1.x86_64.deb
```

### Install AppImage from .rpm

- Download: [Fractorium-26.26.10.1.x86_64.rpm](https://drive.google.com/file/d/1kRl4iqZ--agbHhyys2zXmi1ON5mHys3F/view?usp=drive_link)

### Final configuration

- If you don't have OpenCL installed on your system, you need to run this to enable OpenCL support:

- `sudo apt install mesa-opencl-icd`

- If your system is using rusticl then you need to add this environment variable in `~/.profile` to allow double precision support:

  - `export RUSTICL_FEATURES=fp64`

  - Without it, double precision mode will fail to compile in OpenCL and revert to the CPU renderer. Additionally, some variations such as Elliptic will fail even in single precision mode because they internally use double.

# Building from git

All builds are 64-bit.

## Windows

- [Build Guide for Visual Studio 2026 or Qt Creator](./Docs/BuildGuideQtCreator.md)

## Linux

- [Build Guide for Linux](./Docs/BuildGuideLinux.md)

## Mac OS/X Sierra, El Capitan, Yosemite and Mavericks

- [Build Guide for Mac OS/X](./Docs/BuildGuideMacOSX.md)

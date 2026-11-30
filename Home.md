# O2 wiki

[![github release](https://img.shields.io/github/v/release/maurizuki/O2?logo=github)](https://github.com/maurizuki/O2/releases/latest)
[![sourceforge.net release](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fo2project.sourceforge.net%2Fupd8r.xml&query=concat(%2F%2FUpdate%2FAppVersion%2FMajorVersion%2C%22.%22%2C%2F%2FUpdate%2FAppVersion%2FMinorVersion%2C%22.%22%2C%2F%2FUpdate%2FAppVersion%2FRelease%2C%22.%22%2C%2F%2FUpdate%2FAppVersion%2FBuild)&prefix=v&logo=sourceforge&label=release)](https://o2project.sourceforge.net/upd8r.xml)
[![release date](https://img.shields.io/github/release-date/maurizuki/O2)](https://github.com/maurizuki/O2/releases/latest)
[![issues](https://img.shields.io/github/issues/maurizuki/O2)](https://github.com/maurizuki/O2/issues)
[![pull requests open](https://img.shields.io/github/issues-pr/maurizuki/o2)](https://github.com/maurizuki/O2/pulls)

## Build and release

### Prerequisites

To obtain the source code, build the application, and package it for release, the following tools are required:

- Git
- Delphi IDE
	- [JEDI Visual Component Library](https://github.com/project-jedi/jvcl)
	- [Spring4D](https://bitbucket.org/sglienke/spring4d)
- [UPX](https://upx.github.io)
- [Inno Setup](https://jrsoftware.org/isinfo.php)

### Clone with Git

To clone the Git repository containing the source code, use the following command:

```
git clone https://github.com/maurizuki/O2.git O2
```

From now on, all paths indicated are relative to the root of the repository.

### Compile the resource files

Binary resource files `src\O2\Dictionaries.res` and `src\O2\Icons.res` are required to build the application. 

```
cd src
.\makeres.bat
```

> [!NOTE]
> Binary resource files must be recompiled whenever the `.lst` files located in `src\Zxcvbn\dict` or the file `src\O2\O2File.ico` are modified.

### Build for release

Compile the application executables by following these steps:

1. Open the Delphi IDE
1. Open `src\O2Project.groupproj`
1. Select the *Release* settings profile
1. Build all projects

### Test, compress, pack

Execute the following script to run the unit tests, compress the executable files, create the installation package:

```
.\release.ps1
```

## External resources

- Project JEDI: [website](https://www.delphi-jedi.org/), [repos](https://github.com/project-jedi)
- Spring4D: [repo](https://bitbucket.org/sglienke/spring4d), [docs](https://www.devjetsoftware.com/docs/spring4d)
- DUnitX: [repo](https://github.com/VSoftTechnologies/DUnitX)
- Inno Setup: [website](https://jrsoftware.org/isinfo.php), [repo](https://github.com/jrsoftware/issrc)
- UPX: [website](https://upx.github.io/), [repo](https://github.com/upx/upx)
- Winget: [repo](https://github.com/microsoft/winget-pkgs)
- Markdown: [website](https://commonmark.org/)
- Zxcvbn: [repo](https://github.com/dropbox/zxcvbn)

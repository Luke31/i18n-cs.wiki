*Example Project: CppGettext*

[How to use GNU gettext with MS Visual C++?](http://stackoverflow.com/a/1893994/2003325)

[GNU gettext Windows Howto](http://www.gnu.org/software/gettext/FAQ.html#windows_howto)

## Introduction

Instead of using resoures, we may use the GNU gettext library for Visual C++ internationalization. Here are all the required elements for GNU gettext on Windows described: [GNU gettext on Windows - How do I compile, link and run a program that uses the gettext() function?](https://www.gnu.org/software/gettext/FAQ.html#windows_howto)

## Required libraries and tools

Following steps must be taken to use GNU gettext with Visual C++:

1. To run an application with GNU gettext you need following libraries: _intl.dll_ (_iconv.dll? Not in runtime!_)

	Available in _gettext-runtime_ (For example project the version gettext-runtime_0.18.1.1-2_win32.zip from the [Gnome FTP](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/) is used)
	
2. To develop an application with GNU gettext you need following files: _libintl.h_ and _intl.lib_

	Available in _gettext-runtime-dev_ (For example project the version gettext-runtime-dev_0.18.1.1-2_win32.zip from the [Gnome FTP](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/) is used)
	
3. To comfortably generate your UTF8 .po files from your C++ source code files you may use [Poedit](https://poedit.net/). This will also generate the required .mo files when saving a translation.

	* Alternatively, you may stick to the classic command-line approach. For this you need: _xgettext.exe_ and _msgfmt.exe_
	
		Available in _gettext-tools-dev_ (For example project the version gettext-tools-dev_0.18.1.1-2_win32.zip from the [Gnome FTP](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/) is used)
		
		**OR:** install Poedit and you'll find those tools under: _Poedit/GettextTools/bin_
		
## Project in Visual Studio, Visual Cpp



1. 
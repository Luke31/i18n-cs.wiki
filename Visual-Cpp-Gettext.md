*Example Project: CppGettext*

[How to use GNU gettext with MS Visual C++?](http://stackoverflow.com/a/1893994/2003325)

## Introduction

Instead of using resoures, we may use the GNU gettext library for Visual C++ internationalization. Here are all the required elements for GNU gettext on Windows described: [GNU gettext on Windows - How do I compile, link and run a program that uses the gettext() function?](https://www.gnu.org/software/gettext/FAQ.html#windows_howto)

**Hint:** The GNU gettext runtime is [LGPL](https://tldrlegal.com/license/gnu-lesser-general-public-license-v2.1-(lgpl-2.1)) (Source: [GNU Appendix C Licenses](https://www.gnu.org/software/gettext/manual/html_node/Licenses.html))
Any modification to the gettext runtime (not your code) must be open sourced.

## Required libraries and tools

Following steps must be taken to use GNU gettext with Visual C++:

1. To run an application with GNU gettext you need following libraries: _intl.dll_ (_iconv.dll? Not in runtime!_)

	Available in _gettext-runtime_ (For example project the version gettext-runtime_0.18.1.1-2_win32.zip from the [Gnome FTP](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/) is used)
	
2. To develop an application with GNU gettext you need following files: _libintl.h_ and _intl.lib_

	Available in _gettext-runtime-dev_ (For example project the version gettext-runtime-dev_0.18.1.1-2_win32.zip from the [Gnome FTP](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/) is used)
	
3. To comfortably generate your UTF8 .po files from your C++ source code files you may use [Poedit](https://poedit.net/). This will also generate the required .mo files when saving a translation. Poedit is open source under the [MIT license](https://tldrlegal.com/search?q=MIT+License+%28Expat%29)

	* Alternatively, you may stick to the classic command-line approach. For this you need: _xgettext.exe_ and _msgfmt.exe_
	
		Available in _gettext-tools-dev_ (For example project the version gettext-tools-dev_0.18.1.1-2_win32.zip from the [Gnome FTP](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/) is used)
		
		**OR:** install Poedit and you'll find those tools under: _Poedit/GettextTools/bin_
		
## Project in Visual Studio, Visual Cpp

There's an archive with many gettext examples (besides this one of course) from GNU gettext available here: [gettext-examples-dev_0.18.1.1-2_win32.zip](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/gettext-examples-dev_0.18.1.1-2_win32.zip) from the [Gnome FTP](http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/). Mainly the _hello-c++_ project is of most interest.

Following steps must be taken to create a Visual C++ project using GNU gettext:

1. Add files:
	
	* _libint.h_ to _$(ProjectDir)/include/libint.h_
	* _intl.lib_ to _$(ProjectDir)/lib/intl.lib_
	* _intl.dll_ to _$(ProjectDir)/External/intl.dll_
	
2. Project settings -> Configuration Properties (Debug AND/OR Release):

	* C/C++ -> General -> Output Directory -> Set to $(ProjectDir)$(Configuration) (Not needed, but convenient for this tutorial)
	* C/C++ -> General -> Additional Include Directories -> Add _include_-folder (**-I** Compiler Parameter)
	* C/C++ -> Code Generation -> Runtime Library -> Set to /MD or /MDd for debug (However /MT and /MTd also seem to work and are used in example-project for easier distribution of .exe)
	* Linker -> General -> Additional Library Directories -> Add _lib_-folder
	* Linker -> Input -> Additional Dependencies -> Add _intl.lib_-files (**-L** Linker Parameter)
	* Build-Events -> Post-Build Event -> Set Command Line 
		
			xcopy /y /e /d "$(ProjectDir)External" "$(OutDir)"
	
3. To your .cpp-file you wish to translate set:

	(See _CppGettext.cpp_)
	
		#include <iostream>
		#include <io.h> //for setting outputmode UNICODE
		#include <fcntl.h> //contains _O_U16TEXT

		// Get gettext(), textdomain(), bindtextdomain() declaration.
		#include "libintl.h"
		// Define shortcut for gettext().
		#define _(string) gettext (string)
		#include <locale>
		#include <codecvt>
		#include <string>
		
		//Convert string in current system MultiByte code-page to widechar
		const std::wstring stow(const std::string& str)
		{
			if (str.empty()) return L"";
			int size_needed = MultiByteToWideChar(CP_ACP, 0, &str[0], (int)str.size(), NULL, 0); //CP_UTF8
			std::wstring wstrTo(size_needed, 0);
			MultiByteToWideChar(CP_ACP, 0, &str[0], (int)str.size(), &wstrTo[0], size_needed); //CP_UTF8, CP_ACP
			return wstrTo;
		}
		
		int wmain(int argc, wchar_t* argv[])
		{
			//Set output Unicode without BOM
			_setmode(_fileno(stdout), _O_U16TEXT); //_O_WTEXT (with BOM)
			//stdout may now be written to file (First character must be ASCII if output is written to file)
			std::wcout << L"Enabling Unicode support" << std::endl;

			//Set locale
			setlocale(LC_ALL, ""); //Set locale to environment
			
			...
			
			//Gettext
			textdomain("cppgettext");
			bindtextdomain("cppgettext", "locale");

			std::wcout << stow(_("Hello world")) << std::endl;
		}
		
4. Open Poedit and save a new .po file under: $(ProjectDir)/External/locale/ja/LC_MESSAGES/cppgettext.po

5. In Poedit with cppgettext.po opened: 

	* Catalogue -> Properties -> Sources keywords -> Add new keyword underscore _
	* Catalogue -> Properties -> Sources paths -> Paths -> Add files... -> CppGettext.cpp (Your cpp-file)
	* Catalogue -> Update from sources
	* Translate your strings
	* Save
	
6. Debug your application for test
		
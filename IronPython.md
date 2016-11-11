(IronPython 2.7)

*Example project: IronPythonPackageLib and IronPythonCsharp*

##Intro

This tutorial is based on [IronPython Python 2.7 - Internationalizing your programs and modules](https://ironpython-test.readthedocs.io/en/latest/library/gettext.html#internationalizing-your-programs-and-modules)

Tutorial for translation using Poedit (Warning Python 3!): [Translate Your Python 3 Program with the gettext Module](http://inventwithpython.com/blog/2014/12/20/translate-your-python-3-program-with-the-gettext-module/)
[Unicode mess](http://www.wefearchange.org/2012/06/the-right-way-to-internationalize-your.html)

[A complete guide to i18n in Python](http://www.mattlayman.com/2015/i18n.html) with [Github example: handroll](https://github.com/handroll/handroll)

##Python-part
First we start with the Python-Part. In the example project _IronPythonPackageLib_ there are two packages for demonstration: **sample** and **package**.

**Given state:** The _core_-module in the **sample**-package calls a function in the _side_-module of the **package**-package. All the strings are given in the source-code.

**Desired state:** Translations per package

Following steps have been taken in the example-project to achieve this translation:

1. Mark all strings which you'd like to translate with 

		_('...Text...')
		
	For formatted strings:
	
	**Hint:** For translated strings: use keys or at least indexes for translaters to change position of replaced strings!
	
		numb1 = 1
		numb2 = 2
		#Former format string: print('This is a formatted string: %2d %d' % (numb1, numb2))
		print(_('This is a formatted string: {n1:2d} {n2:d}').format(n1=numb1, n2=numb2))
		print(_('This is a formatted string: {0:2d} {1:d}').format(numb1, numb2))
		print(_('This is a formatted string: %(n1)2d %(n2)d') % {'n1':numb1, 'n2':numb2})
	
2. Run _pygettext.py_ (Similar to GNU xgettext) from _C:\Python27\Tools\i18n_ on your IronPython-packages containing your .py-files
	
	**Hint:** IronPython does not contain a Tools\i18n folder! Use the one from a regular Python 2.7 instance instead (in the example _IronPythonPackageLib_ already contains a copy of _pygettext.py_ for convenience)

		pygettext.py -d sample sample/*.py
		pygettext.py -d package package/*.py
		
	This will get you a _sample.pot_ and _package.pot_ template file containing all the marked strings per package.
	
3. Move the generated _sample.pot_ template file to IronPythonPackageLib/locale/sample.pot

4. Copy it and save it to _IronPythonPackageLib/locale/ja/LC_MESSAGES/sample.po_ (Yes _.po_, not _.pot_ - make sure the file is saved in Unicode). Now you may open it and translate the strings: msgid is the original string, msgstr is the translation. Don't forget to set "Language: ja\n"

	**Hint:** You may use the Tool [Poedit](https://poedit.net/) to translate your strings:
	
	![Open pot Template](tutorial_img/4_poedit_fromtemplate.png)
	
	![Edit text and save as sample.po](tutorial_img/4_poedit_text2.png)

5. Convert the .po-file to a .mo-binary-file using _msgfmt.py_ in _C:\Python27\Tools\i18n_

	**Hint:** If you've used Poedit, the tool has already done this for you :)

		msgfmt.py sample
		
6. Repeat steps 3-5 for _package.pot_
		
7. To localize per package (Domain per Package) we'll introduce the _()-function per package-namespace.	Add the following code in the _\_init_\__.py-file of the **sample**-packge:
	
		current_locale, encoding = locale.getdefaultlocale()
		_ = gettext.translation('sample', 'locale', [current_locale], fallback = True).ugettext #unicode gettext
		
8. Do the same for the \_\_init__.py-file of the **package**-packge (Write package instead of sample)

9. Python-part finished!

10. **Addition maintenance:** If you're source file has changd and you need to add the new translations, just edit the .po and add the new strings

	**OR:** Even easier is the process with Poedit: 
	* Generate the new .pot file as usual
	* Open your existing .po-translation with Poedit and select _Catalogue -> Update from POT-file_
	* Select the new generated .pot file
	* All new strings have been added to your existing translation
	* Translate the new strings to Japanese

**Hint:** For all files containing UTF-8 characters, put this at top of file:
	
	# -*- coding: utf-8 -*-

**Addition:** If you'd like to change languages on the fly use this snippet (Only as an info, not in example, see: [Changing languages on the fly](https://ironpython-test.readthedocs.io/en/latest/library/gettext.html#changing-languages-on-the-fly)):

		import gettext

		langEn = gettext.translation('IronPython', languages=['en'])
		langJa = gettext.translation('IronPython', languages=['ja'])

		# start by using language1
		langEn.install()
		

	
##C-Sharp-Part
The C#-part is not described in this tutorial, see the _IronPythonCsharp_-Project for how to execute the IronPython-Assembly from C#.

##Python to C-Sharp
The _make_python_dll.bat_-Script in _IronPythonPackageLib/tool_ is used to perform the following tasks:

1. Package the standard python libraries to an assembly (stdipy.dll **and _stdipyencod.dll_**)
2. Package the custom python packages **sample** and **package** to _sample.dll_ and _package.dll_
3. Add custom resource informations to the dlls using ResHacker.exe
4. Copy all the assemblies and **the _locale_-folder** to _IronPythonCsharp/bin/Release_
	
You may start the application using _IronPythonCsharp/bin/Release/IronPythonCsharp.exe_

##FAQ:

* Why are not keys used in msgid? 

	See [Combining keys and full text when working with gettext and .po files](http://stackoverflow.com/a/15758551/2003325)

* What options do we have to get different translations per package? 

	See [How do I use multiple .mo files simultaneously for gettext translation?](http://stackoverflow.com/a/34768780/2003325)

* Why should we use keywords for formatting instead of % or {}? 

	The order of the inserted strings may change depending on language, See: ["You have a {color} {car}" and "Vous avez une {car} {color}"](http://inventwithpython.com/blog/2014/12/20/translate-your-python-3-program-with-the-gettext-module/#comment-205535)
	How to use _%_ and _.format()_ See: [PyFormat](https://pyformat.info/)
## WinForms
This Tutorial is based on Microsofts MSDN Tutorial [Walkthrough: Localizing Windows Forms](https://msdn.microsoft.com/en-us/library/y99d1cd3(v=vs.100).aspx)

Following resources are used for internationalzation:

* Project resources (non-form-based, dialog-boxes, error-messages)
* Form resources (Auto-generated)

**Hint:** For Forms-Property: always use either project OR form resources, not mixed

### Localizable Forms (Form resources)

1. Set project as localizable

	![Set localizable](https://github.com/Luke31/i18n-cs/tree/master/tutorial_img/1_enablei18n.png?raw=true)

2. Open Form to translate

	![Form to translate](https://github.com/Luke31/i18n-cs/tree/master/tutorial_img/1_formDefaultLanguage.png)

3. Change Property Language of Form to English

	**Hint:** Always use _English_ and not a specific English locale such as _English (United States)_

	![Form in English](https://github.com/Luke31/i18n-cs/tree/master/tutorial_img/1_formEnglish.png)

4. Set Text of desired Element (e.g. Button) to translated to new Text.

	![Form in English with English text](https://github.com/Luke31/i18n-cs/tree/master/tutorial_img/1_formEnglishTextEdited.png)

### Localizable Error-message and dialog-boxes (Project resources)

This part is also applicable to simple Console-applications

1. Add new Resource-file to the Project

	**Hint:** This file is the fallback for the current default language (Japanese), so the text in this file should be Japanese.

	![New Project resources](https://github.com/Luke31/i18n-cs/tree/master/tutorial_img/2_projectResourceName.png)
	
2. Enter a new string with a default Japanese text.

	![Japanese Text](https://github.com/Luke31/i18n-cs/tree/master/tutorial_img/2_projectResJp.png) -> 

3. Repeat step 1 and 2 with a new file named _WinFormStrings.en.resx_

	![Japanese Text](https://github.com/Luke31/i18n-cs/tree/master/tutorial_img/2_projectResEn.png)

4. To access the manually added resources (e.g. on a button-click) use the following code:

		using System.Resources;
		
		...
		
		// Access resource by Getter (Recommended as by http://stackoverflow.com/a/14503044/2003325)
		MessageBox.Show(WinFormStrings.errorInsuffMemory);

**Hint:** To force the program to start in a specific locale, uncomment one of these lines in _Program.cs_ 

	//Thread.CurrentThread.CurrentUICulture = new CultureInfo("ja-JP"); //Japanese (Default of this project)
    //Thread.CurrentThread.CurrentUICulture = new CultureInfo("en-GB"); //English	
	
**Hint:** Instead of creating a new default resources-file the existing default Resources.resx file under Properties may be used. (See [this stackoverflow answer](http://stackoverflow.com/a/1129152/2003325)).
For this, only a new Resources file for the additional language English must be added: _Resources.en.resx_.
However, this approach results that ALL strings will be in one file and can't be distinguished. So separated Resources-files are strongly recommended!
	
## Code
See WinForms -> Localizable Error-message and dialog-boxes (Project resources)
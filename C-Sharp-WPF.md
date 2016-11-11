## Intro

This Tutorial is NOT based on Microsofts MSDN Tutorial [WPF Globalization and Localization Overview](https://msdn.microsoft.com/en-us/library/ms788718(v=vs.110).aspx)

Why not use the Microsoft way with LocBaml?

* The localization process is not integrated into the standard Visual Studio build mechanism (as it is for Windows Forms applications).
* There is no way to view or edit the localized XAML within the Visual Studio designer.
* Locbaml uses CSV files and has issues when the translated text includes commas. The use of CSV files forces translators to work with two separate mechanisms since they still have to work with standard .NET RESX files for programmatically translated strings.
* The Locbaml approach results in the complete binary XAML for the window being replicated in the satellite assemblies for each localized language. This results in much larger footprint for localized applications compared to the Windows Forms approach where only those resources that differ from the invariant culture are compiled into the satellite assemblies.
* There is no way to dynamically change the language of the application at runtime without closing and recreating windows.

Sources for reasons: [WPF Localization Using RESX Files](http://www.codeproject.com/Articles/35159/WPF-Localization-Using-RESX-Files)
 and [Globalizing and Localizing a WPF application](http://blogs.u2u.be/diederik/post/2010/04/29/Globalizing-and-Localizating-a-WPF-application.aspx)

Comparison of  WPF Localization with Advantages and Disadvantages: [WPF LOCALIZATION](https://sachabarbs.wordpress.com/2008/06/11/wpf-localization/)

### WPF with only resources

*Example Project: WPFSimpleResources*

If the WPFLocalizationExtension library is too large and not all features are needed, one may use the simpler resources-only approach, as described in this tutorial: [WPF - Localization Resources](https://www.tutorialspoint.com/wpf/wpf_localization.htm)
 or [Tutorial – Binding to Resources.resx for strings in a WPF Application: A technique to prepare for localization](https://www.rhyous.com/2010/10/20/using-resources-resx-for-strings-in-a-wpf-application-a-technique-to-prepare-for-localization/)

**Hint:** In this part, we don't use the Properties Resources as described in the tutorial. Instead we use custom resources which has the benefit of splitting the translation-strings in various resources.

Perform the following steps:
	
1. Create a resource .resx file, add your texts and set the Access Modifier to _Public_

	In our example the resource file is located here: _WPFSimpleResources.Loc.LocResources.resx_ and _WPFSimpleResources.Loc.LocResources.ja.resx_

2. In your XAML set following lines to use the resource for e.g. in a Textbox:

		<Window
			xmlns:loc="clr-namespace:WPFSimpleResources.Loc">
			<TextBlock x:Uid="TextBlock_1" 
                   VerticalAlignment="Top"
                   HorizontalAlignment="Left"
                   Text="{x:Static loc:LocResources.helloWorld}" 
                   />
		</Window>
	
**Images:**

Images don't work out of the box from resource-files. You need to add a Converter for Bitmap to an Image source:

1. Add a Bitmap extension Method, see in project: _WPFSimpleResources.Extensions.BitmapExtension_

2. Add a converter, see in project: _WPFSimpleResources.Converters.BitmapImageConverter_

3. In your XAML set following lines to use the converter in your Image Source:

		<Window>
			<Window.Resources>
				<converters:BitmapImageConverter x:Key="ImageConverter" />
			</Window.Resources>
			<Image x:Uid="Image_1" Source="{Binding Source={x:Static loc:LocResources.img}, 
            Converter={StaticResource ImageConverter}}" 
                   VerticalAlignment="Top" 
                   HorizontalAlignment="Right" 
                   Stretch="None"></Image>
			<!-- Some controls -->
		</Window>
	


### WPF with WPFLocalizationExtension

*Example Project: WPFLocalizationExtension*

Instead we will use the free WPFLocalizationExtension (https://github.com/SeriousM/WPFLocalizationExtension) under the [Ms-PL license](https://tldrlegal.com/license/microsoft-public-license-(ms-pl)) in combination with Resources .resx files.

Advantages: (Source: [Globalizing and Localizing a WPF application](http://blogs.u2u.be/diederik/post/2010/04/29/Globalizing-and-Localizating-a-WPF-application.aspx))

* Design time support (See result without running)
* Change language at runtime

Disadvantages:

* Large library

Follow the very simple Tutorial [WPF: Localization using Resources and Localization Extension](http://www.broculos.net/2014/04/wpf-localization-using-resources-and.html#.WBlSQvqLSUk) and mind the hints below:

* You can install the WPFLocalizationExtension using NuGet:

		Install-Package WpfLocalizeExtension

* For created Resource .resx files, set the Access Modifier to _Public_

* Specify the current language to the System langauge in starting your application:

		LocalizeDictionary.Instance.SetCurrentThreadCulture = true;
		
		//Set Extension Culture to System culture:
		LocalizeDictionary.Instance.Culture = new CultureInfo(CultureInfo.CurrentUICulture.Name);
		
* How to prepare your XAML, you may see here [Usage - Preparing the XAML code](https://wpflocalizeextension.codeplex.com/wikipage?title=Preparing%20the%20XAML%20code&referringTitle=Documentation)

		<Window xmlns:lex="http://wpflocalizeextension.codeplex.com"
			lex:LocalizeDictionary.DesignCulture="en"
			lex:ResxLocalizationProvider.DefaultAssembly="WPFLocalizationExtension"
			lex:ResxLocalizationProvider.DefaultDictionary="Loc.LocResources">
			<!-- Some controls -->
		</Window>
		
* How to access the resources in the XAML you may find here: [Usage - Keys](https://wpflocalizeextension.codeplex.com/wikipage?title=Keys&referringTitle=Documentation)

* If you would like to access Resources from different assemblies in the XAML, look here: [Usage - Multiple assemblies and dictionaries](https://wpflocalizeextension.codeplex.com/wikipage?title=Multiple%20assemblies%20and%20dictionaries)
	
* Look at the [WPFLocalizationExtension Wiki](https://wpflocalizeextension.codeplex.com/documentation) for further questions

### WPF with custom MarkupExtension

*No Example Project*

If you'd like to have runtime translations, but WPFLocalizationExtensionLibrary is too heavy, you may write your own MarkupExtension: [WPF Localization at runtime with ResX files. Part II.](http://apaers.com/2015/03/wpf-localization-at-runtime-using-resx-files/)

### Additional helpful features

* SizeToContent - Make window size automatic depending on content

		<Window SizeToContent="WidthAndHeight">

* SharedSizeGroup - The elements have the same size from the biggest element

		<Grid.ColumnDefinitions>
		  <ColumnDefinition x:Uid="ColumnDefinition_1" />
		  <ColumnDefinition x:Uid="ColumnDefinition_2" />
		  <ColumnDefinition x:Uid="ColumnDefinition_3" **SharedSizeGroup="Buttons"** />
		  <ColumnDefinition x:Uid="ColumnDefinition_4" **SharedSizeGroup="Buttons"** />
		  <ColumnDefinition x:Uid="ColumnDefinition_5" **SharedSizeGroup="Buttons"** />
		</Grid.ColumnDefinitions>
## Delphinus.Install.json
Specifies steps for the installation. An example can look like this:
```JSON
{
        "search_pathes": 
	[
		{
			"pathes": "Core;Core\\Interfaces",
			"platforms": "Win32;Win64;OSX32"
		}
	],
	"browsing_pathes": 
	[
		{
			"pathes": "Core;Core\\Interfaces",
			"platforms": "Win32;Win64;OSX32"
		}
	],
	
	"source_folders":
	[
		{
			"folder": "source",
			"base": "source",
			"recursive": true,
			"filter": "*;*.*"
		}
	],
	
	"projects":
	[
		{
			"project": "Packages\\DelphiXE6\\MyGroupProject.Groupproj"
		}
	]
}
```
### search_pathes
Specifies an array of path-entries which are added to the global Search Path in the IDE

**pathes:** contains the pathes, relative to the source folder(see **source_folders**), seperated by semicolon ";".

**platforms:** Specifies the platforms, to add the specified pathes to. If you do not specify this, Win32 is assumed. Currently supported values:

*Win32
*Win64
*OSX32

Mobile might follow one day(if i ever get my hands on a mobile-addon, which i doubt). The identifiers used here, are the same as from a DelphiProject-Files **Platforms** section. 

### browsing_pathes
same as **search_pathes** but adds the specified pathes to the global Browsing Path in the IDE

### source_folders
specifies the folders and their files to copy into the source-subdirectory of the installation

**folder:** specifies the relative path of a folder in your repository to copy into the source-subdirectory

**base:** specifies the base-part of your relative path, which is cut off. This is usefull if your source is already stored in a subdirectory of your repository called "source". This would lead to a targetpath like _(InstallarionDirectory)\source\source_, where the first "source" is the components source-folder, and the second one comes from your repository. Example to avoid this:
```JSON
"folder": "source\\Core",
"base": "source"
```
this will copy the folder _Source\Core_ to _(InstallationDirectory)\source\core_

**recursive:** specifies if it iterates through all subdirectories

**filter:** specifies a list of filters seperated by semicolon ";" to tell which files to copy. You can use stars "`*`" as Wildcards, to specify simple masks, like "*.pas" or "*.dfm". Internally the Delphi function **MatchesMask** is used.

### projects
Specifies a list of projects to compile. If a project is a package, the path of the precompiled DCUs is added to the search_pathes before any other specified search_pathes. If a package includes the Designtime-Flag, it's automatically installed for the IDE. A Project is compiled for the enabled platforms in its Project-File (if no platform is specified, like for XE, Win32 is assumed)

**project:** specifies a path to a .dproj Project-File or a .groupproj GroupProjectfile relative to the Source-Folder of the directory the component is installed to.

_Info:_ For all elements of **search_pathes**, **browsing_pathes**, **source_folders** and **projects**, the properties **compiler_min**, **compiler_max** (to specify a range, see **info.json**) and **compiler** (to specify a specific version) are supported. These allow you to specify specific compilers for each element which results in skipping of an element if the compiler version does not fit.
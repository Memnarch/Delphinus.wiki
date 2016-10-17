## Delphinus.Info.json
The Delphinus.Info.json contains some meta-information of your package. Github is casesensitive, Filenames must match EXACTLY. An example can look like this:
```JSON
{
	"id": "{420D1B9B-86DB-4B1F-8D84-9CAE0F0EB2F6}",
    "name": "alternative name",
	"picture": "Logo.jpg",
    "license_type": "MIT",
    "license_file": "License.txt",
    "platforms": "Win32;Win64",
    "package_compiler_min": 22,
    "package_compiler_max": 26,
	"compiler_min": 23,
	"compiler_max": 26,
    "first_version": "name of version",
    "dependencies":
     [
       {
         "id": "{4FDE0715-83BE-4A22-BCFC-7BE307CFBC8C}",
         "version_min": "1.0"
       }
     ]
}
```
**id:**
Specifies the ID of your package. Once you have specified one, never ever change it. It's used to Identify a package. If you change this ID afterwards, it becomes incompatible to previous versions, as it's recorgnized as a different one. To generate one, use the Delphi IDE by pressing CTRL+Shift+G in a Source-Window or got to http://createguid.com/

**name:**
(Optional)
An alternative Name which is displayed instead of the regular one. Specify this one, if your repositoryName is just an arbitary workingtitle or confusing. Otherwhise leave this blank, the RepositoryName will be used automatically! However if you specify one, try to keep it short. Extended descriptive text goes into "Description" of your **REPOSITORY**. Delphinus extracts the Description and displays it.

Good Example for Name:  
> AsciiImage  

Bad Example for Name  
> AsciiImage for Delphi   

**picture:**
(Optional)
Specifies a relative path to a jpeg file within your repository, which is presented in the Delphinus GUI for your package. Maximum and optimal size is 128*128 Pixel. 
Supported file formats:    
* png
* jpg

**license_type:**
Specifies the type of license. Use one of the identifiers of the SPDX-List(Like GPL-2.0 or MIT):
[http://spdx.org/licenses/](http://spdx.org/licenses/)


**license_file:**
Relative path within your repository to your license file(usually something like License, License.txt). This file is presented to a User when installing your package.

**platforms:**
Specifies platforms supported by your Package. If nothing is specified, Win32 is assumed. Currently supported Identifiers are:
* Win32
* Win64
* OSX32

**package_compiler_min:**
(Optional)
Specifies the minimal supported compiler version, supported by your package in its **current** or **past** state. This is used do determine if the current or any of the past releases support a specific compiler and filter it out in the overview.

**package_compiler_max:**
(Optional)
Specifies the maximum supported compiler version, supported by your package in its **current** or **past** state. This is used do determine if the current or any of the past releases support a specific compiler and filter it out in the overview.

**compiler_min:**
(Optional)
Specifies the minimal supported compiler version, supported by your package in its **current** state. This is used to determine if a specific version of your package is compatible with a specific compiler and filter it out in the overview.

**compiler_max:**
(Optional)
Specifies the maximum supported compiler version, supported by your package in its **current** state. This is used to determine if a specific version of your package is compatible with a specific compiler and filter it out in the overview.

**first_version:**
(Optional)
Marks the first version, which supports Delphinus. This is usefull, if your repository contains versions, which you created before Delphinus. Those older versions are not visible to the user through Delphinus.

_Info:_ you you do not specify a min or max compiler versions, its assumed it runs on all versions (keep in mind that Delphinus is only supported for XE and up). You don't have to specify both. Mostly simply defining **(package_)compiler_min** is what you want, to tell the minimum required compiler version for your package

###dependencies
Describes a list of packages, and their required minimal version, which need to be installed before installing your package. If a dependencie is not installed or at a lower version than required, it is installed/updated automatically. All Fields must be given, you can not ommit the **version_min**. A Dependency without **version_min** is ignored. Therefore to add a Package as dependency, it must have at least one version. Please contact the given Packageauthor if there is none (or wait for him to release one if the Package is in early development)

**id:** The Id of the package which is required. YOu can see it if you use the Commandlines **Info** command on the package or visit the projects github-repository and inspect the ID-Field in Delphinus.Info.json.

**version_min:** The minimal required version of the package. This field follows the same notation as described in [Rules for naming Versions](https://github.com/Memnarch/Delphinus/wiki/Versioning-your-package#rules-for-naming-versions). Which means you can ommit any leading Trash in front of a Packagerelease (and even ommit trailing zeroes, like 1 is equal to 1.0.0)

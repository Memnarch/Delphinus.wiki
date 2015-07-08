# Requirements
To publish your project for Delphinus you need to
* put it on github
* add an info.json to the repository root
* add an install.json to the repository toot
* add "Delphinus-Support" (without quotes) to your readme

## Info.json
The Info.json contains some meta-information of your package. An example can look like this:
```JSON
{
	"id": "{420D1B9B-86DB-4B1F-8D84-9CAE0F0EB2F6}",
	"picture": "Logo.jpg",
	"compiler_min": 22,
	"compiler_max": 26
}
```
**id:**
Specifies the ID of your package. Once you have specified one, never ever change it. It's used to Identify a package. If you change this ID afterwards, it becomes incompatible to previous versions, as it's recorgnized as a different one. To gneretae one, use the Delphi IDE by pressing CTRL+Shift+G in a Source-Window or got to http://createguid.com/

**picture:**
(Optional)
Specifies a relative path to a jpeg file within your repository, which is presented in the Delphinus GUI for your package. 

**compiler_min:**
(Optional)
Specifies the minimal supported compiler version, supported by your package

**compiler_max:**
(Optional)
Specifies the maximum supported compiler version, supported by your package

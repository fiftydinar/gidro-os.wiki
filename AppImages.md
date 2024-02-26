# Should I use AppImage format for applications?

You can use AppImages as a 2nd choice compared to apps in Gnome Software.  

## Reason

Due to nature of AppImages, not all of them are guaranteed to work fully,  
as they are built with backwards-compatibility in mind, which can collide with Fedora Silverblue's newer dependencies.  
Some AppImages are also not built for Fedora Silverblue target, which can potentially cause issues with system file permissions.

Flatpaks work much better in this regard, hence why they're officially 1st class choice. 

Gidro-OS aims to solve AppImage support as much as possible by including [Zsync](https://github.com/cph6/zsync) & other related AppImage dependencies.  
But that is not going to solve the technical limitations of AppImage format itself.

## Usage

If you have a habit of downloading AppImages from websites & running them, that's an unsupported operation.  

Visit this repo website for seeing available AppImage packages to download:  
https://portable-linux-apps.github.io/apps.html

Or if you prefer CLI solution, use this command:  
`am list`

Take in mind that some packages could be extracted .tar.gz's instead of AppImages.

Then install those packages by using this command:

System:  
`am install package-name`  
`am --home package-name`

User:  
`appman install package-name`  
`appman --home package-name`

## AppImage I want to install is not listed as available

Report the missing AppImage here:  
https://github.com/ivan-hc/AM/issues/116
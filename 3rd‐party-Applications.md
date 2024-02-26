# How to install Linux apps which are not available in Gnome Software?

Installing applications through Gnome Software is highly encouraged for 1st class software support.  

But, if your app is not available in Gnome Software right now, I have a solution.

I ship portable package manager called [AppMan](https://github.com/ivan-hc/AM), which has database of portable Linux apps,  
mostly containing software in AppImage format (with small amount of universal .tar & .deb packages).  

**Note:** It is advised to migrate from AppMan package to application in Gnome Software once it gains flatpak support.

## Usage

If you have a habit of downloading 3rd-party Linux packages from website & running them, that's an unsupported operation.  

Visit this repo website for seeing available 3rd-party packages to download:  
https://portable-linux-apps.github.io/apps.html

Or if you prefer CLI solution, use this command:  
`am list`

Then install those packages by using this command:

System (available for all users):  
`am install package-name`  
`am --home package-name`

User:  
`appman install package-name`  
`appman --home package-name`

## 3rd-party application is not available in AppMan

Report the missing package here:  
https://github.com/ivan-hc/AM/issues/116

# Why is AppMan not used as preferred package manager?

Due to nature of AppImages, not all of them are guaranteed to work fully,  
as they are built with backwards-compatibility in mind, which can collide with Fedora Silverblue's newer dependencies.  
Most if not all AppImages are not built for Fedora Silverblue or regular Fedora as a target, which can potentially cause issues with compatibility.

Tar & deb packages are even worse.  
While tar & deb packages can contain needed dependencies like AppImages, they are not guaranteed to be there.
While with AppImages, bundling dependencies is somewhat standardized operation.  
Another loss for tar & deb packages is cluttered home directory with config & cache files,  
while AppImages config & cache is contained in special `package-name.home` folder.

Gidro-OS aims to solve AppImage support as much as possible by including [Zsync](https://github.com/cph6/zsync) & other related AppImage dependencies.  
But that is not going to solve the technical limitations of AppImage format itself.

# Should I use "rpm-ostree install" to install some applications?

You should not use that, as the primary & only supported installation method for applications is using Gnome Software for installing flatpaks.

It directly collides with the philosophy, usage & reliability of Fedora Silverblue system, which Gidro-OS is based on.

This process is also called "layering".

I will not support Github issues which indicate the usage of layering.

# Should I use distroboxes for installation of those applications instead?

That is a better solution compared to layering, but it's still not reliable for daily usage & it's the reason it's not integrated into Gidro-OS.

You can use it, but I cannot help around distrobox issues.

However, users with distroboxes can make issues regarding anything else not related to distrobox.
# Should I use AppImages or .tar.gz format for applications?

### Preface
You can use AppImages as a 2nd choice compared to apps in Gnome Software.  
Last-resort choice is reserved for .tar.gz package format.

Due to nature of AppImages, not all of them are guaranteed to work fully,  
as they are built with backwards-compatibility in mind, which can collide with Fedora Silverblue's newer dependencies.  
Some AppImages are also not built for Fedora Silverblue target, which can potentially cause issues with system file permissions.

Tar.gz's are even worse in this regard, so that's the reason they are in last-resort mode.

Gidro-OS aims to solve AppImage support as much as possible by including [Zsync](https://github.com/cph6/zsync) & other related AppImage dependencies.

If you have a habit of downloading AppImages from websites & running them, that's an unsupported operation.  
Same goes for .tar.gz approach.

Use repository approach instead, which application called AppMan provides, as outlined below.

[AppMan](https://github.com/ivan-hc/AM) program is optionally included in Gidro-OS, 
which includes cleaner installation & organization of AppImages, tar.gz's & extracted .deb packages.  
It aims to support portable Linux apps in general, so it may see more format support in the future.  
It supports application auto-updates, which is great.

### Usage

"AM" is used for installing `--system` packages, while "AppMan" is used for installing `--user` packages.

AM:  
- Location of `--system` installed AppImages & other AppMan packages is in `/opt/package-name` folder.

AppMan:  
- Location of `--user` installed AppImages & other AppMan packages is in `$HOME/.AppMan/package-name` folder.

Location for AppMan & AM .desktop shortcuts are in `$HOME/.local/share/applications` folder.

AppImages are fully portable with additional `--home` option.  
They don't clutter home directory at all, with "home" directory content being located in `/$HOME/.AppMan/package-name/package-name.home`  
When AppImage is being removed, it is removed fully.  
As a comparison, various config cache from removed flatpaks still remain, like fontconfig & icon cache.

Gidro-OS won't support issues for AppImage applications functionality, due to mentioned issues in 2nd paragraph.

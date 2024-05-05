# How to disable autostart of Steam, Discord, Telegram, TutaMail or Deluge?

While I would like this operation to be supported, currently it's not.

It requires the user to be aware of the change he made on top of the Gidro-OS, which is something I want to avoid.

It is more annoying that you have to constantly open those affected apps for notification/updating functionality, than to quit them whenever you don't need them.

This would get solved if upstream offered universal notification service which all apps would use & which Android devices have implemented.
That way, apps are only running minimally enough to ping the notification service when needed & do not run fully, wasting resources, like now.

If you're really bothered by it & you're an advanced user, I can recommend using [BlueBuild](https://blue-build.org/), to make your own custom image with the desired changes (with my image as a base).

# Should I use "rpm-ostree install" to install some applications?

You should not use that, as the primary & only supported installation method for applications is using Gnome Software for installing flatpaks.

It directly collides with the philosophy, usage & reliability of Fedora Silverblue system, which Gidro-OS is based on.

This process is also called "layering".

I will not support Github issues which indicate the usage of layering.

If you really want to use `rpm-ostree install` & you're an advanced user, I can recommend using [BlueBuild](https://blue-build.org/), to make your own custom image with the desired changes (with my image as a base).

# Some guides/advices want me to modify some files in /etc folder. Should I do that?

You should not modify anything inside /etc folder & it's subfolders, as those modifications will override Gidro-OS changes & behavior. This operation is not supported & should be done only by advanced users, who can remember to revert the modifications they did manually to Gidro-OS defaults.

Take a note that you won't get support if you modified some stuff in /etc folder.

Ideally, this would be solved by requiring users to automatically reset /etc modifications done by them.
But that is not currently supported & [upstream needs to jump in with the fix.](https://github.com/containers/bootc/pull/137)

If you really want to modify/add files in `/etc` & you're an advanced user, I can recommend using [BlueBuild](https://blue-build.org/), to make your own custom image with the desired changes (with my image as a base).

# Custom filesystem partitioning layout other than the default is not supported

Modifying the default partition layout that is used in Gidro-OS/Fedora Silverblue is not supported.

Reason for this is that some issues can arise if some non-optimal partition layout is used.

Example of this is Chris Titus Tech's video on YouTube where he installed Bazzite custom image  
with dirty $HOME partition on separate drive, which was also used by previous Linux distributions before.  
This is not a recommended practice to do on any Linux distribution, as $HOME should be always clean when trying new image/distro.  
What happened is that KDE broke because of dirty `.cache` folder, which contained incompatible older KDE cache for latest KDE version.

Link to the video:  
https://youtu.be/lvUQVFE5lIU

# Why are some setting toggles grayed out, I can't change them?

This is because I locked some settings to prevent users changing the options which affect system reliability.

I also locked some settings because they are already offered by something else, to avoid duplicate functionality:

- **Universal Blue auto-updater service** instead of **Gnome Software flatpak + system auto-updater**  
  Having 2 auto-updaters at the same time is making the system less reliable.  
  Gnome Software also works better without own auto-updater, because it doesn't constantly refresh metadata & page whenever you want to do anything.  
  Some minor page refresh is still happening after flatpak app is installed or uninstalled, but it's much better compared to the original behavior.

- **Warehouse "Manage Remotes"** instead of **Gnome Software "Software Repositories"**  
  Makes Gnome Software strictly app-store focused, while Warehouse is intended for general flatpak customization.


Other locked settings:

- **Gnome Software remote preference**  
  I don't want users to mess with this, as it would greatly affect system reliability.

- **Keyboard XKB options**  
  To prevent users modifying CapsLock modifier, which is needed to partially fix caps-lock delay.

- **GTK themes**  
  They are known as unsupported + unreliable in Gnome & they are very easy to break through updates.

- **Icon themes**  
  They are more reliable, but I am still cautious with them.  
  The only icon theme I trust is MoreWaita icon theme, which is based on the original Adwaita theme, which I ship by default.

- **Mouse Middle-click paste for GTK apps**  
  I don't see a reason to ever enable this in any scenario.

- **Remove old trash files**  
  I don't want this option disabled ever for storage reasons & there is no option to lock "Disable" option. 

- **Mutter check alive timeout**  
  This is the option which extends "Not responding" dialog to 20s.  
  I don't want users messing with this option, potentially loosing fix for Valve games frozen loading screen.

Here's the dconf file which contains all those locked settings:

https://github.com/fiftydinar/gidro-os/blob/main/config/files/usr/etc/dconf/db/local.d/locks/00-gidro-lock

If you're really bothered by it & you're an advanced user, I can recommend using [BlueBuild](https://blue-build.org/), to make your own custom image with the desired changes (with my image as a base).
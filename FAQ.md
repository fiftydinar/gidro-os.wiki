# How to set Google search as default in LibreWolf?

Go to

https://www.linuxmint.com/searchengines.php

Scroll down.

In "Other search engines" you will find Google icon. Click on it. Right-click on address-bar, Select "Add Google".

After that, go to Firefox settings, Search section. Select Google as default search engine (in Private windows too if you prefer).

# How to disable autostart of Steam, Discord, Telegram, TutaMail or Deluge?

While I would like this operation to be supported, currently it's not.

It requires the user to be aware of the change he made on top of the Gidro-OS, which is something I want to avoid.

It is more annoying that you have to constantly open those affected apps for notification/updating functionality, than to quit them whenever you don't need them.

This would get solved if upstream offered universal notification service which all apps would use & which Android devices have implemented.
That way, apps are only running minimally enough to ping the notification service when needed & do not run fully, wasting resources, like now.

# Which torrent client should I use, which has silent autostart & background support?

You should use [Deluge](https://flathub.org/apps/org.deluge_torrent.deluge). Enter Deluge, go to Edit in status bar, Preferences. In Interfaces, Tick "Enable system tray icon", "Minimize to tray on close" & "Start in tray" checkmark. This will grant Deluge's Background Apps support.

Other apps like [Fragments](https://flathub.org/apps/de.haeckerfelix.Fragments), [qBittorrent](https://flathub.org/apps/org.qbittorrent.qBittorrent) & [Transmission](https://flathub.org/apps/com.transmissionbt.Transmission) don't support that. They either believe that Gnome does not support that functionality (in their sense, system tray, which is true) & [Fragments developer ideologically believes that Background apps should not be endorsed by Fragments because of potential unnoticed constant network usage for countries where VPN is needed for illegal stuff.](https://gitlab.gnome.org/World/Fragments/-/issues/30#note_1909051) Background app support was a problem before, but now it's not since Gnome implemented it. Ideally, apps would use that native protocol, but anything that has system tray support will work well with it (minus the context menu options & app indicator).

My opinion is that lack of that functionality is harming the torrent community & torrents itself, because of much higher chance of quitting the app after downloading torrent, where seeding did not perform fully or at all. Seeding is the operation which should be persistent, not interrupted. While you can leave the app in the workspace all the time, it is very impractical & it gets in your way, as opposed to Gnome's philosophy of getting out of your way. Why should you have a non-interacting working app in a workspace when you can access it in the Background Apps panel?

# Why Steam game shortcuts are not created in app menu when selected?

This is a [bug of Steam app](https://github.com/flathub/com.valvesoftware.Steam/issues/85), which must be solved directly upstream by Valve.

As an alternative solution, use [Cartridges](https://flathub.org/apps/hu.kramo.Cartridges) app, which sorts all your games from various sources in a nice launcher. It has an available search function built into Gnome, so you can search for your game & launch it quickly, without entering the launcher & without having game shortcuts. This makes separation between normal/work apps & gaming apps better for less cluttering experience.

# Why should I use included GPU Screen Recorder compared to Gnome screencast, OBS or Kooha?

[GPU Screen Recorder](https://flathub.org/apps/com.dec05eba.gpu_screen_recorder) offers the best recording performance compared to other software on Linux. As it name says, it uses GPU more efficiently than others, even better than OBS. Developer says that performance is similar to Nvidia's Shadowplay without overlay on Windows. It's out-of-the-box experience is set without need for preference changes, unlike OBS. UI is simple, even if it does not use Adwaita design.

If GPU Screen Recorder does not work for your hardware or you want more functionality, than you have to rely on other software like [OBS](https://flathub.org/apps/com.obsproject.Studio), [Kooha](https://flathub.org/apps/io.github.seadve.Kooha) or built-in Gnome screencast (sorted by performance).

# Should I keep the data when uninstalling an app in Gnome Software/Warehouse or not?

My recommendation is to always delete the data when uninstalling, because this will assure that all app content is properly deleted.

Only in some rare cases, when you want to backup some important data, you can keep the data on uninstall & backup it wherever you want.

If you kept the data that you want to delete now, open Warehouse, hamburger menu, Manage Leftover Data than select which data you want to remove.

# Should I use "rpm-ostree install" to install some applications?

You should not use that, as the primary & only supported installation method for applications is using Gnome Software for installing flatpaks.

It directly collides with the philosophy, usage & reliability of Fedora Silverblue system, which Gidro-OS is based on.

This process is also called "layering".

I will not support Github issues which indicate the usage of layering.

# Should I use distroboxes for installation of those applications instead?

That is a better solution compared to layering, but it's still not reliable for daily usage & it's the reason it's not integrated into Gidro-OS.

You can use it, but I cannot help around distrobox issues.

However, users with distroboxes can make issues regarding anything else not related to distrobox.

# Some guides/advices want me to modify some files in /etc folder. Should I do that?

You should not modify anything inside /etc folder & it's subfolders, as those modifications will override Gidro-OS changes & behavior. This operation is not supported & should be done only by advanced users, who can remember to revert the modifications they did manually to Gidro-OS defaults.

This includes installing anything from copr or other 3rd party repos.

Take a note that you won't get support if you modified some stuff in /etc folder.

Ideally, this would be solved by requiring users to automatically reset /etc modifications done by them.
But that is not currently supported & [upstream needs to jump in with the fix.](https://github.com/containers/bootc/pull/137)

# How to apply "Hide GRUB text output on boot" config?

Go to Terminal & apply this command:

`ujust configure-grub hide`

To revert to defaults, apply this command:

`ujust configure-grub unhide`

# How to apply "Hide close button from windows" config?

Go to Terminal & apply this command:

`ujust configure-close-button hide`

To revert to defaults, apply this command:

`ujust configure-close-button unhide`

# How to apply "Scheduled nightly reboot" config?

Go to Terminal & apply this command:

`ujust scheduled-reboot enable`

To revert to defaults, apply this command:

`ujust scheduled-reboot disable`
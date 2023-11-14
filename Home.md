# How to set Google search as default in Gnome Web?

Go to Gnome Web preferences, scroll down to Search Engines & select Google.

If you wish, you can also enable "Google Search Suggestions" in Privacy tab.

# How to make Discord run in background when closed?

Go to Discord, settings, than enable "Minimize to Tray" option in Discord Linux Settings. This will put Discord to "Background Apps" in Quick Settings panel.

Do not touch "Open Discord" option in Discord Linux Settings, as it is handled by the OS.

# Why Steam game shorcuts are not created in app menu when selected?

This is a [bug of Steam app](https://github.com/flathub/com.valvesoftware.Steam/issues/85), which must be solved directly upstream by Valve.

As an alternative solution, use [Cartridges](https://flathub.org/apps/hu.kramo.Cartridges) app, which sorts all your games from various sources in a nice launcher. It has an available search function built into Gnome, so you can search for your game & launch it quickly, without entering the launcher & without having game shortcuts. This makes separation between normal/work apps & gaming apps better for less cluttering experience.

# Why should I use included GPU Screen Recorder compared to Gnome screencast, OBS or Kooha?

[GPU Screen Recorder](https://flathub.org/apps/com.dec05eba.gpu_screen_recorder) offers the best recording performance compared to other software on Linux. As it name says, it uses GPU more efficiently than others, even better than OBS. Developer says that performance is similar to Nvidia's Shadowplay without overlay on Windows. It's out-of-the-box experience is set without need for preference changes, unlike OBS. UI is simple, even if it does not use Adwaita design.

If GPU Screen Recorder does not work for your hardware, than you have to rely on the other software like [OBS](https://flathub.org/apps/com.obsproject.Studio), [Kooha](https://flathub.org/apps/io.github.seadve.Kooha) or built-in Gnome screencast (sorted by performance).

# Should I keep the data when uninstalling an app in Gnome Software/Warehouse or not?

My recommendation is to always delete the data when uninstalling, because this will assure that all app content is properly deleted.

Only in some rare cases, when you want to backup some important data, you can keep the data on uninstall & backup it wherever you want.

If you kept the data that you want to delete now, open Warehouse, hamburger menu, Manage Leftover Data than select which data you want to remove.

# I uninstalled included app in Gidro-OS to use something else, but now I want to get back to it again. Why affected app has different defaults compared to when I used this app for the 1st time?

This is because my post-setup script in installer sets modified defaults for Text Editor, Calculator, Clapper & Gnome Web.

When you uninstall an app through Gnome Software or Warehouse, it will ask you if you wish to delete or keep the data. If you deleted the data, you will lose the changes that Gidro-OS implemented.

To apply those changes again, please go into affected app preferences & change the setting manually as follows:

- Set Text Editor to use Nokia Pure Text Regular font, disable Restore Session, use Kate/Kate Dark theme & highlight line numbers
- Set Calculator to separate thousands
- Set Clapper (Videos) to use Nokia Pure Text Regular font for subtitles
- Gnome Web "Restore Tabs on Startup" disabled

This is why I don't recommend uninstalling the included apps & [this is something that should be solved upstream](https://github.com/flatpak/flatpak/issues/5579).
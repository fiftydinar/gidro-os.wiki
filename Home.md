# How to set Google search as default in Gnome Web?

Go to Gnome Web preferences, scroll down to Search Engines & select Google.

If you wish, you can also enable "Google Search Suggestions" in Privacy tab.

# How to make Discord run in background when closed?

Go to Discord, settings, than enable "Minimize to Tray" option in Discord Linux Settings. This will put Discord to "Background Apps" in Quick Settings panel.

Do not touch "Open Discord" option in Discord Linux Settings, as it is handled by the OS.

# Why Steam game shorcuts are not created in app menu when selected?

This is a [bug of Steam app](https://github.com/flathub/com.valvesoftware.Steam/issues/85), which must be solved directly upstream by Valve.

As an alternative solution, use [Cartridges](https://flathub.org/apps/hu.kramo.Cartridges) app, which sorts all your games from various sources in a nice launcher. It has an available search function built into Gnome, so you can search for your game & launch it quickly, without entering the launcher & without having game shortcuts. This makes separation between normal/work apps & gaming apps better for less cluttering experience.

# How to run + manage Windows apps & games outside of Steam?

Gidro-OS is currently not setup out-of-the-box to support Windows apps right away.
While I included [Bottles](https://flathub.org/apps/com.usebottles.bottles) app, which is responsible for that, some manual setup is needed.

- Open Terminal
- Run this command: `sudo flatpak override --filesystem=home com.usebottles.bottles`
- Open Bottles. Create new Bottle in Application environment & name it "Apps".
- Create new Bottle in Gaming environment & name it "Games".

In following text, "Apps" & "Games" are environments.

Not all Windows apps & games will work. Notably, Windows applications which are dependent & deeply tied to Windows-only processes (VPNs, kernel anti-cheats, anti-viruses etc.) will not work.

Use Windows installers as much as possible, avoid archives/folders as much as you can for the ease of setup.

When you open the Windows app/game installer, it will ask you in which environment you want to install app/game in (Apps or Games). After you select that, app/game installer will launch. Follow the usual steps & those apps will now appear in Bottles. To create desktop shortcut, go to Apps/Games, in Program list you will find the app you installed, press 3 dots on it & select "Add Desktop Entry".

For apps/games which are in archived format, copy the downloaded folder/extracted archive, go to Bottles Apps/Games environment, press 3 dots in header bar, Browse files..., you will notice that file layout is similar to Windows. Copy folder to the file location it needs. To create app shortcut, you can click "Search for new programs" in 3 dot header bar & than select "Add Desktop Entry" for the program.

If you use Cartridges app, it is recommended for Windows games to add them to Library by going to 3 dots on the Program & then select "Add to Library", instead of making an app shortcut. This will add those Windows games to Cartridges, while Windows apps won't get catched by it.

If you use GOG or Epic Games, try [Heroic Games Launcher](https://flathub.org/apps/com.heroicgameslauncher.hgl).

If you use:
- Origin
- EA Launcher
- Blizzard Battle.net
- Ubisoft Connect
- Star Citizen

go to Bottles "Gaming" environment, Install Programs & than select the mentioned app.

If you wish, you can also try Lutris as an popular & more capable alternative (with more complicated UI)

This is the basic setup. For more details, please refer to official documentation of mentioned apps.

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
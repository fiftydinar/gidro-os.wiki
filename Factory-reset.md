# How to reset settings for all Gnome extensions?

Go to Terminal & apply this command:

`ujust factory-reset gnome-extensions`

# How to reset settings for modified Gidro-OS apps to factory defaults?

Go to Terminal & apply this command:

`ujust factory-reset apps-gidro-os`

This will reset settings to factory defaults for Text Editor, Calculator, Clapper, LibreWolf, G4Music & Folio.

Deleting app data only for those apps are reverting Gidro-OS modifications, so this additional command is needed.

This will not delete app data for those apps, so it is safe to use in all conditions.

# How to reset everything in Gidro-OS to factory defaults?

Go to Terminal & apply this command:

`ujust factory-reset all`

Restart your system.

Take in mind that "factory-reset all" of Gidro-OS is not actually reseting everything. It resets everything as much as possible in current state.

Currently, it won't restore /etc folder to default state if modified, it won't clean out /var & it won't restore "Home" directory to defaults, including its config & dotfiles (your personal data in "Home" remains).
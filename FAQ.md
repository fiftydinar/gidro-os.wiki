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
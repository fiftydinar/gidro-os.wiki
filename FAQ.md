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
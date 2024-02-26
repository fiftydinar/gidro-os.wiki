# How to disable autostart of Steam, Discord, Telegram, TutaMail or Deluge?

While I would like this operation to be supported, currently it's not.

It requires the user to be aware of the change he made on top of the Gidro-OS, which is something I want to avoid.

It is more annoying that you have to constantly open those affected apps for notification/updating functionality, than to quit them whenever you don't need them.

This would get solved if upstream offered universal notification service which all apps would use & which Android devices have implemented.
That way, apps are only running minimally enough to ping the notification service when needed & do not run fully, wasting resources, like now.

# Should I use "rpm-ostree install" to install some applications?

You should not use that, as the primary & only supported installation method for applications is using Gnome Software for installing flatpaks.

It directly collides with the philosophy, usage & reliability of Fedora Silverblue system, which Gidro-OS is based on.

This process is also called "layering".

I will not support Github issues which indicate the usage of layering.

# Some guides/advices want me to modify some files in /etc folder. Should I do that?

You should not modify anything inside /etc folder & it's subfolders, as those modifications will override Gidro-OS changes & behavior. This operation is not supported & should be done only by advanced users, who can remember to revert the modifications they did manually to Gidro-OS defaults.

This includes installing anything from copr or other 3rd party repos.

Take a note that you won't get support if you modified some stuff in /etc folder.

Ideally, this would be solved by requiring users to automatically reset /etc modifications done by them.
But that is not currently supported & [upstream needs to jump in with the fix.](https://github.com/containers/bootc/pull/137)
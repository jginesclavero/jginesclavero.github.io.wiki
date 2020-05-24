# Welcome to the jginesclavero.github.io wiki!

##  LXC Notes
* List: `lxc list`
* Start: `lxc start [lxc-cont-name]`
* Shell: `lxc shell [lxc-cont-name]`
* Share a directory: `lxc config device add [lxc-cont-name] shareddir1 disk path=/root/[dest_dir] source=/home/[username]/[origin_dir]`
* Rm a shared directory: `lxc config device remove [lxc-cont-name] shareddir1`
# Welcome to the jginesclavero.github.io wiki!
## NPM notes
* Deploy: `npm run deploy`

## Gatsby notes
* New gatsby from a branch: `gatsby new [site-name] 'https://github.com/[repo].git#[branch]'`

##  LXC Notes
* List: `lxc list`
* Start: `lxc start [lxc-cont-name]`
* Shell: `lxc shell [lxc-cont-name]`
* Share a directory: `lxc config device add [lxc-cont-name] shareddir1 disk path=/root/[dest_dir] source=/home/[username]/[origin_dir]`
* Rm a shared directory: `lxc config device remove [lxc-cont-name] shareddir1`
* Default network config:
  <pre><code> devices:
    eth0:
      name: eth0
      nictype: bridged
      parent: lxdbr0
      type: nic`
  </code></pre>
* Exporting a container: https://serverfault.com/questions/759170/copy-lxd-containers-between-hosts
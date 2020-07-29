# Welcome to the jginesclavero.github.io wiki!
## NPM notes
* Deploy: `npm run deploy`

## Gatsby notes
* New gatsby from a branch: `gatsby new [site-name] 'https://github.com/[repo].git#[branch]'`

##  LXC Notes
* List: `lxc list`
* Start: `lxc start [lxc-cont-name]`
* Shell: `lxc exec [lxc-cont-name] -- su --login ubuntu`
* Share a directory: `lxc config device add [lxc-cont-name] shareddir1 disk path=/root/[dest_dir] source=/home/[username]/[origin_dir]`
* Rm a shared directory: `lxc config device remove [lxc-cont-name] shareddir1`
* Default network config:
  <pre><code> devices:
    eth0:
      name: eth0
      nictype: bridged
      parent: [network interface created in the initial process]
      type: nic
  </code></pre>
* GUI apps: https://blog.simos.info/how-to-run-graphics-accelerated-gui-apps-in-lxd-containers-on-your-ubuntu-desktop/
* Exporting a container: https://serverfault.com/questions/759170/copy-lxd-containers-between-hosts
* Importing a container:
  - Create the containter profile: 
   <pre><code>
     lxc profile create [profile-name]
     lxc profile edit [profile-name]
   </code></pre>
  - Import the image: `lxc image import [img-file].tar.gz --alias [img-name]`
  - Launch a container from an image: `lxc launch [img-name] [lxc-cont-name] -p [profile-name]`
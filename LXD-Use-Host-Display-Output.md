This is a guide on how to setup lxd to allow its guest os's to use the hosts display output. This can be very useful for setting up a development environment that allows for launching go graphical applications.

First thing to do is change the default `uid` ang `gid` maps for the container.
   * we need to tell the host to first allow these maps by editing the `/etc/subuid` and `/etc/subgid` config files to contain our range of mappings. 

[Custom user mappings in LXD containers](https://stgraber.org/2017/06/15/custom-user-mappings-in-lxd-containers/), 
[UID mappings and Privileged containers](https://help.ubuntu.com/lts/serverguide/lxd.html#lxd-uid), 
[lxc.id_map is not working in profiles](https://github.com/lxc/lxd/issues/579#issuecomment-101351340), 
[run graphics-accelerated GUI apps in LXD containers](https://blog.simos.info/how-to-run-graphics-accelerated-gui-apps-in-lxd-containers-on-your-ubuntu-desktop/)